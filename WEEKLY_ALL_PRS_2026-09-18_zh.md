# simpler —— 全部合入 PR（2026-09-18 ~ 2026-10-08）

窗口内合入的所有 PR 完整清单（内部与面向用户）。
User-visible ✓ = 同时收录在精选的 `WEEKLY_CHANGES_2026-09-18.md` 中。
Size = `+added/-deleted, N files`。

## 总览

| PR# | Title | Category | User-visible |
| --- | ----- | -------- | :----------: |
| [#2282](https://github.com/hw-native-sys/simpler/pull/2282) | fix: Select tensor wait timeout by platform variant | Python 与 Tensor API | ✓ |
| [#2454](https://github.com/hw-native-sys/simpler/pull/2454) | Add: separate tensor transfer requests from storage location | Python 与 Tensor API | ✓ |
| [#2479](https://github.com/hw-native-sys/simpler/pull/2479) | Add: construct Tensor views directly from Buffer objects | Python 与 Tensor API | ✓ |
| [#2480](https://github.com/hw-native-sys/simpler/pull/2480) | Fix: align Tensor construction with the public parameter API | Python 与 Tensor API | ✓ |
| [#2486](https://github.com/hw-native-sys/simpler/pull/2486) | Add: accept shared Tensor arguments in ChipWorker.run | Python 与 Tensor API | ✓ |
| [#2501](https://github.com/hw-native-sys/simpler/pull/2501) | Add: explicit host tensor consumption for HBG orchestration | Python 与 Tensor API | ✓ |
| [#2502](https://github.com/hw-native-sys/simpler/pull/2502) | Fix: let a boundary scalar's declaration decide what a body may do | Python 与 Tensor API | ✓ |
| [#2295](https://github.com/hw-native-sys/simpler/pull/2295) | Separate a run's input staging, result copy-back and binding release | 运行准入与缓冲区 | — |
| [#2298](https://github.com/hw-native-sys/simpler/pull/2298) | Add: publish a terminal status per run beside the retained sync | 运行准入与缓冲区 | — |
| [#2303](https://github.com/hw-native-sys/simpler/pull/2303) | Add: own the device fault-notification callback for the whole process | 运行准入与缓冲区 | — |
| [#2330](https://github.com/hw-native-sys/simpler/pull/2330) | Prove a completed run's result outlives its successor | 运行准入与缓冲区 | — |
| [#2354](https://github.com/hw-native-sys/simpler/pull/2354) | Record the device fault channel's evidence per device generation | 运行准入与缓冲区 | — |
| [#2367](https://github.com/hw-native-sys/simpler/pull/2367) | Fix: require published run descriptors before kernel submission | 运行准入与缓冲区 | — |
| [#2374](https://github.com/hw-native-sys/simpler/pull/2374) | Refuse admission after a matched device-fault notice | 运行准入与缓冲区 | ✓ |
| [#2379](https://github.com/hw-native-sys/simpler/pull/2379) | Publish a terminal record from a5's legacy host_build_graph path | 运行准入与缓冲区 | — |
| [#2391](https://github.com/hw-native-sys/simpler/pull/2391) | Decide the shadow run outcome with the shared rule | 运行准入与缓冲区 | — |
| [#2404](https://github.com/hw-native-sys/simpler/pull/2404) | Separate logical run admission from the native pipeline-slot lease | 运行准入与缓冲区 | — |
| [#2411](https://github.com/hw-native-sys/simpler/pull/2411) | Decide a program run's normal success from its own completion evidence | 运行准入与缓冲区 | — |
| [#2413](https://github.com/hw-native-sys/simpler/pull/2413) | Report what a chip child's device teardown actually did | 运行准入与缓冲区 | ✓ |
| [#2416](https://github.com/hw-native-sys/simpler/pull/2416) | Preserve an arena bank's regions when a replacement allocation fails | 运行准入与缓冲区 | ✓ |
| [#2440](https://github.com/hw-native-sys/simpler/pull/2440) | Add: one owner for a device context's four workspace regions | 运行准入与缓冲区 | — |
| [#2446](https://github.com/hw-native-sys/simpler/pull/2446) | Let a run consume a predecessor's device result without a host round trip | 运行准入与缓冲区 | ✓ |
| [#2452](https://github.com/hw-native-sys/simpler/pull/2452) | Own the four workspace regions by default, with the budget optional | 运行准入与缓冲区 | — |
| [#2464](https://github.com/hw-native-sys/simpler/pull/2464) | Add: own the four workspace regions in a local L3's chip children | 运行准入与缓冲区 | — |
| [#2466](https://github.com/hw-native-sys/simpler/pull/2466) | Let a third run hold device resources while the device stays serial | 运行准入与缓冲区 | ✓ |
| [#2467](https://github.com/hw-native-sys/simpler/pull/2467) | Fix: validate and retain device buffers at direct L2 submission | 运行准入与缓冲区 | ✓ |
| [#2473](https://github.com/hw-native-sys/simpler/pull/2473) | Add: manage the four workspace regions on every onboard program context | 运行准入与缓冲区 | — |
| [#2478](https://github.com/hw-native-sys/simpler/pull/2478) | Fix: retain known caller buffers when span coverage is incomplete | 运行准入与缓冲区 | ✓ |
| [#2482](https://github.com/hw-native-sys/simpler/pull/2482) | Add: attach registered device Buffer sources at L2 submission | 运行准入与缓冲区 | ✓ |
| [#2489](https://github.com/hw-native-sys/simpler/pull/2489) | Fix: reject unsupported HOST layouts before program binding | 运行准入与缓冲区 | ✓ |
| [#2266](https://github.com/hw-native-sys/simpler/pull/2266) | Update: reduce A5 HBG scheduler hot-path traffic | 调度与性能 | — |
| [#2314](https://github.com/hw-native-sys/simpler/pull/2314) | Add: cover parent-run FIFO dispatch boundaries | 调度与性能 | — |
| [#2315](https://github.com/hw-native-sys/simpler/pull/2315) | Name host_build_graph's device Runtime image as an explicit descriptor | 调度与性能 | — |
| [#2342](https://github.com/hw-native-sys/simpler/pull/2342) | Separate host_build_graph's run-image preparation from its publication | 调度与性能 | — |
| [#2352](https://github.com/hw-native-sys/simpler/pull/2352) | Add: pin the AICore buffer hand-off to its gating ACK | 调度与性能 | — |
| [#2353](https://github.com/hw-native-sys/simpler/pull/2353) | Refactor: publish all HBG run metadata through one pending record | 调度与性能 | — |
| [#2356](https://github.com/hw-native-sys/simpler/pull/2356) | Fix: join HBG recorder jobs before releasing a build's state | 调度与性能 | — |
| [#2358](https://github.com/hw-native-sys/simpler/pull/2358) | Refactor: snapshot run descriptors before synchronous publication | 调度与性能 | — |
| [#2370](https://github.com/hw-native-sys/simpler/pull/2370) | Stop uploading the device-initialized teardown gates | 调度与性能 | — |
| [#2299](https://github.com/hw-native-sys/simpler/pull/2299) | Refactor: rename in-graph tasks to sub-tasks and reshape their ids | 调度与性能 | — |
| [#2372](https://github.com/hw-native-sys/simpler/pull/2372) | Add: cover HBG publication across scheduler mode changes | 调度与性能 | — |
| [#2378](https://github.com/hw-native-sys/simpler/pull/2378) | Separate the A5 scheduler bootstrap inputs from handshake state | 调度与性能 | — |
| [#2383](https://github.com/hw-native-sys/simpler/pull/2383) | Order the AICPU's handshake-report payload loads behind the marker | 调度与性能 | — |
| [#2385](https://github.com/hw-native-sys/simpler/pull/2385) | Skip the handshake dump's device read when DEBUG is off | 调度与性能 | — |
| [#2396](https://github.com/hw-native-sys/simpler/pull/2396) | Bind each AICore handshake report to the run that asked for it | 调度与性能 | — |
| [#2399](https://github.com/hw-native-sys/simpler/pull/2399) | Fix: scope HBG bind recorder waits to owning runtime | 调度与性能 | — |
| [#2398](https://github.com/hw-native-sys/simpler/pull/2398) | Refactor: localize A5 HBG scheduler state and configuration | 调度与性能 | — |
| [#2405](https://github.com/hw-native-sys/simpler/pull/2405) | Move the handshake region out of the per-run descriptor upload | 调度与性能 | — |
| [#2406](https://github.com/hw-native-sys/simpler/pull/2406) | Add: codify HBG host input readiness | 调度与性能 | — |
| [#2417](https://github.com/hw-native-sys/simpler/pull/2417) | Build a callable's function tables once, at registration | 调度与性能 | — |
| [#2419](https://github.com/hw-native-sys/simpler/pull/2419) | Let one run's device work be enqueued behind another's | 调度与性能 | ✓ |
| [#2426](https://github.com/hw-native-sys/simpler/pull/2426) | Fix: accept same-tick early-enqueue boundary evidence | 调度与性能 | — |
| [#2284](https://github.com/hw-native-sys/simpler/pull/2284) | Fix: release a Graph shell's roots on the completion path | 调度与性能 | ✓ |
| [#2420](https://github.com/hw-native-sys/simpler/pull/2420) | Add: move A5 HBG handoffs to SSBUF with compact local state | 调度与性能 | — |
| [#2430](https://github.com/hw-native-sys/simpler/pull/2430) | Refactor: retire the unused host_build_graph graph_ready_queue | 调度与性能 | — |
| [#2431](https://github.com/hw-native-sys/simpler/pull/2431) | Update: reduce A5 HBG scheduling and local profiling overhead | 调度与性能 | — |
| [#2432](https://github.com/hw-native-sys/simpler/pull/2432) | Carry a run's entry arguments into the AICPU launch arguments | 调度与性能 | — |
| [#2438](https://github.com/hw-native-sys/simpler/pull/2438) | Skip republishing an execution prefix the device block already holds | 调度与性能 | — |
| [#2443](https://github.com/hw-native-sys/simpler/pull/2443) | Keep one a5 HBG scheduler-state pair per pipeline slot | 调度与性能 | — |
| [#2449](https://github.com/hw-native-sys/simpler/pull/2449) | Fix: stage all eligible prepared successor workers | 调度与性能 | ✓ |
| [#2472](https://github.com/hw-native-sys/simpler/pull/2472) | Add: schedule A5 HBG Mix tasks through SSBUF | 调度与性能 | — |
| [#2481](https://github.com/hw-native-sys/simpler/pull/2481) | Let a5 accept a successor's submission while its predecessor executes | 调度与性能 | ✓ |
| [#2487](https://github.com/hw-native-sys/simpler/pull/2487) | Add: carry a run's Graph Definition in the AICPU launch arguments | 调度与性能 | — |
| [#2491](https://github.com/hw-native-sys/simpler/pull/2491) | Let a5 tensormap_and_ringbuffer accept a successor's submission early | 调度与性能 | ✓ |
| [#2293](https://github.com/hw-native-sys/simpler/pull/2293) | Add: attribute diagnostic records to the run that produced them | DFX 与工具 | — |
| [#2307](https://github.com/hw-native-sys/simpler/pull/2307) | Support: time the runner's prepare_execution as its own host span | DFX 与工具 | ✓ |
| [#2313](https://github.com/hw-native-sys/simpler/pull/2313) | Fix: keep a swimlane buffer the host never received, and mark its real count | DFX 与工具 | ✓ |
| [#2317](https://github.com/hw-native-sys/simpler/pull/2317) | Support: add a standalone AICore FIN-ordering test tool | DFX 与工具 | ✓ |
| [#2321](https://github.com/hw-native-sys/simpler/pull/2321) | Add: attribute dep_gen records to their run, and keep buffers it cannot publish | DFX 与工具 | — |
| [#2325](https://github.com/hw-native-sys/simpler/pull/2325) | Add: attribute args_dump records to their run, and keep buffers it cannot publish | DFX 与工具 | — |
| [#2328](https://github.com/hw-native-sys/simpler/pull/2328) | Add: attribute PMU rows to their run, and keep buffers it cannot publish | DFX 与工具 | — |
| [#2336](https://github.com/hw-native-sys/simpler/pull/2336) | Support: report why a benchmark run failed instead of only its exit status | DFX 与工具 | ✓ |
| [#2338](https://github.com/hw-native-sys/simpler/pull/2338) | Fix: stop the args-dump writer thread under the mutex its waiter uses | DFX 与工具 | ✓ |
| [#2326](https://github.com/hw-native-sys/simpler/pull/2326) | Fix: bind DFX memory context before publishing run configuration | DFX 与工具 | ✓ |
| [#2341](https://github.com/hw-native-sys/simpler/pull/2341) | Fix: place scheduler streams by their own id, not their arrival order | DFX 与工具 | ✓ |
| [#2343](https://github.com/hw-native-sys/simpler/pull/2343) | Refactor: track the AICore record count instead of deriving it from capacity | DFX 与工具 | — |
| [#2345](https://github.com/hw-native-sys/simpler/pull/2345) | Fix: make aicore-notification-perf build and measure again | DFX 与工具 | ✓ |
| [#2346](https://github.com/hw-native-sys/simpler/pull/2346) | Fix: name a DFX publication the device rejected instead of discarding it | DFX 与工具 | ✓ |
| [#2347](https://github.com/hw-native-sys/simpler/pull/2347) | Support: name the simulated AICore and AICPU threads | DFX 与工具 | ✓ |
| [#2349](https://github.com/hw-native-sys/simpler/pull/2349) | Fix: drop only the task whose Scheduler trace is incomplete, not the run | DFX 与工具 | ✓ |
| [#2351](https://github.com/hw-native-sys/simpler/pull/2351) | Support: report a golden mismatch as a census, not one number | DFX 与工具 | ✓ |
| [#2355](https://github.com/hw-native-sys/simpler/pull/2355) | Add: carry run identity through the swimlane export, join and trace | DFX 与工具 | ✓ |
| [#2365](https://github.com/hw-native-sys/simpler/pull/2365) | Fix: deliver a DFX ready buffer before acknowledging its device slot | DFX 与工具 | ✓ |
| [#2366](https://github.com/hw-native-sys/simpler/pull/2366) | Emit a scheduler stall's post-mortem above the default device log level | DFX 与工具 | ✓ |
| [#2377](https://github.com/hw-native-sys/simpler/pull/2377) | Retain each run's final swimlane record accounting past its successor | DFX 与工具 | ✓ |
| [#2381](https://github.com/hw-native-sys/simpler/pull/2381) | Check a run's retained swimlane snapshot against its live counters | DFX 与工具 | — |
| [#2386](https://github.com/hw-native-sys/simpler/pull/2386) | Fix: build the device orch-phase pool for a run that raises the level | DFX 与工具 | ✓ |
| [#2392](https://github.com/hw-native-sys/simpler/pull/2392) | Give the AICore pool its own host-side record accounting | DFX 与工具 | — |
| [#2400](https://github.com/hw-native-sys/simpler/pull/2400) | Give a completed run's swimlane export data its own owner | DFX 与工具 | — |
| [#2244](https://github.com/hw-native-sys/simpler/pull/2244) | Fix: align HBG host and device swimlane timelines | DFX 与工具 | — |
| [#2410](https://github.com/hw-native-sys/simpler/pull/2410) | Count what each swimlane producer actually handed to the host | DFX 与工具 | ✓ |
| [#2218](https://github.com/hw-native-sys/simpler/pull/2218) | Update: remove host and device clock anchors | DFX 与工具 | ✓ |
| [#2414](https://github.com/hw-native-sys/simpler/pull/2414) | Collect swimlane diagnostics across runs instead of at every run boundary | DFX 与工具 | ✓ |
| [#2423](https://github.com/hw-native-sys/simpler/pull/2423) | Fix: record the device clock domain's semantics in the swimlane schema | DFX 与工具 | — |
| [#2427](https://github.com/hw-native-sys/simpler/pull/2427) | Give a session run's artifact the host phase records that run produced | DFX 与工具 | ✓ |
| [#2435](https://github.com/hw-native-sys/simpler/pull/2435) | Let the swimlane collector retain runs without a separate session | DFX 与工具 | — |
| [#2445](https://github.com/hw-native-sys/simpler/pull/2445) | Add: orchestrator phases for background-collected runs | DFX 与工具 | ✓ |
| [#2451](https://github.com/hw-native-sys/simpler/pull/2451) | Add: background PMU CSV output for retained runs | DFX 与工具 | ✓ |
| [#2448](https://github.com/hw-native-sys/simpler/pull/2448) | Refactor: give each runtime its own DFX vocabulary | DFX 与工具 | — |
| [#2455](https://github.com/hw-native-sys/simpler/pull/2455) | Add: background args-dump payload and manifest output for retained runs | DFX 与工具 | ✓ |
| [#2461](https://github.com/hw-native-sys/simpler/pull/2461) | Fix: count a late buffer for a sealed epoch as late, not unknown | DFX 与工具 | ✓ |
| [#2465](https://github.com/hw-native-sys/simpler/pull/2465) | Add: background scope-stats output for retained runs | DFX 与工具 | ✓ |
| [#2468](https://github.com/hw-native-sys/simpler/pull/2468) | Refactor: make TaskId a type its holders carry, not a word they copy | DFX 与工具 | — |
| [#2483](https://github.com/hw-native-sys/simpler/pull/2483) | Add: background dependency-graph output for retained runs | DFX 与工具 | ✓ |
| [#2490](https://github.com/hw-native-sys/simpler/pull/2490) | Add: background dependency-graph output for host-built graphs | DFX 与工具 | ✓ |
| [#2505](https://github.com/hw-native-sys/simpler/pull/2505) | Add: carry a run's identity with each swimlane buffer hand-off | DFX 与工具 | ✓ |
| [#2297](https://github.com/hw-native-sys/simpler/pull/2297) | Refactor: give AICore its own launch arguments instead of a device KernelArgs copy | 平台与内核 | — |
| [#2309](https://github.com/hw-native-sys/simpler/pull/2309) | Refactor: stop uploading host_build_graph's host-only Runtime tail every run | 平台与内核 | — |
| [#2322](https://github.com/hw-native-sys/simpler/pull/2322) | Fix: separate the FIN-ordering tool's round request from its ACK | 平台与内核 | — |
| [#2324](https://github.com/hw-native-sys/simpler/pull/2324) | Fix: wait for a kernel's output flush before its task reports FIN | 平台与内核 | ✓ |
| [#2359](https://github.com/hw-native-sys/simpler/pull/2359) | Delete host_build_graph's unreferenced orchestration-SO surface | 平台与内核 | — |
| [#2362](https://github.com/hw-native-sys/simpler/pull/2362) | Delete the task-binary-address resolution no runtime can reach | 平台与内核 | — |
| [#2363](https://github.com/hw-native-sys/simpler/pull/2363) | Refactor: retire the unread ready_queue_shards field | 平台与内核 | — |
| [#2373](https://github.com/hw-native-sys/simpler/pull/2373) | Fix: carry the fp16 rounding into the exponent in the PA sim reference | 平台与内核 | ✓ |
| [#2302](https://github.com/hw-native-sys/simpler/pull/2302) | Support: pass CPU-sim target through kernel compilation | 平台与内核 | — |
| [#2323](https://github.com/hw-native-sys/simpler/pull/2323) | Add: expose the device L2 cache offset to incore kernels | 平台与内核 | ✓ |
| [#2157](https://github.com/hw-native-sys/simpler/pull/2157) | feat(a5): add RDMA deferred completion backend for tensormap_and_ringbuffer | 平台与内核 | — |
| [#2401](https://github.com/hw-native-sys/simpler/pull/2401) | Fix: settle the AICore's late error before a5 HBG picks the run's terminal | 平台与内核 | ✓ |
| [#2407](https://github.com/hw-native-sys/simpler/pull/2407) | Fix: complete the AICore's GM writes before it acknowledges exit | 平台与内核 | ✓ |
| [#2441](https://github.com/hw-native-sys/simpler/pull/2441) | Fix: keep phase-pool buffer ownership across repeated runs | 平台与内核 | ✓ |
| [#2198](https://github.com/hw-native-sys/simpler/pull/2198) | Refactor: Region adopts canonical Buffer identity | 平台与内核 | — |
| [#2096](https://github.com/hw-native-sys/simpler/pull/2096) | Add: comm region template and SPSC message queue | 平台与内核 | — |
| [#2507](https://github.com/hw-native-sys/simpler/pull/2507) | Add: prepare borrowed kernel calls through the shared run path | 平台与内核 | — |
| [#2447](https://github.com/hw-native-sys/simpler/pull/2447) | Qualify real Qwen Worker.submit depth one | 示例与工作负载 | ✓ |
| [#2456](https://github.com/hw-native-sys/simpler/pull/2456) | Fix Qwen depth-two fallback reporting and cleanup | 示例与工作负载 | ✓ |
| [#2265](https://github.com/hw-native-sys/simpler/pull/2265) | CI: source CANN environment in A5 jobs | 构建与 CI | — |
| [#2340](https://github.com/hw-native-sys/simpler/pull/2340) | Fix: track the AICore compiles' header dependencies | 构建与 CI | — |
| [#2344](https://github.com/hw-native-sys/simpler/pull/2344) | Fix: report a missing deps.json as the data loss it is | 构建与 CI | — |
| [#2357](https://github.com/hw-native-sys/simpler/pull/2357) | Fix: count a tool that built but failed its smoke as built | 构建与 CI | — |
| [#2380](https://github.com/hw-native-sys/simpler/pull/2380) | CI: bump pinned pto-isa to c0d7148e | 构建与 CI | — |
| [#2394](https://github.com/hw-native-sys/simpler/pull/2394) | Fix: give the write-once host-phase UT a per-process scratch file | 构建与 CI | — |
| [#2403](https://github.com/hw-native-sys/simpler/pull/2403) | CI: tune Daily sim coverage and timeout | 构建与 CI | — |
| [#2418](https://github.com/hw-native-sys/simpler/pull/2418) | Refactor: let the C++ unit test tree's directories say what its CMake used to | 构建与 CI | — |
| [#2421](https://github.com/hw-native-sys/simpler/pull/2421) | Fix: let the C++ unit test tree's root CMakeLists describe the tree it builds | 构建与 CI | — |
| [#2463](https://github.com/hw-native-sys/simpler/pull/2463) | Fix: compile the run-drain test against the current WorkspaceManager ABI | 构建与 CI | — |
| [#2476](https://github.com/hw-native-sys/simpler/pull/2476) | Fix: control the retention test's overlap window instead of fixing its size | 构建与 CI | — |
| [#2484](https://github.com/hw-native-sys/simpler/pull/2484) | Fix: pass run identity on A5 dependency collector error close | 构建与 CI | — |
| [#2485](https://github.com/hw-native-sys/simpler/pull/2485) | CI: partition the a2a3 scene corpus and isolate the SDMA fault case | 构建与 CI | — |
| [#2488](https://github.com/hw-native-sys/simpler/pull/2488) | CI: bump pinned pto-isa to 3eb8e99a | 构建与 CI | — |
| [#2471](https://github.com/hw-native-sys/simpler/pull/2471) | Test clone requests on the early-enqueue path | 构建与 CI | — |
| [#2276](https://github.com/hw-native-sys/simpler/pull/2276) | Update: restructure review-pr output by reader logic | 文档与工作流 | — |
| [#2318](https://github.com/hw-native-sys/simpler/pull/2318) | Docs: state the retained-buffer contract the host actually enforces | 文档与工作流 | — |
| [#2319](https://github.com/hw-native-sys/simpler/pull/2319) | Docs: record the prepare_execution length A/B as inconclusive | 文档与工作流 | — |
| [#2339](https://github.com/hw-native-sys/simpler/pull/2339) | Docs: record what the FIN-ordering dsb costs and why narrowing it was dropped | 文档与工作流 | — |
| [#2348](https://github.com/hw-native-sys/simpler/pull/2348) | Docs: say where the compile toolchain is actually chosen | 文档与工作流 | — |
| [#2360](https://github.com/hw-native-sys/simpler/pull/2360) | Update: clarify the descriptor publication seam's current scope | 文档与工作流 | — |
| [#2368](https://github.com/hw-native-sys/simpler/pull/2368) | Docs: separate what the descriptor's visibility chain proves from what it assumes | 文档与工作流 | — |
| [#2369](https://github.com/hw-native-sys/simpler/pull/2369) | Docs: withdraw the visibility investigation's over-stated conclusions | 文档与工作流 | — |
| [#2371](https://github.com/hw-native-sys/simpler/pull/2371) | Docs: record the host/device coherence premise and separate what it settles | 文档与工作流 | — |
| [#2310](https://github.com/hw-native-sys/simpler/pull/2310) | Update: ground weekly-changelog entries in the tree, not the PR body | 文档与工作流 | — |
| [#2376](https://github.com/hw-native-sys/simpler/pull/2376) | Docs: audit what the end-of-run descriptor clean actually publishes | 文档与工作流 | — |
| [#2382](https://github.com/hw-native-sys/simpler/pull/2382) | Docs: record the AICPU-to-AICore premise for the a2a3 teardown gate | 文档与工作流 | — |
| [#2384](https://github.com/hw-native-sys/simpler/pull/2384) | Fix: handle npu-smi board query compatibility | 文档与工作流 | — |
| [#2474](https://github.com/hw-native-sys/simpler/pull/2474) | Fix: say which release path the direct L2 reservation actually fences | 文档与工作流 | — |
| [#2500](https://github.com/hw-native-sys/simpler/pull/2500) | Fix: state the real retained-collector set on the diagnostics API | 文档与工作流 | — |

共 155 个 PR；其中 58 个用户可见（#2218 #2282 #2284 #2307 #2313 #2317 #2323 #2324 #2326 #2336 #2338 #2341 #2345 #2346 #2347 #2349 #2351 #2355 #2365 #2366 #2373 #2374 #2377 #2386 #2401 #2407 #2410 #2413 #2414 #2416 #2419 #2427 #2441 #2445 #2446 #2447 #2449 #2451 #2454 #2455 #2456 #2461 #2465 #2466 #2467 #2478 #2479 #2480 #2481 #2482 #2483 #2486 #2489 #2490 #2491 #2501 #2502 #2505）。

## Python 与 Tensor API

### [#2282](https://github.com/hw-native-sys/simpler/pull/2282) fix: Select tensor wait timeout by platform variant · `+372/-54, 21f` · ✓

模拟环境的张量等待从 15 秒延长至 30 秒，板上仍为 15 秒；等待时间在编译时按平台确定。

### [#2454](https://github.com/hw-native-sys/simpler/pull/2454) Add: separate tensor transfer requests from storage location · `+599/-57, 27f` · ✓

把传输请求放在每个 TaskArgs 张量条目上。

### [#2479](https://github.com/hw-native-sys/simpler/pull/2479) Add: construct Tensor views directly from Buffer objects · `+118/-29, 5f` · ✓

支持直接从 Buffer 构造 Tensor 视图。

### [#2480](https://github.com/hw-native-sys/simpler/pull/2480) Fix: align Tensor construction with the public parameter API · `+125/-60, 17f` · ✓

让 Tensor 构造参数与公开 API 一致并更新示例。

### [#2486](https://github.com/hw-native-sys/simpler/pull/2486) Add: accept shared Tensor arguments in ChipWorker.run · `+420/-33, 5f` · ✓

ChipWorker.run 可接受共享的 Tensor 参数。

### [#2501](https://github.com/hw-native-sys/simpler/pull/2501) Add: explicit host tensor consumption for HBG orchestration · `+1178/-1795, 76f` · ✓

HBG 编排读取张量须显式传 HOST/NONE 参数；H2D 参数只供 Device 使用。编排不会等待本次 Device 任务，也不会隐式拷回结果。

### [#2502](https://github.com/hw-native-sys/simpler/pull/2502) Fix: let a boundary scalar's declaration decide what a body may do · `+428/-88, 11f` · ✓

按 Graph 边界标量的声明限制 body 可执行的操作。

## 运行准入与缓冲区

### [#2295](https://github.com/hw-native-sys/simpler/pull/2295) Separate a run's input staging, result copy-back and binding release · `+731/-229, 25f`

拆开输入暂存、结果回拷和绑定释放，分别管理各自生命周期。

### [#2298](https://github.com/hw-native-sys/simpler/pull/2298) Add: publish a terminal status per run beside the retained sync · `+1931/-836, 12f`

为每次运行发布独立终态，为后续跨运行排队建立判定依据。

### [#2303](https://github.com/hw-native-sys/simpler/pull/2303) Add: own the device fault-notification callback for the whole process · `+2060/-1, 20f`

由进程统一持有设备故障回调，避免多个运行器相互覆盖。

### [#2330](https://github.com/hw-native-sys/simpler/pull/2330) Prove a completed run's result outlives its successor · `+1630/-0, 22f`

用设备测试确认已完成运行的结果不会被后继运行覆盖。

### [#2354](https://github.com/hw-native-sys/simpler/pull/2354) Record the device fault channel's evidence per device generation · `+1036/-43, 9f`

按设备代次记录驱动故障通知证据。

### [#2367](https://github.com/hw-native-sys/simpler/pull/2367) Fix: require published run descriptors before kernel submission · `+306/-16, 8f`

仅在运行描述符成功发布后才允许提交内核。

### [#2374](https://github.com/hw-native-sys/simpler/pull/2374) Refuse admission after a matched device-fault notice · `+785/-194, 14f` · ✓

匹配设备故障通知后拒绝新运行，直至设备代次重置。

### [#2379](https://github.com/hw-native-sys/simpler/pull/2379) Publish a terminal record from a5's legacy host_build_graph path · `+307/-3, 5f`

让 A5 旧版 HBG 路径也发布逐运行终态。

### [#2391](https://github.com/hw-native-sys/simpler/pull/2391) Decide the shadow run outcome with the shared rule · `+820/-56, 7f`

用共享规则判断影子运行的最终结果。

### [#2404](https://github.com/hw-native-sys/simpler/pull/2404) Separate logical run admission from the native pipeline-slot lease · `+903/-40, 12f`

分离逻辑运行准入与原生 pipeline slot 租约。

### [#2411](https://github.com/hw-native-sys/simpler/pull/2411) Decide a program run's normal success from its own completion evidence · `+706/-76, 10f`

根据本次运行自己的完成证据判断成功。

### [#2413](https://github.com/hw-native-sys/simpler/pull/2413) Report what a chip child's device teardown actually did · `+1725/-21, 19f` · ✓

将芯片子进程的设备 teardown 路径作为只读报告带回父进程。

### [#2416](https://github.com/hw-native-sys/simpler/pull/2416) Preserve an arena bank's regions when a replacement allocation fails · `+1053/-135, 6f` · ✓

替代分配失败时保留旧的 arena 区域。

### [#2440](https://github.com/hw-native-sys/simpler/pull/2440) Add: one owner for a device context's four workspace regions · `+3366/-49, 31f`

统一管理设备上下文的四类 workspace 区域。

### [#2446](https://github.com/hw-native-sys/simpler/pull/2446) Let a run consume a predecessor's device result without a host round trip · `+3097/-36, 31f` · ✓

允许后继运行直接消费前序运行的设备结果。

### [#2452](https://github.com/hw-native-sys/simpler/pull/2452) Own the four workspace regions by default, with the budget optional · `+1281/-158, 16f`

默认管理四类 workspace 区域，字节预算仍可选。

### [#2464](https://github.com/hw-native-sys/simpler/pull/2464) Add: own the four workspace regions in a local L3's chip children · `+330/-31, 8f`

本地 L3 的芯片子节点管理四类 workspace 区域。

### [#2466](https://github.com/hw-native-sys/simpler/pull/2466) Let a third run hold device resources while the device stays serial · `+2080/-142, 30f` · ✓

允许第三个运行占用独立设备资源并排队执行。

### [#2467](https://github.com/hw-native-sys/simpler/pull/2467) Fix: validate and retain device buffers at direct L2 submission · `+244/-16, 4f` · ✓

直接 L2 提交时校验并保留设备缓冲区。

### [#2473](https://github.com/hw-native-sys/simpler/pull/2473) Add: manage the four workspace regions on every onboard program context · `+1262/-330, 23f`

所有 onboard program 上下文都管理四类 workspace 区域。

### [#2478](https://github.com/hw-native-sys/simpler/pull/2478) Fix: retain known caller buffers when span coverage is incomplete · `+141/-45, 6f` · ✓

设备跨度覆盖不完整时仍保留已知调用方缓冲区。

### [#2482](https://github.com/hw-native-sys/simpler/pull/2482) Add: attach registered device Buffer sources at L2 submission · `+647/-10, 6f` · ✓

直接 L2 提交可绑定已登记的设备 Buffer 来源。

### [#2489](https://github.com/hw-native-sys/simpler/pull/2489) Fix: reject unsupported HOST layouts before program binding · `+128/-6, 5f` · ✓

绑定前拒绝不支持的 HOST 张量布局。

## 调度与性能

### [#2266](https://github.com/hw-native-sys/simpler/pull/2266) Update: reduce A5 HBG scheduler hot-path traffic · `+804/-513, 11f`

减少 A5 HBG 调度热路径上的重复状态和访存。

### [#2314](https://github.com/hw-native-sys/simpler/pull/2314) Add: cover parent-run FIFO dispatch boundaries · `+109/-0, 4f`

补充父运行 FIFO 派发边界的测试覆盖。

### [#2315](https://github.com/hw-native-sys/simpler/pull/2315) Name host_build_graph's device Runtime image as an explicit descriptor · `+241/-132, 17f`

将 HBG 的设备 Runtime 镜像表示为显式描述符。

### [#2342](https://github.com/hw-native-sys/simpler/pull/2342) Separate host_build_graph's run-image preparation from its publication · `+674/-67, 16f`

分离 HBG 运行镜像的准备与发布步骤。

### [#2352](https://github.com/hw-native-sys/simpler/pull/2352) Add: pin the AICore buffer hand-off to its gating ACK · `+90/-0, 1f`

将 AICore 缓冲区交接固定在确认信号之后。

### [#2353](https://github.com/hw-native-sys/simpler/pull/2353) Refactor: publish all HBG run metadata through one pending record · `+468/-230, 12f`

通过一份待发布记录承载 HBG 运行元数据。

### [#2356](https://github.com/hw-native-sys/simpler/pull/2356) Fix: join HBG recorder jobs before releasing a build's state · `+481/-18, 6f`

释放 Graph 构建状态前等待所属记录任务结束。

### [#2358](https://github.com/hw-native-sys/simpler/pull/2358) Refactor: snapshot run descriptors before synchronous publication · `+401/-29, 13f`

同步发布前为运行描述符创建快照。

### [#2370](https://github.com/hw-native-sys/simpler/pull/2370) Stop uploading the device-initialized teardown gates · `+392/-97, 17f`

停止重复上传由设备初始化的 teardown 门控字段。

### [#2299](https://github.com/hw-native-sys/simpler/pull/2299) Refactor: rename in-graph tasks to sub-tasks and reshape their ids · `+1959/-929, 80f`

将 Graph 内任务改称子任务并调整 ID 编码。

### [#2372](https://github.com/hw-native-sys/simpler/pull/2372) Add: cover HBG publication across scheduler mode changes · `+164/-0, 1f`

增加调度模式变化时 HBG 发布行为的测试。

### [#2378](https://github.com/hw-native-sys/simpler/pull/2378) Separate the A5 scheduler bootstrap inputs from handshake state · `+332/-24, 8f`

分离 A5 调度器启动输入与握手状态。

### [#2383](https://github.com/hw-native-sys/simpler/pull/2383) Order the AICPU's handshake-report payload loads behind the marker · `+31/-0, 5f`

读取握手报告标记后按顺序读取其载荷。

### [#2385](https://github.com/hw-native-sys/simpler/pull/2385) Skip the handshake dump's device read when DEBUG is off · `+24/-6, 4f`

关闭 DEBUG 时跳过握手结果的设备读取。

### [#2396](https://github.com/hw-native-sys/simpler/pull/2396) Bind each AICore handshake report to the run that asked for it · `+780/-36, 32f`

把 AICore 握手报告绑定到发起该报告的运行。

### [#2399](https://github.com/hw-native-sys/simpler/pull/2399) Fix: scope HBG bind recorder waits to owning runtime · `+179/-18, 6f`

让 HBG bind 只等待所属 Runtime 的记录任务。

### [#2398](https://github.com/hw-native-sys/simpler/pull/2398) Refactor: localize A5 HBG scheduler state and configuration · `+1374/-1240, 13f`

把 A5 HBG 调度状态和配置限制在本地。

### [#2405](https://github.com/hw-native-sys/simpler/pull/2405) Move the handshake region out of the per-run descriptor upload · `+812/-194, 25f`

把握手区移出每次运行上传的描述符。

### [#2406](https://github.com/hw-native-sys/simpler/pull/2406) Add: codify HBG host input readiness · `+260/-40, 8f`

明确 HBG 主机输入何时可供编排读取。

### [#2417](https://github.com/hw-native-sys/simpler/pull/2417) Build a callable's function tables once, at registration · `+1624/-327, 47f`

在 callable 注册时建立函数表，避免每次运行重建。

### [#2419](https://github.com/hw-native-sys/simpler/pull/2419) Let one run's device work be enqueued behind another's · `+4826/-176, 44f` · ✓

允许后继运行提前进入设备提交队列，同时维持串行执行。

### [#2426](https://github.com/hw-native-sys/simpler/pull/2426) Fix: accept same-tick early-enqueue boundary evidence · `+34/-23, 1f`

接受同一时钟 tick 下仍正确排序的早入队边界证据。

### [#2284](https://github.com/hw-native-sys/simpler/pull/2284) Fix: release a Graph shell's roots on the completion path · `+561/-95, 11f` · ✓

Graph 的根任务在完成路径释放，避免同步启动场景卡住。

### [#2420](https://github.com/hw-native-sys/simpler/pull/2420) Add: move A5 HBG handoffs to SSBUF with compact local state · `+851/-498, 23f`

使用 SSBUF 和精简本地状态进行 A5 HBG 交接。

### [#2430](https://github.com/hw-native-sys/simpler/pull/2430) Refactor: retire the unused host_build_graph graph_ready_queue · `+30/-58, 11f`

删除 HBG 已无读写者的 graph_ready_queue。

### [#2431](https://github.com/hw-native-sys/simpler/pull/2431) Update: reduce A5 HBG scheduling and local profiling overhead · `+829/-361, 21f`

减少 A5 HBG 调度及本地 profiling 开销。

### [#2432](https://github.com/hw-native-sys/simpler/pull/2432) Carry a run's entry arguments into the AICPU launch arguments · `+2148/-136, 32f`

通过内核启动参数传递 TMR 本次调用参数。

### [#2438](https://github.com/hw-native-sys/simpler/pull/2438) Skip republishing an execution prefix the device block already holds · `+285/-13, 6f`

设备已有执行前缀时跳过重复发布。

### [#2443](https://github.com/hw-native-sys/simpler/pull/2443) Keep one a5 HBG scheduler-state pair per pipeline slot · `+1098/-40, 13f`

按 pipeline slot 复用 A5 HBG 调度状态。

### [#2449](https://github.com/hw-native-sys/simpler/pull/2449) Fix: stage all eligible prepared successor workers · `+392/-56, 6f` · ✓

调度器现在会暂存所有符合条件的后继 worker。

### [#2472](https://github.com/hw-native-sys/simpler/pull/2472) Add: schedule A5 HBG Mix tasks through SSBUF · `+1704/-234, 24f`

通过 SSBUF 调度 A5 HBG Mix 任务。

### [#2481](https://github.com/hw-native-sys/simpler/pull/2481) Let a5 accept a successor's submission while its predecessor executes · `+2393/-162, 23f` · ✓

A5 HBG 允许前序运行执行时提交后继运行。

### [#2487](https://github.com/hw-native-sys/simpler/pull/2487) Add: carry a run's Graph Definition in the AICPU launch arguments · `+1651/-516, 58f`

将运行的 Graph Definition 随 AICPU 启动参数传递。

### [#2491](https://github.com/hw-native-sys/simpler/pull/2491) Let a5 tensormap_and_ringbuffer accept a successor's submission early · `+1810/-67, 12f` · ✓

A5 TMR 允许前序运行执行时提前提交后继运行。

## DFX 与工具

### [#2293](https://github.com/hw-native-sys/simpler/pull/2293) Add: attribute diagnostic records to the run that produced them · `+678/-69, 20f`

为诊断记录保留产生它们的运行身份，支持跨运行采集。

### [#2307](https://github.com/hw-native-sys/simpler/pull/2307) Support: time the runner's prepare_execution as its own host span · `+48/-13, 5f` · ✓

在主机时间线中单独记录 prepare_execution 阶段。

### [#2313](https://github.com/hw-native-sys/simpler/pull/2313) Fix: keep a swimlane buffer the host never received, and mark its real count · `+537/-51, 2f` · ✓

保留未成功交给主机的 swimlane 缓冲区并修正计数。

### [#2317](https://github.com/hw-native-sys/simpler/pull/2317) Support: add a standalone AICore FIN-ordering test tool · `+1795/-0, 8f` · ✓

新增独立工具，验证 AICore FIN 通知之后的数据可见性。

### [#2321](https://github.com/hw-native-sys/simpler/pull/2321) Add: attribute dep_gen records to their run, and keep buffers it cannot publish · `+610/-45, 12f`

为 dep_gen 记录增加运行身份并保留发布失败的缓冲区。

### [#2325](https://github.com/hw-native-sys/simpler/pull/2325) Add: attribute args_dump records to their run, and keep buffers it cannot publish · `+424/-9, 6f`

为 args_dump 记录增加运行身份并保留发布失败的缓冲区。

### [#2328](https://github.com/hw-native-sys/simpler/pull/2328) Add: attribute PMU rows to their run, and keep buffers it cannot publish · `+614/-31, 10f`

为 PMU 行增加运行身份并保留发布失败的缓冲区。

### [#2336](https://github.com/hw-native-sys/simpler/pull/2336) Support: report why a benchmark run failed instead of only its exit status · `+17/-1, 1f` · ✓

基准测试失败时显示命令和捕获的错误输出。

### [#2338](https://github.com/hw-native-sys/simpler/pull/2338) Fix: stop the args-dump writer thread under the mutex its waiter uses · `+89/-7, 3f` · ✓

修复 args-dump 写入线程停止时可能卡住的问题。

### [#2326](https://github.com/hw-native-sys/simpler/pull/2326) Fix: bind DFX memory context before publishing run configuration · `+191/-58, 5f` · ✓

在发布运行配置前绑定正确的 DFX 内存上下文。

### [#2341](https://github.com/hw-native-sys/simpler/pull/2341) Fix: place scheduler streams by their own id, not their arrival order · `+217/-3, 5f` · ✓

按真实线程 ID 放置调度器流，修正报告归属。

### [#2343](https://github.com/hw-native-sys/simpler/pull/2343) Refactor: track the AICore record count instead of deriving it from capacity · `+294/-33, 4f`

直接记录 AICore 条目数量，避免按容量推算错误。

### [#2345](https://github.com/hw-native-sys/simpler/pull/2345) Fix: make aicore-notification-perf build and measure again · `+983/-167, 26f` · ✓

修复 aicore-notification-perf 的构建和 COND 测量。

### [#2346](https://github.com/hw-native-sys/simpler/pull/2346) Fix: name a DFX publication the device rejected instead of discarding it · `+155/-27, 9f` · ✓

指出设备拒绝的 DFX 配置字段和对应采集器。

### [#2347](https://github.com/hw-native-sys/simpler/pull/2347) Support: name the simulated AICore and AICPU threads · `+79/-46, 4f` · ✓

为模拟 AICore、AICPU 线程赋予可辨识的名称。

### [#2349](https://github.com/hw-native-sys/simpler/pull/2349) Fix: drop only the task whose Scheduler trace is incomplete, not the run · `+32/-12, 1f` · ✓

单个调度器 trace 不完整时仍保留其他任务的时间数据。

### [#2351](https://github.com/hw-native-sys/simpler/pull/2351) Support: report a golden mismatch as a census, not one number · `+186/-2, 2f` · ✓

黄金值比对失败时报告元素数量和最差坐标。

### [#2355](https://github.com/hw-native-sys/simpler/pull/2355) Add: carry run identity through the swimlane export, join and trace · `+1716/-269, 17f` · ✓

将运行身份贯穿 swimlane 导出、合并和 trace。

### [#2365](https://github.com/hw-native-sys/simpler/pull/2365) Fix: deliver a DFX ready buffer before acknowledging its device slot · `+492/-51, 10f` · ✓

设备槽确认之前先把 DFX 缓冲区交给主机。

### [#2366](https://github.com/hw-native-sys/simpler/pull/2366) Emit a scheduler stall's post-mortem above the default device log level · `+356/-47, 21f` · ✓

在默认设备日志级别输出调度器停滞的详细现场。

### [#2377](https://github.com/hw-native-sys/simpler/pull/2377) Retain each run's final swimlane record accounting past its successor · `+957/-13, 21f` · ✓

后继运行开始后仍保留前一运行的 swimlane 计数。

### [#2381](https://github.com/hw-native-sys/simpler/pull/2381) Check a run's retained swimlane snapshot against its live counters · `+957/-16, 7f`

将已保留的 swimlane 快照与实时计数核对。

### [#2386](https://github.com/hw-native-sys/simpler/pull/2386) Fix: build the device orch-phase pool for a run that raises the level · `+164/-4, 3f` · ✓

后续运行提高 swimlane 等级时建立所需的编排阶段池。

### [#2392](https://github.com/hw-native-sys/simpler/pull/2392) Give the AICore pool its own host-side record accounting · `+831/-26, 6f`

为 AICore 记录池补充主机端计数核对。

### [#2400](https://github.com/hw-native-sys/simpler/pull/2400) Give a completed run's swimlane export data its own owner · `+967/-69, 5f`

为已完成运行的 swimlane 导出数据建立独立所有者。

### [#2244](https://github.com/hw-native-sys/simpler/pull/2244) Fix: align HBG host and device swimlane timelines · `+1873/-346, 44f`

对齐 HBG swimlane 中主机与设备的时间线。

### [#2410](https://github.com/hw-native-sys/simpler/pull/2410) Count what each swimlane producer actually handed to the host · `+1466/-42, 8f` · ✓

按实际交给主机的记录计算 swimlane 损失量。

### [#2218](https://github.com/hw-native-sys/simpler/pull/2218) Update: remove host and device clock anchors · `+143/-1358, 54f` · ✓

swimlane 合并工具早已用主机 span 定位设备事件；此 PR 去掉仍在每次捕获时执行、却不再被合并工具使用的时钟采样，以及相应的公开开关和 trace 元数据。

### [#2414](https://github.com/hw-native-sys/simpler/pull/2414) Collect swimlane diagnostics across runs instead of at every run boundary · `+4303/-139, 31f` · ✓

让 swimlane 跨运行保留记录并后台输出。

### [#2423](https://github.com/hw-native-sys/simpler/pull/2423) Fix: record the device clock domain's semantics in the swimlane schema · `+44/-4, 2f`

在 swimlane schema 中写明设备时钟域的含义。

### [#2427](https://github.com/hw-native-sys/simpler/pull/2427) Give a session run's artifact the host phase records that run produced · `+543/-7, 6f` · ✓

将本次运行的主机阶段记录写入本次产物。

### [#2435](https://github.com/hw-native-sys/simpler/pull/2435) Let the swimlane collector retain runs without a separate session · `+1665/-950, 29f`

简化跨运行 swimlane 采集器生命周期。

### [#2445](https://github.com/hw-native-sys/simpler/pull/2445) Add: orchestrator phases for background-collected runs · `+490/-37, 8f` · ✓

跨运行后台采集时也支持编排阶段数据。

### [#2451](https://github.com/hw-native-sys/simpler/pull/2451) Add: background PMU CSV output for retained runs · `+3790/-111, 14f` · ✓

跨运行模式下在后台写入 PMU CSV。

### [#2448](https://github.com/hw-native-sys/simpler/pull/2448) Refactor: give each runtime its own DFX vocabulary · `+4266/-2238, 85f`

分离两个运行时的 DFX 数据语义与解析方式。

### [#2455](https://github.com/hw-native-sys/simpler/pull/2455) Add: background args-dump payload and manifest output for retained runs · `+4986/-299, 34f` · ✓

为跨运行模式后台输出 args-dump 载荷与清单。

### [#2461](https://github.com/hw-native-sys/simpler/pull/2461) Fix: count a late buffer for a sealed epoch as late, not unknown · `+26/-3, 2f` · ✓

封存后到达的缓冲区按迟到而非未知计数。

### [#2465](https://github.com/hw-native-sys/simpler/pull/2465) Add: background scope-stats output for retained runs · `+2219/-78, 17f` · ✓

跨运行模式下后台写入 scope-stats。

### [#2468](https://github.com/hw-native-sys/simpler/pull/2468) Refactor: make TaskId a type its holders carry, not a word they copy · `+1433/-741, 134f`

让 TaskId 以类型流转而非复制裸整数。

### [#2483](https://github.com/hw-native-sys/simpler/pull/2483) Add: background dependency-graph output for retained runs · `+3603/-139, 35f` · ✓

跨运行模式下后台写入 TMR 依赖图。

### [#2490](https://github.com/hw-native-sys/simpler/pull/2490) Add: background dependency-graph output for host-built graphs · `+2627/-298, 29f` · ✓

HBG 的依赖图也改为后台输出。

### [#2505](https://github.com/hw-native-sys/simpler/pull/2505) Add: carry a run's identity with each swimlane buffer hand-off · `+1898/-40, 9f` · ✓

每次 swimlane 缓冲区交接都携带所属运行身份。

## 平台与内核

### [#2297](https://github.com/hw-native-sys/simpler/pull/2297) Refactor: give AICore its own launch arguments instead of a device KernelArgs copy · `+184/-144, 13f`

为 AICore 定义独立的启动参数，避免复制 AICPU 的整个参数结构。

### [#2309](https://github.com/hw-native-sys/simpler/pull/2309) Refactor: stop uploading host_build_graph's host-only Runtime tail every run · `+155/-80, 10f`

停止在每次 HBG 运行时上传只供主机使用的 Runtime 尾部。

### [#2322](https://github.com/hw-native-sys/simpler/pull/2322) Fix: separate the FIN-ordering tool's round request from its ACK · `+31/-13, 4f`

分离 FIN 顺序测试中的轮次请求与确认，避免提前覆盖载荷。

### [#2324](https://github.com/hw-native-sys/simpler/pull/2324) Fix: wait for a kernel's output flush before its task reports FIN · `+13/-4, 2f` · ✓

确保内核输出写回完成后才发布 FIN。

### [#2359](https://github.com/hw-native-sys/simpler/pull/2359) Delete host_build_graph's unreferenced orchestration-SO surface · `+17/-60, 5f`

删除 HBG 未使用的 orchestration-SO 接口。

### [#2362](https://github.com/hw-native-sys/simpler/pull/2362) Delete the task-binary-address resolution no runtime can reach · `+3/-118, 10f`

删除所有运行时都不会调用的任务地址解析逻辑。

### [#2363](https://github.com/hw-native-sys/simpler/pull/2363) Refactor: retire the unread ready_queue_shards field · `+17/-29, 6f`

移除无人读取的 ready_queue_shards 字段。

### [#2373](https://github.com/hw-native-sys/simpler/pull/2373) Fix: carry the fp16 rounding into the exponent in the PA sim reference · `+7/-40, 1f` · ✓

修复分页注意力模拟参考值在 fp16 进位边界的错误。

### [#2302](https://github.com/hw-native-sys/simpler/pull/2302) Support: pass CPU-sim target through kernel compilation · `+55/-3, 2f`

把 CPU 模拟目标架构传入内核编译及缓存标识。

### [#2323](https://github.com/hw-native-sys/simpler/pull/2323) Add: expose the device L2 cache offset to incore kernels · `+470/-24, 22f` · ✓

向 A2/A3 核内代码提供设备查询得到的 L2 非缓存别名偏移。

### [#2157](https://github.com/hw-native-sys/simpler/pull/2157) feat(a5): add RDMA deferred completion backend for tensormap_and_ringbuffer · `+3070/-42, 23f`

为 A5 TMR 增加 RDMA 延迟完成后端。

### [#2401](https://github.com/hw-native-sys/simpler/pull/2401) Fix: settle the AICore's late error before a5 HBG picks the run's terminal · `+222/-11, 4f` · ✓

等待 AICore 晚到错误后再决定 A5 HBG 运行终态。

### [#2407](https://github.com/hw-native-sys/simpler/pull/2407) Fix: complete the AICore's GM writes before it acknowledges exit · `+9/-0, 1f` · ✓

AICore 确认退出前完成错误写入的全局内存可见性。

### [#2441](https://github.com/hw-native-sys/simpler/pull/2441) Fix: keep phase-pool buffer ownership across repeated runs · `+273/-11, 3f` · ✓

重复运行时保留尚未被接收的阶段池缓冲区。

### [#2198](https://github.com/hw-native-sys/simpler/pull/2198) Refactor: Region adopts canonical Buffer identity · `+3393/-934, 24f`

让 Region 使用规范 Buffer 身份。

### [#2096](https://github.com/hw-native-sys/simpler/pull/2096) Add: comm region template and SPSC message queue · `+6759/-2978, 27f`

引入内部 Region 模板协议并迁移 worker-chip 队列。

### [#2507](https://github.com/hw-native-sys/simpler/pull/2507) Add: prepare borrowed kernel calls through the shared run path · `+576/-167, 16f`

让借用的内核调用共用运行准备路径。

## 示例与工作负载

### [#2447](https://github.com/hw-native-sys/simpler/pull/2447) Qualify real Qwen Worker.submit depth one · `+2143/-47, 18f` · ✓

新增真实 Qwen3-14B KV 路径经 Worker.submit 的数值验证。

### [#2456](https://github.com/hw-native-sys/simpler/pull/2456) Fix Qwen depth-two fallback reporting and cleanup · `+344/-264, 8f` · ✓

Qwen 报告标注深度二请求的实际回退并安全完成清理。

## 构建与 CI

### [#2265](https://github.com/hw-native-sys/simpler/pull/2265) CI: source CANN environment in A5 jobs · `+19/-5, 4f`

为 A5 CI 任务加载 CANN 环境，补齐编译和运行所需路径。

### [#2340](https://github.com/hw-native-sys/simpler/pull/2340) Fix: track the AICore compiles' header dependencies · `+44/-21, 15f`

让 AICore 编译跟踪头文件依赖，避免旧目标文件。

### [#2344](https://github.com/hw-native-sys/simpler/pull/2344) Fix: report a missing deps.json as the data loss it is · `+14/-4, 2f`

缺失 deps.json 时报告诊断数据丢失，而非误导性的命令失败。

### [#2357](https://github.com/hw-native-sys/simpler/pull/2357) Fix: count a tool that built but failed its smoke as built · `+18/-12, 1f`

区分工具已构建与冒烟运行失败两种统计结果。

### [#2380](https://github.com/hw-native-sys/simpler/pull/2380) CI: bump pinned pto-isa to c0d7148e · `+1/-1, 1f`

更新 CI 固定的 pto-isa 版本。

### [#2394](https://github.com/hw-native-sys/simpler/pull/2394) Fix: give the write-once host-phase UT a per-process scratch file · `+5/-1, 1f`

让并行单元测试使用各自的临时文件。

### [#2403](https://github.com/hw-native-sys/simpler/pull/2403) CI: tune Daily sim coverage and timeout · `+16/-6, 4f`

调整每日模拟测试覆盖范围与超时。

### [#2418](https://github.com/hw-native-sys/simpler/pull/2418) Refactor: let the C++ unit test tree's directories say what its CMake used to · `+4176/-2455, 238f`

按目录拆分 C++ 单元测试的 CMake 配置。

### [#2421](https://github.com/hw-native-sys/simpler/pull/2421) Fix: let the C++ unit test tree's root CMakeLists describe the tree it builds · `+5/-4, 1f`

修正 C++ 单元测试根 CMakeLists 对目标树的描述。

### [#2463](https://github.com/hw-native-sys/simpler/pull/2463) Fix: compile the run-drain test against the current WorkspaceManager ABI · `+8/-6, 1f`

修正 run-drain 单元测试使用的 WorkspaceManager ABI。

### [#2476](https://github.com/hw-native-sys/simpler/pull/2476) Fix: control the retention test's overlap window instead of fixing its size · `+202/-86, 3f`

用受控重叠窗口稳定保留行为测试。

### [#2484](https://github.com/hw-native-sys/simpler/pull/2484) Fix: pass run identity on A5 dependency collector error close · `+1/-1, 1f`

修复 A5 依赖采集器错误关闭路径的构建问题。

### [#2485](https://github.com/hw-native-sys/simpler/pull/2485) CI: partition the a2a3 scene corpus and isolate the SDMA fault case · `+63/-32, 10f`

拆分 A2/A3 场景测试并隔离 SDMA 故障注入用例。

### [#2488](https://github.com/hw-native-sys/simpler/pull/2488) CI: bump pinned pto-isa to 3eb8e99a · `+1/-1, 1f`

更新 CI 固定的 pto-isa 版本。

### [#2471](https://github.com/hw-native-sys/simpler/pull/2471) Test clone requests on the early-enqueue path · `+30/-0, 2f`

补充早入队路径上克隆请求的测试。

## 文档与工作流

### [#2276](https://github.com/hw-native-sys/simpler/pull/2276) Update: restructure review-pr output by reader logic · `+168/-64, 1f`

按读者理解顺序重排 review-pr 技能的输出结构。

### [#2318](https://github.com/hw-native-sys/simpler/pull/2318) Docs: state the retained-buffer contract the host actually enforces · `+20/-12, 2f`

把主机实际执行的保留缓冲区契约写入文档。

### [#2319](https://github.com/hw-native-sys/simpler/pull/2319) Docs: record the prepare_execution length A/B as inconclusive · `+213/-0, 2f`

撤回调查文档中证据不足的时间区间与成因判断。

### [#2339](https://github.com/hw-native-sys/simpler/pull/2339) Docs: record what the FIN-ordering dsb costs and why narrowing it was dropped · `+136/-0, 2f`

记录 FIN 顺序屏障的成本与未采用更窄屏障的原因。

### [#2348](https://github.com/hw-native-sys/simpler/pull/2348) Docs: say where the compile toolchain is actually chosen · `+30/-13, 3f`

澄清编译工具链实际由哪个组件选择。

### [#2360](https://github.com/hw-native-sys/simpler/pull/2360) Update: clarify the descriptor publication seam's current scope · `+28/-7, 3f`

澄清运行描述符发布流程的当前适用范围。

### [#2368](https://github.com/hw-native-sys/simpler/pull/2368) Docs: separate what the descriptor's visibility chain proves from what it assumes · `+394/-0, 2f`

区分描述符可见性链条中已证明与假设的部分。

### [#2369](https://github.com/hw-native-sys/simpler/pull/2369) Docs: withdraw the visibility investigation's over-stated conclusions · `+427/-321, 4f`

撤回可见性调查中证据不足的结论。

### [#2371](https://github.com/hw-native-sys/simpler/pull/2371) Docs: record the host/device coherence premise and separate what it settles · `+161/-40, 3f`

记录 A3 与 A5 主机设备缓存一致性的前提。

### [#2310](https://github.com/hw-native-sys/simpler/pull/2310) Update: ground weekly-changelog entries in the tree, not the PR body · `+316/-99, 2f`

要求周报事实依据当前代码树，而非只依赖 PR 描述。

### [#2376](https://github.com/hw-native-sys/simpler/pull/2376) Docs: audit what the end-of-run descriptor clean actually publishes · `+133/-9, 2f`

核对运行结束时描述符 clean 实际保证的内容。

### [#2382](https://github.com/hw-native-sys/simpler/pull/2382) Docs: record the AICPU-to-AICore premise for the a2a3 teardown gate · `+137/-34, 3f`

记录 A2/A3 teardown 门控依赖的 AICPU 到 AICore 前提。

### [#2384](https://github.com/hw-native-sys/simpler/pull/2384) Fix: handle npu-smi board query compatibility · `+37/-10, 2f`

兼容不同 npu-smi 查询形式并识别 Ascend950 型号。

### [#2474](https://github.com/hw-native-sys/simpler/pull/2474) Fix: say which release path the direct L2 reservation actually fences · `+39/-12, 2f`

澄清直接 L2 保留机制实际覆盖的释放路径。

### [#2500](https://github.com/hw-native-sys/simpler/pull/2500) Fix: state the real retained-collector set on the diagnostics API · `+52/-15, 2f`

修正文档中跨运行诊断采集器及 flush 的契约说明。
