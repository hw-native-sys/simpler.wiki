# simpler —— 全部合入 PR（2026-10-16 ~ 2026-10-22）

窗口内合入的所有 PR 完整清单（内部与面向用户）。
User-visible ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-10-16_zh.md` 中。
Size = `+added/-deleted, N files`。

## 总览

| PR# | Title | Category | User-visible |
| --- | --- | --- | :---: |
| [#2599](https://github.com/hw-native-sys/simpler/pull/2599) | Add: expose borrowed eager execution through Worker | Worker 执行与所有权 | ✓ |
| [#2608](https://github.com/hw-native-sys/simpler/pull/2608) | Fix: let borrowed eager calls grow their internal arenas | Worker 执行与所有权 | ✓ |
| [#2610](https://github.com/hw-native-sys/simpler/pull/2610) | Add: bound internal workspace for borrowed eager Workers | Worker 执行与所有权 | ✓ |
| [#2624](https://github.com/hw-native-sys/simpler/pull/2624) | Add: validate TMR eager invocations on the shared native run path | Worker 执行与所有权 | ✓ |
| [#2596](https://github.com/hw-native-sys/simpler/pull/2596) | Add: size run admission from the resources a context proves | Worker 执行与所有权 | ✓ |
| [#2612](https://github.com/hw-native-sys/simpler/pull/2612) | Fix: release source references after verified prepare rollback | Worker 执行与所有权 | ✓ |
| [#2614](https://github.com/hw-native-sys/simpler/pull/2614) | Fix: release source references after unstarted launch cleanup | Worker 执行与所有权 | ✓ |
| [#2618](https://github.com/hw-native-sys/simpler/pull/2618) | Fix: refuse inherited chip runs before locking their lane | Worker 执行与所有权 | ✓ |
| [#2611](https://github.com/hw-native-sys/simpler/pull/2611) | Fix: reject recursive native prepare on the same thread | Worker 执行与所有权 | ✓ |
| [#2615](https://github.com/hw-native-sys/simpler/pull/2615) | Fix: retain execution ownership across launch exceptions | Worker 执行与所有权 | — |
| [#2638](https://github.com/hw-native-sys/simpler/pull/2638) | Refactor: retain runtime modules with native run storage | Worker 执行与所有权 | — |
| [#2619](https://github.com/hw-native-sys/simpler/pull/2619) | Add: unified callable registration and execution mode identity | Worker 执行与所有权 | — |
| [#2597](https://github.com/hw-native-sys/simpler/pull/2597) | Refactor: share chip argument materialization across entry paths | Worker 执行与所有权 | — |
| [#2595](https://github.com/hw-native-sys/simpler/pull/2595) | Refactor: use the native chip worker in forked children | Worker 执行与所有权 | — |
| [#2639](https://github.com/hw-native-sys/simpler/pull/2639) | Add: unify L3/L4 domain management and configuration reuse | 分布式 Worker 与通信域 | ✓ |
| [#2634](https://github.com/hw-native-sys/simpler/pull/2634) | Add: direct MPI transport for distributed L3 workers | 分布式 Worker 与通信域 | ✓ |
| [#2593](https://github.com/hw-native-sys/simpler/pull/2593) | Refactor: keep communicator control state in the chip child | 分布式 Worker 与通信域 | — |
| [#2588](https://github.com/hw-native-sys/simpler/pull/2588) | Add: overlap a diagnostic run's collection with its successor's launch | 诊断 | ✓ |
| [#2649](https://github.com/hw-native-sys/simpler/pull/2649) | Fix: keep swimlane levels local to each runtime invocation | 诊断 | ✓ |
| [#2653](https://github.com/hw-native-sys/simpler/pull/2653) | Update: keep PMU selection local to each runtime invocation | 诊断 | ✓ |
| [#2660](https://github.com/hw-native-sys/simpler/pull/2660) | Update: publish args dump selection with each invocation | 诊断 | ✓ |
| [#2663](https://github.com/hw-native-sys/simpler/pull/2663) | Update: initialize scope stats at each device invocation | 诊断 | ✓ |
| [#2671](https://github.com/hw-native-sys/simpler/pull/2671) | Update: preserve args dump transport credits across invocations | 诊断 | ✓ |
| [#2643](https://github.com/hw-native-sys/simpler/pull/2643) | Add: hold the driver's FFTS channel open for a PMU collection | 诊断 | ✓ |
| [#2600](https://github.com/hw-native-sys/simpler/pull/2600) | Fix: unify PMU and DFX resource ownership and rollback | 诊断 | — |
| [#2644](https://github.com/hw-native-sys/simpler/pull/2644) | Update: unify A5 TMR LaunchSpec block count naming | AICore 调度与启动 | ✓ |
| [#2648](https://github.com/hw-native-sys/simpler/pull/2648) | Refactor: unify A5 TMR LocalContext block names | AICore 调度与启动 | ✓ |
| [#2630](https://github.com/hw-native-sys/simpler/pull/2630) | Fix: add recycling headroom to the HBG preparation queue | AICore 调度与启动 | ✓ |
| [#2604](https://github.com/hw-native-sys/simpler/pull/2604) | Fix: complete zero-task calls after final task publication | AICore 调度与启动 | ✓ |
| [#2545](https://github.com/hw-native-sys/simpler/pull/2545) | Fix: require a current COND nonce for AICore retirement | AICore 调度与启动 | — |
| [#2620](https://github.com/hw-native-sys/simpler/pull/2620) | Add: publish runtime descriptors asynchronously in stream order | AICore 调度与启动 | — |
| [#2628](https://github.com/hw-native-sys/simpler/pull/2628) | Add: publish HBG scheduler metadata in launch stream order | AICore 调度与启动 | — |
| [#2640](https://github.com/hw-native-sys/simpler/pull/2640) | Add: reset device timing buffers in launch stream order | AICore 调度与启动 | — |
| [#2645](https://github.com/hw-native-sys/simpler/pull/2645) | Add: initialize run results in launch stream order | AICore 调度与启动 | — |
| [#2613](https://github.com/hw-native-sys/simpler/pull/2613) | Refactor: split runtime tests and initialize HBG graph descriptors | AICore 调度与启动 | — |
| [#2592](https://github.com/hw-native-sys/simpler/pull/2592) | Add: sustained multi-request Qwen DEVICE decode qualification | 示例 | ✓ |
| [#2606](https://github.com/hw-native-sys/simpler/pull/2606) | Support: test dependent public calls across caller streams | CI 与测试基础设施 | — |
| [#2601](https://github.com/hw-native-sys/simpler/pull/2601) | Fix: make the public-wrapper construction guards able to fail | CI 与测试基础设施 | — |
| [#2609](https://github.com/hw-native-sys/simpler/pull/2609) | Fix: retry transient failures in source-specific APT refreshes | CI 与测试基础设施 | — |
| [#2616](https://github.com/hw-native-sys/simpler/pull/2616) | CI: cache UT C++ objects and scope the axis check to one platform | CI 与测试基础设施 | — |
| [#2622](https://github.com/hw-native-sys/simpler/pull/2622) | CI: size manual PA graphs and extend Daily simulator budgets | CI 与测试基础设施 | — |
| [#2629](https://github.com/hw-native-sys/simpler/pull/2629) | CI: bump pinned pto-isa to b1d460ee | CI 与测试基础设施 | — |

共 42 个 PR；其中 23 个用户可见（#2588 #2592 #2596 #2599 #2604 #2608 #2610 #2611 #2612 #2614 #2618 #2624 #2630 #2634 #2639 #2643 #2644 #2648 #2649 #2653 #2660 #2663 #2671）。合并为 13 条精选条目：1 条接口变更、6 项新特性和 6 行问题修复。2.0 为背景说明，不计入变更条目。

## Worker 执行与所有权

### [#2599](https://github.com/hw-native-sys/simpler/pull/2599) Add: expose borrowed eager execution through Worker · `+427/-30, 9f` · ✓

通过直连板载 L2 Worker 公开借用 RTS 初始化和调用方流排序，覆盖两种运行时。调用方上下文、流和内存仍由外部持有；拒绝 capture 和隐式 tensor H2D。

### [#2608](https://github.com/hw-native-sys/simpler/pull/2608) Fix: let borrowed eager calls grow their internal arenas · `+94/-128, 8f` · ✓

允许借用模式的 eager 调用替换并扩容内部 arena，不再将容量冻结在首次提交的大小。HBG 从空调用变为非空以及任务量增减时，仍遵守现有运行准入和底层存储生命周期约束。

### [#2610](https://github.com/hw-native-sys/simpler/pull/2610) Add: bound internal workspace for borrowed eager Workers · `+221/-98, 11f` · ✓

为借用的板载上下文安装工作区计量，并通过 Worker 配置接受已有的可选 workspace_budget_bytes。限额覆盖保留的临时存储和池化 arena，不包括调用方 tensor 及其他未计量的设备分配。

### [#2624](https://github.com/hw-native-sys/simpler/pull/2624) Add: validate TMR eager invocations on the shared native run path · `+593/-19, 16f` · ✓

在 A2/A3 和 A5 上，借用 TMR 调用通过每次 launch 的快照携带 tensor 描述符和标量值。编排读取快照前校验已注册 callable 身份、参数数量和运行绑定；capture/replay 不在本次范围内。

### [#2596](https://github.com/hw-native-sys/simpler/pull/2596) Add: size run admission from the resources a context proves · `+7187/-449, 71f` · ✓

为未显式配置容量、带板载 PROGRAM 端点的根级本地 L3 Worker 增加自动准入。容量随完成的资源提交增长；受管理分配遇到压力时，可回收空闲存储并重试保留的 HBG 计划，无需重跑回调或再次复制 HOST 输入。

### [#2612](https://github.com/hw-native-sys/simpler/pull/2612) Fix: release source references after verified prepare rollback · `+494/-80, 23f` · ✓

将已确认的 native 准备回滚传播为 RunPreparationRefused，并仅释放本次调用的源引用。缺少清理证明或清理失败时保留借用并停止后续 native 准入；成功回滚后 Worker 可保持可重试状态。

### [#2614](https://github.com/hw-native-sys/simpler/pull/2614) Fix: release source references after unstarted launch cleanup · `+271/-30, 17f` · ✓

将释放证明扩展到明确返回 NotStarted 且随后清理成功的 launch 设置过程。公开 Worker 保留原始 launch 错误，同时允许复用同一个 Buffer；部分启动或状态不明的调用不会获得释放证明。

### [#2618](https://github.com/hw-native-sys/simpler/pull/2618) Fix: refuse inherited chip runs before locking their lane · `+204/-0, 3f` · ✓

在 chip-run lane 操作获取互斥锁前校验创建进程。fork 后继承的句柄会报告上下文拒绝，不再阻塞于子进程中已不存在的父线程所持有的锁。

### [#2611](https://github.com/hw-native-sys/simpler/pull/2611) Fix: reject recursive native prepare on the same thread · `+242/-8, 6f` · ✓

拒绝同一已加载板载运行时模块、同一线程内递归执行 native 准备。外层准备在清理期间继续持有线程局部工作区身份；顺序调用及不同线程沿用现有准入规则。

### [#2615](https://github.com/hw-native-sys/simpler/pull/2615) Fix: retain execution ownership across launch exceptions · `+431/-231, 19f` · —

进入后端 launch 前先创建活动执行所有者，并在异常逸出时保留该所有者。部分启动的恢复流程先关闭准入再执行可能失败的清理，并在板载和仿真路径中保留原始错误。

### [#2638](https://github.com/hw-native-sys/simpler/pull/2638) Refactor: retain runtime modules with native run storage · `+431/-186, 15f` · —

让 native 运行存储槽位共享 host RuntimeModule 所有者，确保存储仍可访问代码时模块不会卸载。统一动态加载查找，并使关闭失败或放弃状态保留所需模块生命周期，不改变导出的 C ABI。

### [#2619](https://github.com/hw-native-sys/simpler/pull/2619) Add: unified callable registration and execution mode identity · `+959/-80, 20f` · —

为 PROGRAM 和 KERNEL 上下文的 native binding 增加由运行时分配的 callable ID。注册共用现有 64 槽位表，串行化修改与终结，拒绝占用显式 ID 或在运行存活时修改，并保留显式 ID 的 C ABI；公开 Python wrapper API 不变。

### [#2597](https://github.com/hw-native-sys/simpler/pull/2597) Refactor: share chip argument materialization across entry paths · `+144/-8, 4f` · —

统一直连 L2、fork 子进程派发和兼容 ChipWorker 路径的 chip 参数物化。已接受的源引用、快照、导入清理和 callable 校验仍由现有生命周期所有者管理。

### [#2595](https://github.com/hw-native-sys/simpler/pull/2595) Refactor: use the native chip worker in forked children · `+324/-354, 8f` · —

fork 出的 chip 子进程直接使用 native chip binding，并与直连 L2 共享运行时初始化。子进程服务循环继续持有身份、导入和控制状态，并保留日志刷新和退出报告。

## 分布式 Worker 与通信域

### [#2639](https://github.com/hw-native-sys/simpler/pull/2639) Add: unify L3/L4 domain management and configuration reuse · `+1076/-211, 14f` · ✓

以 CommDomainHandle 统一 L3/L4 通信域创建、查找、复制和释放。不可变配置完全一致时复用同一命名窗口而不清空数据；保留域可跨成功运行存活，旧接口继续可用。

### [#2634](https://github.com/hw-native-sys/simpler/pull/2634) Add: direct MPI transport for distributed L3 workers · `+3698/-16, 30f` · ✓

增加直接 MPI 点对点传输，由 rank 0 承载 L4，rank 1..N 承载真实 L3 执行端。复用远程任务和内存协议，增加拓扑校验、字节额度管理、心跳与生命周期故障处理，以及双机 vector-add 示例。

### [#2593](https://github.com/hw-native-sys/simpler/pull/2593) Refactor: keep communicator control state in the chip child · `+208/-33, 4f` · —

每个 chip 子进程在服务循环内保存最近一次成功初始化的 communicator 句柄，并显式传给通信域控制操作。native 运行时仍负责 communicator 缓存和销毁；初始化失败不替换已发布的句柄。

## 诊断

### [#2588](https://github.com/hw-native-sys/simpler/pull/2588) Add: overlap a diagnostic run's collection with its successor's launch · `+23899/-642, 163f` · ✓

允许兼容的板载诊断提交在前驱核对及后台输出继续进行时，将后继提前入队，使用按运行保留的计数和存储。算子仍串行执行；A5 HBG 明确拒绝 args dump，仿真仍串行。另加强 A5 关闭进度检查并调整 host CI 校验调度。

### [#2649](https://github.com/hw-native-sys/simpler/pull/2649) Fix: keep swimlane levels local to each runtime invocation · `+395/-201, 43f` · ✓

随每次运行时调用发布 swimlane 粒度，而非在 host 准入阶段修改共享采集头。A2/A3 和 A5 的 HBG/TMR 使用本次选择控制生产者和导出规划，同时保留描述符布局及提前入队策略。

### [#2653](https://github.com/hw-native-sys/simpler/pull/2653) Update: keep PMU selection local to each runtime invocation · `+274/-295, 38f` · ✓

将 PMU 事件选择放入每次运行时调用，并在两种架构、两种运行时的设备入口初始化本次计数。设备编程和 CSV 导出使用同一有效选择；持久队列、缓冲区所有权和驱动租约仍遵守原有生命周期规则。

### [#2660](https://github.com/hw-native-sys/simpler/pull/2660) Update: publish args dump selection with each invocation · `+227/-125, 32f` · ✓

随运行时描述符发布 DumpArgsLevel，并在支持的 AICPU 捕获路径锁存本次选择。host 准入固定导出元数据，不再修改共享设备选择；发布失败时阻止以不匹配的 dump 模式执行。

### [#2663](https://github.com/hw-native-sys/simpler/pull/2663) Update: initialize scope stats at each device invocation · `+518/-245, 17f` · ✓

在设备入口、handshake 和编排配置之前初始化 TMR scope-stat 计数及持有缓冲区身份。普通导出要求成功读取且匹配初始化 epoch；无生产者的 HBG 保留仅元数据输出，关闭采集的调用不改动驻留生产者状态。

### [#2671](https://github.com/hw-native-sys/simpler/pull/2671) Update: preserve args dump transport credits across invocations · `+434/-89, 14f` · ✓

普通和保留采集调用之间保持 args-dump payload 传输额度单调连续，并单独记录每次运行的基线及丢弃数量。普通确认和恢复受 epoch 与读取成功检查约束；共享 DumpBufferState 保持 256 字节，现有偏移不变。

### [#2643](https://github.com/hw-native-sys/simpler/pull/2643) Add: hold the driver's FFTS channel open for a PMU collection · `+983/-0, 11f` · ✓

板载 PMU 采集期间持有驱动 profiling channel 53，防护已观察到的同芯片利用率干扰导致的零计数或截断。引用绑定运行 epoch 和转换后的 HAL 设备 ID；通道不可用时记录日志，不使计算失败。

### [#2600](https://github.com/hw-native-sys/simpler/pull/2600) Fix: unify PMU and DFX resource ownership and rollback · `+1690/-354, 21f` · —

统一 A2/A3 和 A5 的 PMU/DFX 分配、host 注册、回滚和释放记录。注销失败或无法证明释放时保留资源供重试或隔离，初始化失败不会发布不完整的共享内存状态。

## AICore 调度与启动

### [#2644](https://github.com/hw-native-sys/simpler/pull/2644) Update: unify A5 TMR LaunchSpec block count naming · `+57/-141, 30f` · ✓

将 A5 TMR LaunchSpec.core_num/set_core_num 更名为 block_num/set_block_num，并迁移编排示例及测试。逻辑块取值和调度语义不变；共享调用方不再需要按架构适配 setter。

### [#2648](https://github.com/hw-native-sys/simpler/pull/2648) Refactor: unify A5 TMR LocalContext block names · `+42/-50, 11f` · ✓

接续 #2644 的逻辑块命名统一，将 A5 TMR 的 s_block_idx/s_block_num 改为 block_idx/block_num，移除历史文档中规避编译器名称冲突的写法。布局、取值及 get_block_idx/get_block_num 签名不变；PR 报告已在 A5 CANN 9.3.0 / CCEC 15.0.5 验证，未验证 CANN 9.1.T500。

### [#2630](https://github.com/hw-native-sys/simpler/pull/2630) Fix: add recycling headroom to the HBG preparation queue · `+170/-4, 4f` · ✓

将按图任务量取整后的 HBG 图准备队列容量翻倍，增加循环回收余量；预留 65,536 个槽位，但不提高可接受的图规模。可容忍更多延迟槽位释放，但不保证消费者无限期暂停时仍能前进。

### [#2604](https://github.com/hw-native-sys/simpler/pull/2604) Fix: complete zero-task calls after final task publication · `+307/-4, 8f` · ✓

在编排发布或 HBG 初始化完成后，允许最终任务数为零时满足调度器完成条件。修复两种架构、两种运行时的零任务调用，并增加空调用与活动调用交替的有状态序列。

### [#2545](https://github.com/hw-native-sys/simpler/pull/2545) Fix: require a current COND nonce for AICore retirement · `+1055/-136, 37f` · —

根据观测到的核心 COND 值选择不同的新 nonce，以确认 AICore 回收。覆盖 A2/A3 和 A5 HBG/TMR 的 resident 与 legacy 路径，同时保留静止确认、超时、排空和释放顺序。

### [#2620](https://github.com/hw-native-sys/simpler/pull/2620) Add: publish runtime descriptors asynchronously in stream order · `+792/-239, 26f` · —

从槽位持有的持久 pinned 存储，在实际 AICPU 流上异步发布已准备的运行时描述符。AICore 读取排在发布之后，部分失败时保留 DMA 源及执行所有权；适用于两种板载架构和运行时。

### [#2628](https://github.com/hw-native-sys/simpler/pull/2628) Add: publish HBG scheduler metadata in launch stream order · `+567/-49, 17f` · —

按流顺序在运行时描述符和 kernel 入口之前发布 HBG 调度元数据，并由槽位持有 pinned 源。批量执行镜像仍在准备阶段上传；仿真保留同步发布，入队失败会停止后续写入和提交。

### [#2640](https://github.com/hw-native-sys/simpler/pull/2640) Add: reset device timing buffers in launch stream order · `+188/-69, 8f` · —

将任务和阶段计时重置放入 launch 元数据，并在两种架构、两种运行时的 kernel 入口之前通过 AICPU 流发布。发布失败阻止启动和读回，准备回滚清除放弃的重置批次。

### [#2645](https://github.com/hw-native-sys/simpler/pull/2645) Add: initialize run results in launch stream order · `+171/-27, 4f` · —

将冷 result 槽位的 unpublished 标记初始化移入按流顺序发布的 launch 元数据批次。发布成功前拒绝读取，热复用不增加清零；适用于两种架构的板载 HBG/TMR。

### [#2613](https://github.com/hw-native-sys/simpler/pull/2613) Refactor: split runtime tests and initialize HBG graph descriptors · `+1733/-1439, 19f` · —

将 HBG 和 TMR native-admission 测试拆为明确的后端场景，保留现有 target 和实例覆盖。同时在 bind 之前将新 HBG 图段描述符初始化为空。

## 示例

### [#2592](https://github.com/hw-native-sys/simpler/pull/2592) Add: sustained multi-request Qwen DEVICE decode qualification · `+833/-0, 3f` · ✓

增加 continuous_worker_submit.py，在单个 A3 HBG 端点验证有界多请求 Qwen3-14B DEVICE decode。关闭诊断时检查请求私有可变存储、反馈、排空后的替换检查点和失败清理。

## CI 与测试基础设施

### [#2606](https://github.com/hw-native-sys/simpler/pull/2606) Support: test dependent public calls across caller streams · `+29/-5, 1f` · —

加强公开 caller-stream 测试，覆盖交替流上的依赖调用、显式事件和 D2D 复制。预填无效值的消费者输入可暴露缺失的排序或复制；清理在释放资源前排空调用方工作。

### [#2601](https://github.com/hw-native-sys/simpler/pull/2601) Fix: make the public-wrapper construction guards able to fail · `+12/-6, 3f` · —

修复构造保护测试的 patch 位置，使其作用于 simpler.worker 的符号查找，从而真正捕获不应发生的 wrapper 构造。同步生命周期和日志文档，使其符合 native chip-child 路径。

### [#2609](https://github.com/hw-native-sys/simpler/pull/2609) Fix: retry transient failures in source-specific APT refreshes · `+191/-2, 3f` · —

使针对特定 source 的 APT 刷新临时失败消耗现有重试预算。保留缓存索引回退、尝试次数及超时，并用模拟 APT 的 host 回归覆盖重试与回退路径。

### [#2616](https://github.com/hw-native-sys/simpler/pull/2616) CI: cache UT C++ objects and scope the axis check to one platform · `+108/-10, 4f` · —

在可用时用 ccache 缓存 C++ 单元测试对象，并仅在 Linux 上运行与平台无关的 axis 覆盖检查。各平台链接检查仍在所有 host 上运行，缓存命中统计可揭示无效恢复。

### [#2622](https://github.com/hw-native-sys/simpler/pull/2622) CI: size manual PA graphs and extend Daily simulator budgets · `+66/-22, 5f` · —

调整手动 paged-attention 图容量，并延长 Daily 仿真时间预算，使 CI 配置能够容纳相关工作负载。

### [#2629](https://github.com/hw-native-sys/simpler/pull/2629) CI: bump pinned pto-isa to b1d460ee · `+1/-1, 1f` · —

将仓库构建和测试依赖 pto-isa 的固定版本更新为 b1d460ee。
