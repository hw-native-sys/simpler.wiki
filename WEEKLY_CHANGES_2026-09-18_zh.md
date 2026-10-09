# simpler 每周对外变更（2026-09-18 ~ 2026-10-08）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. 移除时钟锚点采集 — [#2218](https://github.com/hw-native-sys/simpler/pull/2218)

**问题：** swimlane 合并工具早已用主机调用的起止 span，给设备事件划定可能出现的时间范围；它不再读取主机与设备时钟的采样结果。但开启捕获后，运行时仍会采样这两个时钟。旧文档测得这一步让每次启动多花 475–696 微秒，却不会让当前的合并结果更准确。

**方案：** 停止这项采样，并删除 CallConfig.capture_clock_anchors。合并工具仍按相同的主机 span 定位设备事件，结果仍是一个带不确定性范围的位置；设备内部事件的相对时间也仍可读。用于给 trace 附上日历时间的主机日志 CLOCK_ANCHOR 及其 wall_time 注解一并移除。

```diff
         config.enable_chip_swimlane = self._swimlane_level
-        config.capture_clock_anchors = bool(self._swimlane_level)
```

示例取自该 PR 修改的 chip-swimlane 场景测试。调用方须删去 capture_clock_anchors 设置；trace 消费者也不能再依赖 clock_anchors、clockAnchors 或 wall_time 字段。

---

### 2. 每个参数独立指定传输方式，HBG 显式区分 Host 与 Device 输入 — [#2454](https://github.com/hw-native-sys/simpler/pull/2454) [#2501](https://github.com/hw-native-sys/simpler/pull/2501)

**问题：** 过去 Tensor 的存储位置也决定了默认传输方式，同一个 Host 张量无法分别声明为“只给 Host 编排读取”和“复制给 Device”。HBG 编排先于本次 Device 任务执行；旧版对 Host 输入先做 H2D，再通过设备参数地址查回本次传入的 Host 缓冲区，隐式读取其中当时的值。若前一次 Device 结果尚未完成并拷回，Host 缓冲区仍可能是旧值。调用前已就绪的外部 Device 输入也可能通过映射或拷贝读取。单看传参方式无法分辨这些读取路径。

**方案：** #2454 先让每个 `TaskArgs.add_tensor` 条目独立指定可选的 `TensorTransfer`；省略时仍默认 HOST/H2D 或 DEVICE/NONE，旧调用保持原有传输行为。#2501 再规定：HBG 的 Host 编排若要读取控制张量，须对 Host 输入显式指定 `transfer=TensorTransfer.NONE`，并声明 IN 或 INOUT 权限；H2D 和 Device 参数不再供 Host 读取。设备也需要这份输入时，再传一份 H2D 参数，并同步调整 callable 签名和参数索引。TMR 不接受 HOST/NONE。若 Host 需要先前 Device 运行的结果，仍须先等待完成、拷回 Host，再提交下一次调用；本次任务的输出依然不可读。

`NONE` 只表示不进行 Host/Device 传输，能否在 Host 编排读取还取决于张量原本所在的位置：

| 外层参数 | HBG Host 编排读取 | 作为内核参数 |
| --- | --- | --- |
| HOST + NONE | 可以读取（需 IN 或 INOUT 权限） | 不可以；提交设备任务时会被拒绝 |
| HOST + H2D | 不可以；绑定后是 Device 参数 | 可以，使用绑定后的 Device 参数 |
| DEVICE + NONE | 不可以 | 可以 |

旧版对外部 Device 输入的读取是在调用读取接口时按需映射或拷贝；这与运行完成后按 OUT/INOUT 方向正常拷回 Host 是两条路径，后者未变。

例如，`control` 是存放在 Host 内存中的输入，Host 编排和 Device 任务都需要它。这里的 `args` 是传给 HBG 编排函数的**外层参数**，不是内核参数：

```python
from simpler.task_interface import TensorArgType, TensorTransfer

# 原有参数：默认 H2D，供 Device 任务使用
args.add_tensor(control, TensorArgType.INPUT)

# 新增参数：不传输，供 HBG 的 Host 编排读取
args.add_tensor(control, TensorArgType.INPUT, transfer=TensorTransfer.NONE)
```

旧版 Host 编排能通过第一个参数的隐式 Host 视图读取 `control`；新版只读第二个参数。编排提交内核时会另建 `CoreTaskArgs`，只把设备张量放进去；外层 HOST/NONE 参数不会自动进入内核，若误传给设备任务会在提交时被拒绝。分页注意力的实际改动为 `context_lens` 和 `block_table` 各新增一个供编排读取的 HOST/NONE 参数；其内核任务另用 `qi`、`kj` 等设备张量构造参数。

同一 Tensor 视图可在不同 `TaskArgs` 条目中指定不同传输请求；`D2H` 仍为保留值并会被拒绝，正常输出回拷仍由 callable 的 OUT/INOUT 方向决定。

---

### 3. Graph 不再把会变化的数字误当成常量 — [#2502](https://github.com/hw-native-sys/simpler/pull/2502)

**问题：** Graph 会复用第一次运行生成的执行计划。以前，层号等每次可能变化的数字如果在编排中被读出来，执行计划可能记住第一次的值；下一次层号变了，设备仍用旧值，运行却不报错。

**方案：** 传入 Graph 时区分两种数字：会变化的值直接转交给设备任务；编排确实需要读取的固定值则明确标为静态。以下只展示与标量有关的代码：

```cpp
// 提交 Graph 时
graph_args.add_scalar(layer);              // 层号每次可能变化
graph_args.add_static_scalar(block_size);  // 块大小供编排读取

// Graph 编排函数中
task_args.add_scalar(args.scalar(0));      // 把本次层号传给设备任务
int32_t size = args.scalar<int32_t>(1);    // 读取已声明为静态的块大小
```

假设第一次是 `layer=3, block_size=128`：

| 下一次传入 | 结果 |
| --- | --- |
| `layer=4, block_size=128` | 复用执行计划，设备收到新的层号 4。 |
| `layer=5, block_size=256` | 块大小与首次不同，不复用旧计划，改为普通提交。 |

若把会变化的 `layer` 写成 `args.scalar<int32_t>(0)` 在编排中读取，现在会直接报错，避免悄悄使用旧值。同一 Graph 的静态值变更后，也不会自动生成替代旧计划的新计划；继续传入该新值时仍会普通提交。DeepSeek V4 flash-decode 中的层号和 epoch 因此改为直接转发，而编排确实要读取的值则声明为静态。

---

## 二、新特性

### 1. 模拟环境的张量等待超时延长至 30 秒 — [#2282](https://github.com/hw-native-sys/simpler/pull/2282)

**问题：** TMR 以前在模拟环境和板上都只等 15 秒。模拟运行较慢时，生产张量的任务可能还在正常执行，读取方却已报超时。

**方案：** 在 `platform_config.h` 中分别设置模拟环境和板上的等待时间；最终配置如下：

```cpp
constexpr int32_t PLATFORM_ONBOARD_TENSOR_DATA_WAIT_TIMEOUT_MS = 15000;
constexpr int32_t PLATFORM_SIM_TENSOR_DATA_WAIT_TIMEOUT_MS = 30000;
```

这是编译时的配置；修改后需要重新编译。最终版本没有 `SIMPLER_TENSOR_DATA_TIMEOUT_MS` 环境变量。

---

### 2. 为 A2/A3 内核提供 L2 bypass 所需的地址偏移 — [#2323](https://github.com/hw-native-sys/simpler/pull/2323)

**问题：** A2/A3 可以让某次 GM 读取绕过 L2，适合只读一次的数据。但它需要读同一数据的非缓存地址，而普通地址到非缓存地址的偏移由设备决定，不能写死。

**方案：** simpler 现在把设备偏移传给内核。用户在 PTO ISA 中指定某次加载使用 L2 bypass 的指令形式是：

```cpp
TLOAD<pto::TLoadL2Hint::NotAllocKeep>(dst, src);
```

内核可用 `get_l2_cache_offset(args)` 取得设备偏移，零表示没有非缓存地址。**目前还不能直接在 simpler 中使用上述指令**：#2323 提供了偏移，但 PTOAS 尚未把它接到 `TLOAD`，直接使用可能读错数据。完整支持仍需解决 [PTOAS #1537](https://github.com/hw-native-sys/PTOAS/issues/1537)。

---

### 3. 检查 AICore 发出 FIN 后，AICPU 能否读到刚写的数据 — [#2317](https://github.com/hw-native-sys/simpler/pull/2317)

**问题：** FIN 是 AICore 发给 AICPU 的“本轮完成”通知。为了排查 AICPU 收到通知后偶尔读到旧数据的问题，需要知道：是数据尚未对 AICPU 可见，还是 AICore 已经开始下一轮并改写了数据。

**方案：** 新增独立工具 `tools/cann-examples/aicore-fin-ordering`。它让 AICore 在每轮只写一次，并等 AICPU 读完才开始下一轮。例如第 7 轮：

```text
AICore：写入 7 → 发出 FIN(7) → 等待 AICPU 确认
AICPU ：收到 FIN(7) → 立即读取该数据
```

读到 7 表示本轮数据可见；读到 6 表示收到 FIN 后仍看到旧数据。因为 AICore 此时不会改写数据，结果不再受“已进入下一轮”干扰。工具还可比较不同的写入屏障和读取方式，帮助定位顺序问题。后续 [#2324](https://github.com/hw-native-sys/simpler/pull/2324) 据此修复了顺序：AICore 等数据写回完成后才发 FIN。构建和运行方法见工具目录下的 README。

---

### 4. 连续运行时，在后台写诊断文件 — [#2355](https://github.com/hw-native-sys/simpler/pull/2355) [#2414](https://github.com/hw-native-sys/simpler/pull/2414) [#2445](https://github.com/hw-native-sys/simpler/pull/2445) [#2451](https://github.com/hw-native-sys/simpler/pull/2451) [#2455](https://github.com/hw-native-sys/simpler/pull/2455) [#2465](https://github.com/hw-native-sys/simpler/pull/2465) [#2483](https://github.com/hw-native-sys/simpler/pull/2483) [#2490](https://github.com/hw-native-sys/simpler/pull/2490) [#2505](https://github.com/hw-native-sys/simpler/pull/2505)

**问题：** 连续运行并开启诊断时，上一轮的设备计算结束后，主机还要整理并写出 swimlane、PMU、args dump 等文件，下一轮常要等这些文件处理完。HBG 的依赖图此前甚至在提交任务时同步写文件。

**方案：** 显式开启 `collect_across_runs=True` 后，上一轮的诊断记录按运行编号保留，由后台整理和写文件；下一轮设备计算可以与这部分主机工作重叠。设备上的各轮计算仍依次运行。要读取诊断文件时，调用 `flush_diagnostics()` 等已完成轮次的文件写好；运行编号也防止不同轮次的数据混在一起。

假设已经开启需要的诊断项，下面两行是调用方相对默认方式新增的：

```diff
-worker = Worker(3, device_ids=[0], platform="a2a3", runtime="host_build_graph")
+worker = Worker(3, device_ids=[0], platform="a2a3", runtime="host_build_graph",
+                collect_across_runs=True)
 worker.init()
 worker.run(handle, args1)
 worker.run(handle, args2)
+# 此时才需要确保两轮的诊断文件都已写好
+worker.flush_diagnostics()
```

默认方式会在运行边界处理诊断文件；开启后，`run()` 返回只表示本轮计算完成，文件可能仍在后台写。此模式适用于本地 level-3 Worker，覆盖 swimlane、PMU、args dump、scope stats 和依赖图。

---

### 5. 只读设备 teardown 报告 — [#2413](https://github.com/hw-native-sys/simpler/pull/2413)

**问题：** Worker.close() 之后，单个折叠后的错误码无法区分未执行 reset、reset 调用失败，或 reset 返回成功但没有确认探测。设备恢复判断只能猜测日志含义。

**方案：** 芯片子进程在退出前记录真实 teardown 路径，父进程通过 Worker.teardown_reports() 提供只读结果；close 重试时仍保留第一次尝试的记录。

正常关闭时，一条报告的字段示意如下（PID 和设备号仅为示例；这不是自动打印的固定日志行）：

```text
committed=True  child_pid=4242  device_id=3
path=NORMAL  reset_stage=API_OK_NO_PROBE  reset_api=RT_DEVICE_RESET
last_reset_api_rc=0  reset_api_invocations_total=1
probe_confirmed=False  teardown_rc=0
```

含义是：子进程发布了有效报告，走常规清理路径，调用了一次设备 reset，API 返回 0，整个 teardown 也返回 0；但没有做重置后的确认探测，因此**不能据此断言设备已恢复**。若 `reset_stage=NOT_ATTEMPTED`，则 reset 根本没调用；若为 `API_FAILED`，则 reset 调用失败。`committed=False` 表示没有有效报告，其余字段不能作为结论。

目前只有 onboard a2a3 host_build_graph 发布结构化报告；其他运行时路径报告不支持。

---

### 6. 提前提交后继运行到原生设备队列 — [#2419](https://github.com/hw-native-sys/simpler/pull/2419) [#2481](https://github.com/hw-native-sys/simpler/pull/2481) [#2491](https://github.com/hw-native-sys/simpler/pull/2491)

**问题：** 假设 A、B 两次运行必须按顺序执行。即使 B 的 Graph 和参数已准备好，以前也要等 A 结束后才能把 B 提交给设备。Host 提交 B 的这段时间里，设备可能空等。

**方案：** 对受支持的 onboard 路径和符合条件的运行，设置 `launch_depth=2` 后，Host 可在 A 执行期间提前把 B 放进设备队列。设备仍会完整执行完 A 再开始 B，缩短两次串行运行之间可能出现的空档。

```text
以前：提交 A → A 执行完 → 提交 B → 执行 B
现在：提交 A → A 执行期间提交 B → A 执行完 → 执行 B
```

```python
worker = Worker(3, device_ids=[0], platform="a5",
                runtime="tensormap_and_ringbuffer", launch_depth=2)
```

`launch_depth` 默认是 1。目前支持 onboard a2a3 HBG 和 A5 的两个运行时；不符合提前提交条件的运行沿用原来的提交顺序。模拟和其他不支持的路径也不会提前提交。

---

### 7. 设备端输出可直接供后继运行使用 — [#2446](https://github.com/hw-native-sys/simpler/pull/2446) [#2467](https://github.com/hw-native-sys/simpler/pull/2467) [#2478](https://github.com/hw-native-sys/simpler/pull/2478) [#2482](https://github.com/hw-native-sys/simpler/pull/2482)

**问题：** 连续运行 A、B 时，B 要使用 A 写在设备上的结果。过去 B 无法安全引用 A 尚未完成的设备输出，调用方只能等待 A 完成，或让中间结果绕经 Host。

**方案：** 把同一块设备 Buffer 作为 A 的输出、B 的输入。符合提前提交条件时，可以在 A 仍在执行时提交 B；设备会先完整执行 A，再让 B 读取这块 Buffer。运行时会确认 Buffer 属于当前存活的设备上下文，并在已提交运行可能使用它期间阻止释放。

```text
A：x → y（设备 Buffer）
B：y → z（设备 Buffer）
```

B 传递的是 `y` 的设备地址，不会在 A 写入期间由 Host 读取 `y` 的值。直接 L2 提交也会保留已登记的设备 Buffer；外部设备地址可用 `Buffer.wrap` 登记，关闭包装对象不会释放调用方的设备内存。

---

### 8. 真实 Qwen3-14B decode 经 Worker.submit 执行 — [#2447](https://github.com/hw-native-sys/simpler/pull/2447)

**问题：** 原有 Qwen 场景测试验证一次完整的 40 层 decode。其他路径使用合成张量，或只构建 HBG artifact，没有通过 `Worker.submit` 检查真实模型 KV 下连续 decode 的数值结果。

**方案：** 新增验证用例从固定的真实 prefill 后 KV 状态出发，通过 `Worker.submit` 连续执行 127 个 decode step，每步仍经过同样的 40 层。每步实际生成的 token 会成为下一步输入；生成的 token 和 logits 与参考值比较，并在指定步骤检查设备 KV。

```text
原有场景测试：1 个 decode step    × 40 层
新验证用例：  127 个连续 step       × 每步 40 层
```

新增验证入口使用真实 KV 参考数据：

```bash
cd examples/a2a3/host_build_graph/qwen3_14b_serving_effective
python reference_worker_submit.py \
  --fixture /path/to/reference-kv --kv-reference /path/to/reference-decode-kv \
  --artifact /path/to/verified-hbg-artifact --model /path/to/Qwen3-14B \
  --device DEVICE_ID --steps 127 --output /path/to/new-result-directory
```

---

### 9. A2/A3 HBG 支持第三个原生 pipeline slot — [#2466](https://github.com/hw-native-sys/simpler/pull/2466)

**问题：** 2.6 可以在 A 执行时提前提交 B，但两组设备运行资源此时都已被占用。即使 Host 已准备好 C，C 仍要等其中一组资源释放；只增加待处理队列的容量，不能让 C 进入设备队列。

**方案：** 本地 onboard a2a3 HBG level-3 Worker 设置 `pipeline_depth=3` 可提供第三组设备资源，再设置 `launch_depth=3`，符合条件的 C 也能提前提交。此时 A 正在执行、B 和 C 已排队；设备仍按 A → B → C 的顺序完整执行每次运行。

```text
两组资源：A 正在执行 | B 已排队 | C 等待空闲资源
三组资源：A 正在执行 | B 已排队 | C 已排队
```

```python
worker = Worker(3, device_ids=[0], platform="a2a3",
                runtime="host_build_graph", pipeline_depth=3, launch_depth=3)
```

`pipeline_depth` 控制设备可保留几次运行的资源，默认是 2；`launch_depth` 控制可提前提交几次运行，默认是 1。不支持的路径会拒绝显式请求第三组资源。

---

### 10. 直接从 Buffer 构造 Tensor 视图 — [#2479](https://github.com/hw-native-sys/simpler/pull/2479) [#2480](https://github.com/hw-native-sys/simpler/pull/2480)

**问题：** `Buffer` 持有内存，`Tensor` 描述怎样把其中的字节看作张量。过去要通过 `Buffer.tensor()` 创建这个视图，不能直接把 Buffer 传给 `Tensor` 构造器。

**方案：** 现在可以用 `Tensor(buffer, shapes=..., dtype=...)` 从 Host 或 Device Buffer 创建相同的视图。构造时会复制 Buffer 描述符，并检查形状、类型和偏移是否落在 Buffer 范围内。

```diff
-view = a_h.tensor((rows, cols), DataType.FLOAT32)
+view = Tensor(a_h, shapes=(rows, cols), dtype=DataType.FLOAT32)
 args.add_tensor(view, TensorArgType.INPUT)
```

这里只复制视图描述信息，张量数据仍留在 `a_h` 中，内存也仍由 `a_h` 管理。原有 `Buffer.tensor()` 继续可用；传输方式仍按 1.2 所述，在把视图加入参数时决定。

---

### 11. 直接把 Host Tensor 参数传给 ChipWorker.run — [#2486](https://github.com/hw-native-sys/simpler/pull/2486)

**问题：** 以前直接调用 `ChipWorker.run` 只能传包含设备地址的 `ChipStorageTaskArgs`。即使输入和输出都在 Host Buffer，调用方也要自己申请设备内存、拷入输入、用设备地址构造 `ChipTensor`、拷回结果，再释放设备内存。

**方案：** `ChipWorker.run(handle, args)` 现在也接受包含标量和连续 Host/H2D Tensor 视图的 `TaskArgs`。它会准备设备参数、执行 H2D，并按参数方向回拷输出；所需映射在同步执行期间保持有效。

假设 `host_buffer` 已装有 `count` 个 FLOAT32 值，`handle` 对应一个原地修改这组值的程序；`chip_worker` 和程序都已初始化。

改动前：

```python
device_addr = chip_worker.malloc(count * 4)
try:
    chip_worker.copy_to(device_addr, host_buffer.base, count * 4)
    args = ChipStorageTaskArgs()
    args.add_tensor(ChipTensor.make(device_addr, (count,), DataType.FLOAT32))
    chip_worker.run(handle, args)
    chip_worker.copy_from(host_buffer.base, device_addr, count * 4)
finally:
    chip_worker.free(device_addr)
```

改动后：

```python
args = TaskArgs()
args.add_tensor(Tensor(host_buffer, shapes=(count,), dtype=DataType.FLOAT32),
                TensorArgType.INOUT)
chip_worker.run(handle, args)
```

`TaskArgs` 是参数列表，里面放了 Tensor 视图和 `INOUT` 方向；这里传的是 Host Buffer 视图，不是任意裸 Host 地址。调用方仍须让 `host_buffer` 存活到 `run()` 返回；若原生运行结果不确定，则要保持到 `finalize()` 成功。旧的 `ChipStorageTaskArgs` 写法仍可用；Device Tensor 要通过 `Worker(level=2).submit` 校验来源和使用期间的内存有效性。

---

## 三、用户可见问题修复

| PR# | 修复说明 |
| --- | -------- |
| [#2307](https://github.com/hw-native-sys/simpler/pull/2307) | 主机时间报告现在显示之前缺失的 chip.run.prepare_execution 阶段。 |
| [#2313](https://github.com/hw-native-sys/simpler/pull/2313) | swimlane 缓冲区交接失败后不再丢失缓冲区或显示错误计数。 |
| [#2324](https://github.com/hw-native-sys/simpler/pull/2324) | 生产者报告 FIN 后，依赖它的谓词任务不再读取旧值。 |
| [#2326](https://github.com/hw-native-sys/simpler/pull/2326) | A5 采集器重配置时不再覆盖 profiling 数据。 |
| [#2336](https://github.com/hw-native-sys/simpler/pull/2336) | 基准测试失败时会显示命令和捕获的错误输出，而非只给退出码。 |
| [#2338](https://github.com/hw-native-sys/simpler/pull/2338) | 关闭 args-dump 时不再偶发卡在写入线程等待上。 |
| [#2341](https://github.com/hw-native-sys/simpler/pull/2341) | swimlane 调度器流保持原有线程 ID，扇入扇出总数不再错位或消失。 |
| [#2345](https://github.com/hw-native-sys/simpler/pull/2345) | aicore-notification-perf 可在 CANN 9 构建，并重新产出 COND 采样。 |
| [#2346](https://github.com/hw-native-sys/simpler/pull/2346) | 设备拒绝 DFX 配置写入时会指出失败的采集器和字段。 |
| [#2347](https://github.com/hw-native-sys/simpler/pull/2347) | 模拟 AICPU/AICore 线程在崩溃转储和 top -H 中可区分。 |
| [#2349](https://github.com/hw-native-sys/simpler/pull/2349) | 单个 Scheduler trace 不完整时不再丢弃其他任务的调度时间。 |
| [#2351](https://github.com/hw-native-sys/simpler/pull/2351) | 黄金值不匹配时显示受影响元素数和最差坐标，而非只有最大误差。 |
| [#2365](https://github.com/hw-native-sys/simpler/pull/2365) | 就绪缓冲区在送达主机前不会因槽位确认而丢失 profiling 记录。 |
| [#2366](https://github.com/hw-native-sys/simpler/pull/2366) | 默认设备日志级别下也能看到调度器停滞时的任务与 cluster 详情。 |
| [#2373](https://github.com/hw-native-sys/simpler/pull/2373) | 分页注意力模拟参考值在二的幂附近不再算出减半的 fp16 数值。 |
| [#2374](https://github.com/hw-native-sys/simpler/pull/2374) | 出现匹配的设备故障通知后，新运行会被拒绝，直到设备代次重置。 |
| [#2377](https://github.com/hw-native-sys/simpler/pull/2377) | 后继运行启动后，已完成运行的 swimlane 记录计数仍保持正确。 |
| [#2386](https://github.com/hw-native-sys/simpler/pull/2386) | 后续运行提高 swimlane 等级时能够生成编排阶段，不再因缺少阶段池而丢失。 |
| [#2401](https://github.com/hw-native-sys/simpler/pull/2401) | A5 HBG 不再于晚到的 AICore 错误写入运行终态前误报成功。 |
| [#2407](https://github.com/hw-native-sys/simpler/pull/2407) | A5 HBG 不再于 AICore 错误写入可见之前确认退出。 |
| [#2410](https://github.com/hw-native-sys/simpler/pull/2410) | swimlane 损失计数现在依据实际送达主机的记录。 |
| [#2416](https://github.com/hw-native-sys/simpler/pull/2416) | workspace 扩容失败不再丢弃之前可用的 arena 区域。 |
| [#2284](https://github.com/hw-native-sys/simpler/pull/2284) | 使用 require_sync_start 的 Graph 不再因根任务等待受限 core 而卡住。 |
| [#2427](https://github.com/hw-native-sys/simpler/pull/2427) | 跨运行保留的 swimlane 文件现在显示本次运行而非前一次的主机阶段。 |
| [#2441](https://github.com/hw-native-sys/simpler/pull/2441) | 重复运行不再丢失尚未被接收的阶段池缓冲区。 |
| [#2449](https://github.com/hw-native-sys/simpler/pull/2449) | 符合条件的后继 worker 会全部暂存，多 worker 运行不再堵在第一个候选上。 |
| [#2456](https://github.com/hw-native-sys/simpler/pull/2456) | Qwen 报告现在说明请求深度二实际回退为深度一，并能处理清理阶段错误。 |
| [#2461](https://github.com/hw-native-sys/simpler/pull/2461) | 运行封存后到达的缓冲区计为迟到，而非未知。 |
| [#2489](https://github.com/hw-native-sys/simpler/pull/2489) | 不支持的非连续 HOST/H2D 视图会在绑定前失败，避免按无效布局读取或分配。 |
