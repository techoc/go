# 01 GMP 模型与核心数据结构

## 1. 三个角色

`proc.go` 开头（第 24–34 行）就写明了调度器的职责与三个核心概念：

```go
// Goroutine scheduler
// The scheduler's job is to distribute ready-to-run goroutines over worker threads.
//
// The main concepts are:
// G - goroutine.
// M - worker thread, or machine.
// P - processor, a resource that is required to execute Go code.
//     M must have an associated P to execute Go code, however it can be
//     blocked or in a syscall w/o an associated P.
```

| 角色 | 全称 | 含义 | 关键字段所在位置 |
| --- | --- | --- | --- |
| G | goroutine | 一个待执行的任务，包含栈、PC/SP 现场、状态 | `runtime2.go:538` `type g struct` |
| M | machine | 操作系统线程（工作线程） | `runtime2.go:698` `type m struct` |
| P | processor | 执行 Go 代码所需的「上下文/资源」，持有本地运行队列、mcache 等 | `runtime2.go:864` `type p struct` |

关键约束：**M 必须绑定一个 P 才能执行 Go 代码**（能执行用户 goroutine），但 M 可以在没有 P 的情况下阻塞或陷入系统调用。

## 2. 为什么需要 P

如果只有 G 和 M（早期 Go 调度器），M 要从全局队列取 G，必须加锁，多核下锁竞争严重。引入 P 后：

1. 每个 P 有一个**本地运行队列**（`runq [256]guintptr` + `runnext`），绝大多数入队/出队无需全局锁。
2. P 还缓存了 `mcache`、`deferpool`、`goidcache`、GC 状态等，M 切换 P 时这些资源随 P 走，减少跨线程 contention。
3. 全局队列 `sched.runq` 只作为兜底和公平性补充。

### `p` 结构中的调度相关字段（`runtime2.go:864`）

```go
type p struct {
    id          int32
    status      uint32      // _Pidle / _Prunning / _Pgcstop / _Pdead
    schedtick   uint32      // 每次调度 +1
    syscalltick uint32      // 每次系统调用 +1
    sysmontick  sysmontick  // sysmon 上次观察到的 tick
    m           muintptr    // 绑定的 M（空闲时为 0）

    // 本地运行队列：无锁访问（仅 owner P 操作）
    runqhead uint32
    runqtail uint32
    runq     [256]guintptr
    runnext  guintptr       // 下一个“优先运行”的 G

    gFree gList             // 可复用的 _Gdead 的 G 链表
    ...
}
```

- `runq` 是**环形队列**，容量 256；`runqput`/`runqget` 只用原子 load/store head/tail，无锁。
- `runnext` 是一个特殊的“下一棒”槽位：当前 G 唤醒的 G 放这里，继承当前时间片，降低通信型 goroutine 的延迟（见 `runtime2.go:898–910` 注释）。
- `schedtick` 既是调度计数，也是 sysmon 判断「单个 G 运行太久」的依据；`findRunnable` 每 61 次调度检查一次全局队列（第 3504 行）。

### `g` 结构中的调度相关字段（`runtime2.go:538`）

```go
type g struct {
    stack       stack
    stackguard0 uintptr     // 栈增长/抢占触发点
    m           *m          // 当前绑定的 M
    sched       gobuf       // 保存的 PC/SP/BP 现场
    atomicstatus atomic.Uint32
    goid        uint64
    schedlink   guintptr    // 队列链接
    preempt     bool
    preemptStop bool
    ...
}
```

`gobuf`（`runtime2.go:303`）就是 G 的“寄存器上下文”：切换时把当前 PC/SP 存进 `g.sched`，恢复时 `gogo(&gp.sched)`。

### `m` 结构中调度相关的关键字段（`runtime2.go:698`）

- `g0 *g`：每个 M 自带的系统栈 goroutine，调度逻辑都跑在 g0 栈上。
- `curg *g`：当前正在执行的用户 goroutine。
- `p puintptr`：当前绑定的 P。
- `nextp puintptr`：被唤醒时准备绑定的 P。
- `spinning bool`：是否处于“自旋找活”状态。
- `park note`：M 休眠/唤醒用的 notification。

### 全局调度器 `schedt`（`runtime2.go:1026`）

`proc.go` 中的全局变量 `sched`（`schedt` 类型）维护全局状态：

- `sched.runq gQueue`：全局运行队列（需要 `sched.lock`）。
- `sched.nmspinning`：当前自旋 M 数量。
- `sched.npidle`：空闲 P 数量。
- `sched.midle`：空闲 M 链表。
- `sched.goidgen`：全局 goroutine ID 分配器（P 按批缓存）。
- `sched.gcwaiting`：是否有 GC 等待 STW。
- `sched.lastpoll`：上次 netpoll 时间（避免多个线程同时轮询）。

## 3. 三者关系图

```
                  全局队列 sched.runq (sched.lock 保护)
                            ^
                            | 溢出/批量迁移
   +--------+   acquirep   +--------+   execute    +--------+
   |   M    | -----------> |   P    | -----------> |   G    |
   |(线程)  | <----------- |(上下文) | <----------- |(任务)  |
   +--------+    releasep  +--------+   park/ready +--------+
       |                       |
     g0 栈                 本地 runq[256]
   (调度栈)                 + runnext
```

- M 与 P 是 1:1 绑定的（`acquirep`/`releasep`），但绑定可以变化。
- P 与 G 是 1:N 的关系：一个 P 的本地队列可以挂很多 G。
- M 与 G 也是 1:1（同一时刻一个 M 只能跑一个 G），但 `m.curg` 会随调度变化。

## 4. 初始化

`runtime.main`（`proc.go:152`）是 main goroutine 的入口，启动流程大致为：

1. `schedinit()`（`proc.go:859`）：初始化全局锁、栈、堆、GC、P 结构（`procresize` 由调用方完成）等。
2. `newm(sysmon, nil, -1)`：启动 sysmon 监控线程（第 176–180 行）。
3. `doInit(...)`：执行各包的 init 任务。
4. `gcenable()` 开启 GC。
5. `main_main()` 进入用户 `main` 包。

`mstart1()`（`proc.go:1930`）是每个新 M 的入口，最后调用 `schedule()` 进入永不返回的调度循环。

## 5. 一句话总结

> G 是任务，M 是线程，P 是“执行 Go 代码所需的资源与本地队列”。M 绑定 P 后循环执行 `schedule()`：从 P 的本地队列/全局队列/其他 P 偷取 G，找到就 `execute`，找不到就休眠。这个设计用本地队列换掉了大部分全局锁，是 Go 高并发调度可扩展性的基础。
