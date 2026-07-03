# simpler 每周对外变更（2026-06-26 ~ 2026-07-02）

本文档通过示例对比呈现核心接口与特性变更；详情请见对应 PR。

---

## 一、接口变更

### 1. Args dump：位置化 `func_ids` 模型，无需每 incore 的 `arg_index` — [#1123](https://github.com/hw-native-sys/simpler/pull/1123) [#1181](https://github.com/hw-native-sys/simpler/pull/1181)

**Why：** args dump 原本通过一个脆弱的"拼接活跃 subtask 的 signature、其和 == payload"闸门推断每个 tensor 的
`func_id` 与 payload 槽位——协作型 mix 必须恰好在一个 subtask 上声明共享 tensor，其他 subtask 的 `func_id`
不可见，且各 subtask 之和与 payload 不匹配就会**整个任务被跳过**，新的 `l0_swimlane` 无法把被 dump 的 tensor 归属到
使用它的 kernel。#1123 最初通过让每个 incore 声明一个与 `signature` 平行的强制 `arg_index` 数组来修复，但 #1181
随后发现该模型对 l0_swimlane（回放整个 mix）过窄，于是在**同一周内取代并移除了它**。

**How：** 窗口结束时的最终模型是位置化的：每个 incore 声明其完整 mix-task `signature`，dump 把 signature 第 `i` 项
映射到 payload 第 `i` 槽，因此 `CoreCallable.build` / `make_callable` **完全不再接收 `arg_index`**（参数、字段、访问器
均已移除——本窗口内一进一退）。每条记录现在携带任务的活跃 subtask 集合作为 `func_ids` 数组（其 mix 归属），而非单个标量
`func_id`。

```diff
- "func_id": 2                       // single scalar per record (#1123)
+ "func_ids": [0, 1, 2]              // active-subtask set — mix membership (#1181)
```

对 incore 编写者的净效果：**无需再写 `arg_index`**；唯一的源码改动是 **offset-mix** incore 需把 `signature`
补全为完整 payload 宽度，使位置化映射覆盖每个槽位。任何解析 `args_dump.json` 的脚本须改读 `func_ids`（数组）而非
`func_id`（标量）。

---

## 二、新特性

### 1. Runtime 超时可通过环境变量配置 — [#1127](https://github.com/hw-native-sys/simpler/pull/1127)

**Why：** op-execute、stream-sync 与 scheduler no-progress 三个截止时间原本是编译期常量。使用长时编排图的用户无法在不重建
runtime 的情况下调大它们，于是一个本就慢的合法负载会被当作 hang 而被回收。

**How：** host 端现在解析 `PTO2_OP_EXECUTE_TIMEOUT_US`、`PTO2_STREAM_SYNC_TIMEOUT_MS` 与
`PTO2_SCHEDULER_TIMEOUT_MS`，把 scheduler 覆盖值传播进 a2a3/a5 的 runtime 布局，并在正常路径与 force-reset
排空路径中都使用解析后的 stream-sync 值。非法取值与顺序错误会带警告地回退到安全默认值。

```bash
PTO2_SCHEDULER_TIMEOUT_MS=8000 \
PTO2_OP_EXECUTE_TIMEOUT_US=60000000 \
PTO2_STREAM_SYNC_TIMEOUT_MS=70000 \
    python -m pytest examples/... --platform a2a3 --device $TASK_DEVICE
```

onboard 覆盖仅在 `scheduler < op-execute < stream-sync` **且** `stream-sync > scheduler + 1.5 s`
（冷启动余量）时才被接受；请按你最坏情况的编排窗口设置 `PTO2_STREAM_SYNC_TIMEOUT_MS`。

### 2. 串行 orchestrator→scheduler 启动闸门 — [#1176](https://github.com/hw-native-sys/simpler/pull/1176)

**Why：** `tensormap_and_ringbuffer` runtime 始终让编排与调度重叠。对于 A/B 测量、以及重叠会干扰计时的图，没有办法强制
scheduler 等到 orchestrator 完成后再分发。

**How：** 一个**可选**的 `PTO2_SERIAL_ORCH_SCHED=1` 环境变量让 AICPU scheduler 线程在
`resolve_and_dispatch()` 前等待 `orchestrator_done_`（a2a3 + a5）；默认行为不变。
`tools/benchmark_rounds.sh --serial-orch-sched` 会以两种模式各跑一遍并打印 serial-vs-parallel 差异表。

```bash
PTO2_SERIAL_ORCH_SCHED=1 python -m pytest examples/... --platform a2a3
tools/benchmark_rounds.sh -p a2a3 -n 1 --serial-orch-sched   # delta table
```

串行模式会抬高峰值资源占用——大图可能需要更大的 ring heap（例如 `PTO2_RING_HEAP=536870912`）。

### 3. `[STRACE]` 分阶段 host/device 计时 + device-phase 拆分 — [#1177](https://github.com/hw-native-sys/simpler/pull/1177) [#1183](https://github.com/hw-native-sys/simpler/pull/1183)

**Why：** 单次 `run` 只报告一个不透明的墙钟时间。没有一等手段能看清时间去了哪里——host 的 bind 与片上墙钟之间，以及片上墙钟内部
orchestrator、scheduler、还有（一次真实 qwen3-14B decode 中发现的）在 orch/sched 尚未开始*之前*就跑掉的约 22 ms
`graph_build` 预处理。

**How：** 执行过程现在会按阶段**发射** `[STRACE]` 日志标记——host span（`simpler_run` / `bind` /
`runner_run` / `validate`）加上每线程的 AICPU device phase（preamble / so_load / graph_build，后者在
#1183 中进一步拆为 `config_validate` / `arena_wire` / `sm_reset` / post_orch / orch / sched）。解析是独立的离线步骤；
`[STRACE]` 现在是唯一真相来源（旧的 device-log 计时解析器已删除）。**破坏性变更：** `worker.run` /
`ChipWorker.run` 不再*返回*计时对象——请改为离线读取标记。

```diff
- timing = worker.run(callable, args)      # RunTiming return value — removed
- print(timing.device_wall_us)
+ worker.run(callable, args)               # returns None; emits [STRACE] markers
```
**采集(默认已开,无需配置):** `[STRACE]` 由编译期 `SIMPLER_PROFILING`(默认 on)控制、按
`LOG_INFO_V9`(默认可见)发出——跑用例不用加任何开关,`2>&1` 存下日志即可:

```bash
# sim:直接跑;onboard 用 task-submit 包裹。--rounds N 让逐轮表有冷/热多行
python examples/.../test_vector_example.py -p a2a3sim --rounds 3 > /tmp/strace.log 2>&1
```

**改视图(靠 `strace_timing.py` 的四个选项,前三个互斥,不加 = 默认 TPOT 表):**

```bash
python -m simpler_setup.tools.strace_timing /tmp/strace.log                  # ① 默认:TPOT 表(按 callable 分桶,每阶段均值)
python -m simpler_setup.tools.strace_timing /tmp/strace.log --tree           # ② 树视图:单次调用嵌套,orch/sched 合成 Effective
python -m simpler_setup.tools.strace_timing /tmp/strace.log --rounds-table   # ③ 逐轮表:Host/Device/Effective/Orch/Sched
python -m simpler_setup.tools.strace_timing /tmp/strace.log --trace-out x.json  # ④ 加导出 Perfetto JSON(拖进 ui.perfetto.dev)
```

| 想看什么 | 用哪个 |
| --- | --- |
| 某个 callable 各阶段平均耗时 | 默认(不加 flag) |
| 一次调用的完整调用树 / 各 prep 阶段 | `--tree` |
| 多轮冷热对比、给 benchmark 用 | `--rounds-table` |
| 时间线可视化、多进程 lane | `--trace-out x.json` |

`--rounds-table` 输出示例(vector_example, a2a3sim, 3 轮 —— Round 0 的 Host 大头是 prebuilt arena 冷启动上传):

```text
  Round      Host (us)   Device (us)  Effective (us)     Orch (us)    Sched (us)
  ------------------------------------------------------------------------------
  0            19613.8        1903.0         975.2          26.9         972.7
  1             2483.3        1437.0         856.0          13.1         852.8
  2             2299.3        1411.1         871.1          16.8         866.2
```

列义:**Host** = host 墙钟(含 Python/bind);**Device** = 整个片上 AICPU 墙钟;**Effective** =
`max(orch_end,sched_end) − min(orch_start,sched_start)`,orch∪sched 真正干活的并集窗口;**Orch/Sched** = 两者并发的各自窗口。

**采集侧开关(改"采什么",非"怎么看"):** `SIMPLER_DEVICE_PROFILING=0` 抑制 `clk=dev` 设备子阶段(host span
保持开启,两者默认均开);编译期 `SIMPLER_PROFILING=0` 则把整个 STRACE 编译掉(生产 inference build)。

### 4. `l0_swimlane` 核内 AICore 流水线剖析器 — [#1213](https://github.com/hw-native-sys/simpler/pull/1213)

**Why：** 现有剖析器止步于 L2 任务块——没有办法看清单个 AICore 任务*内部*的流水线（为何某个 kernel 或 mix 慢），除非手写一份带正确
shape 与 scalar 的 replay 工作区。

**How：** 一个 dump 驱动的工具从 JSON args dump（#1123 的位置化模型）重建单个任务真实的 `args[]`，并生成一份合并的
`msprof op simulator` replay——整个 mix（AIC + AIV0 + AIV1）作为一个 op 运行，零手写 shape。

```bash
python -m simpler_setup.tools.l0_swimlane --test <test_file> \
    --func-id 0,1,2 --platform a2a3sim
```

`--set-arg` 可在不扭曲每次迭代流水线的前提下缩小一个 scalar/控制 tensor 的循环计数；`--spmd-block-num`、
`--case`、`--debug-line` 覆盖其余人工决策。参见 `.claude/skills/l0-swimlane/`。

### 5. Scheduler no-progress 超时子分类 — [#1182](https://github.com/hw-native-sys/simpler/pull/1182)

**Why：** `PTO2_ERROR_SCHEDULER_TIMEOUT`（code 100）是 AICPU no-progress 看门狗为**每一种**不同的设备停滞都会锁存的
兜底码——AICore 挂死、依赖死锁、就绪任务从未被分发、orchestrator 饥饿。host 无法区分它们；排障只能手读设备日志。

**How：** 现在在超时时从 scheduler 已持有的状态对停滞进行分类，并让一个子原因与 code 100 并行携带（顶层码**仍是 100**——向后兼容）。
发生 code-100 故障时，host 会打印子分类 + 定位信息，使该行可自诊断。

```text
S1 running-stalled     — a task is on a core but never completes  (AICore hang / over-long kernel)
S3 ready-but-all-idle  — a ready task exists, cores idle, nothing dispatched (dispatch/sync-start gate)
S4 dependency-deadlock — only WAIT tasks remain, fanin never resolves (dep-graph wiring / cycle)
S5 orch-starvation     — submitted tasks done, orchestrator not done, scheduler idle
```

同时补齐了原本 15 个设备错误码中只有 1 个能到达 host 路径的覆盖缺口；`tests/st/runtime_fatal_codes/` 现在端到端驱动每个可达码。

### 6. L3↔L2 运行中编排通信 — [#1015](https://github.com/hw-native-sys/simpler/pull/1015)

**Why：** task mailbox 是 L3-host ↔ L2-AICPU 之间唯一的通道，且仅用于 bootstrap——在一个 L2 编排任务*仍在运行时*，host
没有办法向它流式传输 payload 或同步信号。

**How：** 一条新的共享内存控制路径让 L3 可以对一个运行中的 L2 任务发起 `payload_write` / `payload_read` /
`notify` / `test` / `wait`。信号计数器通过 `test` 暴露非阻塞快照语义（不匹配是正常的轮询结果，而非超时或让 region 中毒的错误）。

```python
region = orch.create_l3_l2_region(...)
region.payload_write(input_offset, host_input)
counter.notify(value, NotifyOp.Set)
if not counter.test(seq, WaitCmp.GE):          # non-blocking snapshot
    counter.wait(seq, WaitCmp.GE, timeout=timeout_s)
```

参见 `examples/a2a3/tensormap_and_ringbuffer/l3_l2_orch_comm_stream/`。支持 a2a3 onboard + sim
（a2a3sim/a5sim）；**a5 onboard 尚未启用**（会返回明确的 unsupported 路径）。

---

## 三、用户可见的缺陷修复

| PR | 修复说明 |
| ----------- | -------------------------------------------------------------- |
| [#1258](https://github.com/hw-native-sys/simpler/pull/1258) | L3 根就绪任务最多要等 1 ms 才分发到其 L2 子任务；L3→L2 中位间隔从 1.63 ms 降到 0.60 ms（qwen3-14B decode） |
| [#1192](https://github.com/hw-native-sys/simpler/pull/1192) | 放大的 `ring_task_window` 即便 ring 仍有空间也会触发假的 `SCOPE_TASKS_OVERFLOW`（code 10）——多出的窗口容量默默失效 |
| [#1191](https://github.com/hw-native-sys/simpler/pull/1191) | `get/set_tensor_data` 的等待截止在 a2a3 上约为 300 s（而非预期的 15 s），因为原始 cycle 计数忽略了 50 MHz 与 1 GHz 的计数器频率差；现两个 arch 都在 15 s 回收 |
| [#1175](https://github.com/hw-native-sys/simpler/pull/1175) | 长时负载因保守的默认超时被过早回收；已抬高本地/onboard 默认值（CI 保留较紧的值以便快速失败） |
| [#1167](https://github.com/hw-native-sys/simpler/pull/1167) | task-allocator 死锁报告打印了误导性的 heap 游标、遗漏 ring id，并在需要字节大小时建议 `PTO2_RING_HEAP=<pow2>`；现改为显示 ring id + 真实 used/available 以及 `PTO2_RING_HEAP=<bytes>` |
| [#1204](https://github.com/hw-native-sys/simpler/pull/1204) | SPMD swimlane 轨迹画出 N×N 交叉的依赖箭头；已折叠为逐核锚点行并标注 fan 度 |
| [#1162](https://github.com/hw-native-sys/simpler/pull/1162) | profiling collector 在压力下丢弃缓冲；分片 drain/refill 使 `paged_attention` 的 PERF 丢弃减少约 91%（约 32,969 → 约 3,000） |
| [#1169](https://github.com/hw-native-sys/simpler/pull/1169) | a5 profiling collector 的 init 失败可能在回退时二次释放/使用已释放的设备缓冲（成员在 rollback guard 之外过早发布） |
| [#1230](https://github.com/hw-native-sys/simpler/pull/1230)、[#1222](https://github.com/hw-native-sys/simpler/pull/1222) | 已关闭的 `Worker` 仍固定住 nanobind 实例（`_ChipWorker` + 已注册的 callable），使得被保留的 traceback 在解释器退出时触发嘈杂的 `nanobind: leaked ...` 转储 |
