# simpler — 全部合并 PR（2026-07-03 ~ 2026-07-09）

本窗口内所有合入 PR 的完整清单(内部 + 用户可见)。
`User-visible` ✓ = 同时收录于精选版 `WEEKLY_CHANGES_2026-07-03.md`。
Size = `+新增/-删除, N 个文件`。窗口按 commit date 过滤,3–9 号含首尾。

## 总览

| PR | 标题 | 分类 | User-visible |
| --- | --- | --- | :---: |
| [#1130](https://github.com/hw-native-sys/simpler/pull/1130) | L3-L2 message queue base transport | L3 / 通信 | ✓ |
| [#1256](https://github.com/hw-native-sys/simpler/pull/1256) | L3 post-fork zero-copy host buffers | L3 / 通信 | ✓ |
| [#1271](https://github.com/hw-native-sys/simpler/pull/1271) | ibing / bidirectional_ring allreduce kernels | L3 / 通信 | ✓ |
| [#1187](https://github.com/hw-native-sys/simpler/pull/1187) | L3-L2 message queue example + host-buffer staging | L3 / 通信 | ✓ |
| [#1277](https://github.com/hw-native-sys/simpler/pull/1277) | Enable a5 onboard L3-L2 orch comm; relocate examples | L3 / 通信 | ✓ |
| [#1289](https://github.com/hw-native-sys/simpler/pull/1289) | Use TPUT in sim L3 worker examples | L3 / 通信 | — |
| [#1265](https://github.com/hw-native-sys/simpler/pull/1265) | Normalize TPUSH/TPOP usage + lane-offset bridge | Kernel / 示例 | ✓ |
| [#1275](https://github.com/hw-native-sys/simpler/pull/1275) | Unify SIMT scatter kernel on templated MSCATTER | Kernel / 示例 | — |
| [#1296](https://github.com/hw-native-sys/simpler/pull/1296) | Propagate early-dispatch from sync_start drain path | 调度 / worker 管理 | — |
| [#1288](https://github.com/hw-native-sys/simpler/pull/1288) | Early-dispatch trigger on any spare slot | 调度 / worker 管理 | — |
| [#1292](https://github.com/hw-native-sys/simpler/pull/1292) | Flag alloc-tensor creators for early-dispatch | 调度 / worker 管理 | — |
| [#1285](https://github.com/hw-native-sys/simpler/pull/1285) | Direct-only early-dispatch, drop auto-chain | 调度 / worker 管理 | — |
| [#1269](https://github.com/hw-native-sys/simpler/pull/1269) | Align early-dispatch MIX selection with normal dispatch | 调度 / worker 管理 | — |
| [#1259](https://github.com/hw-native-sys/simpler/pull/1259) | Remove orphaned WorkerManager idle-picker methods | 调度 / worker 管理 | — |
| [#1297](https://github.com/hw-native-sys/simpler/pull/1297) | Unify a2a3 early-dispatch with normal-dispatch primitives | 调度 / worker 管理 | — |
| [#1263](https://github.com/hw-native-sys/simpler/pull/1263) | Move fanin wiring to orchestrator; heap/task deadlock detection | 调度 / worker 管理 | — |
| [#1293](https://github.com/hw-native-sys/simpler/pull/1293) | ACK-gate L2 swimlane rotation after early FIN | DFX / profiling | — |
| [#1300](https://github.com/hw-native-sys/simpler/pull/1300) | Improve L2 swimlane SPMD flow anchors | DFX / profiling | ✓ |
| [#1301](https://github.com/hw-native-sys/simpler/pull/1301) | Drop per-task wmb in AICPU complete_task | DFX / profiling | — |
| [#1276](https://github.com/hw-native-sys/simpler/pull/1276) | Extract AICPU device profiler engine | DFX / profiling | — |
| [#1273](https://github.com/hw-native-sys/simpler/pull/1273) | Shard L2 swimlane collector accumulation | DFX / profiling | — |
| [#1262](https://github.com/hw-native-sys/simpler/pull/1262) | Hoist dep-gen + L2 swimlane collectors to common | DFX / profiling | — |
| [#1278](https://github.com/hw-native-sys/simpler/pull/1278) | Add st-a5 / st-sim-a5 DFX per-feature smoke steps | DFX / profiling | — |
| [#1254](https://github.com/hw-native-sys/simpler/pull/1254) | Bind PMU/DFX artifact validation to the current run | DFX / profiling | — |
| [#1279](https://github.com/hw-native-sys/simpler/pull/1279) | Parallelize AICore handshake across AICPU threads | 性能 | — |
| [#1235](https://github.com/hw-native-sys/simpler/pull/1235) | Drop AICPU cache invalidate/flush on a5 | 平台 / a5 | — |
| [#1282](https://github.com/hw-native-sys/simpler/pull/1282) | Fresh managed pto-isa checkout at pinned commit | 构建 / CI | — |
| [#1283](https://github.com/hw-native-sys/simpler/pull/1283) | Force pto-isa checkout dirty-state recovery | 构建 / CI | — |
| [#1290](https://github.com/hw-native-sys/simpler/pull/1290) | Gate CI jobs on pre-commit; fix detect-changes filters | 构建 / CI | — |
| [#1250](https://github.com/hw-native-sys/simpler/pull/1250) | Fix ring-buffer / orchestrator backstop comments | 文档 | — |
| [#1302](https://github.com/hw-native-sys/simpler/pull/1302) | Add comment-content rule; fix rules index | 文档 | — |

共 31 个 PR;7 个用户可见(#1130 #1256 #1271 #1187 #1277 #1265 #1300)。

## L3 / 通信

### [#1130](https://github.com/hw-native-sys/simpler/pull/1130) L3-L2 message queue base transport · `+2937/-0, 8f` · ✓

在 #1015 orch-comm 原语(已能让 L2 AICPU 任务常驻并交换裸 payload/counter)之上,
加入有序消息队列**层**:面向那个常驻 L2 任务的双向 SPSC 队列。新增
`orch.create_l3_l2_queue(...)`、`L3L2Queue` Python 封装(`input.enqueue` /
`output.dequeue_into`)、L2 AICPU 队列 endpoint、描述符 ABI、
STOP/timeout/abort/poison 语义,以及用户文档(`docs/l3-l2-message-queue.md`)。

### [#1256](https://github.com/hw-native-sys/simpler/pull/1256) L3 post-fork zero-copy host buffers · `+834/-7, 5f` · ✓

新增 `Worker.create_host_buffer` / `free_host_buffer`:一块 born-shared 具名
shm,映射进每个 fork 出的 chip 子进程,基于其 `memoryview` 构建的 tensor 对
父/子进程零拷贝可见。支持在 L3 chip fork *之后*再分配子进程可见的 host buffer。
纯 Python;每轮开销中性。与 #1130 独立 —— 是进程间可见性机制,不是队列本身。

### [#1271](https://github.com/hw-native-sys/simpler/pull/1271) ibing / bidirectional_ring allreduce kernels · `+760/-9, 6f` · ✓

`allreduce_distributed` 的两个新 `--mode`:`bidirectional_ring`(两个互不相交
的 ring 同时利用两个 HCCS 方向,NPU 验证 P=2/P=4)与 `ibing`(IBing 交错双向
ring,NPU 仅验证 P=2;P≥4 在 push 模型 TPUT 下算法上不支持)。

### [#1187](https://github.com/hw-native-sys/simpler/pull/1187) L3-L2 message queue example + host-buffer staging · `+763/-213, 11f` · ✓

在 #1130 之上加入**惰性 host-buffer staging**:普通可读 host buffer 可入队、可写
的可接收输出(经队列自有的设备可见 arena 中转),而已注册的 `orch.alloc` tensor
走无 staging 快路。给出首个可运行的 DATA/STOP 示例。运行于 a2a3sim/a5sim/a2a3。

### [#1277](https://github.com/hw-native-sys/simpler/pull/1277) Enable a5 onboard L3-L2 orch comm; relocate examples · `+16/-391, 12f` · ✓

移除 a5 `DeviceRunner` 负支持覆盖,使 a5 onboard 走公共 L3–L2 通信路径;将
`l3_l2_message_queue` 与 `l3_l2_orch_comm_stream` 迁到 `examples/workers/l3/`,
标记为四平台均支持;为 a5 Bisheng CCE 限定 `pto::Shape`/`pto::Stride`。

### [#1289](https://github.com/hw-native-sys/simpler/pull/1289) Use TPUT in sim L3 worker examples · `+2/-85, 6f` · —

移除 `TPUT` 调用周围过时的 CPU-sim 标量拷贝兜底,因为 pinned PTO-ISA CPU 后端
已具备正确的 destination-first `TPUT` 语义。保留 ibing snapshot 的 CPU-sim 分支
(模拟另一种可见性约束)。示例清理,无行为变化。

## Kernel / 示例

### [#1265](https://github.com/hw-native-sys/simpler/pull/1265) Normalize TPUSH/TPOP usage + lane-offset bridge · `+129/-89, 6f` · ✓

将 MIX GM-FIFO kernel 收敛到 pto-isa 默认语义:去掉冗余的手动 `prod.record()` /
`set*Status(false)`,依赖内置 TPUSH/TPOP/TFREE 的 record + 背压;新增
`docs/tpush-tpop.md`。用 `get_sub_block_id(args)` 修正 bgemm AIV 行寻址,并加入
临时 `tpipe_lane_byte_offset()` 桥接以规避 pinned pto-isa 在 1C2V 下
`get_subblockid()==0` 的 bug。去掉 `spmd_paged_attention` 的 pytest skip。

### [#1275](https://github.com/hw-native-sys/simpler/pull/1275) Unify SIMT scatter kernel on templated MSCATTER · `+6/-9, 1f` · —

移除 a5 SIMT 元素-scatter ST kernel 中的 `#ifdef __CPU_SIM` 分叉,使 CPU sim 与
a5 onboard 发出同一条模板化 `MSCATTER` 指令。仅测试 kernel。

## 调度 / worker 管理

### [#1296](https://github.com/hw-native-sys/simpler/pull/1296) Propagate early-dispatch from sync_start drain path · `+8/-0, 1f` · —

`propagate_dispatch_fanin` 此前只在正常 ready-pop dispatch 路径调用;
`sync_start` task 走单独的 drain 路径,从不传播。a2a3 tensormap 内部。

### [#1288](https://github.com/hw-native-sys/simpler/pull/1288) Early-dispatch trigger on any spare slot · `+31/-75, 2f` · —

Phase-4b 投机 early-dispatch 现在只要调度线程有空 slot 就跑,而非仅在完全空闲的
一遍。拆自 #1269。内部调度性能。

### [#1292](https://github.com/hw-native-sys/simpler/pull/1292) Flag alloc-tensor creators for early-dispatch · `+41/-0, 2f` · —

在 direct-only 模型下,`alloc_tensors` 内联完成的隐藏 task 未带 `allow_*` flag,
导致其 consumer 被排除出 early-dispatch。#1285 的后续。a2a3 tensormap 内部。

### [#1285](https://github.com/hw-native-sys/simpler/pull/1285) Direct-only early-dispatch, drop auto-chain · `+215/-44, 4f` · —

将 early-dispatch 限制为仅从被 flag 的 producer 触发(未 flag = 抑制),并移除
投机 auto-chain。a2a3 tensormap 内部重构。

### [#1269](https://github.com/hw-native-sys/simpler/pull/1269) Align early-dispatch MIX selection with normal dispatch · `+60/-27, 1f` · —

early-dispatch 现在按正常 dispatch 的方式选择 MIX cluster,并附带 staging/触发
清理。正常 dispatch 不变。内部。

### [#1259](https://github.com/hw-native-sys/simpler/pull/1259) Remove orphaned WorkerManager idle-picker methods · `+30/-62, 8f` · —

删除 #1009 迁移后遗留的四个零调用 host-only WorkerManager 方法,并把存活的
`pick_idle_excluding_eligible` 重命名为 `pick_idle`。host-only、无 wire
protocol。纯死代码清理。

### [#1297](https://github.com/hw-native-sys/simpler/pull/1297) Unify a2a3 early-dispatch with normal-dispatch primitives · `+310/-178, 16f` · —

让 a2a3 tensormap 调度器的 early-dispatch 与 normal-dispatch 路径共享 pop sizing、
gate helper、staging、排序(MIX 严格优先、IDLE 先于 PENDING、跨线程 idle 门控)
与 progress 统计;把混合的 early-dispatch 队列拆成按 shape 的
`early_dispatch_queues[3]`。内部调度重构。

### [#1263](https://github.com/hw-native-sys/simpler/pull/1263) Move fanin wiring to orchestrator; heap/task deadlock detection · `+732/-2024, 47f` · —

把 fanin/fanout wiring 从调度器的 SPSC wiring 队列移到 orchestrator submit 路径;
删除 `PTO2SpscQueue`、`WiringState` 及调度器侧 wiring-deadlock 检测器;用 per-slot
claim-once `ready_state` 串行化 ready 发布。dep-pool 死锁现复用 heap/task 分配器的
结构化 `report_deadlock`(head-of-line 检查 + 超时兜底)。内部调度重构 + 诊断统一。

## DFX / profiling

### [#1293](https://github.com/hw-native-sys/simpler/pull/1293) ACK-gate L2 swimlane rotation after early FIN · `+355/-119, 12f` · —

把 AICore `FIN` 写提前到 swimlane record 之前(完成信号早发 ~0.5 µs),并将
swimlane 时间戳门控在 `l2_swimlane_enabled`;新引入的竞态通过"仅在 AICore ACK
下一 buffer 首个 task 后才向 host 释放轮转 buffer"来消解。profiling 内部
正确性 + 性能。

### [#1300](https://github.com/hw-native-sys/simpler/pull/1300) Improve L2 swimlane SPMD flow anchors · `+277/-132, 3f` · ✓

把每 task 的 complete 流箭头镜像到 Scheduler View(pid=3)与 Worker View(pid=4),
按 `func_id` + `task_id` 折叠 SPMD 依赖锚点(保持 MIX AIC/AIV 区分),把 resolve
渲染到独立 scheduler lane,并把 AIC/AIV setup preview 折进任务条、setup/kernel
时长入 hover args。对 trace 纯属新增;completion 归属不变。文档已更新。

### [#1301](https://github.com/hw-native-sys/simpler/pull/1301) Drop per-task wmb in AICPU complete_task · `+78/-94, 2f` · —

移除 `l2_swimlane_aicpu_complete_task` 中每条记录一次的 `wmb()`(`dsb st`);host
在 AicpuTask buffer 发布到 ready 队列之前不会读取它,故该 per-record 屏障冗余。
profiling 内部性能。

### [#1276](https://github.com/hw-native-sys/simpler/pull/1276) Extract AICPU device profiler engine · `+624/-646, 8f` · —

引入共享的 `DeviceProfilerEngine<Module>`,集中此前在各 AICPU collector 间重复
的 enqueue/pop/switch-buffer 层。重构。

### [#1273](https://github.com/hw-native-sys/simpler/pull/1273) Shard L2 swimlane collector accumulation · `+403/-172, 5f` · —

为多线程 L2Swimlane collector 增加 shard 感知的 host 累加,在 reconcile/export
时合并各 collector 的记录/计数。a2a3 + a5。内部。

### [#1262](https://github.com/hw-native-sys/simpler/pull/1262) Hoist dep-gen + L2 swimlane collectors to common · `+108/-3745, 23f` · —

将 host 侧与 AICPU 侧的 DepGen 和 L2 Swimlane collector 从 a2a3/a5 各自的树迁到
`src/common/platform`;更新 onboard/sim 的 CMake 列表。纯去重重构。

### [#1278](https://github.com/hw-native-sys/simpler/pull/1278) Add st-a5 / st-sim-a5 DFX per-feature smoke steps · `+109/-51, 4f` · —

把 a2a3 的 DFX smoke 集(dep_gen、l2_swimlane、PMU、args_dump)镜像到 a5/a5sim
CI job,以验证 a5 DFX 采集流水线。仅 CI。

### [#1254](https://github.com/hw-native-sys/simpler/pull/1254) Bind PMU/DFX artifact validation to the current run · `+208/-110, 16f` · —

DFX scene test 现在会确认 glob 到的 `outputs/<label>_*` 目录属于本次调用,而非
取 mtime 最新者,避免过时目录被校验。测试框架加固。

## 性能

### [#1279](https://github.com/hw-native-sys/simpler/pull/1279) Parallelize AICore handshake across AICPU threads · `+185/-99, 5f` · —

将 AICore 计算握手(此前单个 AICPU 线程)分摊到其他 AICPU 核,削减每 kernel 的
固定开销 —— 设备侧提速 3~22%,小 kernel 上最明显。无 API 变化。

## 平台 / a5

### [#1235](https://github.com/hw-native-sys/simpler/pull/1235) Drop AICPU cache invalidate/flush on a5 · `+49/-103, 10f` · —

a5 AICPU 数据缓存与 DMA/HBM 路径一致,故移除 a3 需要的显式 `DC CIVAC`/`DC CVAC`
调用(deinit 路径、调度器 async-wait 轮询、SDMA completion 读、PMU collector);
顺序仍由既有的 acquire/release 原子保证。a2a3 仍需这些 invalidate。内部 a5
runtime + cache-coherency 文档更新。

## 构建 / CI

### [#1282](https://github.com/hw-native-sys/simpler/pull/1282) Fresh managed pto-isa checkout at pinned commit · `+250/-94, 3f` · —

仅当受管 pto-isa checkout 是 pin 的干净检出时才复用,否则重新 clone —— 绝不在
脏/错版本树上 `git checkout`,从而保证编译所依据的 ISA 逐字节等于 pin。

### [#1283](https://github.com/hw-native-sys/simpler/pull/1283) Force pto-isa checkout dirty-state recovery · `+10/-8, 2f` · —

强制受管 PTO-ISA checkout detach 到 pin commit,丢弃使 macOS sim CI 在 pytest
启动前失败的脏 tracked 文件。

### [#1290](https://github.com/hw-native-sys/simpler/pull/1290) Gate CI jobs on pre-commit; fix detect-changes filters · `+14/-10, 2f` · —

将耗 runner 的 job 门控在 `pre-commit`(lint/format 失败在硬件测试消耗 runner
前短路),并修正 `detect-changes` 的 arch 路径过滤,使各 arch 专属改动只触发其
自身平台。

## 文档

### [#1250](https://github.com/hw-native-sys/simpler/pull/1250) Fix ring-buffer / orchestrator backstop comments · `+18/-12, 6f` · —

改写把 `get_sys_cnt_aicpu()` 错误描述为 MMIO 读的 ring-buffer / orchestrator
死锁 backstop 注释(它其实是廉价的 `cntvct_el0` 系统寄存器读);说明 1024-spin
门为何存在。仅注释。

### [#1302](https://github.com/hw-native-sys/simpler/pull/1302) Add comment-content rule; fix rules index · `+56/-1, 2f` · —

新增 `.claude/rules/comments.md`(注释陈述当下不显然的事实,绝不写变更历史),
并修正 `CLAUDE.md` 中过时的 rules 索引。仅注释/文档。
