# simpler 每周对外变更（2026-08-07 ~ 2026-08-13）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. `simpler_setup.Tensor` 重命名为 `simpler_setup.TensorArg` — [#1741](https://github.com/hw-native-sys/simpler/pull/1741)

**Why：** `simpler_setup.Tensor`（传给 `TaskArgsBuilder` 的场景测试参数
`NamedTuple`）与 `simpler.task_interface.Tensor`（#1729 接入的自描述 wire-ABI
结构体）如今在两个可导入的命名空间下用同一个名字指代两个毫不相关的公开类型。
读者无法分辨示例里的 `Tensor` 指的是哪个,这一命名冲突也违反了"公开类型唯一
规范名"的约定。场景测试参数这一侧是风险最低的迁移方向——纯机械重命名、无行为
变化,而改动 wire 元素的规范名则要与设计文档对抗。

**How：** 将场景测试参数类型全面重命名为 `TensorArg`——包括类本身、
`simpler_setup.__init__` 的导出,以及 `examples/`、`tests/` 和文档中全部 119 处
构造 / `isinstance` 调用点。任何从 `simpler_setup` 导入 `Tensor`(或在
`generate_args` / `compute_golden` 中引用它)的用户代码都必须改用 `TensorArg`。

```diff
-from simpler_setup import SceneTestCase, TaskArgsBuilder, Tensor, scene_test
+from simpler_setup import SceneTestCase, TaskArgsBuilder, TensorArg, scene_test
     ...
-            Tensor("A", A.flatten()), Tensor("B", B.flatten()), Tensor("C", C.flatten())
+            TensorArg("A", A.flatten()),
+            TensorArg("B", B.flatten()),
+            TensorArg("C", C.flatten())
```

`simpler.task_interface.Tensor`(不含 GM 地址的 wire 结构体)保持不变;本次只重
命名了 `simpler_setup` 侧的参数规格类型。

---

### 2. `Worker.release_buffer()` 转为公开,并拒绝在途释放 — [#1751](https://github.com/hw-native-sys/simpler/pull/1751) [#1757](https://github.com/hw-native-sys/simpler/pull/1757)

**Why：** 私有的 `Worker._release_buffer()` 会关闭一个 `Buffer` 并丢弃其注册表
条目,却不检查是否仍有正在派发的 task 引用该 buffer。释放动作与仍在运行的
consumer 竞争时,会把 backing 从在途 run 底下抽走——一个随时可能触发的静默
use-after-free。该缺口在 L2 同样存在:直连芯片的 `Worker(level=2)` 可以持有真实
`Buffer` 并对其派发 chip run,却毫无保护。

**How：** 该方法改为公开的 `Worker.release_buffer()`,并追踪一个 run 的
`NEXT_LEVEL` `Tensor` 参数所携带的每一个 `Buffer` 身份;释放任何尚未结算的 run
仍引用的 buffer 会**抛出 `RuntimeError`**(#1751),同样的在途追踪也扩展到了 L2
直连芯片派发路径(#1757)。调用方需要为 `release_buffer()` 抛异常做好准备,并在
run 结算后重试。

```diff
-        owner._release_buffer(self.data)  # noqa: SLF001
+        # release_buffer() can raise: the Buffer is still referenced by an in-flight run.
+        owner.release_buffer(self.data)
```

```python
try:
    worker.release_buffer(buf)
except RuntimeError:
    # "... is still referenced by an in-flight run" — 等待该 run 后再重试
    handle.wait()
    worker.release_buffer(buf)
```

---

### 3. 直连芯片 `Worker.submit()` 返回在途句柄并支持深度二流水 — [#1748](https://github.com/hw-native-sys/simpler/pull/1748) [#1750](https://github.com/hw-native-sys/simpler/pull/1750)

**Why：** 在 L2(直连芯片)worker 上,`Worker.submit()` 会把 kernel 跑到完成再
返回 `RunHandle._completed(...)`——一个调用方拿到时就已终态的句柄。其他所有层级
返回的都是在途句柄,于是直连芯片路径成了唯一一处 `submit` 与 `run` 语义相同的
地方,调用方无法把自身工作与该 run 重叠。同时准入被钉死在容量一,后继 run 永远
无法在前驱执行期间准备,尽管运行时早已宣告流水深度为二。

**How：** 直连路径现在提交后返回一个在途 `RunHandle`,其完成栅栏由调用方通过
`RunHandle.wait()` 掌控(#1748);准入改为有条件排空,当队首是已启动、无诊断的
run 时将其保留,让后继得以准备——即深度二流水(#1750)。

```diff
-            return RunHandle._completed(self)
+            return self._submit_l2_locked(state.slot_id, args, cfg)
```

```python
handle = worker.submit(callable_id, args, cfg)  # run 在途时即返回
# ... 在此重叠 host 侧工作 ...
handle.wait()                                   # 完成栅栏由调用方掌控
```

每个 run 分为 host 侧 `prepare` 阶段(构建 / arena / 上传)与 device 侧 `execute`
阶段。深度一在准入后继前先排空队首,因此 `prepare(N+1)` 必须等 `execute(N)`
完全排空才能开始;深度二把已启动、无诊断的队首保留在位,使 `prepare(N+1)` 与
`execute(N)` 重叠——后继的 host 准备藏在前驱的 device 执行背后:

```text
深度一(旧):  prepare(N) → execute(N) → prepare(N+1) → execute(N+1) → ...
                                        └ 必须等 N 完全排空才能开始

深度二(新):  prepare(N) → execute(N)
                           prepare(N+1) → execute(N+1)
                                          prepare(N+2) → ...
                           └ N+1 的 prepare 与 N 的 execute 重叠
```

---

## 二、新特性

### 1. A5 上支持 Graph Execution — [#1733](https://github.com/hw-native-sys/simpler/pull/1733)

**Why：** Graph 的录制 / 缓存 / 回放此前只在 A2/A3 上存在。运行重复 decode 循环的
A5 用户不得不在每次调用时重新提交每个内部 task,付出完整的逐 task ring 代价,无法
把一层录制一次再回放。

**How：** 将 A2/A3 的 Graph 录制、缓存、materialization 与回放路径移植到 A5(host
上传、保留的执行 buffer、运行时生命周期钩子),并保持地址空间与 `TensorArg` ABI
兼容。新增的 A5 `graph_execution` 场景测试覆盖 AIV、AIC/AIV 混合 fan-in 与
MIX/SPMD。

```text
tests/st/a5/host_build_graph/graph_execution/test_graph_execution.py
tests/st/a5/host_build_graph/graph_execution/test_graph_execution_aic_aiv.py
tests/st/a5/host_build_graph/graph_execution/test_graph_execution_mix_spmd.py
```

---

### 2. 动态 Graph 边界标量 — [#1732](https://github.com/hw-native-sys/simpler/pull/1732) [#1777](https://github.com/hw-native-sys/simpler/pull/1777)

**Why：** 录制好的 Graph 会把标量参数烘焙进缓存的 Definition,因此每层改变一个
标量(位置、delta)的 decode 循环无法复用同一个录制好的 Graph——标量在录制时就被
冻结了。#1732 在 A2/A3 落地;A5 因移植自 #1732 之前的快照而缺失该能力(#1777)。

**How：** 编排层的 `Arg` 现在会在 `add_scalar*` / `copy_scalars_from` 之间追踪
标量来源。从 Graph 边界转发来的标量(`args.scalar(i)`)被录制为 `BOUNDARY` 来源
并在回放时重新读取,而字面量则作为 `STATIC_VALUE` 烘焙进 Definition;未使用的边界
标量不产生节点 patch,可变的被追踪标量则被拒绝。

```diff
-    left_args.add_scalar(left_delta + ndim_delta);
+    left_args.add_scalar(args.scalar(0));   // 从 Graph 边界转发,回放时刷新
+    left_args.add_scalar(100.0F);           // 字面量,烘焙进 Definition
```

---

### 3. L3/L4 host 调度 swimlane(`--swimlane`) — [#1730](https://github.com/hw-native-sys/simpler/pull/1730)

**Why：** host 侧的 L3/L4 调度活动——graph 构建、submit、dispatch、frame 发布、
激活、完成——此前没有时间线视图。分析 host 开销的用户只能看到 device span,看不到
host 调度时间究竟花在哪,也看不到一次 submit 如何映射到它的 dispatch。

**How：** 这些 span 现在通过进程全局 logger 发出,并由 `strace_timing` 上新增的
`--swimlane` 选项渲染:一个基于真实 OS pid/tid 泳道的 Perfetto 视图,带按发生次序
匹配的 submit→dispatch 流向箭头。device(`clk=dev`)记录被放入独立的
`unalignedDeviceSpans` 数组,而非被拉伸到 host 时钟上。

```bash
python -m simpler_setup.tools.strace_timing path/to/log --swimlane host_swimlane.json
# 然后在 chrome://tracing 或 perfetto 中打开 host_swimlane.json
```

---

### 4. A5 chip-swimlane 调度器阶段遥测 — [#1711](https://github.com/hw-native-sys/simpler/pull/1711)

**Why：** chip-swimlane DFX 视图在 A2/A3 上会把 AICPU 调度器迭代拆分为
`Resolve` / `Drain` / `DrainPrepare` / `DrainPublish` / `Release` 阶段条,但 A5
的 trace 并不记录它们——于是分析调度器开销的 A5 用户看到的是一根粗条,而 A2/A3
用户看到的是完整拆分。

**How：** A5 现在记录同样的五个调度器阶段,并通过 `tasks_processed` 上报 staged
block 与 deferred release 计数,因此 A5 的 chip swimlane(`level >= 3`)会显示与
A2/A3 相同的逐阶段块。

```bash
# A5 chip-swimlane DFX 场景现在会渲染 Resolve/Drain/DrainPrepare/DrainPublish/Release 条
pytest tests/st/a5/tensormap_and_ringbuffer/dfx/chip_swimlane --platform a5
```

---

### 5. 支持本地 + 远端混合的 L4 CommDomain — [#1456](https://github.com/hw-native-sys/simpler/pull/1456)

**Why：** 一个 L4 CommDomain 此前无法同时横跨一个本地 L3 与一个远端 L3 节点。
跨机的集合通信 / TLOAD 工作没有受支持的路径,让单个 L4 parent 通过一个 Global
CommDomain 同时驱动本地 NPU(rank 0)与远端 NPU(rank 1)。

**How：** L4 现在把按 rank 排序的 Fabric 描述符转发给本地与远端 L3 节点,本地控制
经 `NEXT_LEVEL` mailbox、远端经 remote-L3 会话路由,将每个导入的 window 切片切成
`VMM_WINDOW` `Buffer`(于是 task 参数以自描述的 `Tensor` 视图指向它),并把域释放
绑定到 run 栅栏。两个新增的双机示例覆盖了域构建与一次 peer `TLOAD`。

```bash
# 机器 B:启动 remote L3 守护进程
python -m simpler.remote_l3_worker --host 192.0.2.20 --port 19073
# 机器 A:驱动本地+远端混合域
bash examples/workers/l4/compute_then_tload_mixed_l3/run_parent.sh
```

---

### 6. 通过 host-built Graph 运行 Qwen3-14B decode — [#1819](https://github.com/hw-native-sys/simpler/pull/1819)

**Why：** A3 的 host-build-graph Qwen 场景只是一个局部替身,并非完整 decode。此前
没有端到端示例展示在 host-build-graph 运行时上、由每层一个录制好的 Graph 驱动的
完整多层 LLM decode。

**How：** 新增的 `qwen3_14b_decode` host-build-graph 示例把该场景提升为完整的
40 层 decode:录制一个 decoder 层并以逐层 tensor 绑定回放,复用已有的 A3 kernel、
fixture 与 golden。

```text
examples/a2a3/host_build_graph/qwen3_14b_decode/test_qwen3_14b_decode.py
# 40 层,每层回放一个录制好的 host-built Graph
```

---

## 三、用户可见的缺陷修复

| PR | 修复说明 |
| ----------- | -------------------------------------------------------------- |
| [#1808](https://github.com/hw-native-sys/simpler/pull/1808) | host-built graph 上的 args dump 现在能正确选中被标记的 task 并输出其 tensor 载荷——此前 partial dump 选不到任何 task,hybrid dump 只输出元数据而无载荷。 |
| [#1769](https://github.com/hw-native-sys/simpler/pull/1769) | `Worker.release_buffer()` 现在会通知每个映射过该 buffer 的 consumer 丢弃其 import 缓存,修复了长期运行的 worker 上会持续增长、直到 consumer 进程退出才回收的 `/dev/shm` 泄漏。 |
| [#1749](https://github.com/hw-native-sys/simpler/pull/1749) | `Buffer.close()` 在底层 close 抛异常时不再泄漏其共享内存段,且已释放的 `Buffer` 不再继续派生 `Tensor`。 |
| [#1747](https://github.com/hw-native-sys/simpler/pull/1747) | 接收 READ 访问参数的 callable 现在拿到只读视图;此前通过它写入(例如 FORK_COW backing)会成功却静默丢数据。 |
