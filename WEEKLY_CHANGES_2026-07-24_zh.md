# simpler 每周对外变更（2026-07-24 ~ 2026-07-30）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. 从 `CallConfig` 与场景测试配置中移除 `block_dim` — [#1309](https://github.com/hw-native-sys/simpler/pull/1309)

**为什么：** `block_dim` 让调用者固定一个任务占用多少个 AICore block，但这个宽度是设备的属性，而非任务的属性。仓库内所有调用者要么保留 "auto" 哨兵值，要么固定成它所针对的那一款设备的宽度。把它固定得低于设备宽度会白白浪费核；固定得高于设备宽度则会在运行时被拒绝。这个开关只是重复了运行时已经知道的信息，却在任务接口、打包的 mailbox wire 布局、以及 remote-L3 协议里都塞进了一个字段。

**怎么做：** 删除 `CallConfig.block_dim` 及其全部管线；runner 现在始终从 stream 的容量解析 block 数量。任何携带 `block_dim` 的场景测试 `CASES[*]["config"]` 或 `CallConfig(...)` 都必须移除它——宽度现在就是设备自身的宽度。

```diff
-            "config": {"aicpu_thread_num": 4, "block_dim": 24},
+            "config": {"aicpu_thread_num": 4},
```

若某次运行需要*知道*宽度，现在在编排阶段通过 `rt_available_cluster_count()` / `rt_available_aiv_count()` 查询（见 二.4），而不是预先固定。

### 2. 用严重级别替代冗长的日志分层 — [#1475](https://github.com/hw-native-sys/simpler/pull/1475)

**为什么：** 日志曾带有十个 INFO 冗长度分层 `LOG_INFO_V0` … `LOG_INFO_V9`，其数字在各调用点之间没有一致含义，也无法表达 "warning" 或 "error"。编排代码（以及用户从中复制的示例，例如 `scalar_data`）用到 `LOG_INFO_V0`，因此这套分层词汇泄漏进了用户编写的编排代码。

**怎么做：** 移除 `LOG_INFO_V0..V9` 宏并统一折叠为 `LOG_INFO`；引入真正的严重级别阶梯——`LOG_DEBUG`（10）、`LOG_INFO`（20）、`LOG_TIMING`（25）、`LOG_WARN`（30）、`LOG_ERROR`（40），默认阈值为 `TIMING`。任何使用 `LOG_INFO_V*` 宏的编排或示例都必须迁移到 `LOG_INFO`（或更合适的严重级别）。

```diff
-    LOG_INFO_V0("scope   : %7.3fus (%5.1f%%)", cycles_to_us(prof_scope), pct);
+    LOG_INFO("scope   : %7.3fus (%5.1f%%)", cycles_to_us(prof_scope), pct);
```

板上 AICPU 的严重级别仍来自 CANN，其中预先设置的 `ASCEND_GLOBAL_LOG_LEVEL` 优先；host 阈值在 `Worker.init()` 时一次性快照，因此请在该调用之前配置 CANN 的严重级别。

---

## 二、新特性

### 1. `Worker.submit()` 与按次运行的完成句柄 — [#1460](https://github.com/hw-native-sys/simpler/pull/1460)

**为什么：** `Worker.run()` 构建 DAG 并阻塞直至该次运行完成，这是唯一可用的形态。想要继续做别的事（构建下一张图，或稍后再检查完成情况）的调用者没有非阻塞入口，也没有一个代表"这一次运行的完成"的对象可供等待、轮询或读取结果。

**怎么做：** `Worker.submit()` 同步构建 DAG 并返回一个 `RunHandle`，此时设备端的工作可能仍在执行。句柄提供 `done`、`wait(timeout)` 和 `result(timeout)`；终态结果会被缓存，因此重复且并发的等待观察到相同结果，并且恰好只有一个等待者执行 fence 拥有的清理。`Worker.run()` 现在正好等于 `submit(...).wait()`，因此已有的阻塞式调用者不受影响。

```python
from simpler import Worker
from simpler.worker import RunHandle

handle = worker.submit(orchestration)   # 立即返回；运行可能仍在进行
assert isinstance(handle, RunHandle)
# ... 此处可构建/检查其它工作 ...
handle.wait(5.0)                        # 或 handle.wait() 无限阻塞
assert handle.done
result = handle.result()                # 缓存的终态结果
```

同一时刻只允许一次活跃的设备运行：后一次 `submit()` 会先排空前一个句柄再构建下一张 DAG，因此准备一次运行绝不会与执行另一次运行重叠。图构建错误在 `submit()` 中保持同步抛出；设备/端点错误归属于发起它的句柄。

### 2. `committed_device_memory()`——权威的已提交 HBM 总量 — [#1592](https://github.com/hw-native-sys/simpler/pull/1592)

**为什么：** 下游运行时用 `aclrtGetMemInfo` 来估算缓存大小，但它会少算 simpler 自己的设备 HBM——`rtMalloc` 支撑的 ring-heap arena 对它不可见。消费者无从得知 simpler 自身已提交了多少 HBM，也就无法把它减去，从而会过量提交。

**怎么做：** 新增一个查询，暴露 simpler 权威的已提交 HBM 总量，统计经由 host `MemoryAllocator` 路由的内存（用户张量 + 池化 arena + 运行时缓冲；不含 HCCL/VMM 通信窗口）。它贯穿三层管线：L1 字节计数器、L2 每芯片 `ChipWorker` 只读属性、以及在端点层级中镜像的 L3 控制 op，最终暴露在 `Worker` 门面上。

```python
before = worker.committed_device_memory()   # 该 worker 已提交的字节数
# ... 分配设备张量 / 运行工作 ...
after = worker.committed_device_memory()
print(f"simpler committed {after - before} bytes of HBM")
```

在 L3，`Worker` 转发给 fork 出的芯片子进程。Closes #1457。

### 3. `task_interface` 中的 FP8 / FP4（MX）dtype 支持 — [#1473](https://github.com/hw-native-sys/simpler/pull/1473)

**为什么：** MX 分块缩放的 FP8/FP4 张量根本无法流经任务接口——host dtype 未注册，因此 torch 的 `float8_e4m3fn` / `float4_e2m1fn_x2` 张量没有可映射的 `DataType`，无法进行 host↔device 字节传输与计算。

**怎么做：** 注册 MX 分块缩放的 host dtype 及其大小，添加 nanobind 枚举绑定，并通过 `torch_interop` 映射这些 torch dtype（用 `getattr` 保护，使较旧的 torch 静默跳过它缺失的 dtype）。

```python
from simpler.task_interface import DataType
# 新增可用：DataType.FP8E4M3FN、DataType.FP8E8M0、DataType.FP4E2M1
arg = make_tensor_arg(t.to(torch.float8_e4m3fn), DataType.FP8E4M3FN)
```

`FP8E5M2` 有意省略（MX 路径使用 `E4M3FN` + `E8M0` scale）。目前使用 `TMATMUL_MX` 的 `mx_fp_gemm` 场景测试仅限板上 a5——a5 的 CPU sim 桩缺少 MX 加载路径。

### 4. `rt_available_cluster_count()` / `rt_available_aiv_count()` 编排辅助函数 — [#1458](https://github.com/hw-native-sys/simpler/pull/1458)

**为什么：** 编排没有办法询问当前这次运行实际拥有多少 cluster 或 AIV 核，于是 MIX 和 AIV 队列硬编码了 `24` 或 `36`。这个字面量悄悄地固化了一种设备几何，因此一段编排只能在它被编写时所针对的那颗芯片上正确运行。

**怎么做：** 两个 op 暴露运行时在 wire 阶段已锁存的计数，覆盖 `tensormap_and_ringbuffer`（a2a3、a5）和 `host_build_graph`（a2a3）。编排从这次运行的真实宽度来确定其队列大小，而不是从字面量。

```cpp
const int32_t cluster_count = rt_available_cluster_count();
const int32_t aiv_count     = rt_available_aiv_count();
// 从这些值确定 MIX / AIV 队列大小，而非硬编码的 24 / 36
```

与移除 `block_dim`（一.1）配套：运行时决定宽度，编排把它读回来。

### 5. 场景测试的 `skip_golden` 与可覆写的 `compare_outputs` — [#1470](https://github.com/hw-native-sys/simpler/pull/1470)

**为什么：** 场景测试框架用固定的 `torch.allclose` 把每个输出与 `compute_golden` 对比，唯一的逃生口是全局 `--skip-golden` 开关。一个有效范围由设备决定的输出（某任务每个 SPMD block 只写一个 slot，只定义它实际跑过的前缀）无法被校验；而带有仅用于诊断张量的用例不得不通过 monkey-patch 一个私有框架方法把它丢掉。

**怎么做：** 两个按用例的钩子。`CASES[*]["skip_golden"]`（默认取类属性 `SKIP_GOLDEN`）把某用例标记为没有可在 host 计算的 golden，于是不再为它调用 `compute_golden`。`compare_outputs()` 现在是可覆写的公开方法，因此用例可以只比较子集、应用逐张量容差，或从输出中读取有效范围。

```python
class MyCase(SceneTestCase):
    def compare_outputs(self, test_args, golden_args, output_names, params):
        # 例如：排除一个没有 golden 的诊断张量
        super().compare_outputs(
            test_args, golden_args,
            [n for n in output_names if n != "timing"], params,
        )
```

全局 `--skip-golden` 开关仍会在各处强制跳过。

### 6. `from simpler import Worker` — [#1535](https://github.com/hw-native-sys/simpler/pull/1535)

**为什么：** `simpler.__all__` 只公开了日志辅助函数，因此运行时自己的入口点无从发现：`from simpler import Worker` 会失败，调用者必须知道要写 `from simpler.worker import Worker`，尽管包 docstring 自称是"公开的 Python 表面"。

**怎么做：** `Worker` 和 `task_interface` 子模块现在通过 PEP 562 模块 `__getattr__` 在首次访问时解析，而非在 import 时急切导入，因此 `import simpler` 仍然零开销，也不需要 `_task_interface` 扩展（日志辅助函数刻意在没有它时也能工作）。

```python
from simpler import Worker          # 现在可用
# from simpler.worker import Worker # 仍然可用
```

有意不扁平化：任务/可调用类型仍保留在 `simpler.task_interface`，因为 `simpler.task_interface.Tensor`（设备描述符）与 `simpler_setup.Tensor`（场景测试参数 NamedTuple）是同名但无关的类型。

### 7. `deps_viewer` 数据流边模式 — [#1377](https://github.com/hw-native-sys/simpler/pull/1377)

**为什么：** `deps_viewer` 的结构化约减会丢掉那些仅在*结构上*冗余的 creator 边，却没有对照实际的字节级数据流去证明它们冗余——因此约减后的图可能隐藏一条 TensorMap 数据流认定为真实的边，而且没有办法看清证明究竟覆盖了哪些边。

**怎么做：** `--edge-mode` 在 `full` / `reduced` / `omitted` 之上新增两种模式：`reduced_dataflow` 只保留通过字节级 TensorMap 数据流证明的边，`omitted_dataflow` 恰好展示该证明所退役的结构冗余边（其补集）。creator 边现在在 `reduced` 与 `omitted` 中都被保留，`OUTPUT_EXISTING` 边界也被保留。

```shell
python -m simpler_setup.tools.deps_viewer deps.json --edge-mode reduced_dataflow
python -m simpler_setup.tools.deps_viewer deps.json --edge-mode omitted_dataflow
```

数据流模式需要完整的标注才能运行该证明。

### 8. `host_build_graph` 上的 `dep_gen` 捕获 — [#1492](https://github.com/hw-native-sys/simpler/pull/1492)

**为什么：** `--enable-dep-gen` 在 `host_build_graph` 上产不出可用的 `deps.json`。该运行时在 host 上编排，因此它半接线的设备编排捕获路径（init 了但没有 set-orch-thread / flush）既没有设备线程来拥有 ready 队列，也没有东西可 flush——用户请求的依赖图悄悄地从未生成。

**怎么做：** 在 `host_build_graph` 实际构图的地方（host 编排器）捕获：`compute_task_fanin` 在解析时记录 creator 保留与 TensorMap 查找，`submit_task_common` 记录声明的依赖。写入 `deps.json` 的是运行时自身的解析结果，模式与设备编排 replay 相同，因此 `deps_viewer` 与 swimlane join 对两种运行时的读取方式一致。

```shell
# 现在在 host_build_graph 上也能产出正确的 deps.json
pytest tests/st/a2a3/host_build_graph/... --enable-dep-gen
```

一条接线错误的分支会报错，而不是写出一个空但合法的 `deps.json`。

---

## 三、用户可见的缺陷修复

| PR          | 修复说明                                                                                     |
| ----------- | -------------------------------------------------------------------------------------------- |
| [#1557](https://github.com/hw-native-sys/simpler/pull/1557) | 对活跃设备分配内部 `base + offset` 地址的 `copy_to` / `copy_from`（对常驻缓冲的局部更新）曾被当作未知地址拒绝；现在被包含在内的范围会被接受。 |
| [#1514](https://github.com/hw-native-sys/simpler/pull/1514) | 一个整段分配虽能放进已排空的 heap ring 但跨越了环回处，导致死锁；ring 现在会重定位到其基址。 |
| [#1482](https://github.com/hw-native-sys/simpler/pull/1482) | `RunHandle.wait()` 期间的 `KeyboardInterrupt` / `SystemExit` 会让句柄停留在非终态，使得之后每次 `wait()`——以及 `Worker.close()`——永久阻塞。 |
| [#1003](https://github.com/hw-native-sys/simpler/pull/1003) | 在发布 `TASK_DONE` 之前退出的 chip/sub 子进程会让父进程永远自旋轮询其 mailbox；死掉的子进程现在被报告为端点失败。 |
| [#1495](https://github.com/hw-native-sys/simpler/pull/1495) | 父进程被杀（SIGKILL / OOM / 任务取消）后，fork 出的 worker 子进程仍在忙等并永久占用一个核；现在父进程消失后它会退出。 |
| [#1497](https://github.com/hw-native-sys/simpler/pull/1497) | 携带数据重定位的 AICore kernel（例如任何基于 CANN AscendC 构建、其 `g_kfcClient` / TPipe 全局无法内联消除的 kernel）曾在加载时被拒绝；现在能正常链接并加载。 |
| [#1485](https://github.com/hw-native-sys/simpler/pull/1485) | 同一次运行中两个无序的 `OUTPUT` 写入者写同一张量 key 时，消费者可能在第二个写入者运行之前就读取缓冲，产生错误结果。 |
| [#1511](https://github.com/hw-native-sys/simpler/pull/1511) | `cleanup_retired` 释放了被复用 slot 的整条 entry 链，在 release 构建中丢掉了仍存活任务的 TensorMap entry——静默损坏，producer 从 map 中消失。 |
| [#1486](https://github.com/hw-native-sys/simpler/pull/1486) | 在满配设备上 `dep_gen` 丢掉了图的最初若干任务（与 AICore 握手竞态），产出被 host 报告为一致的残缺 `deps.json`。 |
| [#1513](https://github.com/hw-native-sys/simpler/pull/1513) | AICPU 缓冲轮转后 L2 swimlane 记录可能越界进入下一个缓冲代，损坏采集到的 trace。 |
| [#1523](https://github.com/hw-native-sys/simpler/pull/1523) | 由不同树版本构建的 `_task_interface` 扩展（切分支/rebase 后未重装）会把结构体字段静默读成 0；import 现在会报错并给出精确的重装命令。 |
