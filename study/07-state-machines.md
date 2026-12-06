# 07 G / P 状态机速查

## 1. G 状态（来源：`runtime2.go:37–119`）

| 状态 | 值 | 含义 |
| --- | --- | --- |
| `_Gidle` | 0 | 刚分配，还未初始化 |
| `_Grunnable` | 1 | 在运行队列中，等待被调度 |
| `_Grunning` | 2 | 正在 M 上执行用户代码；有 M 绑定 |
| `_Gsyscall` | 3 | 正在执行系统调用，M 可能没有 P |
| `_Gwaiting` | 4 | 阻塞在 runtime（channel / timer / netpoll / mutex 等） |
| `_Gdead` | 6 | 未使用，可被复用或回收 |
| `_Gcopystack` | 8 | 栈正在迁移 |
| `_Gpreempted` | 9 | 因 suspendG 抢占而自我停止，类似 `_Gwaiting` |

`_Gscan`（0x1000）是一个**位标志**，与上述状态组合（如 `_Gscanrunnable`、`_Gscanwaiting`），表示 GC 正在扫描该 G 的栈；`_Gscanrunning` 用于短暂阻止其他线程扫描正在运行的 G 的栈。

### 典型转换

```
_Gidle ──newproc1──► _Grunnable ──execute──► _Grunning
                          ▲                    │
                          │                    ├─ gopark ──► _Gwaiting ──ready──┐
                          │                    │                                │
                          │                    ├─ Gosched/抢占 ────────────────┤
                          │                    │                                │
                          │                    ├─ entersyscall ──► _Gsyscall    │
                          │                    │         exitsyscall ───────────┤
                          │                    ▼                                │
                          └────────────── goschedImpl ◄──────────────────────────┘
                                                 │
                                          goexit0 ▼
                                             _Gdead ──gfget──► _Grunnable
```

状态切换都用 `casgstatus`（`proc.go:1298`）及其变体（`casGToWaiting`、`casGToPreemptScan` 等），在 CAS 前后会处理 trace 事件和 `_Gscan` 位。

## 2. P 状态（来源：`runtime2.go:125–162`）

| 状态 | 含义 |
| --- | --- |
| `_Pidle` | 空闲，不属于任何 M，在 idle 链表中 |
| `_Prunning` | 被 M 持有，正在运行 Go 代码 |
| `_Psyscall_unused` | 已废弃（历史状态） |
| `_Pgcstop` | 因 STW 暂停，由某个 M 持有 |
| `_Pdead` | 不再使用（GOMAXPROCS 调小） |

### 典型转换

```
                     acquirep (wirep)
   _Pidle ───────────────────────────────► _Prunning
     ▲                                        │
     │ pidleput                               │ releasep
     │                                        ▼
     └──────────────────────────────────── _Pidle
                                              │ gcstopm (STW)
                                              ▼
                                          _Pgcstop ──startTheWorld──► _Pidle
                                              │
                                              │ procresize 缩小
                                              ▼
                                           _Pdead
```

- `acquirep`（`proc.go:6368`）→ `wirep`（`proc.go:6405`）：断言 P 是 `_Pidle`，设置 `m.p`、`p.m`、`p.status = _Prunning`。
- `releasep`（`proc.go:6433`）：断开 M 和 P，`pidleput` 把 P 放回 idle 列表。
- `gcstopm`（`proc.go:3347`）：STW 时把 P 置 `_Pgcstop`，M 休眠，GC 结束后恢复。

## 3. 关键函数与状态对照表

| 函数 | 触发的状态变化 |
| --- | --- |
| `newproc1` | `_Gdead → _Grunnable` |
| `execute` | `_Grunnable → _Grunning` |
| `gopark / park_m` | `_Grunning → _Gwaiting` |
| `ready / goready` | `_Gwaiting → _Grunnable` |
| `goschedImpl` | `_Grunning → _Grunnable` |
| `preemptPark` | `_Grunning → _Gscan|_Gpreempted` |
| `goexit0 / gdestroy` | `_Grunning → _Gdead` |
| `reentersyscall` | `_Grunning → _Gsyscall` |
| `exitsyscall` | `_Gsyscall → _Grunning` 或 `_Gsyscall → _Grunnable` |
| `acquirep / wirep` | `_Pidle → _Prunning` |
| `releasep / pidleput` | `_Prunning → _Pidle` |
| `gcstopm` | `_Prunning → _Pgcstop` |
| `procresize` | 增减 P，`_Pdead` |

## 4. 调试提示

- `GODEBUG=schedtrace=1000`：每秒打印调度器状态（P/M/G 数量、runq 长度等），对应 `schedtrace`（`proc.go:7017`）。
- `GODEBUG=scheddetail=1`：配合 `schedtrace` 输出每个 P/M 的详细信息。
- `go tool trace`：结合 `trace.GoStart/GoPark/GoUnpark/GoPreempt` 等事件（在 `execute`、`park_m`、`ready`、`goschedImpl` 中埋点）可视化 G 的生命周期。
- 源码中断言很多：遇到 `throw("...")` 通常意味着违反了调度器的不变量（如 `stopm holding locks`、`schedule: spinning with local work`），这些 throw 语句本身就是理解设计约束的好线索。
