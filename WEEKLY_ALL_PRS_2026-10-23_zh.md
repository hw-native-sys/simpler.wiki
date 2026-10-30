# simpler —— 全部合入 PR（2026-10-23 ~ 2026-10-29）

窗口内合入的所有 PR 完整清单（内部与面向用户）。
User-visible ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-10-23_zh.md` 中。
Size = `+added/-deleted, N files`。

## 总览

| PR# | Title | Category | User-visible |
| --- | --- | --- | :---: |
| [#2763](https://github.com/hw-native-sys/simpler/pull/2763) | CI: reduce duplicate Onboard DFX runs and parallelize UT | 构建与 CI | — |
| [#2749](https://github.com/hw-native-sys/simpler/pull/2749) | Fix: enforce single-Worker ownership and bounded AICPU lifecycle | Worker 生命周期 | ✓ |
| [#2771](https://github.com/hw-native-sys/simpler/pull/2771) | CI: bump pinned pto-isa to 217bb989 | 构建与 CI | — |
| [#2734](https://github.com/hw-native-sys/simpler/pull/2734) | Add fixed-shape Qwen Torch-NPU eager adapter | 框架示例 | ✓ |
| [#2754](https://github.com/hw-native-sys/simpler/pull/2754) | Refactor: remove unused A2/A3 close helper | 运行时内部调整 | — |
| [#2761](https://github.com/hw-native-sys/simpler/pull/2761) | CI: bump pinned pto-isa to 1b54ac7f | 构建与 CI | — |
| [#2668](https://github.com/hw-native-sys/simpler/pull/2668) | Add: unify domain Buffer access and cross-run use tracking | 通信域 | ✓ |
| [#2757](https://github.com/hw-native-sys/simpler/pull/2757) | Fix: report dispatcher upload failures to the host | Worker 生命周期 | ✓ |
| [#2753](https://github.com/hw-native-sys/simpler/pull/2753) | Fix: guard shared A5 HBG watchdog against older clock samples | 调度与执行 | ✓ |
| [#2695](https://github.com/hw-native-sys/simpler/pull/2695) | Fix: quarantine native runs when their drain cannot complete | Worker 生命周期 | ✓ |
| [#2729](https://github.com/hw-native-sys/simpler/pull/2729) | Fix: preserve Graph phase submit index during async recording | 诊断 | ✓ |
| [#2743](https://github.com/hw-native-sys/simpler/pull/2743) | Fix: order Softmax input buffer reuse across DMA pipes | 调度与执行 | ✓ |
| [#2726](https://github.com/hw-native-sys/simpler/pull/2726) | Update: batch A2/A3 CLOSE writes before per-core readbacks | 运行时内部调整 | — |
| [#2688](https://github.com/hw-native-sys/simpler/pull/2688) | Fix: reject older clock samples in the A5 HBG ready watchdog | 调度与执行 | ✓ |
| [#2742](https://github.com/hw-native-sys/simpler/pull/2742) | Fix: keep routine A3 queue telemetry at debug level | 诊断 | ✓ |
| [#2746](https://github.com/hw-native-sys/simpler/pull/2746) | Fix: align framework CI and silicon precheck docs | 文档与 agent 流程 | — |
| [#2741](https://github.com/hw-native-sys/simpler/pull/2741) | Add: independent health timeout for Direct MPI sessions | Direct MPI | ✓ |
| [#2718](https://github.com/hw-native-sys/simpler/pull/2718) | Support: qualify framework eager consumers on A5 | 框架示例 | ✓ |
| [#2736](https://github.com/hw-native-sys/simpler/pull/2736) | Fix: preserve run activation when closing submission | 调度与执行 | ✓ |
| [#2728](https://github.com/hw-native-sys/simpler/pull/2728) | Fix: enforce compiled CPU simulator target families | 模拟器 | ✓ |
| [#2661](https://github.com/hw-native-sys/simpler/pull/2661) | Fix: read host logs from active sink and preserve runtime dispatch | 构建与 CI | — |
| [#2689](https://github.com/hw-native-sys/simpler/pull/2689) | Fix: preserve high tracker bits in TMR MIX admission | 调度与执行 | ✓ |
| [#2656](https://github.com/hw-native-sys/simpler/pull/2656) | Add: associate MPI session epochs with endpoint registry views | Direct MPI | ✓ |
| [#2692](https://github.com/hw-native-sys/simpler/pull/2692) | Refactor: share LaneMask across chip runtimes | 运行时内部调整 | — |
| [#2665](https://github.com/hw-native-sys/simpler/pull/2665) | Add: report Direct MPI cleanup outcomes for every rank | Direct MPI | ✓ |
| [#2703](https://github.com/hw-native-sys/simpler/pull/2703) | Add: verify framework pre-admission refusals recover safely | 框架示例 | ✓ |
| [#2701](https://github.com/hw-native-sys/simpler/pull/2701) | Add: verify per-call diagnostics in the framework queue | 框架示例 | ✓ |
| [#2705](https://github.com/hw-native-sys/simpler/pull/2705) | Add: qualify framework task argument capture payloads | 框架示例 | ✓ |
| [#2652](https://github.com/hw-native-sys/simpler/pull/2652) | Fix: pass HBG scope modes directly to the host callback | 调度与执行 | ✓ |
| [#2651](https://github.com/hw-native-sys/simpler/pull/2651) | Fix: clean up process-owned AICPU runtime SO uploads | Worker 生命周期 | ✓ |
| [#2709](https://github.com/hw-native-sys/simpler/pull/2709) | Support: admit CANN 9.0+ framework environments | 框架示例 | ✓ |
| [#2711](https://github.com/hw-native-sys/simpler/pull/2711) | Fix: clarify maintainer mode and subsequent-pass refresh | 文档与 agent 流程 | — |
| [#2707](https://github.com/hw-native-sys/simpler/pull/2707) | Update: document client wakeups and maintainer decision recovery | 文档与 agent 流程 | — |
| [#2706](https://github.com/hw-native-sys/simpler/pull/2706) | Update: drive maintainer monitoring through scoped actions | 文档与 agent 流程 | — |
| [#2704](https://github.com/hw-native-sys/simpler/pull/2704) | Add: qualify per-call framework ScopeStats attribution | 框架示例 | ✓ |
| [#2702](https://github.com/hw-native-sys/simpler/pull/2702) | Add: exercise persistent device state in framework eager calls | 框架示例 | ✓ |
| [#2700](https://github.com/hw-native-sys/simpler/pull/2700) | Support: add scoped maintainer workflow | 文档与 agent 流程 | — |
| [#2699](https://github.com/hw-native-sys/simpler/pull/2699) | Support: add maintainer Issue and PR processing skills | 文档与 agent 流程 | — |
| [#2698](https://github.com/hw-native-sys/simpler/pull/2698) | Support: add a repository skill for complete task delivery | 文档与 agent 流程 | — |
| [#2697](https://github.com/hw-native-sys/simpler/pull/2697) | Fix: drain direct-chip runs during Worker close | Worker 生命周期 | ✓ |
| [#2696](https://github.com/hw-native-sys/simpler/pull/2696) | Test: qualify cross-stream and aliased framework eager calls | 框架示例 | ✓ |
| [#2693](https://github.com/hw-native-sys/simpler/pull/2693) | CI: discover and verify declared test environments | 框架示例 | ✓ |
| [#2687](https://github.com/hw-native-sys/simpler/pull/2687) | Add: exercise public Worker from the framework emission queue | 框架示例 | ✓ |
| [#2681](https://github.com/hw-native-sys/simpler/pull/2681) | Update: Avoid redundant A5 slab header invalidation | 运行时内部调整 | — |
| [#2684](https://github.com/hw-native-sys/simpler/pull/2684) | Fix: close ordinary scope stats with proven producer ownership | 诊断 | ✓ |
| [#2672](https://github.com/hw-native-sys/simpler/pull/2672) | Fix: validate 64-byte communication buffer alignment | 通信域 | ✓ |
| [#2677](https://github.com/hw-native-sys/simpler/pull/2677) | Fix: close ordinary args dumps with proven producer ownership | 诊断 | ✓ |

共 47 个 PR；其中 32 个用户可见（#2651 #2652 #2656 #2665 #2668 #2672 #2677 #2684 #2687 #2688 #2689 #2693 #2695 #2696 #2697 #2701 #2702 #2703 #2704 #2705 #2709 #2718 #2728 #2729 #2734 #2736 #2741 #2742 #2743 #2749 #2753 #2757）。合并为 22 条精选条目：1 条接口变更、5 项新特性和 16 行问题修复。

## 构建与 CI

### [#2763](https://github.com/hw-native-sys/simpler/pull/2763) CI: reduce duplicate Onboard DFX runs and parallelize UT · `+71/-49, 25f` · —

划分板上 DFX smoke 的选择范围以避免重复运行；将适合并行的硬件 Python 单元测试并行化，设备数量和 runtime builder 测试仍串行执行。

### [#2771](https://github.com/hw-native-sys/simpler/pull/2771) CI: bump pinned pto-isa to 217bb989 · `+1/-1, 1f` · —

将 pto_isa.pin 从 1b54ac7f 更新至 217bb989；该补丁本身不包含运行时实现。

### [#2761](https://github.com/hw-native-sys/simpler/pull/2761) CI: bump pinned pto-isa to 1b54ac7f · `+1/-1, 1f` · —

将 pto_isa.pin 从 dcebd22b 更新至 1b54ac7f；同一窗口内又由 #2771 更新。

### [#2661](https://github.com/hw-native-sys/simpler/pull/2661) Fix: read host logs from active sink and preserve runtime dispatch · `+241/-215, 8f` · —

测试从实际日志输出端读取 host 日志，并显式标记 resource-child，避免 runtime/level 筛选绕过资源派发。改变的是测试框架行为，而非运行时日志实现。

## Worker 生命周期

### [#2749](https://github.com/hw-native-sys/simpler/pull/2749) Fix: enforce single-Worker ownership and bounded AICPU lifecycle · `+3207/-436, 64f` · ✓

同一进程、同一设备的第二个板上执行 Worker 在清理确认前会被拒绝。增加显式 AICPU 终结、不可变上传复用和生命周期验证；模拟器不受该所有权限制。

### [#2757](https://github.com/hw-native-sys/simpler/pull/2757) Fix: report dispatcher upload failures to the host · `+603/-77, 11f` · ✓

将有界的 dispatcher 上传结果传至 host，包括失败阶段、errno 和字节数。已处理的上传失败返回运行时内部错误，真实 CANN 启动或同步错误保留原错误码。

### [#2695](https://github.com/hw-native-sys/simpler/pull/2695) Fix: quarantine native runs when their drain cannot complete · `+309/-15, 16f` · ✓

当板上 native run 的上下文附着或排空失败、无法证明完成时，将其隔离。保留尚不安全的资源并阻止新任务进入，直到所有者恢复；覆盖 a2a3 和 a5。

### [#2651](https://github.com/hw-native-sys/simpler/pull/2651) Fix: clean up process-owned AICPU runtime SO uploads · `+276/-151, 23f` · ✓

将运行时 SO 上传至 CANN 进程专属目录，移除进程级 bootstrap 快捷路径，使重置或重新初始化时重新发布。不会删除历史共享根目录文件。

### [#2697](https://github.com/hw-native-sys/simpler/pull/2697) Fix: drain direct-chip runs during Worker close · `+1519/-31, 14f` · ✓

把已接受的直接 chip RunHandle 纳入 Worker close 排空集合，并在重试时保留尚未传递的错误；同时增加 framework 值参数与失败恢复示例。

## 框架示例

### [#2734](https://github.com/hw-native-sys/simpler/pull/2734) Add fixed-shape Qwen Torch-NPU eager adapter · `+1252/-301, 9f` · ✓

为固定形状的 Qwen3-14B A3 HBG 发布产物增加 TorchDecode 和两步 Torch-NPU smoke。验证产物源码与 ABI，保留调用方张量存储，并分别记录执行和清理错误。

### [#2718](https://github.com/hw-native-sys/simpler/pull/2718) Support: qualify framework eager consumers on A5 · `+1391/-256, 47f` · ✓

按 platform 路由 framework eager 调用方和 kernel 编译，将测试移至 tests/st/worker，并增加 A5 验证。A5 HBG 参数采集验证的是拒绝请求，而非支持采集。

### [#2703](https://github.com/hw-native-sys/simpler/pull/2703) Add: verify framework pre-admission refusals recover safely · `+905/-0, 6f` · ✓

增加队列中的过期 source 预检拒绝场景，随后以新注册成功执行，验证恢复且不把被拒绝的调用当作已接受任务。

### [#2701](https://github.com/hw-native-sys/simpler/pull/2701) Add: verify per-call diagnostics in the framework queue · `+592/-0, 6f` · ✓

增加队列中逐调用选择 profiling/PMU 的示例，验证输出隔离和 run 归属；不修改采集器实现。

### [#2705](https://github.com/hw-native-sys/simpler/pull/2705) Add: qualify framework task argument capture payloads · `+957/-1, 7f` · ✓

增加队列中的 off/partial/hybrid/full 参数采集示例，验证 payload 和 epoch，并提供编排及场景测试入口。

### [#2709](https://github.com/hw-native-sys/simpler/pull/2709) Support: admit CANN 9.0+ framework environments · `+235/-39, 8f` · ✓

framework 测试环境接受可解析且主次版本至少为 9.0 的 CANN，保留 Torch 包版本约束，并检查实际启用的工具链。

### [#2704](https://github.com/hw-native-sys/simpler/pull/2704) Add: qualify per-call framework ScopeStats attribution · `+760/-0, 7f` · ✓

增加逐调用 ScopeStats 导出验证：嵌套 scope 身份和 TMR 样本；HBG 按仅包含元数据验证。

### [#2702](https://github.com/hw-native-sys/simpler/pull/2702) Add: exercise persistent device state in framework eager calls · `+847/-4, 8f` · ✓

增加跨队列调用持久保存 weights/cache/control 的示例，检查已接受更新、零接受情况和未修改存储。

### [#2696](https://github.com/hw-native-sys/simpler/pull/2696) Test: qualify cross-stream and aliased framework eager calls · `+1049/-41, 13f` · ✓

增加跨 stream 事件顺序和别名 INPUT/INOUT 示例，覆盖共享存储、部分跨步重叠及保护区验证。

### [#2693](https://github.com/hw-native-sys/simpler/pull/2693) CI: discover and verify declared test environments · `+1599/-15, 18f` · ✓

增加 --test-environment 选择、依赖预检、收集计划报告及 eager 套件使用的固定版本 torch_npu 环境。

### [#2687](https://github.com/hw-native-sys/simpler/pull/2687) Add: exercise public Worker from the framework emission queue · `+573/-0, 6f` · ✓

增加原生 framework 队列回调桥接和公开 Worker 示例，检查调用方 stream 顺序、生命周期及回调错误传播。

## 运行时内部调整

### [#2754](https://github.com/hw-native-sys/simpler/pull/2754) Refactor: remove unused A2/A3 close helper · `+0/-17, 2f` · —

在批量退役路径替换调用点后，删除未使用的 A2/A3 platform_close_aicore_window 声明与实现。

### [#2726](https://github.com/hw-native-sys/simpler/pull/2726) Update: batch A2/A3 CLOSE writes before per-core readbacks · `+9/-1, 1f` · —

先批量写入 A2/A3 已确认核心的 CLOSE，再逐个回读；保留统一排空，未确认的窗口保持打开。

### [#2692](https://github.com/hw-native-sys/simpler/pull/2692) Refactor: share LaneMask across chip runtimes · `+744/-755, 68f` · —

将两个架构的 HBG/TMR 中 ActiveMask/core-mask 处理统一为共享的语义 LaneMask，保留 lane 选择行为。

### [#2681](https://github.com/hw-native-sys/simpler/pull/2681) Update: Avoid redundant A5 slab header invalidation · `+255/-9, 5f` · —

利用一致性读取移除多余的 A5 TMR deferred-slab header 失效操作，增加复用回归验证；此处不宣称新增用户 API 或已测得加速。

## 通信域

### [#2668](https://github.com/hw-native-sys/simpler/pull/2668) Add: unify domain Buffer access and cross-run use tracking · `+2483/-300, 35f` · ✓

在 L3 和 L4 暴露 domain.member(rank).buffers，转发统一身份的 Buffer/Tensor 引用，追踪跨 run 缓存对象的使用。验证已撤销引用，并保留未确认的清理责任。

### [#2672](https://github.com/hw-native-sys/simpler/pull/2672) Fix: validate 64-byte communication buffer alignment · `+113/-23, 12f` · ✓

在后端分配前拒绝未按 64 字节对齐的通信 buffer 或 window 大小；迁移示例和测试的物理大小，同时保留逻辑元素数量。

## 调度与执行

### [#2753](https://github.com/hw-native-sys/simpler/pull/2753) Fix: guard shared A5 HBG watchdog against older clock samples · `+23/-5, 3f` · ✓

将旧时钟采样保护移至共享 A5 HBG watchdog 判定函数，把 #2688 的保护扩展到 ready 等待之外，正常前向超时行为保持不变。

### [#2743](https://github.com/hw-native-sys/simpler/pull/2743) Fix: order Softmax input buffer reuse across DMA pipes · `+117/-2, 4f` · ✓

在两个 a2a3 paged_attention_unroll 场景 kernel 中，交替复用 Softmax 输入存储前增加 V 到 MTE2 同步，并增加独立 HBG 回归入口；不修改 src 运行时。

### [#2688](https://github.com/hw-native-sys/simpler/pull/2688) Fix: reject older clock samples in the A5 HBG ready watchdog · `+50/-1, 2f` · ✓

A5 HBG ready watchdog 排除旧时钟采样，避免无符号减法产生错误超时；随后 #2753 统一了判定逻辑。

### [#2736](https://github.com/hw-native-sys/simpler/pull/2736) Fix: preserve run activation when closing submission · `+80/-2, 3f` · ✓

使用有条件的 BUILDING 到 PREPARED 转换，避免关闭提交覆盖并发的 EXECUTING 激活状态、导致完成无法推进。

### [#2689](https://github.com/hw-native-sys/simpler/pull/2689) Fix: preserve high tracker bits in TMR MIX admission · `+201/-12, 8f` · ✓

在 a2a3/a5 的普通和提前 TMR MIX 准入中使用全宽 BitStates::bit，保留超出 64 位边界的 cluster 偏移。

### [#2652](https://github.com/hw-native-sys/simpler/pull/2652) Fix: pass HBG scope modes directly to the host callback · `+298/-36, 8f` · ✓

通过 HBG host 回调直接传递 ScopeMode，替代共享 pending 状态，在并发 Graph 录制时保留 AUTO/MANUAL 语义。

## 诊断

### [#2729](https://github.com/hw-native-sys/simpler/pull/2729) Fix: preserve Graph phase submit index during async recording · `+239/-11, 4f` · ✓

保存原始 Graph shell 的提交索引，并用于异步录制和构建阶段，修正 HBG 跨录制线程的 profiling 归属。

### [#2742](https://github.com/hw-native-sys/simpler/pull/2742) Fix: keep routine A3 queue telemetry at debug level · `+5/-5, 1f` · ✓

将常规 a2a3 HBG QPROBE 队列遥测从 timing 改为 debug 日志；调试级别仍可获取队列数据。

### [#2684](https://github.com/hw-native-sys/simpler/pull/2684) Fix: close ordinary scope stats with proven producer ownership · `+1106/-98, 15f` · ✓

普通 ScopeStats 最终核对要求生产者停止证明。部分导出使用未知元数据，绘图标明不完整和未配对证据，不再将其显示为健康的零计数。

### [#2677](https://github.com/hw-native-sys/simpler/pull/2677) Fix: close ordinary args dumps with proven producer ownership · `+949/-103, 11f` · ✓

普通 args-dump 恢复要求生产者已停止，增加 dropped_records_complete 区分确定计数与下界。无法确认完成时仅保留 host 已拥有的证据。

## 文档与 agent 流程

### [#2746](https://github.com/hw-native-sys/simpler/pull/2746) Fix: align framework CI and silicon precheck docs · `+14/-8, 2f` · —

修正 framework CI 任务矩阵，并在架构预检技能中说明对已安装 CANN INI 和 Short_SoC_version 的精确检查。

### [#2711](https://github.com/hw-native-sys/simpler/pull/2711) Fix: clarify maintainer mode and subsequent-pass refresh · `+59/-18, 2f` · —

明确 maintainer 模式，并要求后续处理轮次刷新观测信息。

### [#2707](https://github.com/hw-native-sys/simpler/pull/2707) Update: document client wakeups and maintainer decision recovery · `+173/-3, 2f` · —

记录客户端唤醒、监控恢复与 maintainer 决策恢复流程。

### [#2706](https://github.com/hw-native-sys/simpler/pull/2706) Update: drive maintainer monitoring through scoped actions · `+119/-30, 2f` · —

围绕有范围约束的操作调整 maintainer 监控，并更新仓库流程说明。

### [#2700](https://github.com/hw-native-sys/simpler/pull/2700) Support: add scoped maintainer workflow · `+156/-0, 4f` · —

引入有范围约束的 maintainer 流程，并将 issue/PR 处理技能接入其授权边界。

### [#2699](https://github.com/hw-native-sys/simpler/pull/2699) Support: add maintainer Issue and PR processing skills · `+361/-205, 10f` · —

增加 process-issue/process-pr 技能，更新现有 GitHub 流程以区分维护决策、实现和评审。

### [#2698](https://github.com/hw-native-sys/simpler/pull/2698) Support: add a repository skill for complete task delivery · `+316/-0, 5f` · —

增加 develop-task 指引，涵盖设计对齐、依赖规划、agent 协作和交付跟进。

## Direct MPI

### [#2741](https://github.com/hw-native-sys/simpler/pull/2741) Add: independent health timeout for Direct MPI sessions · `+111/-16, 7f` · ✓

增加可选 health_timeout_s 和示例参数 --health-timeout，将心跳丢失检测与命令截止时间分开。省略或为 null 时仍使用 session_timeout_s。

### [#2656](https://github.com/hw-native-sys/simpler/pull/2656) Add: associate MPI session epochs with endpoint registry views · `+564/-41, 11f` · ✓

将 endpoint registry 快照和 region 实体化绑定到有效的 Direct MPI 会话 epoch，在使用过期 endpoint 计划前拒绝旧 registry 或不可用会话。

### [#2665](https://github.com/hw-native-sys/simpler/pull/2665) Add: report Direct MPI cleanup outcomes for every rank · `+1147/-58, 11f` · ✓

增加 supervisor 在 MPI 之外收集的经认证的逐 rank 清理报告；缺失 rank 的结果标记为未知。即使 launcher 正常退出，示例也会验证报告。

## 模拟器

### [#2728](https://github.com/hw-native-sys/simpler/pull/2728) Fix: enforce compiled CPU simulator target families · `+369/-21, 20f` · ✓

将 CPU 模拟器目标元数据编入 kernel，在准入时拒绝缺失或不匹配的目标架构。模拟器缓存身份包含 PTO-ISA pin，并更新 SDMA 成员访问。
