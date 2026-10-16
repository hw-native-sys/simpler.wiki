# simpler 每周对外变更（2026-10-09 ~ 2026-10-15）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. Graph 参数与固定配置采用独立契约 — [#2546](https://github.com/hw-native-sys/simpler/pull/2546)

*两种架构的 `host_build_graph`；共享编排 API，也适用于其他仓库的调用方。*

**Why:**

1. **参数语义取决于传入的是变量还是临时值。** 旧接口中，假设 `int n = 3`，`add_scalar(n)` 将变量表达式（左值）判为动态参数，Graph 重放时刷新；`add_scalar(3)` 将临时值（右值）判为静态参数，作为固定值参与 Graph 复用检查。同样传入数值 3，仅写法不同就可能采用不同的重放与复用规则，每次刷新的参数与固定配置混在同一个边界里。
2. **Graph 被拒绝后可能静默地作为普通任务执行。** 调用方可能丢失 Definition 复用，却收不到提交错误。

**How:**

1. **边界标量每次调用都会刷新；固定值移入有类型的 Config。** 配置继承 `simpler::hbg::ConfigBase`，实现 `hash()` 和 `operator==`，函数体以 `const ConfigT &` 接收。转发 `args.scalar(i)` 可保留边界参数身份；传入数值则创建值槽。`add_static_scalar` 和 `add_static_scalars` 已移除。
2. **拒绝会锁存致命错误并返回 `has_error`。** `execute_block` 及普通任务回退路径已移除；提交时的容量错误报告 `SUBMIT_CAPACITY_EXCEEDED`（12）。同一键对应不相等的 Config 会被拒绝。

**对应 1** — 以下为 `tests/st/a2a3/host_build_graph/graph_execution/kernels/orchestration/graph_execution_orch.cpp` 中的原始变更行：

```diff
-void layer(const GraphTaskArgs &args, int variant) {
+void layer(const GraphTaskArgs &args, const LayerConfig &config) {
-    if (variant == 0) {
+    if (config.variant == 0) {
-void submit_layer(const GraphTaskArgs &args, int variant) { rt_submit_graph(&layer, args, variant); }
+void submit_layer(const GraphTaskArgs &args, int variant) { rt_submit_graph(&layer, args, LayerConfig{variant}); }
```

这里的 `LayerConfig` 保存 `int variant`，通过 `simpler::hbg::config_hash(variant)` 计算哈希，并按值比较。

**对应 2** — 以下为 `tests/ut/cpp/common/host_build_graph/test_hbg_graph_submit_failure.cpp` 中的原始断言变更：

```diff
-    EXPECT_TRUE(graph.execute_block) << "the caller runs the body itself instead";
+    EXPECT_TRUE(graph.has_error);
```

无配置重载仍通过 `DefaultConfig` 提供；Graph 边界允许包含零个张量。

---

## 二、新特性

### 2.0 异步提交：重叠 host 准备与设备执行，减少执行空档

异步提交将提交任务与等待完成分开，主要有三个动机：

1. **让 host 管理多次异步 launch，支撑 vLLM 等框架接入。** kernel mode 通过 L2 入口借用调用方已有的设备/context 和 stream，完成入队后返回，让 host 继续提交后续工作。这要求 host 跟踪每次 launch 的参数快照、执行顺序、完成边界和资源占用，保证设备仍在使用的资源不会被覆盖或提前回收。
2. **掩盖 L2 内部移到 host 的编排开销。** TMR 在 device 编排，HBG 将编排移到 host 后，多出一段 host 工作；希望将后继的这段编排、资源准备和提交，与前驱的 device 执行重叠。
3. **进一步掩盖 L3+ 的 host 编排与调度开销。** 更高层也有 host 工作，因此目标是将同一套异步提交与完成模型应用到所有层级，让各层的 host 开销尽量与 device 执行重叠。这些跨层能力目前仍在逐步补齐。

实现这一模型，需要在各层区分**可以共享、但必须按序串行复用的资源**，以及**执行重叠时必须独立保留的资源**；同时管理准备、提交、执行、完成和回收的生命周期，避免后继覆盖前驱仍在使用的资源，或在执行结束前提前回收。

**三轮时序示例：** 以下只画最终落到同一 chip 上的 A、B、C 三次执行，假设输入已就绪且满足重叠条件。每次先准备资源（`PREP`，含必要的数据上传），再提交（`^`），随后在设备执行（`EXEC`）；`WAIT` 表示已提交、等待前驱的设备完成依赖，`F` 表示 host 结果处理与清理。准备、执行、清理分别假设耗时 2、6、1，忽略 launch 调用自身耗时；数字仅作示意，非实测。

```text
Time        0     2     4     6     8     10    12    14    16    18    20 21
A host      [PREP]^                 [F]
A device          [-----EXEC A-----]

B host            [PREP]^                             [F]
B device                [---WAIT---][-----EXEC B-----]

C host                  [PREP]^                                         [F]
C device                      [---------WAIT---------][-----EXEC C-----]

PREP = resource preparation; ^ = enqueue after PREP
WAIT = queued device wait; EXEC = device execution; F = host cleanup
```

**节省哪些时间：**

- **准备与执行重叠：** A 在设备执行时，host 完成 B、C 的资源准备并提前提交，后继准备不再占用两次设备执行之间的时间。
- **收尾与后继执行重叠：** A 的设备执行结束后，B 即可开始，host 同时处理 A 的结果并清理；B、C 之间同理，后继入队无需等待前驱的 host 收尾。

示例中设备执行仍串行，总计算时间仍为 18；三次执行全部完成为 21，逐次准备、执行、清理则需 27。节省的是两段各 3 的设备空档，实际收益取决于资源准备耗时、数据依赖和调用方能否持续提交后继工作。

**流水线重叠支持情况** — L3 Program Worker 普通执行、关闭采集：

| 运行时 | A2/A3 onboard | A5 onboard | A2/A3、A5 sim |
| ------ | ------------- | ---------- | ------------- |
| HBG | 支持 depth N | 支持 depth N | 不支持重叠准备与提前入队 |
| TMR | 支持 depth N | 支持 depth N | 不支持重叠准备与提前入队 |

- 当前上述真机组合均已支持 depth N，没有仅支持 depth 2 的组合；2 是默认资源深度。实际 N 受资源获批和分配结果限制。
- TMR 重叠准备要求命中兼容的预建 arena 缓存；不兼容时等待前驱完成后再准备。

**新特性总览：**

| 编号 | 分类 | 新特性 | PR |
| ---- | ---- | ------ | -- |
| 2.1 | 异步提交相关 | 按 context 配置流水线资源容量 | [#2531](https://github.com/hw-native-sys/simpler/pull/2531) [#2571](https://github.com/hw-native-sys/simpler/pull/2571) |
| 2.2 | 异步提交相关 | A2/A3 TMR 后继入队不再等待前驱的 host 清理 | [#2560](https://github.com/hw-native-sys/simpler/pull/2560) |
| 2.3 | 异步提交相关 | 泳道采集支持入队深度二和三 | [#2514](https://github.com/hw-native-sys/simpler/pull/2514) [#2534](https://github.com/hw-native-sys/simpler/pull/2534) |
| 2.4 | 异步提交相关 | 每次 run 的泳道文件保存到各自的输出目录 | [#2563](https://github.com/hw-native-sys/simpler/pull/2563) |
| 2.5 | 异步提交相关 | 新增 Qwen 提前入队与设备 token 传递验证脚本 | [#2511](https://github.com/hw-native-sys/simpler/pull/2511) [#2568](https://github.com/hw-native-sys/simpler/pull/2568) |
| 2.6 | 其他特性 | Chip callable 支持 2048 个 kernel | [#2544](https://github.com/hw-native-sys/simpler/pull/2544) [#2551](https://github.com/hw-native-sys/simpler/pull/2551) |
| 2.7 | 其他特性 | 补充日志，将 AICore 故障对应到具体 kernel 和 run | [#2536](https://github.com/hw-native-sys/simpler/pull/2536) |
| 2.8 | 其他特性 | 完善超时失败日志，调整半程诊断日志的打印时机 | [#2424](https://github.com/hw-native-sys/simpler/pull/2424) |
| 2.9 | 其他特性 | 安装后的 wheel 携带源码来源信息 | [#2541](https://github.com/hw-native-sys/simpler/pull/2541) |
| 2.10 | 其他特性 | 减少 HBG host 绑定阶段的重复工作 | [#2566](https://github.com/hw-native-sys/simpler/pull/2566) |

### 2.1 按 context 配置流水线资源容量 — [#2531](https://github.com/hw-native-sys/simpler/pull/2531) [#2571](https://github.com/hw-native-sys/simpler/pull/2571)

*作为根节点的 L3 Program Worker；资源配额覆盖两种架构及两种运行时。仿真仍不支持提前入队。*

**Why:** 原来的逐槽数组与 mailbox 帧采用固定布局，资源容量最多为两套或三套；提高上限会扩大每个端点的固定存储。A5 HBG 此前还因 Python 配置检查和运行时只声明两套容量而拒绝三套请求。

**How:** `pipeline_depth=N` 现在按 context 申请资源配额，逐 run 的表和存储按实际配额创建。请求帧采用固定大小的池，只负责传递参数，子进程复制参数后即可归还；run 状态另存，保留到执行完成。因此不再固定最多三套，也不再按平台、运行时或单端点限制更大请求；仍要求由 L3 根 Worker 申请。

```python
from simpler import Worker

worker = Worker(level=3, platform="a2a3", runtime="host_build_graph",
                device_count=1, num_sub_workers=0,
                pipeline_depth=8, launch_depth=4)
```

此配置申请八套资源，完成前最多允许四个 run 已入队，设备算子仍串行执行。默认仍为 `pipeline_depth=2`、`launch_depth=1`；更大配额需要成功分配对应资源，显式请求未获满足会启动失败。泳道采集另有容量限制，见功能 2.3。

### 2.2 A2/A3 TMR 后继入队不再等待前驱的 host 清理 — [#2560](https://github.com/hw-native-sys/simpler/pull/2560)

*A2/A3 真机、`tensormap_and_ringbuffer`；覆盖一个或两个本地 chip 端点的三级 Worker。*

**Why:** A2/A3 TMR 原先可以在前驱执行时准备后继，但尚未启用已有的提前入队机制。后继 launch 仍需等待前驱设备执行结束，以及 host 完成输出回拷、状态处理和绑定清理，两个设备算子之间因此多了一段 host 开销。

**How:** 本 PR 为 A2/A3 TMR 启用已有的提前入队机制。设置 `launch_depth=2` 后，host 可在前驱执行时提交后继，由已有的设备完成依赖保证算子串行执行并安全复用共享工作区。失败诊断沿用已有的逐 run 终态记录，删除可能读到后继状态的共享状态头回退；仿真补接已有结果区，仍不支持提前入队。

```python
from simpler import Worker

worker = Worker(level=3, platform="a2a3", runtime="tensormap_and_ringbuffer",
                device_count=1, num_sub_workers=0, launch_depth=2)
```

此示例使用默认 `pipeline_depth=2` 即可。重叠准备要求命中兼容的预建 arena 缓存。设备算子仍串行执行；仿真、诊断联合入队和存活的通信资源仍不在提前入队能力范围内。更大资源配额与入队深度按功能 2.1 配置。

### 2.3 泳道采集支持入队深度二和三 — [#2514](https://github.com/hw-native-sys/simpler/pull/2514) [#2534](https://github.com/hw-native-sys/simpler/pull/2534)

*泳道采集时提前入队：A2/A3 真机 `host_build_graph`；共享采集器的变更也服务于其他调用方。*

**Why:** 原来的提交检查在任一 run 开启诊断时都会禁止提前入队。因此开启泳道采集后，后继必须等前驱完成，同一配置会比关闭诊断时呈现更浅的流水线。

**How:** 将记录计数器清零从 host 准备阶段移到设备执行初始化，并在开始采集时保存本次执行的元数据，避免后继准备时清零前驱计数器或覆盖其元数据。在已有的逐 run 记录保留机制上，放开相同 `TASK_TIMING`（1）或 `SCHEDULE_TIMING`（2）级别的提前入队；后续 PR 再将泳道采集器自身容量扩到三个 run，按 Worker 协商结果授予配额。

```bash
python tests/st/a2a3/host_build_graph/early_enqueue/test_early_enqueue.py \
  -p a2a3 --case three_run_capacity_swimlane
```

保留采集使用 `collect_across_runs=True`，提前入队的 run 必须使用相同的受支持级别。采集器仍最多保留三个开放 run，增大 `pipeline_depth` 不会提高这一诊断上限，诊断提前入队也要求受支持的 `launch_depth`。Args-dump、PMU、dep-gen 和 scope-stats 仍会阻止诊断联合入队。产物发现方式见功能 2.4。

### 2.4 每次 run 的泳道文件保存到各自的输出目录 — [#2563](https://github.com/hw-native-sys/simpler/pull/2563)

*共享平台与 Worker 的产物发布；`simpler_setup/tools/swimlane_converter.py` 的目录发现。*

**Why:** 开启 `collect_across_runs=True` 后，后续 run 的泳道文件仍写到第一次 run 的输出目录，而各次提交自己的目录中只有 `dispatch_identity.json`（提交身份文件），没有对应的泳道数据。此外，转换工具只查找原来的固定文件名，无法自动发现这些跨 run 保留的采集文件。

**How:** 每个 run 现在将记录保存到本次指定的输出目录下，文件形式为 `swimlane-<k>/records_e<run_epoch>.json`。数据文件同时携带提交身份，转换工具据此与 `dispatch_identity.json` 对应。目录转换也支持发现这类文件，并检查两边是否属于同一次提交。

```bash
python -m simpler_setup.tools.swimlane_converter outputs/dfx_outputs \
  --dispatch d0:retained
```

两种形式同时存在时，用 `d0:fixed` 选择固定文件采集；转换器分别处理两者。无身份的保留型产物需要显式指定文件输入。运行时采集能力见功能 2.3。

### 2.5 新增 Qwen 提前入队与设备 token 传递验证脚本 — [#2511](https://github.com/hw-native-sys/simpler/pull/2511) [#2568](https://github.com/hw-native-sys/simpler/pull/2568)

*仅场景测试/示例层：A3 `host_build_graph` 的 `qwen3_14b_serving_effective`；没有 `src/` 变更。*

**Why:** 原参考脚本每次提交一轮 decode，等待完成并将采样 token 回读到 host，再准备下一轮。它无法验证两份独立请求交错提交时数据是否隔离，也无法验证采样 token 直接在设备上的前后两轮之间传递时结果是否正确。

**How:** 新增两个验证脚本：

- `clone_worker_submit.py` 以 `launch_depth=2` 交错提交两份独立请求状态。两者共享模型权重，但分别持有自己的 KV、输出等请求缓冲。
- `device_feedback_worker_submit.py` 将本轮的 DEVICE 采样 token 输出直接绑定为下一轮输入，无需每轮将输入 token 回读 host 再上传。先提交两轮 decode，随后按提交顺序，每完成一轮就补交下一轮，直到全部轮次完成；整个过程中最多保持两个 run 在途。

两个脚本都会检查采样 token、logits 和 KV，并通过轨迹确认实际发生了提前入队。

```bash
cd examples/a2a3/host_build_graph/qwen3_14b_serving_effective
python device_feedback_worker_submit.py \
  --fixture /path/to/reference-kv --kv-reference /path/to/reference-decode-kv \
  --artifact /path/to/verified-hbg-artifact --model /path/to/Qwen3-14B \
  --device DEVICE_ID --steps 127 --output /path/to/new-result-directory
```

独立请求可用相同必填参数运行 `clone_worker_submit.py`。反馈验证范围为固定步数 decode、单端点、已知布局和关闭诊断；设备算子仍串行执行。

### 2.6 Chip callable 支持 2048 个 kernel — [#2544](https://github.com/hw-native-sys/simpler/pull/2544) [#2551](https://github.com/hw-native-sys/simpler/pull/2551)

*两种架构及两种运行时；共享 callable 契约，也适用于外部调用方。*

**Why:** 超过 1024 个 kernel 的 callable 会触及 Python 构造器与运行时函数表的上限。大型生成式编排无法注册全部内核。

**How:** 构造器、校验器和运行时表现在最多接受 2048 个 kernel；Python 通过只读类属性提供权威容量值。

```python
from simpler.task_interface import ChipCallable

print(ChipCallable.MAX_CHILDREN)  # 2048
```

**移除：** 1024 个 kernel 的上限。

**新增：** 共享容量定义和 `ChipCallable.MAX_CHILDREN`。

**传输契约：** callable 的固定 kernel 数组扩大，但 ABI 版本号未变。需要重新构建原生调用方，并使用相匹配的绑定与运行时库。

### 2.7 补充日志，将 AICore 故障对应到具体 kernel 和 run — [#2536](https://github.com/hw-native-sys/simpler/pull/2536)

*两种真机架构；共享平台补充 host 日志，HBG 补充 device 日志。*

**Why:** CANN 的 device log 会报告故障 PC 和核编号，但原先缺少对应的 kernel 上传地址记录和 L2 执行信息，难以确定涉及哪个 kernel、哪次 ChipCallable 执行。

**How:** 新增三类日志：

1. **上传 kernel 时，host 记录：** `Callable code`，包含各 kernel 的 `func_id`、设备代码地址范围和指纹，默认 `TIMING` 日志级别可见。
2. **L2 执行的完成检查失败时，host 记录：** `Run device failure`，包含 `run_epoch` 及其使用的 callable。`run_epoch` 标识一次 ChipCallable 执行，与上层 Worker 的 `run_id` 独立分配，编号不一定相同。
3. **HBG 调度超时退出时，device 记录：** `DISPATCH`，包含各核正在执行、等待执行的 kernel 入口地址、参数地址和硬件核编号。

```bash
rg 'Callable code|Run device failure' host.log
rg 'DISPATCH|CLUSTER|TASK' device.log
```

例如，device log 报故障 PC 为 `0x100120`，host log 记录某个 kernel 的代码范围是 `[0x100000, 0x102000)`，就能对应到它的 `func_id`（地址仅作示意）。比较前需确认 CANN 报告中 PC 的含义。

需要开发者对照两份日志；host 不会读取或转印 device log。上传记录和调度记录不代表 AICore 实际取到的代码内容；完成检查失败的 L2 执行也可能继承了前一次执行的错误。

### 2.8 完善超时失败日志，调整半程诊断日志的打印时机 — [#2424](https://github.com/hw-native-sys/simpler/pull/2424)

*两种架构的 `tensormap_and_ringbuffer`；适用于所有调用方的运行时诊断。*

**Why:** 调度超时、等待张量数据超时等失败路径需要补充诊断信息；原来的调度周期日志按空转循环次数触发，而非按持续无进展的实际时间触发。

**How:** 调整两部分日志：

1. **补充失败路径的详细日志：** 多种失败退出路径统一输出最终状态，增加未满足的异步完成条件和 mailbox 计数；等待张量数据超时的报错还补充所属任务、任务状态或消费者完成数量。
2. **调整超时前日志的打印时机：** 从按空转次数定期打印，改为每个调度线程连续无进展达到超时阈值一半时，以 INFO 打印一次本地 `CLUSTER` 状态。恢复进展后重新计时；全局任务扫描和异步等待详情保留在最终 WARN 日志中。

```bash
rg 'CLUSTER|SHUTDOWN_SNAPSHOT|ASYNC_WAIT' device.log
```

以上信息均打印在 device log。异步等待详情最多 16 行，A5 RDMA 详情仍只在最终退出时打印。原致命错误保持 ERROR 级别，超时阈值与任务完成规则不变。

### 2.9 安装后的 wheel 携带源码来源信息 — [#2541](https://github.com/hw-native-sys/simpler/pull/2541)

*打包层：CMake 安装；运行时 API 无变化。*

**Why:** 安装后的 wheel 原先没有源码版本与干净状态记录，难以定位报告结果对应的构建 checkout。

**How:** 基于 Git 的构建安装 `simpler_setup/_assets/simpler.pin`，内容包含 `revision=<sha>` 和 `clean=true|false`。

```python
from importlib.resources import files

print(files("simpler_setup").joinpath("_assets/simpler.pin").read_text())
```

没有 Git 证据的源码归档构建不生成该文件。它记录打包时的源码来源，不证明二进制身份或后续安装文件的完整性。

### 2.10 减少 HBG host 绑定阶段的重复工作 — [#2566](https://github.com/hw-native-sys/simpler/pull/2566)

*两种架构的 `host_build_graph`；适用于所有调用方的运行时绑定。*

**Why:** 原先每次绑定都会重新创建 TensorMap 和 fan-in 存储、初始化输出参数之外的布局项，并再次遍历任务来统计就绪队列容量。重复提交会反复支付这些 host 开销。

**How:** 按资源槽保留 TensorMap 和 fan-in 数组，每次绑定的执行状态仍独立创建。兼容的存储直接复用，只初始化输出参数的布局，就绪队列数量在提交任务时累计。普通 HBG 任务也会自动使用这些优化，无需新增配置。

已有 host 日志可按调用层次查看 bind 阶段：

```bash
python -m simpler_setup.tools.strace_timing host.log --tree
```

用过的资源槽会保留这部分 host 存储直到 context 关闭。设备执行和任务语义不变；PR 中较早候选版本的性能数字不作为本次 main 的测量结果。

---

## 三、用户可见问题修复

| PR | Fix description |
| -- | --------------- |
| [#2543](https://github.com/hw-native-sys/simpler/pull/2543) | 普通提交的输出总量达到或超过 2 GiB 时，不再与后续任务的输出存储重叠；覆盖两种架构及两种运行时。 |
| [#2564](https://github.com/hw-native-sys/simpler/pull/2564) | `critical_path` 接受当前七列泳道记录，并按 `run_epoch` 分别报告复用的任务 ID，避免解析失败与多 run 路径混合。 |
| [#2577](https://github.com/hw-native-sys/simpler/pull/2577) | 流水线 Worker 提交不再因已暂存后继先于前驱任务发布到达端点而停滞。 |
| [#2532](https://github.com/hw-native-sys/simpler/pull/2532) | 后继失败，或 chip 子进程在父进程读取终态 mailbox 结果前退出时，已完成 run 仍保留自己的结果。 |
| [#2539](https://github.com/hw-native-sys/simpler/pull/2539) | A5 在 `ASCEND_RT_VISIBLE_DEVICES` 下分配通信域时，`aclrtMemSetAccess` 不再报 107001。 |
| [#2535](https://github.com/hw-native-sys/simpler/pull/2535) | 存在可用 JSON/occupancy 回退时，A5 启动不再仅因驱动报告的 CPU 拓扑过大而失败。 |
| [#2388](https://github.com/hw-native-sys/simpler/pull/2388) [#2506](https://github.com/hw-native-sys/simpler/pull/2506) | A5 与 A2/A3 在初始化期间收到退出请求时，启动失败清理与回收不再让健康且已认领的核无限等待。 |
| [#2580](https://github.com/hw-native-sys/simpler/pull/2580) [#2581](https://github.com/hw-native-sys/simpler/pull/2581) [#2582](https://github.com/hw-native-sys/simpler/pull/2582) [#2584](https://github.com/hw-native-sys/simpler/pull/2584) | 直接 L2 的上下文拒绝会保留可重试的 wait/result 句柄与 Buffer 引用；提交、注册、内存/拷贝及关闭操作在更改调用方状态前拒绝不匹配的上下文，恢复所要求的上下文后可重试。 |
| [#2587](https://github.com/hw-native-sys/simpler/pull/2587) | 直接 L2 的 DEVICE Buffer 来源在底层环境换代或失效后，包装和提交会被拒绝，即使 Python Worker 仍显示 READY。 |
| [#2576](https://github.com/hw-native-sys/simpler/pull/2576) | 独立 AICore CANN 探测示例可在 A5 上运行，正确处理双 die 的逐核寄存器映射和可见设备编号转换；修改仅涉及这些工具。 |
