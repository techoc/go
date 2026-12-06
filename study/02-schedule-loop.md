# 02 调度循环：schedule → findRunnable → execute

调度循环是调度器的心脏。它运行在 **M 的 g0 栈**上，永不返回。核心调用链：

```
mstart1()                  // M 启动入口
  └─ schedule()            // 一轮调度：找 G + 执行 G，永不返回
       ├─ findRunnable()   // 找到一个可运行的 G（可能阻塞等待）
       └─ execute(gp)      // 绑定 gp 到 M，gogo 切到 gp 栈，永不返回
```

## 1. `schedule()`：一轮调度

源码：`proc.go:4196–4294`

```go
// One round of scheduler: find a runnable goroutine and execute it.
// Never returns.
func schedule() {
    mp := getg().m
    ...
top:
    pp := mp.p.ptr()
    pp.preempt = false

    gp, inheritTime, tryWakeP := findRunnable() // blocks until work is available
    pp = mp.p.ptr()                              // findRunnable 可能换了 P

    if mp.spinning {
        resetspinning()                          // 找到活了，不再是自旋线程
    }
    ...
    if tryWakeP {
        wakep()                                  // GC worker / trace reader 等特殊 G，唤醒别的 P
    }
    if gp.lockedm != 0 {
        startlockedm(gp)                         // G 锁定了 M，交给那个 M 跑
        goto top
    }
    execute(gp, inheritTime)                     // 永不返回
}
```

要点：

1. `findRunnable()` 会阻塞直到找到工作；找不到时它会让 M 休眠，被唤醒后继续找。
2. 自旋 M 一旦拿到 G，调用 `resetspinning()`（`proc.go:4084`）恢复非自旋状态，必要时再拉起一个新的自旋 M。
3. `tryWakeP` 表示找到的是 GC worker / trace reader 这类“特殊 G”，执行它们不占用普通 G 的位置，所以要 `wakep()` 再唤醒一个 P 来处理普通工作。
4. `gp.lockedm != 0`：该 G 绑定了特定 M（`LockOSThread`），当前 M 把 P 交给它，自己重新调度。
5. `execute()` 用 `gogo(&gp.sched)` 切到 G 的栈，**永不返回**——G 之后通过 `mcall`/`gopark`/`goexit` 等路径再次回到 g0 栈，间接再次调用 `schedule()`。

## 2. `execute()`：真正运行 G

源码：`proc.go:3382–3444`

```go
func execute(gp *g, inheritTime bool) {
    mp := getg().m
    mp.curg = gp
    gp.m = mp
    casgstatus(gp, _Grunnable, _Grunning)   // G 状态：可运行 -> 运行
    gp.waitsince = 0
    gp.preempt = false
    gp.stackguard0 = gp.stack.lo + stackGuard
    if !inheritTime {
        mp.p.ptr().schedtick++              // 新时间片
    }
    ...
    gogo(&gp.sched)                         // 恢复 gp 的 PC/SP，切到用户栈
}
```

- `inheritTime=true` 表示 G 继承上一任的时间片（典型是 `runnext` 的 G），不增加 `schedtick`，这样 sysmon 会把这一串 G 当作同一个“长时间运行段”来抢占，避免 `runnext` ping-pong 饿死别人（见 `runqput` 第 7597–7607 行注释）。
- `gogo` 是汇编实现的上下文切换（`asm_amd64.s:389`），它把 `gp.sched` 中保存的 SP/PC/BP 装回寄存器，从此开始执行 goroutine 的代码。

## 3. `findRunnable()`：去哪儿找 G

源码：`proc.go:3450–3859`。这是最复杂的一个函数，按优先级依次尝试：

| 顺序 | 来源 | 代码位置 | 说明 |
| --- | --- | --- | --- |
| 1 | GC 暂停 | 3464 | `sched.gcwaiting` 时 `gcstopm()` 暂停 M |
| 2 | safe point 函数 | 3468 | 执行 P 上的 `runSafePointFn` |
| 3 | timer 检查 | 3476 | 得到 `now`/`pollUntil` 供后面 work stealing 用 |
| 4 | trace reader | 3479 | 调度追踪读取 G |
| 5 | GC worker | 3493 | `findRunnableGCWorker` |
| 6 | 全局队列（每 61 次） | 3504 | 公平性：防止两个 G 通过 `runnext` 霸占本地队列 |
| 7 | finalizer / cleanup G | 3513–3523 | 唤醒 finalizer 和 cleanup G |
| 8 | **本地队列** | 3530 | `runqget(pp)`，最快路径 |
| 9 | **全局队列** | 3535 | 批量取一半到本地队列（`globrunqgetbatch`） |
| 10 | **netpoll** | 3556 | 非阻塞轮询网络事件，拿到就绪 G |
| 11 | **work stealing** | 3578 | 自旋 M 从其他 P 偷 G |
| 12 | 空闲 GC mark worker | 3605 | 后台标记工作 |
| 13 | WebAssembly 回调 | 3626 | `beforeIdle` |
| 14 | 再次检查全局队列/GC/timer | 3654–3787 | 放 P 前的二次确认，防止丢工作 |
| 15 | 阻塞式 netpoll | 3793 | 等到 timer 或网络事件 |
| 16 | `stopm()` | 3857 | 让 M 休眠，然后从 `top` 重来 |

### 3.1 本地队列优先

```go
// local runq
if gp, inheritTime := runqget(pp); gp != nil {
    return gp, inheritTime, false
}
```

`runqget`（`proc.go:7716`）先从 `runnext` 取（继承时间片），再从环形队列头取。整个过程无锁，只有 owner P 操作。

### 3.2 全局队列兜底 + 公平性

```go
if pp.schedtick%61 == 0 && !sched.runq.empty() {
    // 每 61 次调度看一次全局队列
    gp := globrunqget()
    ...
}
...
if !sched.runq.empty() {
    lock(&sched.lock)
    gp, q := globrunqgetbatch(int32(len(pp.runq)) / 2)
    unlock(&sched.lock)
    if gp != nil {
        runqputbatch(pp, &q)   // 批量搬到本地队列
        return gp, false, false
    }
}
```

- `globrunqgetbatch`（`proc.go:7411`）批量取 `min(n, size, size/gomaxprocs+1)` 个 G，摊薄锁成本。
- `%61 == 0` 的公平性检查见第 3501–3511 行注释：否则两个互相唤醒的 G 可以一直占着 `runnext`，让全局队列里的 G 饿死。

### 3.3 自旋与 work stealing

```go
if mp.spinning || 2*sched.nmspinning.Load() < gomaxprocs-sched.npidle.Load() {
    if !mp.spinning {
        mp.becomeSpinning()
    }
    gp, inheritTime, tnow, w, newWork := stealWork(now)
    if gp != nil {
        return gp, inheritTime, false
    }
    ...
}
```

- 自旋线程数限制为「忙 P 数的一半」：`2*nmspinning < gomaxprocs - npidle`。防止 GOMAXPROCS 很大但并行度低时，一堆 M 空转烧 CPU。
- `stealWork`（`proc.go:3889`）：最多 4 轮，随机顺序遍历所有 P，从其他 P 的本地队列偷一半 G；最后一轮还会偷 `runnext` 和 timer。

### 3.4 放 P 前的「delicate dance」

源码：`proc.go:3683–3787`，注释非常精彩，讲的是**自旋 → 非自旋转换与任务提交的竞态**：

> 提交任务的模式：① 把 G 放入队列/定时器/GC；② StoreLoad 内存屏障；③ 检查 `nmspinning`。
>
> 自旋退出的模式：① 先减 `nmspinning`；② StoreLoad 屏障；③ 再检查所有工作来源。

如果顺序反了，可能出现「任务已提交但没人被唤醒」的半永久 CPU 欠利用。因此代码在释放 P、退出自旋后，**再次检查**全局队列、各 P 本地队列、GC 和 timer（`checkRunqsNoP`、`checkIdleGCNoP`、`checkTimersNoP`），发现工作就重新 `acquirep` 并回到自旋状态。这就是 `findRunnable` 中段那一大段看起来重复的逻辑的原因。

## 4. 完整循环状态流

```
        ┌──────────────────────────────────────────┐
        │                                          │
        ▼                                          │
  schedule() ──findRunnable()──► gp                │
        │         (找不到: stopm 睡眠)              │
        ▼                                          │
  execute(gp) ──gogo──► 用户 G 运行                  │
                          │                        │
            ┌─────────────┼──────────────┐         │
            ▼             ▼              ▼         │
         gopark       Gosched/        goexit       │
         (阻塞)       抢占(让出)       (退出)       │
            │             │              │         │
         park_m()     gosched_m()    goexit0()     │
            └─────────────┴──────────────┘         │
                          │                        │
                     schedule() ────────────────────┘
```

所有 G 的让步路径最终都回到 g0 栈上的 `schedule()`，形成闭环。

## 5. 关键函数索引

| 函数 | 位置 | 作用 |
| --- | --- | --- |
| `schedule` | `proc.go:4198` | 一轮调度主循环 |
| `findRunnable` | `proc.go:3450` | 找可运行的 G，找不到则阻塞 |
| `execute` | `proc.go:3382` | 把 G 绑定 M 并切到 G 栈执行 |
| `runqget` / `runqput` | `proc.go:7716` / `7596` | 本地队列操作（无锁） |
| `globrunqgetbatch` / `globrunqput` | `proc.go:7411` / `7367` | 全局队列操作（sched.lock） |
| `stealWork` / `runqsteal` | `proc.go:3889` / `7846` | 工作窃取 |
| `wakep` / `startm` | `proc.go:3263` / `3086` | 唤醒/创建 M 来跑 P |
| `stopm` / `mPark` | `proc.go:3043` / `1998` | M 休眠 |
| `gogo` / `mcall` | `asm_amd64.s` / `stubs.go:33` | 底层上下文切换 |
