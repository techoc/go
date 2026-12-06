# 06 sysmon、抢占与系统调用处理

## 1. sysmon 是什么

`sysmon`（`proc.go:6595`）是 Go 程序启动时（`runtime.main` 第 176–180 行）创建的一个特殊 M 上运行的监控 goroutine，它**不绑定 P**，独立运行，负责：

- 抢占运行时间过长的 G；
- 收回长时间处于系统调用的 P；
- 触发强制 GC；
- 更新 GOMAXPROCS（新版特性）；
- 输出 `schedtrace` 调试信息；
- 处理 faketime 等。

它用 `usleep` 周期性醒来，间隔从 20µs 开始，最长 10ms（依据是否有工作动态调整）。

## 2. 抢占：`retake` + `preemptone`

### `forcePreemptNS = 10ms`（`proc.go:6735`）

```go
const forcePreemptNS = 10 * 1000 * 1000 // 10ms
```

### `retake(now)`（`proc.go:6739–6834`）

对每个处于 `_Prunning` 的 P：

```go
schedt := int64(pp.schedtick)
if int64(pd.schedtick) != schedt {
    pd.schedtick = uint32(schedt)
    pd.schedwhen = now          // 新调度段，记录开始时间
} else if pd.schedwhen+forcePreemptNS <= now {
    preemptone(pp)              // 同一个 schedtick 超过 10ms -> 抢占
    sysretake = true
}
```

- 用 `pp.schedtick` 判断“是否有新 G 开始运行”；`execute` 在新时间片时 `schedtick++`。
- 若 `schedtick` 不变且超过 10ms，说明一个 G（或一串 `runnext` G）持续运行，调用 `preemptone(pp)` 设置抢占标记。

### `preemptone(pp)`（`proc.go:6975`）

- 设置 `gp.preempt = true`，并把 `gp.stackguard0` 设为 `stackPreempt`。
- 下次函数序言检查栈保护时会触发 `morestack`，发现是抢占请求后切到 g0 栈调用 `gopreempt_m`（`proc.go:4424`）→ `goschedImpl(gp, true)`，G 被放回全局队列。
- 对不在安全点的 G，Go 1.14+ 还支持**异步抢占**：发送信号打断线程，在 `asyncSafePoint` 处执行抢占（见 `preemptPark` `proc.go:4431`，`gp.asyncSafePoint` 相关逻辑）。

## 3. 系统调用的 P 回收

### 进入系统调用

`entersyscall` / `reentersyscall`（`proc.go:4822` / `4688`）:

- G 状态置 `_Gsyscall`，`pp.syscalltick++`，P 记入 `m.oldp`。
- M 进入内核，**暂时仍持有 P**；此后 M 不得再碰该 P，sysmon 可以在系统调用过久时把它抢走。注意当前版本 `_Psyscall_unused` 已是废弃状态（`runtime2.go:143`），P 不会有专门的“syscall 态”。

### sysmon 回收

`retake` 的后半段（第 6782–6825 行）：

```go
// 尝试阻止 P 的线程从系统调用返回时继续使用它
thread, ok := setBlockOnExitSyscall(pp)
if !ok { goto done }

// 如果 P 在系统调用中超过一个 sysmon tick（至少 20µs）
if syst := int64(pp.syscalltick); !sysretake && int64(pd.syscalltick) != syst {
    pd.syscalltick = uint32(syst)
    pd.syscallwhen = now
    thread.resume()
    goto done
}
...
// 抢走 P 并交给其他 M
thread.takeP()
thread.resume()
handoffp(pp)
```

- `setBlockOnExitSyscall` 暂时阻止正在 syscall 的 M 退出时重新拿到 P（通过 `_Gscan` 位冻结状态）。
- 满足条件时 `thread.takeP()` 抢走 P，`handoffp(pp)`（`proc.go:3182`）把 P 交给另一个 M 运行。
- 原 M 从 syscall 返回时，`exitsyscall`（`proc.go:4968`）发现 P 没了，就把 G 变成 `_Grunnable` 入全局队列，自己进入 `stopm`/调度循环。

**意义**：一个 G 做阻塞系统调用时，不会浪费一个 P，其他 G 可以继续用这个 P 运行。

## 4. `handoffp` 的决策

`proc.go:3182–3248`，当 M 释放 P（系统调用、锁定等）时调用：

1. 本地/全局队列有 G → `startm(pp, false, false)` 立即找 M 运行。
2. 有 trace 工作或 GC worker → 同样立即启动 M。
3. 没有 spinning/idle M → 启动一个 spinning M（`nmspinning` CAS 0→1）。
4. 正在 STW → P 置 `_Pgcstop`，通知 GC。
5. 其他情况 → P 放 idle 列表，必要时 `wakeNetPoller(when)` 设置定时器唤醒。

## 5. 与抢占相关的 G 字段（`runtime2.go:580–587`）

```go
preempt       bool // 抢占信号，与 stackguard0 = stackPreempt 重复
preemptStop   bool // 抢占时切换到 _Gpreempted，而非只是重新调度
preemptShrink bool // 在同步安全点收缩栈
asyncSafePoint bool // 停在异步安全点（栈上可能有缺少精确指针信息的帧）
```

## 6. 时间线小结

```
t=0     G 开始运行，schedtick=N
t=10ms  sysmon.retake 发现 schedtick 未变且超时
        → preemptone: gp.preempt=true, stackguard0=stackPreempt
t=10ms+ G 函数序言触发 morestack → gopreempt_m → goschedImpl
        → G 入全局队列，M 调用 schedule() 跑别的 G
```

这就是 Go 避免“一个死循环 goroutine 霸占 CPU”的机制；配合 02 篇的 `runnext` 公平性保护，共同保证调度公平。
