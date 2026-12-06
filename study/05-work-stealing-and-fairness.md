# 05 工作窃取、负载均衡与公平性

## 1. 两级运行队列

| 队列 | 位置 | 同步方式 | 用途 |
| --- | --- | --- | --- |
| 本地运行队列 | `p.runq[256]` + `p.runnext` | 无锁（仅 owner P）；窃取时原子/CAS | 快路径，局部性 |
| 全局运行队列 | `sched.runq`（`gQueue`） | `sched.lock` | 兜底、公平性、批量迁移 |

`runqput(pp, gp, next)`（`proc.go:7596`）:

- `next=true` → 放入 `pp.runnext`，CAS 更新；如果旧的 runnext 非空，把旧的挤进普通队列。
- `next=false` → 放 `runq` 环形队列尾部；满了走 `runqputslow`：把本地队列一半的 G 批量搬到全局队列。

`runqget(pp)`（`proc.go:7716`）:

- 先取 `runnext`（`inheritTime=true`）。
- 再从 `runqhead` 取；head/tail 用原子操作，允许其他 P 并发窃取。

## 2. 工作窃取 `stealWork`

源码：`proc.go:3889–3958`

```go
func stealWork(now int64) (gp *g, inheritTime bool, rnow, pollUntil int64, newWork bool) {
    const stealTries = 4
    for i := 0; i < stealTries; i++ {
        stealTimersOrRunNextG := i == stealTries-1
        for enum := stealOrder.start(cheaprand()); !enum.done(); enum.next() {
            p2 := allp[enum.position()]
            if pp == p2 { continue }
            ...
            if !idlepMask.read(enum.position()) {
                if gp := runqsteal(pp, p2, stealTimersOrRunNextG); gp != nil {
                    return gp, false, now, pollUntil, ranTimer
                }
            }
            ...
        }
    }
    return nil, false, now, pollUntil, ranTimer
}
```

要点：

- **最多 4 轮**尝试，每轮用 `stealOrder.start(cheaprand())` 生成随机遍历顺序，避免所有空闲 P 都从同一个 P 偷。
- 跳过 idle P（`idlepMask`）——没必要从没有 G 的 P 偷。
- 最后一轮（`stealTimersOrRunNextG == true`）才检查其他 P 的 timer 和 `runnext`；`runnext` 是最后手段，因为它可能是刚被唤醒、马上要运行的 G。
- 运行其他 P 的 timer 可能让一批 G 就绪并进入**那个 P** 的本地队列，所以偷 timer 后先 `runqget(pp)` 看看自己队列有没有新活（第 3932 行）。

`runqsteal`（`proc.go:7846`）从目标 P 的队列**尾部**偷走一部分（通常是一半），偷走后自己的 G 继承新时间片（`inheritTime=false`）。

## 3. 全局队列的公平性

### 3.1 每 61 次调度看一次全局队列

`findRunnable` 第 3501–3511 行：

```go
// Check the global runnable queue once in a while to ensure fairness.
// Otherwise two goroutines can completely occupy the local runqueue
// by constantly respawning each other.
if pp.schedtick%61 == 0 && !sched.runq.empty() {
    ...
}
```

场景：两个 G 通过 channel 通信，A 唤醒 B（`runnext=B`），B 唤醒 A（`runnext=A`），一直霸占本地 `runnext`，全局队列里的 G 永远得不到运行。每 61 次强制看一次全局队列打破这个循环。

### 3.2 `goschedImpl` 把 G 放回全局队列

`Gosched()` 和抢占路径把 G 放到**全局队列尾部**（`globrunqput`），而不是本地队列，这本身就是一种“重新排队”的公平策略。

### 3.3 批量获取全局队列

`globrunqgetbatch(n)`（`proc.go:7411`）:

```go
n = min(n, sched.runq.size, sched.runq.size/gomaxprocs+1)
gp = sched.runq.pop()
for ; n > 0; n-- {
    q.pushBack(sched.runq.pop())
}
```

- 取一个 G 立即运行，其余批量转移到本地队列。
- 限制 `size/gomaxprocs+1`，防止某个 P 一次搬走太多，造成新的不均衡。

## 4. `runnext` 的双刃剑

`runnext` 的设计目的（`runtime2.go:898–910` 注释）：

> 当前 G 唤醒的 G 放在这里，继承当前时间片，使一组通信/等待模式的 G 作为一个单元调度，消除巨大的调度延迟。

但它也带来饥饿风险，所以有两道保护：

1. `runqput` 中若 `!haveSysmon && next`，强制 `next=false`（第 7597–7607 行）——没有 sysmon 抢占时，避免 ping-pong 饿死别人。
2. sysmon 的 `retake` 把“共享同一时间片的一串 runnext G”当作长运行段抢占（`proc.go:6765–6768` 注释）。

## 5. 负载均衡总结

```
新 G ──► 当前 P.runnext ──► 本地 runq ──(满)──► 全局队列
                                  │
                                  │ 其他 P 空闲时
                                  ▼
                            work stealing (尾部偷一半)
```

- **局部性优先**：G 尽量留在创建它的 P 上（缓存友好）。
- **无锁快路径**：本地队列操作不需要全局锁。
- **兜底与公平**：全局队列 + 每 61 次检查 + 批量迁移。
- **负载均衡**：随机化 work stealing，偷一半而不是一个，快速收敛。
