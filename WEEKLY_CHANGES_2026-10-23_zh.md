# simpler 每周对外变更（2026-10-23 ~ 2026-10-29）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1.1. 通信 buffer 的物理大小必须按 64 字节对齐 — [#2672](https://github.com/hw-native-sys/simpler/pull/2672)

*L3/L4 通信域分配；在后端分配前进行验证。*

**原因:** 命名通信 buffer 按顺序连续放置，任意物理大小可能使下一个 buffer 或 rank window 落在缓存行内部。调用方必须显式填充物理大小，逻辑元素数量无需填充。

**实现:** `CommBufferSpec.nbytes` 必须为正的 64 倍数，`window_size` 也必须为 64 的倍数且覆盖所有 buffer；不合法的请求抛出 `ValueError`。Simpler 不会自动填充。

```diff
-        buffers=[CommBufferSpec(name="notify_counter", dtype="int32", count=1, nbytes=4)],
+        buffers=[CommBufferSpec(name="notify_counter", dtype="int32", count=1, nbytes=64)],
```

取自 `tests/st/worker/comm_domain/async_notify/test_async_notify.py`；外围的 `window_size=4 * 1024` 已满足约束。

---

## 二、新特性

### 2.1. 统一的 domain Buffer 访问与跨 run 缓存复用 — [#2668](https://github.com/hw-native-sys/simpler/pull/2668)

*L3/L4 通信域 Python API 与共享运行时；同样影响仓库外调用方，具体能力受后端支持范围限制。*

**原因 1：在 L4 父编排中，原来不能直接拿通信域的 Buffer 构造 Tensor 参数。** L3 可以直接取本地 Buffer；L4 则必须把 `domain_id` 交给 L3 子编排，再由子编排查找 Buffer、构造 Tensor。同样是给 kernel 准备输入参数，用户要按层级写两套处理逻辑。

**以前怎么用：** L4 传 ID，L3 查找并构造 Tensor。下面只展示一个输入的传递，省略其余 kernel 参数、初始化和子编排内部的提交。

```python
# Before: L4 passes an ID; L3 looks up the Buffer and builds the Tensor.
# In the L4 callback:
args = TaskArgs()
args.add_scalar(domain.domain_id)
orch.submit_next_level(forward_handle, args, cfg, worker=node)

# In the L3 forward callback:
payload = orch.get_global_domain(int(args.scalar(0)))[0].buffers["payload"]
chip_args.add_tensor(payload.tensor([_NUMEL], DataType.FLOAT32), TensorArgType.INPUT)
```

**现在怎么用：** L4 通过 `domain.member(rank).buffers["payload"]` 直接得到逻辑 Buffer，构造 Tensor 后传给 L3；L3 接收并转发 Tensor 即可。

```python
# After: L4 builds the Tensor; L3 forwards it.
# In the L4 callback:
args = TaskArgs()
payload = domain.member(rank).buffers["payload"]
args.add_tensor(payload.tensor([_NUMEL], DataType.FLOAT32), TensorArgType.INPUT)
orch.submit_next_level(forward_handle, args, cfg, worker=node)

# In the L3 forward callback:
chip_args.add_tensor(args.tensor(0), TensorArgType.INPUT)
```

**怎么解决的：** L3 和 L4 都提供相同的 Buffer/Tensor 访问方式，运行时负责把引用转发到所属 chip，用户不必仅为取 Buffer 把构造参数的逻辑移到子编排。L3 原来的 `local_context(...)` 仍可使用；新接口不会暴露远程设备地址。

**原因 2：包含通信域 Tensor 的 `args`，原来不能在后续 run 中直接复用而不再获取 domain。** 即使通信域设置了 `retain_after_run=True`，旧版仍要求后续 run 显式获取 domain 来登记使用。用户已经构造好的参数，不能仅靠再次提交就完成这项登记。

**以前怎么用：** 第一轮保留了名为 `tp` 的通信域；第二轮重新获取 domain、取得 Tensor 并构造参数。

```python
# Before: look up the retained domain and build arguments in the later run.
def second(orch, _args, cfg):
    domain = orch.get_domain("tp")
    payload = domain.local_context(0).buffers["payload"]
    args = TaskArgs()
    for _ in range(2):
        args.add_tensor(payload.tensor([_NUMEL], DataType.FLOAT32), TensorArgType.INPUT)
    args.add_tensor(output.tensor([_NUMEL], DataType.FLOAT32), TensorArgType.OUTPUT_EXISTING)
    orch.submit_next_level(chip, args, cfg, worker=0)

worker.run(second)
```

**现在怎么用：** 第一轮构造的完整 `args` 保存在调用方作用域，第二轮直接提交同一个对象。下面仅展示第二轮；domain 仍然保留且未释放，参数引用的其他 Buffer 也仍然有效。

```python
# After: args is the same TaskArgs built and retained from the first run.
def second(orch, _args, cfg):
    orch.submit_next_level(chip, args, cfg, worker=0)

worker.run(second)
```

**怎么解决的：** 提交 `args` 时，运行时自动识别其中的通信域 Buffer，并登记当前 run 的使用。因此，用户可以直接跨 run 复用这组参数，不必在每个使用它的回调里额外获取 domain。这项变化针对通信域 Tensor 的使用追踪，并不是说普通 `TaskArgs` 以前都不能复用。

以上是按真实测试整理、统一变量和省略无关参数后的用法示例：修改前核对 `abd52d666^` 的 `tests/st/worker/comm_domain/test_unified_domain.py`，修改后核对 `abd52d666` 的该测试及 `test_domain_tensor_remote.py`。

限制：自动登记针对 Buffer/Tensor 使用。若只传 ref/rank 标量，所有者仍须在当前 run 调用 `get_domain(...)`。借用 handle 不能拥有释放权限；回收未确认时 `freed=False`。

### 2.2. A3/A5 的 Torch-NPU 集成示例与验证 — [#2687](https://github.com/hw-native-sys/simpler/pull/2687) [#2693](https://github.com/hw-native-sys/simpler/pull/2693) [#2696](https://github.com/hw-native-sys/simpler/pull/2696) [#2702](https://github.com/hw-native-sys/simpler/pull/2702) [#2704](https://github.com/hw-native-sys/simpler/pull/2704) [#2705](https://github.com/hw-native-sys/simpler/pull/2705) [#2701](https://github.com/hw-native-sys/simpler/pull/2701) [#2703](https://github.com/hw-native-sys/simpler/pull/2703) [#2709](https://github.com/hw-native-sys/simpler/pull/2709) [#2718](https://github.com/hw-native-sys/simpler/pull/2718)

*集成示例与验证：`examples/workers/l2/framework_eager/`、`tests/st/worker/framework_eager/`，以及配套环境选择和 CI；覆盖 A3/A5 各自支持的范围。*

**原因：** 用户把 Simpler 计算放进 Torch-NPU 程序后，需要确认它能与前后的 Torch-NPU 操作正确衔接。例如“Torch-NPU 写入输入 → Simpler 计算 → Torch-NPU 使用输出”，必须遵守 stream 依赖，且排队等待时输入输出 Tensor 的存储仍然有效。单独运行 Simpler kernel 的测试不能代替这条框架调用路径的验证。

**以前：** 仓库缺少通过真实框架发射队列调用公开 `Worker` API 的这组示例和验证入口。用户接入时缺少可参照、可运行的完整调用示例。

**现在：** 用户可以运行新增的示例，验证框架队列回调中的 `Worker` 调用是否保持正确的执行顺序、Tensor 生命周期和结果。扩展示例还覆盖共享存储的 INPUT/INOUT、跨调用持久状态、逐调用诊断输出，以及预检拒绝后的恢复。

**使用示例：** 在已配置 Torch-NPU/CANN 依赖的环境中，运行以下套件，验证“写入输入 → Simpler 计算 → 使用输出”这类调用链及上述边界情况：

```bash
.claude/skills/onboard-arch-precheck/check.sh a2a3
task-submit --device auto --device-num 1 --max-time 900 --run \
  'python -m pytest tests/st/worker/framework_eager --platform a2a3 --device "$TASK_DEVICE" --test-environment torch_npu --manual include --max-parallel 1 -p no:xdist -v'
```

**如何使用这项新增内容：** 从 `examples/workers/l2/framework_eager/` 参考调用写法，通过 `tests/st/worker/framework_eager/` 检查集成行为。这些 PR 新增的是示例与验证覆盖；队列调用和相关运行时能力并非本周才引入。2.3 则将已有 Worker 调用能力用于具体的 Qwen 模型适配。

环境预检要求 CANN 至少 9.0，并检查固定版本的 Torch 依赖。在匹配硬件上将两个命令的平台改为 `a5` 可选择 A5。A5 HBG 逐任务参数采集仍不支持，测试验证拒绝行为；HBG ScopeStats 仅含元数据。运行时 close 修复另见 #2697。

### 2.3. 固定形状 Qwen3-14B Torch-NPU 适配器 — [#2734](https://github.com/hw-native-sys/simpler/pull/2734)

*仅 A3 / `host_build_graph` 的模型集成示例；不修改 `src/`。2.2 验证小算子的通用框架调用行为，本节提供固定形状 Qwen3-14B decode 的适配器。*

**原因:** 已有的基于 fixture 的 Qwen runner 没有面向固定发布产物、接收调用方张量存储和 stream 上下文的 Torch-NPU eager 适配器。

**实现:** `TorchDecode` 通过 level-2 Worker 使用 25 参数发布产物，保留存储直到完成并显式关闭资源。smoke 执行两个 decode 步骤，验证有限 logits 和活动 KV 槽位，分别记录执行与清理结果。

```bash
# In the configured Torch-NPU/CANN environment, after the a2a3 precheck:
task-submit --device auto --device-num 1 --max-time 900 --run   'TASK_QUEUE_ENABLE=1 python examples/a2a3/host_build_graph/qwen3_14b_serving_effective/run_torch_eager.py --artifact /path/to/release --model /path/to/Qwen3-14B --prompt-ids /path/to/prompt-3338-token-ids.json --device "$TASK_DEVICE" --output /path/to/result.json'
```

一个活动请求填充至 batch 16，其余行使用私有 KV 页。返回 logits 的存储会复用。零前缀 smoke 不证明 prefill 数值正确性，也不构成 vLLM Engine 集成。

### 2.4. 独立的 Direct MPI 健康超时 — [#2741](https://github.com/hw-native-sys/simpler/pull/2741)

*Direct MPI 拓扑与 `vector_add_mpi_direct_l3` 示例。*

**原因:** 心跳丢失检测原先使用 session timeout，因此允许长命令也会延长发现 executor 无响应的时间。

**实现:** 可独立于 `session_timeout_s` 设置 `health_timeout_s`。省略或为 null 时保持原回退行为。心跳维持健康状态，但不会延长命令截止时间。

```python
# Add to the existing Direct MPI topology configuration.
topology_config.update(
    session_timeout_s=120,
    health_timeout_s=10,
    heartbeat_interval_s=1,
)
```

`heartbeat_interval_s` 必须短于实际健康超时。启动和关闭预算不变。示例提供 `--session-timeout 120 --health-timeout 10`。

### 2.5. Direct MPI 逐 rank 清理结果 — [#2665](https://github.com/hw-native-sys/simpler/pull/2665)

*Direct MPI 运行时与 supervisor；不限于示例。*

**原因：** 多机任务计算正确、launcher 成功退出，并不能分别说明每个 rank 是否收到关闭命令，以及是否成功关闭自己的 Worker、释放本地 Buffer。用户需要逐 rank 的反馈，才能区分“已清理”“清理失败”和“没有收到结果”。

**以前：** `run_supervisor(...)` 返回 launcher 的退出码，用户主要据此判断整个任务的结果，缺少单独的逐 rank 清理报告。退出码为 0 不能作为每个 rank 均完成清理的逐项确认。

**现在：** 每个 rank 向外部 supervisor 报告关闭与清理进展。调用方传入 `cleanup_reports` 字典，即可分别查看各 rank 的结果；supervisor 也会输出 `mpi_direct_cleanup` JSON 摘要。以下接在已有的拓扑文件和 controller 入口配置之后：

```python
from simpler.mpi_direct_supervisor import run_supervisor

reports = {}
try:
    result = run_supervisor(
        str(topology_path), CONTROLLER_TARGET, cleanup_reports=reports
    )
finally:
    for rank, report in sorted(reports.items()):
        print(rank, report.command, report.cleanup, report.failures)
```

**如何读结果：** 假设有三个远端 L3 rank，可能得到以下结果（示意，不是实际运行记录）：

| Rank | command | cleanup | Meaning |
| --- | --- | --- | --- |
| 1 | `observed` | `succeeded` | 收到关闭命令，本地清理操作成功返回 |
| 2 | `observed` | `failed` | 收到关闭命令，但本地清理失败；查看 `failures` |
| 3 | `unknown` | `unknown` | 没收到报告，不能判断是否清理完成 |

**怎么解决的：** 将“收到关闭命令”和“本地清理结果”分开记录，通过独立 TCP 通道传给 supervisor，不再仅依赖整个 MPI 任务的退出码。只有关闭命令报告、尚无最终清理报告时，`cleanup` 也保持 `unknown`。L4 的关闭由本地发起，因此它的 `command=not_observed` 不表示漏收了远端关闭命令。

这项能力提供清理结果的可观察性，不会自动修复清理失败。`cleanup=succeeded` 只表示该 rank 的本地关闭操作成功返回，不证明进程已退出或所有外部资源均已回收。所有 MPI host 必须能连接 supervisor 的 TCP 监听端口。

---

## 三、用户可见问题修复

| PR | Fix description |
| --- | --- |
| [#2749](https://github.com/hw-native-sys/simpler/pull/2749) | 板上 a2a3/a5：同一进程、同一设备上重叠的执行 Worker 现在明确报错；须确认清理后再初始化替代者。AICPU 清理不确定时保留所有权以供重试。 |
| [#2697](https://github.com/hw-native-sys/simpler/pull/2697) | 直接 chip 的 `Worker.close()` 即使调用方未等待，也会排空已接受的 handle，保留存储并报告先前未传递的执行错误。 |
| [#2695](https://github.com/hw-native-sys/simpler/pull/2695) | 板上 a2a3/a5：native 排空未确认时阻止后续任务并保留资源，避免不安全复用。 |
| [#2651](https://github.com/hw-native-sys/simpler/pull/2651) | 板上 a2a3/a5：新运行时 SO 上传采用进程专属清理路径，重置后重新发布；历史共享根目录上传文件保持不变。 |
| [#2757](https://github.com/hw-native-sys/simpler/pull/2757) | 板上上传失败现在在 host 显示阶段、errno 和字节数，不再只有含糊的 bootstrap 失败；真实 CANN 错误保留原码。 |
| [#2688](https://github.com/hw-native-sys/simpler/pull/2688) [#2753](https://github.com/hw-native-sys/simpler/pull/2753) | A5 HBG 的时钟采样早于最新共享进度时间戳时，不再错误触发超时。 |
| [#2736](https://github.com/hw-native-sys/simpler/pull/2736) | 层级 run 在提交关闭与激活并发时，不再丢失执行状态，避免完成过程停滞。 |
| [#2689](https://github.com/hw-native-sys/simpler/pull/2689) | a2a3/a5 TMR MIX 任务保留超过 tracker 64 位边界的可用 cluster，不再丢失或错误选择它们。 |
| [#2652](https://github.com/hw-native-sys/simpler/pull/2652) | HBG AUTO/MANUAL scope 在并发异步 Graph 录制中保留请求的模式；公开 scope 调用写法不变。 |
| [#2656](https://github.com/hw-native-sys/simpler/pull/2656) | Direct MPI region 操作在会话失败或退役后拒绝过期 registry/session 视图，不再继续使用失效 endpoint。 |
| [#2728](https://github.com/hw-native-sys/simpler/pull/2728) | a2a3sim/a5sim 拒绝缺失或不匹配目标元数据的 kernel；已有 CPU kernel 镜像需按所选平台重新构建。 |
| [#2729](https://github.com/hw-native-sys/simpler/pull/2729) | 异步录制的 HBG Graph profiling 阶段保留原提交索引，不再归属错误提交。 |
| [#2742](https://github.com/hw-native-sys/simpler/pull/2742) | a2a3 HBG timing 日志不再包含常规 QPROBE 遥测；查看这些队列需启用 debug 日志。 |
| [#2677](https://github.com/hw-native-sys/simpler/pull/2677) | 普通 args dump 避免在停止未获证明时进行不安全恢复；`dropped_records_complete=false` 表示丢失计数只是下界，零值不证明无丢失。 |
| [#2684](https://github.com/hw-native-sys/simpler/pull/2684) | 普通 ScopeStats 导出以 null 和 `partial_cut_unknown` 保留未知计数；离线图标注不完整或未配对样本，不再显示为健康的零统计。 |
| [#2743](https://github.com/hw-native-sys/simpler/pull/2743) | a2a3 paged_attention_unroll 场景 kernel 避免向量读取完成前覆盖 Softmax 输入；修复范围是这些 HBG/TMR kernel，而非全部运行时 kernel。 |
