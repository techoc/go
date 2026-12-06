# 03 G 的一生：创建、阻塞、唤醒、让出、退出

本文跟踪一个 goroutine 从 `go f()` 到结束的完整路径，所有函数都来自当前 `proc.go`。

## 1. 创建：`go f()` → `newproc` → `newproc1`

编译器把 `go f()` 翻译成 `runtime.newproc(fn)` 调用。

### `newproc`（`proc.go:5380–5393`）

```go
func newproc(fn *funcval) {
    gp := getg()
    pc := sys.GetCallerPC()
    systemstack(func() {
        newg := newproc1(fn, gp, pc, false, waitReasonZero)
        pp := getg().m.p.ptr()
        runqput(pp, newg, true)   // 放入当前 P 的 runnext
        if mainStarted {
            wakep()               // 尝试唤醒一个 M
        }
    })
}
```

要点：

- `systemstack` 切到 g0 栈执行，避免污染用户 G 的栈。
- 新 G 通过 `runqput(pp, newg, true)` 放在**当前 P 的 `runnext`**——继承父 G 的时间片，尽快运行，符合局部性。
- `wakep()` 在有空闲 P 且没有自旋 M 时，唤醒一个 M 来运行（见第 04 篇）。

### `newproc1`（`proc.go:5398–5524`）

真正的 G 初始化：

1. **复用或新建 G**：`gfget(pp)` 从 P 的 `gFree` 链表取一个 `_Gdead` 的 G；没有就 `malg(stackMin)` 分配新栈（初始栈 2KB 左右）。
2. **构造栈帧**：在栈顶放 `goexit` 的返回地址 + `fn` 的调用帧（`gobufSetGoexit` + `gostartcallfn`），这样 `fn` 返回时会自然跳到 `goexit1`。
3. **设置 `g.sched`**：`sp`、`g`、`pc = fn` 等，供 `gogo` 恢复。
4. **分配 goid**：P 按 `_GoidCacheBatch` 批量从 `sched.goidgen` 申请 ID，摊销全局原子操作。
5. **状态切换**：`casgstatus(newg, _Gdead, _Grunnable)`。
6. 继承父 G 的 pprof labels、synctest bubble 等上下文。

## 2. 运行：`execute` → `gogo`

见第 02 篇。`execute` 把 `_Grunnable` → `_Grunning`，然后 `gogo(&gp.sched)` 切到 G 栈。注意用户栈上最底层的返回地址是 `goexit`，所以任何 `f()` 的自然返回都会进入 `goexit1`。

## 3. 阻塞：`gopark` → `park_m`

典型场景：channel 阻塞、mutex 阻塞、`time.Sleep`、network poll。

### `gopark`（`proc.go:460–478`）

```go
func gopark(unlockf func(*g, unsafe.Pointer) bool, lock unsafe.Pointer,
            reason waitReason, traceReason traceBlockReason, traceskip int) {
    ...
    mp.waitlock = lock
    mp.waitunlockf = unlockf
    gp.waitreason = reason
    ...
    mcall(park_m)   // 切到 g0 栈执行 park_m
}
```

- `mcall`（`stubs.go:33`）保存当前 G 的 PC/SP 到 `g.sched`，切到 M 的 g0 栈，调用 `park_m`，且不会返回到当前 G——只有 G 被重新调度时才会从保存的 PC/SP 恢复。

### `park_m`（`proc.go:4316–4368`）

```go
func park_m(gp *g) {
    casgstatus(gp, _Grunning, _Gwaiting)   // 运行 -> 等待
    dropg()                                // 断开 M 与 G 的关联

    if fn := mp.waitunlockf; fn != nil {
        ok := fn(gp, mp.waitlock)          // 在 g0 栈上解锁
        if !ok {
            casgstatus(gp, _Gwaiting, _Grunnable)
            execute(gp, true)              // 条件变了，直接恢复运行
        }
    }
    schedule()                             // M 去跑别的 G
}
```

关键点：

- `_Grunning → _Gwaiting`，`dropg()` 清空 `m.curg` 和 `g.m`。
- `waitunlockf` 在 g0 栈上调用（典型是 `parkunlock_c` 解锁 mutex），避免锁在 G 被搬走后失效。
- 如果 `unlockf` 返回 false（例如 channel 在 park 期间已有数据），G 直接变回 `_Grunnable` 并 `execute`，不进入阻塞态。
- 最后 `schedule()`：M 不闲着，去找下一个 G。

## 4. 唤醒：`ready` → `runqput` → `wakep`

当阻塞条件满足（channel 收到数据、锁释放、timer 到期、netpoll 就绪），runtime 调用 `ready(gp, ...)`：

```go
// proc.go:1141
func ready(gp *g, traceskip int, next bool) {
    // _Gwaiting -> _Grunnable
    casgstatus(gp, _Gwaiting, _Grunnable)
    runqput(mp.p.ptr(), gp, next)   // 放回队列（next=true 放 runnext）
    wakep()                         // 有空闲 P 就唤醒一个 M
}
```

对外暴露的 `goready`（`proc.go:496`）通过 `systemstack` 包了一层，因为 `ready` 需要 P 且可能触发写屏障。

## 5. 主动让出：`Gosched` → `gosched_m` → `goschedImpl`

```go
// proc.go:404
func Gosched() {
    checkTimeouts()
    mcall(gosched_m)
}

// proc.go:4370
func goschedImpl(gp *g, preempted bool) {
    casgstatus(gp, _Grunning, _Grunnable)
    dropg()
    // 放到全局队列尾部
    lock(&sched.lock)
    globrunqput(gp)
    unlock(&sched.lock)
    if mainStarted {
        wakep()
    }
    schedule()
}
```

`Gosched()` 不会阻塞 G：G 变成 `_Grunnable` 放回全局队列，未来还会被调度回来。抢占路径 `gopreempt_m`（`proc.go:4424`）也走 `goschedImpl(gp, true)`，区别是 trace 事件不同，且如果是因为 STW 被抢占，G 会放在本地 `runnext` 以便 STW 后立即恢复（第 4394–4402 行）。

## 6. 退出：`goexit1` → `goexit0` → `gdestroy`

任何 goroutine 函数返回时，都会落到栈底的 `goexit` 伪返回地址，进入：

```go
// proc.go:4538
func goexit1() {
    ...
    mcall(goexit0)          // 切到 g0 栈
}

// proc.go:4554
func goexit0(gp *g) {
    gdestroy(gp)            // 清理：_Gdead，释放资源
    schedule()              // M 继续调度别的 G
}
```

`gdestroy`（`proc.go:4566`）把 G 设为 `_Gdead`，清理 defer/panic、栈等；之后这个 G 可以被 `gfget` 复用，避免反复分配。

## 7. 系统调用：`entersyscall` / `exitsyscall`

当 G 执行系统调用：

1. `reentersyscall`（`proc.go:4688`）把 G 置为 `_Gsyscall`，P 的 `syscalltick++`，并把 P 存到 `m.oldp`。此后 M 不能再碰这个 P（源码第 4777–4778 行注释：切到 `_Gsyscall` 就有失去 P 的危险）。
2. M 带着 G 进入内核，**暂时保留 P**；如果系统调用时间较长，sysmon 的 `retake`（`proc.go:6739`）会通过 `setBlockOnExitSyscall` 冻结该 M 的返回路径，把 P 抢走并 `handoffp` 交给其他 M 运行。如果系统调用很短，M 返回时仍持有 P，就无需交接。
3. `exitsyscall`（`proc.go:4968`）返回时尝试重新获取 P：
   - 能拿到原来的 P → 恢复 `_Grunning` 继续执行；
   - 拿不到 → G 变 `_Grunnable` 入全局队列，M 进入调度循环。

sysmon 的 `retake`（`proc.go:6739`）会在 P 处于系统调用太久时把它抢回来交给别的 M（见第 06 篇）。

## 8. 状态转换速查

```
                 newproc1
                    │
                    ▼
  _Gdead ──────► _Grunnable ──────► _Grunning
     ▲                ▲                 │
     │                │                 │ gopark
     │                │                 ▼
     │                └──────────── _Gwaiting
     │                    ready          │
     │                                   │ gosched/抢占
     │                                   ▼
     └──── goexit0 ◄── _Grunning ────► _Grunnable (全局队列)
                            │
                            │ entersyscall
                            ▼
                        _Gsyscall ──exitsyscall──► _Grunning / _Grunnable
```

完整状态码见 `runtime2.go:37–119`，包含 `_Gidle`、`_Grunnable`、`_Grunning`、`_Gsyscall`、`_Gwaiting`、`_Gdead`、`_Gcopystack`、`_Gpreempted` 以及 `_Gscan` 位。
