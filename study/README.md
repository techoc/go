# Go 调度器学习资料：从 `src/runtime/proc.go` 出发

本目录围绕 Go 运行时调度器核心文件 `src/runtime/proc.go` 展开，逐层讲解：

- GMP 模型与核心数据结构
- 调度循环（`schedule` → `findRunnable` → `execute`）
- G 的创建、阻塞、唤醒、让出与退出
- M 的启动、自旋（spinning）、休眠与唤醒
- 工作窃取、负载均衡与公平性
- sysmon、抢占与系统调用处理
- G 与 P 的状态机

> 说明：本文基于当前仓库（`master`，commit `6b5c4f5c45`）中的 `src/runtime/proc.go` 与 `runtime2.go` 编写。该版本较新，调度器 find 函数叫 `findRunnable`（旧版本常叫 `findrunnable`），部分字段和锁已经改用原子类型（如 `sched.nmspinning` 是 `atomic.Int32`）。文中的所有函数名、字段名、行号都来自当前源码，便于对照阅读。

## 阅读顺序建议

1. [01-gmp-model.md](01-gmp-model.md) —— 先建立 GMP 心智模型
2. [02-schedule-loop.md](02-schedule-loop.md) —— 核心调度循环
3. [03-goroutine-lifecycle.md](03-goroutine-lifecycle.md) —— G 的一生
4. [04-m-spinning-and-parking.md](04-m-spinning-and-parking.md) —— M 的自旋与休眠
5. [05-work-stealing-and-fairness.md](05-work-stealing-and-fairness.md) —— 工作窃取与公平性
6. [06-sysmon-and-preemption.md](06-sysmon-and-preemption.md) —— 监控线程与抢占
7. [07-state-machines.md](07-state-machines.md) —— G / P 状态机速查

## 一句话总览

> Go 调度器的目标：把「就绪运行的 goroutine（G）」分发到「工作线程（M）」上，M 必须持有一个「处理器（P）」才能执行 Go 代码；每个 P 有自己的本地运行队列，减少锁竞争，全局队列和 work-stealing 负责兜底与负载均衡；调度循环在 `schedule()` 中永不返回，G 通过 `mcall`/`gogo` 在 g0 栈与用户栈之间切换。
