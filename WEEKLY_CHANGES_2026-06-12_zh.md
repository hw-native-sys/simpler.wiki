# simpler 每周对外变更 (2026-06-12 ~ 2026-06-18)

本文档通过示例对比呈现核心接口与特性变更；详情见各 PR。

---

## 一、接口变更

### 1. dump 接口从 `dump tensor` 重命名为 `dump args` — [#1072](https://github.com/hw-native-sys/simpler/pull/1072)

**Why（为什么）：** dump 子系统最初只支持 tensor（`--dump-tensor`、
`tensor_dump.json`），但 #1028 将其扩展为同时抓取 scalar 参数。CLI 标志、
manifest 文件名、viewer 与运行时符号中以 `tensor` 为中心的命名已不再准确——
它现在 dump 的是 *args*（tensor **和** scalar），旧名称会产生误导，且
`tensor_dump.json` 的文件名暗示内容仅含 tensor。

**How（如何解决）：** 将整个接口从 `dump tensor` 重命名为 `dump args`：CLI
标志 `--dump-tensor` → `--dump-args`，manifest `tensor_dump.json` →
`args_dump.json`，以及运行时 helper / host collector / sim `dlsym` / onboard
符号（`set_dump_tensor_enabled` → `set_dump_args_enabled` 等）。底层兼容字段
保持不变。任何传入 `--dump-tensor` 或读取 `tensor_dump.json` 的脚本或 CI 步骤
都需迁移。

```diff
- pytest tests/st/<case> --platform a5sim --dump-tensor 2
+ pytest tests/st/<case> --platform a5sim --dump-args 2
```

dump 的 *level* 语义不变：`1` = 部分（仅 `Arg::dump(...)` 标记的参数），
`2` = 全量，`3` = 全量但仅 JSON。仅名称变化。

---

### 2. 每核参数上限重新平衡：tensor 16→32，scalar 32→16 — [#1056](https://github.com/hw-native-sys/simpler/pull/1056)

**Why（为什么）：** 树内 tensor 用量最大的 kernel
（`spmd_paged_attention_highperf`）已经用了 **15** 个 in-core tensor——距旧的
`CORE_MAX_TENSOR_ARGS=16` 上限仅剩一个槽位——所以任何 kernel 再增加一个 tensor
参数都会溢出。需要在不增大 512 B dispatch payload 的前提下提升该上限，否则会
增加每次 dispatch 的延迟。

**How（如何解决）：** 将 `CORE_MAX_TENSOR_ARGS` 16→32，`CORE_MAX_SCALAR_ARGS`
32→16，保持 tensor+scalar 之和为 48，从而 `PTO2DispatchPayload` 仍为 512 B，
dispatch 热路径不变。kernel 现在最多可绑定 32 个 in-core tensor；但任何绑定
**超过 16 个 in-core scalar** 的 kernel 现在会超出下调后的 scalar 上限（仓库内
in-core scalar 最大用量为 8，故树内 kernel 安全）。

```diff
- inline constexpr int CORE_MAX_TENSOR_ARGS = 16;
- inline constexpr int CORE_MAX_SCALAR_ARGS = 32;
+ inline constexpr int CORE_MAX_TENSOR_ARGS = 32;
+ inline constexpr int CORE_MAX_SCALAR_ARGS = 16;
```

每任务 `PTO2TaskPayload` 的 tensor 区翻倍（仅冷路径，+1920 B / 任务槽）；
每次 dispatch 的热路径占用不变。

---

### 3. 方向感知的 host↔device tensor staging — [#1051](https://github.com/hw-native-sys/simpler/pull/1051)

**Why（为什么）：** `tensormap_and_ringbuffer` 的编排入口会把**每一个**非
`child_memory` 的 tensor 在**两个方向**都拷贝，忽略各参数的 `ArgDirection`。
因此 (1) 只读 `INPUT` tensor 在 run 结束时被无谓地 D2H 拷回——paged_attention
约 1 GB 的 `key_cache` + `value_cache` 主导了 host wall 时间——且 (2) 纯
`OUTPUT` tensor 被无谓地 H2D 拷入。

**How（如何解决）：** 按各 tensor 的 `ArgDirection` staging：(1) `INPUT` →
跳过 D2H 拷回；(2) `OUTPUT` → 跳过 H2D 拷入并改为在 device 上清零；`INOUT`
及任何无法确证为 IN/OUT 的，保持安全的双向默认。

| 指标 (paged_attention_unroll, a2a3) | 修复前 | 修复后 | 变化 |
| --- | ---: | ---: | ---: |
| host_wall | 78471 us | 35876 us | **−54.3%** |
| device_wall | 2788 us | 2763 us | ~0（噪声） |

**迁移说明：** 任何依赖**非零 host OUTPUT 初值**的 tensor 现在必须标记为
`INOUT`——否则未写入区域读出为 `0`（device 端清零），而非此前的 pool 分配器
残留内容。a2a3 与 a5 同步。

---

## 二、新特性

### 1. 通过 `CallConfig.runtime_env` 实现按任务 ring 尺寸 — [#1042](https://github.com/hw-native-sys/simpler/pull/1042)

**Why（为什么）：** 所有 L2 任务共享进程级 `PTO2_RING_*` 环境变量，因此当一个
L3 派发**多个** ring footprint 不同的 L2 任务（重任务想要大 heap / 宽 window，
轻任务用默认即可）时，无法独立设置各自尺寸。env 解析器还会静默丢弃非 2 的幂的
取值（旧 paged_attention 的 `2621440` heap）。

**How（如何解决）：** 在 `CallConfig` 中新增 `RuntimeEnv` 子结构——
`ring_task_window` / `ring_heap` / `ring_dep_pool` 嵌入 `cfg.runtime_env`——
贯通到 `tensormap_and_ringbuffer` 运行时，并通过 nanobind 与 scene_test 的
按用例 `config` 暴露。每个取值的优先级：`runtime_env` 字段 > `PTO2_RING_*`
环境变量 > 编译期默认值；`validate()` 强制 2 的幂 / 范围校验。

```python
cfg = CallConfig()
cfg.runtime_env.ring_task_window = 128   # power of 2, >= 4
cfg.runtime_env.ring_heap = 262144       # bytes/ring, power of 2, >= 1024
cfg.runtime_env.ring_dep_pool = 256      # 4 .. INT32_MAX
orch.submit_next_level(handle, args, cfg)
```

`host_build_graph` 接受但忽略这些字段（无 ring 子系统）；mailbox wire 增加
3 个 `uint64`，不破坏协议。

---

### 2. 诊断数据在异常 / hang 退出时得以保留（args dump + scope_stats） — [#1035](https://github.com/hw-native-sys/simpler/pull/1035) [#1054](https://github.com/hw-native-sys/simpler/pull/1054)

**Why（为什么）：** 当运行 hang 或异常中止（AICPU 调度 hang / AICore
op-timeout）时，device 上的诊断缓冲滞留且从不导出——恰恰在最需要它做定位时。
这影响了用户运行的两个面：1. args/tensor dump **不**写 manifest 且把已 dump 的
输入留在 device 上，于是 dump 为空（#1034）；2. 已记录在 in-flight 缓冲中的
scope_stats 记录被丢弃，于是 hang 的运行产出 **不到** scope_stats JSONL /
HTML（#1038）。

**How（如何解决）：** 为两者在异常路径上都加入 host 侧恢复。1.（args dump，
#1035）调度超时分支现在 `break` 到共享 flush，使 dump flush 在超时路径上执行；
新增 `dump_running_task_outputs` 抓取每个仍 RUNNING 任务的 in-flight GM
`OUTPUT`；host 在 op-timeout 错误返回上导出 manifest；当 AICPU 在 flush 前被
回收时，host 侧恢复直接从 device 内存拉取滞留记录；并重新调校超时链
（scheduler 2 s < op-exec 3 s < stream-sync 4 s），使 AICPU 在 STARS 回收 op
之前完成 dump。2.（scope_stats，#1054）host reconcile 恢复非空的 scope_stats
当前缓冲（跟踪已恢复的指针，使第二次 reconcile 不会重复追加），使已记录的记录
仍能导出。

```bash
# hang 的运行现在仍会产出 args_dump.json + payload 以及 scope_stats 输出：
pytest tests/st/<case> --platform a2a3 -d 0 --dump-args 2
```

最坏 hang 恢复延迟由约 1 s 升至约 4 s（为诊断价值可接受）。a5 + a2a3。
（#1035 合入早于 #1072 的重命名——当时标志为 `--dump-tensor`。）

---

### 3. `Arg::dump(...)` 支持按需 dump scalar — [#1028](https://github.com/hw-native-sys/simpler/pull/1028)

**Why（为什么）：** 部分 dump（`Arg::dump(...)`）此前只能选择 **tensor** 参数。
当任务行为依赖某个 scalar（一个 scale、一个 count）时，无法连同选中的 tensor
一起抓取该 scalar——只有全量 dump（level 2/3）才记录 scalar，而那会 dump 一切。

**How（如何解决）：** 扩展 `Arg::dump(...)` 使其可接受 scalar 左值（此前通过
`add_scalar` 添加）与 tensor 一起选择；一个 tensor/scalar 参数掩码驱动 AICPU
过滤，选中的 scalar 在 dispatch 前每任务 dump 一次。scalar 按**左值身份**
（已添加的槽位）选择，而非按值——像 `dump(1.0f)` 这样的临时量会被拒绝。

```cpp
args.add_scalar(scale);
args.dump(x, z, scale);   // 选择 tensor x、z 以及 scalar `scale`
```

若同一 scalar 左值被添加多次，`dump(lvalue)` 选择第一个匹配的 scalar 参数。
无参的 `args.dump()` 仍会 dump 该任务上的每个 tensor 与 scalar。

---

### 4. 依赖感知、MIX 感知的调度开销模型 — [#1039](https://github.com/hw-native-sys/simpler/pull/1039)

**Why（为什么）：** 旧的 `sched_overhead_analysis` 报告基于 core-time 的分解
（`decompose_per_core`、`compute_utilization`），无法区分依赖强制的空闲（一个核
合法地等待 producer）与真正的调度开销（已就绪但未派发的任务且有空闲核）——
因此数字夸大了开销，且 swimlane trace 中根本没有开销视图。

**How（如何解决）：** 在同一个依赖感知模型上重建 `sched_overhead_analysis`
（6 部分）并为 `swimlane_converter` 新增 **Overhead Analysis** 轨道：
`overhead(T)` 同时要求有空闲 T 核**且**有就绪但未派发的 T 任务；MIX 任务对两个
引擎都计为就绪工作；aicore-switch 按核报告并给出 makespan 上界（绝非所有核之和）。
swimlane 新增 8 个 counter 轨道以及每个任务条上的 `fanin-hint` / `fanout-hint`
度数。

```bash
# 在任务条上叠加新的开销轨道：
python -m simpler_setup.tools.swimlane_converter <trace> --overhead
```

所有占比均为 makespan 的百分比且依赖感知——绝非 core-time。a2a3 + a5。

---

### 5. `deps_to_graph` 以任务为中心的默认文本视图 — [#1044](https://github.com/hw-native-sys/simpler/pull/1044)

**Why（为什么）：** `deps_to_graph` 的默认文本输出混杂了两件事——投影
`deps.json` 的实现细节（tensor/source/arg 注解、`raw=` / `core=` / `scope=`）
与回答人类的图问题（"谁依赖这个任务？"）——因此既杂乱，关键任务语义又隐含不清：
任务 kind 不显式、`func=` 可能折叠三个 kernel 槽、`unknown` 把"本就无 func id"
和"无法确定"混为一谈。

**How（如何解决）：** 将默认文本视图重构为任务邻接契约——`SUMMARY` /
`TASK INDEX` / 每任务 `FANIN` / `FANOUT`——带显式 `kind=`
（`submit` / `dummy` / `alloc` / `unknown`）以及保留槽位的
`func_id=[aic,aiv0,aiv1]`（未激活槽保持 `-1`，绝不折叠）。HTML 仍为拓扑视图。
任何解析旧的注解密集文本的人都需适配新格式。

```text
TASK (0, 0) kind=submit func_id=[-1,0,-1] fanin=0 fanout=3
TASK (1, 2) kind=submit func_id=[-1,2,-1] fanin=2 fanout=1

=== TASK (1, 2) kind=submit func_id=[-1,2,-1] ===
FANIN 2
  <- (1, 0)
  <- (1, 1)
FANOUT 1
  -> (1, 3)
```

`--engine` 与 `--direction` 仍为 HTML 专用，在 text 模式下被拒绝。

---

## 三、用户可见的缺陷修复

| PR | 修复说明 |
| ----------- | -------------------------------------------------------------- |
| [#1031](https://github.com/hw-native-sys/simpler/pull/1031) | 当某 scope 的 heap 吞吐超过 `heap_cap` 时，scope_stats 每 scope 的 alloc / high-water 指标错误（中间的 wrap 被丢失） |
| [#1048](https://github.com/hw-native-sys/simpler/pull/1048) [#1058](https://github.com/hw-native-sys/simpler/pull/1058) | L2-swimlane 修复：即使有有效的 `deps.json`，AICPU 泳道仍显示 `func_-1`（且无 kernel 名）（#1048）；在 a5 上，`--enable-l2-swimlane` onboard 崩溃——collector 初始化 host SIGSEGV，随后 AICore `507000`（#1058） |
| [#1060](https://github.com/hw-native-sys/simpler/pull/1060) | 首次 AICore 启动可能耗时约 1.4 s 并触发 op-execute 超时（间歇 `207001` 级联）；调整启动顺序后降至约 0.4 ms |
| [#1063](https://github.com/hw-native-sys/simpler/pull/1063) | 仿真运行可能命中过早的 2 s 调度无进展超时（#1035 引入的回归），而非预期的 5 s 余量 |
| [#1074](https://github.com/hw-native-sys/simpler/pull/1074) | 在 drain 模式竞争下，`sync_start` 工作负载可能 hang 住 AICPU（`507018` / `507014`）并强制复位整卡 |
