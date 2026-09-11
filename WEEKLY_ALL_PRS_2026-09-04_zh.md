# simpler —— 全部合入 PR（2026-09-04 ~ 2026-09-10）

窗口内合入的所有 PR 完整清单（内部 + 面向用户）。
`用户可见` ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-09-04.md` 中。
Size = `+added/-deleted, N files`。

## 总览

| PR | 标题 | 分类 | 用户可见 |
| --- | --- | --- | :---: |
| [#2166](https://github.com/hw-native-sys/simpler/pull/2166) | Normalize onboard CANN worker scheduling policy | 平台 / worker 生命周期 | ✓ |
| [#2137](https://github.com/hw-native-sys/simpler/pull/2137) | Order A2/A3 worker return after fast-path close | 平台 / worker 生命周期 | ✓ |
| [#2115](https://github.com/hw-native-sys/simpler/pull/2115) | Provide SDMA workspace on simulator | 平台 / worker 生命周期 | ✓ |
| [#2124](https://github.com/hw-native-sys/simpler/pull/2124) | Give the hbg async wait list an empty state at boot | 调度 / 运行时 | ✓ |
| [#2159](https://github.com/hw-native-sys/simpler/pull/2159) | hbg gives in-graph tasks their own compact state array | 调度 / 运行时 | — |
| [#2144](https://github.com/hw-native-sys/simpler/pull/2144) | hbg in-graph early-dispatch prerequisites | 调度 / 运行时 | — |
| [#2130](https://github.com/hw-native-sys/simpler/pull/2130) | hbg unifies the task progress byte into a state enum | 调度 / 运行时 | — |
| [#2119](https://github.com/hw-native-sys/simpler/pull/2119) | Rename A5 HBG Resolver to Scheduler | 调度 / 运行时 | — |
| [#2070](https://github.com/hw-native-sys/simpler/pull/2070) | Elide A5 terminal releases after orchestration | 性能 | — |
| [#2105](https://github.com/hw-native-sys/simpler/pull/2105) | Skip the empty Tier-0 staging order in the a5 dispatch loop | 性能 | — |
| [#2009](https://github.com/hw-native-sys/simpler/pull/2009) | Reduce redundant TMR WAIT edges with bounded bitmap | 性能 | ✓ |
| [#2149](https://github.com/hw-native-sys/simpler/pull/2149) | Cut the per-argument host cost of an L3 dispatch | 性能 / Python API | ✓ |
| [#2131](https://github.com/hw-native-sys/simpler/pull/2131) | Publish `simpler.trace` for a caller's own host spans | DFX / 主机 trace | ✓ |
| [#2128](https://github.com/hw-native-sys/simpler/pull/2128) | Make `[STRACE]` the only host-side timeline format | DFX / 主机 trace | ✓ |
| [#2152](https://github.com/hw-native-sys/simpler/pull/2152) | Place device records on the Host timeline by span containment | DFX / 主机 trace | ✓ |
| [#2099](https://github.com/hw-native-sys/simpler/pull/2099) | Dispatch-correlated same-host multi-rank swimlane timeline | DFX / 泳道 | ✓ |
| [#2127](https://github.com/hw-native-sys/simpler/pull/2127) | Unify chip-swimlane scheduler schema | DFX / 泳道 | ✓ |
| [#2104](https://github.com/hw-native-sys/simpler/pull/2104) | Profile A5 HBG AICore scheduler | DFX / 泳道 | ✓ |
| [#2154](https://github.com/hw-native-sys/simpler/pull/2154) | Recover DFX buffer starvation per lane, not globally | DFX / 采集器 | ✓ |
| [#2153](https://github.com/hw-native-sys/simpler/pull/2153) | Fix profiler collector wakeup on quiesce | DFX / 采集器 | ✓ |
| [#2126](https://github.com/hw-native-sys/simpler/pull/2126) | Make the DFX collectors resident across runs | DFX / 采集器 | — |
| [#2148](https://github.com/hw-native-sys/simpler/pull/2148) | Bound the DFX pop gate when the host never opens the freeze | DFX / 采集器 | — |
| [#2161](https://github.com/hw-native-sys/simpler/pull/2161) | Resolve prepare-phase DFX config from the run's own CallConfig | DFX / 采集器 | — |
| [#2158](https://github.com/hw-native-sys/simpler/pull/2158) | Give the sim base the same shared-collector bracket as onboard | DFX / 采集器 | — |
| [#2135](https://github.com/hw-native-sys/simpler/pull/2135) | Emit the host_build_graph dep_gen graph where it is captured | DFX / dep_gen | ✓ |
| [#2139](https://github.com/hw-native-sys/simpler/pull/2139) | Standalone Qwen3 HBG decode benchmark | 示例 / 测试 | ✓ |
| [#2129](https://github.com/hw-native-sys/simpler/pull/2129) | Standalone Qwen3 TMR decode benchmark | 示例 / 测试 | ✓ |
| [#2142](https://github.com/hw-native-sys/simpler/pull/2142) | A dense-fanin scene test and benchmark case | 示例 / 测试 | ✓ |
| [#2132](https://github.com/hw-native-sys/simpler/pull/2132) | Bind the a2a3 hbg dep_gen test to its own output dir | 示例 / 测试 | — |
| [#2155](https://github.com/hw-native-sys/simpler/pull/2155) | Bump pinned pto-isa to 5a4f74cb | 构建 · CI | — |
| [#2123](https://github.com/hw-native-sys/simpler/pull/2123) | Bump pinned pto-isa to a8040450 | 构建 · CI | — |
| [#2169](https://github.com/hw-native-sys/simpler/pull/2169) | Adopt shared documentation theme | 文档 | — |
| [#2140](https://github.com/hw-native-sys/simpler/pull/2140) | Align runtime documentation with current APIs | 文档 | — |
| [#2143](https://github.com/hw-native-sys/simpler/pull/2143) | Align worker guide and build comments with source | 文档 | — |
| [#2141](https://github.com/hw-native-sys/simpler/pull/2141) | Correct the dep_gen schema claim and the pool-rebuild contract | 文档 | — |
| [#2117](https://github.com/hw-native-sys/simpler/pull/2117) | State that the device log threshold is fixed at device init | 文档 | — |

共 36 个 PR；其中 18 个用户可见 —— #2166 #2137 #2115 #2124 #2009 #2149 #2131
#2128 #2152 #2099 #2127 #2104 #2154 #2153 #2135 #2139 #2129 #2142。它们在精选
文档中构成 16 条条目，因为 #2127+#2104 与 #2139+#2129 各自合并为一条。

## 平台 / worker 生命周期

### [#2166](https://github.com/hw-native-sys/simpler/pull/2166) Fix: normalize onboard CANN worker scheduling policy · `+171/-0, 7f` · ✓

在 `simpler_aicpu_exec` 的亲和性关卡之后，把活跃的 A2/A3 CANN worker 设为
`SCHED_OTHER`、优先级 0，若策略已匹配则跳过设置。持续的 FIFO 轮询可能耗尽实时 CPU
预算，在双槽 decode 期间产生周期性卡顿。覆盖 TMR 的编排与调度 worker 以及 HBG 的
调度 worker，syscall 失败时按已加载的运行时 SO 各警告一次，并补充了可索引的排障文档。

### [#2137](https://github.com/hw-native-sys/simpler/pull/2137) Fix: order A2/A3 worker return after fast-path close (supersedes #2133) · `+864/-181, 21f` · ✓

把 EXIT 应答与"允许返回"分开，在 `teardown_gates[]` 数组中发布每核的 GM 返回门
（Handshake 保持 64 字节，A5 布局不受影响）。退休改为按拥有该核的线程执行，而不是
挂在全线程完成闩上——有八条 `return -1` 路径会绕过那个闩，而在 worker 阻塞于门上的
情况下，这会代价升级为一次设备复位。应答改为非阻塞轮扫，使每个核只因自身的沉默被
判定。四项实测后续优化把 teardown 降到约 33.5 µs：每轮关闭只 drain 一次、不再重读
COND、用一次 `memset` 复位门、以 relaxed 而非 release 语义发布。仅 A2/A3；A5 保持
自己的退出协议。

## 调度 / 运行时

### [#2124](https://github.com/hw-native-sys/simpler/pull/2124) Fix: give the hbg async wait list an empty state at boot · `+172/-0, 7f` · ✓

`SchedulerState` 位于 arena 的 device-only 区，没有构造函数在其上运行，且
DeviceRunner 跨运行复用该缓冲。`AsyncWaitList` 没有初始化器，于是残留的 `count` 让
`poll_and_complete` 读越界（从故障寄存器重建出的值为 58995 / 59123 / 65536，而边界
是 64），残留的 `busy` 则会滞留延迟完成。在两个架构副本中恢复 `reset_for_reuse()`，
在队列初始化器旁调用。#2095 只是让这个潜伏缺陷显形——它把 `count` 移到了一个非零的
arena 偏移上。Fixes #2121。

### [#2159](https://github.com/hw-native-sys/simpler/pull/2159) Refactor: hbg gives in-graph tasks their own compact state array · `+180/-151, 17f` · —

`GraphExecution` 现在在其存储尾部携带一个每 task 一字节的 `ChipTaskState` 数组——与
共享内存 task header 给 GLOBAL task 的形状相同——于是两类 task 用同一方式回答就绪性，
不再以 320 字节步长穿过正被完成路径写操作失效的 64 字节 slot。
`ChipTaskSlotState::task_state` 与 `mark_completed` 一并移除。这是把 publish chain
接到 in-graph task 上的最后一项前置条件；本身不开启任何 early dispatch。

### [#2144](https://github.com/hw-native-sys/simpler/pull/2144) Add: hbg in-graph early-dispatch prerequisites — recorded verdicts and a sorted CSR · `+633/-52, 12f` · —

把 early-dispatch 的资格判定移到录制期（`ED_FLAG_CANDIDATE` / `ED_FLAG_TRACKED`
按录制形状判定一次），并修复了 body 内部的隐式 allocation 未带标记进入录制、从而
让每个消费者失去资格的问题。候选者的 CSR 行按生产者索引升序排序，使行尾成为最深的
生产者，`graph_first_unmet_producer` 从行尾开始扫描并带可续扫游标——这补完了 #1924
的 in-graph 对应部分。在 publish chain 接通之前不产生任何效果。

### [#2130](https://github.com/hw-native-sys/simpler/pull/2130) Refactor: hbg unifies the task progress byte into a sequential state enum · `+420/-251, 26f` · —

把 `record_published_blocks` 拆为 `account_published_blocks`（在一批 token 写之前）
与 `seal_ed_publish_list`（在 flush 之后），从而由构造保证
`PUBLISHED < token < FIN < COMPLETED`，不再依赖"用位包含语义的 fetch_or 兼作单调
取最大值"。该字节随之变成用普通 store 写入的 `ChipTaskState`。撤销了
`stage_consumer_blocks` 中记录的 #1326 / #1329 时序约束。TMR 不受影响。

### [#2119](https://github.com/hw-native-sys/simpler/pull/2119) Refactor: rename A5 HBG Resolver to Scheduler · `+521/-516, 37f` · —

在状态、辅助函数、常量与测试中统一使用 `Scheduler` 指代 A5 HBG 的 AICore worker
角色。chip-swimlane 的 task 与 schedule 计时等级按角色命名，其数值与磁盘 schema 保持
不变。无行为变化。

## 性能

### [#2009](https://github.com/hw-native-sys/simpler/pull/2009) Update: reduce redundant TMR WAIT edges with bounded bitmap · `+2644/-46, 23f` · ✓

在两个架构上为每个 task 发布一个冻结的 64 位 WAIT 可达闭包，移除窗口内的冗余就绪边，
窗口外的边保守保留，保留与 pin 释放记账不变。位图与 sequence 在准备阶段一并打上，
因此发布前失败的 submit 携带的是空位图而非上一代的残留。新增 `wait_reduction_sim`
工具，并记录 BL=64 的选型决策（BL=128/256 暂缓）以及模拟器
`estimated_*_removed` 列约 10 倍的高估。代价为每 slot 16 B，默认 ring 下 1 MiB。

### [#2149](https://github.com/hw-native-sys/simpler/pull/2149) Update: cut the per-argument host cost of an L3 dispatch · `+618/-144, 8f` · ✓

移除四项互相独立的每参数开销：remote-sidecar 记账改为只覆盖前缀而非每次
`add_tensor`；已注册 allocation 的 descriptor 冻结一次；`BufferDescriptor.tensor()`
在一次绑定跨界内完成 wire `Tensor` 的构造与校验，而非四次；三趟 Python provenance
遍历合并为一次原生的 `ProvenanceTable.check_dispatch()`。同时修复了一个 `uint32`
后缀乘积回绕、放行超宽连续 view 的缺陷。

### [#2070](https://github.com/hw-native-sys/simpler/pull/2070) Update: elide A5 terminal releases after orchestration · `+444/-53, 10f` · —

编排到达终止边界后，通过在既有同步释放边界上的共享 drain-or-elide 辅助函数，丢弃
每 task 的延迟释放。编排成功与失败都会发布终止标志，因为后续提交不可能消费被回收的
容量。异步容量 drain 因不观察该标志而保持精确释放。仅 A5。

### [#2105](https://github.com/hw-native-sys/simpler/pull/2105) Perf: skip the empty Tier-0 staging order in the a5 dispatch loop · `+46/-13, 4f` · —

即便程序中没有 `requires_sync_start()` 的 task，`dispatch_ready_tasks` 每轮迭代仍会
探测六种 Tier-0 shape/phase 组合（实测每轮 12.6 次 pop 原子操作）。在
`prepare_task()` 中置位的 release/acquire `sync_task_seen` 闩可跳过它们。在 a5 的
DSv4-Pro decode attention 上相对安慰剂对照臂约 1–2%。a2a3/TMR 与两个 HBG 运行时具有
相同结构，留待后续。

## DFX / 主机 trace

### [#2131](https://github.com/hw-native-sys/simpler/pull/2131) Feature: publish `simpler.trace` for a caller's own host spans · `+689/-16, 8f` · ✓

在 `_emit_host_span` 之上提供三个名字的公开接口（`span`、`enabled`、`producer`），
由构造保证三条性质：一个时钟（新增 `_monotonic_now_ns` 绑定，85 ns 对 Python 的
134 ns）、一个命名空间（`ext.<producer>.`）、一个开关
（`unified_log_host_span_enabled()`）。装饰 `async def` 会得到协程包装，因此计时的
是函数体而非协程创建。刻意不提供 `instant()`，也不从 argv 推导 producer 名。

### [#2128](https://github.com/hw-native-sys/simpler/pull/2128) Refactor: make `[STRACE]` the only host-side timeline format · `+912/-564, 23f` · ✓

`host_build_graph` 的 bind segment 变为 depth 2 的 `chip.run.bind.<segment>` span，
撤下第二套 `bind phase=` `LOG_TIMING` 格式、它的正则以及 44 行 span 合成代码。一次
bind 即 `(pid, inv)`，因此 `hbg_bind_phases` 少了 100 行 rank/round 推断以及
`--rounds`/`--ranks` 两个选项。两个死掉的 `HostPhaseKind` 一并移除。
`tests/ut/py/test_host_timing_is_strace_only.py` 以自带正向对照的方式固化该不变式。

### [#2152](https://github.com/hw-native-sys/simpler/pull/2152) Place device records on the Host timeline by span containment · `+2380/-760, 17f` · ✓

`containment.py` 取代 `clock_correlation.py`：定位来自本就包住下一层的 Host span，
其富余宽度以 `slack_ns` 发布——是实测值，所以可能偏松但绝不会错。由于这条链上的
span 由平台而非 runtime 发出，跨 Rank 合并不再借道 host_build_graph 的时钟标定，
两道门（level-4 要求与"标定成功"）一并删除，改为报告 `cross_rank_uncertainty_ns`。
`dispatch_identity.json` 新增 `host_pid`，这是唯一能区分同一 group 内成员的 key。
单文件路径旁边没有 Host 日志可依托，因此 host_build_graph 的单文件 capture 退到
`causal_composite`，接缝标为 `cross_domain_gap_unknown` 而不再由锚点定位。跨主机的
Rank 仍被拒绝。Refs #2134。

## DFX / 泳道

### [#2099](https://github.com/hw-native-sys/simpler/pull/2099) Feature: add dispatch-correlated same-host multi-rank swimlane timeline · `+1928/-118, 33f` · ✓

为每个诊断项提供 per-dispatch 的 `rank<N>/d<M>/` 输出目录（此前固定文件名导致 N 个
子进程互相覆盖），父身份经 L3 mailbox 传入 `dispatch_identity.json` sidecar，并为
`swimlane_converter` 增加带 `--dispatch` / `--dispatch-id` 的目录模式。时钟锚点改由
显式的 `CallConfig.capture_clock_anchors` 字段请求，而非解析输出目录推断。同时修复
L3 资源子进程 argv 丢失父进程诊断项选择的问题——此前一次 L3 chip-swimlane 运行会通过
却不写任何产物。

### [#2127](https://github.com/hw-native-sys/simpler/pull/2127) Support: unify chip-swimlane scheduler schema · `+1840/-464, 33f` · ✓

把 A2/A3 与 A5 的 Scheduler 记录 ABI 移入各自架构树，同时保留其线上布局契约，并在
schema 版本 1 下共享仅主机侧的 JSON 序列化。固定扩展槽位作为 section 名的来源，每次
常驻采集器运行时重置，由链接进来的运行时选择其发布方。转换器仍兼容旧版与部分
Scheduler 产物。

### [#2104](https://github.com/hw-native-sys/simpler/pull/2104) Add: profile A5 HBG AICore scheduler · `+1231/-259, 17f` · ✓

通过 chip-swimlane 扩展契约发布 AICore Scheduler 的 task 计时与 phase 记录，按
profiling 等级门控，使低等级不承担 phase 开销。在 post-DONE 失败时保持完成计数不变式，
并按 scheduler 数量确定空闲活动存储的大小。在 A5 仿真 CI 中覆盖所有 scheduler
profiling 等级与多根 DAG。

## DFX / 采集器

### [#2154](https://github.com/hw-native-sys/simpler/pull/2154) Refactor: recover DFX buffer starvation per lane, not globally · `+570/-768, 26f` · ✓

lane 缓冲耗尽后的恢复会升级为全局 stop-the-world 冻结，于是一个干涸的 lane 会扰动一
次测量的每一行。现在由持有该 lane 的 drain shard 维护一个重试列表——`process_entry`
报告任何补给不足的位点，每轮扫描后重试——从而恢复了"drain 热路径独占所有运行时
`free_queue` 发布"这一已写入文档的不变式，并让每条 recycled lane 在运行时严格 SPSC。
`args_dump` 按 lane 保留其 arena 保护。记录了相对 #997 的取舍，以及 #1313 宣称的
`enable_dfx_backpressure` 开关从未真正存在。Fixes #2147。

### [#2153](https://github.com/hw-native-sys/simpler/pull/2153) Fix profiler collector wakeup on quiesce · `+153/-13, 5f` · ✓

在发布 quiesce 或 stop 状态后唤醒就绪队列的消费者，控制谓词保持电平触发，并将通知与
shard 等待互斥量同步以避免丢失唤醒。新增一个 `PerThreadModule` 用例，在每条活跃
shard 上放一个采集器并对两条控制路径计时——注入单 shard 收窄后它报告 quiesce 89.9 ms、
stop 100.0 ms，而 `SingleShardModule` 的用例仍是绿的。

### [#2126](https://github.com/hw-native-sys/simpler/pull/2126) Refactor: make the DFX collectors resident across runs · `+785/-122, 23f` · —

五个主机侧采集器现在每个 worker 初始化一次、在 `finalize_device` 释放，不再每次运行
重建五块共享内存区及其线程集。`quiesce()` 通过两阶段 epoch 握手提供 stop() 原有的
drain 保证；`begin_run()` 丢弃每次运行的状态，包括设备侧记录计数器（残留的计数器会
让 dep_gen 完全跳过导出）；runner 记住 core 与 AICPU 线程数，在后续运行不同时重建。
新增 `dfx/residency` 场景测试。

### [#2148](https://github.com/hw-native-sys/simpler/pull/2148) Fix: bound the DFX pop gate when the host never opens the freeze · `+56/-3, 2f` · —

`wait_for_free_queue_entry` 唯一的放弃点是 `pop_freeze_barrier`，而冻结标志未置位时
它会立刻返回——于是一个在应答 leader 信号前就死掉的主机，会让该 lane 一直自旋到 OS
op-execute 超时把 AICPU 收走。改为给整个循环一个跨所有迭代的预算，与其上方 40 行的
就绪队列关卡一致。在 main 上属潜伏问题。

### [#2161](https://github.com/hw-native-sys/simpler/pull/2161) Refactor: resolve prepare-phase DFX config from the run's own CallConfig · `+215/-77, 9f` · —

`prepare_execution` 从 runner 成员读取七项诊断配置，而这些成员由
`apply_call_config()` 绑定——当一次 prepare 与在飞的前驱重叠时，`simpler_prepare_run`
会跳过该调用，于是重叠的 prepare 会用*前驱的*配置去武装自己的采集器。改为通过
`DfxRunConfig` 从本次运行自己的 `CallConfig` 解析。当前无行为变化（任一通道开启时
关卡都会把深度压回 1）；这消除了该关卡存在理由中属于配置的那一半。

### [#2158](https://github.com/hw-native-sys/simpler/pull/2158) Refactor: give the sim base the same shared-collector bracket as onboard · `+128/-100, 6f` · —

每次运行的采集器序列存在三份已经漂移的副本（sim 在 dep_gen 之后写主机 phase 记录，
而 onboard 在泳道导出之后写；a5 sim 还多一次 publish）。把 sim 的副本上移到
`SimDeviceRunnerBase`，与 onboard 基类逐方法对齐，a5 sim 多出的那一步变成
`publish_chip_swimlane_runtime_extensions()` 虚函数。行为不变。

## DFX / dep_gen

### [#2135](https://github.com/hw-native-sys/simpler/pull/2135) Fix: emit the host_build_graph dep_gen graph where it is captured · `+297/-76, 9f` · ✓

该图在一次运行的 bind 期间于主机侧构建，保存在线程私有状态中，但写出发生在 drain 时
——而没有任何机制把 drain 绑定到采集它的线程。`Worker.submit()` 不等待即返回，且在
深度 1 时第二次 submit 会先 drain 其前驱，因此一个线程常规性地收割另一个线程的运行，
`deps.json` 就此静默缺失。改为在本次运行自己的 bind 结束时写出，目标路径取自本次运行
自己的 `CallConfig`。一处行为变化：device 执行失败的运行现在仍会留下它的 `deps.json`。

## 示例 / 测试

### [#2139](https://github.com/hw-native-sys/simpler/pull/2139) Add: standalone Qwen3 HBG decode benchmark · `+3031/-0, 14f` · ✓

把生成的 decode 外提为有界的 per-layer HBG `Definition`，同时保留 in-core 二进制并
从生成代码推导 task 数。新增共享的单/双槽 prefill KV fixture 回放，带严格 golden
校验、几何检查、运行时计时与 Perfetto 导出，并以 CPU 单元测试覆盖 STRACE 关联、产物
完整性、checkpoint 几何与原始日志的资格指标。

### [#2129](https://github.com/hw-native-sys/simpler/pull/2129) examples: add standalone Qwen3 TMR decode benchmark · `+2492/-0, 13f` · ✓

`tensormap_and_ringbuffer` 的对应版本。在槽位被复用前读取主机发布的双槽样本，同时为
25 参数的 device 输出 ABI 保留延迟读取；更新 block table 时使用 fixture 的页布局，
拒绝原生 dispatch ID 的空洞，并在没有 dispatch 被跳过时不再合成 RTS 区间。

### [#2142](https://github.com/hw-native-sys/simpler/pull/2142) Add: a dense-fanin scene test and benchmark case · `+945/-7, 12f` · ✓

`sliding_window_deps`（`out[i] = mean(base[i], out[i-1], …, out[i-16])`）为语料带来
第一个 16 度 fanin 用例，且其中每条边都来自依赖发现。已镜像到 a5。a2a3 kernel 需要
一个显式的 PIPE_V → PIPE_MTE2 标志来处理模拟器不建模的跨 pipe 写后读——没有它，硬件
上结果是错的，而模拟器却与 golden 一致。以本图实测 Orch −20.47%，修正了 #2009 的
"端到端中性"结论。

### [#2132](https://github.com/hw-native-sys/simpler/pull/2132) Refactor: bind the a2a3 hbg dep_gen test to its own output dir · `+33/-17, 1f` · —

两个测试类都靠秒级粒度的 mtime 比较来定位本次运行的输出目录，于是同一秒内早先运行
遗留的目录也会匹配上，一次什么都没产出的运行会静默地去校验陈旧的 `deps.json`（某台
机器上已累积 32 个这样的目录）。改为与运行前快照做集合差来识别目录，与 a5 侧 #2082
的做法一致。

## 构建 · CI

### [#2155](https://github.com/hw-native-sys/simpler/pull/2155) CI: bump pinned pto-isa to 5a4f74cb · `+1/-1, 1f` · —

固定依赖版本升级。

### [#2123](https://github.com/hw-native-sys/simpler/pull/2123) CI: bump pinned pto-isa to a8040450 · `+1/-1, 1f` · —

固定依赖版本升级。

## 文档

### [#2169](https://github.com/hw-native-sys/simpler/pull/2169) Support: adopt shared documentation theme · `+44/-11, 7f` · —

继承共享的站点布局、项目切换器与配色偏好，同时保留即时导航。把共享主题固定到一个已
合入的提交，并在 CI 检出前校验其版本。将站点规范 URL 与发布链接指向 PyPTO 域名。

### [#2140](https://github.com/hw-native-sys/simpler/pull/2140) Fix: align runtime documentation with current APIs · `+252/-215, 11f` · —

更新 `Worker` 示例与相关引用至 Buffer 支撑的 `TaskArgs`、仅关键字的拷贝选项与动态
callable 注册；修正 mailbox tensor 布局与物化、HBG 容量设置、同主机 L3 profiling、
架构目标与包依赖；替换已删除的示例路径。

### [#2143](https://github.com/hw-native-sys/simpler/pull/2143) Fix: align worker guide and build comments with source · `+20/-78, 3f` · —

把直接使用 `Worker` 的指南指向可运行的 vector-add 示例及其既有 pytest 入口，补充
`allocate_domain` 的仅关键字参数说明，并修正 onboard 工具链注释（a2a3 与 a5 构建各自
独立的产物，AICore 目标按架构区分）。

### [#2141](https://github.com/hw-native-sys/simpler/pull/2141) Docs: correct the dep_gen schema claim and the pool-rebuild contract · `+41/-4, 3f` · —

`dep-gen.md` 曾声称两个运行时发出相同的 `deps.json`；实际上边的 `flags` 描述的是 TMR
的依赖计算，而 `DepFlags` 在 `host_build_graph` 树中根本不存在。同时为
`collector_shape_is_stale()` 补上契约——按其为真的结果行动会释放采集器的设备内存，
只有诊断深度 1 关卡才使之安全，而 `native_run_active()` 不能用作守卫，因为 sim 在
`simpler_prepare_run` 中就取得了执行权。

### [#2117](https://github.com/hw-native-sys/simpler/pull/2117) Docs: state that the device log threshold is fixed at device init · `+53/-1, 5f` · —

主机模块按记录读取已绑定的阈值，因此 `set_level` 会立即生效；但 onboard AICPU 在
`simpler_aicpu_init` 时锁存 `InitArgs.log_level`，每个 `Worker` 只执行一次，之后的
`set_level` 都到不了它。把这一点记录为既定契约：改为重建 `Worker`。Closes #2109。
