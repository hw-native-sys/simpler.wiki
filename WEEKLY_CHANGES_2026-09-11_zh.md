# simpler 每周对外变更（2026-09-11 ~ 2026-09-17）

本文档通过示例对比展示核心接口与特性变更；详情请参见各 PR。

---

## 一、接口变更

### 1. `--dump-args` 改用模式名，不再用等级数字 — [#2231](https://github.com/hw-native-sys/simpler/pull/2231)

**问题：** 这个开关看起来像一个 `0..3` 的严重度档位，其实不是。三种模式是两个互相独立的选择——哪些
task 进入 `args_dump.json`，以及其中哪些还会把 payload 写进 `args.bin`——因此包含关系是
`partial ⊂ hybrid ⊂ full`，而枚举值却是 `PARTIAL=1`、`FULL=2`、`HYBRID=3`。**等级 3 产出的东西比
等级 2 还少。** 更糟的是 `CallConfig.enable_dump_args` 会把越界值钳到数值最大值，于是想要"全部"而传了
一个过大数字的调用方，会静默地拿到中间模式 `HYBRID`，并且没有任何报错。

**方案：** 枚举重新编号，使每个值都严格包含下一级（`PARTIAL=1`、`HYBRID=2`、`FULL=3`）；同时所有
面向调用方的入口——pytest 的 `--dump-args` 选项、`CallConfig.enable_dump_args`、独立示例驱动——都改为
接收模式**名称**。这正是让重新编号变安全的关键：仍然传 `2` 的调用点会得到
`invalid choice: '2' (choose from 'off', 'partial', 'hybrid', 'full')`，而不是悄悄选中另一个模式。
setter 仍接受 int 以服务 wire 编解码，但越界时抛错而不再钳位。

```diff
-pytest tests/st --platform a2a3 --dump-args 3      # meant "everything", got hybrid
+pytest tests/st --platform a2a3 --dump-args full
```

```diff
 parser.add_argument(
     "--dump-args",
     nargs="?",
-    const=1,
-    type=int,
-    default=0,
+    const="partial",
+    default="off",
+    choices=("off", "partial", "hybrid", "full"),
 )
-main(dump_args=cli.dump_args)
+main(dump_args=dump_args_level(cli.dump_args))
```

只给开关不给值时默认仍是 `partial`。`simpler_setup.tools.core_swimlane` 从 `hybrid` 回放。

---

### 2. Graph 边界标量成为形参，标量读取需写明类型 — [#2160](https://github.com/hw-native-sys/simpler/pull/2160) [#2197](https://github.com/hw-native-sys/simpler/pull/2197)

**问题：**

1. **Graph body 可能把形参静默冻结成常量。** 在类型系统里，"读取边界标量的 body"和"读取常量的 body"
   完全无法区分——都是同一个 slot 数组里的 `uint64_t`。录制阶段只能靠比较调用方碰巧传入的 host 地址
   是否落在边界 slot 区间来还原两者的差别，于是一个把形参读入局部变量再转发该局部变量的 body，会
   **被录成常量**，此后该 Definition 的每次回放都复用这个过期值。
2. **两个 runtime 都不提供"按类型读"的接口，于是每个调用点自己写转换——而其中更顺手的那种写法对浮点
   是错的。** `Arg::scalar(i)` 与 `TaskArgsTpl::scalar(i)` 交回的都是 slot 的裸 `uint64_t`，所以要读成
   别的类型，只能用语言内置的 `static_cast<T>`，或用 `data_type.h` 里的共享函数 `from_u64<T>`。这两者
   对两个 runtime 都可用，也都在被使用——同一个 dsv4 decode workload，`host_build_graph` 版把这次读取
   写成 `static_cast<int32_t>(args.scalar(1))`，`tensormap_and_ringbuffer` 版写成
   `from_u64<int32_t>(orch_args.scalar(0))`。它们在整数上一致纯属巧合：slot 里存的是 `to_u64` 放进去的
   东西，而 `to_u64` 是一次 **union 位拷贝**（`data_type.h:217`），因此 `from_u64` 才是它的逆运算，而
   强制转换做的是对位模式的*数值*转换——对 `1.0f` 的位模式做 `static_cast<float>` 得到
   `1065353216.0`。调用点上没有任何东西指向正确的那一个，而错误的那个恰恰是最顺手的。

**方案：**

1. **标量同时携带值与它来自哪个 slot**；origin 为空表示静态。声明一个形参是否动态，由实参的值类别
   决定——`add_scalar` 传入左值或 `InheritableScalar` 即为动态，传字面量即为静态——而
   `add_static_scalar` / `add_static_scalars` 则无论传入什么都显式声明为静态。转发形参仍然是形参；把
   形参冻结成数值则会触发编译器诊断，而不再是静默改变行为。
2. **把转换收进访问器。** 两个 runtime 都新增 `scalar<T>(i)`，内部固定调用 `from_u64`。调用点不再自己
   写转换，也就不可能写错——把 slot 读成 `T` 只剩一种写法，而它就是正确的那一种。裸写 `scalar(i)` 通过
   默认模板参数保持原有语义；原先手写转换的 98 个调用点改为 `scalar<T>(i)`，语义不变。

**对应问题 1** —— 在 Graph body 里转发边界形参。直接转发在改动前就是对的；真正变化的是"经过局部变量"
的那一行：

```diff
 void graph_function(const GraphTaskArgs &args) {
     CoreTaskArgs task_args;
     task_args.add_scalar(args.scalar(0));   // direct: a parameter, before and after

-    // 改前：这是一个普通 uint64_t。录制阶段拿 `&pos` 去和边界 slot 的地址比对，比不中，
-    // 于是把本次录制运行的数值当作常量记了下来——没有任何告警，此后每次命中缓存都回放
-    // 这个数值。
-    uint64_t pos = args.scalar(0);
-    task_args.add_scalar(pos);
+    // 改后：origin 随值一起传递，经过局部变量不再有任何影响。
+    auto pos = args.scalar(0);
+    task_args.add_scalar(pos);              // 仍然是形参 0
+
+    // 冻结成常量现在是"写出来"的动作，而不是不小心掉进去的。
+    task_args.add_static_scalar(args.scalar<uint64_t>(0));
 }
```

`uint64_t pos = args.scalar(0);` 现在根本无法编译——它所需要的那个转换已被移除，于是这个原本会静默
冻结形参的写法，正是编译器如今拒绝的写法。

**对应问题 2** —— 一次读取，一种写法。下面是 dsv4 decode orchestration 里同一个 `my_rank` 读取，在两个
runtime 版本中的样子：

```diff
 // host_build_graph — decode_fwd_graph.cpp
-int32_t my_rank = static_cast<int32_t>(args.scalar(1));
+int32_t my_rank = args.scalar<int32_t>(1);

 // tensormap_and_ringbuffer — decode_fwd.cpp
-int32_t my_rank = from_u64<int32_t>(orch_args.scalar(0));
+int32_t my_rank = orch_args.scalar<int32_t>(0);
```

这两种旧写法在这里结果一致，只是因为 `my_rank` 是整数。在 float slot 上它们并不一致，而新写法正是正确
的那一半：

```cpp
float x = static_cast<float>(args.scalar(0));   // 1.0f's bit pattern -> 1065353216.0
float x = args.scalar<float>(0);                // from_u64            -> 1.0f
```

`Arg::has_error` / `error_msg` 由字段改为访问器 `has_error()` / `error_msg()`。`add_scalars` 现在按元素
类型模板化（数组元素都是左值，因此全部为动态）；`add_scalars_i32` 由它取代。`scalar<T>(i)` 的宽度上界
取自 slot 本身，而不再是硬编码的 8。

---

### 3. Graph body 只能使用经由其边界传入的 tensor — [#2251](https://github.com/hw-native-sys/simpler/pull/2251)

**问题：** 录制问的是*这块内存是谁的*，而不是*这个 tensor 是怎么进来的*。一个 tensor 通过在排好序的
buffer 地址数组里二分查找、逐字段比较来与边界匹配，内部输出与边界输出则靠地址是否大于 `1<<63` 来区分。
这两个问题并不是同一个：一个没有经过边界就进入 body 的 tensor——全局变量，或 Graph 之前就已产生的
tensor——只要它与某个形参共用同一块 buffer，在这个判据下就与该形参无从区分。于是它被记成那个形参的
view，此后每次回放都把它重绑到一块与它毫无关系的调用方 buffer 上。

**方案：** 每个 tensor 都被打上"从哪来"的标记——边界上是 `Space::PARAM` 加形参下标，body 自己产出的是
`Space::IN_GRAPH`，view 会传播该标记。分类只读这个标记，完全不看地址；两者都不带的 tensor 会被**按名字
拒绝**，录制放弃、bind 失败，而不是静默错配。地址只在归属确定之后才被用到，用于把已分类的 tensor 定位到
其所有者的块内。

另一件独立的事：边界被搬进录制自身的地址空间，使 Definition 里不再含有任何一方的绝对地址——形参的 buffer
地址被丢弃（回放时取自本次调用的实参），body tensor 的地址则存成相对 graph heap 的偏移。这才是让 image
能对着新 buffer 回放的原因，同时也把 `graph_rebind_tensor` 精简为一次拷贝加一次加法。边界契约也随之
写明：共享同一 buffer 的形参之间必须保持录制时的相对偏移（body 的 WAR/WAW 边正是由它们推导出来的），
而整个分区仍可整体平移——KV cache 上的 decode 循环正是这种情形。

Graph body 是函数指针而非带捕获的 lambda——body 在调用方返回之后才运行，因此 `invoke` 必须按值持有它
需要的一切——所以外来 tensor 进入 body 的途径是全局变量，或 Graph 之前就已产生的 tensor：

```cpp
static simpler::hbg::Tensor weights;   // or any tensor produced before the Graph

void layer(const GraphTaskArgs &args) {
    CoreTaskArgs t;
    t.add_input(weights);              // neither a parameter nor an in-graph output
    t.add_output(args.tensor(0).ref());
    rt_submit_aiv_task(FUNC, t);
}
rt_submit_graph(&layer, boundary_args);
```

改前：如果 `weights` 恰好与某个形参共用同一个 buffer 地址和大小，它会被记成那个形参的
`BOUNDARY_VIEW`，此后每次回放都把它重绑到一块与它毫无关系的调用方 buffer 上；若地址对不上，则整个录制
被标记为 unsupported，而且不会说是哪个 tensor。改后：按名字拒绝，bind 失败。这类 tensor 应改为作为边界
形参传入。显式依赖若指向 Graph 之外的 task，同样会被按名字拒绝。

---

### 4. 集合通信新增 Max/Min/Prod，通过新参数 `reduce_op` 选择 — [#2102](https://github.com/hw-native-sys/simpler/pull/2102)

**问题：**

1. **归约算子被硬编码在 kernel 里。** `allreduce` 与 `reduce_scatter` 只会做一件事——`TADD`——因此无论
   调用方怎么提交任务，Max、Min、Prod 都根本无法表达。
2. **五种 allreduce 模式里有两种在硬件上只可能做 Sum。** `bidirectional_ring` 与 `ibing` 构建在
   `TPUT<AtomicAdd>` 之上，而 ISA 里没有 AtomicMax/Min。因此只加一个算子参数而不管这两者，它们会接下
   一个自己无法履行的请求——kernel 会**静默地不写输出**，而不是报错。

**方案：**

1. **算子变成 kernel 据以分派的一个参数。** `reduce_op` 标量作为 `args[5]` 传入，选择
   TADD / TMAX / TMIN / TMUL。取值来自本地枚举 `CollectiveReduceOp`
   （`simpler_setup/incore/collectives_reduce_op.hpp`），它镜像 pypto 的 `ReduceOp`，从而不引入跨仓库
   include 依赖。
2. **两个只支持 Sum 的模式在提交之前就拒绝该请求**，在 orchestration 入口用 `rt_report_fatal`，于是
   run 以错误结束，而不是返回一个根本没人写过的输出。

```diff
 // allreduce_onephase_kernel.cpp — the reduction itself
-TADD(accTile, accTile, recvTile);
+switch (reduce_op) {
+case CollectiveReduceOp::kSum:  TADD(accTile, accTile, recvTile); break;
+case CollectiveReduceOp::kMax:  TMAX(accTile, accTile, recvTile); break;
+case CollectiveReduceOp::kMin:  TMIN(accTile, accTile, recvTile); break;
+case CollectiveReduceOp::kProd: TMUL(accTile, accTile, recvTile); break;
+}
```

由于每个调用方都要多传一个标量，所有涉及的 orchestration 入口都要多声明一个参数：

```diff
 return OrchestrationConfig{
-    .expected_arg_count = 5,  // 3 tensors + 2 scalars
+    .expected_arg_count = 6,  // 3 tensors + 3 scalars
 };
 ...
 params.add_scalar(orch_args.scalar(1));  // CommContext
+params.add_scalar(orch_args.scalar(2));  // reduce_op
```

```python
from tests.st.worker.collectives._helpers import CollectiveReduceOp
chip_args.add_scalar(int(CollectiveReduceOp.MAX))   # SUM | MAX | MIN | PROD
```

越界的 `reduce_op` 在 scene-test helper 里就会被拒绝，不会下发到设备。新增 P=2 的 Max/Min/Prod
sim + onboard 用例，覆盖 onephase/twophase/ring/reduce_scatter——其中 `twophase` 此前对非 Sum 算子完全
没有覆盖——另外还有负向用例，证明 `bidirectional_ring` 与 `ibing` 会抛错，而不是返回未写入的输出。

---

### 5. 嵌套 Worker 的诊断产物写入父级分配的命名空间 — [#2263](https://github.com/hw-native-sys/simpler/pull/2263)

**问题：** 每个 Worker 都从 0 开始给自己的 chip 编号，因此挂在同一个 L4 之下的两个 L3 Worker 会在同一个
run 根目录下同时声称 `rank0/d0`，互相覆盖各自的采集结果。跨两台机器时，双方甚至都察觉不到冲突。

**方案：** 被父级 attach 的 Worker 现在在父级命名空间之下拥有自己的一层，名字由它扮演的角色与父级分配的
稳定 id 组成——`Worker.add_worker()`、`Worker.add_remote_worker()` 与
`Worker.add_mpirun_worker_group()` 共用一个计数器，因此本地子节点与远程子节点绝不会撞号。本地、TCP 远程、
MPI 三种 L3 Worker 都会传播该 id，并且规则是递归的：被 attach 的 L4 先拥有 `network1N` 目录，其 L3 子节点
再在其下追加 `nodeN`。Host 日志绑定到本层自己拥有的命名空间。没有父级的 Worker 是自己这棵树的根，保持
传入的前缀不变，因此直连 L3 的目录布局保持原样。

```text
<output_prefix>/
├── host.<l4-pid>.log
├── node0/
│   ├── host.<l3-or-chip-pid>.log
│   └── rank0/d0/chip_swimlane_records.json
└── node1/
    ├── host.<l3-or-chip-pid>.log
    └── rank0/d0/...
```

自动 swimlane 合并目前仍只消费一个直连、同机的 L3 根，尚未遍历 node 命名空间——但分别采集的子树现在可以
放到同一个 run 根目录下而不再冲突。

---

### 6. A5 HBG scheduler swimlane 采用新的 phase schema — [#2178](https://github.com/hw-native-sys/simpler/pull/2178)

**问题：** A5 HBG 的 trace 里有一些 phase 已经不再对应 scheduler 的实际行为：`StateProbe` 的边界与 ready
选择（尤其是 deferred task）对不上；bar 无法关联到它所描述的 task；还有若干通道——`fanin`、bootstrap 结束
与 tail 计时——被记录下来却无人消费。

**方案：** phase 按真实决策点重新对齐，并以**物理 AIV 与 task id** 重新打标签，因此一条 bar 读作
`StateProbe(t23)` / `Dispatch(t23)`。AICPU 生命周期改为按线程采集，进入新的 `aicpu_lifecycle_records`
通道（level ≥ 2）并拥有独立的 **AICPU Lifecycle** 泳道。无人消费的通道被退役，同时共享的设备布局保留
预留存储；DFX 消费者、文档与测试覆盖随 schema 一同更新。

对于看采集结果的人来说，变化集中在三处：

```diff
 # Scheduler phase names, all on one Scheduler_<physical-AIV> lane
-fanin, ready_claim, ready_steal, direct_refill
+complete, resolve, state_probe, and one of dispatch / worksteal / refill

 # Perfetto bar labels — task-bound bars now name the task
-StateProbe
+StateProbe(t23)

 # A new lane, one per AICPU thread
+AICPU Lifecycle (pid=6): handshake, context publish, bootstrap, register release, exit
```

读取已有采集结果时，旧的 phase 名仍被接受。注意 `state_probe` 的边界被挪到与 ready 选择对齐，因此某个
phase 的时长在这次改动前后**不可直接比较**——它是另一段区间，而不是改了个名字。

**影响范围：仅 a5 + `host_build_graph`。** 所有 runtime 改动都在
`src/a5/runtime/host_build_graph/` 之下；a2a3 未受影响，两种架构上的 `tensormap_and_ringbuffer` 也未受
影响。越出该范围的只有离线侧——`simpler_setup/tools/swimlane_converter.py` 等工具需要认识新 schema，
同时仍能读旧采集结果——以及共享文档 `docs/dfx/chip-swimlane-profiling.md`。

**退役的**（采集了但无人消费）：整个 `SchedulerTailTrace` 结构——completion 各子步计时
（`completion_scan/consume/resolve/ready_publish/refill/finalize`）、按 core type 的 dispatch 计时
（`dispatch_probe/claim/prepare/materialize/publish`）、`gang_service`、`ready_poll`、`backoff`——
以及 claim 计时（`claim_start/end_cycles`、`claim_worker_id`、`ready_inbox_index`、`ready_source`）
和 `fanin` 通道。

**新增的**：`AicpuThreadLifecycleTrace`，取代按 core 的 `AicpuCoreLifecycleTrace`——索引改为 AICPU
线程，而不是该线程管理的 AIC/AIV worker，且每个 phase 都是显式的 start/end 对
（`handshake_start/complete`、`context_publish_start/complete`、`register_release_start/end`、
`exit_signal_start/end`、`exit_wait_start/end`），而旧结构记的是单个时间点。另有
`SchedulerPublicationMode`（`DISPATCH` / `REFILL`）以及 phase 记录上的 task id。

被删字段留下了 `scheduler_metadata_reserved[4]` 占位，因此设备侧 layout 大小不变，host↔device 的 wire
约定未改。



---

### 7. bind 的 `args` 阶段改报 `h2d=` 而非 `staged=` — [#2213](https://github.com/hw-native-sys/simpler/pull/2213)

**问题：** "stage" 在本仓库里有四种互不相干的含义，且没有任何地方给出定义。其中两种就挤在同一个文件里：
`host_build_graph` 的 `runtime_maker.cpp` 用 `staged=%d` 报告拷贝到设备的调用方 tensor，而一百行开外又
有一个 `staging` 块，指的是 host 侧的暂存内存。展示给用户的错误文本继承了这份歧义。

**方案：** 只重命名其中一种含义——每次 run 把调用方 tensor 拷入设备内存这一动作——并复用仓库里已有的
名字：该操作就是 H2D copy-in，而 `h2d` 正是相邻 bind 阶段已经在用的写法（`BindArenaH2d`、`arena_h2d`）。
其余含义保持原词。行为不变；该属性串没有任何程序化解析方。

```diff
-[STRACE] chip.run.bind.args ... staged=19
+[STRACE] chip.run.bind.args ... h2d=19 bytes=40900000000
```

`tensormap_and_ringbuffer` 的 `stage_device_args` 更名为 `copy_in_device_args`；
`Failed to stage tensor %d to device` 改为 `Failed to copy tensor %d in to the device`。

---

### 8. `ChildMemoryTaskArgs` 迁入 `simpler_setup.scene_test` — [#2209](https://github.com/hw-native-sys/simpler/pull/2209)

**问题：** `simpler_setup` 是面向用户的包，其顶层模块即属于公开接口。而 `ChildMemoryTaskArgs` 并不是
通用设施——`build_args` 返回的是 scene-test 的 `TaskArgs`，`copy_back` 还要按属性名伸进
`TaskArgsBuilder`——对一个手里没有 scene-test 对象的调用方毫无意义。它当初是在没有被决策的情况下落到
独立模块里的，结果既不是内部实现，也不是有意公开的接口。

**方案：** 把它移到 `_RehostedTaskArgs` 旁边——后者为同一批用例持有同一类状态。它不带前导下划线，这样
仓内驱动可以和已经在用的其它 `scene_test` helper 一起导入它。

```diff
-from simpler_setup.child_memory_task_args import ChildMemoryTaskArgs
 from simpler_setup.scene_test import (
+    ChildMemoryTaskArgs,
     build_output_prefix,
     compile_chip_callable_spec,
 )
```

行为不变。它仍是 scene-test helper，不属于 `simpler_setup` 的公开接口。

---

## 二、新特性

### 1. Scene test 可以把某个 tensor 声明为设备常驻 — [#1854](https://github.com/hw-native-sys/simpler/pull/1854)

*Scene-test 层：只改了 `simpler_setup/` 与 `examples/`，`src/` 一行未动。*

**问题：** L2 scene test 每一轮都要为每个参数重建整套设备暂存——`device_malloc`、H2D、kernel、D2H
拷回、`device_free`。对内容根本不变的输入来说这纯属重复，而且也不忠实于该用例所代表的负载：真实的
serving decode 会让 KV cache 常驻，每步只接纳一个新 token。自己持有 `Worker` 的驱动一直可以分配一次
反复使用（`worker.malloc` + `copy_to`），两个 Qwen 驱动也正是各写了一套 helper 这么做的——唯独
scene-test 语料没有办法表达它。

**方案：** `TensorArg(name, value, child_memory=True)` 让该参数在整个 case 期间持有一块 case 自有的设备
buffer，走 runtime 已有的设备内存直通路径——任何一轮都没有分配、没有 H2D、没有拷回。
`ChildMemoryTaskArgs` 持有这些 buffer，并且一次只消费一个 fixture，因此流式驱动可以在生成下一个大权重
之前先释放上一个；两个 Qwen 驱动的手写 helper 由它取代。

```diff
-specs.append(TensorArg(name, value))
+specs.append(TensorArg(name, value, child_memory=True))
```

```python
builder.add_tensor("kv_cache", kv, child_memory=True)   # same keyword on TaskArgsBuilder
```

该声明是**按参数粒度、且与 `--rounds` 无关**的，这是刻意的：`--rounds` 是
`tools/benchmark_rounds.sh` 与 `docs/dfx/l2-timing.md` 的基准量纲，若让它顺带决定内存策略，跑 1 轮和跑
2 轮测的将是结构上不同的东西。`IN` / `INOUT` 在 setup 时上传一次；`OUT` 只分配不上传。child-memory
**输出**会跨轮累积状态（host 暂存的输出则每轮被还原），因此其 golden 也随之累积，并在最后一轮之后比较
一次。该声明要求 L2、连续的 CPU fixture 与互不重叠的存储。

---

### 2. Host orchestration 可以读取设备常驻的 tensor — [#2212](https://github.com/hw-native-sys/simpler/pull/2212)

*Runtime 层：改动在 `src/{a2a3,a5}/runtime/host_build_graph/` 与 `src/common/platform/`，
对所有调用方生效，不限于 scene test。*

**问题（这是早就存在的限制，并非 #1854 引入）：** `host_build_graph` 的 orchestration 跑在 host 上，可以
用 `get_tensor_data` 读取输入的字节来决定 graph 形状。而这一直只是*暂存的副作用*：bind 在把 tensor 拷入
设备的同时，把调用方自己那份 host buffer 注册为可读窗口。设备常驻的 tensor 没有这样一份 host 副本——
bind 直接把它放行、什么也不注册——因此对它的任何访问都会撞上 `report_fatal`。

**方案：** bind 现在为每段 child memory 登记一个**未解析**的条目——只有设备地址与大小，尚无访问方式，也
不调用平台。第一次落进该区间的访问，才对整块分配解析一次：

| 平台 | 触达方式 | 每次访问开销 |
| ---- | -------- | ------------ |
| a2a3 onboard、sim | `halHostRegister` 把整块分配映射进 host 地址空间 | 无 |
| a5 onboard、64 KiB 页 host（[#1531](https://github.com/hw-native-sys/simpler/issues/1531)） | 无 host-map 路径，每次访问一次 D2H 拷贝 | 一次 PCIe 往返（约 9.5 µs，[#2234](https://github.com/hw-native-sys/simpler/pull/2234)） |

"访问时才解析"而非"bind 时就解析"正是它可负担的原因——#1848 实测无条件全部注册为约 256 ms/run——并且
这也意味着拿到映射的集合恰好等于 orchestration 真正触碰过的集合。映射由拥有
`device_malloc`/`device_free` 的 runner 持有，因此共用同一 buffer 的 tensor 共享它，并由 `free_tensor`
在页面释放前先行释放；a2a3 onboard 实测跑 5 轮只建立 2 次映射，而不是 10 次。

第二行的开销是按*访问次数*计的，因此被大量读取的 tensor 在该平台上仍应保持 host 暂存；走了该路径时，
bind 的 `BindHostViewClose` 属性会报告 `devcopy=N`。无论哪种平台，runtime 自行创建的 graph-heap tensor
都仍不可读——它们在被某个 task 写入之前是未初始化的。

---

### 3. `device_wall` 发布原始设备时钟边界，从而可对不同 run 求差 — [#2262](https://github.com/hw-native-sys/simpler/pull/2262)

**问题：** "两次 run 之间设备空闲了多久"这个问题，用轻量计时通道回答不了。host 时钟回答不了——host 侧的
区间里混着 PCIe 与驱动开销，不是设备自己的空闲时间；设备侧通道同样回答不了，因为**每个设备时间戳发出时
都是相对该次 run 自己最早那个 sub-phase 的偏移**。于是每次 run 各自带着自己的原点，两次 run 的数字没有
可供相减的共同基准。

数据本身从来不缺：AICPU 用 `get_sys_cnt_aicpu()` 给每个 phase 打点，那是一个从不按 run 复位的自由运行
计数器。只是 host 在把各 phase 换算成偏移时把这个原点减掉了，而被减掉的那个值没有被任何地方保留下来。

**方案：** 把原点留住。RunWall 的 `min_start` / `max_end`——跨 AICPU 线程的最早起点与最晚终点——以原始、
未换算、未 rebase 的 tick 保留，并作为属性挂在 `device_wall` marker 上：

```text
device_wall ... dev_id=4 dev_start_cycle=4055254360695 dev_end_cycle=4055254392754 dev_cnt_hz=50000000

idle between run N and N+1 = (dev_start_cycle(N+1) - dev_end_cycle(N)) / dev_cnt_hz
```

另外两个属性不是装饰。`dev_cnt_hz` 是这些 tick 本身所处的单位（a2a3 为 50 MHz，a5 为 1 GHz）——
**不是** `cntfrq_el0`，两者并不相同；`dev_id` 则用于防止把两台设备的 tick 拿去相减。**先相减，再换算**：
把两端各自先换成 ns 会让两端都发生舍入，可能把一个亚微秒级的间隔整个吃掉。

该 span 的 `ts` 刻意保持为 0——它是 depth-3 子 phase 用来定位的原点，改成绝对时刻会破坏它们的包含关系；
这两个边界作为属性搭载，旧的解析器会直接忽略。可比性仅限于同一设备、同一计数器纪元，跨设备复位则完全
无效；phase 未被打点时两个边界都读回 0。仅 onboard 平台发出；sim 的 `device_wall` 由 `steady_clock`
推导，仍只发 `ts`/`dur`。

---

### 4. hbg early dispatch 覆盖 in-graph task 与 Graph body — [#2167](https://github.com/hw-native-sys/simpler/pull/2167)

**问题：** early dispatch——在生产者*发布*时就预置消费者的 block，而不等它完成——此前只覆盖顶层 task。
Graph body 的内部边，以及从普通 task 进入 Graph 的那条边，都享受不到，因此由 Graph body 构成的 run 在
每条内部边上都要付出完整的完成时延。

**方案：** 复用已有的 publish 链而非另起一套：候选任务挂在其最深的未发布生产者上，生产者放置完最后一个
逻辑 block 即封链，脱离的等待者重新扫描并预置。in-graph 的注册发生在 materialization 阶段，该点对每个
graph 都是单一所有者。Graph shell 按顶层规则中去掉"派发到核"相关项后即可成为候选（它没有 predicate、
没有 shape、不占核），其 release 会预置 body 的 root——而这些 root 仍然只有在 shell 真正完成并把它们
路由过去时才会起跑，因此 shell 所代表的数据依赖依然被遵守。

```cpp
// Make the producer's consumers early-dispatch candidates, including Graph shells
seed_args.add_input(a);
seed_args.add_output(seeded_input_info);
seed_args.set_allow_early_resolve(true);
rt_submit_aiv_task(FUNC_ADD_SCALAR, seed_args);
```

仍有一个方向未覆盖：Graph 作为*生产者*——shell 本身不发布任何放置信息，消费者无从押注。body 内部
仅作依赖用途的 DUMMY root 不索引任何按 shape 的派发队列，因此永远不会被 shell 的提前 release 预置。

---

## 三、用户可见的缺陷修复

| PR          | 修复说明                                                       |
| ----------- | -------------------------------------------------------------- |
| [#2225](https://github.com/hw-native-sys/simpler/pull/2225) | 带 level-4 时钟锚点的 run 执行成功却不产出 profiling JSON；在同一个 Worker 上反复开关 profiling，会让编排等待上一次 run 的 profiling 队列，导致 scheduler 饥饿 |
| [#2207](https://github.com/hw-native-sys/simpler/pull/2207) | 在 sim 上，失败的 run 一份诊断都不导出——没有 swimlane JSON、没有 dump manifest、没有 `deps.json`——恰恰是最需要看 trace 的那次 run 什么都没留下 |
| [#2208](https://github.com/hw-native-sys/simpler/pull/2208) | 在 a5 上，PMU collector 初始化失败的 run 仍返回**成功**且没有 PMU 数据，与"测了但没测到有意思的东西"无法区分；现在改为失败，与 a2a3 及其它所有 collector 一致 |
| [#2145](https://github.com/hw-native-sys/simpler/pull/2145) | profiler 的 drain 可能在 block 映射被并发更新的同时解析指针，且 quiesce 确认可能来自一次陈旧的扫描，导致 profiling 记录损坏或丢失 |
| [#2195](https://github.com/hw-native-sys/simpler/pull/2195) | 在 A2/A3 上，AICPU 占用掩码按 die 本地位序解读，而 worker 亲和性用的是共享的 OS CPU 命名空间，导致 scheduler 线程被绑到错误的 die；非法的 die 元数据与超宽掩码现在会被拒绝而不再静默截断 |
