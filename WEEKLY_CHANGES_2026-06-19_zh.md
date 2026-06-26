# simpler weekly external changes (2026-06-19 ~ 2026-06-25)

本文档通过示例对比的方式展示核心接口与功能变更；详情请参阅各 PR。

---

## 一、接口变更

### 1. TaskArgs unified on the strided `Tensor`; `ContinuousTensor` dropped — [#1093](https://github.com/hw-native-sys/simpler/pull/1093)

**为什么:** TaskArgs、传输线协议以及绑定层承载的是 40 字节、仅支持连续布局的
`ContinuousTensor`，而运行时使用的却是 128 字节的带 stride 的 `Tensor` ——
同一条路径上存在两种 tensor 类型。任何 import 了 `ContinuousTensor` /
调用 `ContinuousTensor.make(...)` 的示例或测试，以及任何读取
`tensor->data` 的 orchestration kernel，都是基于一个运行时实际上并不使用的
类型编写的。

**如何实现:** `simpler.task_interface` 现在重新导出 `Tensor`(以及
`MAX_TENSOR_DIMS`)以替代 `ContinuousTensor`(以及
`CONTINUOUS_TENSOR_MAX_DIMS`);`Tensor.make(...)` 替代
`ContinuousTensor.make(...)`;orchestration C++ 通过 `buffer.addr` 而非
`.data` 读取设备指针。行为保持不变 —— 仍然是连续的、
`start_offset == 0`,非连续的 torch tensor 仍会被拒绝。

```diff
# examples/.../async_notify_demo/test_async_notify_demo.py
-from _task_interface import (..., ContinuousTensor, ..., TensorArgType)
+from _task_interface import (..., Tensor, ..., TensorArgType)

 args.add_tensor(
-    ContinuousTensor.make(
+    Tensor.make(
         data=domain.buffer_ptrs["notify_counter"],
         shapes=(1,), dtype=DataType.INT32, ...),
     TensorArgType.OUTPUT_EXISTING)
```

```diff
// orchestration C++ kernels read the device pointer via buffer.addr now
-__gm__ float *input = (__gm__ float *)input_tensor->data;
+__gm__ float *input = (__gm__ float *)input_tensor->buffer.addr + input_tensor->start_offset;
```

彻底切换,不保留别名 —— 旧名称已被删除。三个程序会一起重新构建(因此不存在
跨版本传输线协议的兼容问题),但陈旧的 editable wheel 必须重新同步。

---

## 二、新特性

### 1. Per-ring `runtime_env` sizing — [#1099](https://github.com/hw-native-sys/simpler/pull/1099) [#1128](https://github.com/hw-native-sys/simpler/pull/1128) [#1122](https://github.com/hw-native-sys/simpler/pull/1122)

**为什么:** 单一标量的 ring 尺寸,对于 scope 深度较深的 ring 来说太小,而对于
较浅的 ring 来说又浪费空间 —— 深层 kernel(例如 `qwen3_14b_decode`)对
`ring0..ring3` 施加的压力各不相同,而此前无法对它们独立设置尺寸。旧的
`ring_heap` 校验还会静默拒绝非 2 的幂次尺寸,导致某个压力测试用例可能会暗中
回退到 256 MiB 的默认值。

**如何实现:** 每个 ring 资源(`ring_task_window`、`ring_heap`、
`ring_dep_pool`)现在都是单个字段,既可接受 `int`(广播到全部四个 ring),也可
接受 4 元素列表(逐 ring 设置),此外还支持逗号分隔的 `PTO2_RING_*` 环境变量
形式;getter 始终返回一个 4 元素列表。(#1099 最初将其引入为一对标量字段加复数
数组字段;#1128 将它们合并为下面这种 int-or-list 字段 —— 请使用该形式。)
`ring_heap` 的 2 的幂次要求被取消(现在仅要求 `>= 1024`)。

```python
# Broadcast one size to every ring, or size rings 0..3 independently:
cfg.runtime_env.ring_task_window = 128                 # broadcast
cfg.runtime_env.ring_task_window = [128, 64, 32, 16]   # per-ring
cfg.runtime_env.ring_heap       = [8<<20, 4<<20, 2<<20, 1<<20]
cfg.runtime_env.ring_dep_pool   = [256, 128, 64, 64]
```

```bash
# Or via env (comma-separated = per-ring; single value = broadcast)
PTO2_RING_TASK_WINDOW=8192,16384,131072,524288
PTO2_RING_HEAP=134217728,268435456,402653184,536870912
```

每个 ring 的优先级:逐 ring 字段 > 标量/广播字段 > 逐 ring 环境变量 >
标量环境变量 > 默认值。#1122 为 L2/L3 的 `per_task_runtime_env` 示例补充了一个
完整可用的 `per_ring` 配置。如果你在本周中途采用了 #1099 的过渡性复数名称
(`ring_heaps` 等),请改回单数的 int-or-list 字段 —— 它们已被移除且没有
任何兼容垫片。

### 2. Remote-L3 Python session runtime (sim) — [#1011](https://github.com/hw-native-sys/simpler/pull/1011)

**为什么:** 此前 L3 orchestration 只能派发给进程内 / 片上 worker —— 无法将一个
符合条件的 L3 callable offload 到独立的远程 worker 进程。这是 remote-L3 拆分
落地的第一部分。

**如何实现:** 新增公开的 `RemoteCallable`、`RemoteWorkerSpec`、
`RemoteBufferHandle`、`RemoteBufferExport`、`RemoteTensorRef`,一个
`orchestrator.add_remote_worker(spec)` 入口,以及两个 console script。远程任务
只有在 `HELLO READY` 屏障之后才变为可用;callable 通过稳定的身份描述符进行
键控。

```python
from simpler.orchestrator import RemoteWorkerSpec
spec = RemoteWorkerSpec(endpoint="...", platform="a2a3sim",
                        runtime="tensormap_and_ringbuffer", transport="sim")
worker_id = orchestrator.add_remote_worker(spec)
```

```bash
simpler-remote-worker ...        # new console entry points
simpler-remote-l3-session ...
```

仅支持 sim transport —— A2 RoCE / A3 HCCS / A5 UB HCOMM 硬件 profile 以及
Remote CommDomain 都明确属于后续工作,若被请求会显式报错。

### 3. Runtime deadlock detection & pool back-pressure — [#1132](https://github.com/hw-native-sys/simpler/pull/1132) [#1147](https://github.com/hw-native-sys/simpler/pull/1147) [#1141](https://github.com/hw-native-sys/simpler/pull/1141) [#1144](https://github.com/hw-native-sys/simpler/pull/1144)

**为什么:** 当一次 `tensormap_and_ringbuffer` 运行卡死在某个资源池上时,它会以
四种无用的方式之一死掉 —— 每一种都经常耗费数小时调试。

**如何实现:** 现在每个资源池 / 等待路径都会进行反压、恢复,或带着精确的
device-log 根因报错:

| 资源池 / 等待路径 | 改前 | 改后 |
| --- | --- | --- |
| task 分配器 / heap([#1132](https://github.com/hw-native-sys/simpler/pull/1132)) | 晦涩的 `507018` 挂起 | 结构性死锁证明 + 500 ms 兜底 → device log 中给出根因 |
| tensormap entry pool([#1147](https://github.com/hw-native-sys/simpler/pull/1147)) | 耗尽时硬性 `always_assert` **崩溃** | 回收 + 反压;只有真正卡死时才报 `PTO2_ERROR_TENSORMAP_OVERFLOW` |
| wiring 队列 / dep_pool([#1141](https://github.com/hw-native-sys/simpler/pull/1141)) | 通用的约 2 秒调度器超时 | 精确的 wiring 死锁根因(`producer_blocked` 证书) |
| 其他每个等待循环([#1144](https://github.com/hw-native-sys/simpler/pull/1144)) | 致命错误已锁存,却仍挂起到某个下游超时 | 轮询 `orch_error_code`,快速退出 |

示例 —— 同一个分配器卡死,改前 vs 改后:

```text
# Before: opaque hang, only visible downstream
run_prepared failed with code 507018

# After: actual root cause in the device log
[PTO2] allocator deadlock: head task COMPLETED, all consumers released,
       scope still open — only scope_end can free it (ring 2)
```

结构性证明 = 队首 task `COMPLETED` + 所有 consumer 已释放 + scope 仍然打开;
500 ms 墙钟兜底位于 2 秒调度器 / 3 秒 STARS 超时之下。检测器仅用于报告(abort
路径保持不变);只有 entry pool 获得了恢复能力(单一的 `free_entries() >= needed`
快路径)。所有改动都在 a2a3 + a5 上镜像实现。

### 4. PTO-ISA build-vs-run revision validation — [#1096](https://github.com/hw-native-sys/simpler/pull/1096)

**为什么:** `simpler` 在两个阶段消费 PTO-ISA —— a2a3 onboard 运行时 `.so`
文件在 `pip install` 时针对 PTO-ISA 头文件编译,而在运行时用户可能选择一个
*不同的* revision(`--pto-isa-commit`、`SIMPLER_PTO_ISA_COMMIT`、
`PTO_ISA_ROOT`)。当二者出现分歧时,host 运行时与测试期 kernel 针对不同的头
文件编译,产生微妙的 ABI / 行为不匹配,而这些问题往往会在很久之后以不易察觉的
方式浮现。

**如何实现:** `pip install` 会将构建期的 PTO-ISA git commit 记录到
`build/lib/pto_isa_build.json`。在运行时,二进制查找会解析所选的 revision,并且
—— 仅对 a2a3 onboard 查找 —— 若它与记录的构建 commit 不同,则会以清晰的
host 侧错误提前失败。

```text
$ pytest ... --platform a2a3 --pto-isa-commit <other-sha>
RuntimeError: PTO-ISA revision mismatch — a2a3 onboard runtime built against
  <build-sha> but run-time selected <other-sha>; rebuild or align the pin.
```

没有该 JSON 的旧安装会跳过此检查(向后兼容);a5 和 sim 不在范围内。

### 5. Swimlane trace: scheduler phase-model redesign + AICore `receive_time` split — [#1004](https://github.com/hw-native-sys/simpler/pull/1004) [#1108](https://github.com/hw-native-sys/simpler/pull/1108)

**为什么:** 用户查看的 swimlane trace 存在两处缺口。(1) `head_OH` 把 NoC 传播
(受硬件限制)与 AICore 本地的 dcci+ack(可通过软件调优)混在一起,因此任何
"缩短 head_OH" 的调查都不得不去猜测自己看到的是哪一半。(2) 一个时间归因 bug:
第二次完成轮询会增加 phase 计数却不发出自己的 Complete bar,导致 FIN 时间戳被
渲染在任何 Complete bar *之外* —— trace 因此错误归因了工作完成的时刻。

**如何实现:** (1) 新增的 AICore `receive_time` 捕获产出逐 task 的
`receive_time_us` / `local_setup_us` / `propagation_us`,在每个 kernel bar 之前
会自动发出一个 `setup` bar,flow 箭头落在 `receive_time` 处,并且一个可选启用的
`--enable-swimlane-overhead` 标志会增加 8 条 Overhead-Analysis 计数器轨道。
(2) 调度器 phase 被重新分类为 6 个外部 / 1 个内部 / 1 个独立泳道,并在第二次
轮询之后发出一个 Complete bar —— 现在 100% 的 finish 事件都落在某个 Complete bar
之内(T0 181/181、T1 196/196、T2 202/202),并出现了新的 `wire` / `dummy` bar
以及统一的 `AICPU_N` worker 泳道。

```python
parser.addoption(
    "--enable-swimlane-overhead",
    action="store_true", default=False,
    help="Add the 8 Overhead Analysis counter tracks (per-engine "
         "idle/ready/overhead + system all/has overhead) to the swimlane JSON. "
         "Requires --enable-l2-swimlane + deps.json.")
```

硬切换:pid 重新编号没有兼容垫片,因此在新 converter 中打开的旧 `.json` 捕获
会显示错误的进程名 —— 请重新捕获。a2a3 获得完整功能;a5 仅获得重命名部分。

### 6. Dep viewer: SPMD block markers — [#1113](https://github.com/hw-native-sys/simpler/pull/1113)

**为什么:** 在 `deps_viewer`(#1084)中,SPMD task 的多重性是不可见的 ——
无论是文本还是 HTML 输出,你都无法区分一个单 block task 和一个 N-block SPMD
task。

**如何实现:** 新增 `block_num`(复用现有记录的 padding —— 布局不变)以及
`kernel_ids[]` 到 `deps.json`,将 SPMD block 计数贯穿 dep_gen 用于 a2a3 + a5,
并在文本中渲染 `SPMD block num = N`,在 HTML 中渲染红色边框、右侧 `xN` 徽章以及
一条图例条目。

```text
# deps.json now carries per-task multiplicity
"tasks": [{ "block_num": 8, "kernel_ids": [...] }]
# text:  SPMD block num = 8
# HTML:  red bordered node with an  x8  badge + legend
```

a2a3 直接携带 `block_num`;a5 则从 launch spec 的 `core_num` 取值。

### 7. AICPU callable prewarm — [#1089](https://github.com/hw-native-sys/simpler/pull/1089)

**为什么:** 对于 `tensormap_and_ringbuffer` 的已 prepare callable,AICPU 侧的
orchestration `.so` 是在第一次真正的 `run_prepared()` 上才被惰性
`dlopen`/`dlsym`,因此 prepare-then-run 的用户会在首次派发时承担这一开销
(device 墙钟约 6.5 ms)。

**如何实现:** 新增 AICPU 入口 `simpler_aicpu_prewarm_callable`,从
`prepare_callable()` 调用,它会物化并 `dlopen` 该 SO 并填充
`orch_so_table_`,而不运行任何 task;host 缓存状态仅在 device 加载成功后才提交,
prewarm 失败会回滚注册。无 API 变更 —— 仍是同样的 `prepare_callable()` /
`run_prepared()`。

```text
# Measured (T&R, a2a3): cost moves earlier, first run gets fast
first run_prepared()  device p50  6.456 ms -> 0.904 ms
prepare_callable()    device p50  0.923 ms -> 6.743 ms   (combined ~flat)
```

仅适用于 T&R device-orchestration callable;`host_build_graph` 的 prewarm 为
no-op。

### 8. L3 allreduce examples unified under `--mode {onephase,twophase,ring}` — [#1092](https://github.com/hw-native-sys/simpler/pull/1092)

**为什么:** `allreduce_distributed/`(mesh)和一个独立的
`allreduce_ring_distributed/` 树几乎重复了所有 setup 且逐渐发生漂移,而且不存在
mesh RS+AG(twophase)选项 —— 想要 ring allreduce 的用户不得不运行一个不同的
示例目录。

**如何实现:** 将二者合并到 `allreduce_distributed/`,由 `-m/--mode
{onephase,twophase,ring}` 驱动 kernel/orch 映射以及逐模式的 scratch 布局,新增了
一个 twophase kernel/orch,并删除了旧的 ring 目录。各模式的 golden 相同。

```bash
# Before: two separate example trees
python allreduce_ring_distributed/main.py -p a2a3sim -d 0-1   # removed

# After: one tree, mode selector (twophase is new)
python allreduce_distributed/main.py -p a2a3sim -d 0-1 --mode onephase
python allreduce_distributed/main.py -p a2a3   -d 0-3 --mode twophase
python allreduce_distributed/main.py -p a2a3   -d 0-3 --mode ring
```

任何指向 `allreduce_ring_distributed/` 的脚本都必须切换为 `--mode ring`。

### 9. qwen3-14B 2-layer decode example — [#1088](https://github.com/hw-native-sys/simpler/pull/1088)

**为什么:** 此前没有一个规范的、可直接运行的 qwen3 decode 示例,能让 simpler
开发者在不深入 pypto-lib / JIT codegen 的情况下运行。

**如何实现:** 在 `examples/a2a3/tensormap_and_ringbuffer/qwen3_14b_decode/` 下,
用一个融合的 2 层 `decode_fwd_layers`(N=2)SceneTestCase 替换了单层的
`qwen3_14b_decode` —— 包含 40 个 kernel 源文件(8 AIC + 31 AIV + orchestration)
外加一个 2 层 torch golden,参数设置与 vLLM serving 压力测试运行相匹配
(BATCH=16、MAX_SEQ=5500、decode seq_len=3500)。

```bash
python examples/scripts/run_example.py \
    -k examples/a2a3/tensormap_and_ringbuffer/qwen3_14b_decode/kernels \
    -g simpler_setup/goldens/qwen3_14b_decode.py -p a2a3 -c <commit>
```

当前标记为 `xfail(strict=False)`,等待已知的非确定性 SceneTestCase-L2 run-path
竞争问题解决。a2a3。

### 10. SDMA async-completion demo restored — [#1109](https://github.com/hw-native-sys/simpler/pull/1109)

**为什么:** onboard a2a3 的 `sdma_async_completion_demo`(通过一个 AICPU 查询
kernel 实现的 STARS-stream 异步完成)—— 即 SDMA 异步完成的可用示例 —— 曾被
#1068 的一个 `@pytest.mark.skip` 禁用,移除了用户从中复制的参考实现(#1067)。

**如何实现:** 移除该 skip,恢复这个 2 卡 onboard a2a3 demo。

```text
[SDMA] Created 48 STARS streams OK
[SDMA] STARS query AICPU kernel completed OK
```

仅 a2a3。

---

## 三、用户可见的缺陷修复

| PR | 修复说明 |
| ----------- | -------------------------------------------------------------- |
| [#1135](https://github.com/hw-native-sys/simpler/pull/1135) | 一个多 scope 的工作负载(例如 `paged_attention_manual_scope`、qwen-14B prefill)在运行途中以 `507018` 挂起(顺序回收卡死,heap 永不回收)—— 现已能完成。 |
| [#1091](https://github.com/hw-native-sys/simpler/pull/1091) | `spmd_paged_attention_highperf` 在长 KV 序列上产生错误输出(跨核同步读到了陈旧的 DDR);长序列(kv_seq 最高到 16384)现已正确。 |
| [#1097](https://github.com/hw-native-sys/simpler/pull/1097) | 单个 cluster 上混合 AIV-only + MIX 的工作负载(例如 MoE 流水线)将一个 MIX task 准入到了一个其 AIV 已经繁忙的 core group,导致派发冲突 / 错误结果。 |
| [#1138](https://github.com/hw-native-sys/simpler/pull/1138) | 间歇性的严重吞吐崩塌 —— AICPU 线程非确定性地落到了错误的 CPU cluster,在每次访问时都付出跨 NUMA 的代价。 |
| [#1156](https://github.com/hw-native-sys/simpler/pull/1156) | a2a3 mask-form row scatter 产生了交换的输出(并导致 Qwen3-14B decode 以 AICore `507018` 失败);通过升级固定的 pto-isa 修复。 |
| [#1086](https://github.com/hw-native-sys/simpler/pull/1086) | `paged_attention_manual_scope` Case1 间歇性触发 `507018` FLOW_CONTROL_DEADLOCK,原因是约 65k 个 task 超出了退役速度并填满了默认 task ring;通过将 `ring_task_window` 提升到 32768 来根治。 |
| [#1151](https://github.com/hw-native-sys/simpler/pull/1151) | 传入逐 ring `runtime_env` 覆盖的用户在 sanitizer 下间歇性触发 misaligned-load abort(从 pack(1) 传输线结构体进行非对齐的 8 字节读取)。 |
| [#1152](https://github.com/hw-native-sys/simpler/pull/1152) | 在 `--enable-dep-gen` 下,依赖驱动节奏的工作负载和大扇入的提交会丢弃 / 截断依赖记录(`dep_gen: … records dropped` 报错,deps.json / 依赖查看器中的图不完整);将每缓冲区的预算从 32→1024 提升后,这些 trace 得以保持完整(病态的“裸洪泛”场景仍受限速)。 |
| [#1115](https://github.com/hw-native-sys/simpler/pull/1115) | `scope_stats` HTML 报告使用了含糊的标签(`Scope alloc`、裸露的 `Scope` 表头);重新标注为 `Alloc per scope` / `Scope Index`,并采用更清晰的图表配色。 |
