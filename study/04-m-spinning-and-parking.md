# 04 M 的自旋、休眠与唤醒

`proc.go` 开头（第 36–116 行）有一大段关于 **worker thread parking/unparking** 的设计说明，这一篇把它讲清楚。

## 1. 要解决的问题

调度器需要在两个目标间平衡：

- 有足够多的运行线程，充分利用硬件并行度；
- 空闲线程及时休眠，节省 CPU 和电源。

难点有两个（源码第 39–43 行）：

1. 调度状态是**分布式**的（每 P 本地队列），快路径上无法做全局判断；
2. 最优线程管理需要预知未来——刚要休眠的线程，下一刻可能就有 G 就绪。

源码列了三种被否定的方案（第 45–56 行）：

| 方案 | 问题 |
| --- | --- |
| 集中化所有调度状态 | 破坏可扩展性 |
| 就绪 G 时直接 handoff 给空闲 P | 线程状态抖动，破坏 locality，增加延迟 |
| 每次就绪 G 且有空闲 P 就唤醒新线程 | 新线程立刻发现没活又休眠，park/unpark 风暴 |

## 2. 当前方案：spinning 线程

核心思想（第 58–83 行）：

- 提交工作（ready goroutine / timer / GC）时，若**有空闲 P 且没有 spinning 线程**，才 `wakep()` 唤醒一个额外的 M。
- 被唤醒的 M 进入 **spinning** 状态：它不携带 G，在 P 的本地队列、timer heap、GC 中找活。
- 只要有一个 spinning 线程（`nmspinning > 0`），新任务提交就不再唤醒新线程——spinning 线程会去找。
- 反之，最后一个 spinning 线程找到工作退出 spinning 时，**必须再唤醒一个新的 spinning 线程**，保证最终并行度。

这样把线程唤醒次数“摊平”，避免抖动，但不丢并行度。

### 关键状态

- `m.spinning bool`：M 正在自旋找活。
- `sched.nmspinning`：全局自旋 M 数量（原子）。
- `sched.needspinning`：放 P 时的协调标志（见第 3.4 节 delicate dance）。

## 3. 关键函数

### 3.1 `wakep()`（`proc.go:3263–3297`）

```go
func wakep() {
    // 已有 spinning 线程就不再唤醒
    if sched.nmspinning.Load() != 0 || !sched.nmspinning.CompareAndSwap(0, 1) {
        return
    }
    mp := acquirem()             // 禁止抢占，保证 P 的所有权转移
    lock(&sched.lock)
    pp, _ = pidlegetSpinning(0)  // 取一个空闲 P
    if pp == nil {
        sched.nmspinning.Add(-1)
        ...
        return
    }
    unlock(&sched.lock)
    startm(pp, true, false)      // spinning=true 启动 M
    releasem(mp)
}
```

调用时机：`newproc`（新建 G）、`ready`（唤醒 G）等。

### 3.2 `startm(pp, spinning, lockheld)`（`proc.go:3086–3176`）

给一个 P 安排一个 M 来运行：

1. 如果 `pp == nil`，从空闲 P 列表取一个；取不到就返回。
2. `mget()` 取空闲 M 链表里的 M；没有则 `newm(...)` 新建 OS 线程。
3. 设置 `nmp.nextp = pp`、`nmp.spinning = spinning`。
4. `notewakeup(&nmp.park)` 唤醒该 M（新建的 M 则从 `mstart` 开始跑）。

注意 `startm` 可能在**没有 P** 的情况下运行（写屏障禁止），因为它可能由 sysmon 调用；源码有 `//go:nowritebarrierrec` 标记。

### 3.3 `stopm()` / `mPark()`（`proc.go:3043` / `1998`）

`findRunnable` 找不到任何工作时：

```go
func stopm() {
    // 断言：没持锁、没持 P、不在 spinning
    lock(&sched.lock)
    mput(gp.m)          // M 放回全局空闲 M 链表
    unlock(&sched.lock)
    mPark()             // notesleep(&m.park)：阻塞在系统调用上
    acquirep(gp.m.nextp.ptr())  // 被唤醒后绑定 nextp
    gp.m.nextp = 0
}
```

`mPark` 用 `notesleep` 让 OS 线程真正睡眠，不消耗 CPU。

### 3.4 spinning → 非 spinning 的“delicate dance”

源码 `proc.go:3683–3718` 及文件头部第 85–103 行详细解释了竞态：

> 提交工作的模式：先入队，再 StoreLoad 屏障，再检查 `nmspinning`。
> 退出的模式：先减 `nmspinning`，再 StoreLoad 屏障，再检查所有工作来源。

`findRunnable` 在准备放 P 休眠前（第 3719–3787 行）：

1. 若 M 是 spinning：`mp.spinning = false`，`nmspinning--`。
2. **再次检查**全局队列、各 P 队列、idle GC、timer（用 `allpSnapshot`，因为此时即将失去 P，不能安全访问 `allp`）。
3. 发现工作：`acquirep` + 重新 `becomeSpinning()` + 回到 `top`。
4. 没工作：继续走 netpoll 或 `stopm()`。

`needspinning` 标志（第 3710–3715 行）解决另一个竞态：当这个线程发现工作但看到没有空闲 P 时，它设置一个标志，让其他正要放 P 的线程“代它”成为 spinning M，避免极端情况下的死锁/工作丢失。

### 3.5 `resetspinning()`（`proc.go:4084`）

当 spinning M 成功找到 G 并执行时，`schedule()` 调用它：

- 清 `m.spinning`，减 `nmspinning`。
- 如果还有等待的工作或空闲 P（`needspinning` 标志），再 `startm` 一个新的 spinning M。

## 4. 一次典型的唤醒时序

```
G1 执行 newproc 创建 G2
  └─ runqput(P1, G2, true)
  └─ wakep()
       ├─ nmspinning: 0 -> 1
       ├─ 取空闲 P2
       └─ startm(P2, spinning=true)
            ├─ mget() 取到空闲 M3（或 newm 新建）
            ├─ M3.nextp = P2, M3.spinning = true
            └─ notewakeup(M3.park)
                 └─ M3 唤醒 → mstart1 → acquirep(P2) → schedule()
                      └─ findRunnable() 从 P2 队列取 G2（或从 P1 偷）
                           └─ resetspinning() + execute(G2)
```

## 5. 为什么要区分 spinning 与 idle

- **idle M**（`sched.midle` 链表）：已经睡下，唤醒需要 OS 级 `notewakeup`，成本相对高。
- **spinning M**：已经醒着，正在 actively 找 G；它是对“未来可能有工作”的投机，代价是一点 CPU 空转，换来低延迟。

限制 spinning M 数量（`2*nmspinning < busy Ps`，见 `findRunnable` 第 3578 行）就是控制这个投机的成本。
