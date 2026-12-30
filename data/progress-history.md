# vLLM-Ascend 各模型历史进展

更新时间：2026-12-30T23:00:23.758Z

收录 2026-12-01 以来仍被提到的模型相关 PR 与 Issue，按事件日期由近到远。中文在前，原文在后。

## DeepSeek

### DeepSeek V4.1

#### 2026-12-31

- [PR #29526](https://github.com/vllm-project/vllm-ascend/pull/29526) 进行中
  - 中文：[Feature][Engram] Allow DeepEP host 卸载 on L0 mesh topologies
  - 原文：[Feature][Engram] Allow DeepEP host offload on L0 mesh topologies
  - 说明：Purpose : Allow DeepSeek V4.1 Engram CPU 卸载 to use deep ep.EngramBuffer on single-domain L0 mesh topologies (e.g., Atlas 850 / 650E without a layer-1 CLOS) when the installed deep ep wheel advertises EngramBuffer.SUPPORTS L0 MESH = T

#### 2026-12-30

- [Issue #29480](https://github.com/vllm-project/vllm-ascend/issues/29480) 进行中
  - 中文：[Bug][A5][v0.35.0rc1] DeepSeek-V4.1-Flash-1214 loops in reasoning and returns empty content in multi-turn chat
  - 原文：[Bug]: [A5][v0.35.0rc1] DeepSeek-V4.1-Flash-1214 loops in reasoning and returns empty content in multi-turn chat
- [PR #29457](https://github.com/vllm-project/vllm-ascend/pull/29457) 进行中
  - 中文：[Doc][Engram] 新增 HugeTLB 配置 & registration troubleshooting FAQs and DeepSeek-V4.1-Flash sizing table
  - 原文：[Doc][Engram] Add HugeTLB configuration & registration troubleshooting FAQs and DeepSeek-V4.1-Flash sizing table
  - 说明：Reorganizes Engram host-卸载 documentation so general guidance lives in the global FAQs while keeping model-specific sizing in the DeepSeek-V4.1-Flash tutorial: 1. docs/source/faqs.md — FAQ 29 ( faq-engram-hugetlb ) : General HugeTLB con
- [PR #29443](https://github.com/vllm-project/vllm-ascend/pull/29443) 已合并
  - 中文：[v0.34.0][Doc] Translated Doc files 2026-12-30
  - 说明：Auto-Translation Summary Translated 24 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/getting started/quick start/online/qwen3-0.6b-310p.inc.po</code - <code /home
- [PR #29455](https://github.com/vllm-project/vllm-ascend/pull/29455) 进行中
  - 中文：[Performance][LoRA] 融合 MoE W13 48-AIV Triton SwiGLU-quant and 移除 no-adapter fast-path tax
  - 原文：[Performance][LoRA] Fuse MoE W13 48-AIV Triton SwiGLU-quant and remove no-adapter fast-path tax
  - 说明：Prerequisite / Stacked on 15076 : This PR builds directly on top of 15076 (DeepSeek-V4.1 注意力 and W4A8 MoE LoRA 支持, currently 34/34 CI-green and clean to 合并). Once 15076 lands on main , this branch will be rebased to a pure inc
- [PR #29448](https://github.com/vllm-project/vllm-ascend/pull/29448) 进行中
  - 中文：[Doc][Recipe] Sync the DeepSeek-V4.1-Flash A2 1M PD and Memcache presets with the tutorial
  - 说明：The A2 1M deployment examples in the DeepSeek-V4.1-Flash tutorial were 更新 to 预填充 DP4/TP1/PCP2 for the non-pooled 1P1D layout, with automatic KV sizing, 0.96 utilization and role-specific HCCL settings. The overlay still carried DP2
- [PR #29444](https://github.com/vllm-project/vllm-ascend/pull/29444) 进行中
  - 中文：[Performance][LoRA] 新增 zero-sync 元数据 and 48-AIV Triton MoE LoRA 融合 内核
  - 原文：[Performance][LoRA] Add zero-sync metadata and 48-AIV Triton MoE LoRA fused kernels
  - 说明：Prerequisite / Stacked on 15076 : This PR builds directly on top of 15076 (DeepSeek-V4.1 注意力 and W4A8 MoE LoRA 支持, currently CI-green and ready to 合并). Once 15076 lands on main , this branch will be rebased to a pure increment
- [PR #29395](https://github.com/vllm-project/vllm-ascend/pull/29395) 已合并
  - 中文：[Doc] 修复 translation errors in section 5.4 of DeepSeek-V4.1-Flash.md
  - 原文：[Doc] Fix translation errors in section 5.4 of DeepSeek-V4.1-Flash.md
  - 说明：<!-- BEFORE SUBMITTING, PLEASE READ -- This PR fixes translation errors in section 5.4 of DeepSeek-V4.1-Flash.md . The corrected content improves the 精度 and readability of the deployment and configur
- [PR #29394](https://github.com/vllm-project/vllm-ascend/pull/29394) 进行中
  - 中文：[Refactor][DeepSeek V4.1] Replay 共享 host Engram lookups with device hash IDs in PIECEWISE
  - 原文：[Refactor][DeepSeek V4.1] Replay shared host Engram lookups with device hash IDs in PIECEWISE
  - 说明：On DeepSeek V4.1 MRV2 with a 共享 CPU-offloaded Engram table, each DP rank can look up its own tokens without exchanging hashes or rows. Main already refreshes pending lookups before replay ( 28849). This PR moves hashing and mask generat
- [Issue #29391](https://github.com/vllm-project/vllm-ascend/issues/29391) 进行中
  - 中文：[Bug][Triton] bishengir aborts when DeepSeek V4.1 Engram combines request search and hashing
  - 说明：What fails The Ascend Engram 内核 documents a bishengir abort when the per-token binary search over query start loc runs in the hash 内核. Upstream vLLM does both in one 内核. Ascend currently launches a separate request search and pa
- [Issue #29381](https://github.com/vllm-project/vllm-ascend/issues/29381) 进行中
  - 中文：[RFC] DeepSeek-V4.1 Decoder Replay Graph — Production 支持 and 优化 Roadmap
  - 原文：[RFC]: DeepSeek-V4.1 Decoder Replay Graph — Production Support and Optimization Roadmap
  - 说明：Motivation. 23405 introduces PIECEWISE graph trimming and dedicated decoder replay graphs for DeepSeek-V4.1 on Ascend. The implementation has been validated on A2 (AllGather) and A3 (MC2). Several parallelism and deployment configurations u
- [PR #28673](https://github.com/vllm-project/vllm-ascend/pull/28673) 已合并
  - 中文：[Refactor][PR #61452 7] 迁移 DeepSeek V4.1 缓存 layers and planner to native KVCacheLayerConfig and KVCacheGroup
  - 原文：[Refactor][PR #61452 7] Migrate DeepSeek V4.1 cache layers and planner to native KVCacheLayerConfig and KVCacheGroup
  - 说明：Part of 26398 (Stage C / PR 7 of adapting vllm-ascend natively to upstream vLLM PR 61452 and removing vllm ascend/core/KV 缓存 compat.py ). 1. Purpose : 移除 all KV 缓存 compat and legacy spec dependencies ( AscendSlidingWindowMLASpec ,
- [PR #29377](https://github.com/vllm-project/vllm-ascend/pull/29377) 进行中
  - 中文：[Refactor][DeepSeek V4.1] Move MRV2 Engram lookups into model forward
  - 说明：Graph replay skips the forward pre-hook that started Engram lookups ( 28849). This draft removes the pending batch, the hook and both replay callbacks. DeepSeek V4.1 follows upstream vLLM. Model state supplies token history. Forward hashes
- [PR #28649](https://github.com/vllm-project/vllm-ascend/pull/28649) 已合并
  - 中文：[Doc] Group DeepSeek-V4.1-Flash PD and Memcache examples by operator on Ascend 950
  - 说明：Purpose — 恢复 the Default (CANN) examples alongside FlashMLA so that readers can run either 配置 without editing a FlashMLA command by hand. - Implementation — In section 4.1, list 950DT&950PR products first, followed by A3 a
- [PR #29369](https://github.com/vllm-project/vllm-ascend/pull/29369) 进行中
  - 中文：[CI] 新增 DeepSeek-V4.1-Flash 1214 W4A8 to the A2 model 缓存 list
  - 原文：[CI] Add DeepSeek-V4.1-Flash 1214 W4A8 to the A2 model cache list
  - 说明：Purpose — The A2 1P1D guide recommends Eco-Tech/DeepSeek-V4.1-Flash-1214-w4a8 . The current manifest lists this 检查点 only for A3. A2 CI needs its own copy for offline runs. - Implementation — 新增 the same ModelScope ID once under mo
- [PR #29277](https://github.com/vllm-project/vllm-ascend/pull/29277) 已关闭
  - 中文：[Doc][Recipe] 新增 HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset
  - 原文：[Doc][Recipe] Add HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset
  - 说明：The ascend a3 w4a8 colocated preset (strategy single node dep, DP4 x TP4) renders no HCCL NIC variables. HCCL still builds communicators across the 16 local dies on one node, so the engine needs a reachable NIC even single-node: when the ho

#### 2026-12-29

- [PR #29347](https://github.com/vllm-project/vllm-ascend/pull/29347) 草稿
  - 中文：[Performance][A5] 融合 O-RoPE + MXFP8 output in FlashInfer mqsfm and dispatch DeepGEMM FP8 Wo for DeepSeek V4.1
  - 原文：[Performance][A5] Fuse O-RoPE + MXFP8 output in FlashInfer mqsfm and dispatch DeepGEMM FP8 Wo for DeepSeek V4.1
  - 说明：Summary 优化 DeepSeek-V4.1-Flash 注意力 on 28-core Ascend 950DT (650E) while keeping strictly identical compute 精度 ( BF16 core 注意力 / FP32 accumulation + W8A8 MXFP8 QKV/Wo): 1. 融合 inverse O-RoPE + MXFP8 output from Fla
- [PR #29346](https://github.com/vllm-project/vllm-ascend/pull/29346) 进行中
  - 中文：[BugFix][DeepSeek-V4.1] Handle short slot_mapping slices in DSA V4.1 缓存 slot builder
  - 原文：[BugFix][DeepSeek-V4.1] Handle short slot_mapping slices in DSA V4.1 cache slot builder
  - 说明：[1][512] Purpose : 修复 the AscendDSAV41MetadataBuilder. build 缓存 slots 崩溃 ( RuntimeError: output with shape doesn't match the broadcast shape ) during CUDAGraphMode.PIECEWISE 运行时 idle-DP dummy batches (noted in 28849 as blockin
- [PR #29340](https://github.com/vllm-project/vllm-ascend/pull/29340) 进行中
  - 中文：[BugFix][DeepSeek-V4.1] Normalize unexpected uint8 image patches before the worker casts them
  - 说明：[0, 255] Refs 29126 Purpose. A separate renderer can send raw uint8 RGB patches to a DeepSeek-V4.1 worker configured for CPU-normalized inputs. Casting those bytes to the projection dtype leaves pixel values in . This can produce incorrect i
- [Issue #29334](https://github.com/vllm-project/vllm-ascend/issues/29334) 进行中
  - 中文：[Feature][KV Transfer] 支持 预填充-side MXFP4/MXFP8 KV 缓存 量化 for heterogeneous PD on Ascend
  - 原文：[Feature]: [KV Transfer] Support prefill-side MXFP4/MXFP8 KV cache quantization for heterogeneous PD on Ascend
  - 说明：I’m working on an A2 预填充-side KV packer for DeepSeek V4.1 and would like to contribute it as an optional strategy for the heterogeneous transfer path discussed in 28503. With 解码-side conversion, a pull still transfers the full sourc
- [PR #29083](https://github.com/vllm-project/vllm-ascend/pull/29083) 已合并
  - 中文：[Doc][Recipe] Keep SWA bounded replay 启用 in the DeepSeek-V4.1-Flash A3 colocated preset
  - 原文：[Doc][Recipe] Keep SWA bounded replay enabled in the DeepSeek-V4.1-Flash A3 colocated preset
  - 说明：The ascend a3 w4a8 colocated preset passes --no-swa-bounded-replay , which turns off CacheConfig.swa bounded replay even though the default is True and this 配置 can honour it. ascend a3 w4a8 colocated 传了 --no-swa-bounded-replay，把
- [PR #29079](https://github.com/vllm-project/vllm-ascend/pull/29079) 已合并
  - 中文：[Doc][Recipe] 新增 HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 colocated preset
  - 原文：[Doc][Recipe] Add HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 colocated preset
  - 说明：The ascend a3 w4a8 colocated preset for DeepSeek-V4.1-Flash renders without any of the environment variables that select the HCCL NIC. On an Atlas A3 host whose RoCE NICs are not the default route, the engine crashes within seconds of start
- [PR #29320](https://github.com/vllm-project/vllm-ascend/pull/29320) 已合并
  - 中文：[Doc] Translated Doc files 2026-12-29
  - 说明：Auto-Translation Summary Translated 37 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/slash-commands.po</code - <code /home/runner/ work/vllm-ascend/vllm
- [PR #29319](https://github.com/vllm-project/vllm-ascend/pull/29319) 进行中
  - 中文：[Test][A5] Run DeepSeek V4.1 Flash 1214 FP8 with DP4/PCP2 in 夜间
  - 原文：[Test][A5] Run DeepSeek V4.1 Flash 1214 FP8 with DP4/PCP2 in Nightly
  - 说明：Purpose Run the existing A5 chat completion and GPQA checks against DeepSeek V4.1 Flash 1214 FP8 with two-way 预填充 context parallelism. The current 夜间用例 uses the 1017 检查点 with DP8 and does not exercise PCP. Implementation
- [PR #29057](https://github.com/vllm-project/vllm-ascend/pull/29057) 已合并
  - 中文：[BugFix][Recipe] Drop /dev/loop0 from the DeepSeek-V4.1-Flash A3 container commands
  - 说明：Purpose. The A3 container command for DeepSeek-V4.1-Flash passes --device /dev/loop0 . A freshly installed Atlas A3 host has no /dev/loopN , because loop is built as a module ( 配置 BLK DEV LOOP=m ) and nothing has loaded it. docker run t
- [PR #29283](https://github.com/vllm-project/vllm-ascend/pull/29283) 进行中
  - 中文：[BugFix][DeepSeek-V4.1] Replay Engram lookups with an eager break in PIECEWISE graphs
  - 说明：DeepSeek V4.1 can read stale Engram rows on a breakable PIECEWISE replay. Dummy capture clears the pending lookup, and replay skips the Python model pre-hook that normally consumes it. A DP rank with no local requests can also miss a collec
- [PR #29268](https://github.com/vllm-project/vllm-ascend/pull/29268) 已关闭
  - 中文：[Doc][Recipe] 新增 HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset
  - 原文：[Doc][Recipe] Add HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset
  - 说明：[Doc][Recipe] 新增 HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset The ascend a3 w4a8 colocated preset (strategy single node dep, DP4 x TP4) renders no HCCL NIC variables. HCCL still builds communicators across the 16 loca
- [PR #29236](https://github.com/vllm-project/vllm-ascend/pull/29236) 已关闭
  - 中文：[Doc][Recipe] 新增 HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset
  - 原文：[Doc][Recipe] Add HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset
  - 说明：[Doc][Recipe] 新增 HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset The ascend a3 w4a8 colocated preset (strategy single node dep , DP4 x TP4) renders no HCCL NIC variables. HCCL still builds communicators across the 16 loc
- [PR #27999](https://github.com/vllm-project/vllm-ascend/pull/27999) 已合并
  - 中文：[Test] 更新 DeepSeek V4.1 Flash W4A8 PD SIT 配置 and benchmark coverage on A3
  - 原文：[Test] Update DeepSeek V4.1 Flash W4A8 PD SIT configuration and benchmark coverage on A3
  - 说明：更新 the two-node DeepSeek V4.1 Flash W4A8 SIT case on A3 to exercise MegaMoE on both 预填充 and 解码 and measure 预填充 吞吐 and low-latency 解码 separately. Keep the existing SIT topology of DP2/TP2/PCP4 for 预填充 and DP8/
- [PR #29255](https://github.com/vllm-project/vllm-ascend/pull/29255) 草稿
  - 中文：[Feature][KV Cache] 新增 opt-in compact circular KV for DeepSeek V4.1
  - 原文：[Feature][KV Cache] Add opt-in compact circular KV for DeepSeek V4.1
  - 说明：Purpose. On Ascend 950, three packed KV slots are padded to the size of a DeepSeek V4.1 C2 ring page. Sharing one slot saves 126,976 bytes per block (27.56%) on the tested layout. Implementation. The rings share slot 0 with distinct block I
- [Issue #28262](https://github.com/vllm-project/vllm-ascend/issues/28262) 已关闭
  - 中文：[Bug] 参考文档部署DeepSeek-V4.1-Flash-1214-w8a8的A2双机DP2/TP8/EP16推理，vllm serve 程序崩溃。
  - 原文：[Bug]: 参考文档部署DeepSeek-V4.1-Flash-1214-w8a8的A2双机DP2/TP8/EP16推理，vllm serve 程序崩溃。
- [PR #29226](https://github.com/vllm-project/vllm-ascend/pull/29226) 进行中
  - 中文：[Doc][Recipe] 新增 HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset
  - 原文：[Doc][Recipe] Add HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset
  - 说明：[Doc][Recipe] 新增 HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset The ascend a3 w4a8 colocated preset (strategy single node dep , DP4 x TP4) renders no HCCL NIC variables. HCCL still builds communicators across the 16 loc
- [PR #26988](https://github.com/vllm-project/vllm-ascend/pull/26988) 已合并
  - 中文：[Test] 新增 DeepSeek-V4.1-Flash BF16 A3-560T performance and double-node 精度 coverage
  - 原文：[Test] Add DeepSeek-V4.1-Flash BF16 A3-560T performance and double-node accuracy coverage
  - 说明：新增 the A3 coverage for DeepSeek-V4.1-Flash BF16: - A3-560T single-node top32 BF16 performance - A3 double-node full BF16 每周 精度 The A5 cases have been 拆分 into 27548 so the A5 and A3 cases can be reviewed and merged separately.
- [PR #29189](https://github.com/vllm-project/vllm-ascend/pull/29189) 草稿
  - 中文：[Feature][A5] 新增 peer DeepEP MegaMoE and FlashInfer MegaMHC backends for Ascend 950
  - 原文：[Feature][A5] Add peer DeepEP MegaMoE and FlashInfer MegaMHC backends for Ascend 950
  - 说明：Closes part of 28746 (Stage 1: Peer Non-注意力 Operator Stack for DeepSeek V4.1 on Ascend 950). Modeled directly on the peer-backend architecture of 28718, this PR introduces explicit DeepEP MegaMoE and FlashInfer-Ascend MegaMHC peer bac
- [PR #29183](https://github.com/vllm-project/vllm-ascend/pull/29183) 进行中
  - 中文：[Doc][Recipe] Serve DeepSeek-V4.1-Flash 1214 W4A8 on one eight-NPU A2 host
  - 说明：Purpose. An operator with one eight-NPU Atlas 800I A2 currently gets only two-host choices for DeepSeek-V4.1-Flash. This adds one colocated preset for the Eco-Tech 1214 W4A8 检查点 on 8 × 64 GB Ascend 910B4-1. Implementation. Select Asc
- [PR #23515](https://github.com/vllm-project/vllm-ascend/pull/23515) 已合并
  - 中文：[Feature][注意] 为 A2/A3 上的 DeepSeek V4.1 Flash 添加 G64 INT8 长 KV 缓存
  - 原文：[Feature][Attention] Add G64 INT8 long KV caching for DeepSeek V4.1 Flash on A2/A3
  - 说明：Motivation On Ascend A5, DeepSeek V4.1 Flash leverages FP4 G16 量化 to substantially 减少 KV 缓存 footprint. However, Ascend A2/A3 hardware does not 支持 FP4 G16, forcing the four 共享 long-KV sources to remain in BF16 (1,02

#### 2026-12-28

- [PR #29116](https://github.com/vllm-project/vllm-ascend/pull/29116) 进行中
  - 中文：[BugFix][KV Pool] 补充文档 the intermittent AllocDramMem ENOMEM failure on first PD 解码 launch
  - 原文：[BugFix][KV Pool] Document the intermittent AllocDramMem ENOMEM failure on first PD decode launch
  - 说明：Fixes 27988 What Issue 27988 reports an intermittent first-launch failure on a 2-node 910B PD disaggregation deployment (DeepSeek-V4.1-Flash ascend a2 memcache pool preset, DRAM point, embedded LocalServices): on the first 解码 launch, on
- [PR #29107](https://github.com/vllm-project/vllm-ascend/pull/29107) 进行中
  - 中文：[Performance][DeepSeek-V4.1] Reuse preallocated output buffers in build_dspark_swa_indices_triton
  - 说明：1. Purpose : On every DeepSeek-V4.1 non-causal DSpark draft 解码 step, AscendDSAV41MetadataBuilder. prepare query inputs calls build dspark swa indices(..., use logical indices=True) - build dspark swa indices triton(...) , which allocate
- [PR #29093](https://github.com/vllm-project/vllm-ascend/pull/29093) 进行中
  - 中文：[Performance][Engram] Accelerate SharedUvaBuffer allocation and MXFP8 加载 with memfd THP and parallel pread
  - 原文：[Performance][Engram] Accelerate SharedUvaBuffer allocation and MXFP8 loading with memfd THP and parallel pread
  - 说明：1. Purpose — Accelerates cold-boot startup and removes /dev/shm tmpfs quota requirements for host-offloaded DeepSeek-V4.1 Engram tables on Ascend NPUs: - Previously, SharedUvaBuffer allocated 共享 tables via multiprocessing.共享 显存.
- [PR #28187](https://github.com/vllm-project/vllm-ascend/pull/28187) 已合并
  - 中文：[Test] 新增 Motor API coverage to A3 每周
  - 原文：[Test] Add Motor API coverage to A3 Weekly
  - 说明：This revises 25184 on current main. It registers a two-node DeepSeek V4.1 Flash W4A8 预填充/解码 job in A3 每周 and extends the external DP runner to check the Responses and Messages APIs, including streaming, tool calls, invalid reque
- [Issue #29046](https://github.com/vllm-project/vllm-ascend/issues/29046) 进行中
  - 中文：[Doc][Recipe] DeepSeek-V4.1-Flash: ascend_a3_w4a8_colocated is the A3 single-node baseline rather than a tuned preset
  - 说明：Both A3 single-node entry points select preset=ascend a3 w4a8 colocated under hardware=ascend 910c&strategy=single node dep , once for variant=ascend w4a8 and once for variant=ascend w4a8 1214 . The preset is registered as a tuned preset, b
- [PR #25738](https://github.com/vllm-project/vllm-ascend/pull/25738) 已合并
  - 中文：[Performance][DeepSeek-V4.1] Unify BF16 rotated Engram 融合 gate on Ascend A2/A3
  - 原文：[Performance][DeepSeek-V4.1] Unify BF16 rotated Engram fused gate on Ascend A2/A3
  - 说明：[32, 32] On Ascend A2 and A3 ( arch22 ), DeepSeek-V4.1-Flash uses a rotated Engram 检查点 whose global rotation is a 共享 2D block. Previously: - HardwareCapability.ENGRAM ROTATED GATE was only 启用 on A3, so A2 fell through to unf
- [PR #25708](https://github.com/vllm-project/vllm-ascend/pull/25708) 已合并
  - 中文：[Performance][DeepSeek-V4.1] Accelerate large-batch 稀疏 索引器 sort on A2/A3
  - 原文：[Performance][DeepSeek-V4.1] Accelerate large-batch sparse indexer sort on A2/A3
  - 说明：Accelerates 稀疏-index 后处理 behind prepare 索引器 indices ( vllm ascend/ops/triton/prepare 索引器 indices.py ) for DeepseekV41Indexer.select projected ( vllm ascend/models/deepseek v41/索引器.py ) on the 共享 Atlas A2 and A
- [PR #25737](https://github.com/vllm-project/vllm-ascend/pull/25737) 已合并
  - 中文：[Performance][DeepSeek-V4.1] 为 DP=EP (PCP=1) 启用 W4A8 所有者路由 AllGather MoE
  - 原文：[Performance][DeepSeek-V4.1] Enable W4A8 owner-routing for DP=EP (PCP=1) AllGather MoE
  - 说明：PR 24351 新增 owner-side W4A8 路由 and INT8 pre-量化 ( prepare owner routes ) for PrepareAndFinalizeWithAllGather , gated by can use flat ep() . Because can use flat ep() requires pcp size 1 (for flattening DP + PCP), dp size ==
- [PR #28962](https://github.com/vllm-project/vllm-ascend/pull/28962) 进行中
  - 中文：[Performance][DeepSeek-V4.1] Reuse trimmed block-table view in per-request 元数据
  - 原文：[Performance][DeepSeek-V4.1] Reuse trimmed block-table view in per-request metadata
  - 说明：Purpose. AscendDSAV41MetadataBuilder. new req 元数据 runs once per KV 缓存 group per forward step (~25 groups for DeepSeek-V4.1). When the persistent 块表 has more rows than num reqs , every call re-trims it with 块表[:num
- [PR #28947](https://github.com/vllm-project/vllm-ascend/pull/28947) 进行中
  - 中文：[Performance][PCP] Skip unused local C2 token 元数据 in DeepSeek V4.1 预填充
  - 原文：[Performance][PCP] Skip unused local C2 token metadata in DeepSeek V4.1 prefill
  - 说明：Purpose Related to 27567. DeepSeek V4.1 PCP 预填充 builds C2 压缩器 state for both local chunks and the global batch. Local 池化 only reads the ring. The 缓存 writer uses the global source positions and RoPE tables. Computing both
- [Issue #28945](https://github.com/vllm-project/vllm-ascend/issues/28945) 进行中
  - 中文：[RFC] Layered Pipeline Parallelism for DeepSeek-V4.1-Flash on Ascend
  - 原文：[RFC]: Layered Pipeline Parallelism for DeepSeek-V4.1-Flash on Ascend
  - 说明：Repeat the comparison on a matched software stack and KV budget. Measure native PP, sawtooth placement alone and sawtooth with graph-aware admission. Record stage idle time, exposed transfer time, graph padding and host dispatch separatel
- [PR #28939](https://github.com/vllm-project/vllm-ascend/pull/28939) 进行中
  - 中文：[Performance][DeepSeek-V4.1] Use 2D FRACTAL_NZ matmul for single-group wo_a under weight_nz_mode=2
  - 说明：1. Purpose : Recover and extend 解码/预填充 performance for single-group BF16 wo a projections ( n local groups == 1 , e.g., DeepSeek-V4.1 Flash TP8) when 权重 nz mode=2 is 启用. After 26487 preserved 3D NZ storage to 修复 the 5D phy
- [PR #28934](https://github.com/vllm-project/vllm-ascend/pull/28934) 进行中
  - 中文：[Doc] Translated Doc files 2026-12-28
  - 说明：Auto-Translation Summary Translated 18 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/developer guide/Design Documents/上下文并行.po</code - <code /home/runn
- [PR #28933](https://github.com/vllm-project/vllm-ascend/pull/28933) 进行中
  - 中文：[Performance][DeepSeek-V4.1] 启用 single-launch packed_cache_slot_mapping Triton 内核 on non-A5 NPUs
  - 原文：[Performance][DeepSeek-V4.1] Enable single-launch packed_cache_slot_mapping Triton kernel on non-A5 NPUs
  - 说明：1. Purpose : Eliminate per-group PyTorch eager dispatch overhead in AscendDSAV41MetadataBuilder. build 缓存 slots on non-A5 Ascend NPUs (e.g., Ascend 910B3 / A2 and A3). In DeepSeek-V4.1-Flash-1214 FULL 解码 服务, build 缓存 slots is
- [PR #28505](https://github.com/vllm-project/vllm-ascend/pull/28505) 已关闭
  - 中文：[Performance][Engram] 新增 an adaptive HBM 缓存 for CPU-offloaded MXFP8 rows on A5
  - 原文：[Performance][Engram] Add an adaptive HBM cache for CPU-offloaded MXFP8 rows on A5
  - 说明：DeepSeek V4.1 requests can reuse n-grams even when their prefixes differ. With CPU 卸载, these requests can repeatedly read the same embedding rows from host 显存. This adds an opt-in, bounded HBM 缓存 for MXFP8 Engram tables on Ascen
- [PR #28920](https://github.com/vllm-project/vllm-ascend/pull/28920) 进行中
  - 中文：[Performance][Engram] 新增 an adaptive, DP-sharded HBM 缓存 for DeepSeek V4.1
  - 原文：	[Performance][Engram] Add an adaptive, DP-sharded HBM cache for DeepSeek V4.1
  - 说明：Purpose. DeepSeek V4.1 预填充 can reuse n-grams across requests with different prefixes. The same CPU-offloaded rows can be read many times. Assigning each hash head to a single rank avoids spending HBM on duplicate rows. Implementation. R
- [PR #28914](https://github.com/vllm-project/vllm-ascend/pull/28914) 进行中
  - 中文：[Feature] 支持 HiFloat4 索引器 缓存 for DeepSeek-V4.1
  - 原文：[Feature] Support HiFloat4 indexer cache for DeepSeek-V4.1
  - 说明：Summary 支持 the HiFloat4 (HiF4) 索引器 缓存 format for DeepSeek-V4.1 when 注意力 配置.索引器 kv dtype="hif4" is set. The 索引器 K 缓存 is stored as packed HiFloat4 values ( uint8 , 64 values per 128-wide row) followed by one f
- [PR #28908](https://github.com/vllm-project/vllm-ascend/pull/28908) 进行中
  - 中文：[v0.34.0][Doc] Translated Doc files 2026-12-28
  - 说明：Auto-Translation Summary Translated 10 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tutorials/models/DeepSeek-V4-Flash.po</code - <code /home/runner/ work/vllm-a
- [PR #28906](https://github.com/vllm-project/vllm-ascend/pull/28906) 进行中
  - 中文：[BugFix][Model] 支持 precomputed image embeddings for DeepSeek V4.1 on Ascend
  - 原文：[BugFix][Model] Support precomputed image embeddings for DeepSeek V4.1 on Ascend
  - 说明：Purpose: DeepSeek V4.1's 共享 multimodal processor accepts precomputed image embeds and llm grid , but the Ascend wrapper only handled pixel patches. Embedding-only inputs therefore returned an empty list instead of one embedding tensor
- [PR #28890](https://github.com/vllm-project/vllm-ascend/pull/28890) 进行中
  - 中文：[Doc][v0.35.0rc] Set weight_nz_mode to 2 in DeepSeek V4.1 Flash A3 1P1D examples
  - 说明：Set "权重 nz mode": 2 in the DeepSeek V4.1 Flash A3 预填充 and 解码 commands for both standard 1P1D and 1P1D with a Memcache KV 缓存 pool. Mode 2 extends NZ conversion to supported BF16 and FP16 权重 alongside quantized 权重. Do

#### 2026-12-27

- [PR #28815](https://github.com/vllm-project/vllm-ascend/pull/28815) 进行中
  - 中文：[Performance][DeepSeek-V4.1] 启用 PCP>1 decoder tail-skip on non-final 预填充 chunks
  - 原文：[Performance][DeepSeek-V4.1] Enable PCP>1 decoder tail-skip on non-final prefill chunks
  - 说明：Extends DeepSeek-V4.1 bounded SWA decoder replay ( --swa-bounded-replay ) tail-skipping from 26129 to PCP 1 chunked 预填充 workloads: - Purpose : In 26129, skip tail min remaining restricted non-final 预填充 decoder skipping to 预填充 co
- [PR #28781](https://github.com/vllm-project/vllm-ascend/pull/28781) 进行中
  - 中文：[BugFix][Recipe] 移除 redundant /dev/loop0 from DeepSeek-V4.1-Flash A3 DRAM memcache preset
  - 原文：[BugFix][Recipe] Remove redundant /dev/loop0 from DeepSeek-V4.1-Flash A3 DRAM memcache preset
  - 说明：[/dev/loop0] 移除 devices: from the DRAM-only ascend a3 memcache pool ( dsv41 a3 memcache ) anchor in recipes/overlays/deepseek-ai/DeepSeek-V4.1-Flash.yaml . Because ascend a3 memcache dp16 inherits from dsv41 a3 memcache , this removes -
- [PR #28779](https://github.com/vllm-project/vllm-ascend/pull/28779) 已关闭
  - 中文：[BugFix][Recipe] 移除 redundant /dev/loop0 from DeepSeek-V4.1-Flash A3 DRAM memcache preset
  - 原文：[BugFix][Recipe] Remove redundant /dev/loop0 from DeepSeek-V4.1-Flash A3 DRAM memcache preset
  - 说明：[/dev/loop0] 移除 devices: from the DRAM-only ascend a3 memcache pool ( dsv41 a3 memcache ) anchor in recipes/overlays/deepseek-ai/DeepSeek-V4.1-Flash.yaml . Because ascend a3 memcache dp16 inherits from dsv41 a3 memcache , this removes -

#### 2026-12-26

- [PR #28756](https://github.com/vllm-project/vllm-ascend/pull/28756) 进行中
  - 中文：[Doc] 新增 VLLM_ENGINE_READY_TIMEOUT_S to the 950DT single-node script
  - 原文：[Doc] Add VLLM_ENGINE_READY_TIMEOUT_S to the 950DT single-node script
  - 说明：What 新增 export VLLM ENGINE READY TIMEOUT S=36000 to the 950DT&950PR script in the Single-Node Colocated Deployment section of the DeepSeek-V4.1-Flash tutorial. Why The A3 script in the same section already exports VLLM ENGINE READY TIMEOUT
- [PR #28251](https://github.com/vllm-project/vllm-ascend/pull/28251) 已合并
  - 中文：[BugFix][Frontend] 修复 DeepSeek-V4.1 leading system prompt rendering
  - 原文：[BugFix][Frontend] Fix DeepSeek-V4.1 leading system prompt rendering
  - 说明：Fixes 28244 (system-only garbled output case). Upstream vllm.tokenizers.deepseek v41 encoding.render message only appends <｜Assistant｜ </think (or <think ) for system messages when index 0 . When a request contains only a system message (fo
- [Issue #28746](https://github.com/vllm-project/vllm-ascend/issues/28746) 进行中
  - 中文：[RFC] Integrate Peer DeepEP MegaMoE and FlashInfer MegaMHC/MegaGate Backends for DeepSeek V4.1 on Ascend 950 (28/32/36-Core)
  - 原文：[RFC]: Integrate Peer DeepEP MegaMoE and FlashInfer MegaMHC/MegaGate Backends for DeepSeek V4.1 on Ascend 950 (28/32/36-Core)
  - 说明：Motivation. RFC 28718 introduces a peer FlashInfer-Ascend 注意力 backend ( --注意力-backend FLASHINFER MLA 稀疏 DSV41 ) for DeepSeek V4.1 on Ascend 950 ( 950PR & 950DT ). All 注意力, Prolog, 索引器, C2, and DSpark-注意力 work
- [PR #27517](https://github.com/vllm-project/vllm-ascend/pull/27517) 已关闭
  - 中文：[Feature][A3] 支持 DeepSeek V4.1 block-outermost KV 缓存 with SWA32
  - 原文：[Feature][A3] Support DeepSeek V4.1 block-outermost KV cache with SWA32
  - 说明：启用 block-outermost KV placement for DeepSeek V4.1 Flash on A3 with native 注意力. Set VLLM KV 缓存 LAYOUT=BLHNC and --block-size 128 to opt in. The default layout stays unchanged. The supported 配置 is single-node PP=PCP=DC
- [PR #28694](https://github.com/vllm-project/vllm-ascend/pull/28694) 进行中
  - 中文：[Feature][KV Pool] 支持 Mooncake layerwise KV 缓存 for DeepSeek V4.1 Flash with PCP + DCP
  - 原文：[Feature][KV Pool] Support Mooncake layerwise KV caching for DeepSeek V4.1 Flash with PCP + DCP
  - 说明：Purpose Related to 29167 启用 Mooncake layerwise KV 缓存 for DeepSeek V4.1 Flash when 预填充 context parallelism (PCP) and 解码 context parallelism (DCP) are both 启用. Implementation DeepSeek V4.1 Flash mixes sharded long-contex
- [PR #28688](https://github.com/vllm-project/vllm-ascend/pull/28688) 进行中
  - 中文：[BugFix] Reject DeepSeek V4.1 TP>1 at startup on packed-缓存 hardware
  - 原文：[BugFix] Reject DeepSeek V4.1 TP>1 at startup on packed-cache hardware
  - 说明：DeepSeek-V4.1-Flash cannot run 预填充 with 张量并行 size 1 on A5 (950DT): wq b shards the 64 query heads across TP ranks, but the packaged QSMLA operator only accepts the full 64-head query tensor. Startup validation accepts TP up t
- [PR #28687](https://github.com/vllm-project/vllm-ascend/pull/28687) 进行中
  - 中文：[Performance][A5] Reuse DeepSeek V4.1 PCP replay window indices across 缓存 groups
  - 原文：[Performance][A5] Reuse DeepSeek V4.1 PCP replay window indices across cache groups
  - 说明：Purpose. On Ascend A5, DeepSeek V4.1 预填充 context parallelism (PCP) can replay the same sliding window across many physical 缓存 groups. The builder already caches visibility by replay coordinates ( 20508) and respects the replay floor
- [Issue #28686](https://github.com/vllm-project/vllm-ascend/issues/28686) 进行中
  - 中文：[RFC] Ultra-Low-Latency 解码 Roadmap for DeepSeek V4.1 Flash on Ascend 950 (TP8-MoE, Pluggable MegaKernel Backend & Reusable Primitives)
  - 原文：[RFC]: Ultra-Low-Latency Decode Roadmap for DeepSeek V4.1 Flash on Ascend 950 (TP8-MoE, Pluggable MegaKernel Backend & Reusable Primitives)
  - 说明：Motivation. While 24571 establishes the high-吞吐 分离式预填充/解码 (PD) performance baseline for DeepSeek V4.1 Flash on Ascend 950 (8-node DP64/EP64/TP1 , per-device BS = 8–256 , 128K context), interactive, coding, and age
- [Issue #28684](https://github.com/vllm-project/vllm-ascend/issues/28684) 进行中
  - 中文：[Bug] DeepSeek V4.1 Flash W4A8 startup failed with weight_nz_mode=2 after #26410 on v0.34.0 (161002)
  - 原文：[Bug]: DeepSeek V4.1 Flash W4A8 startup failed with weight_nz_mode=2 after #26410 on v0.34.0 (161002)
  - 说明：On releases/v0.34.0 after 26410, DeepSeek V4.1 Flash W4A8 with 权重 nz mode=2 failed during 预填充 显存 profiling and 解码 warmup. Both sides stopped before 服务 requests. Branch status: 27300 reverted 26410 in 3ebc8d9bb on Decemb
- [PR #28661](https://github.com/vllm-project/vllm-ascend/pull/28661) 进行中
  - 中文：[BugFix][Model] 新增 opt-in non-BOS expert guard for DeepSeek-V4.1
  - 原文：[BugFix][Model] Add opt-in non-BOS expert guard for DeepSeek-V4.1
  - 说明：Problem : DeepSeek-V4.1-Flash-1214 exhibits a 检查点-level MoE 路由 defect across 19 layers ( L15 – L37 , 22 BOS-spine experts whose gate.bias peaks up to +37.75 on L37 E290 ). On short ( < 64 tokens) or low-entropy prompts (such a
- [PR #28420](https://github.com/vllm-project/vllm-ascend/pull/28420) 已合并
  - 中文：[Doc] Clarify SWA replay flag compatibility for DeepSeek-V4.1-Flash
  - 说明：Fixes 21208. The DeepSeek-V4.1-Flash guide covers a model available since v0.30.0rc1, but the launch examples track main . Readers using an older image can encounter unrecognized arguments when they copy a command that sets an SWA replay fl
- [PR #28639](https://github.com/vllm-project/vllm-ascend/pull/28639) 进行中
  - 中文：新增 DeepSeek-V4.1-Flash W4A8 A2 1P1D 夜间 SIT case
  - 原文：Add DeepSeek-V4.1-Flash W4A8 A2 1P1D Nightly SIT case
  - 说明：新增 a 夜间 SIT case for DeepSeek-V4.1-Flash W4A8 on two Atlas 800I A2 nodes and register it in the 夜间 schedule. - Purpose : cover the published Recipe preset ascend a2 w4a8 pd (1P1D: 预填充 DP2/TP1/PCP4 on node 0 + 解码 DP8/TP1 o
- [PR #28633](https://github.com/vllm-project/vllm-ascend/pull/28633) 进行中
  - 中文：[Doc][v0.34.0] Use MultiConnector for A3 预填充 kv-transfer-配置 in DeepSeek-V4.1-Flash
  - 原文：[Doc][v0.34.0] Use MultiConnector for A3 Prefill kv-transfer-config in DeepSeek-V4.1-Flash
  - 说明：In Section 5.2.1.2 (Start the 预填充 Node, A3 series), the 预填充 --kv-transfer-配置 still uses a single MooncakeConnectorV2 . 更新 it to the tested MultiConnector 配置 that combines MooncakeHybridConnector for 预填充-to-Dec
- [PR #28604](https://github.com/vllm-project/vllm-ascend/pull/28604) 已合并
  - 中文：[Doc] Translated Doc files 2026-12-26
  - 说明：Auto-Translation Summary Translated 20 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/developer guide/contribution/index.po</code - <code /home/runner/ work/vllm-a
- [PR #28608](https://github.com/vllm-project/vllm-ascend/pull/28608) 进行中
  - 中文：[Refactor] 支持 CANN-delivered mHC and packed 注意力 for DeepSeek-V4.1
  - 原文：[Refactor] Support CANN-delivered mHC and packed attention for DeepSeek-V4.1
  - 说明：Purpose: DeepSeek-V4.1 needs to consume the CANN-delivered mHC and packed mixed-quant 注意力 contracts while keeping every existing hardware profile on its current path. The change belongs in vllm-ascend because it selects Ascend operato
- [PR #28435](https://github.com/vllm-project/vllm-ascend/pull/28435) 已关闭
  - 中文：[Doc] Translated Doc files 2026-12-25
  - 说明：Auto-Translation Summary Translated 32 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-benchmarks/vllm-benchmarks/docs/source/locale/zh CN/LC MESSAGES/community/slash-commands.po</code - <code /home/runner/ work/vllm-ben
- [PR #28434](https://github.com/vllm-project/vllm-ascend/pull/28434) 已合并
  - 中文：[Doc] Translated Doc files 2026-12-25
  - 说明：Auto-Translation Summary Translated 20 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/developer guide/contribution/dependency version management.po</code - <code /
- [PR #28600](https://github.com/vllm-project/vllm-ascend/pull/28600) 已合并
  - 中文：[Doc] 更新 DeepSeek-V4.1-Flash 28-Cube-core Ascend 950 guidance to use preview image
  - 原文：[Doc] Update DeepSeek-V4.1-Flash 28-Cube-core Ascend 950 guidance to use preview image
  - 说明：Adds a !!! note under Section 4.1 ( 4.1 Docker Image Installation - 950DT&950PR products tab) in docs/source/tutorials/models/DeepSeek-V4.1-Flash.md providing the openEuler preview SWR images for Ascend 950 NPUs with 28 Cube cores (date-f
- [PR #28601](https://github.com/vllm-project/vllm-ascend/pull/28601) 已合并
  - 中文：[Doc][v0.35.0rc] 更新 DeepSeek-V4.1-Flash 28-Cube-core Ascend 950 guidance to use preview image
  - 原文：[Doc][v0.35.0rc] Update DeepSeek-V4.1-Flash 28-Cube-core Ascend 950 guidance to use preview image
  - 说明：Adds a !!! note under Section 4.1 ( 4.1 Docker Image Installation - 950DT&950PR products tab) in docs/source/tutorials/models/DeepSeek-V4.1-Flash.md on releases/v0.35.0rc providing the openEuler preview SWR images for Ascend 950 NPUs with
- [PR #28585](https://github.com/vllm-project/vllm-ascend/pull/28585) 草稿
  - 中文：[Doc][v0.35.0rc] Clarify DeepSeek-V4.1-Flash DP8 setup for Ascend 950 with 28 Cube cores
  - 说明：Section 5.1.2 now points readers using the v0.35.0rc1-a5 container on NPUs with 28 Cube cores to the v0.34.0rc1 950DT DP8 reference configurations for non-池化 and Memcache deployments. The 36-core patch instructions, benchmark settings

#### 2026-12-25

- [Issue #28523](https://github.com/vllm-project/vllm-ascend/issues/28523) 进行中
  - 中文：[Bug] DeepSeek V4.1 first request times out after 107024 during PIECEWISE static 内核 collection
  - 原文：[Bug]: DeepSeek V4.1 first request times out after 107024 during PIECEWISE static kernel collection
- [PR #28149](https://github.com/vllm-project/vllm-ascend/pull/28149) 已合并
  - 中文：[Doc] Normalize terminology and 修复 broken anchor links in model tutorials
  - 原文：[Doc] Normalize terminology and fix broken anchor links in model tutorials
  - 说明：This PR is a documentation-only cleanup across five model tutorial pages under docs/source/tutorials/models/ (DeepSeek-V4-Flash, DeepSeek-V4.1-Flash, HY4-Flash, Qwen3.5-27B-Qwen3.6-27B, Qwen3.8-Flash-Next). It unifies terminology and fixes
- [Issue #28482](https://github.com/vllm-project/vllm-ascend/issues/28482) 进行中
  - 中文：[RFC] Replace DeepSeek V4.1 custom _C_ascend operators with CANN ops-transformer operators
  - 原文：[RFC]: Replace DeepSeek V4.1 custom _C_ascend operators with CANN ops-transformer operators
  - 说明：Motivation. DeepSeek V4.1 on vllm-ascend currently carries three groups of custom operators registered under torch.ops. C ascend whose functionality now overlaps with operators in cann/ops-transformer : Current 自定义算子 Call site CANN ops-
- [Issue #28480](https://github.com/vllm-project/vllm-ascend/issues/28480) 进行中
  - 中文：[RFC] 优化 HcPostPreNorm for DeepSeek V4.1 Flash 解码 in disaggregated PD on Ascend A2/A3
  - 原文：[RFC]: Optimize HcPostPreNorm for DeepSeek V4.1 Flash decode in disaggregated PD on Ascend A2/A3
  - 说明：Motivation This is a follow-up to 23403. In a 1P1D 解码-only benchmark with 128K input tokens, 1K output tokens and a 20 ms/token TPOT limit , an earlier revision of 23403 reduced output token 吞吐 by 3%–10% relative to the 拆分 ba
- [PR #28467](https://github.com/vllm-project/vllm-ascend/pull/28467) 进行中
  - 中文：[Test] 新增 DeepSeek-V4.1-Flash-w4a8 A3 two-node PD memcache KV pool case
  - 原文：[Test] Add DeepSeek-V4.1-Flash-w4a8 A3 two-node PD memcache KV pool case
  - 说明：It adds the A3 two-node PD KV-pool 夜间用例 for DeepSeek-V4.1-Flash-w4a8 with the memcache backend, keeping only the logic 必填 by that case. - 新增 DeepSeek-V4.1-Flash-w4a8-PD-memcache to .github/workflows/configs/夜间 配置.yam
- [PR #28454](https://github.com/vllm-project/vllm-ascend/pull/28454) 进行中
  - 中文：[Feature][SpecDecode] 支持 DeepSeek-V4.1 tree 投机解码
  - 原文：[Feature][SpecDecode] Support DeepSeek-V4.1 tree speculative decoding
  - 说明：Adds clean-room zero-copy DSpark tree 投机解码 for DeepSeek-V4.1 on Ascend A5 ( Ascend950PR 958d , Model Runner V2) together with A5 CANNBot-DSL and Triton 融合 内核 , while preserving 100% upstream 注意力 parity and zero
- [PR #28384](https://github.com/vllm-project/vllm-ascend/pull/28384) 已合并
  - 中文：[v0.34.0][Doc] Translated Doc files 2026-12-25
  - 说明：Auto-Translation Summary Translated 16 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tutorials/models/DeepSeek-V4.1-Flash.po</code - <code /home/runner/ work/vllm
- [PR #28378](https://github.com/vllm-project/vllm-ascend/pull/28378) 已合并
  - 中文：[v0.35.0rc][Doc] Translated Doc files 2026-12-25
  - 说明：Auto-Translation Summary Translated 4 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/developer guide/contribution/ci.po</code - <code /home/runner/ work/vllm-ascen
- [PR #28367](https://github.com/vllm-project/vllm-ascend/pull/28367) 进行中
  - 中文：[Doc][v0.34.0] Drop A2 draft-model enforce_eager from DeepSeek-V4.1-Flash examples
  - 说明：Backport of 28366 to releases/v0.34.0 . Purpose The A2 DSpark examples still pass "enforce eager":true inside --投机-配置 . In vllm ascend/worker/v2/spec 解码/dspark/speculator.py , init cudagraph manager() turns a truthy enforce
- [PR #28366](https://github.com/vllm-project/vllm-ascend/pull/28366) 进行中
  - 中文：[Doc] Drop A2 draft-model enforce_eager from DeepSeek-V4.1-Flash examples
  - 说明：Purpose The A2 DSpark examples still pass "enforce eager":true inside --投机-配置 . In vllm ascend/worker/v2/spec 解码/dspark/speculator.py , init cudagraph manager() turns a truthy enforce eager into CUDAGraphMode.NONE , so the

#### 2026-12-24

- [Issue #28334](https://github.com/vllm-project/vllm-ascend/issues/28334) 进行中
  - 中文：[Doc][Recipe] ascend_a3_w4a8_colocated unnecessarily disables SWA bounded replay on A3 single-node DP4/TP4
  - 说明：The ascend a3 w4a8 colocated recipe for DeepSeek-V4.1-Flash on A3 (single node, DP4/TP4, W4A8 1214) passes --no-swa-bounded-replay . The same flag appears in the single-node colocated example of the model tutorial (§5.1). A3 单机混部的 ascend a3
- [PR #28289](https://github.com/vllm-project/vllm-ascend/pull/28289) 进行中
  - 中文：[BugFix][RLHF] 修复 DeepSeek-V4.1 MXFP8 权重 reloads and 新增 E2E coverage
  - 原文：[BugFix][RLHF] Fix DeepSeek-V4.1 MXFP8 weight reloads and add E2E coverage
  - 说明：This follow-up adds reduced DeepSeek-V4.1 Flash W8A8 MXFP8 权重-更新 coverage and fixes the DeepSeek-specific paths that prevented correct online reloads on Ascend 950. 22941 is already merged; this branch was rebased after it landed an
- [PR #28128](https://github.com/vllm-project/vllm-ascend/pull/28128) 已合并
  - 中文：[Doc][Recipe] 补充文档 DSpark benchmarking on A3 for DeepSeek-V4.1-Flash
  - 原文：[Doc][Recipe] Document DSpark benchmarking on A3 for DeepSeek-V4.1-Flash
  - 说明：Explain how to set the target mean acceptance length with synthetic acceptance length to 减少 performance fluctuations in DeepSeek-V4.1-Flash A3 W4A8 benchmarks. Warn against using synthetic mode for normal inference or 精度 tests. Th
- [PR #28106](https://github.com/vllm-project/vllm-ascend/pull/28106) 已合并
  - 中文：[v0.35.0rc][Doc] Translated Doc files 2026-12-24
  - 说明：Auto-Translation Summary Translated 1 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tutorials/models/DeepSeek-V4.1-Flash.po</code --- Workflow run - vLLM main:
- [PR #28124](https://github.com/vllm-project/vllm-ascend/pull/28124) 已合并
  - 中文：[Doc][Recipe] 移除 950DT PCP, wide-EP, and pool presets from DeepSeek-V4.1-Flash
  - 原文：[Doc][Recipe] Remove 950DT PCP, wide-EP, and pool presets from DeepSeek-V4.1-Flash
  - 说明：移除 the remaining 950DT PCP/wide-EP recipe options and the thinly documented KV-pool presets from the DeepSeek-V4.1-Flash overlay: - ascend a5 pd extensions 1214 ( PCP8 预填充 or two-host DP16 解码 ) and its 共享 pcp8 / wide ep poin
- [Issue #28231](https://github.com/vllm-project/vllm-ascend/issues/28231) 进行中
  - 中文：[Bug] Startup 崩溃 in aclnnMatmulReduceScatterV2 when FlashComm SP is 启用 on DeepSeek-V4.1 （image:vllm-ascend:v0.35.0rc1-openeuler）— the 融合 MMRS op cannot allocate AI CPU (KFC) comm resources
  - 原文：[Bug]: Startup crash in aclnnMatmulReduceScatterV2 when FlashComm SP is enabled on DeepSeek-V4.1 （image:vllm-ascend:v0.35.0rc1-openeuler）— the fused MMRS op cannot allocate AI CPU (KFC) comm resources
- [PR #28126](https://github.com/vllm-project/vllm-ascend/pull/28126) 已合并
  - 中文：[Doc] 补充文档 DSpark benchmarking on A3 for DeepSeek-V4.1-Flash
  - 原文：[Doc] Document DSpark benchmarking on A3 for DeepSeek-V4.1-Flash
  - 说明：补充文档 an optional 修复 DSpark acceptance rate to 减少 performance fluctuations in DeepSeek-V4.1-Flash A3 W4A8 performance tests. The example applies only to the 解码 node in direct PD and Memcache pool deployments. Default launch se
- [PR #28127](https://github.com/vllm-project/vllm-ascend/pull/28127) 已合并
  - 中文：[Doc] 补充文档 DSpark benchmarking on A3 for DeepSeek-V4.1-Flash in v0.34.0rc
  - 原文：[Doc] Document DSpark benchmarking on A3 for DeepSeek-V4.1-Flash in v0.34.0rc
  - 说明：补充文档 an optional 修复 DSpark acceptance rate to 减少 performance fluctuations in DeepSeek-V4.1-Flash A3 W4A8 performance tests. The example applies only to the 解码 node in direct PD and Memcache pool deployments. Default launch se
- [PR #28173](https://github.com/vllm-project/vllm-ascend/pull/28173) 进行中
  - 中文：[Performance][DeepSeek V4.1] Batch 共享 MXFP8 Engram lookups on CPU for large eager steps
  - 原文：[Performance][DeepSeek V4.1] Batch shared MXFP8 Engram lookups on CPU for large eager steps
  - 说明：Large prefills can spend substantial time reading scattered quantized rows over host UVA. This opt-in path batches those reads on the CPU for local DP-共享 DeepSeek V4.1 Engram tables. It 拷贝 all layer hashes to the host in one blockin
- [PR #28163](https://github.com/vllm-project/vllm-ascend/pull/28163) 草稿
  - 中文：[Feature][Engram] 新增 Mooncake CPU 卸载 for DeepSeek V4.1
  - 原文：[Feature][Engram] Add Mooncake CPU offload for DeepSeek V4.1
  - 说明：启用 DeepSeek V4.1 inference workers to share immutable Engram 权重 in CPU DRAM through Mooncake 6039 at c4d7a43e. This revision supersedes the earlier experimental BM/HBM implementation. Hardware validation is pending. The adapter req
- [PR #28157](https://github.com/vllm-project/vllm-ascend/pull/28157) 已合并
  - 中文：[Doc] Translated Doc files 2026-12-24
  - 说明：Auto-Translation Summary Translated 3 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/developer guide/contribution/ci.po</code - <code /home/runner/ work/vllm-ascen
- [PR #28035](https://github.com/vllm-project/vllm-ascend/pull/28035) 已合并
  - 中文：[Doc][v0.35.0rc] Explain DeepSeek V4.1 Flash benchmark settings and Ascend 950 compatibility
  - 说明：Section 5.1 now groups two topics under Highlights . - 5.1.1 修复 Acceptance Length and Peak-to-Mean Load Ratio explains how 修复 targets 减少 run-to-run variation and make performance measurements more reproducible. Production traffic
- [PR #28045](https://github.com/vllm-project/vllm-ascend/pull/28045) 已合并
  - 中文：[Doc] Explain DeepSeek V4.1 Flash benchmark settings and Ascend 950 compatibility
  - 说明：Section 5.1 now groups two topics under Highlights . - 5.1.1 修复 Acceptance Length and Peak-to-Mean Load Ratio explains how 修复 targets 减少 run-to-run variation and make performance measurements more reproducible. Production traffic
- [PR #28104](https://github.com/vllm-project/vllm-ascend/pull/28104) 已合并
  - 中文：[Doc] Translated Doc files 2026-12-24
  - 说明：Auto-Translation Summary Translated 4 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tutorials/models/DeepSeek-V4.1-Flash.po</code - <code /home/runner/ work/vllm-
- [PR #28087](https://github.com/vllm-project/vllm-ascend/pull/28087) 已合并
  - 中文：[Doc] Translated Doc files 2026-12-24
  - 说明：Auto-Translation Summary Translated 34 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/slash-commands.po</code - <code /home/runner/ work/vllm-ascend/vllm
- [PR #28066](https://github.com/vllm-project/vllm-ascend/pull/28066) 已合并
  - 中文：[v0.35.0rc][Doc] Translated Doc files 2026-12-23
  - 说明：Auto-Translation Summary Translated 7 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/developer guide/contribution/ci.po</code - <code /home/runner/ work/vllm-ascen
- [PR #28065](https://github.com/vllm-project/vllm-ascend/pull/28065) 已合并
  - 中文：[v0.34.0][Doc] Translated Doc files 2026-12-23
  - 说明：Auto-Translation Summary Translated 8 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/slash-commands.po</code - <code /home/runner/ work/vllm-ascend/vllm-
- [PR #28084](https://github.com/vllm-project/vllm-ascend/pull/28084) 进行中
  - 中文：[Doc] Use mmc-meta.conf for Memcache MetaService 配置 in DeepSeek-V4.1-Flash guide
  - 原文：[Doc] Use mmc-meta.conf for Memcache MetaService config in DeepSeek-V4.1-Flash guide
  - 说明：The DeepSeek-V4.1-Flash guide calls the Memcache MetaService 配置 file meta.conf in three places (5.4.1.1, 5.4.2, and 5.4.3.1), while the memcache-hybrid package ships memcache hybrid/配置/mmc-meta.conf and the Memcache backend g

#### 2026-12-23

- [PR #28019](https://github.com/vllm-project/vllm-ascend/pull/28019) 已合并
  - 中文：[Doc][v0.35.0rc] 禁用 DSpark draft EPLB in DeepSeek V4.1 Flash A3 预填充 examples
  - 原文：[Doc][v0.35.0rc] Disable DSpark draft EPLB in DeepSeek V4.1 Flash A3 Prefill examples
  - 说明：Set "draft 启用 eplb": false in the two A3 series 预填充 commands for DeepSeek V4.1 Flash. Both commands use --启用-eplb and --eplb-配置 . This keeps expert load balancing 启用 for the target model while disabling it for the DSpar
- [PR #28018](https://github.com/vllm-project/vllm-ascend/pull/28018) 草稿
  - 中文：[Doc] 禁用 DSpark draft EPLB in DeepSeek V4.1 Flash 预填充 examples
  - 原文：[Doc] Disable DSpark draft EPLB in DeepSeek V4.1 Flash Prefill examples
  - 说明：Set draft 启用 eplb to false in the four DeepSeek V4.1 Flash 预填充 commands that already use both --启用-eplb and --eplb-配置 . This keeps expert load balancing 启用 for the target model and disables it for the DSpark draft. The
- [Issue #27993](https://github.com/vllm-project/vllm-ascend/issues/27993) 进行中
  - 中文：[Doc][Recipe] ascend_a3_w4a8_colocated: missing HCCL NIC env vars cause hcclGetRootInfo error 19 on A3
  - 说明：The ascend a3 w4a8 colocated preset for DeepSeek-V4.1-Flash ( strategy=single node dep , nodes=1 ) does not mention the HCCL NIC environment variables anywhere. On Atlas A3 hosts whose RoCE NICs are down, the engine crashes within seconds o
- [PR #23034](https://github.com/vllm-project/vllm-ascend/pull/23034) 已关闭
  - 中文：[Model][A5] Adapt DeepSeek-V4.1 for HiSparse selective KV 卸载
  - 原文：[Model][A5] Adapt DeepSeek-V4.1 for HiSparse selective KV offload
  - 说明：Adapt DeepSeek-V4.1 (A5 MXFP4 packed KV + C2 compressed long-KV + 拆分/folded 索引器) to the common HiSparse selective KV 卸载 data plane: - Selective source grouping & spec resolution ( vllm ascend/models/deepseek v41/hisparse.py , kv
- [Issue #27988](https://github.com/vllm-project/vllm-ascend/issues/27988) 进行中
  - 中文：[Bug][Recipe] 910B PD ascend_a2_memcache_pool: intermittent AllocDramMem (hybm) failure on first 解码 launch kills all 8 ranks
  - 原文：[Bug][Recipe] 910B PD ascend_a2_memcache_pool: intermittent AllocDramMem (hybm) failure on first decode launch kills all 8 ranks
  - 说明：On a 2-node 910B PD-disaggregation deployment of DeepSeek-V4.1-Flash (recipe preset ascend a2 memcache pool , point=dram , pool mode=new , MooncakeV2 + AscendStore connectors), the first launch of the 解码 role failed during per-worker DR
- [PR #27973](https://github.com/vllm-project/vllm-ascend/pull/27973) 已合并
  - 中文：[Doc][v0.35.0rc] Set DeepSeek V4.1 Flash A3 1P1D 权重 NZ mode to 1
  - 原文：[Doc][v0.35.0rc] Set DeepSeek V4.1 Flash A3 1P1D weight NZ mode to 1
  - 说明：Set 权重 nz mode to 1 in the 预填充 and 解码 examples for DeepSeek-V4.1-Flash on A3. This covers standard 1P1D and 1P1D with the Memcache KV 缓存 pool. Keep the English guidance and Chinese translation in sync with the examples. Mode
- [PR #24460](https://github.com/vllm-project/vllm-ascend/pull/24460) 已关闭
  - 中文：[Performance][Triton] 跨 KV 组的批量 DeepSeek V4.1 打包缓存槽映射
  - 原文：[Performance][Triton] Batch DeepSeek V4.1 packed-cache slot mapping across KV groups
  - 说明：On Ascend 950 (A5), DeepSeek V4.1 runs with multiple homogeneous packed-缓存 KV groups (for example, 10 physical SWA groups on the 40-layer layout). In build attn 元数据 , AscendDSAV41MetadataBuilder. build 缓存 slots currently launches
- [PR #27836](https://github.com/vllm-project/vllm-ascend/pull/27836) 已合并
  - 中文：[Doc][Recipe] Consolidate 950DT DP8 presets for DeepSeek-V4.1-Flash FP8 (1214)
  - 说明：The Ascend 950DT recipe offered two sets of DP8/TP1 presets for DeepSeek-V4.1-Flash FP8 (1214). Users had to choose between entries with the same hardware and topology. - Use the 更新 launch settings in the standard 1P1D and Memcache pre
- [PR #27855](https://github.com/vllm-project/vllm-ascend/pull/27855) 已合并
  - 中文：[Doc] Unify DeepSeek-V4.1-Flash deployment on 950DT and 950PR
  - 说明：The tutorial lists two sets of DP8 commands for the same 检查点 and hardware. This change follows the preset consolidation in 27836. - Make the optimized DP8 templates the default for DeepSeek-V4.1-Flash-1214 1P1D and three-tier Memcach
- [PR #27859](https://github.com/vllm-project/vllm-ascend/pull/27859) 已合并
  - 中文：[Doc][v0.34.0] 更新 A3 支持 matrix and PD timeout for DeepSeek-V4.1-Flash
  - 原文：[Doc][v0.34.0] Update A3 support matrix and PD timeout for DeepSeek-V4.1-Flash
  - 说明：更新 the A3 feature matrix for DeepSeek-V4.1-Flash-1017 to match the release tutorial. Mark EPLB and SSD 缓存 with Memcache as supported (✅). The 共享 A2/A3 tab scopes feature status to A3. Mooncake SSD and LM head TP remain 🟡. Set
- [PR #27891](https://github.com/vllm-project/vllm-ascend/pull/27891) 已合并
  - 中文：[Doc] 更新 A3 支持 matrix and PD timeout for DeepSeek-V4.1-Flash
  - 原文：[Doc] Update A3 support matrix and PD timeout for DeepSeek-V4.1-Flash
  - 说明：This is the main counterpart of 27859 for DeepSeek-V4.1-Flash on A3. - Mark EPLB and Memcache SSD 池化 as supported in the multimodal model matrix. The A3 tutorial already covers EPLB and SSD 池化. Fine-grained LM head TP and Mooncake
- [PR #27856](https://github.com/vllm-project/vllm-ascend/pull/27856) 已合并
  - 中文：[Doc][v0.35.0rc] Unify DeepSeek-V4.1-Flash deployment on 950DT and 950PR
  - 说明：The tutorial lists two sets of DP8 commands for the same 检查点 and hardware. This change follows the preset consolidation in 27836. - Make the optimized DP8 templates the default for DeepSeek-V4.1-Flash-1214 1P1D and three-tier Memcach
- [PR #27896](https://github.com/vllm-project/vllm-ascend/pull/27896) 草稿
  - 中文：[Performance][DeepSeek-V4.1] Reuse the HBM Engram gate for large unrotated 预填充 batches
  - 原文：[Performance][DeepSeek-V4.1] Reuse the HBM Engram gate for large unrotated prefill batches
  - 说明：Part of 27894. The HBM Engram gate already serves the packed lookup path. For plain head-sharded FP8 HBM tables, build its derived 权重 once after 加载 the model and reuse it for contiguous BF16 batches of at least 8192 tokens with fou
- [PR #27895](https://github.com/vllm-project/vllm-ascend/pull/27895) 草稿
  - 中文：[Performance][DeepSeek-V4.1] Use low latency MegaMoE for short bounded decoder replay
  - 说明：Part of 27894. A KV producer with an 8192-token 预填充 budget can process a much smaller decoder tail. Use the maximum padded row count from the existing CPU DP reduction inside the replay forward context. For TP1 with matching DP and EP g
- [Issue #27894](https://github.com/vllm-project/vllm-ascend/issues/27894) 进行中
  - 中文：[Performance] 减少 DeepSeek V4.1 Flash 预填充 overhead in Engram, FlashMLA and decoder replay
  - 原文：[Performance]: Reduce DeepSeek V4.1 Flash prefill overhead in Engram, FlashMLA and decoder replay
  - 说明：Proposal to 改进 performance I measured three sources of overhead in DeepSeek V4.1 Flash 预填充. This tracks follow-up work for 24571. I checked the corresponding paths on main at a402d0949. Plain head-sharded Engram lookup still uses t
- [PR #27864](https://github.com/vllm-project/vllm-ascend/pull/27864) 草稿
  - 中文：[feature] 支持 pcp+dcp for deepseek v4.1 flash on P/D for A3
  - 原文：[feature] support pcp+dcp for deepseek v4.1 flash on P/D for A3
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [PR #27796](https://github.com/vllm-project/vllm-ascend/pull/27796) 已合并
  - 中文：[Doc] Clarify that 950PR and 950DT share the DeepSeek-V4.1-Flash single-node 配置
  - 原文：[Doc] Clarify that 950PR and 950DT share the DeepSeek-V4.1-Flash single-node configuration
  - 说明：The 950DT products tab in Section 5.1 of the DeepSeek-V4.1-Flash guide can make readers think that 950PR needs a different launch command. 重命名 the tab to 950 products and state inside it that 950PR and 950DT use the same 配置 fo
- [PR #27797](https://github.com/vllm-project/vllm-ascend/pull/27797) 已合并
  - 中文：[Doc][v0.34.0] Clarify that 950PR and 950DT share the DeepSeek-V4.1-Flash single-node 配置
  - 原文：[Doc][v0.34.0] Clarify that 950PR and 950DT share the DeepSeek-V4.1-Flash single-node configuration
  - 说明：The 950DT products tab in Section 5.1 of the DeepSeek-V4.1-Flash guide can make readers think that 950PR needs a different launch command. 重命名 the tab to 950 products and state inside it that 950PR and 950DT use the same 配置 fo
- [PR #27842](https://github.com/vllm-project/vllm-ascend/pull/27842) 进行中
  - 中文：[Doc] Clarify A2 single-node deployment is unavailable in DeepSeek-V4.1-Flash guide
  - 说明：Issue 19965 reported that Section 3 states the A2 series uses two Atlas 800I A2 servers, while Section 5 had no A2 预填充/解码 deployment. The A2 deployment recipes are now present in Section 5.2 (two-node 1P1D PD) and Section 5.4 (two-n
- [PR #27408](https://github.com/vllm-project/vllm-ascend/pull/27408) 已合并
  - 中文：[Performance][DeepSeek-V4.1] Bound paged MQA row specializations and warm them before 服务
  - 原文：[Performance][DeepSeek-V4.1] Bound paged MQA row specializations and warm them before serving
  - 说明：One hour of chunked 预填充 produced 5,610 new paged mqa rows 内核 binaries. Retaining the 缓存 still leaves new chunk shapes exposed to first-use compilation. This operator serves the DeepSeek V4.1 paged MQA 索引器 in models/deepseek v

#### 2026-12-22

- [Issue #27804](https://github.com/vllm-project/vllm-ascend/issues/27804) 进行中
  - 中文：[Doc][Recipe] ascend_a3_memcache preset: --device /dev/loop0 breaks container creation on fresh A3 hosts
  - 说明：The ascend a3 memcache dp16 preset for DeepSeek-V4.1-Flash passes --device /dev/loop0 in the docker run command for both the 预填充 and 解码 roles. DeepSeek-V4.1-Flash 的 ascend a3 memcache dp16 preset 在 预填充 和 解码 两个角色的 docker run
- [PR #27802](https://github.com/vllm-project/vllm-ascend/pull/27802) 草稿
  - 中文：[Feature][DeepSeek-V4.1] 支持 producer DCP and SWA bounded replay with PP on Ascend 950
  - 原文：[Feature][DeepSeek-V4.1] Support producer DCP and SWA bounded replay with PP on Ascend 950
  - 说明：DeepSeek V4.1 already supports producer DCP and pipeline parallelism separately. With both 启用 the platform rejected the topology, and the decoder replay adapter also disabled replay. - Allow PP for a producer with TP=1 and PCP=DCP. Kee
- [PR #27792](https://github.com/vllm-project/vllm-ascend/pull/27792) 已合并
  - 中文：[Doc][Recipe] Set the HCCL execution timeout for DeepSeek-V4.1-Flash A3 W4A8 PD and Memcache
  - 说明：The A3 W4A8 examples for DeepSeek-V4.1-Flash leave HCCL execution timeouts to the environment. The engine readiness timeout controls a different wait. Set HCCL EXEC TIMEOUT=3600 for both 预填充 and 解码 in direct 1P1D and Memcache so all
- [PR #27795](https://github.com/vllm-project/vllm-ascend/pull/27795) 进行中
  - 中文：[Refactor][DeepSeek-V4.1] Pass replay boundaries only to SWA 元数据 builders
  - 原文：[Refactor][DeepSeek-V4.1] Pass replay boundaries only to SWA metadata builders
  - 说明：DeepSeek V4.1 used to put replay start on every 缓存 group's AscendCommonAttentionMetadata . Only sliding-window 注意力 (SWA) needs that visibility boundary. The builder keyword replay start also had a separate meaning in the default de
- [PR #27785](https://github.com/vllm-project/vllm-ascend/pull/27785) 已合并
  - 中文：[Doc][Recipe] 对齐 DeepSeek-V4.1-Flash A3 W4A8 PD and Memcache with v0.34.0rc
  - 原文：[Doc][Recipe] Align DeepSeek-V4.1-Flash A3 W4A8 PD and Memcache with v0.34.0rc
  - 说明：The A3 W4A8 presets for DeepSeek-V4.1-Flash still point to an older revision and the DP16 links lead to the wrong subsection. This follows the v0.34.0rc tutorial for 1P1D, Memcache and DP16 预填充. - Drop the inherited VLLM DEEP GEMM WARMU
- [Issue #22596](https://github.com/vllm-project/vllm-ascend/issues/22596) 已关闭
  - 中文：[Bug]：在 Ascend 950DT 上为 DeepSeek-V4.1-Flash 进行 FULL_DECODE_ONLY ACL 图重放时，QuantSparseLightningIndexer（MIX 内核）发生陷阱
  - 原文：[Bug]: QuantSparseLightningIndexer (MIX kernel) traps under FULL_DECODE_ONLY ACL Graph replay for DeepSeek-V4.1-Flash on Ascend 950DT
- [PR #27175](https://github.com/vllm-project/vllm-ascend/pull/27175) 已合并
  - 中文：[精选][releases/v0.35.0rc][BugFix] 在 CANN MegaMoe 处于活动状态时，保持 GEMM+ReduceScatter 融合关闭（来自 #25880）
  - 原文：[Cherry-pick][releases/v0.35.0rc][BugFix] Keep GEMM+ReduceScatter fusions off while CANN MegaMoe is active (from #25880)
  - 说明：With 启用 融合 mc2=2 (CANN MegaMoe) on A2×8, DeepSeek-V4.1-Flash W4A8, TP8+EP8, the engine aborts on the first 预填充 whose token count falls in [256, 16384): Prefills below 256 tokens and 启用 融合 mc2=0/1 are unaffected. 🔍 Root Ca
- [Issue #24413](https://github.com/vllm-project/vllm-ascend/issues/24413) 已关闭
  - 中文：[Doc] DeepSeek-V4.1-Flash: memcache_standalone.py init result is buried by verbose logs
  - 原文：[Doc]: DeepSeek-V4.1-Flash: memcache_standalone.py init result is buried by verbose logs
  - 说明：📚 The doc issue Affected page / source - Source: docs/source/tutorials/models/DeepSeek-V4.1-Flash.md , section 5.3.2.1 Start the 预填充 and 解码 Nodes with 池化 (the memcache standalone.py snippet, around lines 2248-2273). - The same
- [PR #27677](https://github.com/vllm-project/vllm-ascend/pull/27677) 已合并
  - 中文：[Doc] Translated Doc files 2026-12-22
  - 说明：Auto-Translation Summary Translated 47 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/slash-commands.po</code - <code /home/runner/ work/vllm-ascend/vllm
- [PR #27654](https://github.com/vllm-project/vllm-ascend/pull/27654) 已合并
  - 中文：[v0.35.0rc][Doc] Translated Doc files 2026-12-22
  - 说明：Auto-Translation Summary Translated 12 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/slash-commands.po</code - <code /home/runner/ work/vllm-ascend/vllm
- [PR #27653](https://github.com/vllm-project/vllm-ascend/pull/27653) 已合并
  - 中文：[v0.34.0][Doc] Translated Doc files 2026-12-22
  - 说明：Auto-Translation Summary Translated 5 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tutorials/models/Kimi-K3.1-Pro.po</code - <code /home/runner/ work/vllm-ascend
- [PR #27690](https://github.com/vllm-project/vllm-ascend/pull/27690) 进行中
  - 中文：[CI] Pause A5 dual-node PD and gate multi-node Recipe runs
  - 说明：The Daily selector explicitly requested DeepSeek-V4.1-Flash-A5-PD . This bypassed the full-suite exclusion and started the dual-node Recipe before A5 dual-node PD was ready. - Comment out the DeepSeek entry and keep a5.multi node.test confi
- [PR #27513](https://github.com/vllm-project/vllm-ascend/pull/27513) 已合并
  - 中文：[BugFix][DeepSeek-V4.1] Use MQA for mixed eager 预填充 and 解码 batches
  - 原文：[BugFix][DeepSeek-V4.1] Use MQA for mixed eager prefill and decode batches
  - 说明：A single 解码 row alongside 预填充 could send the entire DeepSeek V4.1 batch through QLI/QSLI, triggering first-use compilation on one rank. This ports 27325 to main. Keep eligible eager batches with 预填充 on MQA and DeepSelect. Compar
- [PR #27623](https://github.com/vllm-project/vllm-ascend/pull/27623) 进行中
  - 中文：[Performance][DeepSeek V4.1][A2] Batch native 缓存 slot mappings in 解码 replay
  - 原文：[Performance][DeepSeek V4.1][A2] Batch native cache slot mappings in decode replay
  - 说明：On Ascend 910B3, for the tested 13-group native 缓存 layout: - Mapper 内核 launches: 13 → 2. - Mapper launch count reduction: 84.62%. - Maximum slot mapping speedup with the same BLOCK SIZE: 4.12x. - Maximum slot mapping speedup with ind
- [PR #27072](https://github.com/vllm-project/vllm-ascend/pull/27072) 已关闭
  - 中文：[BugFix][EPLB] 启用 EPLB for the DeepSeek-V4.1 DSpark draft model
  - 原文：[BugFix][EPLB] Enable EPLB for the DeepSeek-V4.1 DSpark draft model
  - 说明：vLLM decides whether a model is a mixture-of-experts model by checking num moe layers 0 before registering it with EPLB. The DeepSeek-V4.1 DSpark draft model never set that attribute, so it was silently skipped during registration and the f
- [Issue #24808](https://github.com/vllm-project/vllm-ascend/issues/24808) 已关闭
  - 中文：[Bug]：BF16 融合 MC2 使一个 DP 排名的对数概率取决于另一个排名的上一个请求（A3、EP32）
  - 原文：[Bug]: BF16 fused MC2 makes logprobs on one DP rank depend on the previous request on another rank (A3, EP32)
  - 说明：Your current environment - Two Atlas A3 nodes, 16 可见 NPU devices per node. DP4, local DP2, TP8, PP1, EP32. - DeepSeek-V4.1-Flash, fully dequantized BF16 检查点, 384 routed experts, top-6 路由. V2 model runner with batch invarian
- [PR #27583](https://github.com/vllm-project/vllm-ascend/pull/27583) 草稿
  - 中文：[Feature] 支持 DeepSeek V4.1 block-outermost KV 缓存 on A3 and A5
  - 原文：[Feature] Support DeepSeek V4.1 block-outermost KV cache on A3 and A5
  - 说明：This draft combines the A3 work in 27517 and the A5 FlashMLA work in 25727, adds native MLA on A5, and shares the placement and draft 元数据 code across both devices. DeepSeek V4.1 uses vLLM's planner for block-outermost KV storage with 1
- [PR #22624](https://github.com/vllm-project/vllm-ascend/pull/22624) 已关闭
  - 中文：[Refactor]对 DeepSeek V4.1 使用上游 KV 规划
  - 原文：[Refactor]use upstream KV planning for DeepSeek V4.1
  - 说明：Delegate V4.1 grouping, placement and capacity accounting to upstream vLLM with main128/SWA32 pages. Keep Ascend component views, strided 压缩器 rings and complete-page Mooncake transfers without extending upstream 缓存 descriptors. Va

#### 2026-12-21

- [Issue #27567](https://github.com/vllm-project/vllm-ascend/issues/27567) 进行中
  - 中文：[Performance][A2] DeepSeek-V4.1-Flash-1017 PD 分离场景 P 节点性能仅为 A3 同类配置约 0.2X，导致 PD 整体单卡吞吐仅为 A3 约 0.2X
  - 说明：Proposal to 改进 performance 环境说明 🐛 Describe the bug 在 A2 PD 分离部署下， DeepSeek-V4.1-Flash-1017-w4a8 的 P 节点性能明显偏低：在 AISBench 测试中，A2 P 节点单卡输入吞吐仅为 A3 同类配置的约 0.2X，导致 PD 整体单卡输出吞吐也只有 A3 的约 0.2X。 数据来自 vLLM-Ascend 0.34 RP4 版本总表1.3.xlsx 的 A2 she
- [PR #27531](https://github.com/vllm-project/vllm-ascend/pull/27531) 已合并
  - 中文：[Performance][v0.35.0rc][DeepSeek-V4.1] Bound paged MQA row specializations and warm them before 服务
  - 原文：[Performance][v0.35.0rc][DeepSeek-V4.1] Bound paged MQA row specializations and warm them before serving
  - 说明：Backport 27408 at 558ff8a0 to releases/v0.35.0rc . The five affected source, documentation and test files at 3588e9a277eb match the original pre-change files. The patch applies without changes. Variable 预填充 chunks 导致 repeated compil
- [PR #27060](https://github.com/vllm-project/vllm-ascend/pull/27060) 已合并
  - 中文：[Doc][配方] 为 DeepSeek-V4.1-Flash-1214 添加 950DT DeepInfer 预设
  - 原文：[Doc][Recipes] Add 950DT DeepInfer presets for DeepSeek-V4.1-Flash-1214
  - 说明：新增 separate direct and Memcache 1P1D presets for fp8 1214 based on 26734. Use the daily A5 image, DeepSelect and the role-specific MegaMoE backends. The pooled preset combines MooncakeConnectorV2 and AscendStoreConnector. By default, it re
- [PR #27059](https://github.com/vllm-project/vllm-ascend/pull/27059) 已合并
  - 中文：[Doc][v0.35.0rc] 文档 950DT DeepInfer，适用于 DeepSeek-V4.1-Flash
  - 原文：[Doc][v0.35.0rc] Document 950DT DeepInfer for DeepSeek-V4.1-Flash
  - 说明：Port 26734 to releases/v0.35.0rc. Include 检查点 selection, container prerequisites, direct 1P1D and Memcache instructions. Point readers to the matching release A5 build. The release tutor
- [PR #26734](https://github.com/vllm-project/vllm-ascend/pull/26734) 已合并
  - 中文：[Doc] 新增 950DT DeepInfer 1P1D and Memcache deployment for DeepSeek-V4.1-Flash
  - 原文：[Doc] Add 950DT DeepInfer 1P1D and Memcache deployment for DeepSeek-V4.1-Flash
  - 说明：新增 a dedicated 950DT DeepInfer tab to the DeepSeek-V4.1-Flash tutorial so users can follow the two-node deployment without mixing its 内核 settings with the existing 950DT examples. - Clarify that DeepSeek-V4.1-Flash has been supported s
- [PR #27325](https://github.com/vllm-project/vllm-ascend/pull/27325) 已合并
  - 中文：[BugFix][v0.35.0rc][DeepSeek-V4.1] Use MQA for mixed eager 预填充 and 解码 batches
  - 原文：[BugFix][v0.35.0rc][DeepSeek-V4.1] Use MQA for mixed eager prefill and decode batches
  - 说明：On Ascend 950 with --稀疏-索引器-topk-backend deep select , a single 解码 row alongside a long 预填充 chunk could send the entire DeepSeek V4.1 batch through QLI/QSLI, triggering first-use compilation on one rank. Use the existing MQA
- [PR #27548](https://github.com/vllm-project/vllm-ascend/pull/27548) 进行中
  - 中文：[Test] 新增 DeepSeek-V4.1-Flash BF16 A5 performance and dual-node 精度 coverage
  - 原文：[Test] Add DeepSeek-V4.1-Flash BF16 A5 performance and dual-node accuracy coverage
  - 说明：新增 the A5 coverage for DeepSeek-V4.1-Flash BF16, 拆分 out from 26988 so A5 and A3 cases can be reviewed and merged separately. The original PR is reduced to the A3-560T / A3 double-node cases. Cases in this PR: DeepSeek V41 Flash BF16 top
- [PR #27546](https://github.com/vllm-project/vllm-ascend/pull/27546) 草稿
  - 中文：[Feature][Engram] 新增 lossless INT8 host table compression on Ascend A2
  - 原文：[Feature][Engram] Add lossless INT8 host table compression on Ascend A2
  - 说明：Related to 27037, phase 1 of the roadmap. DeepSeek V4.1 currently registers 288 bytes per INT8 Engram row in host 显存. This PR adds an opt-in layout for compatible private Host/UVA tables on Ascend A2. It reduces each registered row to 2
- [PR #27536](https://github.com/vllm-project/vllm-ascend/pull/27536) 草稿
  - 中文：[Feature][MegaMoE] 新增 adaptive core selection for EP16 target 解码
  - 原文：[Feature][MegaMoE] Add adaptive core selection for EP16 target decode
  - 说明：The best MegaMoE core count can change with expert load. This draft adds opt-in selection among 20, 24 and 28 AI cores for DeepSeek V4.1 Flash target 解码 on Ascend 950DT. The draft model keeps its native 内核. - Capture a separate gra
- [PR #27460](https://github.com/vllm-project/vllm-ascend/pull/27460) 进行中
  - 中文：[Performance][Attention] Construct DeepSeek V4.1 PCP 注意力 元数据 directly
  - 原文：[Performance][Attention] Construct DeepSeek V4.1 PCP attention metadata directly
  - 说明：This PR reduces CPU overhead when constructing PCP 注意力 元数据 for DeepSeek V4.1. Previously, each 注意力 group first constructed an AscendDSAV41Metadata object. When global 缓存 元数据 was 必填, from local 元数据() itera
- [PR #27455](https://github.com/vllm-project/vllm-ascend/pull/27455) 进行中
  - 中文：[Performance][DeepSeek-V4.1] Use MQA for mixed eager 预填充 and 解码 on Ascend 950
  - 原文：[Performance][DeepSeek-V4.1] Use MQA for mixed eager prefill and decode on Ascend 950
  - 说明：A single cached prompt tail can count as 解码. When scheduled alongside a 预填充 chunk, it previously sent the entire DeepSeek V4.1 索引器 batch through QLI/QSLI, even with --稀疏-索引器-topk-backend deep select . First use on one ra
- [PR #27451](https://github.com/vllm-project/vllm-ascend/pull/27451) 草稿
  - 中文：[Perf][DSV4.1] 新增 opt-in latency_specialized TP8 解码 backend for DeepSeek-V4.1
  - 原文：[Perf][DSV4.1] Add opt-in latency_specialized TP8 decode backend for DeepSeek-V4.1
  - 说明：Summary This PR introduces an opt-in latency specialized TP8 解码 backend for DeepSeek-V4.1 on Ascend 950DT ( --additional-配置 '{"解码 backend":"latency specialized"}' ), cleanly delegating NPU-specific pure-AscendC AOT 内核 to th
- [PR #26487](https://github.com/vllm-project/vllm-ascend/pull/26487) 已合并
  - 中文：[BugFix][DeepSeek V4.1] Preserve grouped wo_a storage for weight_nz_mode=2
  - 说明：With 权重 nz mode=2 , DeepSeek V4.1 Flash W4A8 can start successfully on A3 and return HTTP 500 on the first request. The BF16 wo a projection reaches aclnnTransposeBatchMatMulWeightNz with four physical dimensions. The operator requires
- [PR #25090](https://github.com/vllm-project/vllm-ascend/pull/25090) 已关闭
  - 中文：[Performance][v0.34.0] 在 A2 上添加有界 eager-prefill MoE NPU 图
  - 原文：[Performance][v0.34.0] Add bounded eager-prefill MoE NPU graphs on A2
  - 说明：新增 bounded, model-owned eager-预填充 MoE NPU graphs ( PrefillMoEGraphs ) on releases/v0.34.0 for DeepSeek V4.1 Flash 预填充 on Ascend A2 ( 启用 融合 mc2=0 / MoECommType.ALLGATHER , DP2 × PCP4 × TP1 × EP8, --enforce-eager , --swa-bound
- [PR #25258](https://github.com/vllm-project/vllm-ascend/pull/25258) 已合并
  - 中文：[BugFix][KV池] 为V4.1 PCP+DCP生产者保留分层Memcache命中和有界重放
  - 原文：[BugFix][KV Pool] Preserve Memcache layerwise hits and bounded replay for V4.1 PCP+DCP producers
  - 说明：DeepSeek V4.1 Flash producers can reuse Memcache layerwise KV entries with PCP and DCP 启用 together. This builds on 25265. 合并 this PR first. The Mooncake Store changes moved to the dependent draft 26405. MooncakeConnectorV2 still han
- [PR #24290](https://github.com/vllm-project/vllm-ascend/pull/24290) 已合并
  - 中文：[Feature][MoE] 为 A2 PD 共置部署运行基于令牌的 MegaMoE 选择
  - 原文：[Feature][MoE] Run token-based MegaMoE selection for A2 PD-colocated deployments
  - 说明：Running CANN MegaMoE on large 预填充 batches increased time to first token (TTFT) in our DeepSeek-V4.1-Flash benchmarks on Atlas A2. This PR keeps MegaMoE for small batches and routes larger batches through the existing MC2 or ALLGATHER po
- [PR #27398](https://github.com/vllm-project/vllm-ascend/pull/27398) 进行中
  - 中文：[Feature][Attention] 支持 TP 1/2/4/8 for DeepSeek-V4.1 native FlashMLA
  - 原文：[Feature][Attention] Support TP 1/2/4/8 for DeepSeek-V4.1 native FlashMLA
  - 说明：支持 tensor parallelism (TP=2/4/8) for the DeepSeek V4.1 native FlashMLA 注意力 backend ( --注意力-backend FLASHMLA MEGA ATTN DSV41 ) on Ascend 950. Refs 24571 (roadmap). The approach follows upstream vLLM DeepSeek V4.1 Mega-Attn T

#### 2026-12-20

- [PR #27307](https://github.com/vllm-project/vllm-ascend/pull/27307) 进行中
  - 中文：[Doc][Recipe] Set the DeepSeek-V4.1-Flash engine readiness timeout for single-node A5
  - 说明：Fixes 27252 The reported cold start using the 950DT script in §5.1 hit the API server's 600-second deadline while the engine cores were still initializing. VLLM EXECUTE MODEL TIMEOUT SECONDS controls model execution and leaves that startup
- [PR #27301](https://github.com/vllm-project/vllm-ascend/pull/27301) 草稿
  - 中文：[BugFix][v0.34.0] Preserve grouped DeepSeek V4.1 wo_a storage for NZ (backport #26487)
  - 说明：Backports 26487 (8e8255c761a653bfa6b6e37c1756da12afa52163) to releases/v0.34.0 to 修复 the grouped BF16 wo a 回退 introduced by 26410. Reusing the 2D 检查点 allocation can leave NZ packing with four storage dimensions. The grouped
- [Issue #27252](https://github.com/vllm-project/vllm-ascend/issues/27252) 进行中
  - 中文：[Bug][Doc][v0.34.0]：除非设置了 VLLM_ENGINE_READY_TIMEOUT_S，否则 DeepSeek-V4.1-Flash v0.34.0 A5 单节点托管启动将超时
  - 原文：[Bug][Doc][v0.34.0]: DeepSeek-V4.1-Flash v0.34.0 A5 single-node colocated launch times out unless VLLM_ENGINE_READY_TIMEOUT_S is set

#### 2026-12-19

- [PR #27218](https://github.com/vllm-project/vllm-ascend/pull/27218) 已合并
  - 中文：[v0.34.0][Doc]已翻译Doc文件2026-12-19
  - 原文：[v0.34.0][Doc] Translated Doc files 2026-12-19
  - 说明：Auto-Translation Summary Translated 25 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tutorials/models/Cohere-Transcribe.po</code - <code /home/runner/ work/vllm-a
- [PR #27160](https://github.com/vllm-project/vllm-ascend/pull/27160) 已合并
  - 中文：[Doc] 已翻译的 Doc 文件 2026-12-19
  - 原文：[Doc] Translated Doc files 2026-12-19
  - 说明：Auto-Translation Summary Translated 6 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tutorials/models/GLM5.2.po</code - <code /home/runner/ work/vllm-ascend/vllm-a
- [PR #27211](https://github.com/vllm-project/vllm-ascend/pull/27211) 已合并
  - 中文：[Doc][方案] 在 DeepSeek-V4.1-Flash A2 预设中删除未使用的环境变量并记录 SSD 设备
  - 原文：[Doc][Recipe] Trim unused env vars and document SSD device in DeepSeek-V4.1-Flash A2 presets
  - 说明：[PYTHONUNBUFFERED, NCCL SOCKET IFNAME] 对齐 the rendered A2 DeepSeek-V4.1-Flash presets with the v0.34 launcher scripts: - ascend a2 w4a8 colocated : 新增 移除 env: so the rendered environment matches the two-node colocated launcher. - as
- [PR #27182](https://github.com/vllm-project/vllm-ascend/pull/27182) 已合并
  - 中文：[Doc][v0.34.0] 在部署指南和支持矩阵中指定 DeepSeek-V4.1-Flash-1017
  - 原文：[Doc][v0.34.0] Specify DeepSeek-V4.1-Flash-1017 in the deployment guide and support matrix
  - 说明：Use DeepSeek-V4.1-Flash-1017 in the v0.34.0 deployment guide introduction and supported models table to match the 检查点 listed in the 权重 table and validation report. No. This PR only c
- [PR #27187](https://github.com/vllm-project/vllm-ascend/pull/27187) 进行中
  - 中文：[Feature] 支持 non-contiguous ring page stride in 压缩器 Triton 内核
  - 原文：[Feature]: Support non-contiguous ring page stride in compressor Triton kernels
  - 说明：[blocks, rows, 2 width] DeepSeek V4.1 压缩器 Triton entry points ( 压缩器 , 压缩器 from projected , and write pcp ring rows ) currently assume contiguous ring-state tensors and compute page offsets using the dense stride rows 2
- [PR #27171](https://github.com/vllm-project/vllm-ascend/pull/27171) 进行中
  - 中文：[Performance][DeepSeek-V4.1] Use index_select for 1D positions in get_cos_and_sin_dsa
  - 说明：[T, 1, 1, rotary dim][...] In get cos and sin dsa(..., use 缓存=True) , looking up RoPE cos / sin rows currently expands pos tensor into a index tensor and calls torch.gather(..., dim=0, out=views ) . On Ascend NPU, this emits BroadcastTo +
- [PR #27170](https://github.com/vllm-project/vllm-ascend/pull/27170) 进行中
  - 中文：[Performance][DeepSeek-V4.1] Use int32 slot math and power-of-two shifts in packed 缓存 slot mapping
  - 原文：[Performance][DeepSeek-V4.1] Use int32 slot math and power-of-two shifts in packed cache slot mapping
  - 说明：In build packed 缓存 slot mapping 内核 and its batched 解码-replay wrapper build packed 缓存 slot mapping batch 内核 (introduced in 25662), slot and page arithmetic unconditionally widens to tl.int64 and uses integer division/modulo
- [PR #27168](https://github.com/vllm-project/vllm-ascend/pull/27168) 进行中
  - 中文：[Performance][DeepSeek-V4.1] 缓存 sentinel tensors and 配置 reads in DSA V4.1 元数据 builder
  - 原文：[Performance][DeepSeek-V4.1] Cache sentinel tensors and config reads in DSA V4.1 metadata builder
  - 说明：AscendDSAV41MetadataBuilder runs on every forward step per KV 缓存 group, previously repeating static hf text 配置 lookups via get 配置 value() and materializing temporary 0-d device tensors from Python scalars inside torch.where() (as
- [PR #27131](https://github.com/vllm-project/vllm-ascend/pull/27131) 进行中
  - 中文：[Doc][v0.34.0] 将 MindIE-Motor Coordinator 示例反向移植到五个 Ascend 配方指南中
  - 原文：[Doc][v0.34.0] Backport MindIE-Motor Coordinator examples to five Ascend recipe guides
  - 说明：Backport the optional MindIE-Motor Coordinator examples from 27129 (2b972d01a) to releases/v0.34.0. 新增 11 commands to the existing guides for DeepSeek-V4.1-Flash, GLM-5.3-Flash, Qwen3.5-397B-A17B, Qwen3.6-35B-A3B and Qwen3.8-27B. This bran
- [PR #27130](https://github.com/vllm-project/vllm-ascend/pull/27130) 进行中
  - 中文：[Doc][v0.35.0rc] 将 MindIE-Motor Coordinator 示例回移植到八个 Ascend 配方指南
  - 原文：[Doc][v0.35.0rc] Backport MindIE-Motor Coordinator examples to eight Ascend recipe guides
  - 说明：Backport the optional MindIE-Motor Coordinator examples from 27129 (2b972d01a) to releases/v0.35.0rc. 新增 20 commands to the existing guides for DeepSeek-V4.1-Flash, GLM-5.3-Flash, Qwen3.5-397B-A17B, Qwen3.6-35B-A3B, Qwen3.8-27B, Kimi-K3.1-

#### 2026-12-18

- [PR #27096](https://github.com/vllm-project/vllm-ascend/pull/27096) 已合并
  - 中文：[v0.34.0][Doc]已翻译Doc文件2026-12-18
  - 原文：[v0.34.0][Doc] Translated Doc files 2026-12-18
  - 说明：Auto-Translation Summary Translated 7 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/getting started/quick start/ascend image/atlas-a2.inc.po</code - <code /home/r
- [PR #27099](https://github.com/vllm-project/vllm-ascend/pull/27099) 已合并
  - 中文：[v0.35.0rc][Doc] 已翻译的 Doc 文件 2026-12-18
  - 原文：[v0.35.0rc][Doc] Translated Doc files 2026-12-18
  - 说明：Auto-Translation Summary Translated 91 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/ai-review.po</code - <code /home/runner/ work/vllm-ascend/vllm-asce
- [PR #27097](https://github.com/vllm-project/vllm-ascend/pull/27097) 已合并
  - 中文：[Doc] 已翻译的 Doc 文件 2026-12-18
  - 原文：[Doc] Translated Doc files 2026-12-18
  - 说明：Auto-Translation Summary Translated 23 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/ai-review.po</code - <code /home/runner/ work/vllm-ascend/vllm-asce
- [PR #27048](https://github.com/vllm-project/vllm-ascend/pull/27048) 已合并
  - 中文：[Doc][v0.34.0] 在简介中阐明 DeepSeek-V4.1-Flash 的部署选项
  - 原文：[Doc][v0.34.0] Clarify DeepSeek-V4.1-Flash deployment options in the introduction
  - 说明：新增 one sentence to distinguish the model's original 支持 version from the v0.34.0 guide's examples for 预填充 EPLB, MegaMoE with 共享-expert fusion, and layer-wise Memcache storage. No.
- [Issue #27046](https://github.com/vllm-project/vllm-ascend/issues/27046) 进行中
  - 中文：[Misc] Risk sync — DeepSeek-V4.1-Flash 1017/1214 non-thinking short-prompt output corruption (model-side, not a vLLM-Ascend bug)
  - 原文：[Misc]: Risk sync — DeepSeek-V4.1-Flash 1017/1214 non-thinking short-prompt output corruption (model-side, not a vLLM-Ascend bug)
  - 说明：Scope / disclaimer This is not a vLLM-Ascend bug report . It is a risk-sync note about output corruption observed with DeepSeek-V4.1-Flash (1017 and 1214) under short/terse prompts and certain thinking configurations. I am not asking the vL
- [PR #26996](https://github.com/vllm-project/vllm-ascend/pull/26996) 已合并
  - 中文：[Doc][v0.34.0] 恢复 A2、A3 和 950DT 的 DeepSeek-V4.1-Flash 1017 检查点
  - 原文：[Doc][v0.34.0] Restore DeepSeek-V4.1-Flash 1017 checkpoints for A2, A3 and 950DT
  - 说明：Revert the 检查点 更新 from 26691 on releases/v0.34.0. 恢复 the 1017 W4A8 检查点 for A2/A3 and the official 1017 MXFP 检查点 for 950DT (A5) in the English guide and Simplified Chinese translation, including the download lin
- [PR #26990](https://github.com/vllm-project/vllm-ascend/pull/26990) 进行中
  - 中文：[Feature][SpecDecode] Calibrate DSpark verification costs and select common DP graphs for DeepSeek-V4.1
  - 说明：The startup profile prices draft and target execution. It cannot see the 运行时 sampling cost of the real logits inside a padded ACL graph. Also, a single DP rank can push all peers into a larger graph for a few low-confidence tokens. This
- [PR #26986](https://github.com/vllm-project/vllm-ascend/pull/26986) 进行中
  - 中文：[Feature] 支持 Engram SSD offloading for DeepSeek V4.1
  - 原文：[Feature] Support Engram SSD offloading for DeepSeek V4.1
  - 说明：新增 SSD offloading for DeepSeek V4.1 Engram tables, reducing the DDR capacity 必填 to serve models with large Engram embeddings. The implementation includes: - Automatic preparation and reuse of SSD table artifacts. - A bounded DDR row
- [PR #26464](https://github.com/vllm-project/vllm-ascend/pull/26464) 已合并
  - 中文：[Doc][配方] 同步 DeepSeek-V4.1-Flash 950DT DP8 预填充 EPLB、解码和 Memcache 设置
  - 原文：[Doc][Recipe] Sync DeepSeek-V4.1-Flash 950DT DP8 Prefill EPLB, Decode and Memcache settings
  - 说明：Sync the 950DT DP8/TP1 examples with the direct 1P1D launcher and Memcache launcher in 26797, which follows 26373 for releases/v0.34.0 . The corresponding 更新 on main are 26372 and 26803. - 启用 EPLB on DP8 预填充 for direct 1P1D and
- [PR #26803](https://github.com/vllm-project/vllm-ascend/pull/26803) 已合并
  - 中文：[Doc] 对齐 DeepSeek-V4.1-Flash 950DT Prefill EPLB 并简化部署指南
  - 原文：[Doc] Align DeepSeek-V4.1-Flash 950DT Prefill EPLB and simplify the deployment guide
  - 说明：Section 5.1.1 of the DeepSeek-V4.1-Flash tutorial describes an optional DSpark setup that requires a specific source build and cannot run with the A3 image in the preceding instructions. It also discusses individual implementation PRs. - Re
- [PR #26797](https://github.com/vllm-project/vllm-ascend/pull/26797) 已合并
  - 中文：[Doc][v0.34.0] 为 DeepSeek-V4.1-Flash 950DT DP8 示例启用预填充 EPLB
  - 原文：[Doc][v0.34.0] Enable Prefill EPLB for DeepSeek-V4.1-Flash 950DT DP8 examples
  - 说明：Follow up on 26373 for DeepSeek-V4.1-Flash on 950DT. The published release branch lists 专家并行 load balancing (EPLB) as an optional step. This 更新 enables it in both DP8 预填充 launch commands. - In the DeepSeek-V4.1-Flash supp
- [PR #25880](https://github.com/vllm-project/vllm-ascend/pull/25880) 已合并
  - 中文：[BugFix] 在 CANN MegaMoe 处于活动状态时，保持 GEMM+ReduceScatter 融合关闭
  - 原文：[BugFix] Keep GEMM+ReduceScatter fusions off while CANN MegaMoe is active
  - 说明：With 启用 融合 mc2=2 (CANN MegaMoe) on A2×8, DeepSeek-V4.1-Flash W4A8, TP8+EP8, the engine aborts on the first 预填充 whose token count falls in [256, 16384): Prefills below 256 tokens and 启用 融合 mc2=0/1 are unaffected. 🔍 Root Ca
- [Issue #26685](https://github.com/vllm-project/vllm-ascend/issues/26685) 已关闭
  - 中文：[安装]：完全按照社区指南使用Ascend 910c部署DeepSeek-V4.1-Flash-1017-w4a8失败。
  - 原文：[Installation]: Deploying DeepSeek-V4.1-Flash-1017-w4a8 using Ascend 910c completely according to community guidelines fails.
- [PR #25966](https://github.com/vllm-project/vllm-ascend/pull/25966) 已合并
  - 中文：[CI] 从同步的检查点读取 DeepSeek-V4.1 权重转移布局
  - 原文：[CI] Read the DeepSeek-V4.1 weight-transfer layout from the synced checkpoint
  - 说明：The DeepSeek-V4.1 权重-transfer lane derives its payload layout from the released 检查点's safetensors index and shard headers. dsv41 fetch 权重 map() and dsv41 fetch header() only consulted DSV41 HEADER 缓存 and then went to HTTP,
- [PR #26628](https://github.com/vllm-project/vllm-ascend/pull/26628) 已合并
  - 中文：功能（CANN）：同步 vLLM 0.35 的主分支
  - 原文：feat(cann): sync main for vLLM 0.35
  - 说明：Use the upstream V2 runner, 缓存 group interfaces and DeepSeek V4.1 缓存 writes. Retain CANN Store, Mooncake transfers and replay 支持. 移除 the legacy Core installer and version-specific 0.34 paths. Does this PR introduce any user-f

#### 2026-12-17

- [Issue #26840](https://github.com/vllm-project/vllm-ascend/issues/26840) 进行中
  - 中文：[Bug][配方] DeepSeek-V4.1-Flash Ascend 配方界面问题：910B 预设可选范围错误、策略切换后预设未过滤、PD 配置问题
  - 原文：[Bug][Recipe] DeepSeek-V4.1-Flash Ascend recipe 界面问题：910B preset 可选范围错误、Strategy 切换后 Preset 未过滤、PD 配置问题
  - 说明：问题概述 在 vLLM Recipe 页面（Ascend 硬件）上检视 DeepSeek-V4.1-Flash recipe（ recipes/overlays/deepseek-ai/DeepSeek-V4.1-Flash.yaml ），在 910B（A2）多节点和 PD 分离（非池化/池化）页面发现以下 7 个问题。截图均来自 Recipe 界面。 1. Ascend 910B 64G/NPU 显示了 4 个 preset，实际只支持 W4A8 (ASCEND) 529
- [PR #26834](https://github.com/vllm-project/vllm-ascend/pull/26834) 已合并
  - 中文：[Doc] Translated Doc files 2026-12-17
  - 说明：Auto-Translation Summary Translated 92 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/ai-review.po</code - <code /home/runner/ work/vllm-ascend/vllm-asce
- [PR #26831](https://github.com/vllm-project/vllm-ascend/pull/26831) 已合并
  - 中文：[v0.34.0][Doc] Translated Doc files 2026-12-17
  - 说明：Auto-Translation Summary Translated 117 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/user stories/index.po</code - <code /home/runner/ work/vllm-ascend
- [PR #26244](https://github.com/vllm-project/vllm-ascend/pull/26244) 已合并
  - 中文：[Doc][Recipe] 支持 DeepSeek-V4.1-Flash-1214 recipe on Ascend 950DT/910C/910B
  - 原文：[Doc][Recipe] Support DeepSeek-V4.1-Flash-1214 recipe on Ascend 950DT/910C/910B
  - 说明：更新 the DeepSeek-V4.1-Flash Ascend overlay for the 1214 检查点 and 对齐 preset naming with the underlying topologies: - 新增 the ascend w4a8 1214 variant ( W4A8 (Ascend)(1214) , Eco-Tech/DeepSeek-V4.1-Flash-1214-w4a8 ) for Ascend 91
- [PR #26758](https://github.com/vllm-project/vllm-ascend/pull/26758) 进行中
  - 中文：[Performance][Model] 启用 device-side image normalization with BF16 parity for DeepSeek-V4.1
  - 原文：[Performance][Model] Enable device-side image normalization with BF16 parity for DeepSeek-V4.1
  - 说明：DeepSeek-V4.1 on Ascend can now use the uint8 image preprocessing path introduced in vllm-project/vllm 57985. The wrapper declares device normalization 支持 and preserves the original patch dtype in the single-image path. The vision towe
- [PR #26587](https://github.com/vllm-project/vllm-ascend/pull/26587) 已合并
  - 中文：[BugFix][KV Cache] 修复 KV 缓存 layout resolution for DeepSeek V4.1 producer DCP
  - 原文：[BugFix][KV Cache] Fix KV cache layout resolution for DeepSeek V4.1 producer DCP
  - 说明：Fixes a startup 崩溃 when running DeepSeek V4.1 with 预填充-side producer DCP ( PCP 1 , DCP 1 ), 导致 by an interaction between 25265 and 25388: 1. DeepSeek V4.1 physically packs all 缓存 planes into a single layer-major backing buffer
- [PR #26690](https://github.com/vllm-project/vllm-ascend/pull/26690) 已合并
  - 中文：[Doc] 更新 DeepSeek-V4.1-Flash W4A8 and MXFP 检查点 to 1214
  - 原文：[Doc] Update DeepSeek-V4.1-Flash W4A8 and MXFP checkpoints to 1214
  - 说明：更新 the DeepSeek-V4.1-Flash deployment guide and its Simplified Chinese translation so the download table and MODEL PATH example point to the same 检查点. - A2 and A3 use Eco-Tech W4A8 1214. - 950DT (A5) uses the official MXFP 1214 c
- [PR #26692](https://github.com/vllm-project/vllm-ascend/pull/26692) 已合并
  - 中文：[Doc][v0.35.0rc] 更新 DeepSeek-V4.1-Flash W4A8 and MXFP 检查点 to 1214
  - 原文：[Doc][v0.35.0rc] Update DeepSeek-V4.1-Flash W4A8 and MXFP checkpoints to 1214
  - 说明：更新 the DeepSeek-V4.1-Flash deployment guide and its Simplified Chinese translation so the download table and MODEL PATH example point to the same 检查点. - A2 and A3 use Eco-Tech W4A8 1214. - 950DT (A5) uses the official MXFP 1214 c
- [PR #26691](https://github.com/vllm-project/vllm-ascend/pull/26691) 已合并
  - 中文：[Doc][v0.34.0] 更新 DeepSeek-V4.1-Flash W4A8 and MXFP 检查点 to 1214
  - 原文：[Doc][v0.34.0] Update DeepSeek-V4.1-Flash W4A8 and MXFP checkpoints to 1214
  - 说明：更新 the DeepSeek-V4.1-Flash deployment guide and its Simplified Chinese translation so the download table and MODEL PATH example point to the same 检查点. - A2 and A3 use Eco-Tech W4A8 1214. - 950DT (A5) uses the official MXFP 1214 c
- [PR #26502](https://github.com/vllm-project/vllm-ascend/pull/26502) 已合并
  - 中文：[Doc][Recipe] Sync DeepSeek-V4.1-Flash A3 W4A8 presets with the main tutorial
  - 说明：Sync the A3 (910C) W4A8 overlay with the main tutorial. - 启用 预填充 EPLB for PCP4 and DP16 in direct and Memcache deployments. 补充文档 benchmark and production settings. - Set each standalone provider to 80GB instead of 200GB for both
- [Issue #26655](https://github.com/vllm-project/vllm-ascend/issues/26655) 进行中
  - 中文：[Release] Release 清单 for v0.35.0rc1
  - 原文：[Release]: Release checklist for v0.35.0rc1
  - 说明：[][][] 26391 DeepSeek V4.1 W4A8 text-only 预填充 stalls with DP4 + PCP4, SWA bounded replay, DSpark and MegaMoE - 25928 A3-560T (non-supernode) + DeepSeek-V4.1-Flash P/D separation fails; 解码 returns 500 through the proxy - 26009
- [PR #26651](https://github.com/vllm-project/vllm-ascend/pull/26651) 进行中
  - 中文：[CI][夜间] 添加 DeepSeek-V4.1-Flash-w4a8-128k-PD-2P1D 多节点案例
  - 原文：[CI][Nightly] Add DeepSeek-V4.1-Flash-w4a8-128k-PD-2P1D multi-node case
  - 说明：[0, 1][2] 新增 a new 3-node disaggregated PD (2 预填充 nodes + 1 解码 node) 夜间用例 for Eco-Tech/DeepSeek-V4.1-Flash-1017-w4a8 on the A3-800T multi-node cluster: - Topology : 路由.groups prefiller , decoder ; num nodes: 3 , npu p
- [PR #26372](https://github.com/vllm-project/vllm-ascend/pull/26372) 已合并
  - 中文：[Doc] 更新 DeepSeek V4.1 Flash 950DT 1P1D and Memcache settings
  - 原文：[Doc] Update DeepSeek V4.1 Flash 950DT 1P1D and Memcache settings
  - 说明：更新 the 950DT DP8 examples in the DeepSeek-V4.1-Flash tutorial so that standard and Memcache 1P1D use the same 解码 settings. - Give each 解码 engine a 1,024-token scheduling budget. Set both --max-num-seqs and max 解码 cudagraph c
- [PR #26619](https://github.com/vllm-project/vllm-ascend/pull/26619) 草稿
  - 中文：[BugFix][DeepSeek-V4.1] 修复 Ascend 950 上 QW 和 PCP 的 Flash MXFP8 权重重新加载问题
  - 原文：[BugFix][DeepSeek-V4.1] Fix Flash MXFP8 weight reloads for QW and PCP on Ascend 950
  - 说明：DeepSeek-V4.1 Flash uses an Ascend 950 融合 QW 索引器 with an MXFP8 query projection and a BF16 head projection. Its post-load hook used to rebind both children's 权重 storage and transpose the scale. A later 更新 could then write bas
- [PR #26609](https://github.com/vllm-project/vllm-ascend/pull/26609) 进行中
  - 中文：[Performance][注意] 在解码步骤中重复使用 DeepSeek V4.1 PCP C2 元数据
  - 原文：[Performance][Attention] Reuse DeepSeek V4.1 PCP C2 metadata across decode steps
  - 说明：Reuse the most recent PCP C2 exchange and ring row indices during DeepSeek V4.1 FULL sharded 解码. Consecutive steps with unchanged request boundaries and padding can skip CPU segment planning and six host-to-device transfers. Absolute po

#### 2026-12-16

- [PR #26501](https://github.com/vllm-project/vllm-ascend/pull/26501) 已合并
  - 中文：[Doc] 对齐 DeepSeek-V4.1-Flash A3 W4A8 预填充 settings with main
  - 原文：[Doc] Align DeepSeek-V4.1-Flash A3 W4A8 Prefill settings with main
  - 说明：对齐 the A3 (910C) W4A8 配置 with the main tutorial. - 启用 EPLB in both direct and Memcache 预填充 commands with 16 redundant experts and 补充文档 benchmark versus production intervals. - Retain the release requirement of fast
- [PR #26373](https://github.com/vllm-project/vllm-ascend/pull/26373) 已合并
  - 中文：[Doc][v0.34.0] 更新 DeepSeek V4.1 Flash 950DT 1P1D and Memcache settings
  - 原文：[Doc][v0.34.0] Update DeepSeek V4.1 Flash 950DT 1P1D and Memcache settings
  - 说明：Backport 26372 to releases/v0.34.0 . 更新 the 950DT DP8 examples in the DeepSeek-V4.1-Flash tutorial so that standard and Memcache 1P1D use the same 解码 settings. - Give each 解码 engine a 1,024-token scheduling budget. Set both --ma
- [PR #26129](https://github.com/vllm-project/vllm-ascend/pull/26129) 已合并
  - 中文：[Performance][DeepSeek-V4.1] Skip decoder layers on non-final 预填充 chunks (based on #25707)
  - 原文：[Performance][DeepSeek-V4.1] Skip decoder layers on non-final prefill chunks (based on #25707)
  - 说明：Builds on 25707 by @QwertyJack and aligns DeepSeek-V4.1 bounded SWA decoder replay ( --swa-bounded-replay ) on non-final chunked 预填充 steps with upstream vLLM 65524, adding Ascend DP coordination and safety guards: - Global skip & statel
- [PR #26070](https://github.com/vllm-project/vllm-ascend/pull/26070) 已合并
  - 中文：[Performance] 优化 DeepSeek V4.1 O-proj padding with F.pad
  - 原文：[Performance] Optimize DeepSeek V4.1 O-proj padding with F.pad
  - 说明：With 预填充 context parallelism (PCP), a rank can produce fewer 注意力 output rows than O-projection expects. For example, a rank with 1,022 valid rows may need to pass 1,028 rows to O-projection. Previously, project output zeroed all 1
- [PR #25663](https://github.com/vllm-project/vllm-ascend/pull/25663) 已合并
  - 中文：[Performance][DeepSeek-V4.1] 启用 MQA and DeepSelect for 预填充
  - 原文：[Performance][DeepSeek-V4.1] Enable MQA and DeepSelect for prefill
  - 说明：This PR enables MQA and DeepSelect for eager, causal, 预填充-only batches of DeepSeek V4.1 on Ascend 950. Why use non-paged MQA for C2 预填充? During long 预填充, thousands of query rows from the same request attend to overlapping 前缀
- [PR #26489](https://github.com/vllm-project/vllm-ascend/pull/26489) 已合并
  - 中文：[CI] Register three GSM8K datasets for DeepSeek-V4.1-Flash PD 夜间 tests
  - 原文：[CI] Register three GSM8K datasets for DeepSeek-V4.1-Flash PD nightly tests
  - 说明：Register three public ModelScope datasets in .github/workflows/misc/model dataset list.json so the CI downloader can stage inputs for DeepSeek-V4.1-Flash A3 预填充/解码 (PD) 夜间 tests. Workload Input tokens 共享 前缀 Test prompts
- [PR #26387](https://github.com/vllm-project/vllm-ascend/pull/26387) 已合并
  - 中文：[BugFix][DeepSeek V4.1] Skip MegaMHC for masked MC2 full graphs
  - 说明：On DeepSeek V4.1, ordinary MC2 combine can leave masked rows unwritten during full graph replay. On Ascend 950 we observed this with both FlashMLA and CANNBotDSL. In a 36-row replay with 30 valid tokens, rows 30 and 31 contained NaNs after
- [PR #26462](https://github.com/vllm-project/vllm-ascend/pull/26462) 进行中
  - 中文：[Feature] Repair orphan DSML closers in the 分离式预填充 proxy
  - 原文：[Feature] Repair orphan DSML closers in the disaggregated prefill proxy
  - 说明：DeepSeek-V4.1 occasionally ends an agent turn with only the closing DSML tags and no opening tag : the client gets naked closers, tool calls=[] and finish reason="stop" . With a text-absorbing parser patch ( 57051 family) the content looks
- [PR #26300](https://github.com/vllm-project/vllm-ascend/pull/26300) 已合并
  - 中文：[BugFix][EPLB] Match flattened DeepGEMM expert 权重 with ND receive buffers
  - 原文：[BugFix][EPLB] Match flattened DeepGEMM expert weights with ND receive buffers
  - 说明：After 24500, dynamic EPLB can fail at startup on Ascend 950 with DeepSeek V4.1 and DeepGEMM MegaMoE. Flattening expert 权重 and scales with view preserves their NCHW or NCDHW storage tags. The 2D receive buffers are allocated as ND, so t
- [Issue #26433](https://github.com/vllm-project/vllm-ascend/issues/26433) 进行中
  - 中文：[EPLB][950DT] Official 1P1D recipe stalls 35 min at "Registering NPU 显存 regions for HIXL EPLB" on two directly-connected (non-superpod) A5 nodes — root cause is DCMI rejected by dsmi; please expose torch_xccl so same-node EPLB can use HCCL
  - 原文：[EPLB][950DT] Official 1P1D recipe stalls 35 min at "Registering NPU memory regions for HIXL EPLB" on two directly-connected (non-superpod) A5 nodes — root cause is DCMI rejected by dsmi; please expose torch_xccl so same-node EPLB can use HCCL
  - 说明：Running the official 950DT DP8 预填充 + DP8 解码 recipe for DeepSeek-V4.1-Flash ( v0.34.0rc1-a5 ) on two Atlas 850E nodes connected back-to-back, not inside a superpod , the 预填充 server hangs for ~35 minutes at: and then fails. The re
- [PR #26405](https://github.com/vllm-project/vllm-ascend/pull/26405) 草稿
  - 中文：[Feature][KV Pool] 支持 Mooncake Store layerwise 池化 for DeepSeek V4.1 PCP+DCP producers
  - 原文：[Feature][KV Pool] Support Mooncake Store layerwise pooling for DeepSeek V4.1 PCP+DCP producers
  - 说明：Depends on 25258. Please 合并 25258 first. This draft contains the Mooncake Store part of the original change. Both PRs target main so reviewers can see the backend-specific delta separately. 25258 supplies the stable pool identity and the
- [PR #26393](https://github.com/vllm-project/vllm-ascend/pull/26393) 草稿
  - 中文：[Performance][DeepSeek V4.1] Reuse the image span gather on Ascend
  - 说明：DeepSeek V4.1 Ascend overrides the encoder mixin's image span construction with four boolean-index assignments after copying the role tensor to the device. The verified vLLM main revision already builds row indices from the host-side proces
- [Issue #26391](https://github.com/vllm-project/vllm-ascend/issues/26391) 进行中
  - 中文：[Bug] DeepSeek V4.1 W4A8 text-only 预填充 stalls with DP4 × PCP4, SWA bounded replay, DSpark and MegaMoE
  - 原文：[Bug]: DeepSeek V4.1 W4A8 text-only prefill stalls with DP4 × PCP4, SWA bounded replay, DSpark and MegaMoE
- [PR #26342](https://github.com/vllm-project/vllm-ascend/pull/26342) 已合并
  - 中文：[Doc][v0.34.0] 修复 unquoted proxy host placeholders in DeepSeek-V4.1-Flash A2 example
  - 原文：[Doc][v0.34.0] Fix unquoted proxy host placeholders in DeepSeek-V4.1-Flash A2 example
  - 说明：This is the releases/v0.34.0 backport of 26341. The A2 PD proxy example in 5.2.2.4 passes the node placeholders as unquoted command-line arguments: Bash parses < and as redirection operators, so the snippet fails before the proxy starts: Th
- [PR #26341](https://github.com/vllm-project/vllm-ascend/pull/26341) 已合并
  - 中文：[Doc] 修复 unquoted proxy host placeholders in DeepSeek-V4.1-Flash A2 example
  - 原文：[Doc] Fix unquoted proxy host placeholders in DeepSeek-V4.1-Flash A2 example
  - 说明：The A2 PD proxy example in 5.2.2.4 passes the node placeholders as unquoted command-line arguments: Bash parses < and as redirection operators, so the snippet fails before the proxy starts: The cd <vllm ascend repo /... line has the same pr

#### 2026-12-15

- [PR #26339](https://github.com/vllm-project/vllm-ascend/pull/26339) 已合并
  - 中文：[Doc] Unify API port terminology in DeepSeek-V4.1-Flash guide
  - 说明：The DeepSeek-V4.1-Flash guide uses three names for the same object — the HTTP port of one DP rank's vLLM API server: - 950DT: "API ports" in the table but "API endpoint" in the prose; - the 共享 launcher: "API port"; - the A2 example tabl
- [PR #26340](https://github.com/vllm-project/vllm-ascend/pull/26340) 已合并
  - 中文：[Doc][v0.34.0] Unify API port terminology in DeepSeek-V4.1-Flash guide
  - 说明：This is the releases/v0.34.0 backport of 26339. The DeepSeek-V4.1-Flash guide uses three names for the same object — the HTTP port of one DP rank's vLLM API server: - 950DT: "API ports" in the table but "API endpoint" in the prose; - the sh
- [PR #26050](https://github.com/vllm-project/vllm-ascend/pull/26050) 已合并
  - 中文：[Doc] 修复 external DP launcher argument contract in DeepSeek-V4.1-Flash A2 section
  - 原文：[Doc] Fix external DP launcher argument contract in DeepSeek-V4.1-Flash A2 section
  - 说明：The A2 1P1D section (5.2.2) of the DeepSeek-V4.1-Flash guide does not match the external DP launcher it tells readers to copy: - 5.2.2.1 says the launcher passes "eight positional arguments" and stops at pcp size . Since 22747, examples/ext
- [PR #26051](https://github.com/vllm-project/vllm-ascend/pull/26051) 已合并
  - 中文：[Doc][v0.34.0] 修复 external DP launcher argument contract in DeepSeek-V4.1-Flash A2 section
  - 原文：[Doc][v0.34.0] Fix external DP launcher argument contract in DeepSeek-V4.1-Flash A2 section
  - 说明：This is the releases/v0.34.0 backport of the DeepSeek-V4.1-Flash A2 external DP documentation 修复 from 26050. The 5.2.2 section is identical on both branches, so the patch applies unchanged. The A2 1P1D section (5.2.2) of the guide does not
- [PR #25649](https://github.com/vllm-project/vllm-ascend/pull/25649) 已关闭
  - 中文：[Recipe][Ascend] 对齐 DeepSeek-V4.1-Flash A2 lane with the validated deploy
  - 原文：[Recipe][Ascend] Align DeepSeek-V4.1-Flash A2 lane with the validated deploy
  - 说明：The ascend 910b W4A8 预填充/解码 preset for DeepSeek-V4.1-Flash disagreed with the deployment validated on Atlas 800I A2 in three places, and its hardware note described a step the renderer now performs. Host IPC instead of a private /de
- [PR #26025](https://github.com/vllm-project/vllm-ascend/pull/26025) 已合并
  - 中文：[Feature][Engram] 支持 DeepEP host storage for MXFP8 tables on A5
  - 原文：[Feature][Engram] Support DeepEP host storage for MXFP8 tables on A5
  - 说明：vLLM Ascend now automatically selects DeepEP host storage for eligible DeepSeek V4.1 MXFP8 Engram tables on Ascend A5. This lets 共享 CPU 卸载 reuse the combined EDP fetch and packed WKV path even when the head count is divisible by DP
- [PR #26235](https://github.com/vllm-project/vllm-ascend/pull/26235) 进行中
  - 中文：[Performance][Model] 启用 image-level encoder data parallelism for DeepSeek V4.1 on PCP ranks
  - 原文：[Performance][Model] Enable image-level encoder data parallelism for DeepSeek V4.1 on PCP ranks
  - 说明：启用 DeepSeek V4.1 flash to compute images in parallel on PCP ranks: - Assign whole images by patch count using vLLM's get load balance assignment . Each rank encodes its local images, using the existing packed eager path when it owns mul
- [PR #25462](https://github.com/vllm-project/vllm-ascend/pull/25462) 已关闭
  - 中文：[Performance][DeepSeek-V4.1] Streamline 解码 注意力 元数据 preparation
  - 原文：[Performance][DeepSeek-V4.1] Streamline decode attention metadata preparation
  - 说明：DeepSeek V4.1 FULL 解码 refreshes 注意力 元数据 between the draft and main graphs. This change reuses host-side tensor views of persistent buffers across replays. The existing device producers still refresh the underlying values and
- [PR #25588](https://github.com/vllm-project/vllm-ascend/pull/25588) 已合并
  - 中文：[Performance][DeepSeek-V4.1] Streamline 解码 注意力 元数据 preparation
  - 原文：[Performance][DeepSeek-V4.1] Streamline decode attention metadata preparation
  - 说明：DeepSeek V4.1 FULL 解码 refreshes 注意力 元数据 between draft and main graph replays on every step, previously recreating ~125 host-side tensor views and triggering redundant H2D transfers per step. This PR caches and reuses host-sid
- [PR #25265](https://github.com/vllm-project/vllm-ascend/pull/25265) 已合并
  - 中文：[Feature][型号] 支持 DeepSeek V4.1 Flash 在 A5 上的预填充侧 DCP 和 PCP+DCP
  - 原文：[Feature][Model] Support prefill-side DCP and PCP+DCP for DeepSeek V4.1 Flash on A5
  - 说明：What this PR does DeepSeek V4.1 Flash can shard its persistent long-context KV and index caches across 解码 上下文并行 (DCP) ranks on the 预填充 producer. This also works when 预填充 context parallelism (PCP) splits the query toke
- [PR #26217](https://github.com/vllm-project/vllm-ascend/pull/26217) 草稿
  - 中文：[Feature][Model] 新增 encoder-only 预填充 for DeepSeek V4.1 Flash P/D 服务
  - 原文：[Feature][Model] Add encoder-only prefill for DeepSeek V4.1 Flash P/D serving
  - 说明：[Feature][Model] 新增 encoder-only 预填充 for DeepSeek V4.1 Flash P/D 服务 DeepSeek V4.1 Flash produces its final 共享 Main KV and 索引器 K at L20. This PR adds an encoder-only 预填充 mode for disaggregated 服务. It reduces work o
- [PR #25527](https://github.com/vllm-project/vllm-ascend/pull/25527) 已关闭
  - 中文：[Performance][DeepSeek-V4.1] Batch packed-缓存 slot mappings in 解码 replay
  - 原文：[Performance][DeepSeek-V4.1] Batch packed-cache slot mappings in decode replay
  - 说明：Batch the existing DeepSeek V4.1 A5 packed-缓存 slot mapper across compatible KV groups during MRV2 FULL 解码 replay. Each group writes its own INT32 page/row coordinates and INT64 flat slots. Grouping preserves the compression ratio, pa
- [PR #18495](https://github.com/vllm-project/vllm-ascend/pull/18495) 已关闭
  - 中文：[文档] [模型]更新DeepSeek V4.1部署和Memcache池化指南
  - 原文：[Doc][Model] Update DeepSeek V4.1 deployment and Memcache pooling guide
  - 说明：更新 the DeepSeek-V4.1-Flash tutorial with a complete 1P1D Memcache KV 缓存 Pool deployment example, including MetaService, standalone pool services, 配置 files, and startup order. Explain why the model uses non-layerwise poolin
- [PR #26202](https://github.com/vllm-project/vllm-ascend/pull/26202) 进行中
  - 中文：[Performance][DSV4.1] 新增 融合 TP-MoE MLP for DeepSeek-V4.1
  - 原文：[Performance][DSV4.1] Add fused TP-MoE MLP for DeepSeek-V4.1
  - 说明：On single-node 8×Ascend 950DT (A5), 服务 DeepSeek-V4.1-Flash currently relies on DP/EP (e.g., DP=8, EP=8), which incurs higher per-request 解码 latency at low concurrency ( concurrency < ep size ) and fragments KV 缓存 across 8 indepe
- [PR #25634](https://github.com/vllm-project/vllm-ascend/pull/25634) 已合并
  - 中文：[Doc][v0.34.0] 更新 A3 Docker mounts and Memcache sizing for DeepSeek V4.1 Flash
  - 原文：[Doc][v0.34.0] Update A3 Docker mounts and Memcache sizing for DeepSeek V4.1 Flash
  - 说明：Release-branch counterpart of 25633. In Section 5.3.2.1 of the DeepSeek-V4.1-Flash A3 1P1D guide, set ock.mmc.local service.dram.size = 80GB in mmc-local-standalone.conf and 更新 the sizing note to match. Each node's standalone Memcache p
- [PR #25633](https://github.com/vllm-project/vllm-ascend/pull/25633) 已合并
  - 中文：[Doc] 更新 A3 Docker mounts and Memcache sizing for DeepSeek V4.1 Flash
  - 原文：[Doc] Update A3 Docker mounts and Memcache sizing for DeepSeek V4.1 Flash
  - 说明：In Section 5.3.2.1 of the DeepSeek-V4.1-Flash A3 1P1D guide, set ock.mmc.local service.dram.size = 80GB in mmc-local-standalone.conf and 更新 the sizing note to match. Each node's standalone Memcache process now contributes 80GB of host D
- [PR #26045](https://github.com/vllm-project/vllm-ascend/pull/26045) 已合并
  - 中文：[Doc][v0.34.0] Drop enable_fused_mc2 override in DeepSeek-V4.1-Flash A2 guide
  - 说明：Backport of 26037 to releases/v0.34.0 , documentation only — the recipe overlay is intentionally left unchanged on this release branch, and no release-notes fragment is needed for a doc-only edit to an existing guide per release notes/READM
- [PR #26037](https://github.com/vllm-project/vllm-ascend/pull/26037) 已合并
  - 中文：[Doc] Drop enable_fused_mc2 override in DeepSeek-V4.1-Flash A2 guide
  - 说明：The A2 sections of the DeepSeek-V4.1-Flash tutorial forced "启用 融合 mc2": 2 (CANN MegaMoE) on the 预填充 role. The intended default for this model is 启用 融合 mc2: 0 (融合 MC2 disabled), which is also the code default in vllm asc
- [Issue #26163](https://github.com/vllm-project/vllm-ascend/issues/26163) 进行中
  - 中文：[Feature] Local SSD 卸载 for DeepSeek V4.1 Engram tables on Ascend 950
  - 原文：[Feature]: Local SSD offload for DeepSeek V4.1 Engram tables on Ascend 950
  - 说明：新增 an opt-in, read-only local SSD backend for DeepSeek V4.1 Engram tables on Ascend 950. The two INT8 code tables in the test 检查点 occupy 183.11 GiB. In the current Host UVA path, registered host 显存 holds the codes plus FP32 scal

#### 2026-12-14

- [PR #26106](https://github.com/vllm-project/vllm-ascend/pull/26106) 草稿
  - 中文：[Feature][Engram] 在 Ascend A3 上添加无损 INT8 主机表压缩
  - 原文：[Feature][Engram] Add lossless INT8 host table compression on Ascend A3
  - 说明：DeepSeek V4.1 Flash can use over 200 GiB of registered host 显存 for its INT8 Engram tables even when local DP ranks share them. This PR adds host encoding="pair79" on Ascend A3. On the tested W4A8 检查点 it reduced the two 共享 tab
- [PR #26103](https://github.com/vllm-project/vllm-ascend/pull/26103) 进行中
  - 中文：[Performance][MRv2] Skip batch 元数据 exchange for eager DeepGEMM MegaMoE
  - 原文：[Performance][MRv2] Skip batch metadata exchange for eager DeepGEMM MegaMoE
  - 说明：DeepSeek V4.1 MRv2 预填充 workers using eager DeepGEMM MegaMoE can process different local batch sizes. This removes two sources of 每步 CPU synchronization: - Reuse upstream skip dp coordination() to 避免 exchanging dispatch 元数据
- [PR #25704](https://github.com/vllm-project/vllm-ascend/pull/25704) 已合并
  - 中文：[Doc] 移除 explicit HCCL rootinfo container mounts
  - 原文：[Doc] Remove explicit HCCL rootinfo container mounts
  - 说明：移除 the explicit /etc/hccl rootinfo.json bind mount from 12 Docker launch command examples and from the optional DeepSeek-V4.1-Flash MemCache launch instructions. 更新 the corresponding Chinese translation and keep the remaining /lib/r
- [PR #25891](https://github.com/vllm-project/vllm-ascend/pull/25891) 已合并
  - 中文：[Doc] Translated Doc files 2026-12-13
  - 说明：Auto-Translation Summary Translated 42 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/developer guide/Design Documents/KV 缓存 Pool Guide.po</code - <code /home/r
- [PR #25967](https://github.com/vllm-project/vllm-ascend/pull/25967) 已关闭
  - 中文：[CI] Point the DeepSeek-V4.1 skip reason at #25966
  - 说明：25421 新增 a skip reason for the DeepSeek-V4.1 权重-transfer lane and pointed it at 22162. The local 检查点-layout read was then 拆分 out of 22162 into 25966, so the reason (and the comment above it) now name the wrong PR. This upda
- [PR #26059](https://github.com/vllm-project/vllm-ascend/pull/26059) 进行中
  - 中文：[Performance][Model] 启用 image-level encoder data parallelism for DeepSeek V4.1 on TP ranks
  - 原文：[Performance][Model] Enable image-level encoder data parallelism for DeepSeek V4.1 on TP ranks
  - 说明：DeepSeek V4.1 currently encodes the same images on every TP rank. With --mm-encoder-tp-mode data , this PR 启用 each rank encodes only its assigned images. - When a multi-image eager call has at most one image per rank, we reuse upstream

### DeepSeek V4

#### 2026-12-30

- [PR #28663](https://github.com/vllm-project/vllm-ascend/pull/28663) 已合并
  - 中文：[Refactor][PR #61452 6] 迁移 DeepSeek V4 and TurboQuant caches to native KVCacheLayerConfig and KVCacheGroup
  - 原文：[Refactor][PR #61452 6] Migrate DeepSeek V4 and TurboQuant caches to native KVCacheLayerConfig and KVCacheGroup
  - 说明：Part of 26398 (Stage C / PR 6 of adapting vllm-ascend natively to upstream vLLM PR 61452 and removing vllm ascend/core/KV 缓存 compat.py ). This PR migrates DeepSeek V4 缓存 layers, DeepSeek V4 共享-tuple planning, and TurboQuant KV cac
- [PR #24279](https://github.com/vllm-project/vllm-ascend/pull/24279) 已合并
  - 中文：[Feature][Attention] 新增 MXFP4 索引器 KV 缓存 and use packaged CANN 索引器 ops for DeepSeek-V4 on Ascend 950
  - 原文：[Feature][Attention] Add MXFP4 indexer KV cache and use packaged CANN indexer ops for DeepSeek-V4 on Ascend 950
  - 说明：[Feature][Attention] PR description — 新增 MXFP4 索引器 KV 缓存 and use packaged CANN 索引器 ops for DeepSeek-V4 on Ascend 950 For DeepSeek-V4 on Ascend 950 (A5), 新增 an opt-in MXFP4 索引器 KV 缓存 and put A5 索引器 FP8 and MXFP4 on th
- [PR #29424](https://github.com/vllm-project/vllm-ascend/pull/29424) 进行中
  - 中文：[Bugfix][DeepseekV41] Reject global int8/fp8 KV 缓存 dtype at 配置 time
  - 原文：[Bugfix][DeepseekV41] Reject global int8/fp8 KV cache dtype at config time
  - 说明：Purpose. --kv-缓存-dtype int8 is a global 缓存 dtype, but the DeepSeek-V4.1 DSA path has no quant-aware 注意力 dispatch for its sliding-window, NoPE and draft planes: they keep calling aclnnSparseFlashMla , whose ori kv accepts DT FLOA
- [PR #29387](https://github.com/vllm-project/vllm-ascend/pull/29387) 草稿
  - 中文：[Feature][KV Transfer] Extend Mooncake V2 transforms to heterogeneous DeepSeek V4 Pull
  - 说明：Code-only design reference for 28503 and 26072. This draft brings the heterogeneous DeepSeek V4 A3-to-A5 Pull path into the Mooncake V2 transform framework from 25562 ( 63461a399 ). The single commit includes the prerequisite SFA implementa
- [Issue #29370](https://github.com/vllm-project/vllm-ascend/issues/29370) 进行中
  - 中文：[Doc] Broken "SSD backend guide" anchor in the DeepSeek-V4-Flash Mooncake Store SSD 卸载 section
  - 原文：[Doc]: Broken "SSD backend guide" anchor in the DeepSeek-V4-Flash Mooncake Store SSD offload section
  - 说明：📚 The doc issue In the DeepSeek-V4-Flash tutorial, section 5.2.6 "A2 KV 池化: Mooncake SSD Profile and Memcache Integration" , the sentence Start one master before starting vLLM. These 卸载-on-eviction settings follow the SSD backend

#### 2026-12-29

- [PR #29302](https://github.com/vllm-project/vllm-ascend/pull/29302) 草稿
  - 中文：[Feature][DSV4.1] 新增 FlashInfer QLI and QSLI on Ascend 950
  - 原文：[Feature][DSV4.1] Add FlashInfer QLI and QSLI on Ascend 950
  - 说明：Part of 28718 (WS-3). This draft includes 28955 at aae496162 to exercise the 共享 backend. Review the WS-3 changes only or view the backend dispatch commit. The dependency should land first. Refresh this branch against main before merging
- [PR #28662](https://github.com/vllm-project/vllm-ascend/pull/28662) 已合并
  - 中文：[BugFix][Attention] 修复 low DeepSeek V4 MTP draft acceptance on padded 解码 batches
  - 原文：[BugFix][Attention] Fix low DeepSeek V4 MTP draft acceptance on padded decode batches
  - 说明：Follow-up to 28550. This PR prevents out-of-bounds writes in DeepSeek V4 MTP draft 注意力 and removes the two residual 拷贝 恢复 by 28572. On A3 with TP2 and PCP2, first-position draft acceptance increased from 63.28% to 95.33% . R
- [PR #29271](https://github.com/vllm-project/vllm-ascend/pull/29271) 进行中
  - 中文：[BugFix][EPLB] Count local MoE layers per pipeline stage for DeepSeek V4 and V4.1
  - 说明：Purpose DeepSeek V4 and V4.1 can fail during startup profiling when pipeline parallelism and dynamic EPLB are 启用 together. Each stage reports the full decoder depth, so vLLM allocates a placement row for every layer but registers exper
- [PR #27560](https://github.com/vllm-project/vllm-ascend/pull/27560) 已关闭
  - 中文：[BugFix][KV Pool] Wait for AscendStore block frees before preempting long prefills
  - 说明：A long 预填充 can restart at the same KV pool save boundary until generation times out. This surfaced in the four-card DeepSeek V4 DSpark test during 25751. At 16,384 tokens, DP0 needed 712 more blocks and had 646 free. A bulk save still h
- [PR #29267](https://github.com/vllm-project/vllm-ascend/pull/29267) 进行中
  - 中文：[Performance][DSV4.1] 优化 HcPostPreNorm for 分离式预填充 and 解码 on A2/A3
  - 原文：[Performance][DSV4.1] Optimize HcPostPreNorm for disaggregated prefill and decode on A2/A3
  - 说明：Follow-up to 23403. Related RFC 28480. An earlier revision of 23403 showed a 3%–10% output 吞吐 回退 in a 1P1D 解码-only benchmark with 128K input tokens, 1K output tokens and a 20 ms/token TPOT limit. The merged version kept
- [PR #29237](https://github.com/vllm-project/vllm-ascend/pull/29237) 进行中
  - 中文：[Test] 新增 A5 N10 DSV4.1-Flash three-tier mooncake perf 夜间
  - 原文：[Test] Add A5 N10 DSV4.1-Flash three-tier mooncake perf nightly
  - 说明：Summary 新增 the A5 N10 夜间用例 on a fresh PR based on current main, carrying N10 only. Old PR 24804 and 27474 are left untouched. - Model / topology : deepseek-ai/DeepSeek-V4.1-Flash-1017 , single A5 node, DP8 x TP1 / EP8 via DPVllmRun
- [Issue #29047](https://github.com/vllm-project/vllm-ascend/issues/29047) 已关闭
  - 中文：[Doc] deepseek_v41_qli_candidate.md points to the 移除 csrc/注意力/sparse_flash_mla path (renamed to sparse_flash_mla_vllm)
  - 原文：[Doc]: deepseek_v41_qli_candidate.md points to the removed csrc/attention/sparse_flash_mla path (renamed to sparse_flash_mla_vllm)
  - 说明：📚 The doc issue docs/source/developer guide/deepseek v41 qli candidate.md — the SparseFlashMla paragraph that contrasts the A2/A3 and A5 (Ascend 950) compilation matrices — ends with: The full compilation matrix is in csrc/注意力/稀疏
- [PR #29048](https://github.com/vllm-project/vllm-ascend/pull/29048) 已合并
  - 中文：[Doc] 修复 the renamed sparse_flash_mla docs path in the QLI candidate guide
  - 原文：[Doc] Fix the renamed sparse_flash_mla docs path in the QLI candidate guide
  - 说明：<!-- BEFORE SUBMITTING, PLEASE READ -- Fixes a stale path in docs/source/developer guide/deepseek v41 qli candidate.md . The SparseFlashMla paragraph that contrasts the A2/A3 and A5 (Ascend 950) compilatio

#### 2026-12-28

- [PR #29077](https://github.com/vllm-project/vllm-ascend/pull/29077) 进行中
  - 中文：[Bugfix][Model] Set num_moe_layers on the DSpark draft so EPLB registers it
  - 说明：Fixes 29076. The DSpark draft model ( DSparkDeepseekV41ForCausalLM ) never sets num moe layers , so vLLM's is mixture of experts() returns False for it and EPLB skips the draft in maybe register speculator() . The draft's MoE layers are sti
- [PR #28986](https://github.com/vllm-project/vllm-ascend/pull/28986) 进行中
  - 中文：[BugFix][Quantization] 修复 DeepSeek V4 MXFP8 direct reload and 新增 NPU IPC 回退 coverage
  - 原文：[BugFix][Quantization] Fix DeepSeek V4 MXFP8 direct reload and add NPU IPC regression coverage
  - 说明：修复 stale 解码 results after Direct reload of ModelSlim W8A8 MXFP8 权重 on DeepSeek V4 and 新增 an end-to-end 回退 test for DeepSeek-V4-Flash. Problem. A Direct reload could complete successfully while the captured 解码 graph co
- [PR #28967](https://github.com/vllm-project/vllm-ascend/pull/28967) 进行中
  - 中文：[BugFix] Report only locally loaded DeepSeek expert 权重
  - 原文：[BugFix] Report only locally loaded DeepSeek expert weights
  - 说明：Purpose With expert parallelism, DeepSeek V4, V4 MTP and V4.1 can report another rank's 检查点 权重 as loaded. Skipping a non-local expert advances the inner chunk loop, leaving the outer loop to record the original name. A skipped e
- [PR #28955](https://github.com/vllm-project/vllm-ascend/pull/28955) 进行中
  - 中文：[Feature][DSV4.1] 新增 opt-in FlashInfer 稀疏 MLA on Ascend 950
  - 原文：[Feature][DSV4.1] Add opt-in FlashInfer sparse MLA on Ascend 950
  - 说明：Refs 28718 (WS-1). - Purpose — DeepSeek V4.1 users on Ascend 950 can opt into FlashInfer 稀疏 MLA with --注意力-backend FLASHINFER MLA 稀疏 DSV41 for 预填充 and 解码 regardless of core count. 28551 targets three 解码 operators o
- [PR #23403](https://github.com/vllm-project/vllm-ascend/pull/23403) 已合并
  - 中文：[Performance][DSV4.1] 在 A2/A3 上跨解码器边界融合 mHC 和 RMSNorm
  - 原文：[Performance][DSV4.1] Fuse mHC and RMSNorm across decoder boundaries on A2/A3
  - 说明：DeepSeek V4.1 Flash runs mHC Post, mHC Pre, and RMSNorm as separate operators at the boundaries between 注意力 and FFN. This PR adds a single AscendC operator, HcPostPreNorm , to combine those stages on Ascend A2/A3. The fusion reduces o
- [PR #28940](https://github.com/vllm-project/vllm-ascend/pull/28940) 进行中
  - 中文：[Performance][Engram] Batch TP all_gather across Host-UVA Engram layers when dp=1, tp>1
  - 说明：1. Purpose : 减少 redundant TP all gather collective launches in DeepseekV41Model.prepare engram when running Host-UVA Engram ( --engram-配置 '{"cpu 卸载":true}' , reader is None ) with dp size == 1, tp size 1 (e.g., 8-card TP8 servi
- [PR #26328](https://github.com/vllm-project/vllm-ascend/pull/26328) 已关闭
  - 中文：[Test] 新增 a stack-dump diagnostic case for the DSV4.1 Flash FP8 memcache 挂起 on A5
  - 原文：[Test] Add a stack-dump diagnostic case for the DSV4.1 Flash FP8 memcache hang on A5
  - 说明：Diagnostic pull request, not meant to be merged. The 夜间-A5 runs 48945645962 and 49711298681 of kv-pool-dsv41-flash-fp8-memcache-a5 from 24858 failed with Timed out waiting for data parallel worker 0 to start and the label ENV BLOCKED .

#### 2026-12-27

- [PR #28832](https://github.com/vllm-project/vllm-ascend/pull/28832) 进行中
  - 中文：[Performance][PrefixCache] Decouple 前缀 hashing and recovery for compressed hybrid KV
  - 原文：[Performance][PrefixCache] Decouple prefix hashing and recovery for compressed hybrid KV
  - 说明：On Ascend, DeepSeek-V4 C128 compressed MLA layers pack 32/64/128 compressed states per physical page ( --block-size 32/64/128 ), producing a logical block size of 4,096 / 8,192 / 16,384 tokens . Because upstream vLLM currently limits sub-bl
- [PR #28814](https://github.com/vllm-project/vllm-ascend/pull/28814) 草稿
  - 中文：[Test][Misc] 新增 A5 DSV4.1-Flash Memcache KV pool cases and /.dockerenv fixture
  - 原文：[Test][Misc] Add A5 DSV4.1-Flash Memcache KV pool cases and /.dockerenv fixture
  - 说明：Three changes for the A5 DeepSeek-V4.1-Flash DP8 memcache KV pool case, in three commits. 1. test(kv pool): 新增 A5 DeepSeek-V4.1-Flash DP8 memcache KV pool case - Adds tests/SIT/cases/features/kv pool/test dsv41 flash fp8 memcache a5.py : D

#### 2026-12-26

- [Issue #13599](https://github.com/vllm-project/vllm-ascend/issues/13599) 已关闭
  - 中文：[Bug] DeepSeek-v4-flash-0731推理报错
  - 原文：[Bug]: DeepSeek-v4-flash-0731推理报错
- [PR #28572](https://github.com/vllm-project/vllm-ascend/pull/28572) 已合并
  - 中文：[BugFix][Model] 恢复 DeepSeek V4 residual clones to recover MTP acceptance
  - 原文：[BugFix][Model] Restore DeepSeek V4 residual clones to recover MTP acceptance
  - 说明：Fixes 28550. DeepSeek V4 Flash with three MTP draft tokens passes the output 前缀 checks but can stop accepting draft tokens during 解码. In the no-pool leg on four A3 devices, three consecutive reporting intervals showed zero accepted
- [Issue #28550](https://github.com/vllm-project/vllm-ascend/issues/28550) 进行中
  - 中文：[Bug][CI] DeepSeek V4 MTP acceptance regressed from 0.709 to 0.452 on main (a3-4 dsv4_pcp2 pool case fails for every PR that selects it)
  - 说明：tests/e2e/pull request/four card/上下文并行/pool/test deepseek v4 pool.py::test deepseek v4 dsa pcp mtp pool watch (started from PR e2e, a3-4 card partition, main vLLM lane cd32c411 ) now fails on current main at draft position 0: The

#### 2026-12-25

- [PR #28199](https://github.com/vllm-project/vllm-ascend/pull/28199) 已合并
  - 中文：[Doc] Clarify MemFabric UBoE settings for DeepSeek V4 MemCache 池化
  - 原文：[Doc] Clarify MemFabric UBoE settings for DeepSeek V4 MemCache pooling
  - 说明：The DeepSeek V4 Flash, V4 Pro and V4.1 Flash tutorials recommend switching to device uboe for every UBoE deployment. The MemFabric A5 hardware 支持 table distinguishes server models and library versions. On supported UBoE systems, the 1.
- [PR #27646](https://github.com/vllm-project/vllm-ascend/pull/27646) 已合并
  - 中文：[Performance] 减少 DeepSeek V4 peak activation 显存 with Breakable ACLGraph
  - 原文：[Performance] Reduce DeepSeek V4 peak activation memory with Breakable ACLGraph
  - 说明：This PR addresses the activation 显存 issue reported in 27638 while validating 25751. vLLM Ascend has deprecated the torch.compile model path and plans to 移除 it (RFC 21081). The compiled graph can release intermediate tensors after th
- [PR #28200](https://github.com/vllm-project/vllm-ascend/pull/28200) 已合并
  - 中文：[Doc][v0.34.0] Clarify MemFabric UBoE settings for DeepSeek V4 MemCache 池化
  - 原文：[Doc][v0.34.0] Clarify MemFabric UBoE settings for DeepSeek V4 MemCache pooling
  - 说明：The DeepSeek V4 Flash, V4 Pro and V4.1 Flash tutorials recommend switching to device uboe for every UBoE deployment. The MemFabric A5 hardware 支持 table distinguishes server models and library versions. On supported UBoE systems, the 1.
- [Issue #28417](https://github.com/vllm-project/vllm-ascend/issues/28417) 进行中
  - 中文：[RFC] Batch invariance and 预填充/解码 alignment for DeepSeek V4 on Ascend
  - 原文：[RFC]: Batch invariance and prefill/decode alignment for DeepSeek V4 on Ascend
  - 说明：Motivation. DeepSeek-V4-Flash can produce the same token in two batches while leaving different state for the next step. We want batch invariance (BI) and 预填充/解码 (P/D) alignment on Ascend A3 with BFloat16 权重 and Model Runner V2
- [PR #27726](https://github.com/vllm-project/vllm-ascend/pull/27726) 已合并
  - 中文：[Test][KV Cache] Check DeepSeek V4 managers on planned 缓存 groups
  - 原文：[Test][KV Cache] Check DeepSeek V4 managers on planned cache groups
  - 说明：The DeepSeek V4 grouping test can fail in a fresh pytest worker. It asks the process-wide KVCacheSpecRegistry for the manager of an MLA spec, but the registry is empty unless an earlier test has populated it. The v0.35.0 CI job returned Non

#### 2026-12-24

- [PR #28257](https://github.com/vllm-project/vllm-ascend/pull/28257) 已合并
  - 中文：[Test] 更新 DeepSeek-V4 A3 gsm8k baseline to 557
  - 原文：[Test] Update DeepSeek-V4 A3 gsm8k baseline to 557
  - 说明：Follow up 27962 for the DeepSeek-V4-Flash-DSpark-BF16-A3 case: lower the perf gsm8k 2k baseline from the five-run mean ( 573.95448 ) to the integer baseline value 557 . - tests/SIT/cases/models/configs/DeepSeek/DeepSeek-V4-Flash-DSpark-BF16
- [PR #28130](https://github.com/vllm-project/vllm-ascend/pull/28130) 进行中
  - 中文：[Performance][DeepSeek-V41] Bound inflight eager PCP 预填充 注意力 layers with PrefillLayerWindow
  - 原文：[Performance][DeepSeek-V41] Bound inflight eager PCP prefill attention layers with PrefillLayerWindow
  - 说明：新增 an opt-in PrefillLayerWindow ( additional 配置.dsv41 pcp 预填充 max inflight layers , default 0 = disabled) to bound how many eager DeepSeek-V4.1 PCP 预填充 注意力 layers the host can enqueue ahead of the NPU compute stream. Duri

#### 2026-12-23

- [PR #27962](https://github.com/vllm-project/vllm-ascend/pull/27962) 已合并
  - 中文：[Test] 更新 DeepSeek-V4 A3 gsm8k baseline to five-run mean
  - 原文：[Test] Update DeepSeek-V4 A3 gsm8k baseline to five-run mean
  - 说明：更新 the perf gsm8k 2k baseline of the DeepSeek-V4-Flash-DSpark-BF16-A3 case to the mean of five A3-560T 夜间 measurements. The five output-吞吐 results were collected across five A3-560T runner instances, all using the same case
- [PR #22872](https://github.com/vllm-project/vllm-ascend/pull/22872) 已关闭
  - 中文：[Performance][DSv4] 优化 DSA 注意力和 MoE MXFP8 收集中的 PCP 预填充
  - 原文：[Performance][DSv4] Optimize PCP prefill across DSA attention and MoE MXFP8 gather
  - 说明：This PR consolidates three 预填充 优化 for DeepSeek-V4 ( W4A8MXFP ) under 预填充 Context Parallelism ( pcp size 1 ) on Ascend A5 (superseding closed 23241 and rebased cleanly on origin/main 3a58e9ab4 , compatible with merged 2223
- [Issue #21406](https://github.com/vllm-project/vllm-ascend/issues/21406) 已关闭
  - 中文：[Bug] DSV4.1 on A2 "Failed to mount segment: INVALID_PARAMS" while 启用 mooncake 池化
  - 原文：[Bug]: DSV4.1 on A2 "Failed to mount segment: INVALID_PARAMS" while enable mooncake pooling
- [PR #27926](https://github.com/vllm-project/vllm-ascend/pull/27926) 进行中
  - 中文：[Refactor] 支持 CANN-delivered DSA, mHC, and partial RoPE ops via HardwareCapability （Dsv4 flash）
  - 原文：[Refactor] Support CANN-delivered DSA, mHC, and partial RoPE ops via HardwareCapability （Dsv4 flash）
  - 说明：This PR introduces capability-gated 路由 ( HardwareCapability ) centralized in DeviceOperator ( vllm ascend/device/device op.py ) to consolidate in-tree custom operators used by DeepSeek-V4 DSA/mHC/RoPE paths onto CANN-delivered and PTA
- [Issue #25764](https://github.com/vllm-project/vllm-ascend/issues/25764) 已关闭
  - 中文：[Bug]: 0.34.0rc1版本 650e两两背靠背组集群，不同集群间通过uboe全互联，dsv4.1 flash开启池化失败
- [Issue #21821](https://github.com/vllm-project/vllm-ascend/issues/21821) 已关闭
  - 中文：[Bug] A2 X86 部署dsv4.1-flash-1017-w8a8模型PD分离时，D节点出现: Mooncake transfer failed for request.
  - 原文：[Bug]: A2 X86 部署dsv4.1-flash-1017-w8a8模型PD分离时，D节点出现: Mooncake transfer failed for request.
- [PR #27817](https://github.com/vllm-project/vllm-ascend/pull/27817) 进行中
  - 中文：[Performance] 减少 DeepSeek V4 RoPE table initialization 显存
  - 原文：[Performance] Reduce DeepSeek V4 RoPE table initialization memory
  - 说明：DeepSeek V4 and V4.1 construct full, 交错 FP32 RoPE tables during model initialization. At 长上下文 lengths the full position-angle matrix and trigonometric intermediates increase peak 显存. Build the tables directly in contigu

#### 2026-12-22

- [PR #27711](https://github.com/vllm-project/vllm-ascend/pull/27711) 草稿
  - 中文：Upstream/a6 dsv4 flash pr
  - 说明：[RFC] Refs 26616 ( : Phased 支持 for Ascend 960 (A6) on vLLM Ascend). Builds on 27298 and 27587. This PR enables DeepSeek-V4 Flash on Ascend 960 ( ascend960dt / ascend960pr , A6) using HardwareProfile capability gates ( 10 files, +233 / -5
- [PR #25751](https://github.com/vllm-project/vllm-ascend/pull/25751) 已合并
  - 中文：[Feature][可中断 ACLGraph][2/N] 将 DeepSeek V4 和 V4.1 从 torch.compile 迁移出去
  - 原文：[Feature][Breakable ACLGraph][2/N] Migrate DeepSeek V4 and V4.1 away from torch.compile
  - 说明：移除 the Ascend import-time default that sets VLLM USE BREAKABLE CUDAGRAPH=0 , along with its startup log. This lets the pinned upstream vLLM choose Breakable ACLGraph for eligible architectures when the environment variable is unset, inc
- [Issue #27638](https://github.com/vllm-project/vllm-ascend/issues/27638) 进行中
  - 中文：[Bug] Enabling Breakable ACLGraph increases peak activation 显存 and exposes repeated preemption in KV pool scheduling for DeepSeek-V4 DSpark
  - 原文：[Bug]: Enabling Breakable ACLGraph increases peak activation memory and exposes repeated preemption in KV pool scheduling for DeepSeek-V4 DSpark
  - 说明：We first saw this timeout in the four-card Model Runner V2 DSpark test while validating 25751. The local 前缀-缓存 control (B) completed, but the Memcache KV pool run (A) timed out during generation with a 36,408-token performance prompt
- [PR #16689](https://github.com/vllm-project/vllm-ascend/pull/16689) 已关闭
  - 中文：[Feature][dsv4.1][Engram] 新增 host-backed VMM Engram
  - 原文：[Feature][dsv4.1][Engram] Add host-backed VMM Engram
  - 说明：Follow-up to merged 16544 ( 200309da4198f8c150d4dd365e55e98cb88b8400 ). This is an optional model backend, not an example. It adds persistent host-backed VMM Engram storage and direct NPU gather/dequantization. Rebased onto main d4511510e15
- [PR #27597](https://github.com/vllm-project/vllm-ascend/pull/27597) 进行中
  - 中文：[Performance][SpecDecode] 避免 DSpark placeholder vocabulary allocations on Ascend
  - 原文：[Performance][SpecDecode] Avoid DSpark placeholder vocabulary allocations on Ascend
  - 说明：Ports vllm-project/vllm 54820 to DeepSeek V4 and V4.1 on Ascend. Related to 27219. 共享 drafts skip temporary embedding and LM head allocations. Both models check the draft’s ModelSlim 元数据 during initialization, before or after weigh
- [PR #24581](https://github.com/vllm-project/vllm-ascend/pull/24581) 已关闭
  - 中文：[Feature]为 Ascend 950 捆绑 FlashMLA 稀疏注意力运算符
  - 原文：[Feature]Bundle FlashMLA sparse-attention operators for Ascend 950
  - 说明：Bundles the FlashMLA Ascend 稀疏-注意力 operators used by the DeepSeek V4 family into the A5 wheel: CMake fetches a pinned upstream revision, a small builder compiles it, and the resulting library is installed next to vllm ascend C.so

#### 2026-12-21

- [Issue #8963](https://github.com/vllm-project/vllm-ascend/issues/8963) 已关闭
  - 中文：[Doc] Functional Verification步骤注释不全的问题
  - 原文：[Doc]: Functional Verification步骤注释不全的问题
  - 说明：[{ "role": "user", "content": "Who are you?" }] 📚 The doc issue curl \ -H "Content-Type: application/json" \ -d '{ "model": "deepseek v4", "messages": , "max tokens": 256, "temperature": 0 }' 第一行node0 ip和port没有注释要用户替换为实际值， Suggest a poten
- [PR #27362](https://github.com/vllm-project/vllm-ascend/pull/27362) 已合并
  - 中文：[Doc] Explain node0_ip in DeepSeek V4 service verification examples
  - 说明：This PR fixes the documentation feedback in 8963. Issue 8963 pointed out that the verification curl examples in the DeepSeek V4 tutorials use placeholders such as <node0 ip without explaining what users should replace them with. The issue r
- [PR #27389](https://github.com/vllm-project/vllm-ascend/pull/27389) 已关闭
  - 中文：[Performance][SpecDecode] 避免 DSpark placeholder vocabulary allocations on Ascend
  - 原文：[Performance][SpecDecode] Avoid DSpark placeholder vocabulary allocations on Ascend
  - 说明：Ascend adaptation of upstream vllm-project/vllm 54820 (tracked in 27219, section 2). DeepSeek V4 / V4.1 DSpark draft models currently construct transient full-vocabulary VocabParallelEmbedding / ParallelLMHead placeholders in init , then ei
- [PR #27451](https://github.com/vllm-project/vllm-ascend/pull/27451) 草稿
  - 中文：[Perf][DSV4.1] 新增 opt-in latency_specialized TP8 解码 backend for DeepSeek-V4.1
  - 原文：[Perf][DSV4.1] Add opt-in latency_specialized TP8 decode backend for DeepSeek-V4.1
  - 说明：Summary This PR introduces an opt-in latency specialized TP8 解码 backend for DeepSeek-V4.1 on Ascend 950DT ( --additional-配置 '{"解码 backend":"latency specialized"}' ), cleanly delegating NPU-specific pure-AscendC AOT 内核 to th

#### 2026-12-20

- [PR #26945](https://github.com/vllm-project/vllm-ascend/pull/26945) 已合并
  - 中文：[BugFix][DeepSeek V4] 在 Hash-MoE 的后续管道阶段保留令牌 ID
  - 原文：[BugFix][DeepSeek V4] Keep token IDs on later pipeline stages for Hash-MoE
  - 说明：Text-only DeepSeek V4 can fail during startup when a pipeline stage after the first owns a Hash-MoE layer. Model Runner V2 clears input ids on those stages by default. Hash-MoE needs the original token IDs to select rows in tid2eid , even w

#### 2026-12-18

- [PR #26980](https://github.com/vllm-project/vllm-ascend/pull/26980) 进行中
  - 中文：[BugFix][Model] Preserve pre-expanded DeepSeek V4 image prompts on v0.30.0
  - 说明：The verl A3 recipe can pass DeepSeek V4 Vision token IDs that already contain complete image blocks. The original placeholder has been consumed, so the standard replacement path cannot locate the images. When the replacement target is absen
- [PR #26410](https://github.com/vllm-project/vllm-ascend/pull/26410) 已合并
  - 中文：[BugFix][v0.34.0] 在 BF16 直接重新加载期间保留 DeepSeek-V4 wo_a 存储（#24641）
  - 原文：[BugFix][v0.34.0] Preserve DeepSeek-V4 wo_a storage during BF16 direct reload(#24641)
  - 说明：This PR backports the DeepSeek-V4 BF16 wo a storage 修复 to releases/v0.34.0 . On main , 23156 introduced the address-preserving path for the verified vLLM revision, and 24641 移除 the version check when the supported release moved to v0.
- [PR #26944](https://github.com/vllm-project/vllm-ascend/pull/26944) 草稿
  - 中文：[BugFix][v0.27.1rc] 修复 DeepSeek V4 的 DSpark V2 图捕获和 SWA 索引重放
  - 原文：[BugFix][v0.27.1rc] Fix DSpark V2 graph capture and SWA index replay for DeepSeek V4
  - 说明：This 修复 targets releases/v0.27.1rc (vLLM 0.27.1). The non-causal DeepSeek V4 DSpark path in this branch fails at two points with Model Runner V2 and FULL 解码 ONLY . 1. DFlash builds a dummy batch with zero positions but omits them when
- [PR #26643](https://github.com/vllm-project/vllm-ascend/pull/26643) 已合并
  - 中文：[Doc] 修复DeepSeek-V4教程中的950DT EP设置和CPU绑定
  - 原文：[Doc] Fix 950DT EP settings and CPU binding in DeepSeek-V4 tutorials
  - 说明：This PR corrects the Ascend 950DT deployment guides for DeepSeek-V4-Pro and DeepSeek-V4-Flash. - DeepSeek-V4-Pro — In Section 9.1, Table 2, change EP 切换 from Off to On for both the 950DT 预填充 Pool and 解码 Pool. In Sections 5.2 and

#### 2026-12-17

- [PR #26644](https://github.com/vllm-project/vllm-ascend/pull/26644) 已合并
  - 中文：[Doc][v0.34.0] 修复 950DT EP settings and CPU binding in DeepSeek-V4 tutorials
  - 原文：[Doc][v0.34.0] Fix 950DT EP settings and CPU binding in DeepSeek-V4 tutorials
  - 说明：This PR corrects the Ascend 950DT deployment guides for DeepSeek-V4-Pro and DeepSeek-V4-Flash on releases/v0.34.0 . - DeepSeek-V4-Pro — In Section 9.1, Table 2, change EP 切换 from Off to On for both the 950DT 预填充 Pool and 解码 Pool
- [PR #26127](https://github.com/vllm-project/vllm-ascend/pull/26127) 已合并
  - 中文：[CI] Set a 300s default HCCL timeout for five DeepSeek V4 and Qwen3.6 投机 test files
  - 原文：[CI] Set a 300s default HCCL timeout for five DeepSeek V4 and Qwen3.6 speculative test files
  - 说明：In a failed A3 four-card run, pytest reported four failures at 11:15:07 UTC. TP3 and TP2 logged notify wait timeout with timeout=1836s at 11:43:11 and 11:43:20. The test group ended at 11:43:46, 28m39s after the pytest summary. Apply pytest
- [PR #26614](https://github.com/vllm-project/vllm-ascend/pull/26614) 已关闭
  - 中文：[BugFix][KV Cache] 恢复 BLNHC for DeepSeek V4 and V4.1
  - 原文：[BugFix][KV Cache] Restore BLNHC for DeepSeek V4 and V4.1
  - 说明：After 25388, the DeepSeek V4 and V4.1 DSA backends advertise only LBNHC and LBHNC . DCP can require a block-outer layout when KV page sizes differ. Advertising BLNHC alone still sends those requests to the legacy allocator. On V4 the compre
- [PR #15751](https://github.com/vllm-project/vllm-ascend/pull/15751) 已关闭
  - 中文：[Feature][Ops] 支持 original 稀疏 indices in SCFA
  - 原文：[Feature][Ops] Support original sparse indices in SCFA
  - 说明：This operator follow-up is stacked directly on 15457. DeepSeek V4 Vision builds ori 稀疏 indices for bidirectional 注意力 inside image spans, but the arch32 SCFA 内核 currently reads original K/V through the contiguous paged-attentio
- [PR #15330](https://github.com/vllm-project/vllm-ascend/pull/15330) 已关闭
  - 中文：[Draft][KV Offload] Prepare DeepSeek V4 c4 缓存 路由
  - 原文：[Draft][KV Offload] Prepare DeepSeek V4 c4 cache routing
  - 说明：Summary This is the first implementation slice for DeepSeek V4 稀疏 KV 缓存 卸载 on Ascend. - route only DeepSeek V4 c4 main 注意力 缓存 specs to host residency - keep c128, SWA, 压缩器 state, and 索引器 caches device-residen
- [PR #15217](https://github.com/vllm-project/vllm-ascend/pull/15217) 已关闭
  - 中文：[BugFix] 新增 hf_to_vllm_mapper to DeepSeekV4 model class
  - 原文：[BugFix] Add hf_to_vllm_mapper to DeepSeekV4 model class
  - 说明：This pull request refactors the 权重 加载 logic in AscendDeepseekV4ForCausalLM to use the WeightsMapper utility instead of manual string replacements. Normally model classes contain hf to vllm mapper instance that renames modules on lo
- [PR #14219](https://github.com/vllm-project/vllm-ascend/pull/14219) 已关闭
  - 中文：[Performance] 优化 stream handling and residual copy in deepseekv4
  - 原文：[Performance] Optimize stream handling and residual copy in deepseekv4
  - 说明：The execution of torch.npu.current stream introduces overhead. Profiling shows it causes NPU bubbles. Reusing the stream object removes these bubbles No. Re-run deepseek-v4 with dspark speculat
- [PR #11386](https://github.com/vllm-project/vllm-ascend/pull/11386) 已关闭
  - 中文：[Feature] 支持 IndexCache in context-parallel DSA path
  - 原文：[Feature] Support IndexCache in context-parallel DSA path
  - 说明：The index 缓存 feature (启用 via --hf-overrides '{"use index 缓存": true, "index topk pattern": "..."}' ) lets DeepSeek-V4 layers reuse the 索引器's top-k indices across layers instead of recomputing them every layer. The index topk p

#### 2026-12-16

- [PR #24564](https://github.com/vllm-project/vllm-ascend/pull/24564) 已合并
  - 中文：[Performance][DSV4.1] 避免 redundant concatenation in DSpark context KV projection
  - 原文：[Performance][DSV4.1] Avoid redundant concatenation in DSpark context KV projection
  - 说明：DeepSeek V4.1 DSpark currently splits the normalized context KV tensor, applies RoPE, and concatenates the two segments into a new tensor. ComplexExpRotaryEmbedding.forward already 拷贝 the rotated result back into its input view. Therefo
- [PR #26338](https://github.com/vllm-project/vllm-ascend/pull/26338) 已合并
  - 中文：[Doc][v0.34.0] Backport DeepSeek V4 and V4.1 A3 deployment fixes from #26035
  - 说明：Backports 26035 (0774af92df68) to releases/v0.34.0 . The release branch still has all three outdated A3 instructions. - Set HCCL BUFFSIZE=2400 in the DeepSeek-V4-Flash single-node A3 example in section 5.1. Keep the 950DT and A2 settings un

#### 2026-12-15

- [PR #26035](https://github.com/vllm-project/vllm-ascend/pull/26035) 已合并
  - 中文：[Doc] 更新 A3 deployment instructions for DeepSeek V4 and V4.1
  - 原文：[Doc] Update A3 deployment instructions for DeepSeek V4 and V4.1
  - 说明：Set HCCL BUFFSIZE=2400 in the DeepSeek-V4-Flash single-node A3 example in section 5.1. - 移除 the separate kv port assignment from the DeepSeek-V4-Pro A3 worker instructions in sections 5.2 and 5.3. The worker runs the second pipeline s
- [PR #22505](https://github.com/vllm-project/vllm-ascend/pull/22505) 已合并
  - 中文：[BugFix][LoRA] 应用 DeepSeek V4 压缩器和 wo_a 适配器
  - 原文：[BugFix][LoRA] Apply DeepSeek V4 compressor and wo_a adapters
  - 说明：DeepSeek V4 declares LoRA 支持, but Ascend's 融合 压缩器 and grouped output BMM read base 权重 directly. Nonzero adapters for main/索引器 压缩器.wkv , 压缩器.wgate , and wo a therefore have no effect. This is the Ascend
- [PR #26273](https://github.com/vllm-project/vllm-ascend/pull/26273) 进行中
  - 中文：[Refactor][A5] Retire custom IndexerCompressEpilogV2
  - 说明：迁移 DeepSeek V4 A5 C4 paged 索引器 writes to CANN 索引器 quant 缓存 with scale rounding disabled. 移除 the legacy source, build entry and Torch/Meta registrations following 24626. 拆分 from 26266. On Ascend 950DT / CANN 9.3.0.P253
- [PR #15818](https://github.com/vllm-project/vllm-ascend/pull/15818) 已关闭
  - 中文：[CI][MRV2] 新增 DeepSeek V4 MRV2 夜间用例
  - 原文：[CI][MRV2] Add DeepSeek V4 MRV2 nightly cases
  - 说明：新增 five DeepSeek V4 夜间 configurations for Model Runner V2: - Flash single-node - Flash PD-前缀 - Pro DSpark PD-前缀 - Pro DSpark 1M-PD - Pro MTP PD-前缀 The PR also prevents the Chinese Read the Docs build from resolving tools/b
- [PR #26202](https://github.com/vllm-project/vllm-ascend/pull/26202) 进行中
  - 中文：[Performance][DSV4.1] 新增 融合 TP-MoE MLP for DeepSeek-V4.1
  - 原文：[Performance][DSV4.1] Add fused TP-MoE MLP for DeepSeek-V4.1
  - 说明：On single-node 8×Ascend 950DT (A5), 服务 DeepSeek-V4.1-Flash currently relies on DP/EP (e.g., DP=8, EP=8), which incurs higher per-request 解码 latency at low concurrency ( concurrency < ep size ) and fragments KV 缓存 across 8 indepe
- [Issue #19116](https://github.com/vllm-project/vllm-ascend/issues/19116) 已关闭
  - 中文：[Bug] 投机 execution must be 启用 on all DeepSeek-V4-Flash-0731-W8A8 PD nodes. In some scenarios with high concurrency, enabling dspark will significantly increase the TTFT, in some cases even increasing it by several times.
  - 原文：[Bug]: Speculative execution must be enabled on all DeepSeek-V4-Flash-0731-W8A8 PD nodes. In some scenarios with high concurrency, enabling dspark will significantly increase the TTFT, in some cases even increasing it by several times.
- [PR #25746](https://github.com/vllm-project/vllm-ascend/pull/25746) 已合并
  - 中文：[Performance][DSV4.1] Reuse packed QKV and 融合 KV write in DSpark draft
  - 原文：[Performance][DSV4.1] Reuse packed QKV and fused KV write in DSpark draft
  - 说明：What this PR does The DeepSeek-V4.1 DSpark drafter never used the target's 融合 FlashMLA 解码 path: it projected Q-A and WKV with two separate quantized GEMMs, normalized and rotated its context KV through separate 内核, and its decod
- [PR #26154](https://github.com/vllm-project/vllm-ascend/pull/26154) 草稿
  - 中文：[Performance][DSA] 融合 DeepSeek V4 缓存 slot formatting on Atlas A2
  - 原文：[Performance][DSA] Fuse DeepSeek V4 cache slot formatting on Atlas A2
  - 说明：Pack one-dimensional DSA 缓存 slot IDs into int32 block/offset pairs in one Triton launch on Atlas A2. The DeepSeek V4 SWA and draft 元数据 builders consume these pairs. Padded slots still produce (-1, -1) . The existing formatter covers

### DeepSeek V4 Pro

#### 2026-12-30

- [Issue #28538](https://github.com/vllm-project/vllm-ascend/issues/28538) 已关闭
  - 中文：[Bug][Recipe] ascend_pd_a2 preset cannot start: --启用-sleep-mode and PYTORCH_NPU_ALLOC_CONF=expandable_segments:True are mutually exclusive
  - 原文：[Bug][Recipe] ascend_pd_a2 preset cannot start: --enable-sleep-mode and PYTORCH_NPU_ALLOC_CONF=expandable_segments:True are mutually exclusive
  - 说明：The ascend pd a2 preset for DeepSeek-V4-Pro ships two settings that cannot coexist: every engine command passes --启用-sleep-mode and exports PYTORCH NPU ALLOC CONF=expandable segments:True . Sleep mode routes 权重 加载 through CaMem
- [PR #28745](https://github.com/vllm-project/vllm-ascend/pull/28745) 已合并
  - 中文：[BugFix][Recipe] 修复 the DeepSeek-V4-Pro A2 PD sleep mode conflict
  - 原文：[BugFix][Recipe] Fix the DeepSeek-V4-Pro A2 PD sleep mode conflict
  - 说明：Partially addresses 28538 Purpose. The DeepSeek-V4-Pro ascend pd a2 preset generates commands for four 预填充 and four 解码 nodes. The pinned v0.32.0rc1 image rejects expandable segments:True with --启用-sleep-mode during model 加载
- [Issue #28532](https://github.com/vllm-project/vllm-ascend/issues/28532) 已关闭
  - 中文：[Performance][Recipe] ascend_a2_w4a8_multinode_dep preset: max_num_seqs=16 caps 吞吐 on long-context DeepSeek-V4-Pro workloads
  - 原文：[Performance][Recipe] ascend_a2_w4a8_multinode_dep preset: max_num_seqs=16 caps throughput on long-context DeepSeek-V4-Pro workloads
  - 说明：The ascend a2 w4a8 multinode dep preset for DeepSeek-V4-Pro ships a batching 配置 that caps 服务 吞吐 on long-context workloads, regardless of how much concurrency the client offers. On a 4-node Atlas 800I A2 (DP4 x TP8 =
- [PR #29005](https://github.com/vllm-project/vllm-ascend/pull/29005) 已合并
  - 中文：[Doc][Recipe] 补充文档 A2 multi-node DP batching limits for DeepSeek-V4-Pro
  - 原文：[Doc][Recipe] Document A2 multi-node DP batching limits for DeepSeek-V4-Pro
  - 说明：Purpose / 目的 Section 9.1 of the DeepSeek-V4-Pro tutorial lists recommended configurations only for the PD-disaggregated A3 and Ascend 950DT deployments (Tables 1 and 2). The A2 co-located DP4/TP8 example in Section 5.1 has no entry there, s

#### 2026-12-24

- [PR #27857](https://github.com/vllm-project/vllm-ascend/pull/27857) 已合并
  - 中文：[Doc][Recipe] 新增 DeepSeek-V4-Pro 950DT two-node, PD and Memcache presets
  - 原文：[Doc][Recipe] Add DeepSeek-V4-Pro 950DT two-node, PD and Memcache presets
  - 说明：新增 three presets for the original DeepSeek-V4-Pro-0813 检查点 on Ascend 950DT. They use the Python frontend, 1M context and five-token DSpark. The deployment settings come from releases/v0.34.0 at d10a1ff4. That branch pins vLLM Ascend

#### 2026-12-23

- [PR #28011](https://github.com/vllm-project/vllm-ascend/pull/28011) 进行中
  - 中文：[Doc] 更新 ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials(from #27978)
  - 原文： [Doc] Update ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials(from #27978) 
  - 说明：Backports to releases/v0.34.0. Raise ASCEND TRANSFER TIMEOUT from 10000 to 20000 ms in the GLM-5.2 and DeepSeek-V4-Pro tutorials, the GLM5.2 zh CN translation, and the GLM-5.2, GLM-5.3 and DeepSeek-V4-Pro recipes. After a bond member comes
- [PR #26872](https://github.com/vllm-project/vllm-ascend/pull/26872) 已关闭
  - 中文：[BugFix][配方] 为 DeepSeek-V4-Pro 输出每个节点的 DP 启动标志
  - 原文：[BugFix][Recipe] Emit per-node DP launch flags for DeepSeek-V4-Pro
  - 说明：ascend a2 w4a8 multinode dep documented the per-node launch flags in its runbook but never asked the builder to emit them. On current main every follower command carries --data-parallel-start-rank but no --headless , so the operator still h
- [PR #28004](https://github.com/vllm-project/vllm-ascend/pull/28004) 已关闭
  - 中文：[Doc] 更新 ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials(from #27978)
  - 原文：[Doc] Update ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials(from #27978)
  - 说明：Backports 27978 to releases/v0.34.0. Raise ASCEND TRANSFER TIMEOUT from 10000 to 20000 ms in the GLM-5.2 and DeepSeek-V4-Pro tutorials, the GLM5.2 zh CN translation, and the GLM-5.2, GLM-5.3 and DeepSeek-V4-Pro recipes. After a bond member
- [PR #27878](https://github.com/vllm-project/vllm-ascend/pull/27878) 已合并
  - 中文：[Doc][Recipe] 新增 DeepSeek-V4-Pro A3 PD preset for v0.34.0rc1
  - 原文：[Doc][Recipe] Add DeepSeek-V4-Pro A3 PD preset for v0.34.0rc1
  - 说明：新增 A3 W4A8 0813 PD as an opt-in DeepSeek-V4-Pro preset for four Atlas 800I A3 hosts. This supersedes 23409 and pins the recipe to quay.io/ascend/vllm-ascend:v0.34.0rc1-a3 . The Recipes site reads overlays from main. The preset follows the
- [PR #27978](https://github.com/vllm-project/vllm-ascend/pull/27978) 进行中
  - 中文：[Doc] 更新 ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials
  - 原文：[Doc] Update ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials
  - 说明：Raise ASCEND TRANSFER TIMEOUT from 10000 to 20000 ms in the GLM-5.2 and DeepSeek-V4-Pro tutorials, the GLM5.2 zh CN translation, and the GLM-5.2, GLM-5.3 and DeepSeek-V4-Pro recipes. After a bond member comes back up, LACP negotiation with
- [PR #23409](https://github.com/vllm-project/vllm-ascend/pull/23409) 已关闭
  - 中文：[Doc][配方] 为 DeepSeek-V4-Pro 添加 A3 PD 预设
  - 原文：[Doc][Recipe] Add A3 PD preset for DeepSeek-V4-Pro
  - 说明：新增 the opt-in A3 W4A8 0813 PD preset for DeepSeek-V4-Pro. The previous draft depended on renderer 支持 for PCP with Ascend Router and Mooncake, now available through recipes 1308. The preset follows the A3 deployment in the v0.35.0rc1 t

#### 2026-12-22

- [Issue #22991](https://github.com/vllm-project/vllm-ascend/issues/22991) 已关闭
  - 中文：模型教程：DeepSeek-V4-Pro章节的多节点部署的node1节点的模型启动脚本“--headless”参数执行报错
  - 说明：📚 The doc issue DeepSeek-V4-Pro章节的多节点部署的node1节点的模型启动脚本“--headless”参数执行报错，该参数非必要 <img width="865" height="151" alt="图片" src=" / Suggest a potential alternative/修复 建议在node1节点的启动脚本中删除该参数，并添加负载均衡的说明，避免请求只在node0节点处理。 <img width="1817" height="
- [PR #27413](https://github.com/vllm-project/vllm-ascend/pull/27413) 已合并
  - 中文：[Doc] Clarify headless workers in the DeepSeek-V4-Pro guide
  - 说明：The 950DT, A3 and A2 examples use internal DP load balancing. Explain why Node0 serves all ranks, why it must omit --data-parallel-start-rank even for rank 0, and why the remote nodes use --headless. Fixes 22991 Does this PR introduce any u

#### 2026-12-17

- [Issue #26836](https://github.com/vllm-project/vllm-ascend/issues/26836) 进行中
  - 中文：[Bug][配方] DeepSeek-V4-Pro Ascend 配方界面问题：预设/节点数不一致、多节点参数缺失、PD/前端不一致
  - 原文：[Bug][Recipe] DeepSeek-V4-Pro Ascend recipe 界面问题：preset/节点数不一致、多节点参数缺失、PD/Frontend 不一致
  - 说明：问题概述 在 vLLM Recipe 页面（Ascend 硬件）上检视 DeepSeek-V4-Pro recipe（ recipes/overlays/deepseek-ai/DeepSeek-V4-Pro.yaml ），在 910B（A2）和 PD 分离页面发现以下 6 个问题。截图均来自 Recipe 界面。 1. Ascend 910B 64G/NPU 显示了 2 个 preset，实际只支持 W4A8 (ASCEND A2) 1045 GB Ascend 910B
- [PR #26733](https://github.com/vllm-project/vllm-ascend/pull/26733) 已合并
  - 中文：[BugFix][LoRA] 修复 DeepSeek V4 projected 压缩器 history reads on Triton Ascend
  - 原文：[BugFix][LoRA] Fix DeepSeek V4 projected compressor history reads on Triton Ascend
  - 说明：The A3 夜间 run failed 19 DeepSeek V4 projected 压缩器 cases after 26397. Prefills that read cached history could return incorrect compressed KV rows. The largest absolute difference was 8.5 at (96, 95) in the long C4 case. The A5 jo

#### 2026-12-16

- [PR #26395](https://github.com/vllm-project/vllm-ascend/pull/26395) 已合并
  - 中文：[Doc] 修复 A2 4-node DP start ranks and DP RPC port in DeepSeek-V4-Pro guide
  - 原文：[Doc] Fix A2 4-node DP start ranks and DP RPC port in DeepSeek-V4-Pro guide
  - 说明：In the A2 4-node DP4/TP8 example (Section 5.1), the single Node1-Node3 headless script hard-codes --data-parallel-start-rank 1 . With --data-parallel-size-local 1 , --data-parallel-start-rank selects the node's global DP rank, so all three
- [PR #26396](https://github.com/vllm-project/vllm-ascend/pull/26396) 已合并
  - 中文：[Doc][v0.34.0] 修复 A2 4-node DP start ranks and DP RPC port in DeepSeek-V4-Pro guide
  - 原文：[Doc][v0.34.0] Fix A2 4-node DP start ranks and DP RPC port in DeepSeek-V4-Pro guide
  - 说明：This is the releases/v0.34.0 backport of 26395. In the A2 4-node DP4/TP8 example (Section 5.1), the single Node1-Node3 headless script hard-codes --data-parallel-start-rank 1 . With --data-parallel-size-local 1 , --data-parallel-start-rank

#### 2026-12-14

- [PR #23242](https://github.com/vllm-project/vllm-ascend/pull/23242) 已关闭
  - 中文：[Doc] 修复DeepSeek-V4-Pro指南中的混合DP节点启动问题
  - 原文：[Doc] Fix hybrid DP node startup in DeepSeek-V4-Pro guide
  - 说明：Fixes 22991. The reported failure is Remote engine 1 must not use --headless in external or hybrid dp lb mode . The affected non-master commands set --data-parallel-start-rank and therefore must not 禁用 their API servers. This PR 移除

### DeepSeek V4 Flash

#### 2026-12-30

- [PR #29456](https://github.com/vllm-project/vllm-ascend/pull/29456) 进行中
  - 中文：[CI] Resolve network placeholders in single-node 夜间 Recipes
  - 原文：[CI] Resolve network placeholders in single-node Nightly Recipes
  - 说明：Purpose. 恢复 the single-node Recipe run for DeepSeek-V4-Flash on A3. After 29018 新增 network settings to ascend a3 mixed , the 夜间 job passed literal $NODE IP and $IFACE NAME to the server. Gloo failed with Unable to find address
- [PR #29372](https://github.com/vllm-project/vllm-ascend/pull/29372) 进行中
  - 中文：[Doc] 修复 the broken "SSD backend guide" anchor in the DeepSeek-V4-Flash tutorial
  - 原文：[Doc] Fix the broken "SSD backend guide" anchor in the DeepSeek-V4-Flash tutorial
  - 说明：[SSD backend guide] Fixes 29370. In the DeepSeek-V4-Flash tutorial, section 5.2.6 "A2 KV 池化: Mooncake SSD Profile and Memcache Integration" , the sentence "Start one master before starting vLLM … follow the " links to the Mooncake Store
- [Issue #29370](https://github.com/vllm-project/vllm-ascend/issues/29370) 进行中
  - 中文：[Doc] Broken "SSD backend guide" anchor in the DeepSeek-V4-Flash Mooncake Store SSD 卸载 section
  - 原文：[Doc]: Broken "SSD backend guide" anchor in the DeepSeek-V4-Flash Mooncake Store SSD offload section
  - 说明：📚 The doc issue In the DeepSeek-V4-Flash tutorial, section 5.2.6 "A2 KV 池化: Mooncake SSD Profile and Memcache Integration" , the sentence Start one master before starting vLLM. These 卸载-on-eviction settings follow the SSD backend
- [PR #28121](https://github.com/vllm-project/vllm-ascend/pull/28121) 已关闭
  - 中文：[BugFix][Recipe] Pin auto KV 缓存 dtype for the DeepSeek-V4-Flash A3 1P1D preset
  - 原文：[BugFix][Recipe] Pin auto KV cache dtype for the DeepSeek-V4-Flash A3 1P1D preset
  - 说明：Fixes 28012 ascend a3 w8a8 pd (the A3 1P1D preset for DeepSeek-V4-Flash) renders --kv-缓存-dtype fp8 on both the 预填充 and the 解码 role, and startup aborts before any 权重 is loaded. Where the fp8 comes from: - The core recipe ( vll

#### 2026-12-29

- [Issue #28012](https://github.com/vllm-project/vllm-ascend/issues/28012) 已关闭
  - 中文：[Doc][Recipe] ascend_a3_w8a8_pd: --kv-缓存-dtype fp8 hits an empty-message assert on A3 and blocks 预填充 startup
  - 原文：[Doc][Recipe] ascend_a3_w8a8_pd: --kv-cache-dtype fp8 hits an empty-message assert on A3 and blocks prefill startup
  - 说明：The ascend a3 w8a8 pd preset for DeepSeek-V4-Flash (hardware ascend 910c , variant ascend w8a8 , strategy pd cluster , pd connector=mooncake ascend ) renders a docker run command that contains --kv-缓存-dtype fp8 for both the 预填充 and d
- [Issue #28006](https://github.com/vllm-project/vllm-ascend/issues/28006) 已关闭
  - 中文：[Doc][Recipe] ascend_a3_mixed: missing HCCL NIC env vars cause hcclGetRootInfo error 19 on A3
  - 说明：The ascend a3 mixed preset for DeepSeek-V4-Flash ( strategy=single node tep , variant=ascend w8a8 , nodes=1 ) does not mention the HCCL NIC environment variables anywhere in its rendered recipe. On an A3 host whose hostname resolves to a no
- [PR #29018](https://github.com/vllm-project/vllm-ascend/pull/29018) 已合并
  - 中文：[Doc][Recipe] 修复 DeepSeek-V4-Flash A3 preset startup blockers
  - 原文：[Doc][Recipe] Fix DeepSeek-V4-Flash A3 preset startup blockers
  - 说明：Summary 修复 the startup-blocking gaps in the rendered DeepSeek-V4-Flash A3 recipes. - ascend a3 w8a8 pd KV 缓存 dtype ( 28012) : 新增 strategy overrides.pd cluster.ascend 910c pinning --kv-缓存-dtype auto . The base recipe sets fp8 , and A

#### 2026-12-28

- [Issue #27861](https://github.com/vllm-project/vllm-ascend/issues/27861) 已关闭
  - 中文：[Doc][Recipe] DeepSeek-V4-Flash: Serve command lacks --served-model-name, /v1/models id does not match the recipe's own client example
  - 说明：The Serve commands rendered from the DeepSeek-V4-Flash recipe do not pass --served-model-name (verified on the rendered pages for variant=default/fp8/dspark/ascend w8a8/ascend w8a8 0731 ; each page contains 5–6 vllm serve blocks and zero oc
- [PR #28567](https://github.com/vllm-project/vllm-ascend/pull/28567) 已合并
  - 中文：[Doc][Recipe] DeepSeek-V4-Flash 新增 --served-model-name in every rendered Serve command
  - 原文：[Doc][Recipe]DeepSeek-V4-Flash add --served-model-name in every rendered Serve command
  - 说明：Fixes 27861 What The Ascend overlay rendered vllm serve commands without --served-model-name , so the served model id fell back to the 检查点 string: local-path deployments (offline clusters reading 权重 from an NFS share) exposed th
- [PR #27995](https://github.com/vllm-project/vllm-ascend/pull/27995) 已合并
  - 中文：[Doc][Recipe] 更新 Ascend default variants, presets and 910C strategy availability
  - 原文：[Doc][Recipe] Update Ascend default variants, presets and 910C strategy availability
  - 说明：Summary 更新 Ascend recipe defaults and strategy availability for the following models: - DeepSeek-V4-Flash : make A3 W8A8 1P1D ( ascend a3 w8a8 pd ) the default Ascend 910C PD preset. - Qwen3.5-397B-A17B : 重命名 ascend w4a8c8 label to W
- [Issue #28904](https://github.com/vllm-project/vllm-ascend/issues/28904) 进行中
  - 中文：[Bug] v0.34.0 fails to start DeepSeek-V4-Flash W8A8 预填充 with enable_fused_mc2=1: aclnnDispatchFFNCombine not found in libopapi.so (works on v0.30.0)
  - 原文：[Bug]:  v0.34.0 fails to start DeepSeek-V4-Flash W8A8 prefill with enable_fused_mc2=1: aclnnDispatchFFNCombine not found in libopapi.so (works on v0.30.0)

#### 2026-12-26

- [Issue #13599](https://github.com/vllm-project/vllm-ascend/issues/13599) 已关闭
  - 中文：[Bug] DeepSeek-v4-flash-0731推理报错
  - 原文：[Bug]: DeepSeek-v4-flash-0731推理报错
- [PR #28587](https://github.com/vllm-project/vllm-ascend/pull/28587) 已合并
  - 中文：[CI] Move two A3 DeepSeek V4 Flash PD 前缀 cases from 夜间 to 每周
  - 原文：[CI] Move two A3 DeepSeek V4 Flash PD prefix cases from Nightly to Weekly
  - 说明：Purpose Free up two A3 two-node jobs per 夜间 run while retaining 夜间 coverage for DeepSeek-V4-Pro-w4a8-前缀-缓存-PD and DeepSeek-V4.1-Flash-w4a8-PD-MRV2 . Implementation Move the two V4 Flash W8A8 前缀 cases from a3.double node
- [Issue #18388](https://github.com/vllm-project/vllm-ascend/issues/18388) 已关闭
  - 中文：[文档] ： `/zh-cn/latest/tutorials/models/DeepSeek-V4-Flash.html`的反馈
  - 原文：[Doc]: Feedback for `/zh-cn/latest/tutorials/models/DeepSeek-V4-Flash.html`
  - 说明：📚 The doc issue latest文档 单机dspark部署，文档中有一行参数 --注意力 配置.索引器 kv dtype int8 \ 加上之后会报错 <img width="1024" height="83" alt="Image" src=" / Suggest a potential alternative/修复 No response
- [PR #27714](https://github.com/vllm-project/vllm-ascend/pull/27714) 已合并
  - 中文：[BugFix] 避免 invalid 索引器 dtype in DSpark examples
  - 原文：[BugFix] Avoid invalid indexer dtype in DSpark examples
  - 说明：Change every A3 and A2 DeepSeek-V4-Flash DSpark recipe from --注意力 配置.索引器 kv dtype int8 to auto , covering single-node, PD-disaggregated, and KV 缓存 Pool deployments. This is a cross-version compatibility improvement. The cur
- [PR #25504](https://github.com/vllm-project/vllm-ascend/pull/25504) 已关闭
  - 中文：[Doc] 在 A2 单节点 DeepSeek-V4-Flash 配方中将 gpu-memory-utilization 提高到 0.95
  - 原文：[Doc] Raise gpu-memory-utilization to 0.95 in the A2 single-node DeepSeek-V4-Flash recipe
  - 说明：Why The A2 tab of section 5.1 keeps --gpu-显存-utilization 0.9 , which occasionally ends in NPU out of 显存 on Atlas 800I A2; 0.95 avoids it ( 24053). The 950DT and A3 tabs are unchanged. Note This is the main version of 25000, which wa
- [PR #28566](https://github.com/vllm-project/vllm-ascend/pull/28566) 已关闭
  - 中文：[Recipes][Ascend] DeepSeek-V4-Flash 910B W8A8-0731: 新增 --served-model-name matching the client example
  - 原文：[Recipes][Ascend] DeepSeek-V4-Flash 910B W8A8-0731: add --served-model-name matching the client example
  - 说明：Fixes 27861 What The ascend w8a8 0731 overlay variant rendered its vllm serve command without --served-model-name , so the served model id fell back to the 检查点 string: - local-path deployments (offline clusters reading 权重 from a

#### 2026-12-25

- [PR #28149](https://github.com/vllm-project/vllm-ascend/pull/28149) 已合并
  - 中文：[Doc] Normalize terminology and 修复 broken anchor links in model tutorials
  - 原文：[Doc] Normalize terminology and fix broken anchor links in model tutorials
  - 说明：This PR is a documentation-only cleanup across five model tutorial pages under docs/source/tutorials/models/ (DeepSeek-V4-Flash, DeepSeek-V4.1-Flash, HY4-Flash, Qwen3.5-27B-Qwen3.6-27B, Qwen3.8-Flash-Next). It unifies terminology and fixes
- [PR #23624](https://github.com/vllm-project/vllm-ascend/pull/23624) 已合并
  - 中文：[CI][Nightly] Bind DeepSeek V4 Flash A5 投机 acceptance to GPQA
  - 原文：[CI][Nightly] Bind DeepSeek V4 Flash A5 speculative acceptance to GPQA
  - 说明：新增 spec 解码 acceptance to the GPQA 精度 case in DeepSeek V4 Flash A5.yaml . The check uses acceptance rate.benchmark: acc to measure 投机 acceptance during GPQA only, with a baseline of 0.7212 and a relative tolerance of 0.05
- [PR #23650](https://github.com/vllm-project/vllm-ascend/pull/23650) 已合并
  - 中文：[CI] Cover DeepSeek-V4-Flash BF16 direct reload over unpacked NPU IPC on A5
  - 说明：This PR adds one unpacked NPU IPC 回退 test for DeepSeek-V4-Flash BF16 direct reload on Ascend 950 (A5). It removes the obsolete skip reason from the 共享 model fixture and uses the existing TP2 IPC helper with reload mode="direct"

#### 2026-12-23

- [PR #28064](https://github.com/vllm-project/vllm-ascend/pull/28064) 已关闭
  - 中文：[CI] Ensure DCMI can run systemd-detect-virt in the DeepSeek A5 PD 夜间
  - 原文：[CI] Ensure DCMI can run systemd-detect-virt in the DeepSeek A5 PD nightly
  - 说明：This is a standalone alternative to 23317 for the DeepSeek V4 Flash single-node A5 夜间. It includes the same eight-NPU HIXL LocalCommRes setup and adds one dependency 修复. Please 合并 only one of the two PRs. The last A5 run of 23317 t
- [PR #28058](https://github.com/vllm-project/vllm-ascend/pull/28058) 进行中
  - 中文：[Doc][Recipe] 对齐 DeepSeek-V4-Flash Ascend 服务 names with the OpenAI example
  - 原文：[Doc][Recipe] Align DeepSeek-V4-Flash Ascend serving names with the OpenAI example
  - 说明：Related 27861 The OpenAI example requests deepseek-ai/DeepSeek-V4-Flash . On A2 the generated command loads Eco-Tech/DeepSeek-V4-Flash-0731-w8a8 . When operators substitute a local 检查点 path, vLLM also uses that path as the default AP
- [PR #27603](https://github.com/vllm-project/vllm-ascend/pull/27603) 已关闭
  - 中文：[BugFix] 补充文档 NPU occupancy checks for DeepSeek-V4-Flash
  - 原文：[BugFix] Document NPU occupancy checks for DeepSeek-V4-Flash
  - 说明：Fixes 8753. The DeepSeek-V4-Flash Docker setup only asks users to verify the running container with docker ps . It does not tell them to check NPU occupancy from inside the container, so a process left by an earlier run can keep a device bu
- [Issue #21122](https://github.com/vllm-project/vllm-ascend/issues/21122) 已关闭
  - 中文：[Bug] HCCL Error 19 during DeepSeek-V4-Flash initialization: 修复 by configuring loopback interface inside Docker container / 单机部署 HCCL Error 19 解决方案
  - 原文：[Bug] HCCL Error 19 during DeepSeek-V4-Flash initialization: Fixed by configuring loopback interface inside Docker container / 单机部署 HCCL Error 19 解决方案
- [PR #27926](https://github.com/vllm-project/vllm-ascend/pull/27926) 进行中
  - 中文：[Refactor] 支持 CANN-delivered DSA, mHC, and partial RoPE ops via HardwareCapability （Dsv4 flash）
  - 原文：[Refactor] Support CANN-delivered DSA, mHC, and partial RoPE ops via HardwareCapability （Dsv4 flash）
  - 说明：This PR introduces capability-gated 路由 ( HardwareCapability ) centralized in DeviceOperator ( vllm ascend/device/device op.py ) to consolidate in-tree custom operators used by DeepSeek-V4 DSA/mHC/RoPE paths onto CANN-delivered and PTA
- [PR #27843](https://github.com/vllm-project/vllm-ascend/pull/27843) 进行中
  - 中文：[Doc] Clarify 必填 PD startup order and KV-transfer troubleshooting for DeepSeek-V4-Flash
  - 原文：[Doc] Clarify required PD startup order and KV-transfer troubleshooting for DeepSeek-V4-Flash
  - 说明：Clarifies the 预填充-解码 (PD) deployment steps in the DeepSeek-V4-Flash tutorial for issue 22402. The tutorial now explicitly requires starting 解码 first, waiting for every 解码 API endpoint to return HTTP 200 from GET /health , th

#### 2026-12-22

- [PR #26951](https://github.com/vllm-project/vllm-ascend/pull/26951) 已合并
  - 中文：[Test] 新增 DeepSeek-V4-Flash DSpark BF16 A3-560T 精度 and performance case
  - 原文：[Test] Add DeepSeek-V4-Flash DSpark BF16 A3-560T accuracy and performance case
  - 说明：新增 the single-node A3-560T SIT coverage for the vllm-ascend/DeepSeek-V4-Flash-DSpark-BF16 检查点 ( The A5 counterpart has been 拆分 into 27547 so the A5 and A3 cases can be reviewed and merged separately. The 16k-to-2k case was moved
- [PR #27620](https://github.com/vllm-project/vllm-ascend/pull/27620) 已合并
  - 中文：[BugFix][Attention] Pass parameter sinks to SparseFlashMLA as plain tensors
  - 说明：On Ascend 950 (A5), DeepSeek-V4-Flash warm-up failed on all eight workers with native expert parallelism and BF16 KV 缓存 after installing the December 14, 2026 build of CANN 9.3.0 OpsTransformer. PR 26335 introduced this package build int
- [PR #27757](https://github.com/vllm-project/vllm-ascend/pull/27757) 已合并
  - 中文：[Cherry-pick][releases/v0.35.0rc][BugFix][Attention] Pass parameter sinks to SparseFlashMLA as plain tensors (from #27620)
  - 说明：Cherry-pick of PR 27620 onto releases/v0.35.0rc . Original PR: 27620 Original author: @RainyStone --- On Ascend 950 (A5), DeepSeek-V4-Flash warm-up failed on all eight workers with native expert parallelism and BF16 KV 缓存 after installin
- [PR #27532](https://github.com/vllm-project/vllm-ascend/pull/27532) 已合并
  - 中文：[BugFix] Clarify single-node A2 HCCL loopback setting
  - 说明：Set HCCL IF IP=127.0.0.1 in the single-node Atlas 800I A2 DeepSeek-V4-Flash 服务 recipe and explain why the loopback interface is needed. This matches other single-node tutorials and prevents hcclGetRootInfo error code 19 when the node i
- [PR #27723](https://github.com/vllm-project/vllm-ascend/pull/27723) 进行中
  - 中文：[Doc] Clarify DeepSeek-V4-Flash functional verification steps
  - 说明：This PR addresses the documentation feedback in 8802. In the Functional Verification section of docs/source/tutorials/models/DeepSeek-V4-Flash.md , the curl example now: - tells users to run the command in a separate terminal; - explains ho
- [PR #27711](https://github.com/vllm-project/vllm-ascend/pull/27711) 草稿
  - 中文：Upstream/a6 dsv4 flash pr
  - 说明：[RFC] Refs 26616 ( : Phased 支持 for Ascend 960 (A6) on vLLM Ascend). Builds on 27298 and 27587. This PR enables DeepSeek-V4 Flash on Ascend 960 ( ascend960dt / ascend960pr , A6) using HardwareProfile capability gates ( 10 files, +233 / -5
- [PR #24496](https://github.com/vllm-project/vllm-ascend/pull/24496) 已关闭
  - 中文：[Test] 新增 DeepSeek-V4 Flash 1P1D PD 池化 e2e case
  - 原文：[Test] Add DeepSeek-V4 Flash 1P1D PD pooling e2e case
  - 说明：Adds a single-host 8-die A3 PD-disaggregation e2e case with Mooncake KV 缓存 池化, carrying the pool-watch coverage of 22849 (functional + performance oracles) over to the PD topology. It supersedes the plain 1P1D PD case ( 24455, close
- [Issue #17196](https://github.com/vllm-project/vllm-ascend/issues/17196) 已关闭
  - 中文：[Doc] Feedback for `/zh-cn/main/tutorials/models/DeepSeek-V4-Flash.html`
  - 原文：[Doc]: Feedback for `/zh-cn/main/tutorials/models/DeepSeek-V4-Flash.html`
  - 说明：📚 The doc issue 在A3上推理deepseek v4 flash时，必须使能eager模式吗？按照脚本在A3上拉起模型后，时延和吞吐都比较差： Suggest a potential alternative/修复 No response
- [PR #27407](https://github.com/vllm-project/vllm-ascend/pull/27407) 已合并
  - 中文：[Doc] Clarify DSpark eager 模式 in the DeepSeek-V4-Flash guide
  - 原文：[Doc] Clarify DSpark eager mode in the DeepSeek-V4-Flash guide
  - 说明：The A2 and A3 examples set enforce eager in the 投机 配置 and also request FULL 解码 ONLY. Explain why the draft can run eagerly while the target keeps 解码 graphs 启用. Fixes 17196 Does this PR introduce any user-facing cha

#### 2026-12-21

- [PR #27547](https://github.com/vllm-project/vllm-ascend/pull/27547) 进行中
  - 中文：[Test] 新增 DeepSeek-V4-Flash DSpark BF16 A5 精度 and performance case
  - 原文：[Test] Add DeepSeek-V4-Flash DSpark BF16 A5 accuracy and performance case
  - 说明：新增 the A5 single-node 精度 and performance coverage for vllm-ascend/DeepSeek-V4-Flash-DSpark-BF16 , 拆分 out from 26951 so A5 and A3 cases can be reviewed and merged separately. The original PR is reduced to the A3 case. Case: DeepSee
- [PR #27490](https://github.com/vllm-project/vllm-ascend/pull/27490) 进行中
  - 中文：[Doc][Recipe] Drop the 移除 enable_dsa_cp key from the DeepSeek-V4-Flash PD 预填充 recipe
  - 原文：[Doc][Recipe] Drop the removed enable_dsa_cp key from the DeepSeek-V4-Flash PD prefill recipe
  - 说明：The ascend a3 w8a8 pd preset of the DeepSeek-V4-Flash recipe still passes "启用 dsa cp": true in the 预填充 role's --additional-配置 . That key was 移除 in v0.30.0.post1 by 19493, and AscendConfig rejects unknown keys ( extra="forbi
- [PR #27381](https://github.com/vllm-project/vllm-ascend/pull/27381) 已合并
  - 中文：[BugFix][Recipe] Use auto KV 缓存 dtype for DeepSeek-V4-Flash on single-node A3
  - 原文：[BugFix][Recipe] Use auto KV cache dtype for DeepSeek-V4-Flash on single-node A3
  - 说明：The A3 夜间 job failed to start DeepSeek-V4-Flash with the published W8A8 MTP recipe. The job went green after falling back to the original SIT 配置, which logged KV 缓存 dtype=auto . The base recipe supplies --kv-缓存-dtype f
- [PR #27360](https://github.com/vllm-project/vllm-ascend/pull/27360) 进行中
  - 中文：[CI] Try the HIXL CLI first and fall back to Mooncake probes for DeepSeek A5 PD
  - 说明：This is a standalone alternative to 23317. Both target the same DeepSeek V4 Flash A5 夜间用例. Please pick one for 合并. With separate four-NPU masks for 预填充 and 解码, discovery inside a server can miss the other side's endpoints

#### 2026-12-18

- [PR #26962](https://github.com/vllm-project/vllm-ascend/pull/26962) 进行中
  - 中文：[CI] Pre-generate DeepSeek V4 Flash A5 PD tables with hixl_tool
  - 说明：The single-node DeepSeek V4 Flash A5 夜间 from 23317 uses one 预填充 instance (PCP4) and one 解码 instance (DP4). Device discovery after the 拆分 can miss direct links to the other four NPUs and stall the first KV transfer. The DeepS
- [PR #26960](https://github.com/vllm-project/vllm-ascend/pull/26960) 进行中
  - 中文：[CI] Load /etc/hixlep endpoints for the DeepSeek V4 Flash A5 PD 夜间
  - 原文：[CI] Load /etc/hixlep endpoints for the DeepSeek V4 Flash A5 PD nightly
  - 说明：This is the runner-provisioned alternative for the single-node DeepSeek V4 Flash A5 夜间 in 23317. The test uses one eight-NPU A5 runner, with PCP4 for 预填充 and DP4 for 解码. Once each service sees only its four devices, local HIXL

#### 2026-12-16

- [PR #26428](https://github.com/vllm-project/vllm-ascend/pull/26428) 进行中
  - 中文：[Test] Discover HIXL endpoints before splitting DeepSeek V4 Flash A5 PD devices
  - 说明：This builds on 23317 for the single-node DeepSeek V4 Flash A5 夜间 (one PCP4 预填充 engine and one DP4 解码 engine). The 预填充 endpoint logs from run 49528503430 show local peers and an entry with an empty dst eid . Setting PEER2PEE

#### 2026-12-15

- [PR #26266](https://github.com/vllm-project/vllm-ascend/pull/26266) 已关闭
  - 中文：[Refactor][A5] Retire custom IndexerCompressEpilogV2 and SwigluGroupQuant
  - 说明：Changes - Route DeepSeek V4 Flash and Pro A5 C4 索引器 缓存 writes through cann ops transformer.ops.索引器 quant 缓存 . 禁用 scale rounding to preserve the legacy FP8 and FP32 scale representation. - Route eligible W4A8 MXFP4 routed
- [PR #26205](https://github.com/vllm-project/vllm-ascend/pull/26205) 进行中
  - 中文：[BugFix][Model] 修复 DeepSeek V4 Flash Vision GRPO rollouts on v0.30.0
  - 原文：[BugFix][Model] Fix DeepSeek V4 Flash Vision GRPO rollouts on v0.30.0
  - 说明：The A3 GRPO recipe repeatedly reloads actor 权重 and runs multimodal rollouts. V1 and V2 need to keep the same image boundaries, projection 精度 and graph decisions across 更新. - Keep each bidirectional image span in one 预填充
- [Issue #19116](https://github.com/vllm-project/vllm-ascend/issues/19116) 已关闭
  - 中文：[Bug] 投机 execution must be 启用 on all DeepSeek-V4-Flash-0731-W8A8 PD nodes. In some scenarios with high concurrency, enabling dspark will significantly increase the TTFT, in some cases even increasing it by several times.
  - 原文：[Bug]: Speculative execution must be enabled on all DeepSeek-V4-Flash-0731-W8A8 PD nodes. In some scenarios with high concurrency, enabling dspark will significantly increase the TTFT, in some cases even increasing it by several times.
- [PR #26036](https://github.com/vllm-project/vllm-ascend/pull/26036) 已合并
  - 中文：[BugFix] Release target and speculator ACL graphs before wake-up
  - 说明：The DeepSeek V4 Flash A3 run failed with AssertionError: Graph already captured during /wake up . The draft 预填充 manager still held the FULL graph for the batch of 64 requests and 128 tokens when wake-up called capture model() again. Fol

#### 2026-12-14

- [Issue #26149](https://github.com/vllm-project/vllm-ascend/issues/26149) 进行中
  - 中文：[Performance] Deepseek-v4-flash-0731-W8A8，A3单机混部下，0.30.0相比0.26.0rc1出现性能劣化现象
  - 原文：[Performance]: Deepseek-v4-flash-0731-W8A8，A3单机混部下，0.30.0相比0.26.0rc1出现性能劣化现象
  - 说明：Proposal to improve performance DS-v4-flash-0731-w8a8在A3单机混部场景下，0.30.0版本性能劣于0.26.0rc1版本。配置参数全部参考vllm-ascend社区。 开箱性能对比，对比总吞吐，30版本和26版本的平均ratio为0.88。前者为30版本数据，后者为26版本 场景：输入/输出/最大并发/总请求 实际并发 TTFT 平均 (ms) TPOT 平均 (ms) E2E (ms) 输出吞吐 (tok/s) 输入+输
- [PR #26072](https://github.com/vllm-project/vllm-ascend/pull/26072) 进行中
  - 中文：[Feature][KV Transfer] 支持 heterogeneous PD KV layouts for DeepSeek V4-Flash
  - 原文：[Feature][KV Transfer] Support heterogeneous PD KV layouts for DeepSeek V4-Flash
  - 说明：A DeepSeek V4-Flash 预填充 worker can store its DSA 缓存 in INT8/BF16 while a 解码 worker expects packed FP8. Copying those pages directly would give the decoder the wrong physical representation. This PR adds MooncakePDHeterogeneousCon

### DeepSeek R1

#### 2026-12-30

- [PR #29274](https://github.com/vllm-project/vllm-ascend/pull/29274) 已合并
  - 中文：[Doc][v0.34.0][PD] Use MooncakeConnectorV2 in single-node and A3 deployment examples
  - 说明：Backport the tutorial changes from 26513 at 8998e42 to releases/v0.34.0 . The existing single-node Qwen2.5-VL and four-node A3 DeepSeek-R1 examples still select the legacy connectors. - Use MooncakeConnectorV2 with default Pull for single-n
- [PR #26513](https://github.com/vllm-project/vllm-ascend/pull/26513) 已合并
  - 中文：[Doc][PD] Use MooncakeConnectorV2 in single-node and A3 deployment examples
  - 说明：Follow-up to 24330. 更新 the single-node Qwen2.5-VL and four-node A3 DeepSeek-R1 2P1D tutorials to use MooncakeConnectorV2 while keeping the existing models, node assignments and verification requests. - Use default Pull for single-node a

#### 2026-12-23

- [PR #25906](https://github.com/vllm-project/vllm-ascend/pull/25906) 已合并
  - 中文：[Doc][配方] 添加 DeepSeek-R1 Ascend 覆盖层
  - 原文：[Doc][Recipe] Add DeepSeek-R1 Ascend overlay
  - 说明：The base recipe for deepseek-ai/DeepSeek-R1 (vllm-project/vllm) carries FP8 / NVFP4 / MXFP4 variants targeted at NVIDIA and AMD GPUs. No Ascend 配置 existed upstream. This PR adds the Ascend overlay transcribed from the vLLM Ascend
- [PR #20966](https://github.com/vllm-project/vllm-ascend/pull/20966) 已关闭
  - 中文：[Feature][Model] 新增 DeepSeek-R1-Distill-Llama-70B model 支持
  - 原文：[Feature][Model] Add DeepSeek-R1-Distill-Llama-70B model support
  - 说明：支持 DeepSeek-R1-Distill-Llama-70B on Ascend using the existing LlamaForCausalLM implementation. With Transformers 5.19.0, the 检查点's legacy LlamaTokenizerFast declaration selects SentencePiece-style processing and corrupts its Byt
- [Issue #27866](https://github.com/vllm-project/vllm-ascend/issues/27866) 进行中
  - 中文：[Model] DeepSeek-R1-Distill-Llama-70B Ascend 原生支持验证报告（关联任务 #10671）
  - 说明：结论 deepseek-ai/DeepSeek-R1-Distill-Llama-70B 在 vLLM Ascend 上原生支持，无需在 vllm-ascend 中新增模型、算子或分词器适配代码。 - 关联社区任务： 10671（关联总任务 9079，任务 24） - 原适配 PR： 20966（经与维护者确认，因 vLLM ≥ 0.34 已通过 Hub repo ID 原生支持，不再合入自定义 tokenizer mode 代码，关闭该 PR 并由本 Issue 归档完整精

#### 2026-12-22

- [Issue #2771](https://github.com/vllm-project/vllm-ascend/issues/2771) 已关闭
  - 中文：[Doc] vLLM Ascend does not 支持 MTP mix 量化
  - 原文：[Doc]: vLLM Ascend does not support MTP mix quantization
  - 说明：📚 The doc issue For DeepSeek-R1 quantizaion, it seems vLLM Ascend only 支持 W8A8 + MTP float 量化. But according to vLLM Ascend 量化 guild and msit/msmodelslim guide, the default 配置 for DeepSeek-R1 is to use MTP mix
- [PR #27527](https://github.com/vllm-project/vllm-ascend/pull/27527) 已关闭
  - 中文：[BugFix] Clarify unsupported MTP mixed 量化
  - 原文：[BugFix] Clarify unsupported MTP mixed quantization
  - 说明：补充文档 the current DeepSeek-R1 MTP 量化 limitation: quantized deployment supports W8A8 with float-quantized MTP layers, while MTP mixed 量化 is not supported and can fail during engine startup. 新增 the warning to both the

### DeepSeek V3.2

#### 2026-12-29

- [PR #29171](https://github.com/vllm-project/vllm-ascend/pull/29171) 已合并
  - 中文：[Test] Retire the DeepSeek-V3.2 PCP+PP+MTP four-card E2E case
  - 说明：Purpose Retire test dsv3 2 sfa pcp pp mtp model runner v2 graph from the A3 four-card PR suite. The v0.36.0 job waited 30 minutes for a Gloo timeout. The rerun at the same commit passed. Implementation 移除 the smoke test, its dedicated I

#### 2026-12-26

- [PR #28583](https://github.com/vllm-project/vllm-ascend/pull/28583) 进行中
  - 中文：[BugFix][Model] Pin DeepSeek V2 residual SP and ShardQ flags on 0.35.0
  - 说明：Fixes 26724 On vLLM 0.35.0 the platform-specific DeepSeek V3.2 models expose use residual 序列 parallel on the model and use shardq on the 注意力. The generic implementations that Ascend runs on ( DeepseekV2Model / DeepseekV2MLAAtten

#### 2026-12-23

- [PR #25116](https://github.com/vllm-project/vllm-ascend/pull/25116) 已合并
  - 中文：[Doc][配方] 添加 DeepSeek-V3.2 Ascend 覆盖层
  - 原文：[Doc][Recipe] Add DeepSeek-V3.2 Ascend overlay
  - 说明：The base recipe for deepseek-ai/DeepSeek-V3.2 (vllm-project/vllm) carries FP8 / NVFP4 / RedHat NVFP4+FP8 variants targeted at NVIDIA GPUs. No Ascend 配置 existed upstream. This PR adds the Ascend overlay with the deployment lanes d

### DeepSeek V3.1

#### 2026-12-24

- [PR #28275](https://github.com/vllm-project/vllm-ascend/pull/28275) 已合并
  - 中文：[Doc][v0.23.0] Clarify why DeepSeek-V3.1 uses four nodes for 2P1D on Atlas 800 A3
  - 说明：The four launch commands in the DeepSeek-V3.1 tutorial can look like a 2P2D deployment. Section 5.3 now explains how the four Atlas 800 A3 nodes form a 2P1D deployment. - p0 and p1 each run a separate 预填充 instance. - d0 and d1 share one

### DeepSeek V3

#### 2026-12-22

- [Issue #27763](https://github.com/vllm-project/vllm-ascend/issues/27763) 进行中
  - 中文：[Doc] Missing CANN / driver / firmware compatibility info in A3 PD recipe (corrupted size vs. prev_size)
  - 原文：[Doc]: Missing CANN / driver / firmware compatibility info in A3 PD recipe (corrupted size vs. prev_size)
  - 说明：📚 The doc issue Summary The DeepSeek-V3.1 PD-disaggregation recipe for Atlas A3 (W8A8) only specifies a container image ( quay.io/ascend/vllm-ascend:v0.30.0rc1-a3 ). It does not state the compatible host driver , host firmware , or in-imag

## Qwen

### Qwen3.8

#### 2026-12-31

- [PR #23760](https://github.com/vllm-project/vllm-ascend/pull/23760) 已关闭
  - 中文：[Performance][Qwen4Exp] 优化 QSA 解码 preparation, compression, and rotary paths
  - 原文：[Performance][Qwen4Exp] Optimize QSA decode preparation, compression, and rotary paths
  - 说明：Accelerates the Qwen3.8-Next ( Qwen4Exp ) QSA 解码 and 投机 verification ( MTP ) hotpath on Ascend via four orthogonal, model-specific 优化 in vllm ascend/models/qwen4 exp/ and vllm ascend/ops/triton/ : 1. Sorted GBSA comp
- [PR #23761](https://github.com/vllm-project/vllm-ascend/pull/23761) 已关闭
  - 中文：[Performance][Qwen4Exp] 融合 HyperConnection combine, norm, and FRACTAL_NZ projections into HcGatedResidualNz
  - 原文：[Performance][Qwen4Exp] Fuse HyperConnection combine, norm, and FRACTAL_NZ projections into HcGatedResidualNz
  - 说明：Accelerates Qwen3.8-Next ( Qwen4Exp ) HyperConnection ( HC ) residual mixing and final-权重 combine on Atlas A3 ( csrc/moe/hc gated residual nz/ , vllm ascend/models/qwen4 exp/hc 融合.py , vllm ascend/ops/triton/qwen4 exp/hc.py ): 1. Sin
- [PR #24761](https://github.com/vllm-project/vllm-ascend/pull/24761) 已关闭
  - 中文：[Feature][Ops][A3] 新增 BF16 pure-TileLang GDN RecoverSSM 内核 for Qwen3.8 Flash Next
  - 原文：[Feature][Ops][A3] Add BF16 pure-TileLang GDN RecoverSSM kernels for Qwen3.8 Flash Next
  - 说明：Adds standalone Ascend A3 BF16 100% pure-TileLang GDN RecoverSSM operators for Qwen3.8 Flash Next ( HK/HV = 8/24 , MTP3, BF16 SSM state), stacked cleanly on top of 24608 with zero A5 code and zero file 重叠 with the paired framework PR.

#### 2026-12-30

- [PR #29315](https://github.com/vllm-project/vllm-ascend/pull/29315) 已合并
  - 中文：[Doc][Recipe] 恢复 A2 W8A8C8 preset for Qwen3.8-27B
  - 原文：[Doc][Recipe] Restore A2 W8A8C8 preset for Qwen3.8-27B
  - 说明：恢复 the ascend a2 w8a8c8 preset (label 1 node Colocated 256K , with its own description and an A2 runbook covering deployment and 配置 rationale) in the Qwen3.8-27B overlay, reverting the Qwen3.8-27B portion of 28281. The preset targe
- [PR #28786](https://github.com/vllm-project/vllm-ascend/pull/28786) 已合并
  - 中文：[Doc][Recipe] Standardize Qwen3.5, Qwen3.8 and Qwen4 overlay labels, descriptions and runbooks
  - 说明：Consolidates 28795 into this PR on main at 2793153. - Qwen3.5-27B: standardize the W8A8 variant labels to W8A8 (Ascend) and replace the long variant descriptions with short descriptions linking the ModelScope W8A8 MTP 检查点. - Qwen3.5-
- [PR #29437](https://github.com/vllm-project/vllm-ascend/pull/29437) 进行中
  - 中文：[Test] 新增 A2 Qwen3.8-27B memcache KV-pool cases with file-backed tier-3
  - 原文：[Test] Add A2 Qwen3.8-27B memcache KV-pool cases with file-backed tier-3
  - 说明：Adds the two A2 memcache KV-pool A/B scenarios for the Qwen3.8-27B W8A8 hybrid-GDN model (A2 TP1), sharing kv pool helpers.py with the mooncake drivers: - tests/e2e/pull request/one card/kv pool/test qwen38 memcache bulk tier2 a2.py : bulk,
- [PR #29078](https://github.com/vllm-project/vllm-ascend/pull/29078) 已合并
  - 中文：[Performance][Qwen4Exp] 融合 INT8/FP8 QSA 索引器 QLI query preparation and 4:1 key group compression
  - 原文：[Performance][Qwen4Exp] Fuse INT8/FP8 QSA Indexer QLI query preparation and 4:1 key group compression
  - 说明：�� 1. Purpose : On Atlas A2/A3/A5 Qwen4Exp ( Qwen4-35B-A3B ) and Qwen3.8-Flash-Next QSA layers, 索引器 QLIv2 query preparation ( triton qsa rmsnorm mrope + prepare qli query ) and 4:1 raw-key group compression with ring-buffer state 更新
- [PR #29016](https://github.com/vllm-project/vllm-ascend/pull/29016) 已合并
  - 中文：[Performance][Qwen4Exp] 融合 Union GBSA input broadcast and direct output sigmoid gating
  - 原文：[Performance][Qwen4Exp] Fuse Union GBSA input broadcast and direct output sigmoid gating
  - 说明：�� 1. Purpose : - On upstream/main , unmerged INT8 C8 Qwen4Exp ( Qwen4-35B-A3B ) / Qwen3.8-Flash-Next QSA layers ( self.融合 索引器 projection == False ) exited early to super().forward , running unshared input DynamicQuantV2 launches plus

#### 2026-12-29

- [PR #29348](https://github.com/vllm-project/vllm-ascend/pull/29348) 进行中
  - 中文：[Doc][Recipe] Move Qwen3.8-Flash-Next A3 single-service TP8 to the 张量并行 baseline
  - 原文：[Doc][Recipe] Move Qwen3.8-Flash-Next A3 single-service TP8 to the Tensor Parallel baseline
  - 说明：Keep single-service TP8 available on Atlas A3 while removing the separate a3 single node preset. The default A3 selection and 张量并行 → Baseline now reproduce the former preset's launch commands. Move --data-parallel-size 1 and ASCE
- [PR #29332](https://github.com/vllm-project/vllm-ascend/pull/29332) 进行中
  - 中文：[Recipe][BugFix] 对齐 Qwen3.8-27B A2 PD measured preset with verified runbook
  - 原文：[Recipe][BugFix] Align Qwen3.8-27B A2 PD measured preset with verified runbook
  - 说明：对齐 the pd measured preset ( ascend 910b , PD cluster) so the generated 预填充 / 解码 / Ascend Router commands match the verified A2 1P1D runbook (Atlas 800I A2, Ascend 910B, W8A8C8 INT8 , MooncakeConnectorV1, MTP x4). Upstream recentl
- [PR #29328](https://github.com/vllm-project/vllm-ascend/pull/29328) 进行中
  - 中文：[CI] E2E test for tree spec
  - 说明：Adds a single-card A5 e2e for MegaTree (DFlash2 tree 投机解码), mirroring the MegaTree 服务 recipe used for bring-up: BF16 Qwen3.8-27B target + DFlash2 draft (depth 15), tree budget 32, one request per step, FULL 解码 ONLY
- [PR #27498](https://github.com/vllm-project/vllm-ascend/pull/27498) 已合并
  - 中文：[BugFix][Qwen] 修复 MXFP4 expert 量化 across batch sizes and KV 缓存 types
  - 原文：[BugFix][Qwen] Fix MXFP4 expert quantization across batch sizes and KV cache types
  - 说明：Purpose. Qwen4-35B-A3B and Qwen3.8-Flash-Next can use a different MXFP4 block scale and midpoint rounding for routed experts than their 检查点 recipe expects. I reproduced a second problem on Ascend 950. With hidden size 2048 and top-k
- [PR #24877](https://github.com/vllm-project/vllm-ascend/pull/24877) 已合并
  - 中文：[Feature][SpecDecode] 支持 Qwen4Exp DSpark 投机解码
  - 原文：[Feature][SpecDecode] Support Qwen4Exp DSpark speculative decoding
  - 说明：启用 Qwen4Exp (Qwen3.8-Flash-Next) DSpark 投机解码 ( method="dspark" , Qwen3DSparkModel , aux hidden state="hc mix" ) on vLLM main ( main-to-main ) with a minimal change confined strictly to vllm ascend/models/qwen4 exp/缓存
- [PR #29318](https://github.com/vllm-project/vllm-ascend/pull/29318) 进行中
  - 中文：[Doc][Recipe] 更新 the Ascend deployment guide for the Qwen3.8-27B overlay
  - 原文：[Doc][Recipe] Update the Ascend deployment guide for the Qwen3.8-27B overlay
  - 说明：更新 guide sections.ascend in the Qwen/Qwen3.8-27B overlay. Scope: recipes 元数据 only — one file, recipes/overlays/Qwen/Qwen3.8-27B.yaml . The Ascend guide section follows the 共享 Ascend guide layout: - 1. Prerequisites — five-colu
- [PR #24762](https://github.com/vllm-project/vllm-ascend/pull/24762) 已关闭
  - 中文：[Feature][Attention][A3] 启用 A3 BF16 TileLang GDN RecoverSSM for Qwen3.8 Flash Next
  - 原文：[Feature][Attention][A3] Enable A3 BF16 TileLang GDN RecoverSSM for Qwen3.8 Flash Next
  - 说明：Enables Ascend A3 BF16 pure-TileLang GDN RecoverSSM (from 24761 ) for Qwen3.8 Flash Next ( qwen4 exp ), stacked cleanly on top of 24609 ( 0 overlapping files with ops PR 24761, 0 changes to patch qwen3 5.py ). - Depends on : 24609 (A3 Recov
- [Issue #29290](https://github.com/vllm-project/vllm-ascend/issues/29290) 进行中
  - 中文：[Usage] Is it normal for two 300i duo devices with 加载 qwen3.8-27b-w8a8-310p to only achieve a speed of 10t/s
  - 原文：[Usage]: Is it normal for two 300i duo devices with loading qwen3.8-27b-w8a8-310p to only achieve a speed of 10t/s
- [Issue #29273](https://github.com/vllm-project/vllm-ascend/issues/29273) 进行中
  - 中文：[Bug][Ascend 950][C8 MXFP8 KV] # Missing `QuantFlashAttn` (QFA) op in bundled CANN of v0.35.0rc1-a5 images -> `aclnnQuantFlashAttn` fails with EZ1009 / EZ1008
  - 原文：# [Bug][Ascend 950][C8 MXFP8 KV] Missing `QuantFlashAttn` (QFA) op in bundled CANN of v0.35.0rc1-a5 images -> `aclnnQuantFlashAttn` fails with EZ1009 / EZ1008
  - 说明：📚 The doc issue Summary When 服务 Qwen3.8-27B-w8a8c8-mxfp8 on Ascend 950 with --kv-缓存-dtype mxfp8 using the released vllm-ascend:v0.35.0rc1-a5 image (and the related 夜间 a5 image), startup/first-request fails because aclnnQuantFl
- [Issue #29264](https://github.com/vllm-project/vllm-ascend/issues/29264) 进行中
  - 中文：[Doc] Recipe page shows an unsupported `pip / uv` install option for Ascend 910B A2 Python frontend + PD Disaggregation
  - 原文：[Doc]: Recipe page shows an unsupported `pip / uv` install option for Ascend 910B A2 Python frontend + PD Disaggregation
  - 说明：📚 The doc issue Describe the doc issue 文档问题 On the Qwen/Qwen3.8-27B recipe page, selecting Ascend 910B 64G/NPU under Hardware, then A2 Python frontend and 预填充/解码 Disaggregation , shows two install options under INSTALL: pip / uv an
- [PR #28795](https://github.com/vllm-project/vllm-ascend/pull/28795) 已关闭
  - 中文：[Doc][Recipe] Standardize Qwen3.8 and Qwen4-35B-A3B overlay labels, descriptions and runbooks
  - 说明：Superseded by 28786. The changes have been consolidated there alongside the related Qwen overlays. Consolidates the Qwen3.8 and Qwen4-35B-A3B Ascend overlay 更新 into one change (supersedes 28788 and 28789). Standardizes the Qwen3.8 and
- [PR #28263](https://github.com/vllm-project/vllm-ascend/pull/28263) 已合并
  - 中文：[Doc] 移除 four stale Ascend recipe scenarios
  - 原文：[Doc] Remove four stale Ascend recipe scenarios
  - 说明：Removes four stale Ascend recipe presets and their dangling references: Model 移除 preset --- --- Qwen3.8-Flash-Next a2 single node GLM-5.3 ascend a2 w8a8c8 colocated GLM-5.3-Flash ascend a2 w8a8 colocated MiniMax-M3.1-Flash ascend a2 w4
- [Issue #29218](https://github.com/vllm-project/vllm-ascend/issues/29218) 进行中
  - 中文：[Doc][Recipe] Ascend 910B presets leak across strategies on Qwen3.8-27B page (A2 Python frontend offered under both 张量并行 and PD)
  - 原文：[Doc][Recipe]: Ascend 910B presets leak across strategies on Qwen3.8-27B page (A2 Python frontend offered under both Tensor Parallel and PD)
  - 说明：📚 The doc issue Describe the doc issue On the Qwen3.8-27B recipe page ( selecting Ascend 910B as the hardware and browsing the typical presets shows a preset/strategy coupling problem. For Ascend 910B the page should expose exactly two pre
- [PR #24033](https://github.com/vllm-project/vllm-ascend/pull/24033) 已合并
  - 中文：[Test] 新增 A5 Qwen3.8-27B memcache file-tier3 e2e and 夜间 pool watches
  - 原文：[Test] Add A5 Qwen3.8-27B memcache file-tier3 e2e and nightly pool watches
  - 说明：Adds Qwen3.8-27B W8A8-MXFP8 A5 memcache KV-pool coverage, with both memcache cases using the UBS IO local-directory file backend as the third tier: - e2e ( tests/e2e/pull request/four card a5/pool/test qwen38 27b w8a8 mxfp8 memcache pool.py
- [PR #29207](https://github.com/vllm-project/vllm-ascend/pull/29207) 进行中
  - 中文：[Ops][Feature] 为 Qwen/Qwen3.8-27B 添加 Ascend 覆盖层
  - 原文：[Ops][Feature] Add Ascend overlay for Qwen/Qwen3.8-27B
  - 说明：新增 the Huawei Ascend hardware overlay for Qwen/Qwen3.8-27B under recipes/overlays/ , carrying the NPU-specific launch arguments, environment, image pin and strategy 支持 captured from a live vLLM-Ascend deployment. Does this PR introduc
- [Issue #28897](https://github.com/vllm-project/vllm-ascend/issues/28897) 已关闭
  - 中文：[Perf][Recipe] PD-cluster preset disables static 内核 on 解码 by default: TPOT 18.4 ms → 31.9 ms
  - 原文：[Perf][Recipe] PD-cluster preset disables static kernel on decode by default: TPOT 18.4 ms → 31.9 ms
  - 说明：The ascend 910c pd preset for Qwen3.8-Flash-Next explicitly disables static 内核 on the 解码 pool: Qwen3.8-Flash-Next 的 ascend 910c pd preset 在 解码 池的启动命令里显式关闭了 static 内核： With this default, steady-state 解码 TPOT is 31.9 ms .
- [PR #29000](https://github.com/vllm-project/vllm-ascend/pull/29000) 已合并
  - 中文：[Doc] 修复 MTP method name in Qwen3.8-27B A2 deployment examples
  - 原文：[Doc] Fix MTP method name in Qwen3.8-27B A2 deployment examples
  - 说明：What this fixes Backport of 28999 to releases/v0.34.0 . The A2 examples in docs/source/tutorials/models/Qwen3.8-27B.md still pass qwen3 5 mtp as the --投机-配置 method: That spelling predates the method 重命名. The 950DT, 950PR, A3

#### 2026-12-28

- [Issue #29036](https://github.com/vllm-project/vllm-ascend/issues/29036) 进行中
  - 中文：[RFC] UBTree 投机解码 for Qwen3.8-27B on Ascend with Model Runner V2
  - 原文：[RFC]: UBTree speculative decoding for Qwen3.8-27B on Ascend with Model Runner V2
  - 说明：Motivation Implementation PR 29009 adds the Qwen3.8-27B UBTree draft to vLLM Ascend. This RFC asks whether to expose it as an opt-in Model Runner V2 method, how to count its verification budget, and which parts of verification should be sha
- [PR #29017](https://github.com/vllm-project/vllm-ascend/pull/29017) 进行中
  - 中文：[Performance][Qwen4Exp] 融合 INT8 C8 QSA main Q/Gate 拆分, query 量化, and KV page writes
  - 原文：[Performance][Qwen4Exp] Fuse INT8 C8 QSA main Q/Gate split, query quantization, and KV page writes
  - 说明：�� 1. Purpose : On Atlas A2/A3 Qwen4Exp ( Qwen4-35B-A3B ) and Qwen3.8-Flash-Next INT8 C8 QSA deployments, main 注意力 Q/K/V/Gate preparation ( 拆分 qkv rmsnorm mrope ), INT8 C8 main query dynamic 量化 ( quantize qsa query ), and
- [PR #28999](https://github.com/vllm-project/vllm-ascend/pull/28999) 已合并
  - 中文：[Doc] 修复 MTP method name in Qwen3.8-27B A2 deployment examples
  - 原文：[Doc] Fix MTP method name in Qwen3.8-27B A2 deployment examples
  - 说明：What this fixes The A2 examples in docs/source/tutorials/models/Qwen3.8-27B.md still pass qwen3 5 mtp as the --投机-配置 method: That spelling predates the method 重命名. The 950DT, 950PR, A3 and 300I Duo examples in the same docum
- [PR #29009](https://github.com/vllm-project/vllm-ascend/pull/29009) 草稿
  - 中文：[Feature][Spec Decode] 支持 Qwen3.8-27B UBTree 投机解码 on Ascend
  - 原文：[Feature][Spec Decode] Support Qwen3.8-27B UBTree speculative decoding on Ascend
  - 说明：Refs 29036 for the authors' UBTree workflow, the Ascend verification and 缓存 design, and open questions about the node budget. Purpose. 启用 the released Qwen3.8-27B UBTree draft on Ascend 950DT. Its trained selector scores transitions
- [PR #18621](https://github.com/vllm-project/vllm-ascend/pull/18621) 已关闭
  - 中文：[BugFix] [KV Cache]恢复连续混合注意力+曼巴KV缓存布局
  - 原文：[BugFix][KV Cache] Restore contiguous hybrid Attention+Mamba KV cache layout
  - 说明：恢复 the contiguous per-layer K/V allocation for the ordinary 注意力 layers of hybrid 注意力+Mamba models (e.g. Qwen3.5 / Qwen3.8, qwen3 5 GDN) in MRv1, undoing the generic non-contiguous block-major layout introduced by 14340 for
- [PR #18983](https://github.com/vllm-project/vllm-ascend/pull/18983) 已关闭
  - 中文：[CI][Model] 新增 Qwen3.8 Flash Next performance 夜间用例
  - 原文：[CI][Model] Add Qwen3.8 Flash Next performance nightly cases
  - 说明：合并 order: 合并 20509 into releases/v0.32.0rc first. This main PR is on hold and remains draft; do not 合并 it yet. 新增 Qwen3.8 Flash Next 128K/1K and 16K/1K performance 回退 cases for A3 and A5 through the existing YAML-driven Ni
- [PR #24112](https://github.com/vllm-project/vllm-ascend/pull/24112) 已关闭
  - 中文：[Performance] 新增 opt-in 融合 TileLang ChunkGDN on A3
  - 原文：[Performance] Add opt-in fused TileLang ChunkGDN on A3
  - 说明：Adds an opt-in, precompiled A3 TileLang/AscendC Chunk64 backend for Qwen3.8 Flash Next . Prepare combines strided input loads, Q/K normalization, gate 前缀 sums, triangular solve and U/W construction. A second 内核 performs recurrent H/
- [PR #28883](https://github.com/vllm-project/vllm-ascend/pull/28883) 已合并
  - 中文：[Doc][Recipe] Leave room for generation after 128K prompts on Qwen3.8-Flash-Next A2 and A3
  - 说明：Purpose The Qwen3.8-Flash-Next TP8 single-service recipes on Atlas A2 and A3 set --max-model-len to 131072. A 128K prompt uses that entire context. Generating 1024 tokens requires at least 132096 tokens, plus any chat template overhead. Imp
- [PR #28245](https://github.com/vllm-project/vllm-ascend/pull/28245) 已合并
  - 中文：[CI] 新增 每周 Qwen3.8-27B-w8a8-A3
  - 原文：[CI] add weekly Qwen3.8-27B-w8a8-A3
  - 说明：[] This PR Qwen3.8-27B acc/perf cases on A3, we need test them daily. NO by the running the test --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves
- [PR #28873](https://github.com/vllm-project/vllm-ascend/pull/28873) 进行中
  - 中文：[Performance] # 优化 Qwen3.8 dense 解码 paths on Ascend 950DT
  - 原文：# [Performance] Optimize Qwen3.8 dense decode paths on Ascend 950DT
  - 说明：[Performance] 优化 Qwen3.8 dense 解码 paths on Ascend 950DT 减少 redundant 内核 and 显存 traffic for dense Qwen3.5-family models ( qwen3 5 text , including Qwen3.8-27B) on Ascend 950DT/A5, improving 预填充/解码 latency and t

#### 2026-12-27

- [PR #28830](https://github.com/vllm-project/vllm-ascend/pull/28830) 进行中
  - 中文：[Perf][Model] TP-shard bf16 LightningIndexerV2 预填充 scoring for qwen4_exp
  - 原文：[Perf][Model] TP-shard bf16 LightningIndexerV2 prefill scoring for qwen4_exp
  - 说明：Problem For qwen4 exp models (e.g. Qwen3.8-Flash-Next) the QSA 索引器 key 缓存 ( 索引器 kv heads=1 ) and 索引器 query heads are replicated across TP ranks , so during 预填充 every TP rank redundantly scores all query rows through Light
- [PR #26888](https://github.com/vllm-project/vllm-ascend/pull/26888) 已关闭
  - 中文：[BugFix][配方] 按检查点划分的 Scope Qwen3.8-27B Python 预设
  - 原文：[BugFix][Recipe] Scope Qwen3.8-27B Python presets by checkpoint
  - 说明：Refs 26854. In the Qwen3.8-27B recipe on A2, the Python frontend preset also matches W8A8 and W8A8C8. Both 检查点 already require Python. As a result, the default W8A8 selection shows the Python preset, and a direct link to that preset
- [PR #28788](https://github.com/vllm-project/vllm-ascend/pull/28788) 已关闭
  - 中文：[Doc][Recipe] Standardize Qwen3.8 overlay labels, descriptions and runbooks
  - 说明：Standardizes the Qwen3.8 Ascend overlay 元数据 with the other Qwen families: - Replace verbose variant descriptions with short standardized descriptions linking the ModelScope 检查点. - Standardize variant labels ( W8A8 (Ascend) , W8
- [PR #28778](https://github.com/vllm-project/vllm-ascend/pull/28778) 进行中
  - 中文：[Performance][Qwen4Exp] 融合 INT8 C8 QSA preparation, Union input broadcast, and direct output gating
  - 原文：[Performance][Qwen4Exp] Fuse INT8 C8 QSA preparation, Union input broadcast, and direct output gating
  - 说明：1. Purpose : On Atlas A2/A3 INT8 C8 deployments of Qwen4Exp ( Qwen4-35B-A3B ) and Qwen3.8-Flash-Next , each QSA 注意力 layer previously executed 5 separate pre-注意力 operators on 预填充 ( 拆分 qkv rmsnorm mrope 内核 , compress qs

#### 2026-12-26

- [Issue #14419](https://github.com/vllm-project/vllm-ascend/issues/14419) 已关闭
  - 中文：[Doc] Feedback for `/zh-cn/latest/tutorials/models/Qwen3.8-27B.html`
  - 原文：[Doc]: Feedback for `/zh-cn/latest/tutorials/models/Qwen3.8-27B.html`
  - 说明：📚 The doc issue Question: For these A2 series machines such as 910b2 and 910b4, how should they be handled? Suggest a potential alternative/修复 No response
- [PR #27678](https://github.com/vllm-project/vllm-ascend/pull/27678) 已合并
  - 中文：[Doc] Clarify Qwen3.8-27B Atlas 800I A2 SKU requirements
  - 说明：Clarify the Atlas 800I A2 hardware scope of the Qwen3.8-27B tutorial so A2-series SKUs such as Ascend 910B2 and 910B4 are handled correctly: - 新增 an A2 SKU / HBM note in Section 3.1: the documented A2 examples target an 8-NPU node with 64G
- [PR #27741](https://github.com/vllm-project/vllm-ascend/pull/27741) 已关闭
  - 中文：[BugFix] 新增 950DT&950PR container library compatibility guidance
  - 原文：[BugFix] Add 950DT&950PR container library compatibility guidance
  - 说明：新增 conditional troubleshooting guidance to the Qwen3.8-27B tutorial for 950DT&950PR containers that fail during startup because libm or libc cannot be loaded. The note lists the compatibility links that resolve the library lookup failure i
- [PR #28557](https://github.com/vllm-project/vllm-ascend/pull/28557) 进行中
  - 中文：[Performance][Qwen4Exp] 启用 INT8 C8 预填充 context parallelism and 优化 QLI and GDN
  - 原文：[Performance][Qwen4Exp] Enable INT8 C8 prefill context parallelism and optimize QLI and GDN
  - 说明：Purpose. Qwen3.8-Flash-Next deployments with an INT8 C8 KV 缓存 and a dynamic INT8 索引器 could not 拆分 long prefills across context-parallel ranks. This change enables --预填充-context-parallel-size 1 with --解码-context-parallel-si

#### 2026-12-25

- [PR #23115](https://github.com/vllm-project/vllm-ascend/pull/23115) 已合并
  - 中文：[Refactor][MRV2] 对 Qwen4Exp 使用统一的 KV 缓存分配
  - 原文：[Refactor][MRV2] Use unified KV cache allocation for Qwen4Exp
  - 说明：迁移 Qwen4 / Qwen3.8-Flash-Next ( qwen4 exp ) onto the unified MRV2 descriptor KV 缓存 allocator ( unified allocate KV 缓存 + create KV 缓存 运行时 views ) and backend 运行时 view hooks ( get 运行时 shapes and dtypes + create 缓存
- [PR #28218](https://github.com/vllm-project/vllm-ascend/pull/28218) 已合并
  - 中文：[Test] 启用 three-level mooncake pool for A5 Qwen3.8 cases
  - 原文：[Test] Enable three-level mooncake pool for A5 Qwen3.8 cases
  - 说明：启用 three-level (HBM - DRAM - SSD) mooncake KV-缓存 pool for the A5 Qwen3.8-27B W8A8-MXFP8 e2e and 夜间用例. - Keep the 16GB mooncake DRAM segment so a 64K TP1 request and concurrent waves have headroom under 卸载 on evict ; the
- [PR #25586](https://github.com/vllm-project/vllm-ascend/pull/25586) 已关闭
  - 中文：[Feature][HiSparse] 支持 Qwen3.8-Flash-Next C8 on disaggregated 解码
  - 原文：[Feature][HiSparse] Support Qwen3.8-Flash-Next C8 on disaggregated Decode
  - 说明：启用 Qwen3.8-Flash-Next C8 with HiSparse on disaggregated 解码. 预填充 keeps its native 缓存. 解码 imports K, V and dynamic K scales over Mooncake MemFabric Pull, retains the 检查点's V scales and uses native GBSA for A3 INT8 an
- [PR #28383](https://github.com/vllm-project/vllm-ascend/pull/28383) 进行中
  - 中文：[BugFix][Platform] Realign stale derived mamba_block_size when 前缀缓存 is disabled
  - 原文：[BugFix][Platform] Realign stale derived mamba_block_size when prefix caching is disabled
  - 说明：Fixes 28144 On Ascend 910C with PD disaggregation, Qwen3.8-Flash-Next (arch Qwen4ExpMTP, hybrid mamba/SSM) 解码 workers 崩溃 during VllmConfig construction with: --mamba-block-size can only be set with --启用-前缀-缓存 even though
- [PR #28376](https://github.com/vllm-project/vllm-ascend/pull/28376) 已关闭
  - 中文：[Doc][Recipe] Note setting --gpu-显存-utilization 0.85 when enabling static 内核 for Qwen3.8-Flash-Next
  - 原文：[Doc][Recipe] Note setting --gpu-memory-utilization 0.85 when enabling static kernel for Qwen3.8-Flash-Next
  - 说明：In recipes/overlays/Qwen/Qwen3.8-Flash-Next.yaml , 启用 static 内核 is false by default across all presets. This PR 更新 the static-内核 note and guide sections.ascend to explicitly remind users that when enabling "启用 static ke
- [Issue #28344](https://github.com/vllm-project/vllm-ascend/issues/28344) 进行中
  - 中文：[Performance][A2] Qwen3.8-Flash-Next W4A8 PD recipe: v0.35.0rc regresses vs v0.34.0

#### 2026-12-24

- [PR #28193](https://github.com/vllm-project/vllm-ascend/pull/28193) 已合并
  - 中文：[Doc][Recipe] 更新 the Qwen3.8-27B recipe for the PD tab restructure and 工具调用 flags
  - 原文：[Doc][Recipe] Update the Qwen3.8-27B recipe for the PD tab restructure and tool-call flags
  - 说明：Companion of 28100 (tutorial restructure, merged separately). 更新 the Qwen3.8-27B recipe overlay for the tutorial's PD section restructure in 28100: - Deep links : the four URLs pointing into the tutorial's PD sections now target the new
- [PR #28100](https://github.com/vllm-project/vllm-ascend/pull/28100) 已合并
  - 中文：[Doc] Group the Qwen3.8-27B PD deployment behind hardware tabs
  - 说明：Restructure the Qwen3.8-27B tutorial's PD disaggregation deployment into the tabbed layout used by the Qwen3.8-Flash-Next tutorial's section 5.2. The three former sections — 5.2 (Atlas 800I A3 3P1D), 5.2.4 (Atlas 800I A2 1P1D) and 5.3 (950P
- [Issue #26735](https://github.com/vllm-project/vllm-ascend/issues/26735) 已关闭
  - 中文：[Bug] PCP 权重 sharding silently skips the Qwen3.8 input embedding when `前缀` is omitted
  - 原文：[Bug]: PCP weight sharding silently skips the Qwen3.8 input embedding when `prefix` is omitted
  - 说明：With PCP 启用, the Qwen3.8-Flash-Next (Qwen4Exp) input embedding selects ordinary TP while the LM head selects TP × PCP. This leaves a copy of each input vocabulary shard on every PCP rank, defeating the expected 权重-显存 saving for
- [Issue #28260](https://github.com/vllm-project/vllm-ascend/issues/28260) 进行中
  - 中文：[Doc] ascend_a3_3p1d recipe over-reports node count (shows 4x Ascend 910C, actually needs 1 host / 4 cards / 8 dies)
  - 原文：[Doc]: ascend_a3_3p1d recipe over-reports node count (shows 4x Ascend 910C, actually needs 1 host / 4 cards / 8 dies)
  - 说明：📚 The doc issue The doc issue Summary The ascend a3 3p1d preset for Qwen3.8-27B is defined as a single-host deployment: one Atlas 800I A3 / Ascend 910C host, with the four workers pinned to different dies via ASCEND RT 可见 DEVICES . Th
- [PR #28195](https://github.com/vllm-project/vllm-ascend/pull/28195) 进行中
  - 中文：[CI] 新增 夜间 Qwen3.8-27B-w8a8c8-A5
  - 原文：[CI] add nightly Qwen3.8-27B-w8a8c8-A5
  - 说明：[] This PR Qwen3.8-27B acc/perf cases on A5, we need test them daily. NO by the running the test --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves
- [PR #27923](https://github.com/vllm-project/vllm-ascend/pull/27923) 已合并
  - 中文：[Test] 新增 A5 Qwen3.8-27B mooncake pool e2e and 夜间用例
  - 原文：[Test] Add A5 Qwen3.8-27B mooncake pool e2e and nightly cases
  - 说明：新增 the A5 Qwen3.8-27B W8A8-MXFP8 TP1 mooncake KV-pool A/B coverage as a PR e2e baseline plus stacked 夜间 variants: - e2e baseline ( tests/e2e/pull request/four card a5/pool/test qwen38 27b w8a8 mxfp8 pool.py ): non-layerwise, non-specu
- [Issue #28144](https://github.com/vllm-project/vllm-ascend/issues/28144) 进行中
  - 中文：[Bug][Ascend] Qwen3.8 hybrid mamba (Qwen4ExpMTP): disabling 前缀缓存 fails VllmConfig validation: --mamba-block-size can only be set with --启用-前缀-缓存
  - 原文：[Bug][Ascend] Qwen3.8 hybrid mamba (Qwen4ExpMTP): disabling prefix caching fails VllmConfig validation: --mamba-block-size can only be set with --enable-prefix-caching
  - 说明：On Ascend 910C, launching Qwen3.8-Flash-Next (architecture Qwen4ExpMTP , a hybrid mamba/SSM model) with PD disaggregation : the 解码 node uses --no-启用-前缀-缓存 together with a long --max-model-len . All 8 解码 workers fail dur
- [PR #28101](https://github.com/vllm-project/vllm-ascend/pull/28101) 进行中
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] Group the Qwen3.8-27B PD deployment behind hardware tabs (from #28100)
  - 说明：Companion of 28100 on main . Original PR: 28100 Original author: @AJF-cmd --- Restructure the Qwen3.8-27B tutorial's PD disaggregation deployment into the tabbed layout used by the Qwen3.8-Flash-Next tutorial's section 5.2. The three former

#### 2026-12-23

- [PR #28014](https://github.com/vllm-project/vllm-ascend/pull/28014) 进行中
  - 中文：[Performance][KV Pool] Probe the final replay 检查点 for Qwen HiSparse
  - 原文：[Performance][KV Pool] Probe the final replay checkpoint for Qwen HiSparse
  - 说明：This PR reduces MemCache lookups for HiSparse models with cacheable recurrent states, including Qwen3.8-Flash-Next. To reuse a 16K-token 前缀, 注意力 needs all KV blocks through 16K, but Gated DeltaNet (GDN) needs only the recurrent st
- [PR #27953](https://github.com/vllm-project/vllm-ascend/pull/27953) 进行中
  - 中文：[Performance][A3] 启用 MegaGDN 预填充 and 投机 解码 for Qwen3.8-27B TP2
  - 原文：[Performance][A3] Enable MegaGDN prefill and speculative decode for Qwen3.8-27B TP2
  - 说明：启用 FlashInfer MegaGDN for the dense Qwen3.8-27B layout on Ascend A3 with TP2. Each rank has 8 K heads, 24 V heads and only 48 BA channels. The adapter preserves all 48 scales, handles the partial 32-column INT8 tile and reduces the loca
- [PR #27918](https://github.com/vllm-project/vllm-ascend/pull/27918) 已合并
  - 中文：[Doc][Recipe] 启用 Qwen3.8 PD 前缀缓存 and explain Qwen4 1M context on A3 and 950DT
  - 原文：[Doc][Recipe] Enable Qwen3.8 PD prefix caching and explain Qwen4 1M context on A3 and 950DT
  - 说明：Qwen3.8-Flash-Next direct 1P1D presets 移除 the inherited 前缀缓存 flag on 解码 and 新增 --no-启用-前缀-缓存 . With 长上下文 and MTP, a 1,000,000-token target and a 262,144-token draft could then trigger a Mamba block
- [PR #27925](https://github.com/vllm-project/vllm-ascend/pull/27925) 已合并
  - 中文：[Doc] Clarify Qwen3.8 PD 前缀缓存 and Qwen4 1M context on A3 and 950DT
  - 原文：[Doc] Clarify Qwen3.8 PD prefix caching and Qwen4 1M context on A3 and 950DT
  - 说明：启用 前缀缓存 in the Qwen3.8-Flash-Next basic 解码 examples to match 预填充 and the existing long-context examples. Keep the instructions for disabling 缓存 on both roles for a 16K benchmark without a 共享 前缀. With MTP
- [PR #27940](https://github.com/vllm-project/vllm-ascend/pull/27940) 进行中
  - 中文：[Doc][v0.35.0rc] Backport Qwen3.8 PD 前缀缓存 and Qwen4 1M context guidance
  - 原文：[Doc][v0.35.0rc] Backport Qwen3.8 PD prefix caching and Qwen4 1M context guidance
  - 说明：Backports both commits from 27925 ( ea7c1a224 and 84f890337 ) to releases/v0.35.0rc for A3 series and 950DT products. - Qwen3.8-Flash-Next now shows 前缀缓存 启用 on both 预填充 and 解码 in the basic PD examples, consistent with
- [Issue #23616](https://github.com/vllm-project/vllm-ascend/issues/23616) 已关闭
  - 中文：[Doc]：Qwen 模型教程省略了 --tool-call-parser / --enable-auto-tool-choice，因此发送 tool_choice: "auto" 的客户端会收到 HTTP 400 错误。
  - 原文：[Doc]: Qwen model tutorials omit --tool-call-parser / --enable-auto-tool-choice, so clients that send tool_choice: "auto" get HTTP 400
  - 说明：📚 The doc issue Summary Deploying a Qwen model by following the Ascend model tutorials (checked on Qwen3.8-27B ) yields a server that rejects every request carrying tools + tool choice: "auto" with HTTP 400: Agent-style clients (any harnes
- [PR #27906](https://github.com/vllm-project/vllm-ascend/pull/27906) 草稿
  - 中文：[Doc][Recipe] 对齐 Qwen3.8-Flash-Next A3 direct 1P1D with the 128K baseline
  - 原文：[Doc][Recipe] Align Qwen3.8-Flash-Next A3 direct 1P1D with the 128K baseline
  - 说明：对齐 the A3 W4A8C8 direct PD preset with the 16K and 128K 服务 配置. Keep MTP3 and the existing 143360-token limit on both roles, explicitly deselect 长上下文 and Text Only, set the PLE backend to torch, drop the 预填充 pr
- [Issue #23033](https://github.com/vllm-project/vllm-ascend/issues/23033) 已关闭
  - 中文：[Bug] Ascend 950DT机器，Qwen3.8-Flash-Next模型在function call场景存在精度问题
  - 原文：[Bug]: Ascend 950DT机器，Qwen3.8-Flash-Next模型在function call场景存在精度问题
- [PR #27849](https://github.com/vllm-project/vllm-ascend/pull/27849) 已合并
  - 中文：[Doc] 新增 Qwen3.8-27B to the feature 支持 matrix
  - 原文：[Doc] Add Qwen3.8-27B to the feature support matrix
  - 说明：The Qwen3.8-27B tutorial is now one of the most complete model guides (single-node deployment on 950DT, 950PR, A2, A3 and Atlas 300I Duo, plus PD disaggregation on 950-series (4P1D), A3 (3P1D) and A2), but the model had no feature-stacking
- [Issue #22994](https://github.com/vllm-project/vllm-ascend/issues/22994) 已关闭
  - 中文：[Doc] vLLM Ascend (中文) Qwen3.8-Flash-Next的模型教程章节的Ascend 950DT系列的容器启动脚本缺少““-v /etc/hccl_rootinfo.json:/etc/hccl_rootinfo.json \””
  - 原文：[Doc]: vLLM Ascend (中文) Qwen3.8-Flash-Next的模型教程章节的Ascend 950DT系列的容器启动脚本缺少““-v /etc/hccl_rootinfo.json:/etc/hccl_rootinfo.json \””
  - 说明：📚 The doc issue Qwen3.8-Flash-Next的模型教程章节的Ascend 950DT系列的容器启动脚本缺少“-v /etc/hccl rootinfo.json:/etc/hccl rootinfo.json \”，导致模型启动时有hccl报错问题 <img width="865" height="394" alt="图片" src=" / Suggest a potential alternative/修复 建议刷新950的容器启动脚本，添加“-
- [PR #27703](https://github.com/vllm-project/vllm-ascend/pull/27703) 已合并
  - 中文：[Doc] Mount hccl_rootinfo.json in Qwen3.8-Flash-Next 950DT examples
  - 说明：Fixes 22994. The 950DT container examples in the Qwen3.8-Flash-Next tutorial mounted /etc/hixlep but omitted /etc/hccl rootinfo.json , although the installation precheck and the KV 缓存 Pool guide list that file as a 950DT container requir
- [PR #27370](https://github.com/vllm-project/vllm-ascend/pull/27370) 已合并
  - 中文：[Feature][HiSparse] 支持 unequal TP for Qwen3.8-Flash-Next Pull and layerwise Push
  - 原文：[Feature][HiSparse] Support unequal TP for Qwen3.8-Flash-Next Pull and layerwise Push
  - 说明：启用 TP4→TP2 and TP2→TP4 for Qwen3.8-Flash-Next HiSparse with Mooncake MemFabric Pull and layerwise Push. Both TP sizes place one KV head on each rank. TP4 replicates each head across two ranks. - Pull now accepts unequal TP sizes with an
- [PR #27854](https://github.com/vllm-project/vllm-ascend/pull/27854) 进行中
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 新增 Qwen3.8-27B to the feature 支持 matrix (from #27849)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Add Qwen3.8-27B to the feature support matrix (from #27849)
  - 说明：Companion of 27849 on main . Original PR: 27849 Original author: @AJF-cmd --- 新增 feature-stacking rows for Qwen3.8-27B to the 950PR&950DT and A2/A3 tabs of the supported models matrix: - The values follow this branch's Qwen3.6-27B rows — b
- [PR #27615](https://github.com/vllm-project/vllm-ascend/pull/27615) 已合并
  - 中文：[Doc] Use the W8A8C8 权重 with INT8 KV 缓存 in the Qwen3.8-27B A2 PD scripts
  - 原文：[Doc] Use the W8A8C8 weight with INT8 KV cache in the Qwen3.8-27B A2 PD scripts
  - 说明：Description Follow-up to 27452: 切换 the Section 5.2.4 A2 PD launch scripts to the Qwen3.8-27B-w8a8c8 检查点 with INT8 KV 缓存: - MODEL PATH placeholder <LOCAL W8A8 MODEL PATH - <LOCAL W8A8C8 MODEL PATH , with the e.g. Qwen3.8-27B-w8
- [PR #27616](https://github.com/vllm-project/vllm-ascend/pull/27616) 已合并
  - 中文：[Doc][v0.34.0] Use the W8A8C8 权重 with INT8 KV 缓存 in the Qwen3.8-27B A2 PD scripts
  - 原文：[Doc][v0.34.0] Use the W8A8C8 weight with INT8 KV cache in the Qwen3.8-27B A2 PD scripts
  - 说明：Description Follow-up to 27453: 切换 the Section 5.2.4 A2 PD launch scripts to the Qwen3.8-27B-w8a8c8 检查点 with INT8 KV 缓存: - MODEL PATH placeholder <LOCAL W8A8 MODEL PATH - <LOCAL W8A8C8 MODEL PATH , with the e.g. Qwen3.8-27B-w8

#### 2026-12-22

- [PR #27578](https://github.com/vllm-project/vllm-ascend/pull/27578) 已合并
  - 中文：[BugFix] Clarify Qwen3.8-Flash-Next PD container mounts
  - 说明：Clarify the 950DT products PD container setup in the Qwen3.8-Flash-Next tutorial. The 950DT command already mounts /etc/hixlep/ , but it did not explain that host-generated /etc/hccl rootinfo.json must also be mounted, or when /lib/route.co
- [PR #27770](https://github.com/vllm-project/vllm-ascend/pull/27770) 进行中
  - 中文：[Feature][HiSparse] 支持 Qwen3.8-Flash-Next and Qwen4 C4/C8 解码 with MemFabric Pull and cold KV
  - 原文：[Feature][HiSparse] Support Qwen3.8-Flash-Next and Qwen4 C4/C8 Decode with MemFabric Pull and cold KV
  - 说明：This PR integrates Qwen3.8-Flash-Next and Qwen4 HiSparse 支持 for co-located 服务 and 分离式预填充/解码. It builds on the C8 work in 25586. 预填充 can stay on ordinary QSA while 解码 uses HiSparse. - 支持 packed INT8
- [PR #27611](https://github.com/vllm-project/vllm-ascend/pull/27611) 已合并
  - 中文：[Doc][Recipe] 对齐 the 950-series 解码 settings with the validated deployment in the Qwen3.8-27B PD presets
  - 原文：[Doc][Recipe] Align the 950-series Decode settings with the validated deployment in the Qwen3.8-27B PD presets
  - 说明：Recipe-overlay companion of the tutorial 更新 27609. - The 950DT and 950PR 4P1D presets share one 解码 role definition ( roles anchor); its args now set --max-num-batched-tokens 512 (overriding the variant-level 16384) and --max-num-seq
- [PR #27609](https://github.com/vllm-project/vllm-ascend/pull/27609) 已合并
  - 中文：[Doc] 对齐 the 950-series 解码 settings with the validated deployment in the Qwen3.8-27B PD example
  - 原文：[Doc] Align the 950-series Decode settings with the validated deployment in the Qwen3.8-27B PD example
  - 说明：In the Qwen3.8-27B tutorial's 950-series (950DT/950PR) PD disaggregation example (Section 5.3.2), the 解码 node's settings change to match the validated deployment: - --max-num-batched-tokens : 16384 → 512 — the 解码 role serves token g
- [PR #27610](https://github.com/vllm-project/vllm-ascend/pull/27610) 已合并
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 对齐 the 950-series 解码 settings with the validated deployment in the Qwen3.8-27B PD example (from #27609)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Align the 950-series Decode settings with the validated deployment in the Qwen3.8-27B PD example (from #27609)
  - 说明：Companion of 27609 on main . Original PR: 27609 Original author: @AJF-cmd --- In the Qwen3.8-27B tutorial's 950-series (950DT/950PR) PD disaggregation example (Section 5.3.2), the 解码 node's settings change to match the validated deploym
- [PR #27650](https://github.com/vllm-project/vllm-ascend/pull/27650) 进行中
  - 中文：[Performance][Qwen4Exp] Unify INT8 C8 QSA operator fusions and 预填充/解码 优化
  - 原文：[Performance][Qwen4Exp] Unify INT8 C8 QSA operator fusions and prefill/decode optimizations
  - 说明：Consolidates Qwen4Exp / Qwen3.8-Flash-Next INT8 C8 QSA ( AscendQwen4ExpQSAAttention ) operator fusions and 预填充/解码 优化 on Atlas A2/A3 into clean single-operator Triton modules, decoupled from 27902 ( pack qsa group indices
- [PR #27629](https://github.com/vllm-project/vllm-ascend/pull/27629) 草稿
  - 中文：[Doc][Recipes] 移除 privileged mode from Ascend model container examples
  - 原文：[Doc][Recipes] Remove privileged mode from Ascend model container examples
  - 说明：The Qwen3.6 and Qwen4 tutorials still started some containers with --privileged , and the Qwen3.8 guide suggested enabling it to write host 内核 settings. - Drop the flag from the Qwen3.6 A3 and 950DT commands and the Qwen4 950DT command.
- [PR #27452](https://github.com/vllm-project/vllm-ascend/pull/27452) 已合并
  - 中文：[Doc] 对齐 the Qwen3.8-27B A2 single-node example with the validated deployment
  - 原文：[Doc] Align the Qwen3.8-27B A2 single-node example with the validated deployment
  - 说明：Description The Section 5.1 A2 single-node tab was drafted from the PD 解码-side script; this PR aligns it with the validated A2 single-node deployment instead: - max-num-batched-tokens 512 - 16384 and max-num-seqs 12 - 32 , matching the
- [PR #26304](https://github.com/vllm-project/vllm-ascend/pull/26304) 已合并
  - 中文：[Test] 拆分 the Qwen3.8-27B mooncake KV-pool A/B driver per scenario
  - 原文：[Test] Split the Qwen3.8-27B mooncake KV-pool A/B driver per scenario
  - 说明：tests/e2e/pull request/one card/kv pool/test qwen38 mooncake pool ab a2.py runs the two mooncake KV-pool A/B scenarios ( mooncake bulk tier2 , mooncake layerwise tier3 ) as two parameters of one test. CI schedules, times and watchdogs one t
- [PR #27453](https://github.com/vllm-project/vllm-ascend/pull/27453) 已合并
  - 中文：[Doc][v0.34.0] 对齐 the Qwen3.8-27B A2 single-node example with the validated deployment
  - 原文：[Doc][v0.34.0] Align the Qwen3.8-27B A2 single-node example with the validated deployment
  - 说明：Description The Section 5.1 A2 single-node tab was drafted from the PD 解码-side script; this PR aligns it with the validated A2 single-node deployment instead: - max-num-batched-tokens 512 - 16384 and max-num-seqs 12 - 32 , matching the

#### 2026-12-21

- [PR #27363](https://github.com/vllm-project/vllm-ascend/pull/27363) 已合并
  - 中文：[Doc][Recipe] Move the Qwen3.8-27B PD recipes to MooncakeConnectorV2 and refresh the 950-series example
  - 说明：Recipe-overlay companion of the tutorial 更新 27354. It applies the same corrections to recipes/overlays/Qwen/Qwen3.8-27B.yaml so the rendered recipe commands do not contradict the tutorial they link to: - MooncakeConnectorV1 → MooncakeCo
- [PR #27504](https://github.com/vllm-project/vllm-ascend/pull/27504) 进行中
  - 中文：[Cherry-pick][releases/v0.35.0rc][Doc] Sync Qwen4-35B-A3B and Qwen3.8-Flash-Next tutorials with main (from #27217, #27399)
  - 说明：Sync releases/v0.35.0rc with main for Qwen4-35B-A3B and Qwen3.8-Flash-Next documentation (backporting 27217 and 27399, plus 27142 anchor/polish fixes on these two tutorials): - docs/source/tutorials/models/Qwen4-35B-A3B.md & docs/source/tut
- [PR #25952](https://github.com/vllm-project/vllm-ascend/pull/25952) 已关闭
  - 中文：[Doc] docs: 新增 C8 INT8 KV 缓存 deployment to the Qwen3.8-27B A2/A3 tutorial
  - 原文：[Doc]docs: add C8 INT8 KV cache deployment to the Qwen3.8-27B A2/A3 tutorial
  - 说明：新增 --kv-缓存-dtype int8 to the A3/A2 startup command, 补充文档 the two flashinfer environment variables (FLASHINFER NPU JIT 禁用, ASCEND CUSTOM OPP PATH) with a vendor-path discovery note, and 新增 a FAQ entry explaining the CANN custom
- [PR #26091](https://github.com/vllm-project/vllm-ascend/pull/26091) 已关闭
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 新增 C8 INT8 KV 缓存 deployment to the Qwen3.8-27B A2/A3 tutorial (from #25952)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] add C8 INT8 KV cache deployment to the Qwen3.8-27B A2/A3 tutorial (from #25952)
  - 说明：Cherry-pick of 25952 onto releases/v0.34.0 , where the C8 INT8 KV 缓存 支持 was backported by 24905 (from 21570). 新增 --kv-缓存-dtype int8 to the A3/A2 startup command, 补充文档 the two flashinfer environment variables ( FLASHINFER NPU
- [PR #27024](https://github.com/vllm-project/vllm-ascend/pull/27024) 已关闭
  - 中文：[Doc][Recipe] 恢复 the FlashInfer environment setup for the Qwen3.8-27B INT8 KV 缓存
  - 原文：[Doc][Recipe] Restore the FlashInfer environment setup for the Qwen3.8-27B INT8 KV cache
  - 说明：The eager flashinfer import that registered the QFA operator vendors during vllm-ascend startup is being reverted (it causes other problems), so the INT8 KV 缓存 path needs the manual FlashInfer environment setup again. 26914 移除 that
- [PR #27177](https://github.com/vllm-project/vllm-ascend/pull/27177) 已关闭
  - 中文：[Doc] 修复 the stale A3-example comparison in the Qwen3.8-27B A2 PD guide
  - 原文：[Doc] Fix the stale A3-example comparison in the Qwen3.8-27B A2 PD guide
  - 说明：The "Key differences from the A3 example" bullets in the Qwen3.8-27B A2 PD disaggregation section (5.2.4) still describe the A3 example as it was before the W8A8C8 更新 ( 26896). The current A3 5.2 scripts use HCCL BUFFSIZE=1024 and set -
- [PR #27180](https://github.com/vllm-project/vllm-ascend/pull/27180) 已关闭
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 修复 the stale A3-example comparison in the Qwen3.8-27B A2 PD guide (from #27177)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Fix the stale A3-example comparison in the Qwen3.8-27B A2 PD guide (from #27177)
  - 说明：Companion of 27177 on main . Original PR: 27177 Original author: @AJF-cmd --- The "Key differences from the A3 example" bullets in the Qwen3.8-27B A2 PD disaggregation section (5.2.4) still describe the A3 example as it was before the W8A8C
- [PR #27411](https://github.com/vllm-project/vllm-ascend/pull/27411) 已合并
  - 中文：[Doc][Recipe] Drop A3/950DT W4A8 in Qwen3.8 and 移除 Qwen4 decode_cudagraph_capture_request_sizes
  - 原文：[Doc][Recipe] Drop A3/950DT W4A8 in Qwen3.8 and remove Qwen4 decode_cudagraph_capture_request_sizes
  - 说明：Clean up recipes/overlays/Qwen/Qwen3.8-Flash-Next.yaml so A3 ( ascend 910c ) and 950DT ( ascend 950dt ) only expose W4A8C8 variants and presets, while keeping W4A8 ( ascend w4a8 ) for Atlas A2 ( ascend 910b ): - A2 ( ascend 910b ) : keep as
- [PR #27399](https://github.com/vllm-project/vllm-ascend/pull/27399) 已合并
  - 中文：[Doc] 更新 Qwen3.8 C8 configs and mark Qwen4 W4A8 权重 as experimental
  - 原文：[Doc] Update Qwen3.8 C8 configs and mark Qwen4 W4A8 weights as experimental
  - 说明：更新 docs/source/tutorials/models/Qwen3.8-Flash-Next.md and docs/source/tutorials/models/Qwen4-35B-A3B.md : 1. Qwen3.8-Flash-Next.md : - 移除 redundant W4A8 basic PD tabs on A3 and 950DT (Section 5.2) : 移除 A3 series (W4A8) and 950DT
- [PR #27474](https://github.com/vllm-project/vllm-ascend/pull/27474) 草稿
  - 中文：[Test] A5 KV-pool mooncake 夜间用例 (Qwen3.8, N5, N10, N14)
  - 原文：[Test] A5 KV-pool mooncake nightly cases (Qwen3.8, N5, N10, N14)
  - 说明：Bundle the A5 KV-pool 夜间用例 that currently pass on the CI runners, mooncake only : - Qwen3.8-27B W8A8-MXFP8 TP1 pool A/B ( test qwen38 27b w8a8 mxfp8 a5.py , from 24858, parametrized to mooncake only). Verified passing on 5 夜间
- [PR #27457](https://github.com/vllm-project/vllm-ascend/pull/27457) 进行中
  - 中文：解决 Qwen3.8 flash next PD分离部署后查询vllm 指标报错问题
  - 说明：解决 Qwen3.8 flash next PD分离部署后查询vllm 指标报错问题 - vLLM main:
- [PR #27433](https://github.com/vllm-project/vllm-ascend/pull/27433) 进行中
  - 中文：[BugFix][Mooncake] Select BLHNC for multi-head Qwen4 QSA KV transfers
  - 说明：Fixes 26738. With two local KV heads and no layout override, a Qwen3.8-Flash-Next 预填充 worker fails during Mooncake KV registration before any P/D transfer. Core expands HND to LBHNC . QSA offers BLNHC and BLHNC , so Core falls back to t
- [PR #27354](https://github.com/vllm-project/vllm-ascend/pull/27354) 已合并
  - 中文：[Doc] Move the Qwen3.8-27B PD recipes to MooncakeConnectorV2 and refresh the 950-series example
  - 说明：Three corrections to the Qwen3.8-27B tutorial, aligning the documented PD deployments with the validated configurations: - MooncakeConnectorV1 → MooncakeConnectorV2 in all six PD startup scripts (A3 5.2, A2 5.2.4, 950-series 5.3), the Secti
- [PR #27355](https://github.com/vllm-project/vllm-ascend/pull/27355) 已合并
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] Move the Qwen3.8-27B PD recipes to MooncakeConnectorV2 and refresh the 950-series example (from #27354)
  - 说明：Companion of 27354 on main . Original PR: 27354 Original author: @AJF-cmd --- Three corrections to the Qwen3.8-27B tutorial, aligning the documented PD deployments with the validated configurations: - MooncakeConnectorV1 → MooncakeConnector
- [PR #27380](https://github.com/vllm-project/vllm-ascend/pull/27380) 进行中
  - 中文：[Performance][Qwen3.8-Flash-Next] Shard long 预填充 queries across TP ranks for QSA index selection
  - 原文：[Performance][Qwen3.8-Flash-Next] Shard long prefill queries across TP ranks for QSA index selection
  - 说明：Qwen3.8-Flash-Next repeats QSA index selection on every tensor-parallel rank during pure 预填充. This patch adds an opt-in path that partitions eligible query rows across TP ranks for both LI-v2 and INT8 QLI-v2, then restores the original
- [PR #27217](https://github.com/vllm-project/vllm-ascend/pull/27217) 已合并
  - 中文：[Doc] 更新 Qwen4 and Qwen3.8 KV 缓存 池化 configs
  - 原文：[Doc] Update Qwen4 and Qwen3.8 KV cache pooling configs
  - 说明：更新 the documentation for Qwen4-35B-A3B and Qwen3.8-Flash-Next : 1. 移除 layerwise 共享-buffer and prefetch parameters from both Qwen4-35B-A3B.md and Qwen3.8-Flash-Next.md to work around a known 共享-buffer reuse issue : - 移除 l
- [PR #27344](https://github.com/vllm-project/vllm-ascend/pull/27344) 进行中
  - 中文：[BugFix][Attention] 修复 FA3 startup error 0x2a on Ascend A2 with TP > 1
  - 原文：[BugFix][Attention] Fix FA3 startup error 0x2a on Ascend A2 with TP > 1
  - 说明：Fixes 25395. On Ascend A2 (910B2) , a cold start with native FA3 and TP 1 can fail with ComputeFAMetadataV3 AICPU error 0x2a . One reproducer is Qwen3.8-27B W8A8 with DFlash2, TP=2 and FULL 解码 ONLY . Why it fails HCCL initializes the TP
- [PR #25783](https://github.com/vllm-project/vllm-ascend/pull/25783) 已关闭
  - 中文：[Doc] Qwen3.8 27b: 新增 Memcache configs for Atlas 800I A3
  - 原文：[Doc]Qwen3.8 27b: add Memcache configs for Atlas 800I A3
  - 说明：[] 增加Memcache 配置说明 no yes memcache 1P1D部署，时延降低最高46%。 <img width="2788" height="730" alt="image" src=" / --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change i

#### 2026-12-20

- [Issue #27316](https://github.com/vllm-project/vllm-ascend/issues/27316) 进行中
  - 中文：[Bug][0.35.0rc1] 解码-side KV 缓存 池化 is incompatible with disabled 前缀缓存 for Qwen4-35B-A3B and Qwen3.8-Flash-Next
  - 原文：[Bug][0.35.0rc1] Decode-side KV cache pooling is incompatible with disabled prefix caching for Qwen4-35B-A3B and Qwen3.8-Flash-Next
  - 说明：解码-side KV 缓存 池化 is incompatible with disabling 前缀缓存 ( no-前缀-缓存 ) for these two models in a 预填充/解码 disaggregated deployment. Reproduction 配置 1. Deploy either affected model with 预填充/deco

#### 2026-12-19

- [PR #27229](https://github.com/vllm-project/vllm-ascend/pull/27229) 进行中
  - 中文：[Doc] 新增 DFlash2 model pairs and auxiliary state selection to the feature guide
  - 原文：[Doc] Add DFlash2 model pairs and auxiliary state selection to the feature guide
  - 说明：新增 a table of supported DFlash2 target and draft pairs to the 投机解码 Guide. The table lists Qwen3.8-27B and Qwen4-35B-A3B and shows which pair requires aux hidden state . New pairs can be 新增 as rows. A short note shows how
- [PR #27203](https://github.com/vllm-project/vllm-ascend/pull/27203) 已合并
  - 中文：[Ops][Feature] 为 Qwen/Qwen3.8-27B 添加 Ascend 覆盖层
  - 原文：[Ops][Feature] Add Ascend overlay for Qwen/Qwen3.8-27B
  - 说明：新增 the Huawei Ascend hardware overlay for Qwen/Qwen3.8-27B under recipes/overlays/ , carrying the NPU-specific launch arguments, environment, image pin and strategy 支持 captured from a live vLLM-Ascend deployment. Does this PR introduc
- [PR #23997](https://github.com/vllm-project/vllm-ascend/pull/23997) 已合并
  - 中文：[Performance] 降低 Qwen HiSparse 解码开销
  - 原文：[Performance] Reduce Qwen HiSparse decode overhead
  - 说明：减少 BF16 HiSparse 解码 overhead for Qwen3.8-Flash-Next. Eager and graph 解码 share the residency resolver and FIA, including MTP verification. On A5 the resolver can translate fully resident selections directly on device. Mixed batch
- [PR #23998](https://github.com/vllm-project/vllm-ascend/pull/23998) 已合并
  - 中文：[Feature][HiSparse] 支持 Qwen3.8-Flash-Next 在 A5 (950DT) 上的 Mooncake 拉取和分层推送
  - 原文：[Feature][HiSparse] Support Mooncake Pull and layerwise Push for Qwen3.8-Flash-Next on A5 (950DT)
  - 说明：支持 Qwen3.8-Flash-Next with ordinary QSA 预填充 and HiSparse 解码 over Mooncake MemFabric on Ascend 950DT (A5). Pull reads K/V directly into the rank-local Host pool and reorders them by token. Layerwise Push writes token-major rows
- [PR #27125](https://github.com/vllm-project/vllm-ascend/pull/27125) 已合并
  - 中文：[Doc][方案] 在现有 Ascend 容器中启动 Qwen3.8-27B W8A8
  - 原文：[Doc][Recipe] Launch Qwen3.8-27B W8A8 inside an existing Ascend container
  - 说明：The A2 and A3 W8A8 recipe only offered docker run . Users already inside a provisioned vLLM Ascend container had to strip the Docker flags and convert each -e argument to a shell export. This change enables both launch paths for ascend w8a8
- [PR #27092](https://github.com/vllm-project/vllm-ascend/pull/27092) 已合并
  - 中文：docs：在Qwen3.8-27B教程中添加A2部署示例
  - 原文：docs: add A2 deployment examples to Qwen3.8-27B tutorial
  - 说明：新增 Atlas 800I A2 examples to the Qwen3.8-27B tutorial: - Section 5.1: 拆分 the merged A3/A2 tab into a dedicated A2 tab - Section 5.2.4: 新增 A2 PD disaggregation (1P1D, TP2+TP2) with validated launch scripts (HCCL BUFFSIZE=1024, VLLM ASCE
- [PR #27041](https://github.com/vllm-project/vllm-ascend/pull/27041) 已合并
  - 中文：[Cherry-pick][releases/v0.35.0rc][Doc] 为 A3 和 950DT 添加 Qwen3.8-Flash-Next W4A8C8 PD 配置（来自 #26333）
  - 原文：[Cherry-pick][releases/v0.35.0rc][Doc] Add Qwen3.8-Flash-Next W4A8C8 PD configuration for A3 and 950DT (from #26333)
  - 说明：Cherry-pick of 26333 onto releases/v0.35.0rc : Refresh the Qwen3.8-Flash-Next deployment tutorial based on vLLM Ascend v0.35.0rc1 across A2, A3, and 950DT products, and synchronize supported models.md ( PP and Memcache Backend Pool : Layerw
- [PR #26898](https://github.com/vllm-project/vllm-ascend/pull/26898) 已合并
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 迁移 Qwen3.8-27B C8 INT8 部署更新（来自 #26896）
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Migrate Qwen3.8-27B C8 INT8 deployment updates (from #26896)
  - 说明：Cherry-pick of PR 26896 onto releases/v0.34.0 . Original PR: 26896 Original author: @AJF-cmd --- Brings the Qwen3.8-27B C8 INT8 deployment tutorial 更新 from 26896 onto releases/v0.34.0 : - 补充文档 --kv-缓存-dtype int8 for the A2/A3 W8
- [PR #26896](https://github.com/vllm-project/vllm-ascend/pull/26896) 已合并
  - 中文：[Doc] 文档 C8 INT8 KV 缓存部署和 Qwen3.8-27B 教程命令的现代化
  - 原文：[Doc] Document C8 INT8 KV cache deployment and modernize the Qwen3.8-27B tutorial commands
  - 说明：Replaces 25952, which is blocked on the w8a8c8 权重 publication and now conflicts with main after 26516 landed. This PR migrates the C8 INT8 KV 缓存 tutorial work onto current main and reflects the FlashInfer bootstrap 修复 ( 26695): star

#### 2026-12-18

- [PR #27035](https://github.com/vllm-project/vllm-ascend/pull/27035) 已合并
  - 中文：[Doc][方案] 使用 W4A8C8 1P1D 预设刷新 Qwen3.8-Flash-Next 覆盖，并禁用默认静态内核
  - 原文：[Doc][Recipe] Refresh Qwen3.8-Flash-Next overlay with W4A8C8 1P1D presets and disable default static kernel
  - 说明：Refresh recipes/overlays/Qwen/Qwen3.8-Flash-Next.yaml to 对齐 with the 更新 Qwen3.8-Flash-Next deployment tutorial ( 26333) and Qwen4-35B-A3B.yaml ( 26973): - 新增 W4A8C8 default 检查点 and single-host 1P1D pd cluster presets : - At
- [PR #27094](https://github.com/vllm-project/vllm-ascend/pull/27094) 进行中
  - 中文：[Feature][A5] Extend TileLang GDN RecoverSSM 支持 to Qwen3.8-27B
  - 原文：[Feature][A5] Extend TileLang GDN RecoverSSM support to Qwen3.8-27B
  - 说明：Qwen3.8-27B uses the 共享 V2 Mamba hybrid model state. After 25160 and 25161, the TileLang GDN selector and the call that registers 内核 after 缓存 binding were specific to Qwen4. Changing only the selector leaves the 27B worker witho
- [PR #27091](https://github.com/vllm-project/vllm-ascend/pull/27091) 进行中
  - 中文：docs：在Qwen3.8-27B教程中添加A2部署示例
  - 原文：docs: add A2 deployment examples to Qwen3.8-27B tutorial
  - 说明：新增 Atlas 800I A2 examples to the Qwen3.8-27B tutorial: - Section 5.1: 拆分 the merged A3/A2 tab into a dedicated A2 tab - Section 5.2.4: 新增 A2 PD disaggregation (1P1D, TP2+TP2) with validated launch scripts (HCCL BUFFSIZE=1024, VLLM ASCE
- [PR #26333](https://github.com/vllm-project/vllm-ascend/pull/26333) 已合并
  - 中文：[Doc] 为 A3 和 950DT 添加 Qwen3.8-Flash-Next W4A8C8 PD 配置
  - 原文：[Doc] Add Qwen3.8-Flash-Next W4A8C8 PD configuration for A3 and 950DT
  - 说明：Refresh the Qwen3.8-Flash-Next deployment tutorial based on vLLM Ascend v0.35.0rc1 across A2, A3, and 950DT products, and synchronize supported models.md ( PP and Memcache Backend Pool : Layerwise / SSD ): - Chapter 1 & 支持 Matrix : 新增
- [PR #26914](https://github.com/vllm-project/vllm-ascend/pull/26914) 已合并
  - 中文：[Doc][配方] 将 Qwen3.8-27B 配方叠加层与 C8 INT8 教程更新同步
  - 原文：[Doc][Recipe] Sync the Qwen3.8-27B recipe overlay with the C8 INT8 tutorial update
  - 说明：Sync the Qwen3.8-27B overlay with the reworked tutorial ( 26896), following recipes/README.md and the overlay template. Overlay changes to recipes/overlays/Qwen/Qwen3.8-27B.yaml : - C8 INT8 variant (A2/A3): use the mtp 投机-解码
- [PR #26380](https://github.com/vllm-project/vllm-ascend/pull/26380) 已合并
  - 中文：[BugFix][CI][v0.34.0] 回溯移植 Qwen3.8-Flash-Next TP2 解包 IPC 覆盖范围（#21697）
  - 原文：[BugFix][CI][v0.34.0] Backport Qwen3.8-Flash-Next TP2 unpacked IPC coverage (#21697)
  - 说明：Backport 21697 ( e99fa79ab ) to releases/v0.34.0 to 修复 Qwen3.8-Flash-Next ( Qwen4Exp ) online 权重 reload and level-2 sleep issues and 新增 TP2 unpacked IPC 权重-transfer E2E coverage on vllm==0.34.0 : - 新增 TP2 unpacked IPC 权重-tran
- [PR #26956](https://github.com/vllm-project/vllm-ascend/pull/26956) 草稿
  - 中文：[Feature][Qwen3.8-Flash] 支持 batch invariance across QSA 预填充, GBSA and HC
  - 原文：[Feature][Qwen3.8-Flash] Support batch invariance across QSA prefill, GBSA and HC
  - 说明：The same Qwen3.8-Flash request can select different KV groups during 预填充, use different GBSA reduction boundaries or physical KV pages, and produce different HyperConnection outputs when its batch companions change. This draft brings 21
- [PR #26904](https://github.com/vllm-project/vllm-ascend/pull/26904) 进行中
  - 中文：[Doc][配方] 说明Qwen3.8-Flash-Next页面的Ascend范围
  - 原文：[Doc][Recipe] State the Ascend scope of the Qwen3.8-Flash-Next page
  - 说明：Fixes 26855. The 共享 recipe builder lists controls and 检查点 beyond the deployments described in the Ascend guide. This change explains how to reproduce the documented presets without changing the builder or any launch arguments. T

#### 2026-12-17

- [Issue #26855](https://github.com/vllm-project/vllm-ascend/issues/26855) 进行中
  - 中文：[Bug][配方] Qwen3.8-Flash-Next Ascend 配方界面问题：无效 Variant、PD 分离仅有 Mooncake 路线的文档、多项可选配置未置灰
  - 原文：[Bug][Recipe] Qwen3.8-Flash-Next Ascend recipe 界面问题：无效 Variant、PD 分离仅文档化 Mooncake 路线、多项可选配置未置灰
  - 说明：问题概述 在 vLLM Recipe 页面（Ascend 硬件）上检视 Qwen3.8-Flash-Next recipe（ recipes/overlays/Qwen/Qwen3.8-Flash-Next.yaml ），发现以下 3 个问题。截图均来自 Recipe 界面。 1. 显示了不支持的 Variant 显示了不支持的 Variant。 2. KV 缓存 PD 分离部署文档只有 MooncakeConnectorV2 + Ascend proxy 路线，无 N
- [Issue #26854](https://github.com/vllm-project/vllm-ascend/issues/26854) 进行中
  - 中文：[Bug][配方] Qwen3.8-27B Ascend 配方界面问题：无效的 Variant、Preset 数量与内容重复、缺少默认投机解码选项
  - 原文：[Bug][Recipe] Qwen3.8-27B Ascend recipe 界面问题：无效 Variant、Preset 数量与内容重复、缺少默认投机解码选项
  - 说明：问题概述 在 vLLM Recipe 页面（Ascend 硬件）上检视 Qwen3.8-27B recipe（ recipes/overlays/Qwen/Qwen3.8-27B.yaml ），发现以下 4 个问题。截图均来自 Recipe 界面。 1. 显示了不支持的 Variant 显示了不支持的 Variant。 2. 3 presets，实际可选择 5 presets 3 presets，实际可选择 5 presets： 1) BF16 - A2 Python fro
- [PR #26789](https://github.com/vllm-project/vllm-ascend/pull/26789) 草稿
  - 中文：[Test] A5 Qwen3.8-27B W8A8-MXFP8 KV-pool 夜间用例 (调试)
  - 原文：[Test] A5 Qwen3.8-27B W8A8-MXFP8 KV-pool nightly case (debug)
  - 说明：Draft for 夜间 debugging: singles out tests/SIT/cases/features/kv pool/test qwen38 27b w8a8 mxfp8 a5.py from 24858 so this A5 KV-pool case can be exercised and debugged via 夜间 CI in isolation. Includes only what this case needs: - t
- [PR #23417](https://github.com/vllm-project/vllm-ascend/pull/23417) 已合并
  - 中文：[Doc][Recipe] Note the C8 block-size rule and reasoning parser for Qwen3.8-27B
  - 说明：Reworked on top of the current main overlay: the 0.34-aligned Qwen3.8-27B recipe with the 950DT W8A8C8 MXFP8 lanes has already landed on main, so the original diff (the standalone 950DT lane) is superseded, and this PR now only carries the
- [PR #26721](https://github.com/vllm-project/vllm-ascend/pull/26721) 进行中
  - 中文：[CI] 新增 夜间 Qwen3.8_27B_w8a8
  - 原文：[CI] add nightly Qwen3.8_27B_w8a8
  - 说明：[] This PR Qwen3.8-27B perf cases on A3, we need test them daily. NO by the running the test --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves bou
- [PR #26516](https://github.com/vllm-project/vllm-ascend/pull/26516) 已合并
  - 中文：[Doc] 修复 JSON braces and context-length units, 补充文档 section 5.3 parameters in Qwen tutorials
  - 原文：[Doc] Fix JSON braces and context-length units, document section 5.3 parameters in Qwen tutorials
  - 说明：Three documentation fixes for the Qwen hybrid-注意力 tutorials: 1. 修复 invalid JSON in the 优化 table ( Qwen3.8-27B.md ): the "优化 启用 by Default" table showed --compilation-配置 and --additional-配置 values wi

#### 2026-12-16

- [PR #26548](https://github.com/vllm-project/vllm-ascend/pull/26548) 进行中
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 对齐 Qwen3.8-Flash-Next 950DT long-context PD with TP2 DP2 (from #26485)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Align Qwen3.8-Flash-Next 950DT long-context PD with TP2 DP2 (from #26485)
  - 说明：Backport the three documentation commits from 26485 to releases/v0.34.0. 对齐 Qwen3.8-Flash-Next 950DT long-context 预填充 and 解码 with the basic TP2 × DP2 (EP4) setup, including Mooncake and the proxy. Preserve the release branch's --
- [Issue #26514](https://github.com/vllm-project/vllm-ascend/issues/26514) 进行中
  - 中文：[Bug] Qwen3.8-27B + DFlash2 fails with ComputeFAMetadataV3 0x2a / ERR02005 when FA3 is selected on Ascend 910B3 (A2) TP=2
  - 原文：[Bug]: Qwen3.8-27B + DFlash2 fails with ComputeFAMetadataV3 0x2a / ERR02005 when FA3 is selected on Ascend 910B3 (A2) TP=2
- [PR #26505](https://github.com/vllm-project/vllm-ascend/pull/26505) 进行中
  - 中文：[BugFix] 禁用 Qwen FA3 selection on Ascend A2
  - 原文：[BugFix] Disable Qwen FA3 selection on Ascend A2
  - 说明：Fixes 26514 On Ascend 910B3 (A2) with TP=2, Qwen3.8-27B + DFlash2 ( K=7 ) fails on the first real request when vllm-ascend selects FA3 ( flash attn npu 3 ): This triggers a stream abort and cascades into ProcessGroupHCCL.cpp:2104 / ERR02005
- [PR #26485](https://github.com/vllm-project/vllm-ascend/pull/26485) 进行中
  - 中文：[Doc] 对齐 Qwen3.8-Flash-Next 950DT long-context PD with TP2 DP2
  - 原文：[Doc] Align Qwen3.8-Flash-Next 950DT long-context PD with TP2 DP2
  - 说明：The Qwen3.8-Flash-Next 950DT long-context example used TP4 with DP1, which was reported to cause deployment problems. Use the merged Section 5.2 W4A8-MXFP 配置 for both roles (TP2 × DP2, EP4). 对齐 Mooncake, Engram, the 服务 en
- [PR #26481](https://github.com/vllm-project/vllm-ascend/pull/26481) 进行中
  - 中文：[Doc] 补充文档 MemCache KV 缓存 池化 for Qwen3.8-27B
  - 原文：[Doc] Document MemCache KV cache pooling for Qwen3.8-27B
  - 说明：The Qwen3.8-27B tutorial documents 预填充-解码 disaggregation (sections 5.2 and 5.3) but has no section on the MemCache KV 缓存 pool, which the issue asks for. This is a documentation gap, not a one-off omission. Searching the model tut
- [PR #26460](https://github.com/vllm-project/vllm-ascend/pull/26460) 进行中
  - 中文：[Performance][Qwen4][Qwen3.8] Accelerate GDN 预填充 with 融合 内核 and internal 前缀-缓存 检查点
  - 原文：[Performance][Qwen4][Qwen3.8] Accelerate GDN prefill with fused kernels and internal prefix-cache checkpoints
  - 说明：Use 融合 GDN 预填充 on supported devices and resume each suffix at the 精度 used for 前缀-缓存 hits. Keep the existing Triton fallback when 融合 预填充 is unavailable. Enabling internal 检查点 previously prevented GDN prefi
- [PR #25161](https://github.com/vllm-project/vllm-ascend/pull/25161) 已合并
  - 中文：[Feature][Qwen4Exp] 新增 RecoverSSM TileLang binding and startup warmup
  - 原文：[Feature][Qwen4Exp] Add RecoverSSM TileLang binding and startup warmup
  - 说明：启用 GDN state recovery during MTP 解码 for Qwen4Exp and Qwen4Moe on Ascend 950DT. Depends on 25160. 合并 the operator package first. - Model state retains the upstream recovery lifecycle. Once KV initialization has established the a
- [PR #23497](https://github.com/vllm-project/vllm-ascend/pull/23497) 已关闭
  - 中文：[BugFix][Performance] 支持 Qwen3.8 C8 P/D transfer and 优化 A3 C8 schedules
  - 原文：[BugFix][Performance] Support Qwen3.8 C8 P/D transfer and optimize A3 C8 schedules
  - 说明：Summary Self-contained end-to-end 支持 and performance 优化 for Qwen3.8-Flash-Next INT8 C8 KV 缓存 ( QK INT8 DYNAMIC V INT8 PER CHANNEL ) on Ascend A3 (P/D Disaggregation + MTP) — rebased on latest main ( 0a4b531a4 ) with zero c
- [PR #25593](https://github.com/vllm-project/vllm-ascend/pull/25593) 已合并
  - 中文：[Feature][Qwen4Exp] 支持 MXFP4 QSA KV 缓存 on Ascend 950
  - 原文：[Feature][Qwen4Exp] Support MXFP4 QSA KV cache on Ascend 950
  - 说明：Adds MXFP4 (C4) QSA 缓存 for Qwen3.8-Flash-Next on Ascend 950 to fit more long-context requests in the KV 缓存. It packs K/V and index keys with their scales and applies the 检查点's OSCAR rotations. C4 follows the C8 路由 rule.

#### 2026-12-15

- [PR #24687](https://github.com/vllm-project/vllm-ascend/pull/24687) 已合并
  - 中文：[Feature] 支持 Qwen3.8-Flash-Next QSA 的 PCP 轴 DCP
  - 原文：[Feature] Support PCP-axis DCP for Qwen3.8-Flash-Next QSA
  - 说明：Qwen3.8-Flash-Next 预填充 workers can shard the unquantized QSA KV 缓存 across PCP ranks. Set DCP = PCP 1 on a 预填充 producer with P-to-D KV transfer and layerwise 池化. Ranks gather compressed keys for global top-k selection and mai
- [PR #25316](https://github.com/vllm-project/vllm-ascend/pull/25316) 已合并
  - 中文：[Feature][KV Pool] 支持 Qwen3.8-flash-next PP x layerwise 池化 for Mooncake
  - 原文：[Feature][KV Pool] Support Qwen3.8-flash-next PP x layerwise pooling for Mooncake
  - 说明：Mooncake layerwise 池化 with pipeline parallelism currently assumes every PP stage owns at least one layer of every KV 缓存 group. Models with a global-only layer, such as Qwen3.8-Flash-Next PLE state, project that group to an empty lay
- [PR #26233](https://github.com/vllm-project/vllm-ascend/pull/26233) 已关闭
  - 中文：[Doc] Clarify PD deployment scope for Qwen3.8-2.4T-A95B
  - 说明：The introduction promises a 预填充/解码 disaggregation example, but Section 5.2 contains no launch commands. 移除 the promise and clarify that Section 6 verifies the multi-node deployment in Section 5.1. All image tags and deployment c
- [PR #26195](https://github.com/vllm-project/vllm-ascend/pull/26195) 草稿
  - 中文：[Test][RLHF] Cover Qwen3.8 and GLM-5.3 Flash MXFP8 direct reload over NPU IPC
  - 说明：Adds unpacked direct reload coverage for two Flash models on Ascend 950 using NPU IPC. Each case checks the FP8 projection names and E8M0 scale layout, then compares generated text and per-token log probabilities with a cold load after each
- [PR #26179](https://github.com/vllm-project/vllm-ascend/pull/26179) 进行中
  - 中文：[Feature][Attention] 启用 FA3 for standalone Qwen3.8-27B on A2 and A3
  - 原文：[Feature][Attention] Enable FA3 for standalone Qwen3.8-27B on A2 and A3
  - 说明：Selecting DFlash2 can 切换 the target's full-注意力 backend from FIA to FA3. That changes the numerical path for the target itself and can change the top-ranked token even at temperature zero. Select FA3 for eligible standalone Qwen3 5
- [Issue #21286](https://github.com/vllm-project/vllm-ascend/issues/21286) 已关闭
  - 中文：enable_super_kernel + enable_static_kernel crashes at startup with AI Core Error 271 (mxfp8 KV + MTP)
  - 说明：Environment - Hardware: Ascend 950DT (aarch64), 7 NPUs, DP=7 TP=1 - Image: ascend/vllm-ascend:v0.30.0-a5 (CANN 9.2.1, torch npu 2.10.0.post7) - Model: Qwen3.8-27B-w8a8c8-mxfp8, --kv-缓存-dtype mxfp8 - MTP 投机解码: {"method": "

#### 2026-12-14

- [PR #24580](https://github.com/vllm-project/vllm-ascend/pull/24580) 已关闭
  - 中文：[BugFix][KVTransfer] 支持 integer-multiple 内核 block sizes in MooncakeConnectorV2
  - 原文：[BugFix][KVTransfer] Support integer-multiple kernel block sizes in MooncakeConnectorV2
  - 说明：Follow-up 修复 for 23022. In 23022, Qwen3.8-Flash-Next (qwen4 exp) 切换 AscendQSACompressedKeyCache / AscendPCPQSACompressedKeyCache to a 512-token 内核 block (128 compressed keys/page) when 缓存 配置.block size % 512 == 0, and fall
- [PR #26020](https://github.com/vllm-project/vllm-ascend/pull/26020) 已合并
  - 中文：[Doc][Qwen] Clarify PLE 共享-显存 topology on v0.34.0
  - 原文：[Doc][Qwen] Clarify PLE shared-memory topology on v0.34.0
  - 说明：Clarify the 共享-显存 topology in the Qwen3.8-Flash-Next guide on the releases/v0.34.0 branch: - dp 共享 显存=true requires data parallel size 1 or 预填充 上下文并行 size 1 . - Within these valid DP/PCP topologies, ranks with
- [PR #22266](https://github.com/vllm-project/vllm-ascend/pull/22266) 已合并
  - 中文：[Doc][Qwen] Clarify PLE host 卸载 setup
  - 原文：[Doc][Qwen] Clarify PLE host offload setup
  - 说明：补充文档 the Qwen3.8-Flash-Next PLE host 卸载 backend merged in 21751. Explain its BF16, Model Runner V2, ETP and 共享-显存 requirements, and give users a way to recover from the startup error in older images. 移除 six VLLM ASCEND

### Qwen3.5

#### 2026-12-30

- [PR #29510](https://github.com/vllm-project/vllm-ascend/pull/29510) 进行中
  - 中文：[BugFix][Spec Decode] Fail fast when Qwen3.5 SFT 检查点 lacks MTP 权重
  - 原文：[BugFix][Spec Decode] Fail fast when Qwen3.5 SFT checkpoint lacks MTP weights
  - 说明：SFT-exported local Qwen3.5 检查点 often save only the language-model backbone while retaining MTP keys in 配置.json . When Qwen3.5 MTP 投机解码 is 启用 on such a 检查点, upstream vLLM v0.36.0 crashes late inside de
- [PR #28786](https://github.com/vllm-project/vllm-ascend/pull/28786) 已合并
  - 中文：[Doc][Recipe] Standardize Qwen3.5, Qwen3.8 and Qwen4 overlay labels, descriptions and runbooks
  - 说明：Consolidates 28795 into this PR on main at 2793153. - Qwen3.5-27B: standardize the W8A8 variant labels to W8A8 (Ascend) and replace the long variant descriptions with short descriptions linking the ModelScope W8A8 MTP 检查点. - Qwen3.5-
- [PR #29422](https://github.com/vllm-project/vllm-ascend/pull/29422) 已合并
  - 中文：[Doc] 修复 untranslated zh-CN content in Qwen3.5/Qwen3.6 model tutorials
  - 原文：[Doc] Fix untranslated zh-CN content in Qwen3.5/Qwen3.6 model tutorials
  - 说明：Qwen3.5-27B-Qwen3.6-27B: fill the empty msgstr of the Atlas 800I A3/A2 parameter list and sync the 950DT entry with the current source (KV 缓存 - KV 缓存, whitelists - allowlists), so both tabs of section 5.1 render in Chinese again. -
- [PR #28468](https://github.com/vllm-project/vllm-ascend/pull/28468) 已合并
  - 中文：[Doc] 补充文档 draft_temperature_scale for 投机解码
  - 原文：[Doc] Document draft_temperature_scale for speculative decoding
  - 说明：Show how draft temperature scale affects draft tokens while leaving target sampling unchanged. Both examples use the built-in MTP 权重 in Qwen/Qwen3.5-4B . Related to 26248 and 19120 (item 61). Does this PR introduce any user-facing chan

#### 2026-12-29

- [PR #29282](https://github.com/vllm-project/vllm-ascend/pull/29282) 草稿
  - 中文：[Performance][Qwen3.5] 启用 NZ for untied dense LM heads on A3 and A5
  - 原文：[Performance][Qwen3.5] Enable NZ for untied dense LM heads on A3 and A5
  - 说明：Purpose. In a Qwen3.8-27B TP2 解码 trace on A3 with three MTP tokens, all 24 target and 72 draft vocabulary projections per rank used BF16 权重 in ND format. The plain embedding method used by the LM head bypasses Ascend's linear weigh
- [PR #27476](https://github.com/vllm-project/vllm-ascend/pull/27476) 已合并
  - 中文：[Performance][Attention] 支持 device-side FA3 scheduling for DFlash
  - 原文：[Performance][Attention] Support device-side FA3 scheduling for DFlash
  - 说明：Purpose. 启用 DFlash to reuse FA3's device-side scheduling during full-graph 解码 on Ascend A3. When all draft 注意力 groups 支持 in-place 更新, the 解码 graph can refresh the 调度器 元数据 without rebuilding it on the h
- [PR #23866](https://github.com/vllm-project/vllm-ascend/pull/23866) 已关闭
  - 中文：[BugFix][Model] 对齐 Qwen3.5-VL NPU image normalization with Hugging Face
  - 原文：[BugFix][Model] Align Qwen3.5-VL NPU image normalization with Hugging Face
  - 说明：21797 reports a train–inference logprob 回退 with Qwen3.5-VL NPU image preprocessing in verl GRPO. On vLLM-Ascend v0.30.0, the reported step-1 MAE was 0.0479 with NPU preprocessing and 0.0143 with CPU preprocessing (3.35×). This PR ad
- [PR #29245](https://github.com/vllm-project/vllm-ascend/pull/29245) 草稿
  - 中文：[Performance][KV Cache] 新增 opt-in DFlash single-pool compaction and full-block 前缀 matching
  - 原文：[Performance][KV Cache] Add opt-in DFlash single-pool compaction and full-block prefix matching
  - 说明：Extract the single-pool experiment from 28878. This is an alternative to the separate physical pools in 29010. - On eligible Qwen3.5 MXFP8 consumers, VLLM ASCEND DFLASH GROUP WIDTH=1 enables narrow groups with a 共享 physical page pitch,
- [PR #29242](https://github.com/vllm-project/vllm-ascend/pull/29242) 进行中
  - 中文：[Refactor][Qwen3.5] Register Ascend models and Qwen GDN instead of patching workers
  - 说明：Purpose Importing the Qwen3.5 worker patch replaces methods on 共享 vLLM classes. That makes behavior depend on import order and hides upstream changes to 注意力 and 投机解码. This refactor keeps the Ascend implementation l
- [PR #29205](https://github.com/vllm-project/vllm-ascend/pull/29205) 进行中
  - 中文：[Performance][Qwen3.5-VL] Coalesce non-adjacent same-shape resize runs
  - 说明：Fixes 29204 What Extend resize images in vllm ascend/models/qwen3 5 vl.py to coalesce non-adjacent resize runs of the same (H, W, rh, rw) into a single F.interpolate call, under a copy budget ( <= 64 MiB and copy bytes <= 4 out bytes ). Con
- [Issue #29204](https://github.com/vllm-project/vllm-ascend/issues/29204) 进行中
  - 中文：[Performance][Qwen3.5-VL] Coalesce non-adjacent same-shape resize runs
  - 说明：Problem AscendVLPreprocessMixin. resize images in vllm ascend/models/qwen3 5 vl.py coalesces consecutive images with the same (H, W, rh, rw) into one F.interpolate call via zero-copy views of the flat payload. In real multi-image requests,
- [PR #29201](https://github.com/vllm-project/vllm-ascend/pull/29201) 进行中
  - 中文：[Performance][Qwen3.5-VL] Preallocate patchify output buffer
  - 说明：Fixes 29199 Optimizes patchify images (introduced as a separate helper by the companion resize PR) to allocate the final (total patches, C tps ps ps) output buffer once and write each image's patches directly into its slice via an as stride
- [PR #29200](https://github.com/vllm-project/vllm-ascend/pull/29200) 进行中
  - 中文：[Performance][Qwen3.5-VL] Batch device-side resize by source/target size
  - 说明：Fixes 29198 Splits resize and patchify into two independent helpers, resize images and patchify images (with resize and patchify kept as a thin wrapper so all existing callers and unit tests are unchanged), and batches device-side bicubic r
- [Issue #29199](https://github.com/vllm-project/vllm-ascend/issues/29199) 进行中
  - 中文：[Performance][Qwen3.5-VL] Preallocate patchify output buffer to 移除 intermediate 拷贝
  - 原文：[Performance][Qwen3.5-VL] Preallocate patchify output buffer to remove intermediate copies
  - 说明：Problem In AscendVLPreprocessMixin. resize and patchify ( vllm ascend/models/qwen3 5 vl.py ), the patchify step builds each image's patches with permute(...).unsqueeze(5).expand(...).reshape(gh gw, C tps ps ps) and then concatenates all per
- [Issue #29198](https://github.com/vllm-project/vllm-ascend/issues/29198) 进行中
  - 中文：[Performance][Qwen3.5-VL] Batch device-side bicubic resize for same-shape images
  - 说明：Problem With mm device do normalize=True , AscendVLPreprocessMixin. resize and patchify ( vllm ascend/models/qwen3 5 vl.py ) loops over images one at a time and calls F.interpolate with batch size 1 for every image, even when multiple image
- [PR #29193](https://github.com/vllm-project/vllm-ascend/pull/29193) 进行中
  - 中文：[Performance][Qwen3.5] 融合 non-packed GDN qkvz/ba input projections into one GEMM
  - 原文：[Performance][Qwen3.5] Fuse non-packed GDN qkvz/ba input projections into one GEMM
  - 说明：[Performance][Qwen3.5] 融合 non-packed GDN qkvz/ba input projections into one GEMM Fixes 29192 Qwen3.5-2B (and other non-packed Qwen3.5 dense 检查点) runs two BF16 GEMMs on the same hidden states in every GDN layer: in proj qkvz (8192
- [Issue #29192](https://github.com/vllm-project/vllm-ascend/issues/29192) 进行中
  - 中文：[Performance][Qwen3.5-2B] 融合 non-packed GDN in_proj_qkvz (8192) and in_proj_ba (32) into one 8224 GEMM
  - 原文：[Performance][Qwen3.5-2B] Fuse non-packed GDN in_proj_qkvz (8192) and in_proj_ba (32) into one 8224 GEMM
  - 说明：[Performance][Qwen3.5-2B] 融合 non-packed GDN in proj qkvz (8192) and in proj ba (32) into one 8224 GEMM Problem On Ascend, Qwen3.5-2B dense runs the non-交错, non-packed GDN path in vllm ascend/注意力/gdn.py ( AscendGatedDeltaNet
- [Issue #27881](https://github.com/vllm-project/vllm-ascend/issues/27881) 已关闭
  - 中文：[Bug] Ascend A2 W4A8-MTP PD separation recipe for Qwen3.5-397B-A17B has extra VLLM_SSM_CONV_STATE_LAYOUT and --data-parallel-rank in docker run scripts
  - 原文：[Bug]: Ascend A2 W4A8-MTP PD separation recipe for Qwen3.5-397B-A17B has extra VLLM_SSM_CONV_STATE_LAYOUT and --data-parallel-rank in docker run scripts
- [PR #28485](https://github.com/vllm-project/vllm-ascend/pull/28485) 已合并
  - 中文：[Doc][Recipe] 更新 Qwen3.5-397B-A17B overlay and tutorial for A2 W4A8C8 PD
  - 原文：[Doc][Recipe] Update Qwen3.5-397B-A17B overlay and tutorial for A2 W4A8C8 PD
  - 说明：对齐 the Qwen/Qwen3.5-397B-A17B overlay and tutorial with the intended A2 W4A8C8 PD 配置: - Keep 前缀缓存 启用 on the ascend a2 w4a8c8 pd 解码 role (drop --no-启用-前缀-缓存 ); the rendered 解码 command carries
- [PR #26894](https://github.com/vllm-project/vllm-ascend/pull/26894) 已合并
  - 中文：[BugFix][GDN] 避免使用仅限 BF16 的循环运算进行 FP16 解码
  - 原文：[BugFix][GDN] Avoid the BF16-only recurrent op for FP16 decode
  - 说明：vLLM 68620 lets a BF16 DFlash draft keep its own dtype beside an FP16 target. On Qwen3.5-9B the target still fails in GDN 解码 on A3. Disabling 融合 preprocessing leaves a call to aclnnRecurrentGatedDeltaRuleV2 , which rejects FP16 query

#### 2026-12-28

- [Issue #27912](https://github.com/vllm-project/vllm-ascend/issues/27912) 已关闭
  - 中文：[Doc] Feedback for `/en/v0.34.0rc/tutorials/models/Qwen3.5-397B-A17B.html`. 5.6 预填充-解码 Disaggregation (A2) has wrong 前缀-缓存 flag and unnecessary FLASHINFER_NPU_JIT_DISABLE / ASCEND_CUSTOM_OPP_PATH settings
  - 原文：[Doc]: Feedback for `/en/v0.34.0rc/tutorials/models/Qwen3.5-397B-A17B.html`. 5.6 Prefill-Decode Disaggregation (A2) has wrong prefix-caching flag and unnecessary FLASHINFER_NPU_JIT_DISABLE / ASCEND_CUSTOM_OPP_PATH settings
  - 说明：📚 The doc issue Page: Source: docs/source/tutorials/models/Qwen3.5-397B-A17B.md , section 5.6 预填充-解码 Disaggregation (A2) Section 5.6 has two problems: 1. 解码 node sets the wrong 前缀-缓存 flag. In 5.6.2 解码 Node ( run d.
- [PR #29025](https://github.com/vllm-project/vllm-ascend/pull/29025) 已合并
  - 中文：[Doc][Qwen3.5] 修复 Qwen3.5-397B-A17B A2 PD guide 前缀-缓存 flag and obsolete env vars
  - 原文：[Doc][Qwen3.5] Fix Qwen3.5-397B-A17B A2 PD guide prefix-caching flag and obsolete env vars
  - 说明：Fixes 27912. 更新 Section 5.6 (预填充-解码 Disaggregation on A2) of docs/source/tutorials/models/Qwen3.5-397B-A17B.md : - 切换 解码 node ( run d.sh ) from --no-启用-前缀-缓存 to --启用-前缀-缓存 and 对齐 the corresp
- [PR #29024](https://github.com/vllm-project/vllm-ascend/pull/29024) 已合并
  - 中文：[Doc][v0.34.0] Backport #28856: 修复 Qwen3.5-397B-A17B A2 PD guide 前缀-缓存 flag and obsolete env vars
  - 原文：[Doc][v0.34.0] Backport #28856: Fix Qwen3.5-397B-A17B A2 PD guide prefix-caching flag and obsolete env vars
  - 说明：Backports 28856 to releases/v0.34.0 so the published v0.34.0 documentation matches main. Fixes the Section 5.6 (预填充-解码 Disaggregation on A2) recipe of docs/source/tutorials/models/Qwen3.5-397B-A17B.md reported in 27912 - the issue w
- [PR #18621](https://github.com/vllm-project/vllm-ascend/pull/18621) 已关闭
  - 中文：[BugFix] [KV Cache]恢复连续混合注意力+曼巴KV缓存布局
  - 原文：[BugFix][KV Cache] Restore contiguous hybrid Attention+Mamba KV cache layout
  - 说明：恢复 the contiguous per-layer K/V allocation for the ordinary 注意力 layers of hybrid 注意力+Mamba models (e.g. Qwen3.5 / Qwen3.8, qwen3 5 GDN) in MRv1, undoing the generic non-contiguous block-major layout introduced by 14340 for
- [PR #28544](https://github.com/vllm-project/vllm-ascend/pull/28544) 已合并
  - 中文：[Doc][Recipe] Omit inherited DeepGEMM and SSM layout overrides for Qwen3.5-397B-A17B on A2, A3 and A5
  - 说明：The base Qwen3.5-397B-A17B recipe sets two DeepGEMM variables globally and a convolution state layout for both PD roles. Some Ascend variants and presets already 移除 a subset. Apply a 共享 移除 env list to ascend 910b , ascend 910c a
- [Issue #28895](https://github.com/vllm-project/vllm-ascend/issues/28895) 进行中
  - 中文：[Bug][Upstream] KV 缓存 tuple breaks simple CPU 卸载 register_kv_caches case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py
  - 原文：[Bug][Upstream]: KV cache tuple breaks simple CPU offload register_kv_caches case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py

#### 2026-12-27

- [PR #28856](https://github.com/vllm-project/vllm-ascend/pull/28856) 进行中
  - 中文：[Doc] 修复 Qwen3.5-397B-A17B A2 PD guide 前缀-缓存 flag and obsolete env vars
  - 原文：[Doc] Fix Qwen3.5-397B-A17B A2 PD guide prefix-caching flag and obsolete env vars
  - 说明：Fixes 27912. 更新 Section 5.6 (预填充-解码 Disaggregation on A2) of docs/source/tutorials/models/Qwen3.5-397B-A17B.md : - 切换 解码 node ( run d.sh ) from --no-启用-前缀-缓存 to --启用-前缀-缓存 and 对齐 the corresp
- [Issue #28825](https://github.com/vllm-project/vllm-ascend/issues/28825) 进行中
  - 中文：Performance issue: 预填充 latency degrades in CPU-quota-limited containers due to unbounded OMP_NUM_THREADS
  - 原文：Performance issue: Prefill latency degrades in CPU-quota-limited containers due to unbounded OMP_NUM_THREADS
  - 说明：When running vllm-ascend (e.g. Qwen3.5-2B on NPU) inside a container whose CPU is limited by a CFS quota rather than a cpuset ( docker run --cpus=16 , or a Kubernetes CPU limit), PyTorch/OpenMP still sees all host CPU cores and creates one
- [PR #28818](https://github.com/vllm-project/vllm-ascend/pull/28818) 草稿
  - 中文：[Performance][Qwen3.5] 融合 full 注意力 output gating and per-token INT8 量化
  - 原文：[Performance][Qwen3.5] Fuse full attention output gating and per-token INT8 quantization
  - 说明：Qwen3.5 full 注意力 writes two BF16 intermediates between 注意力 and the dynamic W8A8 output projection. At 12,800 tokens and a local width of 4,096, each intermediate is 100 MiB. Fusing the gate and 量化 avoids writing and re
- [PR #28802](https://github.com/vllm-project/vllm-ascend/pull/28802) 进行中
  - 中文：[Refactor][Worker] 移除 obsolete Qwen3.5 MTP forward backport and dead GDN helper
  - 原文：[Refactor][Worker] Remove obsolete Qwen3.5 MTP forward backport and dead GDN helper
  - 说明：Purpose : 移除 the obsolete Qwen3 5MultiTokenPredictor.forward backport and a shadowed dead gdn init with packed 权重 definition in vllm ascend/patch/worker/patch qwen3 5.py . - Upstream vllm/model executor/models/qwen3 5 mtp.py in bo
- [PR #25878](https://github.com/vllm-project/vllm-ascend/pull/25878) 已合并
  - 中文：[Performance][Qwen3.5] 融合 MRoPE lookup and RMSNorm 权重 offsets into Triton QKV 拆分
  - 原文：[Performance][Qwen3.5] Fuse MRoPE lookup and RMSNorm weight offsets into Triton QKV split
  - 说明：For Qwen3.5 target 注意力, pass the rotary 缓存, positions and original RMSNorm 权重 directly to the existing Triton QKV 拆分 内核. This avoids materializing gathered rotary values and adding the unit offset to both 权重 in sep
- [PR #17266](https://github.com/vllm-project/vllm-ascend/pull/17266) 已关闭
  - 中文：[Doc][Feature] 新增 Qwen3.5 Dense W8A8 graph guidance
  - 原文：[Doc][Feature] Add Qwen3.5 Dense W8A8 graph guidance
  - 说明：The Qwen3.5-Dense tutorial lists 310P W8A8 检查点, but its deployment examples currently cover FP16 only. This PR: - documents the VLLM USE V2 MODEL RUNNER=1 and --量化 ascend requirements for the listed W8A8 检查点; - rec

#### 2026-12-26

- [PR #28696](https://github.com/vllm-project/vllm-ascend/pull/28696) 进行中
  - 中文：[Doc] 移除 the forced DS layout from Qwen3.5-397B-A17B A3 PD examples
  - 原文：[Doc] Remove the forced DS layout from Qwen3.5-397B-A17B A3 PD examples
  - 说明：Purpose — Keep the Qwen3.5-397B-A17B tutorial on main consistent with the proposed v0.34.0 change in 28543 and the Ascend recipe 更新 in 28544. - Implementation — 移除 export VLLM SSM CONV STATE LAYOUT=DS from the A3 W4A8C8 预填充 an
- [PR #28387](https://github.com/vllm-project/vllm-ascend/pull/28387) 已合并
  - 中文：[Feature][MoE] Bind FlashInfer AddRmsNormMoe per Qwen 预填充 layer on A3
  - 原文：[Feature][MoE] Bind FlashInfer AddRmsNormMoe per Qwen prefill layer on A3
  - 说明：This integration builds on 25946 at f69852aa836a . It automatically selects the FlashInfer-Ascend AddRmsNormMoe API for eligible Qwen3.5/3.6 W4A8 layers on dedicated Ascend A3 预填充 workers. The 内核 cannot communicate across ranks. Bef
- [PR #28630](https://github.com/vllm-project/vllm-ascend/pull/28630) 进行中
  - 中文：[Feature][Attention] 新增 INT8 GQA PCP, Qwen3.5 stage-local SP and packed GDN
  - 原文：[Feature][Attention] Add INT8 GQA PCP, Qwen3.5 stage-local SP and packed GDN
  - 说明：Purpose. 启用 Qwen3.5 MoE 预填充 with GDN heads 拆分 across PCP ranks at TP1. Keep INT8 GQA queries local while writing the exchanged K/V rows to each 缓存 replica. For TP deployments, 支持 packed GDN and FlashComm1 within pipeline
- [PR #28605](https://github.com/vllm-project/vllm-ascend/pull/28605) 进行中
  - 中文：[Performance][Ops] Precompute Gemma residual RMSNorm scales and refresh them on reload
  - 说明：A Qwen3.5-family trace shows a 2,048-element BF16 scalar 新增 immediately before AddRmsNormDynamicQuant. Its duration was 1.82 µs in one sample. The shapes and call order match the Gemma RMSNorm 权重 offset. This is motivation only. It doe
- [Issue #14989](https://github.com/vllm-project/vllm-ascend/issues/14989) 已关闭
  - 中文：[Doc] Feedback for `/zh-cn/latest/tutorials/models/Qwen3.5-27B-Qwen3.6-27B.html`
  - 原文：[Doc]: Feedback for `/zh-cn/latest/tutorials/models/Qwen3.5-27B-Qwen3.6-27B.html`
  - 说明：📚 The doc issue 容器端口号错误 Suggest a potential alternative/修复 No response
- [PR #27619](https://github.com/vllm-project/vllm-ascend/pull/27619) 已合并
  - 中文：[Doc] Use host network for Qwen3.5/3.6 27B Atlas 300I Duo container
  - 说明：更新 only the Atlas 300I Duo container command in the Qwen3.5-27B/Qwen3.6-27B tutorial: replace -p 8000:8000 with --net=host to resolve the container port issue reported for this page. This mirrors the 修复 originally proposed in 14998, wh
- [Issue #14826](https://github.com/vllm-project/vllm-ascend/issues/14826) 已关闭
  - 中文：[Doc][Bug]: 使用Qwen3.5-Dense一节中【服务部署】小节中提供的启动命令启动服务时报错
  - 说明：📚 The doc issue 在文档 5.1 一节中提供的启动命令在Atlas 800I A2上，以v0.23.0rc1版本的vllm-ascend启动服务时会遇到以下报错： Suggest a potential alternative/修复 将文档启动命令中 更改为
- [PR #27670](https://github.com/vllm-project/vllm-ascend/pull/27670) 已合并
  - 中文：[Doc] Clarify Qwen3.5-Dense 310P-only dtype guidance for Atlas 800I A2/A3
  - 说明：Clarify that the Qwen3.5-Dense online deployment commands are only for Atlas 300I Duo / Atlas 200I Pro (310P), and that Atlas 800I A2/A3 should use BF16 dtype options instead of the 310P FP16 options. This prevents the Cannot find binary fo
- [PR #22941](https://github.com/vllm-project/vllm-ascend/pull/22941) 已合并
  - 中文：[BugFix] 修复 MXFP8 权重 reload and 新增 Qwen3.5 HCCL and NPU IPC E2E tests
  - 原文：[BugFix] Fix MXFP8 weight reload and add Qwen3.5 HCCL and NPU IPC E2E tests
  - 说明：MXFP8 Linear used a private post-load flag that survived a 权重 更新. This could leave new 权重 in 检查点 layout. The base MXFP8 Linear method now uses already called process 权重 after 加载 , which vLLM resets on reload. L
- [PR #27681](https://github.com/vllm-project/vllm-ascend/pull/27681) 已合并
  - 中文：[Doc] Use BF16 mamba 缓存 dtype and clarify 310P-only FP16 guidance
  - 原文：[Doc] Use BF16 mamba cache dtype and clarify 310P-only FP16 guidance
  - 说明：Clarify the Qwen3.5-27B/Qwen3.6-27B W8A8 deployment guidance for Atlas 800I A2/A3 versus Atlas 300I Duo (310P), addressing the FP16 failure reported in 12907: - Explicitly 新增 --mamba-ssm-缓存-dtype bfloat16 to both A2/A3 W8A8 startup comm
- [PR #25318](https://github.com/vllm-project/vllm-ascend/pull/25318) 已合并
  - 中文：[Test][夜间] 验证 AIME 2025 上的 Qwen3.5-397B MTP 验收
  - 原文：[Test][Nightly] Validate Qwen3.5-397B MTP acceptance on AIME 2025
  - 说明：What this PR does 启用 per-position MTP acceptance checks for the Qwen3.5-397B-A17B W8A8 single-node 夜间用例 on A3-560T. Bind the five checks to the existing acc aime2025 benchmark so the counters cover the AIME workload. This uses t
- [PR #28478](https://github.com/vllm-project/vllm-ascend/pull/28478) 已关闭
  - 中文：更新 Qwen3.5-397B-A17B.yaml
  - 原文：Update Qwen3.5-397B-A17B.yaml
  - 说明：delete --no-启用-前缀-缓存 in preset "A2 W4A8C8 PD (two hosts, measured)" <!-- BEFORE SUBMITTING, PLEASE READ -- <!-- - Please clarify what changes you are proposing. The purpose of this section is
- [PR #28548](https://github.com/vllm-project/vllm-ascend/pull/28548) 草稿
  - 中文：[Feature] 新增 ReplaySSM standard 解码 operators on Ascend A3
  - 原文：[Feature]Add ReplaySSM standard decode operators on Ascend A3
  - 说明：RFC: 28547 (related: 19987, 20485, 21753) Part 1/4 of the Qwen3.5 / Qwen3.6 / Qwen4 Gated DeltaNet (GDN) Periodic-检查点 ReplaySSM series on Ascend (incorporating full PR 1 operator implementation + four rounds of Ascend A3 hardware-g
- [PR #28543](https://github.com/vllm-project/vllm-ascend/pull/28543) 进行中
  - 中文：[Doc][v0.34.0] 移除 the forced DS layout from Qwen3.5-397B-A17B A3 PD examples
  - 原文：[Doc][v0.34.0] Remove the forced DS layout from Qwen3.5-397B-A17B A3 PD examples
  - 说明：移除 export VLLM SSM CONV STATE LAYOUT=DS from the A3 W4A8C8 预填充 and 解码 scripts in sections 5.4.4 and 5.4.5. Both roles now use the 运行时 default in a clean environment. Section 5.9.4 reuses these launchers. The A2 and 950DT scr

#### 2026-12-25

- [PR #28540](https://github.com/vllm-project/vllm-ascend/pull/28540) 草稿
  - 中文：[Performance][Spec Decode] 减少 Qwen3.5 DFlash 预填充 overhead with MXFP8 KV 缓存
  - 原文：[Performance][Spec Decode] Reduce Qwen3.5 DFlash prefill overhead with MXFP8 KV cache
  - 说明：Supersedes 28386. This draft addresses two costs and a startup failure in Qwen3.5 DFlash 预填充. A 1024-token manager block can accommodate either a 512-token MXFP8 内核 or a 128-token dense 内核. The two backends cannot select a commo
- [PR #28386](https://github.com/vllm-project/vllm-ascend/pull/28386) 已关闭
  - 中文：[Performance][SpecDecode] Project Qwen3.5 DFlash features before the 序列-parallel gather
  - 原文：[Performance][SpecDecode] Project Qwen3.5 DFlash features before the sequence-parallel gather
  - 说明：For eager Qwen3.5 with 序列 parallelism, DFlash can project auxiliary features on each TP rank before gathering them. The projection operates independently on each token and its 权重 are replicated. The target still gathers its final
- [PR #28504](https://github.com/vllm-project/vllm-ascend/pull/28504) 草稿
  - 中文：[Performance] 融合 Qwen3.5 MXFP8 预填充 preparation and output gating around QFA on Ascend 950
  - 原文：[Performance] Fuse Qwen3.5 MXFP8 prefill preparation and output gating around QFA on Ascend 950
  - 说明：Qwen3.5 MXFP8 预填充 currently materializes intermediate Q/K/V tensors between the QKV 拆分, normalization, rotary embedding, 量化 and 缓存 writes. After Quant Flash 注意力 (QFA), separate sigmoid and multiply operations read
- [PR #26882](https://github.com/vllm-project/vllm-ascend/pull/26882) 已关闭
  - 中文：[BugFix][配方] 将 Qwen3.5-122B-A10B Ascend 页面缩放到其测量的预设值
  - 原文：[BugFix][Recipe] Scope the Qwen3.5-122B-A10B Ascend page to its measured preset
  - 说明：The Qwen3.5-122B-A10B Ascend overlay records a single measured lane: single-node TP8 with MTP ( qwen3 5 mtp x3). The builder data and the rendered guide did not match it: - The generated command did not contain the MTP 配置 its preset pro
- [Issue #27932](https://github.com/vllm-project/vllm-ascend/issues/27932) 已关闭
  - 中文：[Misc] Sunset plan for MegaTree GDN overrides in patch_qwen3_5.py
  - 说明：Motivation DFlash2 can propose several siblings from the same 前缀. The target has to 初始化 each child's recurrent state from its parent and construct a convolution window that excludes sibling activations. Linear 投机 metadat
- [Issue #28439](https://github.com/vllm-project/vllm-ascend/issues/28439) 进行中
  - 中文：[Bug] vllm-ascend v0.35.0rc1 310P3 Qwen3.5-4B开启MTP投机解码drafter构造ValueError（Invalid model_type qwen3_5_mtp）
  - 原文：[Bug]: vllm-ascend v0.35.0rc1 310P3 Qwen3.5-4B开启MTP投机解码drafter构造ValueError（Invalid model_type qwen3_5_mtp）
- [Issue #28438](https://github.com/vllm-project/vllm-ascend/issues/28438) 进行中
  - 中文：[Bug] vllm-ascend v0.35.0rc1 310P3 Qwen3.5-4B --additional-配置 gdn_internal_prefill_checkpoints=true 在fp16运行时下静默不生效
  - 原文：[Bug]: vllm-ascend v0.35.0rc1 310P3 Qwen3.5-4B --additional-config gdn_internal_prefill_checkpoints=true 在fp16运行时下静默不生效
- [PR #28423](https://github.com/vllm-project/vllm-ascend/pull/28423) 草稿
  - 中文：[Performance][KV Cache] 减少 LBHNC page padding for Qwen3.5 DFlash
  - 原文：[Performance][KV Cache] Reduce LBHNC page padding for Qwen3.5 DFlash
  - 说明：Qwen3.5 with an INT8 QFA target, GDN state and a BF16 DFlash draft can end up paying the draft page size for every layer slot in an LBHNC block. In the Qwen3.5-397B TP2 配置, a 16-slot block takes 144 MiB even though no group has m
- [PR #27405](https://github.com/vllm-project/vllm-ascend/pull/27405) 已关闭
  - 中文：[Doc] Clarify the Qwen3.5 engine startup timeout on two A2 nodes
  - 说明：Slow 权重 加载 on two A2 nodes can outlast an explicit engine readiness timeout. Explain how to check VLLM ENGINE READY TIMEOUT S and increase it when needed. The current initial engine handshake has no deadline when the variable is un
- [PR #28405](https://github.com/vllm-project/vllm-ascend/pull/28405) 草稿
  - 中文：[Feature][Attention] 新增 experimental MXFP4 GQA for P/D with QK Hadamard and BF16 windows
  - 原文：[Feature][Attention] Add experimental MXFP4 GQA for P/D with QK Hadamard and BF16 windows
  - 说明：This draft explores disaggregated MXFP4 GQA on Ascend 950 for Qwen3.5/3.6 MoE (TP=1, BF16, 16 query heads, two KV heads, dimension 256). It uses FlashInfer Ascend QFA with dynamic Q/K and either calibrated per-channel V or dynamic V in 32-t
- [PR #28390](https://github.com/vllm-project/vllm-ascend/pull/28390) 已关闭
  - 中文：[Doc] 修复 Qwen3.5-397B A2 PD 解码 前缀缓存 and env settings
  - 原文：[Doc] Fix Qwen3.5-397B A2 PD decode prefix caching and env settings
  - 说明：Fixes 27912. 更新 the Qwen3.5-397B-A17B section 5.6 A2 预填充-解码 disaggregation recipe: - 启用 --启用-前缀-缓存 on the 解码 node and 更新 the key-parameter note. - 移除 the unnecessary FLASHINFER NPU JIT 禁用=1 and
- [Issue #28391](https://github.com/vllm-project/vllm-ascend/issues/28391) 进行中
  - 中文：[Performance] Qwen3.5-397B-A17B A2 Dual-Node 1P1D: TTFT Reaches ~22s at 128K Input / 1K Output (Max Concurrency 20) — Needs 优化
  - 原文：[Performance] Qwen3.5-397B-A17B A2 Dual-Node 1P1D: TTFT Reaches ~22s at 128K Input / 1K Output (Max Concurrency 20) — Needs Optimization
  - 说明：Proposal to 改进 performance No response Report of performance 回退 Summary Qwen3.5-397B-A17B deployed with A2 dual-node 1P1D has a very high TTFT of up to ~22s under 128K input , 1K output , max concurrency 20 , and request rate 0
- [PR #28374](https://github.com/vllm-project/vllm-ascend/pull/28374) 进行中
  - 中文：[Doc] 新增 Atlas A3 Series deployment examples for Qwen3.5-9B
  - 原文：[Doc] Add Atlas A3 Series deployment examples for Qwen3.5-9B
  - 说明：新增 Atlas A3 Series deployment examples for Qwen3.5-Dense (Qwen3.5-9B) to the existing Qwen3.5-Dense tutorial. The tutorial currently documents Qwen3.5-2B/4B/9B only for Atlas 300I Duo and Atlas 200I Pro (FP16). The native BF16 检查点 o
- [PR #28371](https://github.com/vllm-project/vllm-ascend/pull/28371) 进行中
  - 中文：[Feature][Spec Decode] 启用 A3 FA3 and QuaRot alignment for Qwen DFlash
  - 原文：[Feature][Spec Decode] Enable A3 FA3 and QuaRot alignment for Qwen DFlash
  - 说明：Select FA3 for compatible Qwen3.5 MoE family DFlashDraftModel layers on Atlas A3 independently of the target INT8 缓存. Require a local 128-dimensional draft head, floating-point KV, PP=1 and DCP=1. Preserve the existing DFlash2 and DSpark

#### 2026-12-24

- [PR #28338](https://github.com/vllm-project/vllm-ascend/pull/28338) 草稿
  - 中文：修复: validate custom KV connector spec against hybrid KV 缓存 manager
  - 原文：fix: validate custom KV connector spec against hybrid KV cache manager
  - 说明：For hybrid models (e.g., qwen3.5 full-注意力 + GDN), injecting a custom KV connector conflicts with vLLM hybrid KV 缓存 manager (HMA) and S2 startup fails with an unclear error. This PR validates/合并 the connector spec with HMA or fa
- [PR #28320](https://github.com/vllm-project/vllm-ascend/pull/28320) 进行中
  - 中文：[Feature] 支持 qwen3.5 hybrid GDN conv1d 更新 NPU 内核 and 避免 S2 eager fallback
  - 原文：[Feature] support qwen3.5 hybrid GDN conv1d update NPU kernel and avoid S2 eager fallback
  - 说明：在 vllm-ascend 增加 causal conv1d 更新 npu 内核 与调度接入； - 补齐 qwen3.5 hybrid（6 层 full-attn + 18 层 GDN）在 NPU 上的 graph capture 支持； - 完善 fla npu 融合失败回退路径，避免 verify=nan； - 原因：当前缺少 conv1d 更新 NPU 内核，qwen3.5 S2 无法完整走 ACL graph，只能 eager 例外
- [PR #28261](https://github.com/vllm-project/vllm-ascend/pull/28261) 进行中
  - 中文：[Doc] 新增 deployment tutorial for Qwen3.5-35B-A3B on the Atlas 800I A3 Series
  - 原文：[Doc] Add deployment tutorial for Qwen3.5-35B-A3B on the Atlas 800I A3 Series
  - 说明：新增 a deployment tutorial for Qwen3.5-35B-A3B on the Atlas 800I A3 Series. Qwen3.5-35B-A3B has been supported by vLLM Ascend since v0.17.0rc1 and is covered by e2e tests (w8a8, spec 解码, batch invariance), but the model tutorials had no
- [PR #27425](https://github.com/vllm-project/vllm-ascend/pull/27425) 已合并
  - 中文：[Doc] 移除 inherited VLLM_SSM_CONV_STATE_LAYOUT for Qwen3.5-397B-A17B W4A8C8 on 910B
  - 原文：[Doc] Remove inherited VLLM_SSM_CONV_STATE_LAYOUT for Qwen3.5-397B-A17B W4A8C8 on 910B
  - 说明：Drop the inherited VLLM SSM CONV STATE LAYOUT environment variable for the W4A8C8 检查点 on Ascend 910B lanes. The base recipe ( vllm-project/recipes models/Qwen/Qwen3.5-397B-A17B.yaml ) injects VLLM SSM CONV STATE LAYOUT: "DS" into bot
- [PR #28183](https://github.com/vllm-project/vllm-ascend/pull/28183) 进行中
  - 中文：[Performance][GDN] 避免 GatherV2 and IndexPutV2 for contiguous mixed spec/non-spec batches
  - 原文：[Performance][GDN] Avoid GatherV2 and IndexPutV2 for contiguous mixed spec/non-spec batches
  - 说明：In mixed 投机-解码 + chunked-预填充 batches for Gated Delta Net ( GDN ) models (e.g., Qwen4 / Qwen3.5 with MTP), the 调度器 typically groups 投机 解码 requests and non-投机 预填充 requests into two contiguous s
- [PR #28145](https://github.com/vllm-project/vllm-ascend/pull/28145) 进行中
  - 中文：[BugFix][Qwen3.5] Preserve FP32 Q/K norm offsets in 融合 MRoPE
  - 原文：[BugFix][Qwen3.5] Preserve FP32 Q/K norm offsets in fused MRoPE
  - 说明：Qwen3.5 learns Q/K norm offsets around zero. With BF16 权重, rounding 1 + 权重 before the multiply can erase an offset of 2 -8 . For a head of alternating 1s and 2s with identity rotation, the first BF16 output is 0.6328125 with early
- [PR #28098](https://github.com/vllm-project/vllm-ascend/pull/28098) 进行中
  - 中文：[Performance][KV Pool] Inject shared_prefix_boundary on hybrid Mamba AscendStore lookup
  - 说明：On hybrid FullAttention + Mamba/GDN models (such as Qwen3.5 / Qwen3.6 with mamba 缓存 mode="对齐" and AscendStoreConnector ), vllm ascend/ops/gdn 检查点.py disables internal GDN checkpointing whenever KV transfer is active and relies
- [PR #28069](https://github.com/vllm-project/vllm-ascend/pull/28069) 进行中
  - 中文：[Doc][Recipe] 移除 extra VLLM_SSM_CONV_STATE_LAYOUT and --data-parallel-rank from Qwen3.5 A2 W4A8-MTP PD preset
  - 原文：[Doc][Recipe] Remove extra VLLM_SSM_CONV_STATE_LAYOUT and --data-parallel-rank from Qwen3.5 A2 W4A8-MTP PD preset
  - 说明：Fixes 27881. On the Qwen3.5-397B-A17B recipe, the preset ascend a2 w4a8 mtp pd ("A2 W4A8-MTP PD separation (1P1D)") renders docker run scripts with options that should not be present: - 预填充: an extra -e VLLM SSM CONV STATE LAYOUT=DS . -

#### 2026-12-23

- [PR #28047](https://github.com/vllm-project/vllm-ascend/pull/28047) 进行中
  - 中文：[Performance][Ops] 避免 copying BF16 LM head 权重 on every FP32 projection
  - 原文：[Performance][Ops] Avoid copying BF16 LM head weights on every FP32 projection
  - 说明：With head dtype=float32 , the upstream fallback casts the entire local LM head 权重 on every projection. On Qwen3.5-397B at TP8, a single 31,040 × 4,096 shard creates a 485 MiB FP32 copy even for one input row. This can raise the activati
- [PR #27992](https://github.com/vllm-project/vllm-ascend/pull/27992) 进行中
  - 中文：[Test][Weekly] 新增 Qwen3.5-397B-A17B-W4A8C8-MTP-QuaRot-128k-1P1D case
  - 原文：[Test][Weekly] Add Qwen3.5-397B-A17B-W4A8C8-MTP-QuaRot-128k-1P1D case
  - 说明：Description 新增 a new 每周 A3 multi-node 测试用例: Qwen3.5-397B-A17B-W4A8C8-MTP-QuaRot-128k-1P1D . - 2-node 1P1D PD deployment (16 NPUs per node): - 预填充 node : one TP16 rank, DP1 - 解码 node : eight TP2 ranks, DP8 - Model: mamashen
- [PR #27725](https://github.com/vllm-project/vllm-ascend/pull/27725) 已合并
  - 中文：[Doc] 新增 BF16 deployment examples and Docker guidance for Qwen3.5/3.6-27B
  - 原文：[Doc] Add BF16 deployment examples and Docker guidance for Qwen3.5/3.6-27B
  - 说明：Fixes 8773. The current documentation already mounts /root/.缓存 in the docker run commands and explains that MODEL PATH can be a ModelScope model id or a local directory path. This PR adds the remaining requested changes to docs/source/tu
- [PR #27924](https://github.com/vllm-project/vllm-ascend/pull/27924) 进行中
  - 中文：[Feature][A6] 启用 Qwen3.5-397B and GLM5.3 on Ascend 960 via HardwareProfile
  - 原文：[Feature][A6] Enable Qwen3.5-397B and GLM5.3 on Ascend 960 via HardwareProfile
  - 说明：[RFC] Refs 26616 ( : Phased 支持 for Ascend 960 (A6) on vLLM Ascend). Builds on 27298. This PR enables Qwen3.5-397B and GLM5.3 (GLM5Next) on Ascend 960 ( ascend960dt / ascend960pr , A6) using HardwareProfile capability gates ( 9 files, +45
- [Issue #27910](https://github.com/vllm-project/vllm-ascend/issues/27910) 进行中
  - 中文：[Bug] Qwen3.5 BF16 greedy output changes with a valid 前缀 hit when FIA 切换 from one to two query rows
  - 原文：[Bug]: Qwen3.5 BF16 greedy output changes with a valid prefix hit when FIA switches from one to two query rows
  - 说明：With disaggregated Qwen3.5-4B and MTP1, a valid 128-token 预填充 hit changed the greedy output on 8 of 64 diagnostic prompts. A cold 预填充 and a forced miss agreed on all 64. This is separate from the stale draft issue in 26810. The matc
- [PR #26133](https://github.com/vllm-project/vllm-ascend/pull/26133) 已关闭
  - 中文：[BugFix][LoRA] Use per-token adapter slots for V2 prompt logprobs on Ascend
  - 说明：Fixes the Qwen3.5-4B multi-LoRA MTP daily failure and the same invalid adapter lookup during 服务. Related to 25759, 25554, 25279 and 25561. The sampler mapping has one slot per sampled row. Prompt scoring projects scheduled token rows,
- [PR #27767](https://github.com/vllm-project/vllm-ascend/pull/27767) 已合并
  - 中文：[Doc] 对齐 Qwen3.5-397B-A17B pooled deployment tutorial with validated 配置
  - 原文：[Doc] Align Qwen3.5-397B-A17B pooled deployment tutorial with validated config
  - 说明：Aligns the Qwen3.5-397B-A17B tutorial A3 (910C) W4A8C8 pooled (MemCache) deployment section with the validated launch 配置: - adds the 必填 general environment variables; - adds DRAM-only 80GB / DRAM+SSD 40GB pool provider exam
- [PR #27769](https://github.com/vllm-project/vllm-ascend/pull/27769) 已合并
  - 中文：[Doc][Recipe] 对齐 Qwen3.5-397B-A17B A3 recipe with validated 配置
  - 原文：[Doc][Recipe] Align Qwen3.5-397B-A17B A3 recipe with validated config
  - 说明：更新 the Qwen3.5-397B-A17B recipe overlay for the validated A3 (910C) W4A8/W4A8C8-MTP and MemCache PD configurations: - adds --allowed-local-media-path / and the A3 W4A8C8 launch environment overrides/removals under hardware overrides.as
- [PR #27768](https://github.com/vllm-project/vllm-ascend/pull/27768) 已合并
  - 中文：[Doc][v0.34.0] 对齐 Qwen3.5-397B-A17B pooled deployment tutorial with validated 配置
  - 原文：[Doc][v0.34.0] Align Qwen3.5-397B-A17B pooled deployment tutorial with validated config
  - 说明：Aligns the Qwen3.5-397B-A17B tutorial A3 (910C) W4A8C8 pooled (MemCache) deployment section with the validated launch 配置: - adds the 必填 general environment variables; - adds DRAM-only 80GB / DRAM+SSD 40GB pool provider exam
- [PR #27812](https://github.com/vllm-project/vllm-ascend/pull/27812) 草稿
  - 中文：[Feature] 支持 BLHNC mixed KV packing and sliding-window block sizing for Qwen DFlash
  - 原文：[Feature] Support BLHNC mixed KV packing and sliding-window block sizing for Qwen DFlash
  - 说明：Opt in with VLLM KV 缓存 LAYOUT=BLHNC for local Qwen3.5 DFlash inference on the Ascend 注意力 backend. This follows the mixed packing review on 27470. It shares the one per-layer dtype check needed during layout collection with 27470. T

#### 2026-12-22

- [PR #27775](https://github.com/vllm-project/vllm-ascend/pull/27775) 进行中
  - 中文：[Performance] Speed up Qwen3.5-VL image conversion and batch flattening on the host
  - 说明：multimodal host-side PIL→CHW fast flatten + preallocated flat buffer What & why While profiling the 解码 path of Qwen3.5-VL / Qwen4-Exp VL multimodal 服务 on Ascend, the host-side per-request image preprocessing showed up on the critic
- [PR #27679](https://github.com/vllm-project/vllm-ascend/pull/27679) 已合并
  - 中文：[Doc][Recipe] 移除 inherited environment overrides for Qwen3.5 A5 PD
  - 原文：[Doc][Recipe] Remove inherited environment overrides for Qwen3.5 A5 PD
  - 说明：移除 inherited VLLM DEEP GEMM WARMUP, VLLM USE DEEP GEMM and VLLM SSM CONV STATE LAYOUT from the Qwen3.5-397B-A17B 950DT standard W4A8C8 PD preset for both roles using the recipe schema's 移除 env field. Does this PR introduce any user-
- [PR #26652](https://github.com/vllm-project/vllm-ascend/pull/26652) 已合并
  - 中文：[Doc][Recipe] 移除 redundant Ascend Python frontend presets
  - 原文：[Doc][Recipe] Remove redundant Ascend Python frontend presets
  - 说明：移除 Ascend presets that only selected the Python frontend for default hardware and are no longer needed, from five overlays: - Qwen3.5-397B-A17B: ascend 910b core python , ascend 910c core python , ascend 950dt core python - Qwen3.6-35B-
- [Issue #27636](https://github.com/vllm-project/vllm-ascend/issues/27636) 进行中
  - 中文：[Bug] Qwen3.5-4B（hybrid GDN）prompt 长度恰为块大小（384）整数倍时 前缀-缓存 第二次请求完全不命中（vllm-ascend v0.30.0）
  - 原文：[Bug]: Qwen3.5-4B（hybrid GDN）prompt 长度恰为块大小（384）整数倍时 prefix-cache 第二次请求完全不命中（vllm-ascend v0.30.0）
- [PR #27587](https://github.com/vllm-project/vllm-ascend/pull/27587) 草稿
  - 中文：[Feature][A6] 启用 Qwen3.5 and GLM5Next on Ascend 960 via HardwareProfile
  - 原文：[Feature][A6] Enable Qwen3.5 and GLM5Next on Ascend 960 via HardwareProfile
  - 说明：[RFC] Refs 26616 ( : Phased 支持 for Ascend 960 (A6) on vLLM Ascend). Builds on 27298. This PR enables Qwen3.5 and GLM5Next (GLM5.3) on Ascend 960 ( ascend960dt / ascend960pr , A6) using HardwareProfile capability gates ( 5 files, +128 / -
- [PR #27384](https://github.com/vllm-project/vllm-ascend/pull/27384) 已合并
  - 中文：[Doc] 移除 environment variables that the 运行时 never reads from three guides
  - 原文：[Doc] Remove environment variables that the runtime never reads from three guides
  - 说明：Fixes 27358. The GLM-5.2/5.3 tutorial, the Qwen3.5-397B-A17B tutorial and the large-scale EP guide tell users to export VLLM ASCEND 启用 PREFETCH MLP , VLLM ASCEND DP ALLREDUCE ON NPU and VLLM ASCEND EXTERNAL DP LB 启用 . The 运行时 r

#### 2026-12-21

- [PR #27521](https://github.com/vllm-project/vllm-ascend/pull/27521) 草稿
  - 中文：[Performance][Qwen3.5] 支持 16:1 C8 预填充 and stage-local SP for PP4 TP2 on Ascend 950
  - 原文：[Performance][Qwen3.5] Support 16:1 C8 prefill and stage-local SP for PP4 TP2 on Ascend 950
  - 说明：Draft. Numerical validation is blocked. An incomplete 检查点 invalidated the earlier development measurements. No 精度 or performance claim is made for this revision. This stack builds on 27214 and ports the stage-local SP approach
- [PR #27489](https://github.com/vllm-project/vllm-ascend/pull/27489) 草稿
  - 中文：[Test][310P] Move 共享专家 重叠 coverage from TP4 E2E to a stream scheduling unit test
  - 原文：[Test][310P] Move shared expert overlap coverage from TP4 E2E to a stream scheduling unit test
  - 说明：恢复 the default 共享-expert settings in the 310P Qwen3.5 MoE TP4 FP16 eager test by removing the explicit 重叠 opt-in 新增 in 20239. With 重叠 启用, the startup consistency check intermittently failed on December 2 and Decem
- [PR #25955](https://github.com/vllm-project/vllm-ascend/pull/25955) 已关闭
  - 中文：[Feature][v0.34.0][MoE] 新增 optional Qwen 融合 MoE with 共享 权重 storage
  - 原文：[Feature][v0.34.0][MoE] Add optional Qwen fused MoE with shared weight storage
  - 说明：新增 an opt-in QwenAddRmsNormMoe integration at the Qwen3.5/3.6 decoder's post-注意力 norm + MoE boundary. 预填充 and 解码 share the same adapter; unsupported configurations keep the original path. - Prepare the Gemma norm gamma as 1 +
- [Issue #21731](https://github.com/vllm-project/vllm-ascend/issues/21731) 已关闭
  - 中文：[Doc] Feedback for `/en/latest/user_guide/support_matrix/supported_models.html`
  - 原文：[Doc]: Feedback for `/en/latest/user_guide/support_matrix/supported_models.html`
  - 说明：📚 The doc issue 1、从vLLM-Ascend社区模型支持列表上看，Qwen3.5 Dense/Moe都不支持池化，但从Ascend Inference Solution 26.2.0版本来看应该是支持的，需核实 2、vLLM-Ascend社区模型支持列表，看不出PD分离KV transfer这个子特性的支持情况，只有池化特性，需补充。 Suggest a potential alternative/修复 No response
- [PR #27392](https://github.com/vllm-project/vllm-ascend/pull/27392) 草稿
  - 中文：[Performance][Qwen3.5] Gather MRoPE rows inside the 融合 QKV 内核
  - 原文：[Performance][Qwen3.5] Gather MRoPE rows inside the fused QKV kernel
  - 说明：Qwen3.5 / Qwen3.6 text models ( qwen3 5 , 40 layers where every 4th layer is full 注意力) currently materialize their rotary rows once per full-注意力 layer in AscendQwen3NextAttention.forward : triton 拆分 qkv rmsnorm mrope already
- [PR #27336](https://github.com/vllm-project/vllm-ascend/pull/27336) 已关闭
  - 中文：修复(patch_qwen3_5): tolerate missing fla_npu when GDN 内核 are unavailable
  - 原文：fix(patch_qwen3_5): tolerate missing fla_npu when GDN kernels are unavailable
  - 说明：What patch qwen3 5 unconditionally imports vllm ascend.注意力.gdn , which imports fla npu.ops.ascendc at module level. Why On deployments that do not run Qwen3.5 / GDN models (e.g. MiniMax-H3-Image on Ascend910 / A3), fla npu is not inst

#### 2026-12-20

- [PR #27320](https://github.com/vllm-project/vllm-ascend/pull/27320) 进行中
  - 中文：[BugFix][Worker] Scale V2 warmup request count in proportion to free 显存
  - 原文：[BugFix][Worker] Scale V2 warmup request count in proportion to free memory
  - 说明：V2 warmup can still run a full synthetic batch after the worker reduces the token budget. On an A3 Qwen3.5-397B 预填充 worker with MTP3, all 256 five-token prompts fit in 1,280 tokens. Scaling 8,192 tokens down to 2,852 still admitted all

#### 2026-12-19

- [PR #27109](https://github.com/vllm-project/vllm-ascend/pull/27109) 已合并
  - 中文：[Ops][Feature] 为 Qwen/Qwen3.5-397B-A17B 添加 Ascend 覆盖层
  - 原文：[Ops][Feature] Add Ascend overlay for Qwen/Qwen3.5-397B-A17B
  - 说明：新增 the Huawei Ascend hardware overlay for Qwen/Qwen3.5-397B-A17B under recipes/overlays/ , carrying the NPU-specific launch arguments, environment, image pin and strategy 支持 captured from a live vLLM-Ascend deployment. Does this PR in
- [PR #27214](https://github.com/vllm-project/vllm-ascend/pull/27214) 进行中
  - 中文：[Performance][Qwen3.5] 在 Ascend 950 上加速 TP8 C8 预填充和序列并行 MoE 路由
  - 原文：[Performance][Qwen3.5] Accelerate TP8 C8 prefill and sequence-parallel MoE routing on Ascend 950
  - 说明：Qwen3.5-397B on TP8 has four query heads and one KV head per rank. With 20,480-token 预填充 chunks, repeated per-token rotary lookup and full-序列 expert selection 新增 substantial work on every rank. - Tile gated QKV splitting, RMSNorm

#### 2026-12-18

- [PR #27077](https://github.com/vllm-project/vllm-ascend/pull/27077) 已合并
  - 中文：[Doc] 更新 Qwen3.5-397B A5 PD 缓存 配置
  - 原文：[Doc] Update Qwen3.5-397B A5 PD cache configuration
  - 说明：对齐 the Qwen3.5-397B-A17B 950DT ordinary and pooled PD deployment examples in sections 5.5 and 5.8. Set the Mamba SSM 缓存 dtype to bfloat16 on both roles, 启用 前缀缓存 on 预填充, and 禁用 it on 解码. Also 更新 the match
- [PR #26784](https://github.com/vllm-project/vllm-ascend/pull/26784) 已合并
  - 中文：[Doc][v0.34.0] 为 Qwen3.5-397B-A17B 添加 A3 W4A8C8 部署示例
  - 原文：[Doc][v0.34.0] Add A3 W4A8C8 deployment examples for Qwen3.5-397B-A17B
  - 说明：Backport of 26719 to releases/v0.34.0 (documentation only). - Adds the A3 W4A8C8-MTP deployment examples for Qwen3.5-397B-A17B: two-host direct 预填充 (TP16/DP1), 解码 (TP2 × DP8), and Pull proxy, with 预填充 前缀缓存 启用 and
- [PR #26664](https://github.com/vllm-project/vllm-ascend/pull/26664) 已合并
  - 中文：[Doc][配方] 为 Qwen3.5-397B-A17B 添加 A3 W4A8C8 PD 配方
  - 原文：[Doc][Recipe] Add A3 W4A8C8 PD recipe for Qwen3.5-397B-A17B
  - 说明：更新 the Qwen3.5-397B-A17B recipe overlay: - A3 ( ascend 910c ) : adds the ascend w4a8c8 W4A8C8-MTP variant and two-host PD presets based on the validated A3 W4A8C8-MTP launch 配置 (2026-12-17). - Variant: pre-agreed model id Ec
- [PR #26719](https://github.com/vllm-project/vllm-ascend/pull/26719) 已合并
  - 中文：[Doc] 为 Qwen3.5-397B-A17B 添加 A3 W4A8C8 部署示例
  - 原文：[Doc] Add A3 W4A8C8 deployment examples for Qwen3.5-397B-A17B
  - 说明：Adds user-facing deployment documentation for the two-host A3 W4A8C8-MTP layout of Qwen3.5-397B-A17B, matching the recipe addition in 26664: - Adds the W4A8C8 权重 row and notes that this 检查点 uses --kv-缓存-dtype int8 , not the 95
- [PR #27026](https://github.com/vllm-project/vllm-ascend/pull/27026) 进行中
  - 中文：[BugFix][v0.34.0][SpecDecode] 恢复 Qwen3.5 MTP scaling for QuaRot 检查点
  - 原文：[BugFix][v0.34.0][SpecDecode] Restore Qwen3.5 MTP scaling for QuaRot checkpoints
  - 说明：This backports the Qwen3.5 QuaRot MTP changes from 26939 to releases/v0.34.0 , including native gate 加载 and the 共享 block rotation helper from c612954 . Qwen3.5 MTP uses its own RMSNorm but shares the target's output head. For QuaRo
- [PR #27020](https://github.com/vllm-project/vllm-ascend/pull/27020) 进行中
  - 中文：[Doc] 更新 Qwen3.5-397B-A17B A2 发布示例
  - 原文：[Doc] Refresh Qwen3.5-397B-A17B A2 launch examples
  - 说明：Refresh the Qwen3.5-397B-A17B A2 launch examples in docs/source/tutorials/models/Qwen3.5-397B-A17B.md . - 新增 the W8A8 launch example to the "A2 series" tab of the single-node deployment section. - Rewrite the multi-node MP deployment as on
- [PR #27011](https://github.com/vllm-project/vllm-ascend/pull/27011) 进行中
  - 中文：[Doc] 澄清 Qwen3.5 KV 池化和 PD 迁移支持
  - 原文：[Doc] Clarify Qwen3.5 KV pooling and PD transfer support
  - 说明：Clarify the difference between PD KV transfer and the two KV Pool backend columns. Qwen3.5-397B-A17B uses Mooncake for PD transfer on A2, A3 and 950DT. Its A3 and 950DT rows list Memcache as the supported pool backend. The Qwen3.5-Dense not
- [PR #26994](https://github.com/vllm-project/vllm-ascend/pull/26994) 草稿
  - 中文：[Performance][Qwen3.5] 新增 stage-local 序列 parallelism with full-row PP handoff
  - 原文：[Performance][Qwen3.5] Add stage-local sequence parallelism with full-row PP handoff
  - 说明：Qwen3.5 MoE now reuses FlashComm1 for stage-local 序列 parallelism when PP is greater than one and the MoE block already uses 序列 parallelism. No extra 调度器 option is 必填. Layers with custom output projection collectives
- [PR #26993](https://github.com/vllm-project/vllm-ascend/pull/26993) 进行中
  - 中文：[Performance][PP] 新增 opt-in persistent Qwen3.5 pipeline activation transport
  - 原文：[Performance][PP] Add opt-in persistent Qwen3.5 pipeline activation transport
  - 说明：This PR adds opt-in 重叠 between pipeline-parallel (PP) activation transfers and computation on Ascend. An asynchronous send can still be reading the previous forward's output when the next forward reuses that storage. Waiting before eve
- [PR #23375](https://github.com/vllm-project/vllm-ascend/pull/23375) 已合并
  - 中文：[Refactor] 为 Qwen3.5 GQA 和 GDN 启用统一的 KV 缓存分配
  - 原文：[Refactor] Enable unified KV cache allocation for Qwen3.5 GQA and GDN
  - 说明：<head </head <h3 style="color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-对齐: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -w
- [PR #26939](https://github.com/vllm-project/vllm-ascend/pull/26939) 进行中
  - 中文：[BugFix][SpecDecode] 恢复 Qwen3.5 MTP scaling for QuaRot 检查点
  - 原文：[BugFix][SpecDecode] Restore Qwen3.5 MTP scaling for QuaRot checkpoints
  - 说明：Qwen3.5 MTP uses its own RMSNorm and shares the target model's output head. The affected QuaRot 检查点 fold the target norm gain into that head. Applying the MTP norm directly in rotated coordinates and reusing the same tensor for logi
- [PR #26937](https://github.com/vllm-project/vllm-ascend/pull/26937) 草稿
  - 中文：[Performance][v0.34.0] 优化 A3 Qwen3.5 DFlash 回放、RecoverSSM 和注意力内核
  - 原文：[Performance][v0.34.0] Optimize A3 Qwen3.5 DFlash replay, RecoverSSM and attention kernels
  - 说明：On Qwen3.5-397B, the six-layer draft mixes sliding and full 注意力. Rebuilding host 元数据 between graph replays delays the next target step. RecoverSSM also adds state preparation and commit work to the 解码 path. This combined back
- [PR #26926](https://github.com/vllm-project/vllm-ascend/pull/26926) 已关闭
  - 中文：[Ops][Feature] 为 Qwen/Qwen3.5-122B-A10B 添加 Ascend 覆盖层
  - 原文：[Ops][Feature] Add Ascend overlay for Qwen/Qwen3.5-122B-A10B
  - 说明：新增 the Huawei Ascend hardware overlay for Qwen/Qwen3.5-122B-A10B under recipes/overlays/ , carrying the NPU-specific launch arguments, environment, image pin and strategy 支持 captured from a live vLLM-Ascend deployment. Does this PR in

#### 2026-12-17

- [PR #26856](https://github.com/vllm-project/vllm-ascend/pull/26856) 进行中
  - 中文：[Doc][配方] 同步 Qwen3.5-397B A5 PD 预设
  - 原文：[Doc][Recipe] Sync Qwen3.5-397B A5 PD presets
  - 说明：Sync the Qwen3.5-397B-A17B 950DT W4A8C8 standard and MemCache PD presets with sections 5.5 and 5.8 as 更新 in 26088. Use ASCEND LOCAL COMM RES version 1.3 on both roles, 移除 explicit engine IDs and HIXL resource path overrides, and co
- [Issue #26851](https://github.com/vllm-project/vllm-ascend/issues/26851) 进行中
  - 中文：[Bug][配方] Qwen3.5-397B-A17B Ascend 配方界面问题：无效的 Variant、Preset 数量/描述与文档不符、投机解码与 Router 支持范围错误
  - 原文：[Bug][Recipe] Qwen3.5-397B-A17B Ascend recipe 界面问题：无效 Variant、Preset 数量/描述与文档不符、投机解码与 Router 支持范围错误
  - 说明：Preset 描述跟文档不符： A2 core 检查点 (Python) 仅支持 BF16，不支持 FP8、INT4。 4. BF16 应该不支持 预填充/解码 Disaggregation BF16 应该不支持 预填充/解码 Disaggregation。 5. BF16 preset 投机解码机制可选，非默认 qwen3 5 mtp BF16 preset 投机解码机制可选，非默认 qwen3 5 mtp ；W8A8 MTP
- [Issue #26850](https://github.com/vllm-project/vllm-ascend/issues/26850) 进行中
  - 中文：[Bug][配方] Qwen3.5-27B Ascend 配方界面问题：显示不支持的变体和 A2 未验证提示、多项可选配置未置灰
  - 原文：[Bug][Recipe] Qwen3.5-27B Ascend recipe 界面问题：显示不支持的 Variant 与 A2 未验证提示、多项可选配置未置灰
  - 说明：问题概述 在 vLLM Recipe 页面（Ascend 硬件）上检视 Qwen3.5-27B recipe（ recipes/overlays/Qwen/Qwen3.5-27B.yaml ），发现以下 2 个问题。截图均来自 Recipe 界面。 1. 显示了不支持的 Variant，并提示 A2 未验证 显示了不支持的 Variant，并提示 A2 未验证。 2. 共性问题同 Qwen3-1.7B 共性问题同 Qwen3-1.7B：recipes guide 提示未验证、
- [Issue #26849](https://github.com/vllm-project/vllm-ascend/issues/26849) 进行中
  - 中文：[Bug][配方] Qwen3.5-122B-A10B Ascend 配方界面问题：无官方文档、无效预设可选、多项可选配置未置灰
  - 原文：[Bug][Recipe] Qwen3.5-122B-A10B Ascend recipe 界面问题：无官方文档、无效 Preset 可选、多项可选配置未置灰
  - 说明：问题概述 在 vLLM Recipe 页面（Ascend 硬件）上检视 Qwen3.5-122B-A10B recipe（ recipes/overlays/Qwen/Qwen3.5-122B-A10B.yaml ），发现以下 2 个问题。截图均来自 Recipe 界面。 1. 无对应官方文档，仅 张量并行 支持 1 个 Preset，其余为无效选项 无对应官方文档，仅 Strategy - 张量并行 支持 1 个 Preset：
- [PR #26827](https://github.com/vllm-project/vllm-ascend/pull/26827) 进行中
  - 中文：[BugFix][Quantization] 修复了 Ascend 950 上 Qwen3.5 W4A8 MXFP4 权重重新加载的问题
  - 原文：[BugFix][Quantization] Fix Qwen3.5 W4A8 MXFP4 weight reloads on Ascend 950
  - 说明：Full Qwen3.5 W4A8 MXFP4 权重 更新 over HCCL and NPU IPC can fail with ERR01007 on Ascend 950. Layerwise reload 拷贝 into transposed, non-contiguous NZ tensors. Direct reload writes ND 检查点 shards into NZ slices. Ascend 950 reje
- [Issue #26809](https://github.com/vllm-project/vllm-ascend/issues/26809) 进行中
  - 中文：[RFC] Extend Model Runner V2 unified KV 缓存 allocation to Qwen GQA and GDN
  - 原文：[RFC]: Extend Model Runner V2 unified KV cache allocation to Qwen GQA and GDN
  - 说明：Motivation. Qwen3.5 dense and MoE models combine GQA KV caches with Gated DeltaNet (GDN) recurrent state. In Model Runner V2, we want those components to use the same placement-driven allocation path as other supported models, without teach
- [PR #19698](https://github.com/vllm-project/vllm-ascend/pull/19698) 已合并
  - 中文：[Ops][Feature] 启用 EVS video pruning for Qwen3.5 on Ascend NPU
  - 原文：[Ops][Feature] Enable EVS video pruning for Qwen3.5 on Ascend NPU
  - 说明：Closes 10648 Refs 9079 Qwen3.5 开启 EVS 后，每个时间步的视觉 token 自带 vision 标记。Transformers < 5.25 时，vLLM 默认只匹配裸 token，导致完整占位符多留一层标记。本 PR 仅对仍使用旧匹配方式且启用剪枝的 processor 实例复用上游的完整占位符优先匹配和裸 token 回退。关闭剪枝或使用 Transformers = 5.25 时保留上游行为。视频剪枝初始化完全由 vLLM 负责（vll
- [PR #26715](https://github.com/vllm-project/vllm-ascend/pull/26715) 进行中
  - 中文：[Doc][配方] 删除多余的 *_core_python Ascend 预设默认值
  - 原文：[Doc][Recipe] Remove redundant *_core_python Ascend preset defaults
  - 说明：What this PR does Fixes 26663 - 移除 redundant core python default presets from Ascend recipe overlays for GLM-5.3 , GLM-5.3-Flash , Qwen3.5-397B-A17B , and Qwen3.6-35B-A3B . - (Note: The DeepSeek-V4.1-Flash.yaml changes were already land
- [PR #15531](https://github.com/vllm-project/vllm-ascend/pull/15531) 已关闭
  - 中文：[BugFix][Spec Decode] Fail fast when Qwen3.5 SFT 检查点 lacks MTP 权重
  - 原文：[BugFix][Spec Decode] Fail fast when Qwen3.5 SFT checkpoint lacks MTP weights
  - 说明：Supersedes 15373 and fixes 15201. Qwen3.5 检查点 can contain an integrated MTP head under mtp. , but some SFT export workflows save only the language-model backbone while retaining MTP-related 配置. When qwen3 5 mtp is explici
- [PR #15322](https://github.com/vllm-project/vllm-ascend/pull/15322) 已关闭
  - 中文：[Kernel][Model] Integrate FLA 融合 GDN for Qwen3.5/Qwen3.6 on A2/A3/A5
  - 原文：[Kernel][Model] Integrate FLA fused GDN for Qwen3.5/Qwen3.6 on A2/A3/A5
  - 说明：This draft PR integrates the third-party flash-linear-注意力-npu 融合 GDN path for Qwen3.5/Qwen3.6 and generalizes the hardware 路由 from the original A5 implementation to A2, A3, and A5. - Adds semantic hardware 路由 ( get fla gd
- [PR #14238](https://github.com/vllm-project/vllm-ascend/pull/14238) 已关闭
  - 中文：[Model] 支持 text-only Qwen3.5 检查点
  - 原文：[Model] Support text-only Qwen3.5 checkpoints
  - 说明：This PR adds vLLM Ascend 支持 for text-only Qwen3.5-family 检查点 whose Hugging Face architecture is Qwen3 5ForCausalLM or Qwen3 5MoeForCausalLM and whose model type is qwen3 5 text or qwen3 5 moe text . Before this change, these ch
- [PR #13372](https://github.com/vllm-project/vllm-ascend/pull/13372) 已关闭
  - 中文：[BugFix][SpecDecode][Mamba] 修复 DSpark slot mapping and mamba postprocess signature on hybrid targets
  - 原文：[BugFix][SpecDecode][Mamba] Fix DSpark slot mapping and mamba postprocess signature on hybrid targets
  - 说明：Two independent bugs that, together, make DSpark 投机解码 unusable on hybrid Gated-DeltaNet targets (Qwen3.5 / Qwen3.6). Both are Ascend-only and both are invisible on pure-注意力 targets such as Qwen3-8B, which is why CI has
- [PR #10925](https://github.com/vllm-project/vllm-ascend/pull/10925) 已关闭
  - 中文：[Test][Misc] Refactor Qwen3.5 E2E tests to use module-scoped fixtures
  - 说明：This PR refactors the Qwen3.5 E2E tests to use module-scoped pytest fixtures for model runners ( VllmRunner and DPVllmRunner ). This allows reusing the initialized model runners across multiple 测试用例, reducing test execution overhead.

#### 2026-12-16

- [PR #26515](https://github.com/vllm-project/vllm-ascend/pull/26515) 进行中
  - 中文：[Test] Check Qwen3.5 target DCP eligibility and 新增 a multi-NPU reproducer
  - 原文：[Test] Check Qwen3.5 target DCP eligibility and add a multi-NPU reproducer
  - 说明：Refs 13746 (community task pool 9079) and 21737. Qwen3.5 Dense and MoE use GQA in their full-注意力 layers. The current Ascend target validator rejects DCP for these models even if the TP group provides enough KV-head replicas. This chan
- [Issue #24077](https://github.com/vllm-project/vllm-ascend/issues/24077) 已关闭
  - 中文：[Bug][Upstream] MTP aligned_indices Triton 内核 fails TritonToUnstructure MLIR compilation case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py
  - 原文：[Bug][Upstream]: MTP aligned_indices Triton kernel fails TritonToUnstructure MLIR compilation case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py

#### 2026-12-15

- [PR #26321](https://github.com/vllm-project/vllm-ascend/pull/26321) 进行中
  - 中文：[Performance][Qwen3.5] 融合 序列-parallel 注意力 projections on A5
  - 原文：[Performance][Qwen3.5] Fuse sequence-parallel attention projections on A5
  - 说明：Qwen3.5 序列-parallel 预填充 currently runs standalone collectives around 注意力 projections on A5. This PR combines two complementary 优化 on main : 1. 融合 the GDN input AllGather with the QKVZ projection and reuse the ga
- [PR #25757](https://github.com/vllm-project/vllm-ascend/pull/25757) 已关闭
  - 中文：[Feature][P/D] 启用 lookahead hashing for Qwen3.5 MoE MTP1 on vLLM v0.34.0
  - 原文：[Feature][P/D] Enable lookahead hashing for Qwen3.5 MoE MTP1 on vLLM v0.34.0
  - 说明：Depends on 25572. This draft includes its two commits while that PR is open. Review the follow-up alone. With vLLM v0.34.0, MooncakeHybridConnector disables lookahead hashing for the entire P/D connector stack. Enabling it exposes a boundar
- [PR #26288](https://github.com/vllm-project/vllm-ascend/pull/26288) 草稿
  - 中文：[Performance][A3] 减少 Chunk64 GDN 预填充 layout conversions
  - 原文：[Performance][A3] Reduce Chunk64 GDN prefill layout conversions
  - 说明：减少 layout conversions in the A3 Chunk64 GDN 预填充 path for Qwen3.5-397B-like shapes. For contiguous BNSD BF16 Q/K/V with 4 key heads, 16 value heads, head dimension 128 and at least 4096 tokens on average per active 序列, transpos
- [PR #26219](https://github.com/vllm-project/vllm-ascend/pull/26219) 草稿
  - 中文：[Performance][v0.34.0][Attention] 启用 A3 FA3 device tiling for Qwen3.5 DFlash drafts
  - 原文：[Performance][v0.34.0][Attention] Enable A3 FA3 device tiling for Qwen3.5 DFlash drafts
  - 说明：Use FA3's existing device 调度器 with the draft's live lengths and stable per-bucket 元数据. 避免 rebuilding FIA 元数据 on FULL replay. Keep the target backend unchanged. The second commit protects the 2048-token causal window from
- [PR #26218](https://github.com/vllm-project/vllm-ascend/pull/26218) 草稿
  - 中文：[BugFix][v0.34.0][SpecDecode] 对齐 standalone Qwen DFlash FC 权重 with QuaRot targets
  - 原文：[BugFix][v0.34.0][SpecDecode] Align standalone Qwen DFlash FC weights with QuaRot targets
  - 说明：Qwen3.5 targets using QuaRot pass rotated auxiliary hidden states to the ordinary Qwen DFlash draft. A standalone draft with its own embedding and LM head can lack a post-processing hook. Its projection then consumes the wrong basis. Fold t
- [Issue #23210](https://github.com/vllm-project/vllm-ascend/issues/23210) 已关闭
  - 中文：[Bug] Recurrent degeneration loops (answer-repetition / two-token cycles) in Qwen3.5-122B-A10B long-form generation on Ascend 910C, ~1.6% of samples
  - 原文：[Bug]: Recurrent degeneration loops (answer-repetition / two-token cycles) in Qwen3.5-122B-A10B long-form generation on Ascend 910C, ~1.6% of samples
- [Issue #21366](https://github.com/vllm-project/vllm-ascend/issues/21366) 已关闭
  - 中文：GDN (Qwen3.5/linear-注意力) 解码 内核 dominate step time at small batch on Ascend 950DT: RecurrentGatedDeltaRule ~180us/layer plus multi-ms stable argsort/cumsum in gdn_attn_builder
  - 原文：GDN (Qwen3.5/linear-attention) decode kernels dominate step time at small batch on Ascend 950DT: RecurrentGatedDeltaRule ~180us/layer plus multi-ms stable argsort/cumsum in gdn_attn_builder
  - 说明：Environment - vLLM-Ascend: v0.30.0-a5 image (CANN 9.2.1, torch npu 2.10.0.post7) - Hardware: Ascend 950DT (8x96GB HBM) - Model: Qwen3.8-27B w8a8c8-mxfp8 (hybrid: 48x GDN/linear-注意力 layers + 16x full 注意力), MTP spec 解码 k=3, DP
- [PR #26161](https://github.com/vllm-project/vllm-ascend/pull/26161) 进行中
  - 中文：[BugFix][KV Transfer] Preserve hybrid 检查点 across partial AscendStore loads
  - 原文：[BugFix][KV Transfer] Preserve hybrid checkpoints across partial AscendStore loads
  - 说明：Depends on 26078. Compare the two branches to review the changes specific to this PR. For a 1,281-token Qwen3.5 prompt with MTP1 and a 128-token 前缀 match unit, the reusable boundary is 1,280. The previous layerwise path 恢复 only 1,
- [PR #22160](https://github.com/vllm-project/vllm-ascend/pull/22160) 已关闭
  - 中文：[Refactor][MRV2] Reuse upstream KV allocation for Qwen3.5 hybrid 缓存
  - 原文：[Refactor][MRV2] Reuse upstream KV allocation for Qwen3.5 hybrid cache
  - 说明：Reuse the vLLM v0.33.0 KV-缓存 allocator for Qwen3.5-style FullAttention/GDN hybrid models in MRV2. The upstream allocator places complete manager pages in the 共享 backing allocation. Ascend then splits those pages into K/V 内核-block

#### 2026-12-14

- [PR #26142](https://github.com/vllm-project/vllm-ascend/pull/26142) 草稿
  - 中文：[Performance][v0.34.0][Qwen3.5] 融合 注意力 output projection and ReduceScatter on A5
  - 原文：[Performance][v0.34.0][Qwen3.5] Fuse attention output projection and ReduceScatter on A5
  - 说明：Use the existing SequenceParallelMMReduceScatterOp for compatible GDN and full 注意力 projections, including eligible MTP layers. Transfer ownership of the reduction only after the static checks pass. Both 运行时 paths produce a token s
- [PR #26139](https://github.com/vllm-project/vllm-ascend/pull/26139) 草稿
  - 中文：[Performance][v0.34.0][Qwen3.5] 融合 GDN AllGather and QKVZ projection on A5
  - 原文：[Performance][v0.34.0][Qwen3.5] Fuse GDN AllGather and QKVZ projection on A5
  - 说明：Gathering the SP shard and then projecting QKVZ serializes 通信 and compute. Use the CCU AllGatherMatMul result for QKVZ and pass the gathered tensor to the existing BA projection. The decoder skips the standalone gather only on a
- [PR #26089](https://github.com/vllm-project/vllm-ascend/pull/26089) 进行中
  - 中文：[Doc][v0.34.0][KV Pool] Mark Qwen3.5 MemCache pool 支持
  - 原文：[Doc][v0.34.0][KV Pool] Mark Qwen3.5 MemCache pool support
  - 说明：Marks all three MemCache KV 池化 modes (layerwise, non-layerwise, and SSD) as supported on 950DT Products and experimental on A2/A3, and removes the contradictory validation-only warnings from the deployment guide. Does this PR introduce
- [PR #26088](https://github.com/vllm-project/vllm-ascend/pull/26088) 进行中
  - 中文：[Doc][KV Pool] 更新 Qwen3.5 和 Qwen3.6 支持矩阵
  - 原文：[Doc][KV Pool] Update Qwen3.5 and Qwen3.6 support matrix
  - 说明：Marks all three MemCache KV 池化 modes (layerwise, non-layerwise, and SSD) as supported on 950DT Products and A3, and removes the contradictory validation-only warnings from the deployment guide. Also 更新 Qwen3.6-35B-A3B on A3 and 95
- [PR #26078](https://github.com/vllm-project/vllm-ascend/pull/26078) 进行中
  - 中文：[Feature][KV Transfer] Keep MTP lookahead hashes consistent across P/D and KV pools
  - 说明：Follow-up to 23957. This is a broader alternative to 25757, which gates 支持 on one Qwen3.5 MoE MTP1 配置. The two PRs 重叠 and should be reviewed as alternatives. This change also includes the hybrid page-stride 修复 from 255

### Qwen3.6

#### 2026-12-30

- [PR #28787](https://github.com/vllm-project/vllm-ascend/pull/28787) 已合并
  - 中文：[Doc][Recipe] Standardize Qwen3 and Qwen3.6 overlay labels, descriptions and runbooks
  - 说明：Consolidates 28794 into this PR on main at 2793153. Standardizes the Qwen3.6 Ascend overlay 元数据 with the other Qwen families: - Replace verbose variant descriptions with short standardized descriptions linking the ModelScope 检查点
- [PR #29422](https://github.com/vllm-project/vllm-ascend/pull/29422) 已合并
  - 中文：[Doc] 修复 untranslated zh-CN content in Qwen3.5/Qwen3.6 model tutorials
  - 原文：[Doc] Fix untranslated zh-CN content in Qwen3.5/Qwen3.6 model tutorials
  - 说明：Qwen3.5-27B-Qwen3.6-27B: fill the empty msgstr of the Atlas 800I A3/A2 parameter list and sync the 950DT entry with the current source (KV 缓存 - KV 缓存, whitelists - allowlists), so both tabs of section 5.1 render in Chinese again. -

#### 2026-12-29

- [Issue #28493](https://github.com/vllm-project/vllm-ascend/issues/28493) 已关闭
  - 中文：[Performance] Qwen3.6-35B-A3B A2 2-Card PD Colocated: Low Performance with Original Recipe — --max-num-batched-tokens Should Be 16384
  - 说明：Proposal to 改进 performance Summary Qwen3.6-35B-A3B (W8A8) deployed on Atlas 800 A2 (2 NPUs) in the PD colocated (mixed 预填充/解码) scenario with the original recipe has low inference performance. The recipe is configured with a too
- [PR #29159](https://github.com/vllm-project/vllm-ascend/pull/29159) 已合并
  - 中文：[Doc][Recipe] 恢复 Ascend A2 W8A8 preset and use 16384 batched tokens for Qwen3.6-35B-A3B
  - 原文：[Doc][Recipe] Restore Ascend A2 W8A8 preset and use 16384 batched tokens for Qwen3.6-35B-A3B
  - 说明：Summary - 恢复 Ascend 910B (A2) W8A8 variant, image 配置, and deployment guide for Qwen/Qwen3.6-35B-A3B. - 新增 the ascend 910b measured preset with --max-num-batched-tokens 16384 . - Set ASCEND RT 可见 DEVICES=0,1 in the A2 p
- [PR #29299](https://github.com/vllm-project/vllm-ascend/pull/29299) 草稿
  - 中文：[BugFix][v0.34.0] Bump RoPE compile 缓存 generation to invalidate stale AOT graphs
  - 原文：[BugFix][v0.34.0] Bump RoPE compile cache generation to invalidate stale AOT graphs
  - 说明：Follow-up to 29117 / 29211. 29211 gated the RoPE verification headroom to the active verification-capacity path. That 修复 the original Qwen3.6 MTP failure, but a subsequent 夜间 still failed with the opposite shape mismatch: The reason
- [Issue #29261](https://github.com/vllm-project/vllm-ascend/issues/29261) 进行中
  - 中文：[Recipe] Qwen3.6-35B-A3B Ascend 910B (A2) recipe is missing A2 PD disaggregation and A2 PD pooled (MemCache) presets
  - 原文：[Recipe]: Qwen3.6-35B-A3B Ascend 910B (A2) recipe is missing A2 PD disaggregation and A2 PD pooled (MemCache) presets
  - 说明：On the Qwen3.6-35B-A3B Ascend 910B (Atlas 800I A2) recipe page, only the single-node TP2 + EP preset is provided. The recipe is missing: 1. an A2 (Ascend 910B) PD disaggregation preset, using the verified A2 topology of 4 independent Prefil
- [PR #29144](https://github.com/vllm-project/vllm-ascend/pull/29144) 草稿
  - 中文：[Performance][A5] Consolidate Qwen3.6 K7 TileLang recovery with 前缀-缓存 SIMD commit
  - 原文：[Performance][A5] Consolidate Qwen3.6 K7 TileLang recovery with prefix-cache SIMD commit
  - 说明：Qwen3.6-35B target verification on Ascend 950DT can process the current token and seven DFlash2 drafts in one W8 window. Compatible BF16 caches now use SIMD Commit with 前缀缓存 either 启用 or disabled. This standalone draft consol

#### 2026-12-28

- [PR #29111](https://github.com/vllm-project/vllm-ascend/pull/29111) 草稿
  - 中文：[Performance][Ops] Precompute Gemma RMSNorm scales for both Ascend 950 inference paths
  - 说明：Purpose. On Ascend 950, both standalone and residual Gemma RMSNorm launch an elementwise 新增 for the same 1 + 权重 at every 解码 step. A profile of Qwen3.6-35B showed 96 such launches per rank per step for the 2,048-element 权重. Imp
- [PR #29064](https://github.com/vllm-project/vllm-ascend/pull/29064) 进行中
  - 中文：[CI] 新增 夜间 Qwen3.6-35B-w4a8c8-A3-560t
  - 原文：[CI]add nightly Qwen3.6-35B-w4a8c8-A3-560t
  - 说明：<!-- BEFORE SUBMITTING, PLEASE READ -- This PR Qwen3.6-35B perf on A3,we need test them daily. <!-- - Please clarify what changes you are proposing. The purpose of this section is to outline the changes an
- [PR #27439](https://github.com/vllm-project/vllm-ascend/pull/27439) 已关闭
  - 中文：[CI] 新增 夜间 Qwen3.6-35B-A3B-w8a8c8-mxfp8-PD
  - 原文：[CI] add nightly Qwen3.6-35B-A3B-w8a8c8-mxfp8-PD
  - 说明：[] This PR Qwen3.5-36B perf cases on A5,we need test them daily. No by the running the test --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boun
- [PR #29037](https://github.com/vllm-project/vllm-ascend/pull/29037) 进行中
  - 中文：[Performance][KV Cache] Isolate Qwen3.6 DSpark draft blocks and compact hybrid KV pages
  - 说明：On Qwen3.6-35B-A3B with INT8 QFA and GDN states, a 128-token BF16 DSpark draft block can occupy an entire target slot. Most of that space goes to padding. This change gives the draft sliding window two optional ways to use less KV space whi
- [PR #28965](https://github.com/vllm-project/vllm-ascend/pull/28965) 草稿
  - 中文：[Feature][A5] 支持 seven DFlash2 drafts with Qwen3.6-35B BF16 TileLang RecoverSSM
  - 原文：[Feature][A5] Support seven DFlash2 drafts with Qwen3.6-35B BF16 TileLang RecoverSSM
  - 说明：This independent draft carries the Qwen3.6-35B BF16 work from 27162 onto e514d3c and adds eight-position target verification. It can be tested directly without stacking another patch. The original PR stays unchanged. Commit b0d87ae contains
- [PR #28929](https://github.com/vllm-project/vllm-ascend/pull/28929) 草稿
  - 中文：[Performance][A5] Accelerate Qwen3.6-35B MTP3 解码 with MegaGDN V4
  - 原文：[Performance][A5] Accelerate Qwen3.6-35B MTP3 decode with MegaGDN V4
  - 说明：Stacked on 27162. This draft includes its BF16 TileLang RecoverSSM prerequisite at 5dbade27f and resolves a warmup test conflict with main (275cb8061). Review the V4 change alone. Please hold 合并 until the prerequisite lands. Maintainer h

#### 2026-12-27

- [PR #26884](https://github.com/vllm-project/vllm-ascend/pull/26884) 已关闭
  - 中文：[Test][配方] 在两个 A2 预设上覆盖 Qwen3.6-27B 推测性解码
  - 原文：[Test][Recipe] Cover Qwen3.6-27B speculative decoding on both A2 presets
  - 说明：Adds 回退 coverage for the Spec 解码 issue in 26852. The previous overlay allowed the A2 page to show Spec 解码 as 启用 while the generated command omitted --投机-配置 . 23443 修复 the preset on main. This PR now

#### 2026-12-26

- [PR #28752](https://github.com/vllm-project/vllm-ascend/pull/28752) 进行中
  - 中文：[Doc][Recipe] 恢复 A2 W8A8 measured preset for Qwen3.6-35B-A3B
  - 原文：[Doc][Recipe] Restore A2 W8A8 measured preset for Qwen3.6-35B-A3B
  - 说明：恢复 the ascend 910b measured preset ("Measured 配置 - single-node TP2 + EP (MTP)") for Qwen/Qwen3.6-35B-A3B and the Ascend 910B 支持 that was 移除 with it in 28281. This reverts the Qwen3.6-35B-A3B part of 28281 and keeps the re
- [Issue #16092](https://github.com/vllm-project/vllm-ascend/issues/16092) 已关闭
  - 中文：[Doc] Feedback for `/zh-cn/main/tutorials/models/Qwen3.6-35B-A3B.html`
  - 原文：[Doc]: Feedback for `/zh-cn/main/tutorials/models/Qwen3.6-35B-A3B.html`
  - 说明：📚 The doc issue 这个35B的要8卡才能跑吗，太牛了 Suggest a potential alternative/修复 No response
- [PR #27602](https://github.com/vllm-project/vllm-ascend/pull/27602) 已合并
  - 中文：[Doc] Clarify Qwen3.6-35B-A3B hardware requirements and NPU allocation
  - 说明：Clarify that the hardware requirements table in the Qwen3.6-35B-A3B tutorial lists compatible node types, not the number of NPUs that a deployment must occupy. - State that the A2/A3 W8A8 example uses 2 NPUs with TP=2 and DP=1, and the 950D
- [Issue #14989](https://github.com/vllm-project/vllm-ascend/issues/14989) 已关闭
  - 中文：[Doc] Feedback for `/zh-cn/latest/tutorials/models/Qwen3.5-27B-Qwen3.6-27B.html`
  - 原文：[Doc]: Feedback for `/zh-cn/latest/tutorials/models/Qwen3.5-27B-Qwen3.6-27B.html`
  - 说明：📚 The doc issue 容器端口号错误 Suggest a potential alternative/修复 No response
- [Issue #12907](https://github.com/vllm-project/vllm-ascend/issues/12907) 已关闭
  - 中文：[Doc] Qwen3.6-27B-W8A8 example fails with float16 on Ascend 910B4-1
  - 原文：[Doc]: Qwen3.6-27B-W8A8 example fails with float16 on Ascend 910B4-1
  - 说明：📚 The doc issue The launch example in /en/latest/tutorials/models/Qwen3.5-27B-Qwen3.6-27B.html uses: When starting Eco-Tech/Qwen3.6-27B-w8a8, the model 权重 and MTP draft model load successfully, but engine initialization fails during t
- [PR #27681](https://github.com/vllm-project/vllm-ascend/pull/27681) 已合并
  - 中文：[Doc] Use BF16 mamba 缓存 dtype and clarify 310P-only FP16 guidance
  - 原文：[Doc] Use BF16 mamba cache dtype and clarify 310P-only FP16 guidance
  - 说明：Clarify the Qwen3.5-27B/Qwen3.6-27B W8A8 deployment guidance for Atlas 800I A2/A3 versus Atlas 300I Duo (310P), addressing the FP16 failure reported in 12907: - Explicitly 新增 --mamba-ssm-缓存-dtype bfloat16 to both A2/A3 W8A8 startup comm
- [PR #28548](https://github.com/vllm-project/vllm-ascend/pull/28548) 草稿
  - 中文：[Feature] 新增 ReplaySSM standard 解码 operators on Ascend A3
  - 原文：[Feature]Add ReplaySSM standard decode operators on Ascend A3
  - 说明：RFC: 28547 (related: 19987, 20485, 21753) Part 1/4 of the Qwen3.5 / Qwen3.6 / Qwen4 Gated DeltaNet (GDN) Periodic-检查点 ReplaySSM series on Ascend (incorporating full PR 1 operator implementation + four rounds of Ascend A3 hardware-g

#### 2026-12-25

- [PR #28499](https://github.com/vllm-project/vllm-ascend/pull/28499) 进行中
  - 中文：[Feature][A3] Run Qwen3.6-35B TP1 MegaGDN 解码 with 共享 RecoverSSM buffers
  - 原文：[Feature][A3] Run Qwen3.6-35B TP1 MegaGDN decode with shared RecoverSSM buffers
  - 说明：启用 FlashInfer MegaGDN for pure 投机 解码 on Ascend A3 with Qwen3.6-35B at TP1. The 融合 内核 covers both projections and the recurrent 更新, so the existing GDN core-only operator cannot call it directly. - Select the flat
- [PR #28457](https://github.com/vllm-project/vllm-ascend/pull/28457) 进行中
  - 中文：[Feature][MoE] 支持 BF16 expert 卸载 on a single Ascend A2 device
  - 原文：[Feature][MoE] Support BF16 expert offload on a single Ascend A2 device
  - 说明：Related to 27275. Routed expert 权重 alone occupy 60 GiB for Qwen3.6-35B-A3B in BF16. On a 64 GiB 910B2, that leaves little room for the remaining 权重, 缓存 and 运行时 buffers, although each token selects only eight of the 256 rout
- [PR #28370](https://github.com/vllm-project/vllm-ascend/pull/28370) 进行中
  - 中文：[Performance][A3] 融合 INT8 QFA 量化 and paged 缓存 writes for 16Q/2KV
  - 原文：[Performance][A3] Fuse INT8 QFA quantization and paged cache writes for 16Q/2KV
  - 说明：融合 dynamic Q/K 量化, calibrated V 量化 and paged 缓存 writes for Qwen3.6-35B on A3. The native path handles BF16 解码 and 投机 verification with 16 query heads, 2 local KV heads, head size 256, 128-token pages an
- [PR #28363](https://github.com/vllm-project/vllm-ascend/pull/28363) 草稿
  - 中文：[Feature] 启用 FlashInfer Mega GDN 投机 解码 for Qwen3.6-35B TP1 on Ascend A3
  - 原文：[Feature] Enable FlashInfer Mega GDN speculative decode for Qwen3.6-35B TP1 on Ascend A3
  - 说明：启用 FlashInfer Mega GDN for pure 投机 解码 on Ascend A3 with Qwen3.6-35B, TP1 and RecoverSSM. Set 启用 mega gdn 解码 in the additional 配置 and install an A3 FlashInfer wheel providing flashinfer.qwen.mega gdn 解码 . The

#### 2026-12-24

- [PR #28236](https://github.com/vllm-project/vllm-ascend/pull/28236) 已关闭
  - 中文：新增 夜间 Qwen3.6-35B-A3B-w4a8c8-A3
  - 原文：add nightly Qwen3.6-35B-A3B-w4a8c8-A3
  - 说明：[] The PR Qwen3.6-35B perf cases on A3,we need test them daily. No by the running the test --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves bound
- [PR #28242](https://github.com/vllm-project/vllm-ascend/pull/28242) 已关闭
  - 中文：[CI] 新增 夜间 Qwen3.6_35B_w4a8c8
  - 原文：[CI] add nightly Qwen3.6_35B_w4a8c8
  - 说明：[] This PR Qwen3.6-35B perf cases on A3,we need test them daily. No by the running the test --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boun
- [PR #28250](https://github.com/vllm-project/vllm-ascend/pull/28250) 进行中
  - 中文：[CI] 新增 夜间 Qwen3.6-35B-w4a8c8-A3
  - 原文：[CI]add nightly Qwen3.6-35B-w4a8c8-A3
  - 说明：[] This PR Qwen3.5-27B perf cases on A3,we need test them daily. No by the running the test --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boun
- [PR #28098](https://github.com/vllm-project/vllm-ascend/pull/28098) 进行中
  - 中文：[Performance][KV Pool] Inject shared_prefix_boundary on hybrid Mamba AscendStore lookup
  - 说明：On hybrid FullAttention + Mamba/GDN models (such as Qwen3.5 / Qwen3.6 with mamba 缓存 mode="对齐" and AscendStoreConnector ), vllm ascend/ops/gdn 检查点.py disables internal GDN checkpointing whenever KV transfer is active and relies

#### 2026-12-23

- [PR #27935](https://github.com/vllm-project/vllm-ascend/pull/27935) 进行中
  - 中文：[Performance][A3] 优化 Qwen3.6-35B 投机解码 with RecoverSSM and INT8 QFA
  - 原文：[Performance][A3] Optimize Qwen3.6-35B speculative decoding with RecoverSSM and INT8 QFA
  - 说明：This PR adapts the 投机解码 work in vllm-project/vllm-ascend 26937 by @q664171689 for Qwen3.6-35B on Atlas A3. This PR targets main . The original development baseline was release commit 670bb2c . - Commit aligned GDN 检查点
- [PR #27873](https://github.com/vllm-project/vllm-ascend/pull/27873) 已合并
  - 中文：[Doc][Recipe] Use ModelScope for Qwen3.6 A3 MemCache and 移除 W8A8 PD presets
  - 原文：[Doc][Recipe] Use ModelScope for Qwen3.6 A3 MemCache and remove W8A8 PD presets
  - 说明：The A3 W4A8C8 MemCache preset overrides the variant's ModelScope ID with a 修复 path under /mnt/权重 . 移除 pd launch.model path and the 权重 DIR bind mount so 预填充 and 解码 both use Eco-Tech/Qwen3.6-35B-A3B-w4a8c8 and share th
- [PR #27874](https://github.com/vllm-project/vllm-ascend/pull/27874) 进行中
  - 中文：[Test] 新增 Qwen3.6-35B-A3B BF16 A3-560T 精度 and performance case
  - 原文：[Test] Add Qwen3.6-35B-A3B BF16 A3-560T accuracy and performance case
  - 说明：新增 Qwen3.6-35B-A3B BF16 精度 and performance coverage to the A3-560T single-node 夜间 matrix, following the structure of 26951. Case: Qwen3.6-35B-A3B-BF16-A3 (registered under a3-560t/single node ) - Model: Qwen/Qwen3.6-35B-A3B (BF1
- [PR #27716](https://github.com/vllm-project/vllm-ascend/pull/27716) 已合并
  - 中文：[Doc][Recipe] Use four independent Prefills and one DP2 解码 for Qwen3.6 A3 W4A8C8
  - 原文：[Doc][Recipe] Use four independent Prefills and one DP2 Decode for Qwen3.6 A3 W4A8C8
  - 说明：The A3 W4A8C8 PD selection falls back to TP16 on each side with NIXL. This adds a default preset for that combination only. - Start four independent TP1/DP1 预填充 instances on dies 0–3, each with its own engine ID, HTTP port (8100–8103) a

#### 2026-12-22

- [PR #27753](https://github.com/vllm-project/vllm-ascend/pull/27753) 进行中
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 对齐 Qwen3.6 PD launcher environment settings (from #27752)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Align Qwen3.6 PD launcher environment settings (from #27752)
  - 说明：Backport 27752 to releases/v0.34.0 . 对齐 the Qwen3.6-35B-A3B 预填充 and 解码 launchers in Sections 5.2 and 5.3 by exporting VLLM SERVER DEV MODE=1 and VLLM USE FASTOKENS=1 . The pooled 950DT instructions retain both settings from the S
- [PR #27752](https://github.com/vllm-project/vllm-ascend/pull/27752) 进行中
  - 中文：[Doc] 对齐 Qwen3.6 PD launcher environment settings
  - 原文：[Doc] Align Qwen3.6 PD launcher environment settings
  - 说明：Set VLLM SERVER DEV MODE=1 and VLLM USE FASTOKENS=1 in the 预填充 and 解码 launchers in the Qwen3.6-35B-A3B PD and pooled PD examples. The A2 launchers already export both variables. The pooled 950DT instructions now explicitly retain th
- [PR #27630](https://github.com/vllm-project/vllm-ascend/pull/27630) 已合并
  - 中文：[Doc] Set Qwen3.6 950DT MemCache DRAM to 128GB
  - 说明：更新 the Qwen3.6-35B-A3B 950DT MemCache PD example and matching recipe preset to allocate 128GB of host DRAM per LocalService instance. 对齐 the explanatory text with the 配置. No —
- [PR #27631](https://github.com/vllm-project/vllm-ascend/pull/27631) 已合并
  - 中文：[Doc][v0.34.0] Set Qwen3.6 950DT MemCache DRAM to 128GB
  - 说明：更新 the Qwen3.6-35B-A3B 950DT MemCache PD example to allocate 128GB of host DRAM per LocalService instance. 对齐 the explanatory text with the 配置. No — this changes only a docume
- [PR #27656](https://github.com/vllm-project/vllm-ascend/pull/27656) 进行中
  - 中文：[CI] Isolate vLLM caches by default for 夜间 and 每周 single-node tests
  - 原文：[CI] Isolate vLLM caches by default for nightly and weekly single-node tests
  - 说明：A 夜间 run can pick up a stale compiled graph from a 共享 vLLM 缓存 and fail during engine warmup. A Qwen3.6-27B run showed the failure mode with ValueError: too many values to unpack (expected 24) . - Default isolate vllm 缓存 to tr
- [PR #27629](https://github.com/vllm-project/vllm-ascend/pull/27629) 草稿
  - 中文：[Doc][Recipes] 移除 privileged mode from Ascend model container examples
  - 原文：[Doc][Recipes] Remove privileged mode from Ascend model container examples
  - 说明：The Qwen3.6 and Qwen4 tutorials still started some containers with --privileged , and the Qwen3.8 guide suggested enabling it to write host 内核 settings. - Drop the flag from the Qwen3.6 A3 and 950DT commands and the Qwen4 950DT command.

#### 2026-12-21

- [PR #27359](https://github.com/vllm-project/vllm-ascend/pull/27359) 进行中
  - 中文：[CI] 新增 夜间 Qwen3.6_35B_w8a8c8
  - 原文：[CI] add nightly Qwen3.6_35B_w8a8c8
  - 说明：This PR Qwen3.6-35B perf cases on A3,we need test them daily. No - vLLM main:
- [PR #26708](https://github.com/vllm-project/vllm-ascend/pull/26708) 已关闭
  - 中文：[CI] 新增 夜间 Qwen3.6_35B_w8a8c8
  - 原文：[CI] add nightly Qwen3.6_35B_w8a8c8
  - 说明：[] This PR Qwen3.6 35B perf cases on A5,we need test them daily. NO by the running the test. --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves bou

#### 2026-12-20

- [Issue #27318](https://github.com/vllm-project/vllm-ascend/issues/27318) 进行中
  - 中文：[Bug][0.35.0rc1] Qwen3.6-27B W8A8C8 fails to start on A5 due to ops-transformer tiling-sinking incompatibility
  - 说明：The qwen3.6-27B-w8a8c8-A5 夜间用例 fails to start. The service fails during startup warmup in the C8/MXFP8 quantized 注意力 path, before 服务 requests. Reproduction 配置 - CI case: tests/SIT/cases/models/configs/Qwen/qwen
- [Issue #27275](https://github.com/vllm-project/vllm-ascend/issues/27275) 进行中
  - 中文：[RFC]：将 MoE 专家权重卸载扩展到单台 Ascend 910B (A2) 上的 BF16
  - 原文：[RFC]: Extend MoE expert weight offload to BF16 on a single Ascend 910B (A2)
  - 说明：Motivation. Would the community be open to extending 21476 and 18604 to unquantized BF16 on a single 910B , starting with Qwen3.6-35B-A3B on a 64 GiB 910B2? I propose keeping routed expert 权重 in pinned CPU 显存 and running all expert

#### 2026-12-19

- [PR #27051](https://github.com/vllm-project/vllm-ascend/pull/27051) 已合并
  - 中文：[Ops][Feature] 为 Qwen/Qwen3.6-35B-A3B 添加 Ascend 覆盖层
  - 原文：[Ops][Feature] Add Ascend overlay for Qwen/Qwen3.6-35B-A3B
  - 说明：新增 the Huawei Ascend hardware overlay for Qwen/Qwen3.6-35B-A3B under recipes/overlays/ , carrying the NPU-specific launch arguments, environment, image pin and strategy 支持 captured from a live vLLM-Ascend deployment. Does this PR intr
- [PR #27086](https://github.com/vllm-project/vllm-ascend/pull/27086) 已合并
  - 中文：[Doc][v0.34.0] 为 Qwen3.6-35B-A3B 添加 A2 系列部署示例
  - 原文：[Doc][v0.34.0] Add A2 Series deployment examples for Qwen3.6-35B-A3B
  - 说明：新增 the Atlas 800I A2 Series deployment examples to the Qwen3.6-35B-A3B tutorial in docs/source/tutorials/models/Qwen3.6-35B-A3B.md . - Section 4.1: the "A2 Series" container tab now requests two NPUs ( ASCEND 可见 DEVICES=0,1 ) instead

#### 2026-12-18

- [PR #27085](https://github.com/vllm-project/vllm-ascend/pull/27085) 进行中
  - 中文：[Doc] 为 Qwen3.6-35B-A3B 添加 A2 系列部署示例
  - 原文：[Doc] Add A2 Series deployment examples for Qwen3.6-35B-A3B
  - 说明：新增 the Atlas 800I A2 Series deployment examples to the Qwen3.6-35B-A3B tutorial in docs/source/tutorials/models/Qwen3.6-35B-A3B.md . - Section 4.1: the "A2 Series" container tab now requests two NPUs ( ASCEND 可见 DEVICES=0,1 ) instead
- [PR #27022](https://github.com/vllm-project/vllm-ascend/pull/27022) 草稿
  - 中文：[Performance][注意] Fuse Qwen C8 在 Ascend 950 上针对 TP1 和 TP2 的全注意力机制
  - 原文：[Performance][Attention] Fuse Qwen C8 full attention on Ascend 950 for TP1 and TP2
  - 说明：Opt in with --additional-配置 '{"ascend fusion 配置":{"qwen c8 full 注意力":true}}' on Qwen3.6-35B with MXFP8 KV 缓存. This is an experimental Ascend 950 path for BF16, D=256, 512-token PA NZ pages and rank-local (Q, KV) head counts
- [PR #26479](https://github.com/vllm-project/vllm-ascend/pull/26479) 已合并
  - 中文：[Doc] 更新 Qwen3.6 950DT PD 服务 配置
  - 原文：[Doc] Update Qwen3.6 950DT PD serving configuration
  - 说明：The Qwen3.6-35B-A3B tutorial documents 预填充/解码 disaggregation on two NPUs of one 950DT host. - The 950DT Docker example uses two containers on one host, with separate 预填充 and 解码 services, the versioned A5 image, and the requi
- [PR #26642](https://github.com/vllm-project/vllm-ascend/pull/26642) 已合并
  - 中文：[Doc][配方] 更新 Qwen3.6 950DT PD 预设
  - 原文：[Doc][Recipe] Update Qwen3.6 950DT PD preset
  - 说明：The Qwen3.6-35B-A3B recipe includes a 950DT one-host 预填充/解码 preset. 预填充 uses NPU 0 and 解码 uses NPU 1, each with TP=1 and DP=1, with MooncakeConnectorV2 for KV transfer. - The preset supports W8A8 MXFP8 and W8A8C8 MXFP8 weigh
- [PR #26480](https://github.com/vllm-project/vllm-ascend/pull/26480) 已合并
  - 中文：[Doc] 更新 Qwen3.6 950DT PD 服务 配置 in v0.34.0
  - 原文：[Doc] Update Qwen3.6 950DT PD serving configuration in v0.34.0
  - 说明：The Qwen3.6-35B-A3B tutorial on releases/v0.34.0 documents 预填充/解码 disaggregation on two NPUs of one 950DT host. - The 950DT Docker example uses two containers on one host, with separate 预填充 and 解码 services, the versioned A5
- [PR #26902](https://github.com/vllm-project/vllm-ascend/pull/26902) 已关闭
  - 中文：[Doc][配方] 将 Qwen3.6 950DT PD 配方回溯移植到 v0.34.0
  - 原文：[Doc][Recipe] Backport Qwen3.6 950DT PD recipes to v0.34.0
  - 说明：Backports the Qwen3.6-35B-A3B v0.34 recipe overlay to releases/v0.34.0 . The release overlay still used older image and model defaults and did not contain PD presets. - Adds 950DT one-host direct 1P1D and MemCache presets for W8A8 MXFP8 and
- [PR #23443](https://github.com/vllm-project/vllm-ascend/pull/23443) 已合并
  - 中文：[Doc][方案] 教程中关于在 A2、A3 和 950DT 上部署 Qwen3.6-27B 的内容
  - 原文：[Doc][Recipe] Cover Qwen3.6-27B on A2, A3 and 950DT from the tutorial
  - 说明：Extends the Qwen3.6-27B Ascend overlay to the full tutorial coverage, mirroring the Qwen3.8-27B recipe from 25853, following the official Qwen3.5-27B & Qwen3.6-27B tutorial (v0.34.0rc): - Lanes : A2/A3 serve Eco-Tech/Qwen3.6-27B-w8a8 and 95

#### 2026-12-17

- [Issue #26853](https://github.com/vllm-project/vllm-ascend/issues/26853) 进行中
  - 中文：[Bug][配方] Qwen3.6-35B-A3B Ascend 配方界面问题：无效 Variant、配方指南与文档的 Preset/Variant 不一致、多项可选配置未置灰
  - 原文：[Bug][Recipe] Qwen3.6-35B-A3B Ascend recipe 界面问题：无效 Variant、recipe guide 与文档的 Preset/Variant 不一致、多项可选配置未置灰
  - 说明：问题概述 在 vLLM Recipe 页面（Ascend 硬件）上检视 Qwen3.6-35B-A3B recipe（ recipes/overlays/Qwen/Qwen3.6-35B-A3B.yaml ），发现以下 3 个问题。截图均来自 Recipe 界面。 1. 显示了不支持的 Variant 显示了不支持的 Variant。 2. recipe guide 与文档的 Preset / Variant 不一致 1）recipe guide 只有 1 个 Preset，
- [Issue #26852](https://github.com/vllm-project/vllm-ascend/issues/26852) 进行中
  - 中文：[Bug][配方] Qwen3.6-27B Ascend 配方界面问题：无效 Variant、Spec Decoding 不生效、多项可选配置未置灰
  - 原文：[Bug][Recipe] Qwen3.6-27B Ascend recipe 界面问题：无效 Variant、Spec Decoding 不生效、多项可选配置未置灰
  - 说明：FEATURES：Spec 解码 实测选择后不生效。 3. 共性问题同 Qwen3-1.7B 共性问题同 Qwen3-1.7B：KV 卸载、FRONTEND、ADVANCED 可选，多节点模式，LMCache。 （原检视表该项无截图。）
- [PR #26828](https://github.com/vllm-project/vllm-ascend/pull/26828) 进行中
  - 中文：[Doc][v0.34.0] 文档 Qwen3.6 A3 PD，包含两个预填充实例和外部 DP2
  - 原文：[Doc][v0.34.0] Document Qwen3.6 A3 PD with two Prefill instances and external DP2
  - 说明：更新 the English Qwen3.6-35B-A3B tutorial on releases/v0.34.0 : - Section 4.1 explains how to 初始化 CANN and ATB in each 服务 shell before validating the installation. - Section 5.2 combines the A3 Series and 950DT Products PD ex
- [PR #26127](https://github.com/vllm-project/vllm-ascend/pull/26127) 已合并
  - 中文：[CI] Set a 300s default HCCL timeout for five DeepSeek V4 and Qwen3.6 投机 test files
  - 原文：[CI] Set a 300s default HCCL timeout for five DeepSeek V4 and Qwen3.6 speculative test files
  - 说明：In a failed A3 four-card run, pytest reported four failures at 11:15:07 UTC. TP3 and TP2 logged notify wait timeout with timeout=1836s at 11:43:11 and 11:43:20. The test group ended at 11:43:46, 28m39s after the pytest summary. Apply pytest
- [PR #26623](https://github.com/vllm-project/vllm-ascend/pull/26623) 已合并
  - 中文：[Doc][Recipe] 新增 Qwen3.6-35B-A3B W4A8C8 on A3
  - 原文：[Doc][Recipe] Add Qwen3.6-35B-A3B W4A8C8 on A3
  - 说明：Forward-ports the Qwen3.6-35B-A3B recipe changes from 26580 to main. - Adds the Atlas A3 W4A8C8 检查点 with TP1 and INT8 KV 缓存, including instructions for a mounted 检查点. - Marks the 950DT recipe status verified as in 26580 and
- [PR #15322](https://github.com/vllm-project/vllm-ascend/pull/15322) 已关闭
  - 中文：[Kernel][Model] Integrate FLA 融合 GDN for Qwen3.5/Qwen3.6 on A2/A3/A5
  - 原文：[Kernel][Model] Integrate FLA fused GDN for Qwen3.5/Qwen3.6 on A2/A3/A5
  - 说明：This draft PR integrates the third-party flash-linear-注意力-npu 融合 GDN path for Qwen3.5/Qwen3.6 and generalizes the hardware 路由 from the original A5 implementation to A2, A3, and A5. - Adds semantic hardware 路由 ( get fla gd
- [PR #13579](https://github.com/vllm-project/vllm-ascend/pull/13579) 已关闭
  - 中文：[CI][Spec Decode] 新增 e2e MTP acceptance test for Qwen3.6-27B
  - 原文： [CI][Spec Decode] Add e2e MTP acceptance test for Qwen3.6-27B
  - 说明：Adds tests/e2e/pull request/four card/spec 解码/test mtp qwen36 27b.py , an end-to-end guardrail for the MTP 投机-解码 acceptance rate of Qwen3.6-27B on Ascend (TP=4, method=mtp , num 投机 tokens=3 ). Does this PR introd
- [PR #13372](https://github.com/vllm-project/vllm-ascend/pull/13372) 已关闭
  - 中文：[BugFix][SpecDecode][Mamba] 修复 DSpark slot mapping and mamba postprocess signature on hybrid targets
  - 原文：[BugFix][SpecDecode][Mamba] Fix DSpark slot mapping and mamba postprocess signature on hybrid targets
  - 说明：Two independent bugs that, together, make DSpark 投机解码 unusable on hybrid Gated-DeltaNet targets (Qwen3.5 / Qwen3.6). Both are Ascend-only and both are invisible on pure-注意力 targets such as Qwen3-8B, which is why CI has

#### 2026-12-16

- [PR #26580](https://github.com/vllm-project/vllm-ascend/pull/26580) 进行中
  - 中文：[Doc][Recipe] 新增 Qwen3.6-35B-A3B C8 variants for v0.34
  - 原文：[Doc][Recipe] Add Qwen3.6-35B-A3B C8 variants for v0.34
  - 说明：更新 the Qwen3.6-35B-A3B recipe on releases/v0.34.0 . - Adds A3 W4A8C8 for mounted local 权重 with TP1 and INT8 KV 缓存. - Adds the 950DT W8A8C8 MXFP8 检查点 with TP1 and MXFP8 KV 缓存, following the release tutorial. - Changes

#### 2026-12-15

- [PR #26213](https://github.com/vllm-project/vllm-ascend/pull/26213) 进行中
  - 中文：[Performance] 避免 long strided GDN norm gates on A5
  - 原文：[Performance] Avoid long strided GDN norm gates on A5
  - 说明：The direct-output GDN gated RMSNorm path already on main reads the Qwen3.6 gate as a strided view. On Ascend 950DT, this saves a gate copy for short inputs but slows the norm at larger token counts. Select a contiguous gate at 4096 or more
- [PR #26180](https://github.com/vllm-project/vllm-ascend/pull/26180) 进行中
  - 中文：[Feature] 新增 FlashInfer Mega GDN 预填充 on Ascend A3
  - 原文：[Feature] Add FlashInfer Mega GDN prefill on Ascend A3
  - 说明：启用 FlashInfer Mega GDN by default for eligible Qwen3.6-35B-A3B pure-预填充 batches on Ascend A3 with TP1, RecoverSSM, FP32 SSM state, and a compatible FlashInfer A3 wheel. The integration supports the model-scoped operator and AOT pack

#### 2026-12-14

- [PR #26115](https://github.com/vllm-project/vllm-ascend/pull/26115) 草稿
  - 中文：[Feature] Draft 融合 C8 MXFP8 QFA preparation
  - 原文：[Feature] Draft fused C8 MXFP8 QFA preparation
  - 说明：Draft an opt-in Triton preparation 内核 for the C8 MXFP8 QFA path observed in the Qwen3.6-35B profile. For the guarded 16 Q-head / 2 KV-head / 256-dimension / 512-token PA NZ geometry, one launch writes quantized Q, Q scales in the QFA-se
- [PR #26088](https://github.com/vllm-project/vllm-ascend/pull/26088) 进行中
  - 中文：[Doc][KV Pool] 更新 Qwen3.5 和 Qwen3.6 支持矩阵
  - 原文：[Doc][KV Pool] Update Qwen3.5 and Qwen3.6 support matrix
  - 说明：Marks all three MemCache KV 池化 modes (layerwise, non-layerwise, and SSD) as supported on 950DT Products and A3, and removes the contradictory validation-only warnings from the deployment guide. Also 更新 Qwen3.6-35B-A3B on A3 and 95
- [PR #17451](https://github.com/vllm-project/vllm-ascend/pull/17451) 已关闭
  - 中文：[CI] [MRV2]使用Qwen3.6-35B-A3B覆盖混合全/SWA DFlash解码
  - 原文：[CI][MRV2] Cover hybrid full/SWA DFlash decoding with Qwen3.6-35B-A3B
  - 说明：Root cause: the Qwen3.6 DFlash E2E test needs coverage for a draft model that mixes full 注意力 and sliding-window 注意力 (SWA), to catch regressions in hybrid-window DFlash 投机解码 on the Ascend v2 runner. 修复: 更新 te

### Qwen3

#### 2026-12-30

- [PR #28787](https://github.com/vllm-project/vllm-ascend/pull/28787) 已合并
  - 中文：[Doc][Recipe] Standardize Qwen3 and Qwen3.6 overlay labels, descriptions and runbooks
  - 说明：Consolidates 28794 into this PR on main at 2793153. Standardizes the Qwen3.6 Ascend overlay 元数据 with the other Qwen families: - Replace verbose variant descriptions with short standardized descriptions linking the ModelScope 检查点

#### 2026-12-29

- [PR #24877](https://github.com/vllm-project/vllm-ascend/pull/24877) 已合并
  - 中文：[Feature][SpecDecode] 支持 Qwen4Exp DSpark 投机解码
  - 原文：[Feature][SpecDecode] Support Qwen4Exp DSpark speculative decoding
  - 说明：启用 Qwen4Exp (Qwen3.8-Flash-Next) DSpark 投机解码 ( method="dspark" , Qwen3DSparkModel , aux hidden state="hc mix" ) on vLLM main ( main-to-main ) with a minimal change confined strictly to vllm ascend/models/qwen4 exp/缓存
- [PR #29307](https://github.com/vllm-project/vllm-ascend/pull/29307) 草稿
  - 中文：[Test] Validate PR 29241 on A3/A5 dense Qwen3 SIT cases (with PR 29241)
  - 说明：[!WARNING] Draft validation-only PR for PR 29241 on A3/A5 — do not 合并 . The diff against the companion baseline draft PR 29306 is exactly PR 29241's 4 files. What this PR does Same SIT-case staging commit as 29306 (A3 Qwen3-32B-Int8.yaml
- [PR #29306](https://github.com/vllm-project/vllm-ascend/pull/29306) 草稿
  - 中文：[Test] Stage A3/A5 dense Qwen3 SIT cases for PR 29241 validation (baseline)
  - 说明：[!WARNING] Draft validation-only PR for PR 29241 on A3/A5 — do not 合并 . It only restores two sunset SIT cases and registers them in the 夜间 matrix so /ci 夜间 can run them. The companion validation branch adds PR 29241 on top of t
- [PR #29241](https://github.com/vllm-project/vllm-ascend/pull/29241) 进行中
  - 中文：[Feature][Attention] Route dense Qwen3 to FA3 on A3 and CANN FlashAttn on A5
  - 说明：Background On main , the FA3 ( flash 注意力 v3 ) and CANN FlashAttn ( fa v1 ) backends are already implemented and selected for 投机 Qwen3 dense deployments, but both selectors require a 投机 draft 配置. A standalone (non
- [PR #28794](https://github.com/vllm-project/vllm-ascend/pull/28794) 已关闭
  - 中文：[Doc][Recipe] Standardize Qwen3 dense, ASR, Next and VL overlay 元数据
  - 原文：[Doc][Recipe] Standardize Qwen3 dense, ASR, Next and VL overlay metadata
  - 说明：Superseded by 28787. The changes have been consolidated there alongside the related Qwen overlays. Consolidates the Qwen3 dense, ASR, Next and VL Ascend overlay 更新 into one change (supersedes 28783, 28784 and 28785). Qwen3-30B-A3B (the

#### 2026-12-28

- [PR #28399](https://github.com/vllm-project/vllm-ascend/pull/28399) 已合并
  - 中文：[Test][LoRA] Diagnose BF16 near-tie flips in Qwen3 multi-LoRA e2e
  - 说明：Background test single lora triton v2 aclgraph alternating batches in tests/e2e/pull request/one card/lora/test qwen3 multi loras.py failed in daily job 159174066263 on 2026-12-24 ( vllm-ascend d6fff74dc , vLLM pin 1d22502 ) at line 314: On
- [PR #28922](https://github.com/vllm-project/vllm-ascend/pull/28922) 进行中
  - 中文：[Feature][Attention] 支持 PCP for A3 INT8 GQA with QuantFlashAttn and Qwen3 KV 缓存 allocation
  - 原文：[Feature][Attention] Support PCP for A3 INT8 GQA with QuantFlashAttn and Qwen3 KV cache allocation
  - 说明：This continues drslark’s draft 26167 for 24284 and overlaps with 28630. The change is limited to A3 INT8 GQA 注意力 with QuantFlashAttn. GDN and 序列 parallelism are unchanged. See 29099 for the QFA INT8 GQA PCP design and validation
- [Issue #28895](https://github.com/vllm-project/vllm-ascend/issues/28895) 进行中
  - 中文：[Bug][Upstream] KV 缓存 tuple breaks simple CPU 卸载 register_kv_caches case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py
  - 原文：[Bug][Upstream]: KV cache tuple breaks simple CPU offload register_kv_caches case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py

#### 2026-12-27

- [PR #28806](https://github.com/vllm-project/vllm-ascend/pull/28806) 进行中
  - 中文：[Refactor][SpecDecode] 移除 obsolete glm5_next_mtp, ptd_token_id, and legacy Qwen3 DSpark shims
  - 原文：[Refactor][SpecDecode] Remove obsolete glm5_next_mtp, ptd_token_id, and legacy Qwen3 DSpark shims
  - 说明：Purpose : 移除 three obsolete compatibility shims from vllm ascend/patch/platform/patch 投机 配置.py that are already natively handled in both supported vLLM versions ( v0.35.0 and verified main ): 1. MTPModelTypes "glm5 next m

#### 2026-12-26

- [PR #26461](https://github.com/vllm-project/vllm-ascend/pull/26461) 已合并
  - 中文：[BugFix][Qwen4] 修复 RecoverSSM validation for MemCache 池化 with Mooncake
  - 原文：[BugFix][Qwen4] Fix RecoverSSM validation for MemCache pooling with Mooncake
  - 说明：Qwen GDN RecoverSSM rejected MultiConnector at startup even when Mooncake handled 预填充/解码 (P/D) state transfer and AscendStore handled 池化. For Qwen3.8-Flash-Next and Qwen4 models selected by is qwen4 exp gdn model , the new chec
- [PR #28594](https://github.com/vllm-project/vllm-ascend/pull/28594) 进行中
  - 中文：[Performance][SpecDecode] Preserve FP32 candidate scores and defer INT64 cast in DFlash2 TP gather
  - 说明：In DFlash2Qwen3ForCausalLM.compute candidates() ( vllm ascend/models/qwen3 dflash2.py ), gather lm head candidates() packs FP16/BF16/FP32 shard Top-K scores and token IDs into a single FP32 collective ( pairs = torch.stack((values.float(),

#### 2026-12-25

- [Issue #27932](https://github.com/vllm-project/vllm-ascend/issues/27932) 已关闭
  - 中文：[Misc] Sunset plan for MegaTree GDN overrides in patch_qwen3_5.py
  - 说明：Motivation DFlash2 can propose several siblings from the same 前缀. The target has to 初始化 each child's recurrent state from its parent and construct a convolution window that excludes sibling activations. Linear 投机 metadat
- [PR #23823](https://github.com/vllm-project/vllm-ascend/pull/23823) 已关闭
  - 中文：[Doc] test: full-copy Qwen3-Dense guide for AI review coverage
  - 说明：仅测试，不合入。 新增 an unmodified copy of the Qwen3-Dense model deployment guide so the entire 补充文档 appears in the PR diff. This lets AI Review evaluate the full text with all dimensions instead of isolated edits. Test-only change; not for mer
- [Issue #28439](https://github.com/vllm-project/vllm-ascend/issues/28439) 进行中
  - 中文：[Bug] vllm-ascend v0.35.0rc1 310P3 Qwen3.5-4B开启MTP投机解码drafter构造ValueError（Invalid model_type qwen3_5_mtp）
  - 原文：[Bug]: vllm-ascend v0.35.0rc1 310P3 Qwen3.5-4B开启MTP投机解码drafter构造ValueError（Invalid model_type qwen3_5_mtp）
- [PR #28218](https://github.com/vllm-project/vllm-ascend/pull/28218) 已合并
  - 中文：[Test] 启用 three-level mooncake pool for A5 Qwen3.8 cases
  - 原文：[Test] Enable three-level mooncake pool for A5 Qwen3.8 cases
  - 说明：启用 three-level (HBM - DRAM - SSD) mooncake KV-缓存 pool for the A5 Qwen3.8-27B W8A8-MXFP8 e2e and 夜间用例. - Keep the 16GB mooncake DRAM segment so a 64K TP1 request and concurrent waves have headroom under 卸载 on evict ; the

#### 2026-12-24

- [PR #27923](https://github.com/vllm-project/vllm-ascend/pull/27923) 已合并
  - 中文：[Test] 新增 A5 Qwen3.8-27B mooncake pool e2e and 夜间用例
  - 原文：[Test] Add A5 Qwen3.8-27B mooncake pool e2e and nightly cases
  - 说明：新增 the A5 Qwen3.8-27B W8A8-MXFP8 TP1 mooncake KV-pool A/B coverage as a PR e2e baseline plus stacked 夜间 variants: - e2e baseline ( tests/e2e/pull request/four card a5/pool/test qwen38 27b w8a8 mxfp8 pool.py ): non-layerwise, non-specu
- [PR #28070](https://github.com/vllm-project/vllm-ascend/pull/28070) 草稿
  - 中文：[Feature][SpecDecode] Adapt GLM-5.4 target capture and KV planning for DFlash2 and DSpark on Ascend
  - 说明：Stacked on 28115 at 3fd0b273 . Review the 投机解码 changes. The branch includes the public GLM-5.4 target and integrates DFlash2, Qwen3 DSpark and GLM MLA DSpark directly with its decoder, multimodal wrapper, 缓存 planner and M

#### 2026-12-23

- [PR #27936](https://github.com/vllm-project/vllm-ascend/pull/27936) 已合并
  - 中文：[Revert][Doc][Recipe] 移除 Qwen3-Reranker, Mixtral and Qwen3-VL Ascend recipes
  - 原文：[Revert][Doc][Recipe] Remove Qwen3-Reranker, Mixtral and Qwen3-VL Ascend recipes
  - 说明：Supersedes 27914, 27915 and 27916 with a single signed-off rollback. All three separate reverts are blocked on DCO. Please 合并 only this PR if the combined rollback is accepted. Original PR Separate revert Recipes 移除 --- --- --- 2389
- [PR #27914](https://github.com/vllm-project/vllm-ascend/pull/27914) 已关闭
  - 中文：[Doc] Revert " 新增 Ascend Qwen3-Reranker-4B/8B recipes (拆分)"
  - 原文：Revert "[Doc] Add Ascend Qwen3-Reranker-4B/8B recipes (split)"
  - 说明：Reverts vllm-project/vllm-ascend 23894 - vLLM main:
- [Issue #27920](https://github.com/vllm-project/vllm-ascend/issues/27920) 进行中
  - 中文：[Doc] Feedback for `/zh-cn/v0.32.0rc/tutorials/models/Qwen3-30B-A3B.html`
  - 原文：[Doc]: Feedback for `/zh-cn/v0.32.0rc/tutorials/models/Qwen3-30B-A3B.html`
  - 说明：📚 The doc issue 300I DUO卡 --additional-配置 '{"ascend compilation 配置": {"融合 norm quant": false,"启用 npu graph ex":false}}' 报错 args.dispatch function(args) File "/vllm-workspace/vllm/vllm/entrypoints/cli/serve.py", line 156, in c
- [PR #23894](https://github.com/vllm-project/vllm-ascend/pull/23894) 已合并
  - 中文：[Doc] 添加 Ascend Qwen3-Reranker-4B/8B 配方（拆分）
  - 原文：[Doc] Add Ascend Qwen3-Reranker-4B/8B recipes (split)
  - 说明：Purpose 新增 Ascend Qwen3-Reranker recipe verified on Atlas 800 A3. Changes - recipes/models/Qwen/Qwen3-Reranker.yaml Test - A3 single-NPU: /v1/models and /v1/rerank HTTP 200; Beijing ~0.99946 - vLLM main:
- [PR #27903](https://github.com/vllm-project/vllm-ascend/pull/27903) 草稿
  - 中文：[Performance][Model] 融合 QK RMSNorm and RoPE for BF16 Qwen3 注意力
  - 原文：[Performance][Model] Fuse QK RMSNorm and RoPE for BF16 Qwen3 attention
  - 说明：On Qwen3-0.6B, a 4,096-token prompt still runs two RMSNorm operations and a separate RoPE per layer with default compilation and 融合 qknorm rope 启用. This patch calls the existing device adaptor's 融合 拆分, Q/K normalization and rot

#### 2026-12-22

- [PR #27744](https://github.com/vllm-project/vllm-ascend/pull/27744) 进行中
  - 中文：[Feature][SpecDecode] 启用 FA3 and CANN FlashAttn for Qwen3 GQA with DSpark, DFlash and DFlash2
  - 原文：[Feature][SpecDecode] Enable FA3 and CANN FlashAttn for Qwen3 GQA with DSpark, DFlash and DFlash2
  - 说明：This PR extends FlashAttention 支持 to eligible Qwen3-family GQA models using DSpark, DFlash or DFlash2. When the target and draft can use device-side 序列 lengths, the runner avoids a host round trip on each 投机解码 ste
- [PR #27735](https://github.com/vllm-project/vllm-ascend/pull/27735) 进行中
  - 中文：[Feature][Attention] 新增 optional CANN FlashAttn backend for Qwen3 on Ascend 950DT
  - 原文：[Feature][Attention] add optional CANN FlashAttn backend for Qwen3 on Ascend 950DT
  - 说明：Adds an opt-in CANN FlashAttn backend to the v1 注意力 path in vllm ascend/注意力/注意力 v1.py as an alternative to FusedInferAttentionScore (FIA) on Ascend 950DT / CANN 9.2.1. The backend is disabled by default and falls back to t

#### 2026-12-21

- [PR #27335](https://github.com/vllm-project/vllm-ascend/pull/27335) 已合并
  - 中文：[Performance][Kimi][v0.34.0] Skip host length waits for unsharded GQA DSpark
  - 说明：Kimi K3.1 with a Qwen3 GQA DSpark draft can still copy rejection-corrected token counts to the host and wait on the copy event every step when the target has DCP=1. In this case there is no 共享 device 元数据 producer, even when every a
- [PR #27336](https://github.com/vllm-project/vllm-ascend/pull/27336) 已关闭
  - 中文：修复(patch_qwen3_5): tolerate missing fla_npu when GDN 内核 are unavailable
  - 原文：fix(patch_qwen3_5): tolerate missing fla_npu when GDN kernels are unavailable
  - 说明：What patch qwen3 5 unconditionally imports vllm ascend.注意力.gdn , which imports fla npu.ops.ascendc at module level. Why On deployments that do not run Qwen3.5 / GDN models (e.g. MiniMax-H3-Image on Ascend910 / A3), fla npu is not inst
- [PR #27334](https://github.com/vllm-project/vllm-ascend/pull/27334) 进行中
  - 中文：[Performance][Kimi] Skip host length waits for unsharded GQA DSpark
  - 说明：Kimi K3.1 with a Qwen3 GQA DSpark draft can still copy rejection-corrected token counts to the host and wait on the copy event every step when the target has DCP=1. In this case there is no 共享 device 元数据 producer, even when every a

#### 2026-12-20

- [PR #27315](https://github.com/vllm-project/vllm-ascend/pull/27315) 进行中
  - 中文：[BugFix][SpecDecode] Relay Qwen4Exp DSpark auxiliary states across pipeline stages
  - 说明：新增 an Ascend MRV2 PP path for Qwen4Exp DSpark with Qwen3DSparkModel . vLLM 72364 新增 native HC capture and leaves Qwen4Exp auxiliary-state relay across stages disabled. 24877 provides Ascend DSpark 支持 for a single stage and the dens
- [Issue #27284](https://github.com/vllm-project/vllm-ascend/issues/27284) 进行中
  - 中文：[MRV2] Qwen3-0.6B | QK-Norm + RoPE fusion changes greedy output and seeded sampling differs from MRV1
  - 说明：按 14206 复测 Qwen3-0.6B，发现两种影响逐 token 复现的情况。 - 贪心解码（950PR） 16 条问答中有 11 条跨版本输出不同。固定同一版 MRV2，只切换 Q/K 归一化与 RoPE 融合，就能复现全部 11 条差异。 - 固定 seed 采样（910B4） 同版本切换 MRV1 / MRV2，256 个 seed 中有 79 个首 token 不同。独立回放两个采样器可以复现全部差异。 这两项测试衡量输出能否复现，尚不能判断数据集准确率是否下降

#### 2026-12-18

- [PR #27074](https://github.com/vllm-project/vllm-ascend/pull/27074) 草稿
  - 中文：[Feature] 启用 TileLang GDN RecoverSSM for Qwen3 models
  - 原文：[Feature] Enable TileLang GDN RecoverSSM for Qwen3 models
  - 说明：The A5 TileLang GDN RecoverSSM 内核 from 25160 and 25161 are already on main, but their warmup/backend selector accepts only Qwen4-Exp. Qwen3.6-35B-A3B uses the existing Qwen GDN ReplaySSM 配置 path, so it remains on the Triton
- [PR #26985](https://github.com/vllm-project/vllm-ascend/pull/26985) 进行中
  - 中文：[Performance][视觉] 使用共享的 RoPE 表和可选的原生 D72 注意力机制优化 Qwen3 ViT
  - 原文：[Performance][Vision] Optimize Qwen3 ViT with shared RoPE tables and optional native D72 attention
  - 说明：This PR combines two Qwen3 vision encoder 优化 for image 预填充. It incorporates the D72 changes from 26989. Both paths keep the existing 注意力 scale and leave language-model 解码 unchanged. 优化 Default What changes

#### 2026-12-17

- [PR #15881](https://github.com/vllm-project/vllm-ascend/pull/15881) 已关闭
  - 中文：[Performance][Model] 卸载 Qwen3 image patchify and dtype conversion to NPU
  - 原文：[Performance][Model] Offload Qwen3 image patchify and dtype conversion to NPU
  - 说明：This PR offloads Qwen3-family image patchification and dtype conversion from CPU to NPU to accelerate. - Keeps image resize, rescale, and normalization on CPU. - Sends flattened normalized FP32 CHW pixels through the existing multimodal tra
- [PR #13940](https://github.com/vllm-project/vllm-ascend/pull/13940) 已关闭
  - 中文：[Doc][BugFix] 修复 Qwen3-Reranker deploy guide
  - 原文：[Doc][BugFix] Fix Qwen3-Reranker deploy guide
  - 说明：This PR corrects a typo in the Qwen3-Reranker deployment guide. The architectures override within the hf overrides parameter was incorrectly specified as Qwen3VLForSequenceClassification. This has been corrected to Qwen3ForSequenceClassific
- [PR #13606](https://github.com/vllm-project/vllm-ascend/pull/13606) 已关闭
  - 中文：[Feature] 支持 eagle3 pp in mrv2
  - 原文：[Feature] support eagle3 pp in mrv2
  - 说明：启用 Qwen3 Eagle3 with pipeline parallelism on Model Runner V2 while reusing the existing PPHandler and request-state flow. - Carry Eagle3 auxiliary hidden states across PP stages with global target-layer indices and matching dummy buffer
- [PR #26359](https://github.com/vllm-project/vllm-ascend/pull/26359) 已合并
  - 中文：[Feature][SpecDecode] Reuse O-projection local TP for DSpark dense MLP
  - 说明：In an all-DP, TP=1 deployment of a MoE target with a Qwen3-based DSpark draft, oproj 张量并行 size=16 already shards the draft 注意力 output projection. Its dense gate/up and down projections can still be replicated because draft

#### 2026-12-16

- [Issue #24077](https://github.com/vllm-project/vllm-ascend/issues/24077) 已关闭
  - 中文：[Bug][Upstream] MTP aligned_indices Triton 内核 fails TritonToUnstructure MLIR compilation case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py
  - 原文：[Bug][Upstream]: MTP aligned_indices Triton kernel fails TritonToUnstructure MLIR compilation case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py

#### 2026-12-14

- [PR #26144](https://github.com/vllm-project/vllm-ascend/pull/26144) 进行中
  - 中文：[Test][RL] Check the logprob of a forced non-greedy token in Trace Replay
  - 说明：The one-card Qwen3 test accepts any finite logprob with a rank. A replay could return the greedy token's score for a different token and still pass. Record the top five scores at the second 解码 step, keep the first token 修复 and forc
- [PR #20250](https://github.com/vllm-project/vllm-ascend/pull/20250) 已关闭
  - 中文：[Ops][Feature] 支持 inline cos/sin calculation for MRoPE in Qwen3 …
  - 原文：[Ops][Feature] Support inline cos/sin calculation for MRoPE in Qwen3 …
  - 说明：…Family 融合 online MRoPE cos/sin generation into the existing Triton 拆分-QKV, RMSNorm and MRoPE operator for Qwen3-family models. This removes the indexed cos sin 缓存 gather and avoids materializing a per-token cos sin tensor before la
- [PR #25997](https://github.com/vllm-project/vllm-ascend/pull/25997) 进行中
  - 中文：[BugFix][Test] 拒绝包含失败请求的 vLLM 基准测试结果
  - 原文：[BugFix][Test] Reject vLLM benchmark results with failed requests
  - 说明：The Qwen3 performance test uses run vllm bench case to compare output 吞吐 against a baseline. A successful vllm bench serve process can still report failed requests in its result JSON. For example, a synthetic run with 499 completion

### Qwen2.5

#### 2026-12-30

- [PR #29274](https://github.com/vllm-project/vllm-ascend/pull/29274) 已合并
  - 中文：[Doc][v0.34.0][PD] Use MooncakeConnectorV2 in single-node and A3 deployment examples
  - 说明：Backport the tutorial changes from 26513 at 8998e42 to releases/v0.34.0 . The existing single-node Qwen2.5-VL and four-node A3 DeepSeek-R1 examples still select the legacy connectors. - Use MooncakeConnectorV2 with default Pull for single-n
- [PR #26513](https://github.com/vllm-project/vllm-ascend/pull/26513) 已合并
  - 中文：[Doc][PD] Use MooncakeConnectorV2 in single-node and A3 deployment examples
  - 说明：Follow-up to 24330. 更新 the single-node Qwen2.5-VL and four-node A3 DeepSeek-R1 2P1D tutorials to use MooncakeConnectorV2 while keeping the existing models, node assignments and verification requests. - Use default Pull for single-node a

#### 2026-12-24

- [PR #28321](https://github.com/vllm-project/vllm-ascend/pull/28321) 草稿
  - 中文：修复: vLLM 0.30 compatibility for fast-新增 kv_hints fallback and owner loop initialization
  - 原文：fix: vLLM 0.30 compatibility for fast-add kv_hints fallback and owner loop initialization
  - 说明：在 vLLM 0.30 路径增加 kv hints 能力检测与标准路径回退，保证 qwen2.5 S2 数值一致； - 修复 owner loop on 的 UnboundLocalError，确保 S2 host owner 路径正常初始化； - 补充 vLLM 0.30 兼容回归用例； - 原因：vLLM 0.30 缺少 kv hints 时 fast-新增 回退导致 qwen2.5 S2 verify same text=false ； owner loop o
- [Issue #28305](https://github.com/vllm-project/vllm-ascend/issues/28305) 进行中
  - 中文：[Bug] vLLM 0.30 配套栈下 qwen2.5 S2 fast-新增 回退导致 verify same_text=false，owner_loop_on 抛 UnboundLocalError
  - 原文：[Bug]: vLLM 0.30 配套栈下 qwen2.5 S2 fast-add 回退导致 verify same_text=false，owner_loop_on 抛 UnboundLocalError

#### 2026-12-22

- [Issue #8156](https://github.com/vllm-project/vllm-ascend/issues/8156) 已关闭
  - 中文：[Doc]: 请问下目前支持k8s ray插件进行分布式推理么？
  - 说明：📚 The doc issue 我测试用的 kuberay-operator插件，但是好像起来之后没法申请到资源。手动用vllm serve /home/data/modelscope/hub/Qwen/qwen2.5-0.5b-instruct --distributed-executor-backend ray 启动时正常的。 <img width="1502" height="555" alt="Image" src=" / 我的yaml如下： Suggest a p

#### 2026-12-17

- [PR #13592](https://github.com/vllm-project/vllm-ascend/pull/13592) 已关闭
  - 中文：[Doc]:杭州淬火行动Qwen2.5-Omni-7B 部署与性能测试报告
  - 说明：📚 The doc PR 本 PR 的内容及必要性 本 PR 提交 Qwen2.5-Omni-7B 在单卡 Ascend 910B3 上的部署与性能测试交付报告，包括： 测试环境与软件栈版本记录（vLLM 0.21.0 / vLLM-Ascend 0.21.0rc1/ npu-smi 25.2.0） 本次测试单curl和vLLM Benchmark的配置和命令 报告落位 docs/source/community/，名称test report.txt 是否引入面向用户的变更

#### 2026-12-15

- [PR #26246](https://github.com/vllm-project/vllm-ascend/pull/26246) 进行中
  - 中文：[Feature][Attention] 新增 ViT INT8 C8 QFA path for Qwen2.5-VL and Qwen3-VL
  - 原文：[Feature][Attention] Add ViT INT8 C8 QFA path for Qwen2.5-VL and Qwen3-VL
  - 说明：msmodelslim W8A8C8 检查点 carry INT8-quantized ViT 注意力 权重 plus per-head fa v.scale / fa v.offset . None of the encoder 注意力 paths available today can consume them: - upstream MMEncoderAttention ships BF16 only, and its

### Qwen3 MoE

#### 2026-12-28

- [PR #23887](https://github.com/vllm-project/vllm-ascend/pull/23887) 已合并
  - 中文：[Doc] 新增 Ascend A3 Qwen3-235B-A22B PD overlay
  - 原文：[Doc] Add Ascend A3 Qwen3-235B-A22B PD overlay
  - 说明：Purpose 新增 Ascend Qwen3-235B-A22B PD overlay (W8A8 1P+2D) verified on Atlas 800 A3. Changes - recipes/overlays/Qwen/Qwen3-235B-A22B-Instruct-2507.yaml - vLLM main:

#### 2026-12-27

- [PR #28783](https://github.com/vllm-project/vllm-ascend/pull/28783) 已关闭
  - 中文：[Doc][Recipe] 更新 Qwen3-30B-A3B Ascend overlay labels and measured runbook
  - 原文：[Doc][Recipe] Update Qwen3-30B-A3B Ascend overlay labels and measured runbook
  - 说明：Covers the Qwen3 dense-model Ascend overlays (Qwen3-1.7B, Qwen3-4B, Qwen3-8B, Qwen3-30B-A3B). Only Qwen3-30B-A3B 必填 元数据 更新; the other three overlays are already up to date with upstream. - Standardize the ascend w8a8 variant

#### 2026-12-25

- [PR #28403](https://github.com/vllm-project/vllm-ascend/pull/28403) 已合并
  - 中文：[Doc][v0.30.0] 修复 the npugraph_ex key in the Qwen3-30B-A3B tutorial
  - 原文：[Doc][v0.30.0] Fix the npugraph_ex key in the Qwen3-30B-A3B tutorial
  - 说明：Backports 28379 to releases/v0.30.0 for 27920. The v0.34.0 discontinuation notice directs users to the v0.30.0 deployment guide. Its Atlas 300I DUO example passes the unknown key 启用 npu graph ex . 移除 the extra underscore to match As
- [PR #28379](https://github.com/vllm-project/vllm-ascend/pull/28379) 已合并
  - 中文：[Doc][v0.32.0rc] 修复 the npugraph_ex key in the Qwen3-30B-A3B tutorial
  - 原文：[Doc][v0.32.0rc] Fix the npugraph_ex key in the Qwen3-30B-A3B tutorial
  - 说明：Fixes 27920. The Atlas 300I DUO example passes 启用 npu graph ex to AscendCompilationConfig , which rejects the unknown key at startup. This changes the key to 启用 npugraph ex and keeps its value set to false . It applies the same one-

#### 2026-12-23

- [Issue #27920](https://github.com/vllm-project/vllm-ascend/issues/27920) 进行中
  - 中文：[Doc] Feedback for `/zh-cn/v0.32.0rc/tutorials/models/Qwen3-30B-A3B.html`
  - 原文：[Doc]: Feedback for `/zh-cn/v0.32.0rc/tutorials/models/Qwen3-30B-A3B.html`
  - 说明：📚 The doc issue 300I DUO卡 --additional-配置 '{"ascend compilation 配置": {"融合 norm quant": false,"启用 npu graph ex":false}}' 报错 args.dispatch function(args) File "/vllm-workspace/vllm/vllm/entrypoints/cli/serve.py", line 156, in c
- [PR #18054](https://github.com/vllm-project/vllm-ascend/pull/18054) 已关闭
  - 中文：[CI] Clean up Qwen3-235B w8a8 A5 夜间用例 配置
  - 原文：[CI] Clean up Qwen3-235B w8a8 A5 nightly case config
  - 说明：清理测试/e2e/cases/models/configs/Qwen/Qwen3 235b w8a8 A5.yaml ： -将HCCL OP扩展模式移至共享环境锚点。-删除OMP PROC绑定， OMP NUM线程，任务队列启用， VLLM使用V1。-替换--compilation-config

#### 2026-12-22

- [PR #27634](https://github.com/vllm-project/vllm-ascend/pull/27634) 进行中
  - 中文：新增 dynamic token deferral, state restoration and rebatching for MoE 解码
  - 原文：Add dynamic token deferral, state restoration and rebatching for MoE decoding
  - 说明：this PR introduces dynamic token deferral and rebatching for MoE 解码 on Ascend, initially targeting Qwen3-MoE on Ascend A3. During expert-parallel 解码, uneven token 路由 can create imbalanced expert workloads and increase step
- [PR #27628](https://github.com/vllm-project/vllm-ascend/pull/27628) 已关闭
  - 中文：新增 dynamic token deferral, state restoration and rebatching for MoE 解码
  - 原文：Add dynamic token deferral, state restoration and rebatching for MoE decoding
  - 说明：this PR introduces dynamic token deferral and rebatching for MoE 解码 on Ascend, initially targeting Qwen3-MoE on Ascend A3. During expert-parallel 解码, uneven token 路由 can create imbalanced expert workloads and increase step

### Qwen3-Next

#### 2026-12-28

- [PR #28580](https://github.com/vllm-project/vllm-ascend/pull/28580) 已合并
  - 中文：[Refactor] Deprecate enable_kv_nz (移除 internal NZ paths) and 移除 unmaintained Qwen3-Next / MLA tests
  - 原文：[Refactor] Deprecate enable_kv_nz (remove internal NZ paths) and remove unmaintained Qwen3-Next / MLA tests
  - 说明：Purpose : 移除 all internal MLA KV-缓存 NZ layout execution paths (no supported models use KV-缓存 NZ anymore) while keeping additional 配置.启用 kv nz temporarily accepted as a deprecated no-op with a startup warning announcing r

#### 2026-12-27

- [PR #28784](https://github.com/vllm-project/vllm-ascend/pull/28784) 已关闭
  - 中文：[Doc][Recipe] Standardize Qwen3-ASR-1.7B and Qwen3-Next-80B-A3B-Instruct overlay 元数据
  - 原文：[Doc][Recipe] Standardize Qwen3-ASR-1.7B and Qwen3-Next-80B-A3B-Instruct overlay metadata
  - 说明：Qwen3-ASR-1.7B: standardize the A2 and 310P3 variant labels to BF16 (Ascend) / FP16 (Ascend) and 新增 a description to the FP16 310P3 variant. - Qwen3-Next-80B-A3B-Instruct: replace the stale tutorial description with a short description t

#### 2026-12-23

- [PR #27025](https://github.com/vllm-project/vllm-ascend/pull/27025) 已关闭
  - 中文：[BugFix] 对齐 Mamba 检查点 for AscendStoreConnector without 前缀缓存
  - 原文：[BugFix] Align Mamba checkpoints for AscendStoreConnector without prefix caching
  - 说明：Problem Running a hybrid GDN model (e.g. Qwen3-Next family) with AscendStoreConnector KV 池化 and --no-启用-前缀-缓存 crashes at startup: and, with MTP 投机解码, two more crashes appear during worker init device / load

#### 2026-12-20

- [PR #27294](https://github.com/vllm-project/vllm-ascend/pull/27294) 进行中
  - 中文：[Performance] 通过CANN原生rms_norm快速路径加速Qwen3-Next的q/k归一化
  - 原文：[Performance] Speed up the Qwen3-Next q/k norm via a CANN native rms_norm fast path
  - 说明：The Ascend Qwen3-Next 注意力 implementation ( vllm ascend/patch/worker/patch qwen3 5.py , AscendQwen3NextAttention ) applies one RMSNorm each to q and k at the 拆分 point ( q norm / k norm ; GemmaRMSNorm math == rms(x)·(1 + w) , the del

### Qwen3-VL

#### 2026-12-27

- [PR #28801](https://github.com/vllm-project/vllm-ascend/pull/28801) 进行中
  - 中文：[Refactor][Worker] 移除 obsolete Qwen3-VL-MoE PP layer range patch
  - 原文：[Refactor][Worker] Remove obsolete Qwen3-VL-MoE PP layer range patch
  - 说明：Purpose : 移除 the obsolete patch qwen3 vl moe pp layer range monkey patch in vllm ascend/patch/worker/patch qwen3vl.py . Upstream vLLM 42394 (commit cee6751e548357478a9943cae5786062b7b95127 ) is already present in both supported vLLM v
- [PR #28785](https://github.com/vllm-project/vllm-ascend/pull/28785) 已关闭
  - 中文：[Doc][Recipe] Standardize Qwen3-VL instruct overlay labels and descriptions
  - 说明：Qwen3-VL-235B-A22B-Instruct: replace the W8A8-QuaRot and W8A8-MXFP8 variant descriptions with short standardized descriptions linking the ModelScope 检查点. - Qwen3-VL-30B-A3B-Instruct: standardize the BF16 variant label to BF16 (Asc

#### 2026-12-26

- [Issue #11751](https://github.com/vllm-project/vllm-ascend/issues/11751) 已关闭
  - 中文：【众测任务】hjh2-Qwen3-VL-8B-Instruct 部署验证
  - 说明：任务背景 本 Issue 由 vLLM-Ascend 众测任务书自动生成，用于跟踪单个众测任务的执行、交付和问题闭环。 基本信息 - 分类 ：vllm - 任务名称 ：hjh2-Qwen3-VL-8B-Instruct - 任务类别 ：资料验证和部署测试 - 镜像 ：quay.io/ascend/vllm-ascend:v0.18.0 - 权重链接 ： - 配套信息 ：Ascend HDK 25.5.0.B078 - 卡数（Atlas 800I A2） ：1 - 内存 ：1T

#### 2026-12-23

- [PR #27936](https://github.com/vllm-project/vllm-ascend/pull/27936) 已合并
  - 中文：[Revert][Doc][Recipe] 移除 Qwen3-Reranker, Mixtral and Qwen3-VL Ascend recipes
  - 原文：[Revert][Doc][Recipe] Remove Qwen3-Reranker, Mixtral and Qwen3-VL Ascend recipes
  - 说明：Supersedes 27914, 27915 and 27916 with a single signed-off rollback. All three separate reverts are blocked on DCO. Please 合并 only this PR if the combined rollback is accepted. Original PR Separate revert Recipes 移除 --- --- --- 2389
- [PR #27916](https://github.com/vllm-project/vllm-ascend/pull/27916) 已关闭
  - 中文：[Doc] Revert " 新增 Ascend Qwen3-VL-8B/32B Instruct recipes (拆分)"
  - 原文：Revert "[Doc] Add Ascend Qwen3-VL-8B/32B Instruct recipes (split)"
  - 说明：Reverts vllm-project/vllm-ascend 23730 - vLLM main:
- [PR #23730](https://github.com/vllm-project/vllm-ascend/pull/23730) 已合并
  - 中文：[Doc] 添加 Ascend Qwen3-VL-8B/32B Instruct 配方（拆分）
  - 原文：[Doc] Add Ascend Qwen3-VL-8B/32B Instruct recipes (split)
  - 说明：Summary - 新增 Ascend-owned recipes/models/Qwen/Qwen3-VL-Dense.yaml for dense Qwen3-VL Instruct (8B/32B) on Atlas A3 BF16. - Variants: 8B TP1 and 32B TP2. A5 / 950DT W8A8 variants are deferred (权重 unavailable). - Migrates content from t

#### 2026-12-21

- [PR #27549](https://github.com/vllm-project/vllm-ascend/pull/27549) 进行中
  - 中文：[BugFix][MoE] Fill EPLB redundant expert slots for 融合 检查点
  - 原文：[BugFix][MoE] Fill EPLB redundant expert slots for fused checkpoints
  - 说明：EPLB-启用 服务 corrupts every completion (token soup from the first token) for models whose 检查点 store MoE experts as 融合 tensors — e.g. Qwen3-VL-30B-A3B-Instruct , at any EP size and before any expert rearrangement commits.
- [PR #23681](https://github.com/vllm-project/vllm-ascend/pull/23681) 已合并
  - 中文：[Feature][EC Transfer] 为 ECMemcacheConnector 添加选择加入的 pHash/SSIM 相似性缓存
  - 原文：[Feature][EC Transfer] Add opt-in pHash/SSIM similarity cache for ECMemcacheConnector
  - 说明：Model: Qwen3-VL-8B - Dataset: Docvqa blur2.0 - Evaluation Result: Passed (Meets Standard) --- Detailed Test Results A3 Test Report: Datasets: Docvqa blur2.0 Related versions: - memcache hybrid 1.3.0 - DRAM=200GB, HBM = 0GB Env 吞吐
- [Issue #27424](https://github.com/vllm-project/vllm-ascend/issues/27424) 进行中
  - 中文：[Bug] EPLB with redundant experts corrupts all outputs on Qwen3-VL-30B-A3B (A3, native runner)
  - 原文：[Bug]: EPLB with redundant experts corrupts all outputs on Qwen3-VL-30B-A3B (A3, native runner)
  - 说明：[Bug] EPLB with redundant experts corrupts all outputs on Qwen3-VL-30B-A3B (A3, native runner)

#### 2026-12-17

- [Issue #26662](https://github.com/vllm-project/vllm-ascend/issues/26662) 进行中
  - 中文：[RFC] Device-side video preprocessing for Qwen3-VL on Ascend (NV12 -> pixel_values_videos on NPU)
  - 说明：Motivation On Ascend, Qwen3-VL video requests spend a large fraction of request time in Host-side preprocessing: OpenCV 解码 plus HF Qwen3VLVideoProcessor (resize, normalize, patchify) runs on CPU in the renderer. For a 16-frame 720p requ
- [PR #26565](https://github.com/vllm-project/vllm-ascend/pull/26565) 已合并
  - 中文：[Doc][Tutorial] Qwen3-VL Dense: 补充文档 the deployment parameters and correct the 950DT 检查点 path
  - 原文：[Doc][Tutorial] Qwen3-VL Dense: document the deployment parameters and correct the 950DT checkpoint path
  - 说明：Two problems in docs/source/tutorials/models/Qwen-VL-Dense.md made the deployment commands unusable as written. 1. Undefined $1..$4 in section 5.1. The three vllm serve blocks took the 可见 devices, the port, the data parallel size and t

#### 2026-12-16

- [PR #26567](https://github.com/vllm-project/vllm-ascend/pull/26567) 已合并
  - 中文：[Doc][Tutorial] Qwen3-VL Dense: 补充文档 the deployment parameters and correct the 950DT 检查点 path
  - 原文：[Doc][Tutorial] Qwen3-VL Dense: document the deployment parameters and correct the 950DT checkpoint path
  - 说明：Two problems in docs/source/tutorials/models/Qwen-VL-Dense.md made the deployment commands unusable as written. 1. Undefined $1..$4 in section 5.1. The three vllm serve blocks took the 可见 devices, the port, the data parallel size and t
- [PR #24614](https://github.com/vllm-project/vllm-ascend/pull/24614) 已关闭
  - 中文：[Bugfix][多模态] 在 v0.34.0 中为 Qwen3-VL 接受每个视频的整数帧率列表
  - 原文：[Bugfix][Multimodal] Accept integer per-video fps lists for Qwen3-VL on v0.34.0
  - 说明：[2, 4] v0.34.0 checks a merged per-video fps list with is list of(sampled fps, float) . An integer list such as from request or engine mm processor kwargs fails the check, is not 拆分 per video, and video processing fails. This normalizes

#### 2026-12-15

- [PR #26246](https://github.com/vllm-project/vllm-ascend/pull/26246) 进行中
  - 中文：[Feature][Attention] 新增 ViT INT8 C8 QFA path for Qwen2.5-VL and Qwen3-VL
  - 原文：[Feature][Attention] Add ViT INT8 C8 QFA path for Qwen2.5-VL and Qwen3-VL
  - 说明：msmodelslim W8A8C8 检查点 carry INT8-quantized ViT 注意力 权重 plus per-head fa v.scale / fa v.offset . None of the encoder 注意力 paths available today can consume them: - upstream MMEncoderAttention ships BF16 only, and its

### Qwen3-ASR

#### 2026-12-27

- [PR #28784](https://github.com/vllm-project/vllm-ascend/pull/28784) 已关闭
  - 中文：[Doc][Recipe] Standardize Qwen3-ASR-1.7B and Qwen3-Next-80B-A3B-Instruct overlay 元数据
  - 原文：[Doc][Recipe] Standardize Qwen3-ASR-1.7B and Qwen3-Next-80B-A3B-Instruct overlay metadata
  - 说明：Qwen3-ASR-1.7B: standardize the A2 and 310P3 variant labels to BF16 (Ascend) / FP16 (Ascend) and 新增 a description to the FP16 310P3 variant. - Qwen3-Next-80B-A3B-Instruct: replace the stale tutorial description with a short description t

#### 2026-12-18

- [PR #26881](https://github.com/vllm-project/vllm-ascend/pull/26881) 进行中
  - 中文：[Doc][配方] 将 Qwen3-ASR-1.7B Ascend 覆盖标记为自 v0.30.0 起已停用
  - 原文：[Doc][Recipe] Mark the Qwen3-ASR-1.7B Ascend overlay as discontinued since v0.30.0
  - 说明：The Qwen3-ASR-1.7B Ascend recipe lists two v0.23.0 configurations without saying that vLLM Ascend discontinued 支持 in v0.30.0. Only Atlas 300I DUO (310P3) has a recorded end-to-end test. The Atlas 800I A2 配置 follows the tutor

#### 2026-12-17

- [Issue #26848](https://github.com/vllm-project/vllm-ascend/issues/26848) 进行中
  - 中文：[Bug][配方] Qwen3-ASR-1.7B Ascend 配方：仅在 Atlas 300I DUO 验证，且模型自 v0.30.0 起已停止维护
  - 原文：[Bug][Recipe] Qwen3-ASR-1.7B Ascend recipe：仅在 Atlas 300I DUO 验证，且模型自 v0.30.0 起已停止维护
  - 说明：问题概述 在 vLLM Recipe 页面（Ascend 硬件）上检视 Qwen3-ASR-1.7B recipe（ recipes/overlays/Qwen/Qwen3-ASR-1.7B.yaml ），发现以下问题。截图均来自 Recipe 界面。 1. 仅在 Atlas 300I DUO 上验证，模型自 v0.30.0 起已停止维护 仅在 Atlas 300I DUO 上验证，模型自 v0.30.0 起已停止维护。 该模型自 vLLM Ascend v0.30.0 起已

#### 2026-12-14

- [PR #26151](https://github.com/vllm-project/vllm-ascend/pull/26151) 进行中
  - 中文：[Feature] Qwen3-ASR: encoder ACL/NPU graph capture for the audio tower
  - 说明：Summary This PR enables NPU graph capture for the Qwen3-ASR audio tower by adding AscendQwen3ASRForConditionalGeneration , a thin subclass of the upstream Qwen3ASRForConditionalGeneration that implements SupportsEncoderCudaGraph and overrid

## GLM

### GLM-5

#### 2026-12-30

- [PR #29039](https://github.com/vllm-project/vllm-ascend/pull/29039) 已合并
  - 中文：[Feature][Attention] 支持 CATLASS QLI and MLA Prolog for GLM-5.4 with MXFP8 索引器 加载 修复
  - 原文：[Feature][Attention] Support CATLASS QLI and MLA Prolog for GLM-5.4 with MXFP8 indexer loading fix
  - 说明：Refs 28085. Builds on the GLM-5.4 text model in 28115. GLM-5.4 预填充 producers On the FP8 producer, selecting CATLASS for the 索引器 and MLA Prolog left the 注意力 computation on the generic native path. The producer uses device-resid
- [PR #29488](https://github.com/vllm-project/vllm-ascend/pull/29488) 进行中
  - 中文：[Performance][Model] Pad GLM5Next KDA in_proj_qkvbfg_a to 64-dim Cube alignment
  - 说明：Purpose : 改进 解码 GEMM efficiency of Glm5NextLinearAttention.in proj qkvbfg a on Ascend NPUs by aligning its output dimension to a multiple of 64 for Cube execution. - Why : For GLM-5.3-Flash (e.g., TP=8 , local num heads=8 , head
- [Issue #27937](https://github.com/vllm-project/vllm-ascend/issues/27937) 已关闭
  - 中文：[Bug] 【recipes.vllm.ai】recipe交互页 Env 设置功能未同步到渲染脚本（GLM-5.3-Flash · A2 W8A8 · 2 nodes · TP8 × DP2）
  - 原文：[Bug]: 【recipes.vllm.ai】recipe交互页 Env 设置功能未同步到渲染脚本（GLM-5.3-Flash · A2 W8A8 · 2 nodes · TP8 × DP2）
- [PR #26107](https://github.com/vllm-project/vllm-ascend/pull/26107) 已合并
  - 中文：[Feature][HiSparse] 支持 预填充 PCP, DCP and KV 卸载 for layerwise Push
  - 原文：[Feature][HiSparse] Support Prefill PCP, DCP and KV offload for layerwise Push
  - 说明：HiSparse supports 预填充 PCP, DCP and KV 卸载 for layerwise Push. Key Changes: HiSparse append push pages needs to compute first page start row and last page stop row , BEFORE the PR (do not consider DCP) AFTER the PR (consider DCP) whe

#### 2026-12-29

- [PR #28254](https://github.com/vllm-project/vllm-ascend/pull/28254) 已合并
  - 中文：[Feature][KV Transfer] 支持 GLM-5.4 分离式预填充 and cross-layer KV reuse on Ascend
  - 原文：[Feature][KV Transfer] Support GLM-5.4 disaggregated prefill and cross-layer KV reuse on Ascend
  - 说明：Refs 28085 (R07). The GLM-5.4 model and Loop 注意力 from 28115 are now in main . This PR adds 分离式预填充 and cross-layer KV reuse on Ascend. GLM-5.4 Loop 注意力 can read an earlier layer's KV after another layer has overwri
- [Issue #29272](https://github.com/vllm-project/vllm-ascend/issues/29272) 进行中
  - 中文：[Bug] GLM-5.3池化（memcache/KV 池）在D节点HDK版本小于26.1.0的环境下启动失败
  - 原文：[Bug]: GLM-5.3池化（memcache/KV 池）在D节点HDK版本小于26.1.0的环境下启动失败
- [PR #29220](https://github.com/vllm-project/vllm-ascend/pull/29220) 进行中
  - 中文：[Refactor][PR #61452 5] 迁移 Step5, MiniMax-M3, HY-V4-Flash, GLM-5-Next, and Qwen4-Exp caches to native KVCacheLayerConfig and KVCacheGroup
  - 原文：[Refactor][PR #61452 5] Migrate Step5, MiniMax-M3, HY-V4-Flash, GLM-5-Next, and Qwen4-Exp caches to native KVCacheLayerConfig and KVCacheGroup
  - 说明：Part of 26398 (Stage C, PR 5 — combined with PR 9; supersedes 29217). 1. Purpose : 迁移 five model families — Step5 , MiniMax-M3 , HY-V4-Flash , GLM-5-Next , and Qwen4-Exp — off vllm ascend.core.KV 缓存 compat shims ( FullAttentionSpec
- [PR #25289](https://github.com/vllm-project/vllm-ascend/pull/25289) 已合并
  - 中文：[Test] 新增 a mooncake SSD tier-3 case to the GLM-5.3-Flash PD pool watch
  - 原文：[Test] Add a mooncake SSD tier-3 case to the GLM-5.3-Flash PD pool watch
  - 说明：PR 24873 新增 the two-node PD mooncake pool watch for GLM-5.3-Flash W8A8 ( test glm53 flash pd mooncake 128k ), but it only exercises the two-tier pool (HBM - pooled DRAM segment). The mooncake backend can additionally 卸载 to a disk ti

#### 2026-12-28

- [PR #28772](https://github.com/vllm-project/vllm-ascend/pull/28772) 已合并
  - 中文：[Doc][Recipe] 对齐 GLM-5 overlay variant and preset 元数据 with the A3 tutorial
  - 原文：[Doc][Recipe] Align GLM-5 overlay variant and preset metadata with the A3 tutorial
  - 说明：更新 recipes/overlays/zai-org/GLM-5.yaml — the only file touched. The three Ascend A3 presets keep their args , env and json args exactly as on main ; only the variant/preset labels, descriptions and runbook text are aligned with the cur
- [Issue #28892](https://github.com/vllm-project/vllm-ascend/issues/28892) 进行中
  - 中文：[Bug][Upstream] Video dummy encoder profile count 30 does not match mm_max_items_per_batch 1 case failed: tests/models/multimodal/processing/test_glm5next.py
  - 原文：[Bug][Upstream]: Video dummy encoder profile count 30 does not match mm_max_items_per_batch 1 case failed: tests/models/multimodal/processing/test_glm5next.py

#### 2026-12-27

- [PR #28806](https://github.com/vllm-project/vllm-ascend/pull/28806) 进行中
  - 中文：[Refactor][SpecDecode] 移除 obsolete glm5_next_mtp, ptd_token_id, and legacy Qwen3 DSpark shims
  - 原文：[Refactor][SpecDecode] Remove obsolete glm5_next_mtp, ptd_token_id, and legacy Qwen3 DSpark shims
  - 说明：Purpose : 移除 three obsolete compatibility shims from vllm ascend/patch/platform/patch 投机 配置.py that are already natively handled in both supported vLLM versions ( v0.35.0 and verified main ): 1. MTPModelTypes "glm5 next m

#### 2026-12-26

- [Issue #28676](https://github.com/vllm-project/vllm-ascend/issues/28676) 进行中
  - 中文：[RFC] 支持 Mooncake Store for GLM-5.4 layerwise KV 卸载 on 预填充 workers
  - 原文：[RFC]: Support Mooncake Store for GLM-5.4 layerwise KV offload on prefill workers
  - 说明：Motivation. Can a GLM-5.4 预填充 worker reuse two KV buffers with Mooncake Store and still give the second loop pass the exact KV written by the first pass? This is a follow-up to 28085 (R07). 28254 covers Mooncake 预填充-to-解码 (PD) h
- [Issue #28577](https://github.com/vllm-project/vllm-ascend/issues/28577) 进行中
  - 中文：[Bug][GLM-5.4] _has_module() 对子模块调用 find_spec 会抛 ModuleNotFoundError，导致未安装 torchcodec 时启动打印 19 条带 Traceback 的 WARNING
  - 说明：环境 - vLLM： 0.1.dev1+g65ada0c40 - vllm-ascend：GLM-5.4 0day 镜像 quay.nju.edu.cn/ascend/vllm-ascend:glm5.4-a3 - 硬件：4 × Ascend A3 节点（每节点 16 die） - 模型：GLM-5.4 W8A8（ GlmLoopForConditionalGeneration，支持 image 多模态输入） - 部署形态：PD 分离，KubeInfer（k8s）拉起 -

#### 2026-12-25

- [Issue #28508](https://github.com/vllm-project/vllm-ascend/issues/28508) 进行中
  - 中文：[Bug] GLM-5.4（glm5.4 镜像）权重加载失败：Glm54ForConditionalGeneration 报 "no module or parameter named 'rot'"
  - 说明：Anything you want to discuss about vllm on ascend. 环境信息 - 镜像： quay.io/ascend/vllm-ascend:glm5.4 - vLLM 版本（来自日志）： v0.1.dev1+g65ada0c40 - 硬件：昇腾 A2（910B3），2 节点 × 8 NPU，每卡 HBM 64GB - CANN：9.2.1（ /usr/local/Ascend/cann-9.2.1 ） - 驱动：25.5.6（Innerv
- [Issue #28456](https://github.com/vllm-project/vllm-ascend/issues/28456) 进行中
  - 中文：[Bug][GLM-5.4] PD 分离 + MooncakeConnectorV2(layerwise) 下 usage.prompt_tokens_details 字段完全缺失，根因为 do_remote_prefill 被提前置 False
  - 说明：⚠️ 更正（2026-12-28） 本 issue 原先定位的根因不完整。 实际存在两个独立缺陷，其中第一个才是字段整体缺失的直接原因： 1. D（解码）侧 API server 未加 --启用-prompt-tokens-details。 该参数是每个 API server 级别的，最终响应由 D 生成。D 侧未开启时 make prompt tokens details() 在第一个 guard（ if not 启用 prompt tokens

#### 2026-12-24

- [Issue #28085](https://github.com/vllm-project/vllm-ascend/issues/28085) 进行中
  - 中文：[RFC] 支持 GLM-5.4 on vLLM Ascend
  - 原文：[RFC]: Support GLM-5.4 on vLLM Ascend
  - 说明：[] A5 FP8 HiSparse cold startup — 29499. Prevent workers sharing an empty CATLASS JIT 缓存 from overwriting each other’s compiler files. Register QSFA, mixed QSMLA and 融合 Gather for warmup and serialize builds for the same 缓存 entr

#### 2026-12-23

- [PR #24673](https://github.com/vllm-project/vllm-ascend/pull/24673) 已合并
  - 中文：[Doc] 添加已验证的 GLM-5 A3 配方预设
  - 原文：[Doc] Add validated GLM-5 A3 recipe presets
  - 说明：新增 validated GLM-5 W8A8 Ascend A3 presets to the upstream recipe overlay ( recipes/overlays/zai-org/GLM-5.yaml ), following the source ownership pattern in 22484: - Single-node ( ascend a3 single ) : 1× Atlas 800I A3 (16 × 64 GB NPUs), TP1
- [PR #19126](https://github.com/vllm-project/vllm-ascend/pull/19126) 已关闭
  - 中文：[BugFix] 遵循 normalized YaRN 注意力 factor in MLA
  - 原文：[BugFix] Honor normalized YaRN attention factor in MLA
  - 说明：Port the normalized YaRN selection from to the Ascend DeepSeek MLA constructor and its GLM5Next / Kimi K3 counterparts. These constructors still read apply yarn scaling , which may be absent after 配置 normalization. With 注意力
- [Issue #27148](https://github.com/vllm-project/vllm-ascend/issues/27148) 已关闭
  - 中文：[Bug]：GLM-5.3-Flash 可以分析的视频令牌数少于预处理发出的令牌数
  - 原文：[Bug]: GLM-5.3-Flash can profile fewer video tokens than preprocessing emits

#### 2026-12-22

- [Issue #25189](https://github.com/vllm-project/vllm-ascend/issues/25189) 已关闭
  - 中文：[Bug]: A5单机混部GLM5.2拉起失败
- [Issue #25642](https://github.com/vllm-project/vllm-ascend/issues/25642) 已关闭
  - 中文：[Bug]：A5单机使用0.34.0rc1混部GLM5.3拉起失败：NameError：name 'PythonMod' is not defined
  - 原文：[Bug]: A5单机使用0.34.0rc1混部GLM5.3拉起失败:NameError: name 'PythonMod' is not defined
- [Issue #27144](https://github.com/vllm-project/vllm-ascend/issues/27144) 已关闭
  - 中文：[Bug]：GLM-5.3-Flash 将 Hub 模型 ID 作为本地处理器目录打开
  - 原文：[Bug]: GLM-5.3-Flash opens a Hub model ID as a local processor directory
- [Issue #27146](https://github.com/vllm-project/vllm-ascend/issues/27146) 已关闭
  - 中文：[Bug]：GLM-5.3-Flash 在视频请求中忽略 max_frame_count_dynamic
  - 原文：[Bug]: GLM-5.3-Flash ignores max_frame_count_dynamic on video requests
- [PR #27587](https://github.com/vllm-project/vllm-ascend/pull/27587) 草稿
  - 中文：[Feature][A6] 启用 Qwen3.5 and GLM5Next on Ascend 960 via HardwareProfile
  - 原文：[Feature][A6] Enable Qwen3.5 and GLM5Next on Ascend 960 via HardwareProfile
  - 说明：[RFC] Refs 26616 ( : Phased 支持 for Ascend 960 (A6) on vLLM Ascend). Builds on 27298. This PR enables Qwen3.5 and GLM5Next (GLM5.3) on Ascend 960 ( ascend960dt / ascend960pr , A6) using HardwareProfile capability gates ( 5 files, +128 / -

#### 2026-12-21

- [PR #27395](https://github.com/vllm-project/vllm-ascend/pull/27395) 进行中
  - 中文：perf(moe): UB-domain grouped EP transport for GLM-5.3 on 950PR
  - 说明：Opt-in additional 配置.启用 glm53 ep16 transport dispatcher for GLM-5.3 grouped domain EP on 950PR. The EP group (DP PCP TP ranks) is 拆分 into four-rank UB domains ("islands") that exchange tokens over same-lane PCIe ("lane") packet a
- [Issue #19451](https://github.com/vllm-project/vllm-ascend/issues/19451) 已关闭
  - 中文：[Doc] Feedback for `/zh-cn/latest/tutorials/models/GLM5.3-Flash.html`
  - 原文：[Doc]: Feedback for `/zh-cn/latest/tutorials/models/GLM5.3-Flash.html`
  - 说明：📚 The doc issue docker 镜像启动命令中容器内共享内存挂载点的内存太小，只有1个G ,不满足大模型部署的要求，另外也docker启动命令中也未添加 --privileged=true 开启特权模式 Suggest a potential alternative/fix 建议修改启动脚本，统一检查启动命令，避免重复性操作
- [Issue #27364](https://github.com/vllm-project/vllm-ascend/issues/27364) 进行中
  - 中文：[v0.34.0rc1][A2][GLM-5.3] 四机 DP4 混部开启 PCP 时，FULL_DECODE_ONLY 图捕获失败（HCCL watchdog / ERR02005），TP1/PCP8 连 eager 都在 KV profiling 失败（MoeDistributeDispatchV2 bs=512）
- [Issue #27343](https://github.com/vllm-project/vllm-ascend/issues/27343) 进行中
  - 中文：[Doc] v0.32.0rc docs — GLM-5.2/5.3 section 5.1.3 PD disaggregation script fails with unsupported enable_dsa_cp 配置
  - 原文：[Doc]: v0.32.0rc docs — GLM-5.2/5.3 section 5.1.3 PD disaggregation script fails with unsupported enable_dsa_cp config
  - 说明：The deployment script in this section includes "启用 dsa cp": true in --additional-配置 , and startup fails with an error saying this 配置 is not supported. Context 启用 dsa cp is not deprecated outright, but its validity dep
- [PR #27330](https://github.com/vllm-project/vllm-ascend/pull/27330) 进行中
  - 中文：[Performance][GLM-5.3-Flash] Project DFlash auxiliary states before the 序列-parallel gather
  - 原文：[Performance][GLM-5.3-Flash] Project DFlash auxiliary states before the sequence-parallel gather
  - 说明：Purpose — When GLM-5.3-Flash runs with 序列 parallelism ( use 序列 parallel moe=True , e.g. TP8) and DFlash / DFlash2 投机解码, Glm5NextModel.forward previously ran an sp all gather on every auxiliary hidden-state tap

#### 2026-12-20

- [Issue #27321](https://github.com/vllm-project/vllm-ascend/issues/27321) 进行中
  - 中文：[Bug][0.35.0rc1] GLM-5.3 W4A4C8 MTP hangs on a single A5 node due to a known CANN issue
  - 说明：The glm-5.3-w4a4c8-mtp-a5 夜间用例 hangs on a single A5 node and cannot complete the test. Failed 夜间 job: Current diagnosis The investigation isolates this known CANN/HCOMM issue to HCOMM change !6086 , which introduced persistent
- [PR #27308](https://github.com/vllm-project/vllm-ascend/pull/27308) 进行中
  - 中文：[Performance][GLM-5.3-Flash] Reuse the KDA output buffer for gated RMSNorm
  - 说明：In Glm5NextLinearAttention. forward regular tp() ( vllm ascend/models/glm5next/kda.py ), forward core writes into a private core attn out buffer whose sole reader is self.o norm(core attn out, g2) . Previously, o norm always allocated a sec
- [Issue #26920](https://github.com/vllm-project/vllm-ascend/issues/26920) 已关闭
  - 中文：[Bug] GLM-5.3-Flash-w8a8-1013 + RP4(P/D 分离) memcache池化场景D节点启动挂死
  - 原文：[Bug]: GLM-5.3-Flash-w8a8-1013 + RP4(P/D 分离) memcache池化场景D节点启动挂死
- [PR #27244](https://github.com/vllm-project/vllm-ascend/pull/27244) 进行中
  - 中文：[BugFix][Triton] 在 fused_eh_norm 中使用 int64 token 偏移量和 65535 网格步幅上限
  - 原文：[BugFix][Triton] Use int64 token offsets and 65535 grid-stride cap in fused_eh_norm
  - 说明：Fixes three long-context / edge-case bugs in vllm ascend/ops/triton/linearnorm/融合 eh norm.py (used by GLM5Next MTP and HY4 DFly): 1. Signed int32 pointer-offset overflow : 融合 eh norm 内核 kept tok = tl.program id(0) in signed int32

#### 2026-12-18

- [Issue #22697](https://github.com/vllm-project/vllm-ascend/issues/22697) 已关闭
  - 中文：[Bug]：dispatch_ffn_combine 分块失败（EZ1008）导致 GLM-5.3 W8A8C8 A3 PCP16/DCP16 上的预填充 EngineCore 崩溃 — 在 64 个请求/16963 个 token 的批处理中，所有 16 个 rank 同步失败
  - 原文：[Bug]: dispatch_ffn_combine tiling failure (EZ1008) crashes prefill EngineCore on GLM-5.3 W8A8C8 A3 PCP16/DCP16 — all 16 ranks fail synchronously on a 64-request/16963-token batch
  - 说明：实例稳定运行约 17 小时（8161 次 chat completion，locust 压测与 evalscope mmlu-pro 精度测试混合流量）后， 预填充 EngineCore 在单个调度步内整体崩溃 ：16 个 PCP/DCP worker rank（PID 383–398）在 同一时间戳 抛出 完全相同 的 aclnnDispatchFFNCombine tiling 失败，随后 APIServer 对 10 个在途请求返回 EngineDeadErro

#### 2026-12-17

- [Issue #26523](https://github.com/vllm-project/vllm-ascend/issues/26523) 已关闭
  - 中文：[Bug] GLM-5.3-Flash image preprocessing and encoder profiling disagree on pixel and token limits
  - 原文：[Bug]: GLM-5.3-Flash image preprocessing and encoder profiling disagree on pixel and token limits
- [Issue #26519](https://github.com/vllm-project/vllm-ascend/issues/26519) 已关闭
  - 中文：[Bug] GLM-5.3-Flash underestimates image capacity and probes infeasible video frames during profiling
  - 原文：[Bug]: GLM-5.3-Flash underestimates image capacity and probes infeasible video frames during profiling
- [Issue #26752](https://github.com/vllm-project/vllm-ascend/issues/26752) 进行中
  - 中文：[Bug] GLM-5.3 FP4 A5 解码 fails in MC2 dispatch (507899) on v0.34.0rc1
  - 原文：[Bug]: GLM-5.3 FP4 A5 Decode fails in MC2 dispatch (507899) on v0.34.0rc1
- [Issue #26687](https://github.com/vllm-project/vllm-ascend/issues/26687) 进行中
  - 中文：[RFC][Spec Decode][MRV2] Skip disabled GLM5 DSpark confidence-head 权重 during 加载
  - 原文：[RFC]: [Spec Decode][MRV2] Skip disabled GLM5 DSpark confidence-head weights during loading
  - 说明：Track the GLM5 MLA DSpark 加载 gap in the main-to-main 更新 26608 under 19120. Upstream 73818 is in the proposed 26608 pin. That PR handles DeepSeek V4/V4.1. The GLM5 loader can still re-启用 a missing head based on 检查点 keys a
- [PR #25667](https://github.com/vllm-project/vllm-ascend/pull/25667) 已合并
  - 中文：[Refactor][KV Cache] 迁移 GLM-5.3-Flash and unify GLM KV 缓存 allocation
  - 原文：[Refactor][KV Cache] Migrate GLM-5.3-Flash and unify GLM KV cache allocation
  - 说明：迁移 GLM-5.3-Flash ( glm5 next / glm5 next text / glm5 next mtp ) onto the generalized unified KV 缓存 allocator ( unified allocate KV 缓存 / create KV 缓存 运行时 views ), unify GLM-5.2/5.3 ( glm moe dsa ) and GLM-5.3-Flash across a

#### 2026-12-16

- [Issue #25696](https://github.com/vllm-project/vllm-ascend/issues/25696) 已关闭
  - 中文：[Bug] GLM-5.3-Flash-w8a8-1013 + RP4(P/D 分离) 开启 motor 特性后模型拉起失败
  - 原文：[Bug]: GLM-5.3-Flash-w8a8-1013 + RP4(P/D 分离) 开启 motor 特性后模型拉起失败
  - 说明：环境说明 - vLLM Version: 0.34.0 （ Detected vLLM version: 0.34.0+empty ） - vLLM Ascend Version: 0.34.0 （wheel 名 r271） - CANN: Ascend-cann-toolkit 9.3.0.P257 （driver V100R001C10SPC009B220，HYBM 判定为 V5） - MemCache（MMC）: library 1.5.0，build 2026-12
- [Issue #26484](https://github.com/vllm-project/vllm-ascend/issues/26484) 进行中
  - 中文：[Bug]：八机 GLM 5.3 1P1D 拉起后，curl Prefill 节点 /v1/chat/completions 超时无输出，Prefill HCCL aiv_all_reduce_bfloat16_t 超时触发 AI Core aivec 错误，Worker 崩溃
  - 原文：[Bug]: 八机 GLM 5.3 1P1D 拉起后 curl Prefill 节点 /v1/chat/completions 超时无输出，Prefill HCCL aiv_all_reduce_bfloat16_t 超时触发 AI Core aivec error，Worker 崩溃
- [Issue #26238](https://github.com/vllm-project/vllm-ascend/issues/26238) 已关闭
  - 中文：[Bug] GLM-5.3-Flash unpacks precomputed video inputs as raw frames
  - 原文：[Bug]: GLM-5.3-Flash unpacks precomputed video inputs as raw frames
- [Issue #26231](https://github.com/vllm-project/vllm-ascend/issues/26231) 已关闭
  - 中文：[Bug] GLM-5.3-Flash ignores per-request patch_expand_factor for videos
  - 原文：[Bug]: GLM-5.3-Flash ignores per-request patch_expand_factor for videos
- [Issue #26226](https://github.com/vllm-project/vllm-ascend/issues/26226) 已关闭
  - 中文：[Bug] GLM-5.3-Flash FP8 索引器 加载 fails on a non-local pipeline layer
  - 原文：[Bug]: GLM-5.3-Flash FP8 indexer loading fails on a non-local pipeline layer
- [PR #26417](https://github.com/vllm-project/vllm-ascend/pull/26417) 已合并
  - 中文：[CI][Nightly] Temporarily 移除 the A3 GLM-5.3-Flash PD mooncake case
  - 原文：[CI][Nightly] Temporarily remove the A3 GLM-5.3-Flash PD mooncake case
  - 说明：移除 the glm53-flash-pd-mooncake-128k entry from a3.double node.test 配置 in .github/workflows/configs/夜间 配置.yaml (8 → 7 entries). Since 25842, 解码-side KV 池化 on non-A5 devices requires HDK ≥ 26.1.0. The A3 夜间 runn

#### 2026-12-15

- [PR #26343](https://github.com/vllm-project/vllm-ascend/pull/26343) 进行中
  - 中文：[BugFix][SpecDecode] 恢复 GLM-5 MLA 配置 in Speculators DSpark exports
  - 原文：[BugFix][SpecDecode] Restore GLM-5 MLA config in Speculators DSpark exports
  - 说明：["DSparkDraftModel"] speculators PR 1053 exports GLM-5 dense-MLA DSpark drafts with: - top-level architectures: - nested transformer layer 配置.model type: "deepseek v3" (some export branches may use "glm5 dspark" ) vLLM's SpeculatorsConf
- [PR #26320](https://github.com/vllm-project/vllm-ascend/pull/26320) 进行中
  - 中文：[Feature][MoE] 支持 native W4A4 MXFP4 on DeepGEMM MegaMoE
  - 原文：[Feature][MoE] Support native W4A4 MXFP4 on DeepGEMM MegaMoE
  - 说明：Depends on This PR adds native W4A4 MXFP4 execution 支持 to the standard deep gemm mega moe backend on Ascend 950 (A5), enabling GLM-5.3 ( glm5 next ) and DeepSeek-V4.1 ( deepseek v41 ) W4A4 检查点 to run end-to-end with DeepGEMM Me
- [PR #23155](https://github.com/vllm-project/vllm-ascend/pull/23155) 已合并
  - 中文：[Feature] Use explicit norm-quant fusion for GLM5next
  - 说明：As part of RFC 21115, this PR migrates the GLM RMSNorm and 量化 fusion from a compiler-pass-dependent path to an explicit operator call. Use explicit RMSNorm + dynamic 量化 fusion for supported GLM-5.3 Flash dense FFN input
- [PR #26275](https://github.com/vllm-project/vllm-ascend/pull/26275) 进行中
  - 中文：[CI] Temporarily skip GLM-5.3 Flash PD E2E
  - 说明：新增 tests/e2e/pull request/four card/test glm5 3 flash pd.py to skip tests so both the eager and graph-前缀 cases are excluded from daily full-suite selection. The A5 daily job failed during HIXL endpoint discovery on a 切换-plane recor
- [Issue #26236](https://github.com/vllm-project/vllm-ascend/issues/26236) 进行中
  - 中文：[Bug] GLM-5.3-Flash rejects sampled video indices when the original array has more frames
  - 原文：[Bug]: GLM-5.3-Flash rejects sampled video indices when the original array has more frames
- [Issue #25591](https://github.com/vllm-project/vllm-ascend/issues/25591) 已关闭
  - 中文：[Performance] Reuse repeated timestamp encodings in GLM-5.3-Flash video placeholders
  - 原文：[Performance]: Reuse repeated timestamp encodings in GLM-5.3-Flash video placeholders
  - 说明：Proposal to 改进 performance Reuse the encoded timestamp label within each call to Glm5NextProcessingInfo. construct video placeholder . The timestamp helper returns integer seconds. Several temporal patches can therefore produce exactly
- [Issue #25590](https://github.com/vllm-project/vllm-ascend/issues/25590) 已关闭
  - 中文：[Bug] GLM-5.3-Flash image token estimate ignores do_resize=False
  - 原文：[Bug]: GLM-5.3-Flash image token estimate ignores do_resize=False
- [PR #21539](https://github.com/vllm-project/vllm-ascend/pull/21539) 已关闭
  - 中文：perf(glm5next): 融合 KDA projections with AllGather and ReduceScatter
  - 原文：perf(glm5next): fuse KDA projections with AllGather and ReduceScatter
  - 说明：新增 opt-in 通信-compute fusion for the GLM-5.3-Flash KDA input and output projections during 序列-parallel 预填充. The current decoder gathers token shards before the merged KDA input projection, then 减少-scatters the outpu
- [Issue #26171](https://github.com/vllm-project/vllm-ascend/issues/26171) 进行中
  - 中文：[Bug] GLM-5.3-Flash-W8A8 stalls or hits NPU 内核 errors on two-node A2 DP2×TP8 at 64K C1
  - 原文：[Bug]: GLM-5.3-Flash-W8A8 stalls or hits NPU kernel errors on two-node A2 DP2×TP8 at 64K C1

#### 2026-12-14

- [PR #26122](https://github.com/vllm-project/vllm-ascend/pull/26122) 进行中
  - 中文：Perf/glm53 prequant generic 0340
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [PR #26121](https://github.com/vllm-project/vllm-ascend/pull/26121) 进行中
  - 中文：Feat/glm53 950pr-ep16
  - 原文：Feat/glm53 950pr-ep16 
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [Issue #25592](https://github.com/vllm-project/vllm-ascend/issues/25592) 已关闭
  - 中文：[Bug] GLM-5.3-Flash temporal padding can exceed max_image_tokens for pre-sampled video
  - 原文：[Bug]: GLM-5.3-Flash temporal padding can exceed max_image_tokens for pre-sampled video

### GLM-5.2

#### 2026-12-30

- [PR #25244](https://github.com/vllm-project/vllm-ascend/pull/25244) 已关闭
  - 中文：[Doc] 请注意 v0.34.0rc1 GLM-5.2 版本中的图捕获 + KV 池化限制
  - 原文：[Doc] Note the graph-capture + KV-pooling limitation on v0.34.0rc1 GLM-5.2 builds
  - 说明：Why 25146 reports engine init failing on a v0.34.0rc1 a5 build with NameError: name 'PythonMod' is not defined from torch npu npugraph ex , followed by EngineCore failed to start . This combination is already known inside the repository: te

#### 2026-12-28

- [PR #28325](https://github.com/vllm-project/vllm-ascend/pull/28325) 已合并
  - 中文：[Doc][Recipe] Rewrite GLM-5.2 overlay labels, descriptions and runbooks
  - 说明：Refreshes the human-readable fields of the existing zai-org/GLM-5.2 Ascend overlay ( recipes/overlays/zai-org/GLM-5.2.yaml ) so they follow the recipe label and runbook conventions. Text only: labels, descriptions and runbooks; no machine-r
- [PR #27832](https://github.com/vllm-project/vllm-ascend/pull/27832) 已合并
  - 中文：[Performance][SpecDecode] Use device lengths for GLM-5.2 and Kimi-K3.1-Pro MLA DSpark with DCP
  - 说明：For 24277, 移除 the 每步 CPU snapshot of corrected token counts when both the target and the DSpark draft can read device lengths under DCP. Three changes connect draft 加载, backend selection and the runner's decision to copy. - L

#### 2026-12-25

- [PR #28201](https://github.com/vllm-project/vllm-ascend/pull/28201) 已合并
  - 中文：[Doc][v0.35.0rc] 修复 GLM MemCache launch settings and DeepSeek UBoE guidance
  - 原文：[Doc][v0.35.0rc] Fix GLM MemCache launch settings and DeepSeek UBoE guidance
  - 说明：The GLM-5.2/5.3 950DT example has no standalone capacity provider, yet 预填充 contributes 0 GB and 解码 contributes 16 GB. Use the release recipe settings for both roles (20 GB per worker), start MetaService first and keep A3 standalone
- [PR #23853](https://github.com/vllm-project/vllm-ascend/pull/23853) 已合并
  - 中文：[CI][夜间] 更新 GLM-5.2 DSpark A5 GSM8K 验收基线
  - 原文：[CI][Nightly] Update GLM-5.2 DSpark A5 GSM8K acceptance baseline
  - 说明：更新 the existing single-node A5 夜间 配置 for GLM-5.2-W4A4C8-DSpark-GQA-A5-V2 with the five-position 投机 acceptance baselines measured by the colleague: - Keep the model as the ModelScope repository id Eco-Tech/GLM-5.

#### 2026-12-24

- [PR #26918](https://github.com/vllm-project/vllm-ascend/pull/26918) 已合并
  - 中文：[BugFix][EPLB] 为 GLM-5.2 和 GLM-5.3 MoE DSA 加载冗余 MTP 专家权重
  - 原文：[BugFix][EPLB] Load redundant MTP expert weights for GLM-5.2 and GLM-5.3 MoE DSA
  - 说明：GLM-5.2 and GLM-5.3 MoE DSA use the 共享 DeepSeekMTP loader. With redundant draft experts 启用, a rank can own a replica while the primary lives on another rank. The loader omits the draft's redundant expert count when building the che
- [Issue #28170](https://github.com/vllm-project/vllm-ascend/issues/28170) 进行中
  - 中文：[MUST-FIX] Sunset plan for patch_deepseek_mtp.py (MTP redundant expert 加载)
  - 原文：[MUST-FIX] Sunset plan for patch_deepseek_mtp.py (MTP redundant expert loading)
  - 说明：Why this patch is needed GLM-5.2 and GLM-5.3 MoE DSA use the 共享 vLLM DeepSeekMTP 检查点 loader. With draft EPLB 启用, an expert-parallel rank can own a replica of an expert whose primary is on another rank. The loader records the

#### 2026-12-23

- [PR #28011](https://github.com/vllm-project/vllm-ascend/pull/28011) 进行中
  - 中文：[Doc] 更新 ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials(from #27978)
  - 原文： [Doc] Update ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials(from #27978) 
  - 说明：Backports to releases/v0.34.0. Raise ASCEND TRANSFER TIMEOUT from 10000 to 20000 ms in the GLM-5.2 and DeepSeek-V4-Pro tutorials, the GLM5.2 zh CN translation, and the GLM-5.2, GLM-5.3 and DeepSeek-V4-Pro recipes. After a bond member comes
- [PR #28004](https://github.com/vllm-project/vllm-ascend/pull/28004) 已关闭
  - 中文：[Doc] 更新 ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials(from #27978)
  - 原文：[Doc] Update ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials(from #27978)
  - 说明：Backports 27978 to releases/v0.34.0. Raise ASCEND TRANSFER TIMEOUT from 10000 to 20000 ms in the GLM-5.2 and DeepSeek-V4-Pro tutorials, the GLM5.2 zh CN translation, and the GLM-5.2, GLM-5.3 and DeepSeek-V4-Pro recipes. After a bond member
- [PR #27978](https://github.com/vllm-project/vllm-ascend/pull/27978) 进行中
  - 中文：[Doc] 更新 ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials
  - 原文：[Doc] Update ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials
  - 说明：Raise ASCEND TRANSFER TIMEOUT from 10000 to 20000 ms in the GLM-5.2 and DeepSeek-V4-Pro tutorials, the GLM5.2 zh CN translation, and the GLM-5.2, GLM-5.3 and DeepSeek-V4-Pro recipes. After a bond member comes back up, LACP negotiation with
- [PR #24675](https://github.com/vllm-project/vllm-ascend/pull/24675) 已合并
  - 中文：[Doc] 添加已验证的 GLM-5.2 A3 配方预设
  - 原文：[Doc] Add validated GLM-5.2 A3 recipe presets
  - 说明：新增 validated GLM-5.2 W8A8C8 Ascend A3 presets to the upstream recipe overlay ( recipes/overlays/zai-org/GLM-5.2.yaml ), alongside the existing A2 preset: - Single-node ( ascend a3 single ) : 1× Atlas 800I A3 (16 × 64 GB NPUs), TP16 / DP1 -

#### 2026-12-22

- [Issue #25189](https://github.com/vllm-project/vllm-ascend/issues/25189) 已关闭
  - 中文：[Bug]: A5单机混部GLM5.2拉起失败
- [PR #27384](https://github.com/vllm-project/vllm-ascend/pull/27384) 已合并
  - 中文：[Doc] 移除 environment variables that the 运行时 never reads from three guides
  - 原文：[Doc] Remove environment variables that the runtime never reads from three guides
  - 说明：Fixes 27358. The GLM-5.2/5.3 tutorial, the Qwen3.5-397B-A17B tutorial and the large-scale EP guide tell users to export VLLM ASCEND 启用 PREFETCH MLP , VLLM ASCEND DP ALLREDUCE ON NPU and VLLM ASCEND EXTERNAL DP LB 启用 . The 运行时 r

#### 2026-12-21

- [Issue #27343](https://github.com/vllm-project/vllm-ascend/issues/27343) 进行中
  - 中文：[Doc] v0.32.0rc docs — GLM-5.2/5.3 section 5.1.3 PD disaggregation script fails with unsupported enable_dsa_cp 配置
  - 原文：[Doc]: v0.32.0rc docs — GLM-5.2/5.3 section 5.1.3 PD disaggregation script fails with unsupported enable_dsa_cp config
  - 说明：The deployment script in this section includes "启用 dsa cp": true in --additional-配置 , and startup fails with an error saying this 配置 is not supported. Context 启用 dsa cp is not deprecated outright, but its validity dep

#### 2026-12-19

- [PR #23971](https://github.com/vllm-project/vllm-ascend/pull/23971) 已合并
  - 中文：[Feature][HiSparse] 在 Ascend 950 上添加打包的 C8 注意力重叠
  - 原文：[Feature][HiSparse] Add packed C8 attention overlap on Ascend 950
  - 说明：With 融合 C8 注意力 启用, median time per output token (TPOT) fell by 2.94–3.54% and 解码 吞吐 rose by 2.44–3.67% across six GLM-5.2 cases at 16K and 128K. These results use a local integration build with the engine changes f
- [PR #27189](https://github.com/vllm-project/vllm-ascend/pull/27189) 已合并
  - 中文：[Doc][v0.34.0] 在 GLM 950DT 单节点示例中禁用 npugraph_ex
  - 原文：[Doc][v0.34.0] Disable npugraph_ex in the GLM 950DT single-node example
  - 说明：The single-node GLM-5.2/GLM-5.3 (950DT products) example in docs/source/tutorials/models/GLM5.2.md (§5.1.1 Single-Node Deployment) fails at startup with NameError: name 'PythonMod' is not defined . The root cause is in npugraph ex codegen,
- [PR #27188](https://github.com/vllm-project/vllm-ascend/pull/27188) 已合并
  - 中文：[Doc] 在 GLM 950DT 单节点示例中禁用 npugraph_ex
  - 原文：[Doc] Disable npugraph_ex in the GLM 950DT single-node example
  - 说明：The single-node GLM-5.2/GLM-5.3 (950DT products) example in docs/source/tutorials/models/GLM5.2.md (§5.1.1 Single-Node Deployment) fails at startup with NameError: name 'PythonMod' is not defined . The root cause is in npugraph ex codegen,
- [PR #27008](https://github.com/vllm-project/vllm-ascend/pull/27008) 已合并
  - 中文：[Doc] 更新 GLM-5.2 和 GLM-5.3 A2 PD、MemCache 和 1M 启动示例
  - 原文：[Doc] Refresh GLM-5.2 and GLM-5.3 A2 PD, MemCache and 1M launch examples
  - 说明：Bring the GLM-5.2 and GLM-5.3 A2 deployment examples from 26905 to main . The existing pooled guide uses a different 预填充 layout from ordinary PD, and the 1M section lacks an A2 example. - Show complete 预填充 and 解码 commands for th

#### 2026-12-18

- [PR #26905](https://github.com/vllm-project/vllm-ascend/pull/26905) 已合并
  - 中文：[Doc][v0.34.0] 更新 GLM-5.2 和 GLM-5.3 A2 PD、MemCache 和 1M 启动示例
  - 原文：[Doc][v0.34.0] Refresh GLM-5.2 and GLM-5.3 A2 PD, MemCache and 1M launch examples
  - 说明：Refresh the GLM-5.2 and GLM-5.3 W8A8C8 examples for eight A2 servers on releases/v0.34.0 . The pooled example previously described a different 预填充 layout, and the 1M section lacked an A2 deployment. - Use one PP4/TP1/PCP8 预填充 instan

#### 2026-12-17

- [Issue #26841](https://github.com/vllm-project/vllm-ascend/issues/26841) 进行中
  - 中文：[Bug][配方] GLM5.3 Flash/GLM5.3/GLM5.2 Ascend 配方界面问题：默认预设场景错误、无效变体可选、RunBook 描述不准确
  - 原文：[Bug][Recipe] GLM5.3 Flash / GLM5.3 / GLM5.2 Ascend recipe 界面问题：默认 preset 场景错误、无效 variant 可选、RunBook 描述不准确
  - 说明：对应 Preset 的 RunBook 描述不准确，建议优化。
- [PR #26067](https://github.com/vllm-project/vllm-ascend/pull/26067) 已合并
  - 中文：[Doc] 更新 GLM-5.3 and GLM-5.3-Flash deployment examples
  - 原文：[Doc] Update GLM-5.3 and GLM-5.3-Flash deployment examples
  - 说明：更新 the 共享 GLM-5.2 and GLM-5.3 guide and the GLM-5.3-Flash guide together. This includes the changes from 26054. GLM-5.2 and GLM-5.3 - A3 16K–128K ordinary and pooled PD now use the same 预填充 EPLB, graph and 显存 settings. Pooli
- [Issue #26207](https://github.com/vllm-project/vllm-ascend/issues/26207) 已关闭
  - 中文：[Doc] GLM-5.2/5.3 A2 MemCache instructions overwrite the 配置 path and use the wrong proxy port
  - 原文：[Doc]: GLM-5.2/5.3 A2 MemCache instructions overwrite the config path and use the wrong proxy port
  - 说明：📚 The doc issue The GLM-5.2/5.3 guide gives conflicting instructions for the eight-node A2 MemCache deployment in Section 5.1.4. 1. The 配置 instructions allow a custom MMC META 配置 PATH . The MetaService command overwrites it.
- [PR #26212](https://github.com/vllm-project/vllm-ascend/pull/26212) 已合并
  - 中文：[Doc] 对齐 A2 MemCache ports in the GLM-5.2/5.3 guide
  - 原文：[Doc] Align A2 MemCache ports in the GLM-5.2/5.3 guide
  - 说明：Fixes 26207 Use port 8000 for the proxy, 8077 for 预填充 and 10010-10013 for 解码. This lets the proxy run on P0 without conflicting with the 预填充 API and keeps the 共享 verification instructions valid. Preserve a custom MMC META CO
- [PR #26068](https://github.com/vllm-project/vllm-ascend/pull/26068) 已合并
  - 中文：[Doc][v0.34.0] 更新 GLM-5.3 and GLM-5.3-Flash deployment examples
  - 原文：[Doc][v0.34.0] Update GLM-5.3 and GLM-5.3-Flash deployment examples
  - 说明：更新 the 共享 GLM-5.2 and GLM-5.3 guide and the GLM-5.3-Flash guide together. This includes the changes from 26055. GLM-5.2 and GLM-5.3 - A3 16K–128K ordinary and pooled PD now use the same 预填充 EPLB, graph and 显存 settings. Pooli
- [PR #26564](https://github.com/vllm-project/vllm-ascend/pull/26564) 已合并
  - 中文：[Doc] 改进 terminology consistency in GLM5.2 and Qwen4-35B-A3B tutorials
  - 原文：[Doc] Improve terminology consistency in GLM5.2 and Qwen4-35B-A3B tutorials
  - 说明：This PR improves wording and terminology consistency in two model tutorial docs, with no change to technical content: - docs/source/tutorials/models/GLM5.2.md : - Use the official product name AscendStore instead of Ascend Store . - Unify t
- [PR #13270](https://github.com/vllm-project/vllm-ascend/pull/13270) 已关闭
  - 中文：[Docs] 修复 GLM5.2 main deploy docs
  - 原文：[Docs]fix GLM5.2 main deploy docs
  - 说明：<!-- BEFORE SUBMITTING, PLEASE READ -- <!-- - Please clarify what changes you are proposing. The purpose of this section is to outline the changes and how this PR fixes the issue. If possible, please consi

#### 2026-12-16

- [PR #26574](https://github.com/vllm-project/vllm-ascend/pull/26574) 已合并
  - 中文：[Doc][v0.34.0] 改进 terminology consistency in GLM5.2 tutorial
  - 原文：[Doc][v0.34.0] Improve terminology consistency in GLM5.2 tutorial
  - 说明：This PR improves wording and terminology consistency in the GLM5.2 tutorial doc, with no change to technical content: - Use the official product name AscendStore instead of Ascend Store . - Unify the disaggregation notation to PD - vLLM mai

#### 2026-12-14

- [PR #24230](https://github.com/vllm-project/vllm-ascend/pull/24230) 已合并
  - 中文：[Doc][Recipe] 新增 Ascend 950DT W8A8C8 MXFP8 PD 支持 to GLM-5.2 overlay
  - 原文：[Doc][Recipe] Add Ascend 950DT W8A8C8 MXFP8 PD support to GLM-5.2 overlay
  - 说明：更新 the existing zai-org/GLM-5.2 overlay with an Ascend 950DT (Atlas A5) W8A8C8 MXFP8 预填充/解码 disaggregated deployment lane, and aligns the existing 910B lane of the same file with the W8A8C8 naming. The overlay previously carrie

### GLM-4

#### 2026-12-28

- [PR #19269](https://github.com/vllm-project/vllm-ascend/pull/19269) 已关闭
  - 中文：[Feature][Model] 支持 Glm4MoeLiteForCausalLM on the xlite backend
  - 原文：[Feature][Model] Support Glm4MoeLiteForCausalLM on the xlite backend
  - 说明：This PR registers Glm4MoeLiteForCausalLM (GLM-4.7-Flash) in DeepseekV3XliteModel. supported architectures , so vLLM routes the model to the xlite backend on Ascend NPUs. The change is a single line: GLM-4.7-Flash is an MLA + MoE variant: It

#### 2026-12-17

- [PR #26521](https://github.com/vllm-project/vllm-ascend/pull/26521) 已合并
  - 中文：[BugFix][Model] 修复 GLM-5.3-Flash image and video profiling budgets
  - 原文：[BugFix][Model] Fix GLM-5.3-Flash image and video profiling budgets
  - 说明：Fixes 26519 The square GLM4V probe reserves 7,921 tokens for an 8,000-token image budget. Select the largest aligned rectangle that fits both the pixel budget and the vision rotary 缓存 along each axis. Limit video profiling to complete te

### GLM-4.7

#### 2026-12-28

- [PR #28769](https://github.com/vllm-project/vllm-ascend/pull/28769) 已合并
  - 中文：[Doc][Recipe] 对齐 GLM-4.7 Ascend labels, descriptions and runbooks with the naming spec
  - 原文：[Doc][Recipe] Align GLM-4.7 Ascend labels, descriptions and runbooks with the naming spec
  - 说明：Rewrites the text fields of recipes/overlays/zai-org/GLM-4.7.yaml so the overlay follows the recipe naming and runbook spec used across the Ascend overlays. Nothing else in the file changes: meta , hardware notes , strategy , features , var

#### 2026-12-23

- [PR #25115](https://github.com/vllm-project/vllm-ascend/pull/25115) 已合并
  - 中文：[Doc][配方] 添加 GLM-4.7 Ascend 叠加层
  - 原文：[Doc][Recipe] Add GLM-4.7 Ascend overlay
  - 说明：The base recipe for zai-org/GLM-4.7 (vllm-project/vllm) carries BF16 / FP8 / NVFP4 variants targeted at NVIDIA GPUs and AMD ROCm. No Ascend 配置 existed upstream. This PR adds the Ascend overlay with the three deployment lanes docu

### GLM-5.1

#### 2026-12-26

- [PR #18496](https://github.com/vllm-project/vllm-ascend/pull/18496) 已关闭
  - 中文：【特点】[xlite] XLite后端支持GLM-5.1 LI-C8
  - 原文：[Feature][xlite] Support GLM-5.1 LI-C8 for the XLite backend
  - 说明：[Feature][xlite] 支持 GLM-5.1 LI-C8 Connect the existing XLite LI-C8 implementation to vLLM-Ascend: - Recognize QK INT8 DYNAMIC in 量化 元数据. - Pass per-layer LI-C8 flags to XLite. - Preserve both INT8 索引器 keys and FP16 k

#### 2026-12-21

- [PR #25718](https://github.com/vllm-project/vllm-ascend/pull/25718) 已关闭
  - 中文：[Performance] Validate and 改进 GLM-5.1 MRV1/MRV2 parity on Ascend A2
  - 原文：[Performance] Validate and improve GLM-5.1 MRV1/MRV2 parity on Ascend A2
  - 说明：This addresses the GLM-5.1 W4A8 comparison in 9079. The MRV1/MRV2 comparison uses historical Ascend commit 3307459937f18712d0671f5caa7a3e12e6ad32c7 in the pre-squash archive. Main supports only MRV2. The single-node SIT checks one MRV2 serv
- [Issue #27322](https://github.com/vllm-project/vllm-ascend/issues/27322) 进行中
  - 中文：[Performance] GLM-5.1 W4A8 on Atlas A2 — MRV1 vs MRV2 with and without MTP
  - 说明：GLM-5.1 W4A8 on eight Ascend 910B3 devices for 9079. The original comparison and 25718 remain linked below. MTP3 retest with a local patch 6/6 sampled pairs and all replays now match with the compatibility option on in both runners. MRV2 ou

## Kimi

### Kimi K3

#### 2026-12-30

- [Issue #29520](https://github.com/vllm-project/vllm-ascend/issues/29520) 进行中
  - 中文：[RFC] 支持 HiSparse for Kimi K3.1 on Ascend A3 and A5
  - 原文：[RFC]: Support HiSparse for Kimi K3.1 on Ascend A3 and A5
  - 说明：Motivation. Kimi K3.1 combines 稀疏 注意力 (DSA) with Kimi Delta 注意力 (KDA). DSA retains the main KV history of a long prompt, but each 解码 step reads only the rows selected by the 索引器. KDA resumes from its convolution and
- [PR #27351](https://github.com/vllm-project/vllm-ascend/pull/27351) 已合并
  - 中文：[Performance][Attention] 启用 FA3 for Kimi K3 DSpark draft MLA on A3
  - 原文：[Performance][Attention] Enable FA3 for Kimi K3 DSpark draft MLA on A3
  - 说明：启用 FlashAttention 3 (FA3) for eligible Kimi K3 DSpark draft MLA 解码 on Ascend A3 . Target-model 注意力 and K3.1 selection rules stay unchanged. The MLA backend refactor will be handled in 29260. That PR separates A3 FA3 and A5 Fla
- [PR #29389](https://github.com/vllm-project/vllm-ascend/pull/29389) 草稿
  - 中文：[Feature][HiSparse] 支持 Kimi K3.1 KDA, packed 索引器, and multi-DP 解码 in layerwise HiSparse PD
  - 原文：[Feature][HiSparse] Support Kimi K3.1 KDA, packed Indexer, and multi-DP Decode in layerwise HiSparse PD
  - 说明：Enables Kimi-K3.1-Pro HiSparse 解码 and Model Runner V2 feature stacking on top of 26107 (layerwise Push with 预填充 PCP/DCP/卸载) and 28665 (packed C8 索引器 pages): - Layerwise SFA HiSparse Push with KDA state groups ( hisparse pd.
- [PR #29388](https://github.com/vllm-project/vllm-ascend/pull/29388) 进行中
  - 中文：[BugFix][KV Pool] 支持 PP + PCP + DCP layerwise MemCache KV 池化 for hybrid models
  - 原文：[BugFix][KV Pool] Support PP + PCP + DCP layerwise MemCache KV pooling for hybrid models
  - 说明：Fixes three issues blocking 预填充 PP + PCP + DCP layerwise MemCache KV 池化 ( AscendStoreConnector ) on hybrid models such as Kimi-K3.1-Pro : 1. Consistent PP stage ownership ( layerwise keys.py , memcache backend.py ) : Move get pp gr
- [PR #26281](https://github.com/vllm-project/vllm-ascend/pull/26281) 已关闭
  - 中文：[Feature][Kimi] 支持 Kimi K3.1 PD 分层 HiSparse，带 P 端 PP/DCP/PCP、KV 池化和 KV 卸载
  - 原文：[Feature][Kimi] Support Kimi K3.1 PD layerwise HiSparse with P-side PP/DCP/PCP, KV pooling, and KV offload
  - 说明：Building on 23038, this PR supports disaggregated Kimi K3.1 inference on Model Runner V2 with hybrid DSA and KDA caches. - 预填充 combines PP, PCP and DCP with layerwise KV 池化 through AscendStoreConnector , native CPU KV 卸载 and l

#### 2026-12-29

- [PR #29330](https://github.com/vllm-project/vllm-ascend/pull/29330) 草稿
  - 中文：[Feature][HiSparse] 支持 DSpark and pack draft KV pages for Kimi K3.1
  - 原文：[Feature][HiSparse] Support DSpark and pack draft KV pages for Kimi K3.1
  - 说明：Review the DSpark changes in commit 2 · Prerequisite 28665 启用 native HiSparse with DSpark for Kimi K3.1 and pack sliding-window draft KV pages into the 共享 device block stride. On A5 TP8, five BF16 draft layers occupy 320 KiB per nat
- [PR #29022](https://github.com/vllm-project/vllm-ascend/pull/29022) 已合并
  - 中文：[Doc][Recipe] 对齐 Kimi K3.1 Pro 共享 显存 and SSD setup with the tutorial
  - 原文：[Doc][Recipe] Align Kimi K3.1 Pro shared memory and SSD setup with the tutorial
  - 说明：Purpose This replaces 29008 with the same changes in a single commit based on main . Keep the Kimi K3.1 Pro recipes for Ascend 910C (A3) and 950DT consistent with the 更新 deployment tutorial. Implementation - Set the Docker 共享 memor
- [PR #29021](https://github.com/vllm-project/vllm-ascend/pull/29021) 已合并
  - 中文：[Doc][v0.34.0] 更新 Kimi K3.1 Pro deployment examples and 精度 scores
  - 原文：[Doc][v0.34.0] Update Kimi K3.1 Pro deployment examples and accuracy scores
  - 说明：Purpose This replaces 29007 with the same changes in a single commit based on releases/v0.34.0 . This is the releases/v0.34.0 counterpart of the main branch 更新. Keep the Kimi K3.1 Pro deployment examples and reported 精度 results cu
- [PR #29262](https://github.com/vllm-project/vllm-ascend/pull/29262) 草稿
  - 中文：[BugFix][MoE] Workaround Kimi K3.1 Pro MegaMoE combine stall on Ascend 950 EP32
  - 说明：Purpose : 避免 MegaMoe combine stalls and request timeouts on large batches under skewed expert 路由 when 服务 Kimi K3.1 ( model type == "kimi k31" ) on Ascend 950 (A5) with ep size == 32 ( 启用 融合 mc2=2 ). - Implementation :
- [PR #29260](https://github.com/vllm-project/vllm-ascend/pull/29260) 草稿
  - 中文：[Performance][Attention] 启用 Kimi K3 FA3 解码 and skip redundant token-count sync on A3
  - 原文：[Performance][Attention] Enable Kimi K3 FA3 decode and skip redundant token-count sync on A3
  - 说明：Stacked on 26415. Review the K3-only delta after the backend refactor. Both PRs target upstream main , so the Files changed tab includes the parent until that change lands. 启用 AscendFlashAttnV3MLABackend for eligible A3 Kimi K3 target d
- [PR #29253](https://github.com/vllm-project/vllm-ascend/pull/29253) 草稿
  - 中文：[BugFix][Kimi] 避免 counting PCP twice when sizing recurrent states
  - 原文：[BugFix][Kimi] Avoid counting PCP twice when sizing recurrent states
  - 说明：Kimi K3 and K3.1 can fail during startup with a valid TP4 × PCP2, DCP8 配置. The KDA state-shape helper folds PCP into TP to size the heads on each rank. When Kimi 切换 to its text 配置, with hf 配置 revalidates that
- [PR #29234](https://github.com/vllm-project/vllm-ascend/pull/29234) 进行中
  - 中文：[CI] 新增 每周 cases Kimi-K3.1-Pro-w4a8
  - 原文：[CI] add weekly cases Kimi-K3.1-Pro-w4a8
  - 说明：<!-- BEFORE SUBMITTING, PLEASE READ -- <!-- - Please clarify what changes you are proposing. The purpose of this section is to outline the changes and how this PR fixes the issue. If possible, please consi
- [PR #27781](https://github.com/vllm-project/vllm-ascend/pull/27781) 已合并
  - 中文：[Refactor][PR #61452 8] 迁移 Kimi K3 and K3.1 缓存 planners to native KVCacheLayerConfig and KVCacheGroup
  - 原文：[Refactor][PR #61452 8] Migrate Kimi K3 and K3.1 cache planners to native KVCacheLayerConfig and KVCacheGroup
  - 说明：Part of 26398 (Stage C — PR 8; reference PoC: 26394). Migrates the Kimi K3 and Kimi K3.1 KV 缓存 planners ( vllm ascend/models/kimi k3/缓存 配置.py and vllm ascend/models/kimi k3/paired sfa 缓存.py ) and their AscendKVCacheConfigBuilde
- [PR #28669](https://github.com/vllm-project/vllm-ascend/pull/28669) 已合并
  - 中文：[Test][Nightly] Check APC reuse, DSpark activity and latency in Kimi K3.1 Pro A3 1P1D
  - 说明：The dedicated Kimi K3.1 Pro APC jobs moved to 每周 in 28586. This PR restores daily coverage of 前缀 reuse and KV transfer within the five existing A3 1P1D benchmarks. It adds no model launches or inference requests. How the existing he

#### 2026-12-28

- [PR #29044](https://github.com/vllm-project/vllm-ascend/pull/29044) 草稿
  - 中文：[BugFix][v0.34.0] Reserve internal DSpark capacity for Kimi PD graph replay
  - 说明：This is a separate experiment for the review request on 28973. The V2 runner and 注意力 layouts are unchanged. On Kimi K3.1 DSpark 解码 nodes using the recompute 调度器, graph-dependent fine-grained TP, FULL 解码 ONLY and no prefi
- [PR #29020](https://github.com/vllm-project/vllm-ascend/pull/29020) 已合并
  - 中文：[Doc] 更新 Kimi K3.1 Pro deployment examples and 精度 scores
  - 原文：[Doc] Update Kimi K3.1 Pro deployment examples and accuracy scores
  - 说明：Purpose This replaces 29006 with the same changes in a single commit based on main . Keep the Kimi K3.1 Pro deployment examples and reported 精度 results current for Atlas 800I A3 and Ascend 950DT. Implementation - Set --shm-size=300g i
- [PR #29008](https://github.com/vllm-project/vllm-ascend/pull/29008) 已关闭
  - 中文：[Doc][Recipe] 对齐 Kimi K3.1 Pro 共享 显存 and SSD setup with the tutorial
  - 原文：[Doc][Recipe] Align Kimi K3.1 Pro shared memory and SSD setup with the tutorial
  - 说明：Purpose Keep the Kimi K3.1 Pro recipes for Ascend 910C (A3) and 950DT consistent with the 更新 deployment tutorial. Implementation - Set the Docker 共享 显存 limit to 300g in the Ascend presets and pool 配置. Keep the guidan
- [PR #29007](https://github.com/vllm-project/vllm-ascend/pull/29007) 已关闭
  - 中文：[Doc][v0.34.0] 更新 Kimi K3.1 Pro deployment examples and 精度 scores
  - 原文：[Doc][v0.34.0] Update Kimi K3.1 Pro deployment examples and accuracy scores
  - 说明：Purpose This is the releases/v0.34.0 counterpart of the main branch 更新. Keep the Kimi K3.1 Pro deployment examples and reported 精度 results current for Atlas 800I A3 and Ascend 950DT. Implementation - Set --shm-size=300g in all fou
- [PR #29006](https://github.com/vllm-project/vllm-ascend/pull/29006) 已关闭
  - 中文：[Doc] 更新 Kimi K3.1 Pro deployment examples and 精度 scores
  - 原文：[Doc] Update Kimi K3.1 Pro deployment examples and accuracy scores
  - 说明：Purpose Keep the Kimi K3.1 Pro deployment examples and reported 精度 results current for Atlas 800I A3 and Ascend 950DT. Implementation - Set --shm-size=300g in all four Docker examples for Ubuntu and openEuler. Retain the sizing guidan
- [PR #26191](https://github.com/vllm-project/vllm-ascend/pull/26191) 已合并
  - 中文：[Doc][Recipe] 新增 four-node A3 mixed-服务 preset to Kimi-K3 overlay
  - 原文：[Doc][Recipe] Add four-node A3 mixed-serving preset to Kimi-K3 overlay
  - 说明：[python] Adds a multi node tp dp preset for the ascend w4a8 variant on ascend 910c , so the verified four-node mixed-服务 lane (DP4 / TP16 / EP64) renders as a preset like the existing 950DT lane, and declares supported frontends: on bot
- [PR #28954](https://github.com/vllm-project/vllm-ascend/pull/28954) 进行中
  - 中文：[BugFix][RLHF] 修复 Kimi-K3 共享-expert MXFP8 reloads and test NPU IPC
  - 原文：[BugFix][RLHF] Fix Kimi-K3 shared-expert MXFP8 reloads and test NPU IPC
  - 说明：Purpose. 修复 MXFP8 reloading for Kimi-K3's 共享 gate/up projection and 新增 one Ascend 950 E2E case for unpacked direct NPU IPC. After 22941 switched MXFP8 Linear to vLLM's post-load flag, the Kimi override still checked mxfp8 transformed
- [PR #28953](https://github.com/vllm-project/vllm-ascend/pull/28953) 草稿
  - 中文：[BugFix][Quantization] Keep MXFP4 scheme detection from changing the model hash
  - 说明：Fixes 28950. Kimi K3.1 Pro missed warm Memcache prefixes when 调度器 and worker @layout digests differed. Upstream vLLM passes the HF 量化 dictionary to from 配置() . Ascend's MXFP4 detection 新增 group size=32 through that re
- [PR #27832](https://github.com/vllm-project/vllm-ascend/pull/27832) 已合并
  - 中文：[Performance][SpecDecode] Use device lengths for GLM-5.2 and Kimi-K3.1-Pro MLA DSpark with DCP
  - 说明：For 24277, 移除 the 每步 CPU snapshot of corrected token counts when both the target and the DSpark draft can read device lengths under DCP. Three changes connect draft 加载, backend selection and the runner's decision to copy. - L
- [PR #28896](https://github.com/vllm-project/vllm-ascend/pull/28896) 进行中
  - 中文：[BugFix] Isolate the PP missing-layer 缓存 in the Kimi K3 gate 加载 test
  - 原文：[BugFix] Isolate the PP missing-layer cache in the Kimi K3 gate loading test
  - 说明：Purpose The Kimi K3 gate 加载 test can fail with KeyError: 'layers.1.self attn.g proj.权重' in CPU CI. The test places a PPMissingLayer at index 1 and expects the loader to skip its 权重. vLLM caches missing layer prefixes by id(mod
- [Issue #28876](https://github.com/vllm-project/vllm-ascend/issues/28876) 进行中
  - 中文：[RFC] Exploring Further 共享/Routed 重叠 and Triton SiTU Fusion for Kimi K3 Latent MoE 解码 on Ascend
  - 原文：[RFC]: Exploring Further Shared/Routed Overlap and Triton SiTU Fusion for Kimi K3 Latent MoE Decode on Ascend
  - 说明：Motivation. vllm-ascend already provides strong Kimi K3 支持 ( 13452) and staged Latent MoE 重叠 ( 25077). While experimenting with Kimi K3 single-layer 解码 ( hidden=7168 , latent=3584 , inner=3072 , experts=896 , top k=16 , 共享
- [PR #28871](https://github.com/vllm-project/vllm-ascend/pull/28871) 进行中
  - 中文：[Test][Weekly] Share APC service launches across Kimi K3.1 Pro A3 1P1D checks
  - 说明：The two Kimi K3.1 Pro A3 每周 jobs each load the same 1P1D deployment twice. This PR lets the functional and performance checks share one deployment per Automatic 前缀缓存 (APC) setting, reducing the number of service launches from

#### 2026-12-27

- [PR #27955](https://github.com/vllm-project/vllm-ascend/pull/27955) 已合并
  - 中文：[Refactor][Attention] Share head-parallel projections and 权重 sharding for GLM, Kimi and Qwen
  - 原文：[Refactor][Attention] Share head-parallel projections and weight sharding for GLM, Kimi and Qwen
  - 说明：GLM-5.3-Flash KDA now uses the head-parallel projections 共享 by Kimi K3.1 KDA and Qwen GDN. This removes duplicate GLM projection and 权重-加载 code while keeping the 检查点 shards and recurrent state aligned. - Compute the head

#### 2026-12-26

- [PR #28665](https://github.com/vllm-project/vllm-ascend/pull/28665) 进行中
  - 中文：[Performance][HiSparse] 减少 Kimi K3.1 KV 缓存 padding by packing C8 索引器 pages
  - 原文：[Performance][HiSparse] Reduce Kimi K3.1 KV cache padding by packing C8 Indexer pages
  - 说明：减少 device KV 缓存 padding for Kimi K3.1 with HiSparse on Ascend A3 and A5 while preserving 128-token 前缀 reuse. At TP8, the 24 C8 索引器 layers occupy 390 KiB on A3 and 396 KiB on A5 per native page. Each 820 KiB device block has r
- [PR #28586](https://github.com/vllm-project/vllm-ascend/pull/28586) 已合并
  - 中文：[CI] Move Kimi K3 MRV2 and K3.1 APC cases to 每周 A3
  - 原文：[CI] Move Kimi K3 MRV2 and K3.1 APC cases to weekly A3
  - 说明：减少 the 夜间 A3 scheduling load while retaining 每周 coverage for three Kimi scenarios. - Purpose: Run Kimi K3 MRV2 and Kimi K3.1 APC functional/performance coverage in the 每周 matrix. - Implementation: 移除 the three registrat

#### 2026-12-25

- [PR #27563](https://github.com/vllm-project/vllm-ascend/pull/27563) 已合并
  - 中文：[Feature][Kimi] 支持 native MXFP4 权重 for Kimi K3 and K3.1
  - 原文：[Feature][Kimi] Support native MXFP4 weights for Kimi K3 and K3.1
  - 说明：Native Kimi K3.1 检查点 can fail during ModelConfig creation with mxfp4 量化 is currently not supported in npu . The failure happens before any 权重 are loaded. The 检查点 uses two separate fields. quant method = "compre
- [PR #23618](https://github.com/vllm-project/vllm-ascend/pull/23618) 已合并
  - 中文：[Feature][KV池]kimi k3适配Layerwise复用sharedbuffer
  - 原文：[Feature][KV pool]kimi k3 adapt Layerwise reuse sharedbuffer
  - 说明：启用 Kimi K3 ( kimi linear ) 预填充 workers to reuse device buffers for MLA and KDA with the Memcache backend. Layer 0 stays resident by default, and draft layers stay out of rotation. Yes —
- [PR #25827](https://github.com/vllm-project/vllm-ascend/pull/25827) 已合并
  - 中文：[Test][Nightly] 新增 paired 前缀缓存 checks for Kimi K3 and K3.1 Pro on Ascend
  - 原文：[Test][Nightly] Add paired prefix cache checks for Kimi K3 and K3.1 Pro on Ascend
  - 说明：Kimi 精度 checks can pass even when the engine recomputes every prompt. This PR adds three 夜间 jobs covering four automatic 前缀缓存 (APC) cases. They use separate ON and OFF service launches and the same tokenized inputs. The
- [PR #28372](https://github.com/vllm-project/vllm-ascend/pull/28372) 进行中
  - 中文：[Feature][Quantization] 支持 GLM-5.4 MXFP4 + FP8 through the 共享 Ascend MXFP4 配置
  - 原文：[Feature][Quantization] Support GLM-5.4 MXFP4 + FP8 through the shared Ascend MXFP4 config
  - 说明：Inferact/GLM-5.4-MXFP4-FP8 stores packed MXFP4 experts and channelwise FP8 projections in standard safetensors shards. vLLM also uses the mxfp4 name for Kimi K3's packed compressed-tensors recipe. The 共享 registration selects the parser
- [PR #28286](https://github.com/vllm-project/vllm-ascend/pull/28286) 已合并
  - 中文：[Doc][v0.30.0] Correct the Kimi K3 检查点 link for 950DT
  - 原文：[Doc][v0.30.0] Correct the Kimi K3 checkpoint link for 950DT
  - 说明：Fixes 25897 on releases/v0.30.0 . Section 3.1 currently sends 950DT users to the same Kimi K3 检查点 as A2 and A3 users. This backports the two target-权重 rows from main, following 23167. The 950DT row links to Kimi-K3-w4a8-mxfp-QuaR

#### 2026-12-24

- [PR #28330](https://github.com/vllm-project/vllm-ascend/pull/28330) 草稿
  - 中文：[Feature][KV Pool] Adapt and validate layerwise buffer reuse for Kimi K3.1 Pro
  - 说明：Follow-up to 23618 for Kimi K3.1 Pro. Purpose — K3.1 uses the same kimi linear text model as K3. Its 稀疏 注意力 layers also have separate 索引器 pages. With 共享 buffers 启用, the previous policy rotated main KV and KDA state wh
- [Issue #23523](https://github.com/vllm-project/vllm-ascend/issues/23523) 已关闭
  - 中文：[Bug]: Kimi K3 thinking 模式下部分视觉请求退化为连续 `!`，耗尽输出 token 后无最终回答
- [PR #27377](https://github.com/vllm-project/vllm-ascend/pull/27377) 已合并
  - 中文：[BugFix][Attention] Mask empty KV chunks during MLA 预填充 to prevent repeated exclamation marks
  - 原文：[BugFix][Attention] Mask empty KV chunks during MLA prefill to prevent repeated exclamation marks
  - 说明：Kimi-K3 can generate a 序列 of ! tokens when requests with different history lengths share a chunked MLA 预填充 batch. A history chunk may contain keys and values for one request and none for another. On the 融合 注意力 path withou
- [PR #28092](https://github.com/vllm-project/vllm-ascend/pull/28092) 已合并
  - 中文：[Doc][Recipe] 对齐 Kimi K3.1 Pro PD presets with the 910C and 950DT tutorial
  - 原文：[Doc][Recipe] Align Kimi K3.1 Pro PD presets with the 910C and 950DT tutorial
  - 说明：对齐 the Kimi K3.1 Pro Ascend overlay with the deployment examples in 28089. Users should be able to select the same hardware and scenario in Recipes and get the corresponding 预填充 and 解码 topology, context limit and KV transfer sett
- [PR #28206](https://github.com/vllm-project/vllm-ascend/pull/28206) 进行中
  - 中文：[Refactor] Register Kimi K3.1 model 配置 hooks instead of patch-time registration
  - 原文：[Refactor] Register Kimi K3.1 model config hooks instead of patch-time registration
  - 说明：Move Kimi K3.1's model-配置 behaviour out of the patch layer and onto vLLM's public model-配置 hook registry: - 移除 AscendKimiModelConfig and KimiK31TextConfig from vllm ascend/patch/platform/patch kimi k31 配置.py . The patch modu
- [PR #28089](https://github.com/vllm-project/vllm-ascend/pull/28089) 已合并
  - 中文：[Doc] 对齐 Kimi K3.1 Pro PD examples and 支持 matrix for A3 and 950DT
  - 原文：[Doc] Align Kimi K3.1 Pro PD examples and support matrix for A3 and 950DT
  - 说明：The Kimi K3.1 Pro tutorial previously used the 16-node A3 layout for multiple deployment modes. This made it hard to tell which hosts to start and which KV transfer settings to use. Sections 5.1–5.4 now separate the four scenarios and give
- [PR #28090](https://github.com/vllm-project/vllm-ascend/pull/28090) 已合并
  - 中文：[Doc][v0.34.0] 对齐 Kimi K3.1 Pro PD examples and 支持 matrix for A3 and 950DT
  - 原文：[Doc][v0.34.0] Align Kimi K3.1 Pro PD examples and support matrix for A3 and 950DT
  - 说明：Bring the Kimi K3.1 Pro deployment instructions from 28089 to releases/v0.34.0 . The release tutorial needs distinct launch instructions for each scenario so that users can select the correct host count, context length and KV connectors. -
- [PR #28118](https://github.com/vllm-project/vllm-ascend/pull/28118) 进行中
  - 中文：[Test] 新增 Kimi-K3 expert16-top8-100B BF16 A3-560T 夜间 performance case
  - 原文：[Test] Add Kimi-K3 expert16-top8-100B BF16 A3-560T nightly performance case
  - 说明：新增 BF16 model-level performance watchkeeping coverage for the 93-layer Kimi-K3 expert16-top8-100B 检查点 on the A3-560T single-node 夜间 matrix, following the structure of the merged DeepSeek-V4-Flash-DSpark-BF16-A3 case. - Case: Ki
- [PR #28117](https://github.com/vllm-project/vllm-ascend/pull/28117) 进行中
  - 中文：[Test] 新增 Kimi-K3.1 BF16-4L A3-560T 夜间 performance case
  - 原文：[Test] Add Kimi-K3.1 BF16-4L A3-560T nightly performance case
  - 说明：新增 BF16 model-level performance watchkeeping coverage for the four-layer Kimi-K3.1 BF16 检查点 on the A3-560T single-node 夜间 matrix, following the structure of the merged DeepSeek-V4-Flash-DSpark-BF16-A3 case. - Case: Kimi-K3.1-BF

#### 2026-12-23

- [PR #24186](https://github.com/vllm-project/vllm-ascend/pull/24186) 已合并
  - 中文：[Performance][Kimi-K3.1] Reuse KDA 注意力 元数据 across KV 缓存 groups
  - 原文：[Performance][Kimi-K3.1] Reuse KDA attention metadata across KV cache groups
  - 说明：Reduces CPU overhead in Model Runner V2 on Ascend A3 and A5 by reusing KDA 注意力 元数据 across compatible KV 缓存 groups. Kimi K3.1 Pro normally partitions its 69 KDA layers into 3 缓存 groups, which can expand to 69 groups under th
- [PR #25186](https://github.com/vllm-project/vllm-ascend/pull/25186) 已合并
  - 中文：[Test][RLHF] Cover Kimi K3.1 Pro TP2 layerwise unpacked IPC 权重 transfer
  - 原文：[Test][RLHF] Cover Kimi K3.1 Pro TP2 layerwise unpacked IPC weight transfer
  - 说明：Extends the Kimi K3 TP2 layerwise unpacked IPC test from 22064 to the Kimi K3.1 Pro text tower. 22064 is now merged. This PR reuses its 检查点 generator, IPC runner and KDA 加载 修复 from main. The reduced BF16 case uses three KDA lay
- [PR #23173](https://github.com/vllm-project/vllm-ascend/pull/23173) 已关闭
  - 中文：[Refactor][Attention] Share head-parallel projections and 权重 sharding for GLM, Kimi and Qwen
  - 原文：[Refactor][Attention] Share head-parallel projections and weight sharding for GLM, Kimi and Qwen
  - 说明：GLM-5.3-Flash KDA now uses the same head-parallel projection classes as Kimi K3.1 KDA and Qwen GDN. This removes GLM's duplicate projection classes and keeps projection 权重 and recurrent state aligned on the same TP × PCP head shards. -
- [Issue #27950](https://github.com/vllm-project/vllm-ascend/issues/27950) 进行中
  - 中文：[Bug] Kimi K3 loses KDA state across DSpark 解码 steps with Memcache layerwise 共享 buffers
  - 原文：[Bug]: Kimi K3 loses KDA state across DSpark decode steps with Memcache layerwise shared buffers
  - 说明：With Kimi K3 on 23618 ( b3dd855d ), 预填充 with one output token passes. During multi-step DSpark 解码, a request for a four-word reply produces the four expected words, emits an incorrect end marker, then continues generating unrelated
- [PR #19126](https://github.com/vllm-project/vllm-ascend/pull/19126) 已关闭
  - 中文：[BugFix] 遵循 normalized YaRN 注意力 factor in MLA
  - 原文：[BugFix] Honor normalized YaRN attention factor in MLA
  - 说明：Port the normalized YaRN selection from to the Ascend DeepSeek MLA constructor and its GLM5Next / Kimi K3 counterparts. These constructors still read apply yarn scaling , which may be absent after 配置 normalization. With 注意力

#### 2026-12-22

- [PR #27416](https://github.com/vllm-project/vllm-ascend/pull/27416) 已关闭
  - 中文：[BugFix][Attention][v0.34.0] Prevent repeated exclamation marks from empty MLA 预填充 chunks
  - 原文：[BugFix][Attention][v0.34.0] Prevent repeated exclamation marks from empty MLA prefill chunks
  - 说明：Backport of 27377 to releases/v0.34.0 for 23523. Kimi-K3 can emit repeated ! tokens until the output limit when requests with different amounts of cached history share a chunked MLA 预填充 batch. A history chunk may contain KV tokens for o
- [PR #26972](https://github.com/vllm-project/vllm-ascend/pull/26972) 已合并
  - 中文：[CI] Combine Kimi K3.1 Pro E256 A3 1P1D performance and GSM8K 夜间 tests
  - 原文：[CI] Combine Kimi K3.1 Pro E256 A3 1P1D performance and GSM8K Nightly tests
  - 说明：Run one 300-prompt GSM8K round after the last 缓存 snapshot in the Kimi K3.1 Pro A3 five-scene job. Use the original 精度 job name Kimi-K3.1-Pro-W4A8-E256-A3-1P1D for the combined YAML and its single 夜间 registration. This replaces
- [PR #14126](https://github.com/vllm-project/vllm-ascend/pull/14126) 已关闭
  - 中文：[feature][Kimi-K3] 支持 Kimi-K3 DCP 解码 context parallelism on Ascend
  - 原文：[feature][Kimi-K3] Support Kimi-K3 DCP decode context parallelism on Ascend
  - 说明：Upstream vLLM already provides the 解码-context-parallel 配置 and 调度器 元数据 used by the Kimi-K3 path. vLLM Ascend also contains the MLA context-parallel backend, but the Kimi-K3 A3 解码 path is not currently runnable w
- [PR #25010](https://github.com/vllm-project/vllm-ascend/pull/25010) 已关闭
  - 中文：[Feature][HiSparse] 新增 1M-context Kimi PD for A3 local TP
  - 原文：[Feature][HiSparse] Add 1M-context Kimi PD for A3 local TP
  - 说明：新增 the Kimi K3.1 HiSparse P/D path for Ascend A3 local TP and a 1,048,576-token context. This PR contains the Kimi 缓存 layout adapted from 24470 and the DCP Host Source Pull changes adapted from 24103. Both changes are included in this d
- [Issue #13204](https://github.com/vllm-project/vllm-ascend/issues/13204) 已关闭
  - 中文：[Bug] kimi-k3 json格式化输出报错kimi_k3_xtml.KimiK3XTMLParseError: K3 think block must be followed by a response block
  - 原文：[Bug]: kimi-k3 json格式化输出报错kimi_k3_xtml.KimiK3XTMLParseError: K3 think block must be followed by a response block

#### 2026-12-21

- [PR #27564](https://github.com/vllm-project/vllm-ascend/pull/27564) 已合并
  - 中文：[v0.34.0][Feature][Kimi] 支持 native MXFP4 权重 for Kimi K3 and K3.1
  - 原文：[v0.34.0][Feature][Kimi] Support native MXFP4 weights for Kimi K3 and K3.1
  - 说明：Native Kimi K3.1 检查点 can fail during ModelConfig creation with mxfp4 量化 is currently not supported in npu . The failure happens before any 权重 are loaded. The 检查点 uses two separate fields. quant method = "compre
- [Issue #24677](https://github.com/vllm-project/vllm-ascend/issues/24677) 已关闭
  - 中文：[Doc] HCCL_EXEC_TIMEOUT inconsistencies: 204/2040 values re-introduced after #23163 (PD tutorials, Kimi K3.1 Pro, recipes, SIT configs, zh_CN)
  - 原文：[Doc]: HCCL_EXEC_TIMEOUT inconsistencies: 204/2040 values re-introduced after #23163 (PD tutorials, Kimi K3.1 Pro, recipes, SIT configs, zh_CN)
  - 说明：PR 23163 (merged 2026-11-25) standardized all explicit export HCCL EXEC TIMEOUT assignments in model tutorials to 3600 (84 substitutions across 9 model docs). I verified that at the 合并 commit (a6c56dac63) Kimi-K3.1-Pro.md was fully stand
- [PR #27446](https://github.com/vllm-project/vllm-ascend/pull/27446) 已合并
  - 中文：[BugFix][v0.34.0][Kimi] 对齐 GQA and MLA DSpark auxiliary capture with vLLM
  - 原文：[BugFix][v0.34.0][Kimi] Align GQA and MLA DSpark auxiliary capture with vLLM
  - 说明：Kimi DSpark on Ascend selected the auxiliary hidden states by draft architecture. The GQA loader forced the pre-normalization AttnRes mixture, while the MLA loader forced the running residual sum. This ignored the upstream 切换 and could
- [PR #21903](https://github.com/vllm-project/vllm-ascend/pull/21903) 已合并
  - 中文：[Refactor][MRV2] 为 Kimi K3 和 K3.1Pro 复用统一的 KV 缓存分配
  - 原文：[Refactor][MRV2] Reuse unified KV cache allocation for Kimi K3 and K3.1Pro
  - 说明：Unified allocation — Kimi K3 and K3.1 Pro now use the unified MRV2 KV 缓存 allocator. - MLA backend 拆分 — FIA and FlashMLA still share AscendMLABackend in this PR. Follow-up 23913 splits them into separate backends. - Component layout
- [PR #25772](https://github.com/vllm-project/vllm-ascend/pull/25772) 已关闭
  - 中文：[Performance][SpecDecode] Refresh FlashMLA draft 解码 元数据 inside FULL graph replay
  - 原文：[Performance][SpecDecode] Refresh FlashMLA draft decode metadata inside FULL graph replay
  - 说明：Kimi K3.1 DFlash2 (DFlash2 MLA draft) pays a per-propose host 注意力-元数据 build before every FULL ACL graph replay. GQA DSpark drafts skip this build because AscendFlashAttentionBackend declares supports draft 解码 元数据 更新
- [PR #27329](https://github.com/vllm-project/vllm-ascend/pull/27329) 已合并
  - 中文：[Doc][Recipe] 对齐 Kimi K3.1 Pro A3 presets with the 16-node 8P+8D tutorial
  - 原文：[Doc][Recipe] Align Kimi K3.1 Pro A3 presets with the 16-node 8P+8D tutorial
  - 说明：更新 the Ascend 910C presets in recipes/overlays/moonshotai/Kimi-K3.1-Pro.yaml to match the 16-node A3 deployment in 27327. Two four-node 预填充 instances share one eight-node 解码 instance. The previous 4P+4D settings would register t
- [PR #18332](https://github.com/vllm-project/vllm-ascend/pull/18332) 已关闭
  - 中文：[CI][Model] 新增 Kimi K3 MXFP QuaRot A5 four-node PD 夜间 coverage
  - 原文：[CI][Model] Add Kimi K3 MXFP QuaRot A5 four-node PD nightly coverage
  - 说明：Adds a four-node A5 2P + 2D 夜间用例 for Eco-Tech/Kimi-K3-w4a8-mxfp-quarot , with 8 NPUs per node. - Nodes 0–1: 预填充; nodes 2–3: 解码. Each side has an independent TP8/DP2/EP16 world, ranks 0–1 and master/RPC endpoint. - Reuses the
- [PR #27409](https://github.com/vllm-project/vllm-ascend/pull/27409) 已合并
  - 中文：[Doc] 更新 Kimi K3.1 Pro A3 支持 matrix for EPLB and fine-grained TP
  - 原文：[Doc] Update Kimi K3.1 Pro A3 support matrix for EPLB and fine-grained TP
  - 说明：This resubmits 27390 with the same commit ( b40a926eba ). The original PR showed a pending 必填 check even after the CI gate reported success. Only one of these PRs needs to be merged. The 16-node A3 解码 example from 27327 enables dy
- [PR #25896](https://github.com/vllm-project/vllm-ascend/pull/25896) 已关闭
  - 中文：[BugFix][v0.34.0] 修复 Kimi GQA 缓存 capacity and Mooncake sliding-window transfers
  - 原文：[BugFix][v0.34.0] Fix Kimi GQA cache capacity and Mooncake sliding-window transfers
  - 说明：Resubmits 25832 for v0.34.0, backporting 25577 and 25824. Kimi K3.1 can lose long-context capacity or fail its first Mooncake transfer when 预填充 and 解码 use different page sizes. This fixes DSpark 缓存 sizing, aligns transfers by phy
- [PR #25733](https://github.com/vllm-project/vllm-ascend/pull/25733) 已关闭
  - 中文：[Feature][v0.34.0][A3] Integrate Kimi K3.1 HiSparse with DSpark and packed 索引器 pages
  - 原文：[Feature][v0.34.0][A3] Integrate Kimi K3.1 HiSparse with DSpark and packed Indexer pages
  - 说明：启用 Kimi K3.1 HiSparse on A3 using the native v0.34 缓存 planner. A hybrid model needs separate ownership for 稀疏 MLA, the 索引器, KDA state and optional DSpark KV. Padding every 索引器 allocation to the KDA stride also wastes most
- [PR #25732](https://github.com/vllm-project/vllm-ascend/pull/25732) 已关闭
  - 中文：[Feature][v0.34.0][A3] 启用 layerwise 预填充 KV 卸载 for Kimi K3.1
  - 原文：[Feature][v0.34.0][A3] Enable layerwise prefill KV offload for Kimi K3.1
  - 说明：What this PR does Kimi K3.1 预填充 can use layerwise KV 卸载 through AscendStore with use layerwise and layerwise num 共享 buffers . This uses the existing GLM-compatible planner and allocator. Kimi's packed INT8 SFA and 索引器 pages
- [PR #27388](https://github.com/vllm-project/vllm-ascend/pull/27388) 已合并
  - 中文：[Doc][v0.34.0] 更新 Kimi K3.1 Pro A3 支持 matrix for EPLB and fine-grained TP
  - 原文：[Doc][v0.34.0] Update Kimi K3.1 Pro A3 support matrix for EPLB and fine-grained TP
  - 说明：The 16-node A3 解码 example from 27328 enables dynamic 专家并行 load balancing (EPLB) and uses local TP16. The Kimi-K3.1-Pro 支持 matrix still lists EPLB as unverified and four fine-grained TP components as unsupported. This PR
- [PR #27335](https://github.com/vllm-project/vllm-ascend/pull/27335) 已合并
  - 中文：[Performance][Kimi][v0.34.0] Skip host length waits for unsharded GQA DSpark
  - 说明：Kimi K3.1 with a Qwen3 GQA DSpark draft can still copy rejection-corrected token counts to the host and wait on the copy event every step when the target has DCP=1. In this case there is no 共享 device 元数据 producer, even when every a
- [PR #27390](https://github.com/vllm-project/vllm-ascend/pull/27390) 进行中
  - 中文：[Doc] 更新 Kimi K3.1 Pro A3 支持 matrix for EPLB and fine-grained TP
  - 原文：[Doc] Update Kimi K3.1 Pro A3 support matrix for EPLB and fine-grained TP
  - 说明：The 16-node A3 解码 example from 27327 enables dynamic 专家并行 load balancing (EPLB) and uses local TP16. The Kimi-K3.1-Pro 支持 matrix still lists EPLB as unverified and four fine-grained TP components as unsupported. This PR
- [PR #27328](https://github.com/vllm-project/vllm-ascend/pull/27328) 已合并
  - 中文：[Doc][v0.34.0] 更新 Kimi K3.1 Pro A3 PD examples to 16 nodes (8P+8D)
  - 原文：[Doc][v0.34.0] Update Kimi K3.1 Pro A3 PD examples to 16 nodes (8P+8D)
  - 说明：Apply the A3 tutorial 更新 from 27327 to releases/v0.34.0 . The previous eight-node example starts only four 解码 ranks. The 16-node A3 layout needs two four-node 预填充 instances and one 共享 eight-node 解码 instance. - Keep --nno
- [PR #27327](https://github.com/vllm-project/vllm-ascend/pull/27327) 已合并
  - 中文：[Doc] 更新 Kimi K3.1 Pro A3 PD examples to 16 nodes (8P+8D)
  - 原文：[Doc] Update Kimi K3.1 Pro A3 PD examples to 16 nodes (8P+8D)
  - 说明：更新 the basic, 1M and pooled PD examples in docs/source/tutorials/models/Kimi-K3.1-Pro.md . The previous eight-node example starts only four 解码 ranks. The 16-node A3 layout needs two four-node 预填充 instances and one 共享 eight-n
- [PR #22064](https://github.com/vllm-project/vllm-ascend/pull/22064) 已合并
  - 中文：[BugFix][RLHF] 新增 Kimi-K3 TP2 权重-transfer coverage and 修复 严格 检查点 加载
  - 原文：[BugFix][RLHF] Add Kimi-K3 TP2 weight-transfer coverage and fix strict checkpoint loading
  - 说明：新增 a TP2 IPC 权重-transfer 回退 for the reduced BF16 Kimi-K3 text model. Each round sends a different payload and must match its own cold-start reference exactly in generated text and token logprobs. The two references must differ.
- [PR #27334](https://github.com/vllm-project/vllm-ascend/pull/27334) 进行中
  - 中文：[Performance][Kimi] Skip host length waits for unsharded GQA DSpark
  - 说明：Kimi K3.1 with a Qwen3 GQA DSpark draft can still copy rejection-corrected token counts to the host and wait on the copy event every step when the target has DCP=1. In this case there is no 共享 device 元数据 producer, even when every a

#### 2026-12-20

- [Issue #27288](https://github.com/vllm-project/vllm-ascend/issues/27288) 进行中
  - 中文：[Bug]：在 Kimi K3 预填充期间，A5 MegaMoE 路由 DP 填充，导致启用 enable_fused_mc2=2 时 TTFT 非常高
  - 原文：[Bug]: A5 MegaMoE routes DP padding during Kimi K3 prefill, causing very high TTFT with enable_fused_mc2=2

#### 2026-12-19

- [PR #27001](https://github.com/vllm-project/vllm-ascend/pull/27001) 已关闭
  - 中文：[Doc][方案] 根据 A3 和 950DT PD 教程调整 Kimi K3.1 Pro 预设
  - 原文：[Doc][Recipe] Align Kimi K3.1 Pro presets with the A3 and 950DT PD tutorial
  - 说明：对齐 the generated Kimi K3.1 Pro commands with the tutorial 更新 in 26954 and 27010. All five Ascend presets now use the DSpark sliding-window draft on both 预填充 and 解码 when 投机解码 is 启用. The draft KV 缓存 dty
- [PR #27193](https://github.com/vllm-project/vllm-ascend/pull/27193) 已合并
  - 中文：[Doc][方案] 根据 A3 和 950DT PD 教程调整 Kimi K3.1 Pro 预设
  - 原文：[Doc][Recipe] Align Kimi K3.1 Pro presets with the A3 and 950DT PD tutorial
  - 说明：This resubmits the recipe change from 27001 on current main to run CI on a fresh commit. The original ci-gate passed but remained Expected in the 合并 panel. The YAML is identical to 27001. Please review this PR in place of 27001. A fresh
- [PR #26954](https://github.com/vllm-project/vllm-ascend/pull/26954) 已合并
  - 中文：[Doc] 更新 Kimi K3.1 Pro DSpark 和 PD 示例（适用于 A3 和 950DT）
  - 原文：[Doc] Update Kimi K3.1 Pro DSpark and PD examples for A3 and 950DT
  - 说明：The A3 1M and 950DT high-吞吐 deployments each need their own 预填充 and 解码 settings. The tutorial now points readers to the complete scripts for each deployment. - Section 3.1 adds the DSpark sliding-window draft alongside the p
- [PR #27010](https://github.com/vllm-project/vllm-ascend/pull/27010) 已合并
  - 中文：[Doc][v0.34.0] 更新 Kimi K3.1 Pro DSpark 和 A3 及 950DT 的 PD 示例
  - 原文：[Doc][v0.34.0] Update Kimi K3.1 Pro DSpark and PD examples for A3 and 950DT
  - 说明：Backport the tutorial changes from 26954 to releases/v0.34.0 . This keeps the Kimi K3.1 Pro launch templates in sync with the main-branch PR. - Section 3.1 adds the DSpark sliding-window draft alongside the preview 检查点 for both platf

#### 2026-12-17

- [PR #15807](https://github.com/vllm-project/vllm-ascend/pull/15807) 已关闭
  - 中文：[Feature][Kimi K3] 支持 MRV2 GQA DSpark reduced-expert validation
  - 原文：[Feature][Kimi K3] Support MRV2 GQA DSpark reduced-expert validation
  - 说明：What this PR does - adds 运行时-only Kimi K3 routed-expert reduction (default remains the full 检查点) - establishes the materialized auxiliary-hidden-state contract 必填 by legacy Qwen3 GQA DSpark - keeps the full 93 target layers
- [PR #15708](https://github.com/vllm-project/vllm-ascend/pull/15708) 已关闭
  - 中文：[Feature][Model Runner V2] 支持 Kimi K3 target state and MLA DSpark eager
  - 原文：[Feature][Model Runner V2] Support Kimi K3 target state and MLA DSpark eager
  - 说明：This PR builds the Kimi K3 MRV2 target/state foundation and adds the Gate 2 MLA DSpark eager adaptation. GQA DSpark is intentionally excluded because it is being developed independently. Draft ACLGraph is also a later gate. The implementati
- [PR #15703](https://github.com/vllm-project/vllm-ascend/pull/15703) 已关闭
  - 中文：[Feature][MRV2] 支持 Kimi K3 DSpark with PP
  - 原文：[Feature][MRV2] Support Kimi K3 DSpark with PP
  - 说明：This PR extends the Model Runner V2 投机 pipeline-parallel 支持 introduced by 14822 to Kimi K3 with DSpark. It adds only the Kimi K3-specific pieces 必填 by the existing 共享 Spec+PP path: - register KimiK3ForConditionalGene
- [PR #15393](https://github.com/vllm-project/vllm-ascend/pull/15393) 已关闭
  - 中文：feat(model): 新增 Kimi K3 reduced layer 加载
  - 原文：feat(model): add Kimi K3 reduced layer loading
  - 说明：[1, num hidden layers] Adds a 调试-only Kimi K3 reduced-layer 加载 mode controlled by VLLM ASCEND KIMI K3 MAX LOADED LAYERS . - Default 0 preserves the complete model. - A value in instantiates only decoder layers [0, N) . - 检查点
- [PR #15325](https://github.com/vllm-project/vllm-ascend/pull/15325) 已关闭
  - 中文：[Feat][MoE] Wire A3 GroupedMatmulSituQuant into W4A8 SiTU path
  - 说明：Vendors the A3 融合 operator GroupedMatmulSituQuant (fake-A8W8 GMM1 + SiTU + per-token INT8, single launch) and wires it into the main-branch Kimi-k3 W4A8 SiTU MoE path. - 内核/pybind: csrc/gmsq situ quant/ + torch.vllm ascendC.grouped m
- [PR #15168](https://github.com/vllm-project/vllm-ascend/pull/15168) 已关闭
  - 中文：[Performance][KDA] Compose and 重叠 gate projections on main
  - 原文：[Performance][KDA] Compose and overlap gate projections on main
  - 说明：This ports 14497 onto main after the Kimi K3 integration in 14454. For the existing mixed-精度 Kimi K3 KDA layout, this change: - composes f proj.权重 = f b proj.权重 @ f a proj.权重 after 检查点 加载 and later source-weig

#### 2026-12-16

- [PR #26496](https://github.com/vllm-project/vllm-ascend/pull/26496) 已合并
  - 中文：[Doc] 补充文档 and validate Kimi-K3.1-Pro 解码 template arguments
  - 原文：[Doc] Document and validate Kimi-K3.1-Pro Decode template arguments
  - 说明：When someone 拷贝 a 解码 template out of the Kimi-K3.1-Pro tutorial, the argument order is easy to miss. With too few arguments, some templates fail on an unbound variable and others pass empty values to vllm serve . 补充文档 the seven
- [PR #26498](https://github.com/vllm-project/vllm-ascend/pull/26498) 已合并
  - 中文：[Doc][v0.34.0] 补充文档 and validate Kimi-K3.1-Pro 解码 template arguments
  - 原文：[Doc][v0.34.0] Document and validate Kimi-K3.1-Pro Decode template arguments
  - 说明：Backport of 26496 to releases/v0.34.0 . When someone 拷贝 a 解码 template out of the Kimi-K3.1-Pro tutorial, the argument order is easy to miss. With too few arguments, some templates fail on an unbound variable and others pass empty va
- [PR #26414](https://github.com/vllm-project/vllm-ascend/pull/26414) 已合并
  - 中文：[CI] Pin Kimi-K3-MRV2-A3 to one renderer worker for 夜间
  - 原文：[CI] Pin Kimi-K3-MRV2-A3 to one renderer worker for Nightly
  - 说明：Set --renderer-num-workers 1 on all four vllm serve commands in tests/SIT/cases/models/configs/Kimi/Kimi-K3-MRV2-A3.yaml . This restores the renderer concurrency used before vLLM 69041 raised the default from one to four. The v0.35.0 main N
- [PR #26526](https://github.com/vllm-project/vllm-ascend/pull/26526) 进行中
  - 中文：[BugFix][v0.34.0][RLHF] 修复 Kimi-K3 KDA 权重 加载 and cover TP2 IPC reloads
  - 原文：[BugFix][v0.34.0][RLHF] Fix Kimi-K3 KDA weight loading and cover TP2 IPC reloads
  - 说明：Backport of 22064 to releases/v0.34.0 . Kimi-K3 derives ascend conv1d 权重 from conv1d.权重 . Registering the packed tensor as a parameter makes 严格 加载 expect an extra 检查点 entry. This patch builds the packed tensor in the
- [PR #26512](https://github.com/vllm-project/vllm-ascend/pull/26512) 进行中
  - 中文：[Performance][Kimi] 融合 Q/K normalization and beta sigmoid in chunk64 KDA 预填充
  - 原文：[Performance][Kimi] Fuse Q/K normalization and beta sigmoid in chunk64 KDA prefill
  - 说明：Kimi K3 and K3.1 预填充 now pass raw Q, K and beta to FLA-NPU’s chunk64 V2 内核. This folds Q/K normalization and the beta sigmoid into the 内核 for both short and long prompts. The 共享 path keeps the same chunk descriptors and VK s
- [PR #26493](https://github.com/vllm-project/vllm-ascend/pull/26493) 已合并
  - 中文：[Doc] Generalize the DSpark training attribution in the Kimi-K3 tutorial
  - 说明：The Kimi-K3 tutorial names the organization that further trained the DSpark draft model. Use “a third-party partner” in the Kimi-K3-DSpark-MLA-NPU row to keep the attribution generic. The model identifier, download link, and deployment inst
- [PR #26492](https://github.com/vllm-project/vllm-ascend/pull/26492) 已合并
  - 中文：[Doc][v0.34.0] Generalize the DSpark training attribution in the Kimi-K3 tutorial
  - 说明：The Kimi-K3 tutorial names the organization that further trained the DSpark draft model. Use “a third-party partner” in the Kimi-K3-DSpark-MLA-NPU row to keep the attribution generic. The model identifier, download link, and deployment inst
- [PR #26415](https://github.com/vllm-project/vllm-ascend/pull/26415) 草稿
  - 中文：[Refactor][Attention] 拆分 Ascend MLA 解码 backends for A3 and A5
  - 原文：[Refactor][Attention] Split Ascend MLA decode backends for A3 and A5
  - 说明：拆分 dense MLA 解码 into explicit backends without enabling Kimi K3 on A3 . The previous implementation chose an external 内核 inside the generic MLA implementation. That was too late for 注意力 grouping to distinguish layers with d
- [PR #24797](https://github.com/vllm-project/vllm-ascend/pull/24797) 已合并
  - 中文：[BugFix][KV Pool] Derive lookup key coordinates from the write-side mapping for Mamba/KDA under PCP+DCP
  - 说明：Problem Head-sharded Mamba/KDA (e.g. Kimi K3) derives both pool-key coordinate fields from one flattened rank index: head or tp rank = idx and dcp = idx % dcp size , with idx = tp rank pcp size + pcp rank ("DCP spans PCP first, then TP"). L

#### 2026-12-15

- [PR #26362](https://github.com/vllm-project/vllm-ascend/pull/26362) 进行中
  - 中文：[BugFix][Kimi K3] Account for packed conv1d 权重 during 检查点 加载
  - 原文：[BugFix][Kimi K3] Account for packed conv1d weights during checkpoint loading
  - 说明：严格 Kimi-K3 检查点 加载 can report ascend conv1d 权重 as uninitialized. The 检查点 stores conv1d.权重 , and the post-load hook uses it to populate the packed parameter. Include the packed name in the loaded set only when t
- [PR #25479](https://github.com/vllm-project/vllm-ascend/pull/25479) 已合并
  - 中文：[CI][Nightly] 新增 Kimi-K3 MRV2 per-position acceptance baseline
  - 原文：[CI][Nightly] Add Kimi-K3 MRV2 per-position acceptance baseline
  - 说明：Adds Kimi-K3-MRV2-A3 to the four-node A3 夜间 matrix and enables internal-DP 投机-解码 acceptance sampling. The sampling window is bound to the acc gpqa 精度 benchmark so the separate performance benchmark is excluded. Acc
- [PR #26058](https://github.com/vllm-project/vllm-ascend/pull/26058) 已合并
  - 中文：[CI] 新增 five Kimi K3.1 Pro performance scenarios to A3 夜间
  - 原文：[CI] Add five Kimi K3.1 Pro performance scenarios to A3 nightly
  - 说明：新增 the Kimi K3.1 Pro W4A8 E256 five-scene performance suite to the A3 two-node 夜间 matrix. The existing external-DP runner launches one 预填充 and one 解码 instance, with 16 NPUs per side. 预填充 uses TP4, PCP2 and PP2. 解码 uses
- [Issue #22986](https://github.com/vllm-project/vllm-ascend/issues/22986) 已关闭
  - 中文：[Bug] AscendKimiK3 models construct KimiK3DeltaAttention unconditionally for all linear-attn layers, breaking Kimi-Linear (no full-rank gate)
  - 原文：[Bug]: AscendKimiK3 models construct KimiK3DeltaAttention unconditionally for all linear-attn layers, breaking Kimi-Linear (no full-rank gate)
  - 说明：vllm ascend/models/kimi k3.py (~line 525, decoder layer init ) constructs AscendKimiK3DeltaAttention unconditionally for every linear-注意力 layer. The upstream implementation in vllm/model executor/models/kimi k3/nvidia/model.py (~line

#### 2026-12-14

- [PR #26145](https://github.com/vllm-project/vllm-ascend/pull/26145) 已关闭
  - 中文：[BugFix][v0.30.0] Require Model Runner V2 for Kimi K3 on Ascend
  - 说明：Refs 23685 on releases/v0.30.0 . The Kimi K3 guide requires Model Runner V2. The Ascend runner selector in this release defaults to V1 when the environment variable is unset. Validate the 已解析 runner before model 加载 for both Kimi K
- [PR #23379](https://github.com/vllm-project/vllm-ascend/pull/23379) 已关闭
  - 中文：[Performance][Triton] 添加选择加入 Ascend Triton KDA 预填检查点
  - 原文：[Performance][Triton] Add opt-in Ascend Triton KDA prefill checkpoints
  - 说明：When 服务 hybrid KDA / Mamba linear-注意力 models (such as GLM-5.3-Flash / Kimi-K3) with 前缀缓存 ( mamba 缓存 mode="对齐" ), partial 前缀 hits inside a long 预填充 previously had to recompute recurrent states from the star
- [PR #26074](https://github.com/vllm-project/vllm-ascend/pull/26074) 进行中
  - 中文：[Refactor][Kimi] Move DSpark and FP8 transfer decisions out of KimiK31Config
  - 说明：Follow-up to 24901 and 25824. K3 and K3.1 share a model class. The models package checks the 配置 class to distinguish K3.1 for DSpark device lengths and FP8 SFA transfers. This works even if 投机解码 overrides model type on t
- [PR #26013](https://github.com/vllm-project/vllm-ascend/pull/26013) 已合并
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 修复 Kimi-K3 proxy links and 补充文档 the validated source versions (from #25969)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Fix Kimi-K3 proxy links and document the validated source versions (from #25969)
  - 说明：Cherry-pick of PR 25969 onto releases/v0.34.0 . Original PR: 25969 Original author: @1u363 --- The Kimi-K3 deployment guide leaves two steps unclear. - Proxy startup. Sections 5.2.2, 5.3.2 and 5.4.6 link to launch online dp.py commands. Rea
- [PR #25969](https://github.com/vllm-project/vllm-ascend/pull/25969) 已合并
  - 中文：[Doc] 修复 Kimi-K3 proxy links and 补充文档 the validated source versions
  - 原文：[Doc] Fix Kimi-K3 proxy links and document the validated source versions
  - 说明：The Kimi-K3 deployment guide leaves two steps unclear. - Proxy startup. Sections 5.2.2, 5.3.2 and 5.4.6 link to launch online dp.py commands. Readers can finish starting the engines and still have no endpoint for client requests in disaggre

### Kimi K2

#### 2026-12-28

- [PR #29062](https://github.com/vllm-project/vllm-ascend/pull/29062) 已合并
  - 中文：[Misc] Upgrade triton-ascend to 3.6.0.post4
  - 说明：Upgrade triton-ascend from 3.6.0+dev20261215 to 3.6.0.post4 on main. 对齐 the build and 运行时 pins, CI reinstall steps, development containers, Kimi K2.6 recipe and dependency documentation.
- [PR #29063](https://github.com/vllm-project/vllm-ascend/pull/29063) 已合并
  - 中文：[Misc][v0.34.0] Upgrade triton-ascend to 3.6.0.post4
  - 说明：Upgrade triton-ascend from 3.6.0.post3 to 3.6.0.post4 on releases/v0.34.0. 对齐 the build and 运行时 pins, CI reinstall steps, development containers, Kimi K2.6 recipe and dependency documentation. Does this PR introduce any user-facing c

#### 2026-12-26

- [PR #28329](https://github.com/vllm-project/vllm-ascend/pull/28329) 已合并
  - 中文：[Misc][v0.34.0] Upgrade triton-ascend to 3.6.0.post3
  - 说明：Upgrade triton-ascend from 3.6.0+dev20261215 to 3.6.0.post3 for v0.34.0. Keep build and 运行时 dependencies, CI reinstalls, dev containers, the Kimi K2.6 recipe and documentation aligned. Yes.

#### 2026-12-25

- [PR #28539](https://github.com/vllm-project/vllm-ascend/pull/28539) 进行中
  - 中文：[Feature][Distributed] 新增 opt-in FP32 gather-减少 for BF16 TP matrices
  - 原文：[Feature][Distributed] Add opt-in FP32 gather-reduce for BF16 TP matrices
  - 说明：Fixes 22525 for the affected BF16 tensor-parallel reductions when explicitly 启用. On Kimi-K2.6 W4A8, each TP rank produced identical inputs to the first 注意力 output reduction across five requests, yet the BF16 AllReduce output chan

#### 2026-12-24

- [PR #28278](https://github.com/vllm-project/vllm-ascend/pull/28278) 已合并
  - 中文：[Doc][Model] Clarify local EAGLE3 draft 权重 for Kimi-K2.5
  - 原文：[Doc][Model] Clarify local EAGLE3 draft weights for Kimi-K2.5
  - 说明：Fixes 10801. The Kimi-K2.5 examples 启用 EAGLE3 投机解码. Passing a local directory to vllm serve selects the main model, but the draft model still points to lightseekorg/kimi-k2.5-eagle3 . This can prevent startup when the dr

#### 2026-12-23

- [PR #23904](https://github.com/vllm-project/vllm-ascend/pull/23904) 已合并
  - 中文：[Doc][配方] 为 Kimi-K2-Thinking 添加 ascend_910c BF16 TP16 变体
  - 原文：[Doc][Recipe] Add ascend_910c BF16 TP16 variant for Kimi-K2-Thinking
  - 说明：[Doc][Recipe] 新增 ascend 910c BF16 TP16 variant for Kimi-K2-Thinking The base recipe for moonshotai/Kimi-K2-Thinking (vllm-project/vllm) carries GPU-only variants (native INT4 QAT / NVFP4 / FP8). No Ascend 配置 existed upstream. Th

#### 2026-12-17

- [PR #15316](https://github.com/vllm-project/vllm-ascend/pull/15316) 已关闭
  - 中文：[CI] 更新 baseline for 夜间 single-node case: Kimi-K2-Thinking.yaml
  - 原文：[CI] update baseline for nightly single-node case: Kimi-K2-Thinking.yaml
  - 说明：更新 baseline for 夜间 single-node case: Kimi-K2-Thinking.yaml no run the case 夜间 - vLLM main:

#### 2026-12-16

- [PR #25859](https://github.com/vllm-project/vllm-ascend/pull/25859) 已关闭
  - 中文：[Misc] Upgrade triton-ascend to 3.6.0+dev20261215 and pin torch to 2.13.0+cpu
  - 说明：Upgrade triton-ascend to 3.6.0+dev20261215 for 运行时, isolated builds and CI. 对齐 the devcontainers and Kimi-K2.6 recipe with the 夜间 wheel. Pin torch==2.13.0+cpu in requirements.txt so installs select the CPU build. Does this PR in

#### 2026-12-15

- [PR #25849](https://github.com/vllm-project/vllm-ascend/pull/25849) 已合并
  - 中文：[Misc][v0.34.0] Upgrade triton-ascend to 3.6.0+dev20261215 and pin torch to 2.13.0+cpu
  - 说明：Upgrade triton-ascend to 3.6.0+dev20261215 for 运行时, isolated builds and CI. 对齐 the devcontainers and Kimi-K2.6 recipe with the 夜间 wheel. Pin torch==2.13.0+cpu in requirements.txt so installs select the CPU build. Does this PR in

## MiniMax

### MiniMax-M2.7

#### 2026-12-26

- [PR #28210](https://github.com/vllm-project/vllm-ascend/pull/28210) 已合并
  - 中文：[Doc][Recipe] Filter 检查点 variants by Ascend hardware profile
  - 原文：[Doc][Recipe] Filter checkpoint variants by Ascend hardware profile
  - 说明：Selecting Ascend hardware could produce a GPU image or a 检查点 that the device cannot serve. For example, choosing A3 (910C) for MiniMax-M2.7 selected the inherited default 检查点 and vllm/vllm-openai . The same selection now loads

### MiniMax-M2.5

#### 2026-12-17

- [PR #14006](https://github.com/vllm-project/vllm-ascend/pull/14006) 已关闭
  - 中文：[Test] 新增 MiniMax-M2.5 w8a8 QuaRot A3 PD 1P1D 200k case and deployment scripts
  - 原文：[Test] Add MiniMax-M2.5 w8a8 QuaRot A3 PD 1P1D 200k case and deployment scripts
  - 说明：Summary 新增 an A3 PD-separation (1P1D) 夜间 测试用例 and matching online deployment scripts for MiniMax-M2.5 w8a8 QuaRot with 200k context length. - tests/e2e/夜间/multi node/external dp/配置/MiniMax-M2.5-w8a8-QuaRot-A3-PD-200k.yam
- [PR #14003](https://github.com/vllm-project/vllm-ascend/pull/14003) 已关闭
  - 中文：[Test] 新增 MiniMax-M2.5 w8a8 QuaRot A2 PR e2e test
  - 原文：[Test] Add MiniMax-M2.5 w8a8 QuaRot A2 PR e2e test
  - 说明：Summary 新增 a PR-level E2E smoke test for MiniMax-M2.5 w8a8 QuaRot on a single A2 node (8 NPU, TP=8): - New test tests/e2e/pull request/eight card/a2/test minimax m2 5 w8a8 quarot.py : starts vllm serve with the same 服务 args as the nig
- [PR #11145](https://github.com/vllm-project/vllm-ascend/pull/11145) 已关闭
  - 中文：[Doc] 移除 Ascend950 note from MiniMax-M2.5/2.7 hardware column
  - 原文：[Doc] Remove Ascend950 note from MiniMax-M2.5/2.7 hardware column
  - 说明：Summary - 移除 /Ascend950 (Ascend950 experimental) from the Supported Hardware column of the MiniMax-M2.5/2.7 row in the 支持 matrix - Hardware column now shows A2/A3 only - vLLM version: v0.23.0 - vLLM main:

### MiniMax-M2

#### 2026-12-15

- [PR #24991](https://github.com/vllm-project/vllm-ascend/pull/24991) 已合并
  - 中文：[Refactor][Patch] 移除 MiniMax-M2 融合 注意力 patch
  - 原文：[Refactor][Patch] Remove MiniMax-M2 fused attention patch
  - 说明：Removes vllm ascend/patch/worker/patch minimax m2.py , the last MiniMax-M2 specific patch left on main, together with its registration, inventory entry and CODEOWNERS line. The patch only replaced MiniMaxM2Attention.forward with a call to t

## Gemma

### Gemma4

#### 2026-12-30

- [PR #28042](https://github.com/vllm-project/vllm-ascend/pull/28042) 已关闭
  - 中文：[Refactor][KV Cache] 启用 unified KV 缓存 allocation for Gemma 4
  - 原文：[Refactor][KV Cache] Enable unified KV cache allocation for Gemma 4
  - 说明：启用 unified KV 缓存 allocation ( unified allocate KV 缓存 ) for Gemma 4 ( gemma4 , gemma4 text , gemma4 mtp ) in Model Runner V2 through the 共享 UNIFIED KV 缓存 MODEL TYPES path (matching 27954 and 27717), without introducing a sep
- [PR #29516](https://github.com/vllm-project/vllm-ascend/pull/29516) 进行中
  - 中文：[Refactor][Attention] 迁移 all A2/A3/A5 Gemma 4 decoder 注意力 (SWA and full) from FIA to FA3
  - 原文：[Refactor][Attention] Migrate all A2/A3/A5 Gemma 4 decoder attention (SWA and full) from FIA to FA3
  - 说明：1. Purpose Follow up on 28519 (which migrated A2/A3 Gemma 4 512-dim full 注意力 to FA3) by migrating all Gemma 4 decoder 注意力 layers — both sliding-window (SWA, head dim=256 ) and full 注意力 ( head dim=512 ) — to flash attn npu
- [PR #28519](https://github.com/vllm-project/vllm-ascend/pull/28519) 已合并
  - 中文：[Refactor][KV Cache] Use FA3 for A2/A3 Gemma 4 512-dim full 注意力 and 启用 unified KV 缓存
  - 原文：[Refactor][KV Cache] Use FA3 for A2/A3 Gemma 4 512-dim full attention and enable unified KV cache
  - 说明：On Atlas A2 and A3, the ATB paged 注意力 (PA) 内核 used for Gemma 4 解码 requires contiguous K/V. That requirement forced Gemma 4 to maintain a separate allocator for its full and sliding-window layers. This PR uses flash attn npu 3
- [PR #29492](https://github.com/vllm-project/vllm-ascend/pull/29492) 草稿
  - 中文：[Misc] Assign @yuzhouhang123 as code owner for gemma4_mm.py
  - 说明：The entry for vllm ascend/models/gemma4 mm.py was commented out. This change activates that rule and assigns @yuzhouhang123 as the code owner for future reviews. No model code or architecture changes are involved. Does this PR introduce any

#### 2026-12-29

- [PR #29258](https://github.com/vllm-project/vllm-ascend/pull/29258) 已合并
  - 中文：[CI] Install flash_attn_npu wheel for A2 and A3 Gemma 4 selected tests
  - 说明：Install the prebuilt Ascend 910 flash attn npu wheel ( flash attn npu 3 ) in .github/workflows/ selected tests.yaml for A2 and A3 selected-test partitions that run test gemma4 . - Purpose : A2/A3 release and 夜间 Dockerfiles ( Dockerfile
- [PR #29278](https://github.com/vllm-project/vllm-ascend/pull/29278) 进行中
  - 中文：[BugFix][Model] Use the engine dtype for the Gemma 4 audio tower
  - 说明：Purpose Gemma 4 E2B and E4B can fail during audio profiling or inference with --dtype float16 or --dtype float32 . The audio convolutions can retain the 检查点's BF16 dtype while the first projection uses the engine dtype. See vLLM 7727

#### 2026-12-26

- [Issue #28546](https://github.com/vllm-project/vllm-ascend/issues/28546) 已关闭
  - 中文：[RFC] Paged-verify backend for head_dim=512 MTP layers (Gemma4 on A2/A3)
  - 原文：[RFC]: Paged-verify backend for head_dim=512 MTP layers (Gemma4 on A2/A3)
  - 说明：Browser View ID: 8a7eb7b9-9441-45a4-be36-15e2a259bb86 Motivation. Gemma4 is a hybrid-注意力 model: the global (non-sliding) layers use head dim=512, the sliding layers use head dim=256. With MTP 投机解码 the target model veri

#### 2026-12-23

- [PR #27823](https://github.com/vllm-project/vllm-ascend/pull/27823) 进行中
  - 中文：[Feature] 新增 hybrid paged-verify backend for head_dim=512 MTP layers
  - 原文：[Feature] Add hybrid paged-verify backend for head_dim=512 MTP layers
  - 说明：RFC: 24789 Summary 新增 a hybrid paged-verify 注意力 backend for Gemma4-style head dim=512 MTP layers. The MTP verify step runs k+1 queries per request on head dim=512 global-注意力 layers; the 共享 FIA TND path rejects this head dim

#### 2026-12-18

- [PR #26999](https://github.com/vllm-project/vllm-ascend/pull/26999) 进行中
  - 中文：[Feature][SpecDecode] Adapt HierarchicalLMHead 稀疏 scoring with 融合 Triton-Ascend 内核
  - 原文：[Feature][SpecDecode] Adapt HierarchicalLMHead sparse scoring with fused Triton-Ascend kernel
  - 说明：Closes 24573 Upstream vLLM PR 67300 ( 3c944dca58 ) introduced vllm.model executor.layers.hierarchical lm head.HierarchicalLMHead (used by Gemma4 MTP and NemotronH MTP when use ordered embeddings=True ), which relies on @torch.compile(dynami
- [PR #26862](https://github.com/vllm-project/vllm-ascend/pull/26862) 草稿
  - 中文：[BugFix][Attention] 遵循 bidirectional image 注意力 in Gemma 4 Unified 预填充
  - 原文：[BugFix][Attention] Honor bidirectional image attention in Gemma 4 Unified prefill
  - 说明：Fixes 26861. Gemma 4 12B IT identified a solid blue image as black on A2. The dense backend applied a causal mask within the image, so early image queries could not see later tokens in the same image. This change batches the affected querie
- [Issue #26861](https://github.com/vllm-project/vllm-ascend/issues/26861) 进行中
  - 中文：[Bug] Gemma 4 Unified uses causal 注意力 within images on Ascend A2
  - 原文：[Bug]: Gemma 4 Unified uses causal attention within images on Ascend A2

#### 2026-12-17

- [PR #13263](https://github.com/vllm-project/vllm-ascend/pull/13263) 已关闭
  - 中文：[Feature] 新增 minimal Gemma4 MTP 支持 on Ascend
  - 原文：[Feature] Add minimal Gemma4 MTP support on Ascend
  - 说明：实验pr This PR provides a minimal, upstreamable Ascend integration for Gemma4 MTP 投机解码. It refactors 13045 on top of the current main branch and the vLLM v0.26.0 integration point. Gemma4 MTP differs from existing Ascend propo

## Step

### Step3

#### 2026-12-29

- [PR #29104](https://github.com/vllm-project/vllm-ascend/pull/29104) 已合并
  - 中文：[Test][Nightly] Lower the third Step 3.7 A5 MTP acceptance baseline to 0.57
  - 说明：Lower only the third MTP acceptance baseline for Step3 7 Flash W8A8 A5 from 0.58 to 0.57 . This follows up on 28431 and the December 28 A5 Daily failure reported in 29055. The earlier A5 run measured 0.577291 at position 2 (zero-based). Rou

#### 2026-12-28

- [PR #28431](https://github.com/vllm-project/vllm-ascend/pull/28431) 已合并
  - 中文：[Test][Nightly] Bind Step 3.7 A5 MTP acceptance to AIME 2026
  - 说明：新增 a three-position MTP acceptance check to Step3 7 Flash W8A8 A5.yaml . This single-node case runs AIME 2026 精度 and GSM8K performance on the same server. Explicitly binding acceptance rate.benchmark to acc aime2026 uses the sampling

#### 2026-12-23

- [PR #27961](https://github.com/vllm-project/vllm-ascend/pull/27961) 已合并
  - 中文：[Feature][Attention] 支持 Step3.7 flash-注意力 (FA_v1)
  - 原文：[Feature][Attention] Support Step3.7 flash-attention (FA_v1)
  - 说明：Route Step3.5/Step3.7 注意力 to CANN FlashAttn ( fa v1 / AscendFlashAttentionBackend ) on A5 instead of the default FIA backend. Step3.5/Step3.7 ( Step3p7ForConditionalGeneration / Step3p5ForCausalLM backbone and Step3p5MTP MTP draft) wa
- [PR #26762](https://github.com/vllm-project/vllm-ascend/pull/26762) 已关闭
  - 中文：[Feature][Attention] 支持 Step3.7 flash-注意力 (FA_v1)
  - 原文：[Feature][Attention] Support Step3.7 flash-attention (FA_v1)
  - 说明：Route Step3.5/Step3.7 注意力 to CANN FlashAttn ( fa v1 / AscendFlashAttentionBackend ) on A5 instead of the default FIA backend. Step3.5/Step3.7 ( Step3p7ForConditionalGeneration / Step3p5ForCausalLM backbone and Step3p5MTP MTP draft) wa

#### 2026-12-20

- [Issue #27319](https://github.com/vllm-project/vllm-ascend/issues/27319) 进行中
  - 中文：[Bug][0.35.0rc1] Step3.7 Flash W8A8 hangs on A5 with a suspected ops-transformer/HCCL tiling version mismatch
  - 说明：The Step3 7 Flash W8A8 A5 夜间用例 hangs/fails during single-node startup. The captured exception occurs during 显存 profiling and the dummy model forward, in aclnnMatmulReduceScatterV2 . Failed 夜间 job: Reproduction 配置

#### 2026-12-17

- [PR #10951](https://github.com/vllm-project/vllm-ascend/pull/10951) 已关闭
  - 中文：[Feature] Adapt FlashComm1 For Step3.7 Flash
  - 原文：[Feature]Adapt FlashComm1 For Step3.7 Flash
  - 说明：[N, H] 修复 Step3.7 Flash在 Ascend NPU 上开 FC1 时 layer 0 崩溃的问题。 vLLM 引擎对多模态模型在 model.forward() 之前预计算 inputs embeds （ gpu model runner.py:3336 ），embedding 走 all 减少 产出 full-replicated。FC1 开启后，layer 0 的 SequenceRowParallelOp （o proj / down pr

#### 2026-12-14

- [PR #25985](https://github.com/vllm-project/vllm-ascend/pull/25985) 已合并
  - 中文：[Test] Lower the Step3.7-Flash W8A8 A5 gsm8k performance baseline to 1725
  - 说明：The Step3 7 Flash W8A8 MXFP 夜间用例 (A5 pool) keeps tripping the gsm8k performance gate because recent sustained 吞吐 sits below the recorded baseline of 1828.1560, producing recurring false failures. This resets the perf gsm8k b
- [PR #26014](https://github.com/vllm-project/vllm-ascend/pull/26014) 已合并
  - 中文：[Test] Lower the Step3.7-Flash W8A8 A5 gsm8k performance baseline to 1725
  - 说明：Backport of 25985 to releases/v0.34.0 . The Step3 7 Flash W8A8 MXFP 夜间用例 (A5 pool) keeps tripping the gsm8k performance gate because recent sustained 吞吐 sits below the recorded baseline of 1828.1560, producing recurring fals

## Bailing

### Bailing

#### 2026-12-17

- [Issue #26726](https://github.com/vllm-project/vllm-ascend/issues/26726) 进行中
  - 中文：[Bug][Upstream] Bailing-Moe-V3-VL 注意力 output/gate size mismatch (20480 vs 8192) case failed: tests/models/multimodal/generation/test_bailing_moe_v3_vl.py
  - 原文：[Bug][Upstream]: Bailing-Moe-V3-VL attention output/gate size mismatch (20480 vs 8192) case failed: tests/models/multimodal/generation/test_bailing_moe_v3_vl.py

## 其他

### Llama

#### 2026-12-29

- [PR #29124](https://github.com/vllm-project/vllm-ascend/pull/29124) 进行中
  - 中文：[Test][LoRA] Re-启用 the Llama 3.2 TP2 test with one base SQL variant
  - 原文：[Test][LoRA] Re-enable the Llama 3.2 TP2 test with one base SQL variant
  - 说明：Re-启用 tests/e2e/pull request/two card/lora/test llama32 lora tp2.py (skipped in 14793, moved to skip tests in 15595, tracking 15021). In the 800I CI failure reported in 15021, base prompt 1 ( "Count the number of candidates." ) returned

#### 2026-12-28

- [PR #29110](https://github.com/vllm-project/vllm-ascend/pull/29110) 进行中
  - 中文：[Feature][Ops] 新增 AscendC 融合 gate_up projection + SwiGLU operator for BF16 解码
  - 原文：[Feature][Ops] Add AscendC fused gate_up projection + SwiGLU operator for BF16 decode
  - 说明：Purpose 新增 an AscendC 融合 operator for the BF16 Llama-style 解码 path that computes the gate up projection ( x @ W gate up^T ) and SwiGLU activation in one 内核 launch. On Ascend 910B3 this removes the separate matmul and npu swiglu
- [PR #29109](https://github.com/vllm-project/vllm-ascend/pull/29109) 进行中
  - 中文：[Feature][Ops] 新增 AscendC 融合 AddRMSNorm + QKV projection operator for BF16 解码
  - 原文：[Feature][Ops] Add AscendC fused AddRMSNorm + QKV projection operator for BF16 decode
  - 说明：Purpose 新增 an AscendC 融合 operator for the BF16 Llama-style 解码 path that computes residual out = x + residual , RMSNorm(residual out) gamma and the QKV projection in one 内核 launch. On Ascend 910B3 this removes the separate npu ad
- [PR #29101](https://github.com/vllm-project/vllm-ascend/pull/29101) 进行中
  - 中文：[Feature][Ops] 新增 AscendC 融合 QKV projection + RoPE operator for BF16 解码
  - 原文：[Feature][Ops] Add AscendC fused QKV projection + RoPE operator for BF16 decode
  - 说明：Purpose 新增 an AscendC 融合 operator for the BF16 Llama-style 解码 path that computes the QKV projection ( x @ W qkv^T ) and applies Q/K half-style RoPE in one 内核 launch. On Ascend 910B3 this removes one GEMM launch plus two separate

#### 2026-12-24

- [PR #26915](https://github.com/vllm-project/vllm-ascend/pull/26915) 已合并
  - 中文：[BugFix][PCP] Supply the missing Qwen4Exp input embedding 前缀 on Ascend
  - 原文：[BugFix][PCP] Supply the missing Qwen4Exp input embedding prefix on Ascend
  - 说明：Fixes 26735 Qwen4Exp constructs its input embedding without a 前缀. The Ascend planner uses the 前缀 to identify token embeddings, so it can miss PCP sharding and keep a duplicate TP shard on each PCP rank. The Ascend Qwen4Exp adapter n

#### 2026-12-23

- [PR #20966](https://github.com/vllm-project/vllm-ascend/pull/20966) 已关闭
  - 中文：[Feature][Model] 新增 DeepSeek-R1-Distill-Llama-70B model 支持
  - 原文：[Feature][Model] Add DeepSeek-R1-Distill-Llama-70B model support
  - 说明：支持 DeepSeek-R1-Distill-Llama-70B on Ascend using the existing LlamaForCausalLM implementation. With Transformers 5.19.0, the 检查点's legacy LlamaTokenizerFast declaration selects SentencePiece-style processing and corrupts its Byt
- [Issue #27866](https://github.com/vllm-project/vllm-ascend/issues/27866) 进行中
  - 中文：[Model] DeepSeek-R1-Distill-Llama-70B Ascend 原生支持验证报告（关联任务 #10671）
  - 说明：结论 deepseek-ai/DeepSeek-R1-Distill-Llama-70B 在 vLLM Ascend 上原生支持，无需在 vllm-ascend 中新增模型、算子或分词器适配代码。 - 关联社区任务： 10671（关联总任务 9079，任务 24） - 原适配 PR： 20966（经与维护者确认，因 vLLM ≥ 0.34 已通过 Hub repo ID 原生支持，不再合入自定义 tokenizer mode 代码，关闭该 PR 并由本 Issue 归档完整精

#### 2026-12-17

- [PR #10725](https://github.com/vllm-project/vllm-ascend/pull/10725) 已关闭
  - 中文：[Doc][Model] 新增 Llama-3.2-3B-Instruct model tutorial
  - 原文：[Doc][Model] Add Llama-3.2-3B-Instruct model tutorial
  - 说明：新增 a model deployment tutorial for Llama-3.2-3B-Instruct following the official tutorial template, and register it in the tutorials index. The e2e 精度 配置 already exists on main (新增 by 4911); its gsm8k thresholds were verified o

## 平台与通用

### 平台与通用

#### 2026-12-30

- [PR #25282](https://github.com/vllm-project/vllm-ascend/pull/25282) 已合并
  - 中文：[Performance] 优化 Triton GDN RecoverSSM operators on Atlas A3
  - 原文：[Performance] Optimize Triton GDN RecoverSSM operators on Atlas A3
  - 说明：This PR reduces repeated 检查点 reads and 内核 launches in the Triton Gated DeltaNet (GDN) RecoverSSM path on Atlas A3. It uses the existing integration in 25161. - Verify routes through the 共享 RecoverSSM adapter using HardwarePro
- [PR #29286](https://github.com/vllm-project/vllm-ascend/pull/29286) 已合并
  - 中文：[Feature][A2] 启用 INT8 索引器 caches for W8A8 target and GLM-5.4 MTP
  - 原文：[Feature][A2] Enable INT8 Indexer caches for W8A8 target and GLM-5.4 MTP
  - 说明：Supersedes 28653. Related to 28085. Some ModelSlim 检查点 mark only the Lightning 索引器 query projection ( 索引器.wq b.权重 ) as W8A8 DYNAMIC and omit 索引器.quant type . On Ascend A2, the target model and the GLM-5.4 MTP predict
- [PR #26534](https://github.com/vllm-project/vllm-ascend/pull/26534) 已合并
  - 中文：[Performance][Qwen4Exp] Gather aligned GDN 预填充 rows in request order
  - 原文：[Performance][Qwen4Exp] Gather aligned GDN prefill rows in request order
  - 说明：Qwen4Exp GDN can 避免 two separate token reorders when 预填充 context parallelism (PCP) is 启用 with 张量并行 size 1. The packed path restores QKV and gate parameters during input preparation, keeps Z in gathered rank order, and
- [PR #29507](https://github.com/vllm-project/vllm-ascend/pull/29507) 已合并
  - 中文：[Revert] Revert the Ascend PPTransport refactor (#25930)
  - 说明：Purpose. Revert 25930 ( 75cf7261e39f04b68e6d4f9b796ab7851ccf831c ) on current main . This replaces the conflicting revert in 29362. A related report in 29181 describes a PP + PCP warmup stall when an empty shard sends only 元数据. Impleme
- [PR #29195](https://github.com/vllm-project/vllm-ascend/pull/29195) 已合并
  - 中文：[Refactor][HiSparse] Make A5 URMA prefetch opt-in on HiSparseConnector
  - 说明：Purpose The default introduced in 26131 can attempt to 初始化 local URMA channels on hosts without the 必填 内核, huge pages or MemFabric 支持. Operators also need the same control for colocated 服务 and disaggregated 解码
- [PR #28318](https://github.com/vllm-project/vllm-ascend/pull/28318) 已合并
  - 中文：[Cherry-pick][releases/v0.35.0rc][Doc] 更新 MiniMax-M3.1-Flash 950DT launch and Chinese guide (from #28317)
  - 原文：[Cherry-pick][releases/v0.35.0rc][Doc] Update MiniMax-M3.1-Flash 950DT launch and Chinese guide (from #28317)
  - 说明：Backport of 28317 to releases/v0.35.0rc . Section 4.1 keeps --ipc host and drops the ineffective --shm-size=100g option on 950DT. It shows how to check available space on the host's /dev/shm before starting Docker. Sections 5.3.1 and 5.4 no
- [PR #29122](https://github.com/vllm-project/vllm-ascend/pull/29122) 已合并
  - 中文：[Feature][Attention] Integrate FlashInfer Ascend C INT8 QSMLA for GLM-5.4
  - 说明：Refs 28085. Builds on the local HiSparse 支持 in 28358. Purpose. GLM-5.4 on A2 and A3 currently runs separate 稀疏 注意力 calls over the retained history and the sliding window, then 合并 their softmax statistics. This PR connects
- [PR #29475](https://github.com/vllm-project/vllm-ascend/pull/29475) 已合并
  - 中文：[releases/v0.35.0rc][Doc][Misc] Prepare v0.35.0rc2 release
  - 说明：Prepare the v0.35.0rc2 bug-修复 release on releases/v0.35.0rc : - 新增 v0.35.0rc2 release notes to docs/source/user guide/release notes.md . - 更新 mkdocs.yml ( vllm ascend version , release vllm ascend version , and CANN version 9.3.0 2026
- [PR #25351](https://github.com/vllm-project/vllm-ascend/pull/25351) 已合并
  - 中文：[Performance][KV Transfer][Mooncake] Reuse 注意力 block splits within each group pull
  - 原文：[Performance][KV Transfer][Mooncake] Reuse attention block splits within each group pull
  - 说明：During frequent cold KV pulls, Mooncake’s receive thread repeatedly splits the same block IDs before issuing a read. Profiles showed it holding the GIL while the model thread waited to reacquire it between forward passes. In an earlier Qwen
- [PR #27588](https://github.com/vllm-project/vllm-ascend/pull/27588) 已合并
  - 中文：[BugFix][LoRA] Shard MoE LoRA indices for FlashComm1 AllToAll
  - 说明：With FlashComm1, expert parallelism and routed expert LoRA 启用, MoE warmup can fail with MoE LoRA requires either expanded row idx+topk ids (AllGather) or lora context.exchanged lora indices (AlltoAll). Neither was provided. With replac
- [Issue #29481](https://github.com/vllm-project/vllm-ascend/issues/29481) 进行中
  - 中文：[RFC] 索引器 pruning for 预填充 and 解码 with exact Top-K selection
  - 原文：[RFC]: Indexer pruning for prefill and decode with exact Top-K selection
  - 说明：Motivation. With a 修复 Top-K budget, the 索引器 can still scan every 可见 key for every query. During 预填充 , many prompt queries score overlapping causal prefixes. During 解码 , successive queries revisit an expanding history. Ca
- [PR #25562](https://github.com/vllm-project/vllm-ascend/pull/25562) 已合并
  - 中文：[Feature][KV Transfer] 新增 registered KV transforms to Mooncake V2 push and pull
  - 原文：[Feature][KV Transfer] Add registered KV transforms to Mooncake V2 push and pull
  - 说明：预填充 and 解码 want different KV formats: 预填充 favors 精度 (C8/BF16), 解码 favors capacity and bandwidth (TQ4). The Mooncake V2 transfer path 拷贝 raw pages, so both sides must currently use the same KV dtype. This PR adds an
- [PR #25743](https://github.com/vllm-project/vllm-ascend/pull/25743) 已合并
  - 中文：[Performance][Ops] 新增 double-buffered 256x128 PreNZ path to grouped_matmul_swiglu_quant_v2 A8W4 MSD
  - 原文：[Performance][Ops] Add double-buffered 256x128 PreNZ path to grouped_matmul_swiglu_quant_v2 A8W4 MSD
  - 说明：What this PR does Upgrades the A8W4 MSD path in csrc/gmm/grouped matmul swiglu quant v2/ (already built for ascend910b and ascend910 93 in csrc/build aclnn.sh ) with a double-buffered 16x512 PreNZ ( CubeFormat::NZ ) preprocessing + 256x128
- [PR #29145](https://github.com/vllm-project/vllm-ascend/pull/29145) 已合并
  - 中文：[BugFix] Skip static compilation of ChunkFwdH to 避免 AI Core errors on GLM-5.3-Flash
  - 原文：[BugFix] Skip static compilation of ChunkFwdH to avoid AI Core errors on GLM-5.3-Flash
  - 说明：With StaticKernel 启用, GLM-5.3-Flash can fail during graph warmup. The static ChunkFwdH 内核 compiles successfully but triggers an AI Core exception at 运行时. Adding ChunkFwdH to the 共享 StaticKernel blacklist keeps it on the dyn
- [PR #26997](https://github.com/vllm-project/vllm-ascend/pull/26997) 已合并
  - 中文：[Performance][Attention] 优化 no-RoPE QSFA 预填充 and 解码 on A3
  - 原文：[Performance][Attention] Optimize no-RoPE QSFA prefill and decode on A3
  - 说明：减少 the cost of paged INT8 稀疏 注意力 for GLM-5.3 Flash on Ascend A3. The performance target is the no-RoPE path. The RoPE cases are controls for regressions in the 共享 内核. Keep Q in L1 across 稀疏 tiles for 64-head groups
- [PR #28345](https://github.com/vllm-project/vllm-ascend/pull/28345) 已合并
  - 中文：[Feature] HiFloat4 (HiF4) common interfaces
  - 说明：新增 the model-agnostic HiFloat4 (HiF4) layer 共享 by the W4A4, W4A8 and 索引器 follow-ups. This is the common-interface 拆分 of the four HiF4 PRs; the three follow-ups are open for review as separate PRs. Rebased onto main 34fe57ce7 ; t
- [PR #25975](https://github.com/vllm-project/vllm-ascend/pull/25975) 已合并
  - 中文：[Performance][MoE] Pipeline 量化 and expert index generation in All2AllV dispatch
  - 原文：[Performance][MoE] Pipeline quantization and expert index generation in All2AllV dispatch
  - 说明：During MoE 预填充, the All2AllV dispatcher waits for 拆分 counts to reach the host before it queues dynamic 量化. It also builds receive-side expert IDs before launching the exchanges and waits on the scale exchange before submitt
- [PR #29414](https://github.com/vllm-project/vllm-ascend/pull/29414) 进行中
  - 中文：[BugFix][Worker] Scope current vLLM 配置 in NPUWorker.execute_model
  - 原文：[BugFix][Worker] Scope current vLLM config in NPUWorker.execute_model
  - 说明：1. Purpose : Fixes a cross-rank VllmConfig context divergence between active and idle DP ranks in NPUWorker . On PD-disaggregated 解码 nodes with recompute 调度器 启用=true and head-sharded DP Engram ( embedding across dp=true , dp s
- [Issue #29411](https://github.com/vllm-project/vllm-ascend/issues/29411) 进行中
  - 中文：[Bug] W4A4 MXFP4 Linear reads stale scales on the second sparse_disk reload
  - 原文：[Bug]: W4A4 MXFP4 Linear reads stale scales on the second sparse_disk reload
- [PR #28460](https://github.com/vllm-project/vllm-ascend/pull/28460) 已合并
  - 中文：[Feature][Model] 支持 Ling-3.x-flash on Ascend A2 and A3
  - 原文：[Feature][Model] Support Ling-3.x-flash on Ascend A2 and A3
  - 说明：This PR adds Ascend 支持 for Ling-3.0-flash BF16, Ling-3.1-flash W4A8 and Ling-3.2-flash W4A8. All three models use groups of Kimi Delta 注意力 (KDA) layers followed by a Multi-head Latent 注意力 (MLA) layer. Ling-3.2-flash also us

#### 2026-12-29

- [PR #28849](https://github.com/vllm-project/vllm-ascend/pull/28849) 已合并
  - 中文：[BugFix][V4.1] Refresh Engram lookups before breakable PIECEWISE replay
  - 说明：Fixes stale Engram lookups on breakable PIECEWISE replay. EngramModelState refreshes uncapturable Engram lookups through a model forward pre-hook ( prepare engram before forward ). Breakable PIECEWISE capture clears engram inputs in prepare
- [PR #23324](https://github.com/vllm-project/vllm-ascend/pull/23324) 已合并
  - 中文：[Feature][Spec Decode] 新增 Tree 投机解码 on Ascend
  - 原文：[Feature][Spec Decode] Add Tree Speculative Decoding on Ascend
  - 说明：Related RFC: 18797 Linear 投机解码 proposes a single continuation, so a mismatch discards the rest of that draft. Tree speculation lets the target check alternative continuations in the same forward pass, increasing the chance o
- [PR #27002](https://github.com/vllm-project/vllm-ascend/pull/27002) 已合并
  - 中文：[Feature][HiSparse] Adapt hisparse_config.auto_total_host_mem_gib connector validation and ordering
  - 说明：Purpose : Adapt vLLM Ascend to upstream vLLM PR 68771 ( hisparse 配置.auto total host mem gib ), which automatically configures HiSparseConnector and (when 前缀缓存 is 启用) OffloadingConnector for the 索引器 KV 缓存 under a
- [PR #29301](https://github.com/vllm-project/vllm-ascend/pull/29301) 已合并
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 修复 AIDD documentation issues (from #29279)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Fix AIDD documentation issues (from #29279)
  - 说明：Cherry-pick of the AIDD documentation fixes from 29279 ( main ) to releases/v0.34.0 (two commits: f70cec38e , 006e6aece ). Applied changes: - docs/source/user guide/配置/运行时 配置.md : the level row now links to ./ms service m
- [PR #27885](https://github.com/vllm-project/vllm-ascend/pull/27885) 已合并
  - 中文：[Performance][Attention] Write packed C8 KV rows once after PCP AllGather
  - 说明：After PCP AllGather, 融合 SFA already has one packed C8 row per token. The current reshape and 缓存 call supplies the same bytes and destination for both K and V. This is one launch with two aliased writes. Reuse write paged 缓存 from na
- [PR #13215](https://github.com/vllm-project/vllm-ascend/pull/13215) 已合并
  - 中文：[BugFix] Clamp decoder active_tokens on release to prevent negative values
  - 说明：Purpose : When a decoder's load is released more than once, active tokens goes negative. Decoder priority is active tokens (lower is preferred), so that decoder becomes the most preferred node and keeps receiving requests while the others
- [PR #28312](https://github.com/vllm-project/vllm-ascend/pull/28312) 已合并
  - 中文：[Feature][Model] 支持 context parallelism, EPLB for GLM-5.4 on Ascend
  - 原文：[Feature][Model] Support context parallelism, EPLB for GLM-5.4 on Ascend
  - 说明：Refs 28085 (R06) · Review the R06 changes against main after 28443 This PR adds context parallelism and 专家并行 load balancing (EPLB) for GLM-5.4. It is based on main at 5d8a7a2c , which includes 28115, 28358 and 28443. The six R06
- [PR #27902](https://github.com/vllm-project/vllm-ascend/pull/27902) 已合并
  - 中文：[Performance][Qwen4Exp] Reuse LightningIndexer block IDs for Union GBSA 预填充
  - 原文：[Performance][Qwen4Exp] Reuse LightningIndexer block IDs for Union GBSA prefill
  - 说明：Qwen4Exp previously packed 512 candidate block IDs and three residual token positions into a 515-column buffer, then 移除 the last three columns and copied the remaining IDs into a contiguous tensor before Union GBSA. This PR directly re
- [PR #27458](https://github.com/vllm-project/vllm-ascend/pull/27458) 已合并
  - 中文：[BugFix][xlite] Use removeprefix instead of lstrip for tensor dtype formatting
  - 说明：In vllm ascend/xlite/utils.py , TensorRepr. single tensor repr() formats tensor dtypes with: Because str.lstrip(chars) removes any leading character from the set {'t', 'o', 'r', 'c', 'h', '.'} instead of the literal "torch." 前缀, dtype s
- [PR #28350](https://github.com/vllm-project/vllm-ascend/pull/28350) 已合并
  - 中文：[BugFix][Scheduler] Account for draft slots in the DyntraLB batch token budget
  - 说明：Fixes 28349 Purpose With a standalone draft model ( method="draft model" ), each scheduled request requires one additional input row for drafting. DyntraLB 解码 nodes with recompute scheduling disabled previously counted only target token
- [PR #27445](https://github.com/vllm-project/vllm-ascend/pull/27445) 已合并
  - 中文：[Performance] 融合 MLA NoPE 解码 preprocessing with TileLang on Ascend 950
  - 原文：[Performance] Fuse MLA NoPE decode preprocessing with TileLang on Ascend 950
  - 说明：Purpose — 减少 内核 launches in GLM-5.3-Flash MLA 解码. - Implementation — 融合 MLA NoPE 解码 Preprocessing applies Q and KV RMSNorm, writes packed FP8 KV slots and optionally produces MXFP8 Q in one TileLang 内核. - Architectu
- [Issue #29269](https://github.com/vllm-project/vllm-ascend/issues/29269) 进行中
  - 中文：[Bug] SwigluStep Triton 内核 fails with UB overflow on wide rows and Vector Core 507035 on >= 2^31 elements
  - 原文：[Bug]: SwigluStep Triton kernel fails with UB overflow on wide rows and Vector Core 507035 on >= 2^31 elements
- [PR #28522](https://github.com/vllm-project/vllm-ascend/pull/28522) 已合并
  - 中文：[BugFix][KV Pool] Adapt MemCache 配置 解析 for MemCache 1.5
  - 原文：[BugFix][KV Pool] Adapt MemCache config parsing for MemCache 1.5
  - 说明：Adapt MemCache 配置 解析 for MemCache 1.5 (docs landed in 28526): 1. 支持 colon-separated layered protocols (e.g. device sdma:device rdma ) when checking device sdma in MemcacheBackend (Ascend/memcache 710). 2. 支持 unifie
- [PR #29230](https://github.com/vllm-project/vllm-ascend/pull/29230) 已合并
  - 中文：[Revert][Refactor][Worker] Revert " Retire the Ascend UVA buffer patch" (#27889)
  - 原文：[Revert] Revert "[Refactor][Worker] Retire the Ascend UVA buffer patch" (#27889)
  - 说明：Revert of PR 27889 (merged onto main ). Original PR: 27889 Original author: @yzeyu71 合并 commit: 343e405819b17cf4d2c5bbb977e32c75fab92b8d --- Upstream vllm-project/vllm 76853 (合并 commit bf7d26634f , synced into this repository via the
- [PR #29211](https://github.com/vllm-project/vllm-ascend/pull/29211) 已合并
  - 中文：[BugFix][v0.34.0] Scope verification RoPE headroom to active capacity
  - 说明：Follow-up to 29117, which is now merged into releases/v0.34.0 . The merged PR 新增 2 num 投机 tokens to all 投机 RoPE caches. That changes the 缓存 shape for 投机 deployments that do not need verification headroom. A
- [PR #29208](https://github.com/vllm-project/vllm-ascend/pull/29208) 已合并
  - 中文：[Community] Narrow CuixyHW's CODEOWNERS coverage to 夜间 tests only
  - 原文：[Community] Narrow CuixyHW's CODEOWNERS coverage to nightly tests only
  - 说明：Narrows @CuixyHW's CODEOWNERS coverage from the whole /tests/ tree down to /tests/e2e/夜间 only (as 新增 in 28159). The /tests/ root rule currently makes @CuixyHW a 必填 reviewer for every file under tests/ (unit tests, pull request
- [Issue #29238](https://github.com/vllm-project/vllm-ascend/issues/29238) 进行中
  - 中文：[RFC] EPLB Roadmap Q1 2027
  - 原文：[RFC]: EPLB Roadmap Q1 2027
  - 说明：Workstream Scope Related Issues / PRs Alignment with 26546 --- --- --- --- --- 1 General EPLB framework for 稀疏 draft models Feature 28635, 29076, 29077, 25989 投机解码 2 新增 mode="auto" to skip planning/rearrangement when ba
- [PR #28905](https://github.com/vllm-project/vllm-ascend/pull/28905) 已合并
  - 中文：[Refactor][Model] Retire superseded HY4 IndexPool 内核 and simplify QSFA dispatch
  - 原文：[Refactor][Model] Retire superseded HY4 IndexPool kernels and simplify QSFA dispatch
  - 说明：The A5 image pins FlashInfer-Ascend to 0.1.0.dev20261223. Both Linux A5 wheels on the Ascend 夜间 index contain the HY4 model registrations, AscendC implementations and vendor operator manifests for key pool norm, pool key 索引器 and po
- [Issue #29221](https://github.com/vllm-project/vllm-ascend/issues/29221) 进行中
  - 中文：[Bug] MooncakeConnectorV2 layerwise push sends every prompt of a multi-prompt completion to the first prompt's 解码 request
  - 原文：[Bug]: MooncakeConnectorV2 layerwise push sends every prompt of a multi-prompt completion to the first prompt's decode request
- [PR #28443](https://github.com/vllm-project/vllm-ascend/pull/28443) 已合并
  - 中文：[Feature][Model] 支持 multi-token prediction for GLM-5.4 on Ascend
  - 原文：[Feature][Model] Support multi-token prediction for GLM-5.4 on Ascend
  - 说明：Refs 28085 (R02) 新增 MTP to the GLM-5.4 model merged in 28115. GlmLoopMTPModel loads the colocated predictor for text and conditional-generation 检查点. It uses physical layer numbers under the mtp 前缀, limits MRoPE 更新 to draft

#### 2026-12-28

- [PR #28358](https://github.com/vllm-project/vllm-ascend/pull/28358) 已合并
  - 中文：[Feature][Attention] 支持 local HiSparse for GLM-5.4 on Ascend (R05)
  - 原文：[Feature][Attention] Support local HiSparse for GLM-5.4 on Ascend (R05)
  - 说明：Refs 28085 (R05) · Review the single R05 commit against main Dependencies. R05 builds directly on main at 5275f4b , which includes R01 ( 28115). It uses the 共享 AscendKVCacheConfigBuilder and has no dependency on R02 ( 28443). MTP remain
- [PR #28879](https://github.com/vllm-project/vllm-ascend/pull/28879) 已合并
  - 中文：[Performance][MiniMax] 移除 the BF16 MMRS 预填充 cap on A3 TP4
  - 原文：[Performance][MiniMax] Remove the BF16 MMRS prefill cap on A3 TP4
  - 说明：MiniMax M3 on A3 TP4 currently sends pure-预填充 batches above 32,768 rows through separate GEMM and ReduceScatter operations. The BF16 output projection still benefits from fusion at larger row counts. Allow SequenceParallelMMReduceScatte
- [PR #27898](https://github.com/vllm-project/vllm-ascend/pull/27898) 已合并
  - 中文：[BugFix][Worker] Freeze the startup heap before 加载 NPU model 权重
  - 原文：[BugFix][Worker] Freeze the startup heap before loading NPU model weights
  - 说明：Refs 27660 (GC freeze only). The KV 缓存 binding 修复 is tracked separately in 27761. NPUWorker collected garbage during device initialization but first froze the heap after warmup. This left startup objects in the set scanned by cyclic GC
- [PR #25741](https://github.com/vllm-project/vllm-ascend/pull/25741) 已合并
  - 中文：[Performance][MoE] 新增 microbatch SDMA pipeline for Ascend A2 AllGather W4A8 预填充
  - 原文：[Performance][MoE] Add microbatch SDMA pipeline for Ascend A2 AllGather W4A8 prefill
  - 说明：What this PR does Adds a microbatch SDMA 通信/computation 重叠 pipeline ( vllm ascend/ops/融合 moe/ffn dual 重叠.py ) for eager Ascend A2 AllGather W4A8 MoE 预填充 ( stride 2048 ), gated strictly via HardwareProfile.moe all
- [PR #25104](https://github.com/vllm-project/vllm-ascend/pull/25104) 已合并
  - 中文：[Feature][PCP+DCP] Use 解码 注意力 for short prefills
  - 原文：[Feature][PCP+DCP] Use decode attention for short prefills
  - 说明：Model Runner V2 now supports 解码 注意力 for short prefills when 预填充 context parallelism (PCP) and 解码 context parallelism (DCP) are 启用 together. A step qualifies when it adds one prompt token to a computed 前缀 , excludi
- [PR #28991](https://github.com/vllm-project/vllm-ascend/pull/28991) 已合并
  - 中文：[Feature][HiSparse] 支持 Mooncake Pull and layerwise Push for GLM-5.3-Flash
  - 原文：[Feature][HiSparse] Support Mooncake Pull and layerwise Push for GLM-5.3-Flash
  - 说明：Purpose : 支持 分离式预填充/解码 (Mooncake MemFabric Pull and layerwise Push) for GLM-5.3-Flash HiSparse models using KPool-compressed 索引器 ( AscendIndexerKPoolSpec ), KPool tail ring 缓存 ( AscendIndexerKPoolTailSpec ),
- [Issue #29038](https://github.com/vllm-project/vllm-ascend/issues/29038) 进行中
  - 中文：[RFC] On-Demand Top-p Rejection Sampling for 投机解码
  - 原文：[RFC]: On-Demand Top-p Rejection Sampling for Speculative Decoding
  - 说明：Motivation. In 投机解码 (such as MTP , EAGLE , and DFlash ), a single target model forward pass produces N = B (K + 1) logit rows in parallel for B requests with K draft tokens, over a vocabulary V typically spanning 100K to 260
- [Issue #29031](https://github.com/vllm-project/vllm-ascend/issues/29031) 进行中
  - 中文：[Bug] aclrtHostRegisterV2 fails with rc=207000 when 加载 BF16 Engram 权重 with cpu_offload=True (_ACL_HOST_REG_READONLY)
  - 原文：[Bug]: aclrtHostRegisterV2 fails with rc=207000 when loading BF16 Engram weights with cpu_offload=True (_ACL_HOST_REG_READONLY)
- [Issue #29014](https://github.com/vllm-project/vllm-ascend/issues/29014) 进行中
  - 中文：[New Model] 支持 Mistral Small 4 and Mistral 5 (NemoChonk) on Ascend A2
  - 原文：[New Model]: Support Mistral Small 4 and Mistral 5 (NemoChonk) on Ascend A2
  - 说明：The model to consider. 支持 Mistral Small 4 and Mistral 5 (NemoChonk) on Ascend A2 Description Track the adaptation of the Mistral model series on Atlas A2 (Ascend 910B): Mistral Small 4 ( mistralai/Mistral-Small-4-119B-2603 , Hugging Fa
- [PR #27734](https://github.com/vllm-project/vllm-ascend/pull/27734) 已合并
  - 中文：[Refactor][KV Cache] Use unified KV 缓存 allocation for Step-3.5 and Step-3.7
  - 原文：[Refactor][KV Cache] Use unified KV cache allocation for Step-3.5 and Step-3.7
  - 说明：Superseded by 27954. The Step-3.5 and Step-3.7 allocation changes and tests are included in 2d1a64057. Please continue the review there. Step-3.5 and Step-3.7 use both full and sliding-window 注意力. The V2 allocator already supports thi
- [PR #27791](https://github.com/vllm-project/vllm-ascend/pull/27791) 已合并
  - 中文：[Feature][KV Cache] 支持 fine-grained 前缀 hits for DFlash sliding windows
  - 原文：[Feature][KV Cache] Support fine-grained prefix hits for DFlash sliding windows
  - 说明：Hybrid targets can reuse partial Mamba/GDN 检查点, but the DFlash window manager requires whole blocks. This can reject a valid --前缀-match-unit such as 64 at startup. This adapts the window behavior discussed in vLLM 67547. It is i
- [Issue #28982](https://github.com/vllm-project/vllm-ascend/issues/28982) 进行中
  - 中文：[Bug][A3] Batch-invariant FIA peak 显存 scales with the full 交错 KV 缓存 and causes OOM during graph warmup
  - 原文：[Bug][A3] Batch-invariant FIA peak memory scales with the full interleaved KV cache and causes OOM during graph warmup
  - 说明：On A3, batch-invariant 融合 infer 注意力 (BI FIA) needs roughly one extra layer of key/value (KV) storage during a 解码 call when the K and V tensors are views of 交错 pages. With the same logical shapes, contiguous K and V kee
- [PR #28874](https://github.com/vllm-project/vllm-ascend/pull/28874) 已合并
  - 中文：[BugFix] 拆分 ascend_qsa_shared_dynamic_quant for piecewise replay
  - 原文：[BugFix] Split ascend_qsa_shared_dynamic_quant for piecewise replay
  - 说明：Fixes 28942 Summary - Register vllm::ascend qsa 共享 dynamic quant in the Ascend piecewise splitting ops list. - 新增 a 回退 assertion in test setup compile backend keeps static 内核 flags under piecewise . Root cause When the BF16
- [Issue #28976](https://github.com/vllm-project/vllm-ascend/issues/28976) 进行中
  - 中文：[RFC] Reuse verified native builds across PR-triggered 夜间 jobs
  - 原文：[RFC]: Reuse verified native builds across PR-triggered Nightly jobs
  - 说明：Motivation. A single /夜间 request can install the same PR on multiple NPU runners. Each job replaces the image checkout before installing the PR. This discards native libraries even when only Python code changed. When native code does c
- [PR #25739](https://github.com/vllm-project/vllm-ascend/pull/25739) 已合并
  - 中文：[Performance][W4A8] 启用 large-batch GMM2 tuning_config on Ascend A2
  - 原文：[Performance][W4A8] Enable large-batch GMM2 tuning_config on Ascend A2
  - 说明：[0, 0, -1] On Ascend A2, large-batch W4A8 MoE apply gmm2 ( torch npu.npu grouped matmul with rows = 6145 ) runs significantly faster when tuning 配置= is passed (lifting CANN's extra-workspace cap on large 预填充 batches). This PR: - Adds
- [PR #25930](https://github.com/vllm-project/vllm-ascend/pull/25930) 已合并
  - 中文：[Refactor] 对齐 Ascend 流水线并行 通信 with upstream PPTransport
  - 原文：[Refactor] Align Ascend pipeline parallel communication with upstream PPTransport
  - 说明：This PR aligns Ascend 流水线并行 (PP) 通信 with the upstream vLLM PPTransport abstraction to 减少 duplicated 通信 logic and simplify future maintenance. The main changes include: - Introduce HcclTransport and crea
- [PR #27612](https://github.com/vllm-project/vllm-ascend/pull/27612) 已合并
  - 中文：[Refactor] Move the msprobe dump lifecycle into observability
  - 说明：The v2 model runner owned the whole msprobe dump lifecycle: it chose PrecisionDebugger or AclGraphDumper from the cudagraph mode, turned a failed AclGraphDumper import into an actionable error, and tracked the dump window in self.debugger /
- [PR #28907](https://github.com/vllm-project/vllm-ascend/pull/28907) 已合并
  - 中文：[BugFix][HiSparse] 启用 TP-共享 MemFabric Host pool for standalone HiSparseConnector
  - 原文：[BugFix][HiSparse] Enable TP-shared MemFabric Host pool for standalone HiSparseConnector
  - 说明：Purpose : After 23584 restricted plan 共享 host pool() to uses memfabric pd(transfer) , standalone HiSparseConnector configured with transfer backend="memfabric" fell back to allocating a separate private MemFabric Host pool on every TP
- [Issue #28952](https://github.com/vllm-project/vllm-ascend/issues/28952) 已关闭
  - 中文：[Bug] Qwen4-35B-A3B A2 5.3 1P1D (w4a8c8) hits 507035 with official pinned_mem_register:True
  - 原文：[Bug]: Qwen4-35B-A3B A2 5.3 1P1D (w4a8c8) hits 507035 with official pinned_mem_register:True
- [PR #27566](https://github.com/vllm-project/vllm-ascend/pull/27566) 已合并
  - 中文：[BugFix][QFA] 修复 static-内核 graph capture failure with INT8 KV 缓存
  - 原文：[BugFix][QFA] Fix static-kernel graph capture failure with INT8 KV cache
  - 说明：Fixes capture-window state reuse bugs exposed when --kv-缓存-dtype int8 ( QK INT8 DYNAMIC V INT8 ) runs with 启用 static 内核=true and 启用 npugraph ex=true (validated together with 启用 super 内核=true ). During static-内核 op

#### 2026-12-27

- [PR #24867](https://github.com/vllm-project/vllm-ascend/pull/24867) 已合并
  - 中文：[Feature][Model] 支持 Amazon Ergo MXFP8 on Ascend
  - 原文：[Feature][Model] Support Amazon Ergo MXFP8 on Ascend
  - 说明：Adds 支持 for Amazon-FMR/Ergo-mxfp8 on Ascend 950DT. The adapter reuses the upstream Ergo decoder and 检查点 加载 from vllm-project/vllm 71117 and uses Ascend Model Runner V2 for full 解码 graphs. Expert parallelism shards the E
- [PR #27701](https://github.com/vllm-project/vllm-ascend/pull/27701) 已合并
  - 中文：[Refactor][PCP] 移除 the Ascend PCP partitioning patch for PCP+DCP prefills
  - 原文：[Refactor][PCP] Remove the Ascend PCP partitioning patch for PCP+DCP prefills
  - 说明：移除 Ascend's iter rank chunks override and let upstream vLLM partition PCP prefills when DCP is 启用. The local patch replicated short prefills across PCP ranks and redistributed tail chunks to 避免 empty fragments. That duplicated w
- [Issue #28821](https://github.com/vllm-project/vllm-ascend/issues/28821) 进行中
  - 中文：[Bug][v0.23.0rc1] Direct requests to an MTP 解码 node repeat the same token pair during local 预填充
  - 原文：[Bug]: [v0.23.0rc1] Direct requests to an MTP decode node repeat the same token pair during local prefill
- [PR #28093](https://github.com/vllm-project/vllm-ascend/pull/28093) 已合并
  - 中文：[Refactor] Simplify 注意力 元数据 preparation for AR 投机解码
  - 原文：[Refactor] Simplify attention metadata preparation for AR speculative decoding
  - 说明：Follow the approach in 23448 to simplify 注意力 元数据 preparation for AR 投机解码. Previously, build draft attn metadatas() prepared draft 元数据 immediately before FULL graph replay. This late preparation 必填 addit
- [PR #27499](https://github.com/vllm-project/vllm-ascend/pull/27499) 已合并
  - 中文：[BugFix][EPLB] Raise the HIXL session timeout for slow-rank initialization
  - 说明：Motivation On a 16-NPU A3 host we start vLLM 0.34 (tp2/pcp4, 8 ranks, large hybrid MoE model) and engine startup failed with only this user-可见 error: "See root cause above" had no root cause in the log. Instrumenting HixlSession.initia
- [PR #28498](https://github.com/vllm-project/vllm-ascend/pull/28498) 已合并
  - 中文：[BugFix][EPLB] Log the original error when the HIXL init rollback fails
  - 说明：What When HixlSession.初始化() fails and the rollback in close() also fails, the original exception is replaced by SystemExit("HIXL initialization rollback failed; worker must terminate") . That SystemExit is what is serialized over RPC
- [PR #28780](https://github.com/vllm-project/vllm-ascend/pull/28780) 进行中
  - 中文：[Performance][xlite] Slice the RoPE frequency 缓存 to max_model_len
  - 原文：[Performance][xlite] Slice the RoPE frequency cache to max_model_len
  - 说明：The xlite adapter persists the rotary module's full cossin 缓存 as its fp32/complex64 freq cis tensor. The 缓存 is sized by the 检查点's max position embeddings, so a serve with a shorter --max-model-len pins the excess rows in HBM fo
- [PR #23263](https://github.com/vllm-project/vllm-ascend/pull/23263) 已合并
  - 中文：[Feature][HiSparse] Unify Ascend 稀疏-缓存 layouts with GLM-5.3-Flash
  - 原文：[Feature][HiSparse] Unify Ascend sparse-cache layouts with GLM-5.3-Flash
  - 说明：GLM-5.3-Flash can now 卸载 稀疏 注意力 KV with HiSparse on Ascend 950DT (FP8) and Ascend A3 (INT8) . The KPool index, KPool tail ring, and recurrent KDA states stay on device. 共享 缓存 layout - Both platforms use the 块表

#### 2026-12-26

- [PR #26654](https://github.com/vllm-project/vllm-ascend/pull/26654) 已合并
  - 中文：[BugFix] Clear all 23 open CodeQL alerts blocking the full-scan gate
  - 说明：main currently carries 23 open CodeQL alerts, so any full-scan run of the codeql gate fails CI. This PR clears all 23 alerts by fixing the flagged code (no suppression/配置 exclusions): - py/stack-trace-exposure (12) : the P/D proxy examp
- [PR #28575](https://github.com/vllm-project/vllm-ascend/pull/28575) 已合并
  - 中文：[BugFix][v0.35.0rc][Cherry-pick] Preserve grouped wo_a storage for weight_nz_mode=2
  - 说明：Backport 26487 to releases/v0.35.0rc (base bdfcdfd2c ). The patch applies without conflicts and has the same stable patch ID as upstream commit 7fbe94640a87c0e2413bf22c64055710cb7ea192 . DeepSeek V4.1 Flash W4A8 with 权重 nz mode=2 can st
- [PR #28295](https://github.com/vllm-project/vllm-ascend/pull/28295) 已合并
  - 中文：[Performance][MiniMax M3] Apply the NZ 权重 policy to MegaMoE 共享 experts, LM head and DSpark Markov W2
  - 原文：[Performance][MiniMax M3] Apply the NZ weight policy to MegaMoE shared experts, LM head and DSpark Markov W2
  - 说明：MiniMax M3 rebuilds the 融合 MegaMoE FP8 共享 权重 in ND. The LM head and DSpark Markov W2 also bypass the usual linear 权重 packing. This PR calls maybe trans nz once after 加载 so all three paths follow the existing 权重 layo
- [PR #28629](https://github.com/vllm-project/vllm-ascend/pull/28629) 已合并
  - 中文：[Revert][CI] Revert " Refresh A2/A3/A5 ops-transformer packages to December 24"
  - 原文：[Revert] Revert "[CI] Refresh A2/A3/A5 ops-transformer packages to December 24"
  - 说明：Reverts vllm-project/vllm-ascend 28512 - vLLM main:
- [PR #25051](https://github.com/vllm-project/vllm-ascend/pull/25051) 已合并
  - 中文：[BugFix][LoRA] 修复 wrapper selection for 融合 KDA and MLA projections
  - 原文：[BugFix][LoRA] Fix wrapper selection for fused KDA and MLA projections
  - 说明：Refs 23380. Core-derived KDA and MLA projections can miss Ascend's out-of-tree class matching, leaving requested adapters unapplied. This PR changes selection and tests in two files, reusing vLLM's 权重 allocation, 加载 and execution.
- [Issue #28657](https://github.com/vllm-project/vllm-ascend/issues/28657) 进行中
  - 中文：[Bug][Recipe][Doc] Qwen4-35B-A3B Ascend 910C W4A8C8 recipe binds --host 127.0.0.1, blocking external access
  - 原文：[Bug][Recipe][Doc]: Qwen4-35B-A3B Ascend 910C W4A8C8 recipe binds --host 127.0.0.1, blocking external access
- [Issue #28641](https://github.com/vllm-project/vllm-ascend/issues/28641) 进行中
  - 中文：[Bug][Recipe][Doc] Qwen4-35B-A3B Ascend 910B BF16 recipe sets --max-model-len 1048576 but available KV 缓存 only supports ~262144 tokens
  - 原文：[Bug][Recipe][Doc]: Qwen4-35B-A3B Ascend 910B BF16 recipe sets --max-model-len 1048576 but available KV cache only supports ~262144 tokens
- [Issue #28635](https://github.com/vllm-project/vllm-ascend/issues/28635) 进行中
  - 中文：[RFC] 投机解码 Roadmap Q1 2027
  - 原文：[RFC]: Speculative Decoding Roadmap Q1 2027
  - 说明：Motivation. This roadmap defines the vLLM Ascend 投机解码 priorities for Q1 2027 (January–March), building on the Q4 2026 roadmap. The two core workstreams are Tree 投机解码 and adaptive 投机解码. Tree in
- [Issue #28632](https://github.com/vllm-project/vllm-ascend/issues/28632) 进行中
  - 中文：[Bug][Doc][Recipe] Qwen4-35B-A3B Ascend 910B W4A8 deployment times out unless VLLM_ENGINE_READY_TIMEOUT_S is set
  - 原文：[Bug][Doc][Recipe]: Qwen4-35B-A3B Ascend 910B W4A8 deployment times out unless VLLM_ENGINE_READY_TIMEOUT_S is set
- [PR #28063](https://github.com/vllm-project/vllm-ascend/pull/28063) 已合并
  - 中文：[Refactor][KV Cache] Simplify unified KV 缓存 路由 gate and move multi-group pool sizing to 配置 builder
  - 原文：[Refactor][KV Cache] Simplify unified KV cache routing gate and move multi-group pool sizing to config builder
  - 说明：Simplifies the unified KV 缓存 路由 gate in vllm ascend/worker/v2/attn utils.py , removes the special-case uses upstream 缓存 view branch, and moves multi-group per-layer KV 缓存 pool sizing out of NPUWorker / NPUWorker310 into Ascend
- [Issue #28602](https://github.com/vllm-project/vllm-ascend/issues/28602) 进行中
  - 中文：[RFC] Behavioral tests in tests/e2e/vllm_interface: bump rehearsal for vLLM main
  - 说明：Motivation vllm-ascend pins a vLLM release and bumps periodically, while vLLM main moves fast. Today most upstream breakage is discovered on bump day , leaving a zero-length window for adaptation. The re-启用 Ascend NPU job in vLLM (vllm
- [PR #27530](https://github.com/vllm-project/vllm-ascend/pull/27530) 已合并
  - 中文：[Feature] 新增 multimodal load benchmark example
  - 原文：[Feature] Add multimodal load benchmark example
  - 说明：Explain that vllm bench serve --dataset-name random generates text-only requests and does not exercise the vision encoder. 新增 a random-mm example using the chat backend and a 修复 image bucket so the Qwen-VL-Dense tutorial covers the mult
- [PR #27952](https://github.com/vllm-project/vllm-ascend/pull/27952) 已合并
  - 中文：[Refactor][PR #61452 2] 迁移 Mooncake P2P V2, SFA, HiSparse PD, and V1 connectors to native KVCacheGroup
  - 原文：[Refactor][PR #61452 2] Migrate Mooncake P2P V2, SFA, HiSparse PD, and V1 connectors to native KVCacheGroup
  - 说明：1. Mooncake V2, Mooncake SFA, and HiSparse PD (based on 27606): - Migrates hisparse pd.py , mooncake/{base 调度器,base worker,pull worker,push worker,utils}.py , and mooncake sfa/{adapter,worker}.py to read KVCacheGroup ( manager cls , m
- [PR #28179](https://github.com/vllm-project/vllm-ascend/pull/28179) 已合并
  - 中文：[Refactor][Test] Separate E2E runners and model evaluators from pytest discovery
  - 说明：Keep the 共享 multi-node pytest entry point and move the internal and external DP implementations into runner modules. This prevents pytest from collecting the implementations as separate tests. Run LM/VLM, ASR and reward model evaluation
- [PR #28490](https://github.com/vllm-project/vllm-ascend/pull/28490) 已合并
  - 中文：[Cherry-pick][releases/v0.35.0rc][BugFix][EPLB] Fence expert migration with stream events (from #28433)
  - 说明：Backport of 28433 through d9f55dfe1 onto releases/v0.35.0rc at b7600c4cd . This fixes the EPLB blocking issue observed with 22632. With TorchNPU's 共享 task queue, stream.synchronize() can wait for the whole host queue to drain while fore
- [PR #26630](https://github.com/vllm-project/vllm-ascend/pull/26630) 已合并
  - 中文：[Cherry-pick][releases/v0.34.0] 修复 QLI v2 tables and Refresh feature 支持 notes
  - 原文：[Cherry-pick][releases/v0.34.0] Fix QLI v2 tables and Refresh feature support notes
  - 说明：Backports three documentation fixes from main to v0.34.0: - 25013 documents 支持 for TP 4 in 图模式 and links to the guide. - 25015 corrects the column layout in two QLI v2 design tables. - 25016 links to the existing pipeline parall
- [PR #25922](https://github.com/vllm-project/vllm-ascend/pull/25922) 已合并
  - 中文：[Performance][HiSparse] Take the cooperative resolver path for any top-k that is a multiple of 8
  - 说明：HisparseResolveResidency decides, for each 解码 step of a HiSparse model, which rows of a request's KV 缓存 are resident on the device. The tiling function selects one of two 内核 paths: - the cooperative path : 48 vector cores share t
- [PR #28506](https://github.com/vllm-project/vllm-ascend/pull/28506) 已合并
  - 中文：[Performance][Model] Reuse Nano 稀疏 page mappings
  - 原文：[Performance][Model] Reuse Nano sparse page mappings
  - 说明：What this PR does Reuse Nano's 稀疏 page mappings for layers that share the same forward 元数据 and 缓存 block size. The mappings remain created from the current 元数据 tensors inside the forward context, so graph capture records the
- [PR #28451](https://github.com/vllm-project/vllm-ascend/pull/28451) 已合并
  - 中文：[Performance][Model] Speed up Flash wide residual reads on Ascend 950
  - 说明：Flash's wide residual readout contracts three BF16 residual streams. On Ascend 950, the broadcasted vector-matrix form is expensive for Flash's 5,632-wide 预填充 chunks. Express the same contraction as a batched matrix-vector product and k
- [PR #28441](https://github.com/vllm-project/vllm-ascend/pull/28441) 已合并
  - 中文：[Performance][Model] 避免 repeated FP32 vocabulary 权重 casts for Mistral 5 on Ascend 950
  - 原文：[Performance][Model] Avoid repeated FP32 vocabulary weight casts for Mistral 5 on Ascend 950
  - 说明：With an FP32 vocabulary head, Mistral 5 on Ascend converts the BF16 权重 shard to FP32 at every target projection. On Ascend 950, use the existing NPU matmul with BF16 operands and FP32 output for eligible unquantized heads. Keep upstream

#### 2026-12-25

- [PR #25807](https://github.com/vllm-project/vllm-ascend/pull/25807) 已合并
  - 中文：[Refactor][SpecDecode] Refresh FA3 tiling inside the 融合 draft 解码 graph
  - 原文：[Refactor][SpecDecode] Refresh FA3 tiling inside the fused draft decode graph
  - 说明：This PR reuses the Model Runner V2 draft graph dispatch logic merged in 26358. It changes only the FA3 元数据 builder and its unit tests. FA3 needs 调度器 元数据 (tiling) that matches the KV lengths at each draft step. For EAGLE3 wit
- [PR #26131](https://github.com/vllm-project/vllm-ascend/pull/26131) 已合并
  - 中文：[Feature][HiSparse][A5] 支持 pure-DP PD disaggregation follower URMA prefetch via 共享+AICPU
  - 原文：[Feature][HiSparse][A5] Support pure-DP PD disaggregation follower URMA prefetch via SHARED+AICPU
  - 说明：What this PR does and why we need it This PR builds on 25560 and enables automatic HiSparse follower URMA prefetch for pure-DP 解码 on Ascend 950 (A5) . It preserves upstream C8 融合 注意力 for the leader and uses URMA to refill KV ro
- [PR #27481](https://github.com/vllm-project/vllm-ascend/pull/27481) 已合并
  - 中文：[Feature][HiSparse] 支持 equal-TP1 multi-head NHD PD transfers
  - 原文：[Feature][HiSparse] Support equal-TP1 multi-head NHD PD transfers
  - 说明：Allow multi-head NHD pages when both P and D use TP1. Mooncake preserves their physical page geometry and reuses its common whole-page Pull/Push paths. Unequal TP retains HND and the existing head-sharding path. When the existing 预填充 an
- [PR #24520](https://github.com/vllm-project/vllm-ascend/pull/24520) 已合并
  - 中文：[BugFix][LoRA] Keep MLA/SFA projections bound after LoRA wrapping
  - 说明：After vLLM wraps a projection with LoRA, Ascend MLA/SFA can still call the original layer and silently skip the adapter. This change keeps the backends bound to the current projections and protects mixed batches and absorbed KV-B 更新. -
- [PR #27686](https://github.com/vllm-project/vllm-ascend/pull/27686) 已合并
  - 中文：[Performance][KV Pool] Pack 共享 MemCache DCP shards without 2 MiB padding
  - 原文：[Performance][KV Pool] Pack shared MemCache DCP shards without 2 MiB padding
  - 说明：16498 新增 2 MiB padding between DCP shards in 共享 layerwise MemCache objects after an SDMA write failed with -3102 . At the time, the allocator estimated shard size from a per-layer average rounded down by integer division. For a 78-la
- [PR #28269](https://github.com/vllm-project/vllm-ascend/pull/28269) 已合并
  - 中文：[releases/v0.35.0rc][BugFix][Qwen4Exp] Reuse contiguous MRoPE storage across 预填充 step lengths (backport #27801)
  - 原文：[releases/v0.35.0rc][BugFix][Qwen4Exp] Reuse contiguous MRoPE storage across prefill step lengths (backport #27801)
  - 说明：Fixes 27464. Qwen4Exp 预填充 used to keep a separate copy of the gathered RoPE rows for every distinct 调度器 step length. A worker processing variable-length requests could retain several GiB after the requests finished. A later GDN fo
- [Issue #28444](https://github.com/vllm-project/vllm-ascend/issues/28444) 进行中
  - 中文：[RFC] 支持 the MOBIUS-1 decision model (vllm-sr/mobius-1) on vLLM-Ascend
  - 原文：[RFC]: Support the MOBIUS-1 decision model (vllm-sr/mobius-1) on vLLM-Ascend
  - 说明：Motivation MOBIUS-1 (30B) is a decision model , not a generative LLM. It has no LM head: an FP32 readout matrix and six extension heads replace token generation. One bidirectional read of the input answers 1–128 typed questions (Choice, Yes
- [PR #28225](https://github.com/vllm-project/vllm-ascend/pull/28225) 已合并
  - 中文：[BugFix][v0.34.0] Backport #28129 to 修复 batch_invariant_ops on PyTorch 2.13
  - 原文：[BugFix][v0.34.0] Backport #28129 to fix batch_invariant_ops on PyTorch 2.13
  - 说明：Local batch-invariance E2E passed on both Ascend A3 (TP4) and A5 (Ascend 950, TP1) with full BF16 权重. Backport of 28129 to releases/v0.34.0 . Use the PyTorch 2.13 OBS archive to 修复 the extension build. Route ReduceSum through the pack
- [PR #22909](https://github.com/vllm-project/vllm-ascend/pull/22909) 已合并
  - 中文：[Performance][SpecDecode] 支持 in-place SWA draft 解码 元数据 更新
  - 原文：[Performance][SpecDecode] Support in-place SWA draft decode metadata updates
  - 说明：启用 融合 ACL graph execution for native uncompressed SWA ( dsa v1 ) drafting. This applies to MTP, Eagle and Eagle3 with DCP=1 and 稀疏 KV 卸载 disabled, using the existing graph 配置. Depends on 26358. Each captured draft
- [PR #26204](https://github.com/vllm-project/vllm-ascend/pull/26204) 已合并
  - 中文：[Performance] Reuse Union GBSA scheduling 元数据 across Qwen4Exp QSA layers
  - 原文：[Performance] Reuse Union GBSA scheduling metadata across Qwen4Exp QSA layers
  - 说明：Qwen4Exp Union 预填充 generates GBSA scheduling 元数据 in every QSA layer. This PR moves that work to the Prepare stage. Each participating rank generates one schedule per Union batch and reuses it across QSA layers with compatible head
- [Issue #28418](https://github.com/vllm-project/vllm-ascend/issues/28418) 进行中
  - 中文：[Bug] SparseFlashMlaVllm fails to build for Ascend 950 due to template argument mismatches in arch35
  - 原文：[Bug]: SparseFlashMlaVllm fails to build for Ascend 950 due to template argument mismatches in arch35
- [Issue #28413](https://github.com/vllm-project/vllm-ascend/issues/28413) 进行中
  - 中文：[RFC] Define 缓存-writer ownership for 融合 operators in mixed 注意力 batches
  - 原文：[RFC] Define cache-writer ownership for fused operators in mixed attention batches
  - 说明：Motivation. In a downstream mixed 注意力 extension, a 融合 QKV/RoPE/缓存 operator handles only the compact reused-前缀 token subset; the non-融合 subset remains owned by its 注意力 backend/connector. Both writing the same KV rows
- [Issue #28412](https://github.com/vllm-project/vllm-ascend/issues/28412) 进行中
  - 中文：[RFC] 新增 bounded asynchronous output completion with explicit graph-buffer leases
  - 原文：[RFC] Add bounded asynchronous output completion with explicit graph-buffer leases
  - 说明：Motivation. Multi-worker inference can serialize independent work when CPU result handling shares the replay path or waits for device-wide completion. Separate copy streams help only when graph outputs remain protected until copy completion
- [Issue #28410](https://github.com/vllm-project/vllm-ascend/issues/28410) 进行中
  - 中文：[RFC] Make graph parameter resources explicit for independent 修复-address banks
  - 原文：[RFC] Make graph parameter resources explicit for independent fixed-address banks
  - 说明：Motivation. A downstream extension uses two independent 修复-address staging/KV/output banks with the same token count. Its compatibility layer keys graph events, workspaces, handles and 注意力 parameters by (bank id, num tokens) . Exis
- [PR #27780](https://github.com/vllm-project/vllm-ascend/pull/27780) 已合并
  - 中文：[BugFix] Clarify CANN version used by v0.30.0rc1 image
  - 说明：The v0.30.0rc1 section of the release notes listed CANN 9.2.0 under Dependencies without distinguishing the validated stack from the version bundled in the official image. The v0.30.0rc1 release Dockerfile pins CANN VERSION="9.1.0" , while
- [PR #27529](https://github.com/vllm-project/vllm-ascend/pull/27529) 已合并
  - 中文：[BugFix] Clarify A2 container 共享-显存 sizing
  - 原文：[BugFix] Clarify A2 container shared-memory sizing
  - 说明：Clarify that the A2 Quick Start container examples use --shm-size=1g for lightweight verification. Larger models and production workloads can need more 共享 显存, so the documentation now points readers to the selected model guide and d
- [PR #26535](https://github.com/vllm-project/vllm-ascend/pull/26535) 已合并
  - 中文：[BugFix][Quantization] Route Ascend MX scale 权重 loaders through copy_weight_
  - 原文：[BugFix][Quantization] Route Ascend MX scale weight loaders through copy_weight_
  - 说明：An E8M0 scale encoded as byte 128 represents 2.0. A value-converting copy into a uint8 parameter stores byte 2 , so the layer subsequently reads the wrong scale. On Ascend, device-to-device 拷贝 can also fail with aclnnInplaceCopy error 5
- [Issue #28377](https://github.com/vllm-project/vllm-ascend/issues/28377) 进行中
  - 中文：[Bug][AscendTE] Startup 挂起 after " init adxl" in containerd/k8s containers without /.dockerenv
  - 原文：[Bug]: Startup hang after "[AscendTE] init adxl" in containerd/k8s containers without /.dockerenv
- [Issue #28369](https://github.com/vllm-project/vllm-ascend/issues/28369) 进行中
  - 中文：[Bug]: vllm-ascend镜像内缺乏有效的堆栈采集工具
- [Issue #28368](https://github.com/vllm-project/vllm-ascend/issues/28368) 进行中
  - 中文：[RFC] 支持 adaptive verification for HY4 Flash DFly on Ascend MRV2
  - 原文：[RFC]: Support adaptive verification for HY4 Flash DFly on Ascend MRV2
  - 说明：Motivation @jiajinzhu2 @Slippress, could you help assess the HY4 Flash 注意力 changes and validate DFly adaptive verification (AV) on Ascend? vLLM 77117 enables AV in the DFly 配置 and adds variable-length verification to the NV

#### 2026-12-24

- [PR #27245](https://github.com/vllm-project/vllm-ascend/pull/27245) 已合并
  - 中文：[BugFix][Attention] Count the current token in causal FIA sliding windows (2/N)
  - 说明：Part 2/N of 27236. FIA's pre tokens counts preceding keys. A causal sliding window of size W includes the current token, so the correct bound is W - 1. Previously only DiffusionGemma received this adjustment. 移除 the model-specific is di
- [PR #27675](https://github.com/vllm-project/vllm-ascend/pull/27675) 已合并
  - 中文：[BugFix][MRV2] Order PCP input reuse between target and draft graph capture
  - 说明：Draft 预填充 can overwrite 共享 query offsets and 序列 lengths while the target capture stream still reads them. After target capture, the calling stream waits on ModelAclGraphManager.capture stream only when PCP is 启用 and a tar
- [PR #27913](https://github.com/vllm-project/vllm-ascend/pull/27913) 已合并
  - 中文：[Feature][Model] 支持 native MTP for Mistral 5 Nano on Ascend
  - 原文：[Feature][Model] Support native MTP for Mistral 5 Nano on Ascend
  - 说明：Adds native sequential MTP for Mistral 5 Nano (NemoChonk) using the draft layer bundled with the 检查点. Tracks 26873. - Inherit Core's MTP head, model and decoder forwards. Reuse its input projection, 检查点 mapper and target embed
- [PR #26932](https://github.com/vllm-project/vllm-ascend/pull/26932) 已合并
  - 中文：[1/N][Test][Weight Transfer][Refactor] Isolate GLM Flash meta model construction and reuse ParamMeta in E2E tests
  - 说明：This PR covers only GLM-5.3 Flash case migration and reuse of vLLM parameter 元数据 in 权重 Transfer E2E tests. Related RFC 27539. - Move GLM-5.3 Flash into case.py alongside GLM-5.1. Build its meta model in the trainer through a case-s
- [PR #27502](https://github.com/vllm-project/vllm-ascend/pull/27502) 已合并
  - 中文：[BugFix][KV Pool] Bound local APC by external KV pool 前缀 during layerwise 卸载
  - 原文：[BugFix][KV Pool] Bound local APC by external KV pool prefix during layerwise offload
  - 说明：Review 更新 · 55a5d140b This revision replaces the earlier blanket APC 禁用 with the pool-bounded approach from 27493. It drops the separate pipeline changes from the previous revision. Please review the 更新 behavior against the cu
- [PR #26782](https://github.com/vllm-project/vllm-ascend/pull/26782) 已合并
  - 中文：[Performance][MiniMax] Reuse GBSA outputs and 序列-parallel buffers in M3
  - 原文：[Performance][MiniMax] Reuse GBSA outputs and sequence-parallel buffers in M3
  - 说明：MiniMax M3 inference 拷贝 the output of a complete GBSA 预填充 into an equally sized buffer before projection. It also 拷贝 two 序列-parallel buffers and repeats a residual addition for auxiliary hidden states. This PR reuses the t
- [PR #27890](https://github.com/vllm-project/vllm-ascend/pull/27890) 已合并
  - 中文：[Refactor][Config] Reuse vLLM checks and validate AscendConfig inputs earlier
  - 说明：Follow-up to 27341. vLLM resolves Engram before calling the platform hook. The same order holds on v0.35.0. This removes checks that were repeated in the Ascend hook and moves two local checks to AscendConfig construction. - Use the Engram
- [PR #28111](https://github.com/vllm-project/vllm-ascend/pull/28111) 已合并
  - 中文：[Doc] Revert " 更新 ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials"
  - 原文：Revert "[Doc] Update ASCEND_TRANSFER_TIMEOUT from 10000 to 20000 in model tutorials"
  - 说明：Reverts vllm-project/vllm-ascend 27978 Only A5 servers using UBoE bonding need the longer ASCEND TRANSFER TIMEOUT to handle traffic failback. All the tutorial examples and recipe settings changed in 27978 apply to A2 or A3 hardware. No A5 c
- [PR #28061](https://github.com/vllm-project/vllm-ascend/pull/28061) 已合并
  - 中文：[BugFix][v0.35.0rc] 恢复 MegaMoE DP synchronization on Ascend A2 and A3
  - 原文：[BugFix][v0.35.0rc] Restore MegaMoE DP synchronization on Ascend A2 and A3
  - 说明：Fixes 28685 Backport of 28059 ( main ) to releases/v0.35.0rc for the A2/A3 CANN MegaMoE DP-sync 回退 introduced when 24148 移除 the MegaMoE guards from should skip allreduce across dp group . On Ascend A2 and A3, skipping DP synchr
- [PR #28059](https://github.com/vllm-project/vllm-ascend/pull/28059) 已合并
  - 中文：[BugFix] 恢复 MegaMoE DP synchronization on Ascend A2 and A3
  - 原文：[BugFix] Restore MegaMoE DP synchronization on Ascend A2 and A3
  - 说明：Fixes 28685 After 24148 移除 the MegaMoE guards from should skip allreduce across dp group , Ascend A2 and A3 workers running CANN MegaMoE could skip DP 元数据 synchronization and select the variable-batch MC2 path ( global bs 0 ). On
- [PR #28222](https://github.com/vllm-project/vllm-ascend/pull/28222) 已合并
  - 中文：[revert] revert #25747
  - 说明：Reverts 25747 ( e5c23c5ad ) to temporarily withdraw unreleased hardware 支持 from main : - Revert device type registration, 运行时 SoC mapping, and HardwareProfile entry introduced in 25747. - 更新 tests/ut/platform/test platform.py::
- [PR #28233](https://github.com/vllm-project/vllm-ascend/pull/28233) 已合并
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 修复 AIDD documentation issues (from #28209)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Fix AIDD documentation issues (from #28209)
  - 说明：Cherry-pick of the AIDD documentation fixes from 28209 ( main ) to releases/v0.34.0 . - docs/source/user guide/配置/additional 配置.md : 950 DT&950PR - 950DT&950PR , msprobe - msProbe , msmonitor - msMonitor , AscendC FwdH - Asce
- [PR #27996](https://github.com/vllm-project/vllm-ascend/pull/27996) 已合并
  - 中文：[Refactor][Worker] Delegate NPU worker lifecycle and KV 缓存 setup to GPUWorker
  - 原文：[Refactor][Worker] Delegate NPU worker lifecycle and KV cache setup to GPUWorker
  - 说明：Continues 25808 after the handoff from @Ronald1995. This PR adapts the cherry-picked 6efb7b687 to the current Ascend worker and adds 回退 tests for KV pool selection. Refs 18920 (Stage 2) and 22572 (W7-3). NPUWorker duplicated common
- [Issue #28249](https://github.com/vllm-project/vllm-ascend/issues/28249) 进行中
  - 中文：[RFC] Deprecate legacy INT8 C8 量化 paths (GQA C8 pseudo-量化 and MLA INT8 C8/FIA)
  - 原文：[RFC]: Deprecate legacy INT8 C8 quantization paths (GQA C8 pseudo-quantization and MLA INT8 C8/FIA)
  - 说明：Motivation. vLLM Ascend currently carries legacy ModelSlim INT8 C8 KV-缓存 量化 paths that depend on FIA: 1. GQA INT8 C8 pseudo-量化 ( KV 缓存 type="C8" , implemented by AscendC8KVCacheAttentionMethod / AscendC8AttentionBa
- [Issue #28248](https://github.com/vllm-project/vllm-ascend/issues/28248) 进行中
  - 中文：[RFC] Deprecate 稀疏 KV 卸载 in favor of HiSparse
  - 原文：[RFC]: Deprecate sparse KV offload in favor of HiSparse
  - 说明：Motivation. 稀疏 KV 卸载 ( additional 配置.稀疏 KV 卸载 配置 ) is the legacy 稀疏-注意力 解码 KV 卸载 path used by GLM models on Ascend A3. It keeps the 稀疏 main KV history in host 显存 and 拷贝 the selected t
- [PR #28247](https://github.com/vllm-project/vllm-ascend/pull/28247) 进行中
  - 中文：[Performance] Write the MMRS fallback GEMM into a zero-tailed TP-aligned buffer to skip the per-layer pad cat
  - 说明：Under 序列 parallelism, every decoder layer must 减少-scatter its 注意力 output over the TP group. When the token count is not divisible by the TP size, SequenceParallelMMReduceScatterOp materialized the GEMM output at num tokens r
- [PR #27919](https://github.com/vllm-project/vllm-ascend/pull/27919) 已合并
  - 中文：[BugFix][v0.34.0] 重命名 sparse_flash_mla to sparse_flash_mla_vllm
  - 原文：[BugFix][v0.34.0] Rename sparse_flash_mla to sparse_flash_mla_vllm
  - 说明：Backport of 23836 to releases/v0.34.0 , cherry-picked from 2d8a4a9ec5e3875fa7cc330e7a90983fed28d43e . 重命名 the bundled 稀疏 Flash MLA CANN operator to 稀疏 flash mla vllm / SparseFlashMlaVllm so its ACLNN symbols do not collide with C
- [PR #28224](https://github.com/vllm-project/vllm-ascend/pull/28224) 已合并
  - 中文：[Revert][Feature] Revert " 新增 build scaffold, 自定义算子 configs, and HardwareProfile gates" (#27298)
  - 原文：[Revert] Revert "[Feature] Add build scaffold, custom op configs, and HardwareProfile gates" (#27298)
  - 说明：[RFC] Revert of PR 27298 (merged onto main ). Original PR: 27298 Original author: @wangyao-i 合并 commit: 3f63988b0e50a87e4e36db2af24e0ed1dd12da1d --- Refs 26616 ( : Phased 支持 for Ascend 960 (A6) on vLLM Ascend). This PR delivers the mi
- [PR #27516](https://github.com/vllm-project/vllm-ascend/pull/27516) 已合并
  - 中文：[Performance][EPLB] 改进 STAIR search under rank and cross-node transfer limits
  - 原文：[Performance][EPLB] Improve STAIR search under rank and cross-node transfer limits
  - 说明：With a small rank transfer limit , global placement can run out of feasible senders before completing a layer. STAIR can then miss useful exchanges that fit the budget. This PR supersedes 27463 and applies the same incremental search to sin
- [PR #28029](https://github.com/vllm-project/vllm-ascend/pull/28029) 已合并
  - 中文：[Refactor][SpecDecode] Simplify DFlash QuaRot alignment and tied target 权重 lookup
  - 原文：[Refactor][SpecDecode] Simplify DFlash QuaRot alignment and tied target weight lookup
  - 说明：This refactors the QuaRot draft 加载 path following 26258. 1. On Ascend, Qwen DFlash builds its auxiliary FC as a ReplicatedLinear. Check the layer's 量化 method directly so an FC excluded from draft 量化 still gets 对齐

#### 2026-12-23

- [PR #27421](https://github.com/vllm-project/vllm-ascend/pull/27421) 已合并
  - 中文：[Performance][EPLB] Vectorize STAIR validate_plan to 移除 每步 Python-loop overhead
  - 原文：[Performance][EPLB] Vectorize STAIR validate_plan to remove per-step Python-loop overhead
  - 说明：Motivation StairEplbPolicy.validate plan ran on every rebalance and walked layers x ranks x slots with nested Python loops (per-element dict lookups, scalar NumPy reads). This held the GIL and, in host-bound 预填充 / mixed PD workloads, le
- [PR #28031](https://github.com/vllm-project/vllm-ascend/pull/28031) 已合并
  - 中文：[Refactor][SpecDecode] 移除 defensive dtype overrides from the DFlash loader
  - 原文：[Refactor][SpecDecode] Remove defensive dtype overrides from the DFlash loader
  - 说明：移除 the extra defensive logic 新增 in 26258 around the DFlash post process hook. The Ascend loader was tracking LM head identity and overriding two dtype settings after model 加载. Keeping this logic in the generic loader couples it
- [PR #26531](https://github.com/vllm-project/vllm-ascend/pull/26531) 已合并
  - 中文：[BugFix][V2] 修复 C2 adaptive-verification calibration scratch pages and synthetic-history lengths
  - 原文：[BugFix][V2] Fix C2 adaptive-verification calibration scratch pages and synthetic-history lengths
  - 说明：Follow-up to 25584. During MRV2 adaptive-verification profiling ( profile adaptive verification() ), dummy calibration could assign the null C2 state page (block 0 , skipped by the C2 压缩器), let C2 writes 重叠 with 共享-pool KV r
- [PR #27089](https://github.com/vllm-project/vllm-ascend/pull/27089) 已合并
  - 中文：[Feature][Model] 支持 Mistral 5 Nano 稀疏 MQA and 1M context on Ascend (2/N)
  - 原文：[Feature][Model] Support Mistral 5 Nano sparse MQA and 1M context on Ascend (2/N)
  - 说明：Implements 2/N of 26873 for Mistral 5 Nano (NemoChonk). It extends the 2,048-token dense path to 1,048,576 total tokens with paged 稀疏 MQA on Ascend 950DT. Upstream revision. Use vLLM f29d4b85c as in 1/N. No model overlay is needed. - Lo
- [PR #26258](https://github.com/vllm-project/vllm-ascend/pull/26258) 已合并
  - 中文：[BugFix][SpecDecode] 对齐 Qwen DFlash 权重 with QuaRot targets
  - 原文：[BugFix][SpecDecode] Align Qwen DFlash weights with QuaRot targets
  - 说明：Qwen DFlash consumes auxiliary hidden states from the target. A QuaRot target rotates those states regardless of whether the draft supplies its own embedding or LM head. Register an Ascend subclass for DFlashDraftModel and use the existing
- [Issue #28020](https://github.com/vllm-project/vllm-ascend/issues/28020) 进行中
  - 中文：[Bug] MooncakeConnectorV2 + Qwen4-35B-A3B (num_key_value_heads=2, TP=1) fails at startup: "MooncakeConnector NHD requires exactly one KV head per TP rank."
  - 原文：[Bug]: MooncakeConnectorV2 + Qwen4-35B-A3B (num_key_value_heads=2, TP=1) fails at startup: "MooncakeConnector NHD requires exactly one KV head per TP rank."
- [PR #27556](https://github.com/vllm-project/vllm-ascend/pull/27556) 已合并
  - 中文：[Refactor][KV Pool] Share AscendStore 缓存 policy for capacity-only 解码
  - 原文：[Refactor][KV Pool] Share AscendStore cache policy for capacity-only Decode
  - 说明：When 解码 fails to start In the affected disaggregated deployments, 预填充 (P) looks up and reuses prefixes in AscendStore. 解码 (D) contributes storage capacity to the same pool. A separate P/D connector transfers the request's KV fro
- [PR #27003](https://github.com/vllm-project/vllm-ascend/pull/27003) 已合并
  - 中文：[Performance][HiSparse] Generalize A5 residency resolver specialization for 14336 hot slots and non-pow2 hash tables
  - 说明：Previously, the Ascend 950 (A5) SIMT resolve vf 内核 in csrc/注意力/hisparse resolve residency/op 内核/ only specialized (hotSlots == 10240, hashSize == 16384) and fell back to the generic unspecialized path for other hot-slot sizes
- [Issue #27990](https://github.com/vllm-project/vllm-ascend/issues/27990) 进行中
  - 中文：[RFC] Validate quantized draft LM heads with an FP32 target head on Ascend MRV2
  - 原文：[RFC]: Validate quantized draft LM heads with an FP32 target head on Ascend MRV2
  - 说明：Scope @zhaomingyu13, could you include the FP32 target head case in the NPU validation for 21668 and 21799 and share the results here? vLLM 75378 allows a private quantized draft LM head to compute in its own 精度 and cast the resultin
- [Issue #27981](https://github.com/vllm-project/vllm-ascend/issues/27981) 进行中
  - 中文：[RFC] 对齐 MRV2 adaptive verification profiling with KV read costs on Ascend
  - 原文：[RFC]: Align MRV2 adaptive verification profiling with KV read costs on Ascend
  - 说明：Motivation vLLM 74608 separates the cost of reading KV history from the cost of additional query tokens. The previous profile charged each extra draft as if it 新增 another request with its own KV history. This can make adaptive verificati
- [PR #23139](https://github.com/vllm-project/vllm-ascend/pull/23139) 已合并
  - 中文：[BugFix][MoE] Validate 融合 路由 against expert groups
  - 原文：[BugFix][MoE] Validate fused routing against expert groups
  - 说明：Fixes 23037. Refs 25551. This integrates the 重叠 call-site 修复 and boundary coverage from 25551. The latent MoE stream selector and native router now both check router logits . A different hidden width can no longer send unsupported rou
- [PR #27375](https://github.com/vllm-project/vllm-ascend/pull/27375) 已合并
  - 中文：[Feature][Scheduler] 新增 opt-in SJF ordering to the ShortRequestFirst short queue
  - 原文：[Feature][Scheduler] Add opt-in SJF ordering to the ShortRequestFirst short queue
  - 说明：ShortRequestFirst (SRF) already prioritizes short prompts. Tune threshold first if the workload has distinct short and long groups. This PR adds an optional shortest-job-first (SJF) order for services where many requests queue together and
- [PR #27470](https://github.com/vllm-project/vllm-ascend/pull/27470) 已合并
  - 中文：[BugFix][KV Cache] Preserve per-layer KV 缓存 dtypes with QFA INT8
  - 原文：[BugFix][KV Cache] Preserve per-layer KV cache dtypes with QFA INT8
  - 说明：With QFA INT8 启用 on the target, a BF16 or FP16 draft layer could be assigned an INT8 缓存 packet even though its layer 配置 requested dense K/V. The worker now checks the layer's dtype before selecting QFA INT8 during layout
- [Issue #20367](https://github.com/vllm-project/vllm-ascend/issues/20367) 已关闭
  - 中文：[Bug] PD disaggregation: per-shard pending-reformat stash is overwritten when 注意力 groups become ready in different pull tasks (解码 TP < 预填充 TP), silently corrupting GQA draft KV
  - 原文：[Bug]: PD disaggregation: per-shard pending-reformat stash is overwritten when attention groups become ready in different pull tasks (decode TP < prefill TP), silently corrupting GQA draft KV
- [Issue #27941](https://github.com/vllm-project/vllm-ascend/issues/27941) 进行中
  - 中文：[Bug] 【recipes.vllm.ai】recipe的非池化容器三项挂载（hccn.conf/firmware/sbin）只写在 Guide 文档里、未进入 recipe 脚本
  - 原文：[Bug]: 【recipes.vllm.ai】recipe的非池化容器三项挂载（hccn.conf/firmware/sbin）只写在 Guide 文档里、未进入 recipe 脚本
- [PR #27773](https://github.com/vllm-project/vllm-ascend/pull/27773) 已合并
  - 中文：[BugFix][Model][v0.35.0rc] Backport the DeepSeek V2 pipeline gather for FlashComm1
  - 原文：[BugFix][Model][v0.35.0rc] Backport the DeepSeek V2 pipeline gather for FlashComm1 
  - 说明：Backport 27642 to releases/v0.35.0rc . The model patch and unit tests match 3003d9bd. The temporary 夜间 registration is excluded. GLM-5.3 预填充 on A3 failed with FlashComm1, TP2, PP2 and PCP8. The last local MoE layer returned 1,024 r
- [PR #27710](https://github.com/vllm-project/vllm-ascend/pull/27710) 已合并
  - 中文：[Refactor][PR #61452 3C] 迁移 AscendStore 共享 pool layout and transfer to native KVCacheGroup
  - 原文：[Refactor][PR #61452 3C] Migrate AscendStore shared pool layout and transfer to native KVCacheGroup
  - 说明：Part of RFC 26398 (PR 61452 adaptation — Stage B, PR 3C ). Migrates AscendStore's 共享-pool layout and transfer modules to upstream vLLM's native KVCacheGroup / ManagerConfig / AttentionSpec APIs and removes all vllm ascend.core.KV 缓存
- [Issue #27921](https://github.com/vllm-project/vllm-ascend/issues/27921) 进行中
  - 中文：[Bug]: Qwen4-35B-A3B-w4a8c8在A3上双卡部署无法看到完整图片信息
- [Issue #27268](https://github.com/vllm-project/vllm-ascend/issues/27268) 已关闭
  - 中文：[Bug]：MRv2 EPLB 在 Ascend A2/A6/310P AllGather 路径上静默丢弃或重复执行路由的专家
  - 原文：[Bug]: MRv2 EPLB with redundant experts silently drops or double-executes routed experts on Ascend A2/A6/310P AllGather paths
- [Issue #27280](https://github.com/vllm-project/vllm-ascend/issues/27280) 已关闭
  - 中文：[Bug]：swap_blocks_impl 在区块索引边界检查中使用 <= 而非 <，从而允许越界内存读写
  - 原文：[Bug]: swap_blocks_impl uses <= instead of < for block index bounds checks, allowing out-of-bounds memory reads and writes

#### 2026-12-22

- [PR #27519](https://github.com/vllm-project/vllm-ascend/pull/27519) 已合并
  - 中文：[BugFix][Kimi] 对齐 GQA and MLA DSpark auxiliary capture with vLLM
  - 原文：[BugFix][Kimi] Align GQA and MLA DSpark auxiliary capture with vLLM
  - 说明：This is the main-branch counterpart of 27446 for releases/v0.34.0 . Ascend selected the target's auxiliary stream by draft architecture. 加载 a GQA draft forced the AttnRes mixture, while 加载 an MLA draft forced the running residual
- [PR #27618](https://github.com/vllm-project/vllm-ascend/pull/27618) 已合并
  - 中文：[BugFix][EPLB][v0.35.0rc] Auto-derive HIXL link priority on Ascend 950 to 修复 cross-device connect timeouts
  - 原文：[BugFix][EPLB][v0.35.0rc] Auto-derive HIXL link priority on Ascend 950 to fix cross-device connect timeouts
  - 说明：Backport of 26209 to releases/v0.35.0rc . CANN 9.3.0 flipped the HIXL default D2D link preference to PEER2NET (CLOS, through the 切换 plane). On single-node Ascend 950 systems the 切换 plane may be unprovisioned: the auto-generated CLOS
- [PR #27762](https://github.com/vllm-project/vllm-ascend/pull/27762) 已合并
  - 中文：[BugFix][HiSparse][v0.35.0rc] Backport tuple-aware Triton launches for recycled blocks
  - 说明：Backports 26686 (d04d517f023a71f3ce417f4d9b3aa85cbfd30e94) to releases/v0.35.0rc . Thanks to zhenwenqi2024 and Foriv for the original 修复. On the official A3 RC1 image, HiSparse fails in RecycledGroupInvalidator. prewarm with TypeError: lau
- [PR #27145](https://github.com/vllm-project/vllm-ascend/pull/27145) 已合并
  - 中文：[BugFix][Model] Resolve GLM-5.3-Flash processor configs from the Hub 缓存
  - 原文：[BugFix][Model] Resolve GLM-5.3-Flash processor configs from the Hub cache
  - 说明：Fixes 27144 GLM-5.3-Flash opens the video 配置 as a local file even for a Hub model ID. Resolve both processor configs at the requested model revision using the Transformers 缓存. Reuse the engine tokenizer so its revision can differ fro
- [PR #27147](https://github.com/vllm-project/vllm-ascend/pull/27147) 已合并
  - 中文：[BugFix][Model] 遵循 the GLM-5.3-Flash dynamic video frame cap
  - 原文：[BugFix][Model] Honor the GLM-5.3-Flash dynamic video frame cap
  - 说明：Fixes 27146 The pixel sampler reads max frames and then falls back to the 检查点 cap, skipping the request value of max frame count dynamic. Timestamp generation also omits that option. Forward it through both paths and keep max frames
- [PR #27572](https://github.com/vllm-project/vllm-ascend/pull/27572) 已合并
  - 中文：[Performance][MiniMax M3] Reuse C8 GBSA schedules across ragged 预填充 layers
  - 原文：[Performance][MiniMax M3] Reuse C8 GBSA schedules across ragged prefill layers
  - 说明：27440 introduced reuse of GBSA 元数据 for compatible batches. The rectangular guard still excludes an ordered C8 预填充 step whose queries have unequal lengths. For example, 4096 and 2048 rows give 6144 rows, while the rectangular test e
- [PR #27462](https://github.com/vllm-project/vllm-ascend/pull/27462) 已合并
  - 中文：[Performance][Quantization] 启用 NZ for W2 in the 共享 W4A4 MXFP4 MoE path
  - 原文：[Performance][Quantization] Enable NZ for W2 in the shared W4A4 MXFP4 MoE path
  - 说明：The 共享 W4A4 MXFP4 MoE path previously kept the down projection (W2) in ND even when quantized 权重 conversion was 启用. On Ascend 950DT, NZ reduced GMM2 内核 time for all 13 real 检查点 tested at 272 active rows. At 4,352 ac
- [PR #26472](https://github.com/vllm-project/vllm-ascend/pull/26472) 已合并
  - 中文：[Performance][Qwen4Exp] Exchange PLE convolution boundaries during PCP 预填充
  - 原文：[Performance][Qwen4Exp] Exchange PLE convolution boundaries during PCP prefill
  - 说明：During 预填充 context parallelism (PCP), each rank gathers all PLE inputs after the gate and repeats the full short convolution. Each rank consumes only its own output rows. On eight Ascend A3 devices, exchanging just the convolution histo
- [PR #27696](https://github.com/vllm-project/vllm-ascend/pull/27696) 已合并
  - 中文：[Cherry-pick][BugFix][v0.34.0][HiSparse] Request host 共享 显存 for MemFabric pools (from #26786)
  - 原文：[Cherry-pick][BugFix][v0.34.0][HiSparse] Request host shared memory for MemFabric pools (from #26786)
  - 说明：Backports 26786 (be71b7a66) to releases/v0.34.0. Request 卸载 FLAG HOST SHM explicitly for both the HiSparse 共享 host region and the mapped host allocator. Keep the release branch's newer MemFabric and Memcache pins (1.5.0.dev20261221
- [Issue #27751](https://github.com/vllm-project/vllm-ascend/issues/27751) 进行中
  - 中文：[Bug] MiniMax-M3.1-Flash-W4A8 + A2 两节点混布，multistream_overlap_shared_expert 自检对 bf16 判定过严致启动失败（同 rank 三次复现）
  - 原文：[Bug]: MiniMax-M3.1-Flash-W4A8 + A2 两节点混布，multistream_overlap_shared_expert 自检对 bf16 判定过严致启动失败（同 rank 三次复现）
  - 说明：current environment - vLLM Version: 0.34.0 - vLLM Ascend Version: 0.34.0 （夜间 构建 2026-12-21，CANN 9.3.0，驱动 26.1.0.b083） - Model: /mnt/权重/Minimax-M3.1-Flash-w4a8c8-int8-dp4-1203 （W4A8 + dspark draft， 量化=ascend，63 个 quant 分片
- [PR #27693](https://github.com/vllm-project/vllm-ascend/pull/27693) 已合并
  - 中文：[Cherry-pick][releases/v0.35.0rc][Doc] 更新 MiniMax-M3.1-Flash 权重 links on ModelScope (from #27692)
  - 原文：[Cherry-pick][releases/v0.35.0rc][Doc] Update MiniMax-M3.1-Flash weight links on ModelScope (from #27692)
  - 说明：Backport of 27692 to releases/v0.35.0rc . 更新 the two download links in Section 3.1 of the MiniMax-M3.1-Flash guide so readers can find the Eco-Tech 检查点 on ModelScope. - Atlas 800I A2 and A3 share MiniMax-M3.1-Flash-w4a8c8. - Atl
- [PR #25583](https://github.com/vllm-project/vllm-ascend/pull/25583) 已合并
  - 中文：[BugFix][MoE] Keep SP GEMM+ReduceScatter fusion off next to CANN MegaMoe
  - 说明：Fixes 25581 With 启用 融合 mc2=2/3 (CANN MegaMoe), the engine aborts on the first 预填充 batch in [256, 16384) tokens on A2/A3: CANN MegaMoe keeps the device AI CPU (KFC) 通信 resources for its own 减少-scatter. The 序列-
- [PR #27740](https://github.com/vllm-project/vllm-ascend/pull/27740) 进行中
  - 中文：[BugFix][KV Cache] Refresh LRU for skipped local 前缀 blocks on external hits
  - 原文：[BugFix][KV Cache] Refresh LRU for skipped local prefix blocks on external hits
  - 说明：Fixes local 前缀-缓存 hit collapse on hybrid models (e.g., Full 注意力 + Sliding Window, Chunked Local 注意力, or Mamba) during disaggregated P/D 服务 or external KV-缓存 加载 when external KV hits extend past locally matche
- [Issue #27721](https://github.com/vllm-project/vllm-ascend/issues/27721) 进行中
  - 中文：[RFC] Capture, delivery and trainer validation for five RL replay features on Ascend
  - 原文：[RFC]: Capture, delivery and trainer validation for five RL replay features on Ascend
  - 说明：1. Motivation In reinforcement learning (RL) for large language models, the inference engine generates training samples during rollout. The training framework recomputes the log probabilities (logprobs) of the sampled tokens and 更新 the
- [Issue #26170](https://github.com/vllm-project/vllm-ascend/issues/26170) 已关闭
  - 中文：[Performance] HiSparse: every step that writes more than 64 KV tokens stalls in the invalidation 内核 on Ascend A3 (v0.34.0rc1)
  - 原文：[Performance]HiSparse: every step that writes more than 64 KV tokens stalls in the invalidation kernels on Ascend A3 (v0.34.0rc1)
  - 说明：Summary After a step writes KV, hisparse invalidate written slots (vllm ascend/hisparse/缓存 ops.py) drops the stale hot-缓存 entries that point to the written slots. It uses the batched 内核 invalidate written slots batched only when t
- [PR #23674](https://github.com/vllm-project/vllm-ascend/pull/23674) 已合并
  - 中文：[Refactor][KV Cache] 对齐 MRV2 get_kv_cache_spec with upstream and 移除 collector alignment
  - 原文：[Refactor][KV Cache] Align MRV2 get_kv_cache_spec with upstream and remove collector alignment
  - 说明：[x][x] KV 缓存 Spec Refactor Stack (supersedes 22203) - 23375 (supersedes 23626) — PR-A1 : Unify C8-MXFP KV 缓存 layout ownership on backend and spec - 23658 — PR-A2 : Move HiSparse MLA source KV 缓存 spec ownership to layer/binding - [
- [Issue #27712](https://github.com/vllm-project/vllm-ascend/issues/27712) 进行中
  - 中文：[RFC] 权重 Transfer Roadmap Q1 2027
  - 原文：[RFC]: Weight Transfer Roadmap Q1 2027
  - 说明：No. task Tracking Main deliverable --- --------------------------- --- --- 1 Direct Reload 22836 Accepted model/运行时/transport configurations 2 Draft-model 更新 25794 Independent target/draft synchronization and model validation 3 sha
- [Issue #27707](https://github.com/vllm-project/vllm-ascend/issues/27707) 进行中
  - 中文：[RFC] Maintain Ascend recipes across releases and preserve tutorial links
  - 原文：[RFC]: Maintain Ascend recipes across releases and preserve tutorial links
  - 说明：Motivation. After 0.35 ships, users of 0.34 may still need a newly documented model, an A3 preset or an A5 image correction. Let Ascend maintain each recipe source and let Recipes give it a documentation-style version URL. Each selectable v
- [PR #21698](https://github.com/vllm-project/vllm-ascend/pull/21698) 已合并
  - 中文：[BugFix] Bind YuanRong KV pool transfers to the worker NPU device
  - 说明：YuanRong transfer threads currently derive their NPU device with get world group().local rank when the thread starts. init device() already shifts that rank for ordinary DP/TP, so those topologies normally agree. The mismatch appears when t
- [Issue #27704](https://github.com/vllm-project/vllm-ascend/issues/27704) 进行中
  - 中文：[RFC] KV 缓存 Management Roadmap Q1 2027
  - 原文：[RFC]: KV Cache Management Roadmap Q1 2027
  - 说明：Track Q1 2027 Goals Tracking Sub-Issue / Reference :--- :--- :--- 1. Non-Contiguous & Block-Outermost KV 缓存 Establish first-class block-strided / page-local KV 缓存 contracts, eliminate silent AutoContiguous 拷贝, 启用 BLHNC / BLNHC

#### 2026-12-21

- [PR #27440](https://github.com/vllm-project/vllm-ascend/pull/27440) 已合并
  - 中文：[Performance][MiniMax M3] Reuse 融合 TopK counts and GBSA 元数据 in INT8 预填充
  - 原文：[Performance][MiniMax M3] Reuse fused TopK counts and GBSA metadata in INT8 prefill
  - 说明：MiniMax M3 INT8 预填充 can get sorted logical page IDs and per-query valid counts directly from CANN MsaIndexScore V2. The non-Union 注意力 path discarded the counts, reduced the IDs again, sorted each valid 前缀 and rebuilt the GBSA
- [PR #26921](https://github.com/vllm-project/vllm-ascend/pull/26921) 已合并
  - 中文：[Performance][MoE] 融合 MXFP4 activation 量化 into AllGather 路由
  - 原文：[Performance][MoE] Fuse MXFP4 activation quantization into AllGather routing
  - 说明：AllGather disabled 量化 for MXFP4 inputs without scales, so quant mode=9 was unreachable. Use it to produce packed activations and scales for GMM1 without materializing expanded BF16 rows. This applies to unsharded W4A4 MXFP4 with B
- [PR #26874](https://github.com/vllm-project/vllm-ascend/pull/26874) 已合并
  - 中文：[Feature][Model] Initial 支持 for Mistral 5 Nano (NemoChonk) on Ascend
  - 原文：[Feature][Model] Initial support for Mistral 5 Nano (NemoChonk) on Ascend
  - 说明：Part 1/N of 26873 adds BF16 text generation for Mistral 5 Nano on Ascend. The loader shards MXFP4 experts before dequantizing them to BF16. Context limit — 2,048 tokens total per request, including the prompt and generated tokens. Dense cau
- [PR #27286](https://github.com/vllm-project/vllm-ascend/pull/27286) 已合并
  - 中文：[BugFix][v0.34.0] Keep FA3 tiling storage stable on DSpark graph replay
  - 说明：With anchor sampling and three 投机 tokens, the target verifies four tokens per request while DSpark drafts three. A 22-request bucket captures 66 draft tokens. The generic capture-size list can contain 88 but omit 66. The FA3 builde
- [PR #27223](https://github.com/vllm-project/vllm-ascend/pull/27223) 已合并
  - 中文：[BugFix][Engram] Fall back to HostRegister UVA when DeepEP cannot find a local domain
  - 说明：An A5 DeepEP wheel can 支持 共享 CPU storage but abort its native topology probe when the device has no layer 1. In an eight-rank reproduction the original probe exited with SIGABRT before a Python exception handler could run. Read the
- [PR #27485](https://github.com/vllm-project/vllm-ascend/pull/27485) 已合并
  - 中文：[BugFix] Correct A5 deep-build wheel versions to p2 builds
  - 说明：修正 27346 合入后 A5 deep-build wheel 的版本号：CANN 20261217171500 对应的是 p2 构建，原 PR 漏掉了 .p2 后缀。 涉及以下包： - deep-gemm-ascend - deep-ep-ascend - deep-select-ascend - flash-mla-ascend - tile-内核 - deep-jit-缓存-a5 DEEP GEMM POD VERSION 保持 20261203200
- [PR #25901](https://github.com/vllm-project/vllm-ascend/pull/25901) 已合并
  - 中文：[BugFix][Quantization][MoE] 修复 W4A8 MoE dp/pcp tp_size and 融合 SiLU fallback when EP is disabled
  - 原文：[BugFix][Quantization][MoE] Fix W4A8 MoE dp/pcp tp_size and fused SiLU fallback when EP is disabled
  - 说明：TL;DR - Problem : With W4A8 MoE and 启用 专家并行=False ( TP DP PCP 1 , e.g., DP=2, TP=1 ), AscendW4A8DynamicFusedMoEMethod ignored dp / pcp in self.tp size (leaving w2 scale bias unsharded) and failed to fall back on 融合 SiLU. -
- [PR #25598](https://github.com/vllm-project/vllm-ascend/pull/25598) 已合并
  - 中文：[BugFix] Move NPU-format allocator to utils to 恢复 eplb import isolation
  - 原文：[BugFix] Move NPU-format allocator to utils to restore eplb import isolation
  - 说明：Follow-up to 25578 (already merged): removes the lazy-import workaround by fixing the layering violation at the root. Root cause : 24500 新增 a top-level from vllm ascend.ops.融合 moe.routed experts import empty like preserving npu format
- [PR #26452](https://github.com/vllm-project/vllm-ascend/pull/26452) 已合并
  - 中文：[Feature][xlite] 支持 EPLB in the frontend adapter
  - 原文：[Feature][xlite] Support EPLB in the frontend adapter
  - 说明：Dock xlite with the upstream EPLB machinery ( --启用-eplb , MRV2) — the frontend half of the xlite EPLB binding contract; the backend half is GVirt !815. - Bind each MoE layer's router EPLB state zero-copy ( expert replica 路由 table /
- [Issue #27461](https://github.com/vllm-project/vllm-ascend/issues/27461) 进行中
  - 中文：[RFC] 改进 Correctness and 回退 Coverage of Ascend Triton Operators
  - 原文：[RFC] Improve Correctness and Regression Coverage of Ascend Triton Operators
  - 说明：Motivation We found recurring correctness issues in Ascend Triton operators for linear layers, 注意力, recurrent state 更新, expert 路由, sampling and KV 缓存 management. Some return plausible but incorrect values. Others leave ou
- [Issue #27437](https://github.com/vllm-project/vllm-ascend/issues/27437) 进行中
  - 中文：[Bug] hybrid_GDN_prefix_cache_mamba单检查点导致部分前缀复用受限
  - 原文：[Bug]: hybrid_GDN_prefix_cache_mamba单checkpoint导致部分前缀复用受限
- [PR #26787](https://github.com/vllm-project/vllm-ascend/pull/26787) 已合并
  - 中文：[Refactor][PR #61452 1B] 迁移 注意力, TurboQuant, and V2 元数据 to native KVCacheGroup
  - 原文：[Refactor][PR #61452 1B] Migrate attention, TurboQuant, and V2 metadata to native KVCacheGroup
  - 说明：Part of 26398 (Stage A — PR 1B, 拆分 out from 26399 alongside PR 1C for smaller, independent reviews; reference Draft PoC: 26394). Fixes two active native KVCacheGroup bugs on main and removes dead KV 缓存 compat checks across 注意力,
- [PR #25651](https://github.com/vllm-project/vllm-ascend/pull/25651) 已合并
  - 中文：[BugFix][v0.34.0][LoRA] 避免 rebuilding warmup adapters on idle DP ranks without routed-expert LoRA
  - 原文：[BugFix][v0.34.0][LoRA] Avoid rebuilding warmup adapters on idle DP ranks without routed-expert LoRA
  - 说明：On vLLM 0.34.0, 解码 can be slower with one request than with one request per data-parallel (DP) rank. Idle ranks still run dummy forwards to stay in sync. The upstream V2 runner uses max loras for these forwards, so idle ranks repeatedly
- [Issue #27406](https://github.com/vllm-project/vllm-ascend/issues/27406) 进行中
  - 中文：[RFC] 清理 unused post-注意力 GLM-5.3-Flash MTP rows on Ascend
  - 原文：[RFC]: Prune unused post-attention GLM-5.3-Flash MTP rows on Ascend
  - 说明：Motivation. GLM-5.3-Flash MTP draft 预填充 can run more query rows than are sampled. A FULL graph may pad a small batch up to several request slots, and each request can carry K + 1 rows. Only the last valid row of each request is needed t
- [PR #27401](https://github.com/vllm-project/vllm-ascend/pull/27401) 进行中
  - 中文：[Performance][Batch Invariance] Replace per-batch loop in bmm_batch_invariant with a 3D Triton 内核
  - 原文：[Performance][Batch Invariance] Replace per-batch loop in bmm_batch_invariant with a 3D Triton kernel
  - 说明：In batch-invariant mode ( VLLM BATCH INVARIANT=1 ), 启用 batch invariant mode() in vllm ascend/batch invariant.py binds aten::bmm (Batched Matrix Multiplication, BMM) on the Neural Processing Unit (NPU) dispatch key to bmm batch invariant
- [PR #27393](https://github.com/vllm-project/vllm-ascend/pull/27393) 进行中
  - 中文：[Performance][Qwen4Exp] Defer MTP hidden buffer slice copy outside torch.compile
  - 说明：[:num tokens] Core Idea Root Cause In AscendQwen4ExpModel (which inherits @支持 torch compile from upstream Qwen4ExpModel ), writing self. mtp hidden buffer .copy (multi hidden) inside the compiled forward graph triggers PyTorch AOTAutogra
- [PR #26076](https://github.com/vllm-project/vllm-ascend/pull/26076) 已合并
  - 中文：[Refactor][KV Transfer] Move Mooncake KV buffer registration into connector sleep hooks
  - 说明：Part of 22572, W7-1. Moving Mooncake registration out of NPUWorker lets Ascend reuse upstream worker lifecycle code in a follow-up. Component Change --- --- Mooncake P/D V1 (including D2RH) and V2 (pull and push) implement unregister kv cac
- [PR #26223](https://github.com/vllm-project/vllm-ascend/pull/26223) 已合并
  - 中文：[BugFix][KV Pool] Use 已解析 Mamba block sizes for layerwise CP 缓存 keys
  - 原文：[BugFix][KV Pool] Use resolved Mamba block sizes for layerwise CP cache keys
  - 说明：A 调度器 and a projected PP worker can agree on the actual hybrid 缓存 groups but keep different values of CacheConfig.mamba block size . Hashing those local settings gives them different layout digests, so a worker can populate the poo
- [Issue #27366](https://github.com/vllm-project/vllm-ascend/issues/27366) 进行中
  - 中文：[RFC] 新增 fast-track and first-time-contributor PR triage labels
  - 原文：[RFC]: Add fast-track and first-time-contributor PR triage labels
  - 说明：Status: Draft, for maintainer review - Date: 2026-12-21 - Supersedes: the internal proposal discussed on 2026-12-09/10 (same goal, revised rule set) - Revisions: v2, 2026-12-21 — "CI passed" redefined as test lanes green , not full gate g
- [PR #26602](https://github.com/vllm-project/vllm-ascend/pull/26602) 已合并
  - 中文：[Performance][MoE] Reuse packed MXFP4 expert 权重 views for MegaMoE
  - 原文：[Performance][MoE] Reuse packed MXFP4 expert weight views for MegaMoE
  - 说明：Reuse W4A8 权重 and scale views across eager calls. Check slot identity and storage before reuse so in-place 更新 remain 可见 and replaced slots invalidate cached views. Bypass 缓存 during compilation. Related to 23236. Does this

#### 2026-12-20

- [PR #27309](https://github.com/vllm-project/vllm-ascend/pull/27309) 已合并
  - 中文：[v0.34.0][BugFix][KV Pool] Skip saves for unscheduled async loads (cherry-pick #23742)
  - 说明：Cherry-pick 23742 (a1c8de480c59489d28bbc43bd78c3d03ca85b582) onto releases/v0.34.0. Related to 26175. An unscheduled request waiting on an async KV load has no current Core 块表. Always skip saving in this path so a retained, non-loa
- [PR #27231](https://github.com/vllm-project/vllm-ascend/pull/27231) 已合并
  - 中文：[BugFix][KV Pool] Log layerwise KV and DSpark 前缀 failures
  - 原文：[BugFix][KV Pool] Log layerwise KV and DSpark prefix failures
  - 说明：The 调度器 rejects flat block IDs when a model uses multiple KV 缓存 groups. A failed layerwise read can therefore stop inference. - Treat malformed lookup replies and explicit lookup error frames as 缓存 misses. Skip DSpark and 共享
- [PR #27234](https://github.com/vllm-project/vllm-ascend/pull/27234) 已合并
  - 中文：[BugFix][v0.34.0][KV Pool] Log layerwise KV and DSpark 前缀 failures
  - 原文：[BugFix][v0.34.0][KV Pool] Log layerwise KV and DSpark prefix failures
  - 说明：Backport of 27231 to releases/v0.34.0 . The 调度器 rejects flat block IDs when a model uses multiple KV 缓存 groups. A failed layerwise read can therefore stop inference. - Treat malformed lookup replies and explicit lookup error frames
- [PR #27256](https://github.com/vllm-project/vllm-ascend/pull/27256) 已合并
  - 中文：[v0.34.0] [Feature][KV池] 将默认的Mooncake和Memcache传输QoS设置为4
  - 原文：[v0.34.0] [Feature][KV Pool] Default Mooncake and Memcache transfer QoS to 4
  - 说明：Give AscendStoreConnector workers a consistent transfer priority across Mooncake and Memcache when deployments leave QoS unspecified. Use the existing connector option first, then the backend environment, then priority 4. This preserves exp
- [Issue #27285](https://github.com/vllm-project/vllm-ascend/issues/27285) 进行中
  - 中文：[Bug]：池化场景开启AscendStoreConnector enable_lookup后，D侧池命中请求后触发`Missing Core save block table`断言，EngineCore崩溃并拖垮整个PD服务
  - 原文：[Bug]: 池化场景开启 AscendStoreConnector enable_lookup 后，D 侧池命中请求后触发 `Missing Core save block table` 断言，EngineCore 崩溃并拖垮整个 PD 服务
- [PR #27255](https://github.com/vllm-project/vllm-ascend/pull/27255) 已合并
  - 中文：[Feature][KV池]默认将Mooncake和Memcache传输QoS设置为4
  - 原文：[Feature][KV Pool] Default Mooncake and Memcache transfer QoS to 4
  - 说明：Give AscendStoreConnector workers a consistent transfer priority across Mooncake and Memcache when deployments leave QoS unspecified. Use the existing connector option first, then the backend environment, then priority 4. This preserves exp
- [Issue #27282](https://github.com/vllm-project/vllm-ascend/issues/27282) 进行中
  - 中文：[Bug]：AscendSharedExperts._select_mlp_path() 将 ModelSlim W4A8 共享专家线性层路由到 A8_INT_FUSED，绕过 AscendW4A8DynamicLinearMethod
  - 原文：[Bug]: AscendSharedExperts._select_mlp_path() routes ModelSlim W4A8 shared-expert linears to A8_INT_FUSED, bypassing AscendW4A8DynamicLinearMethod
- [Issue #27278](https://github.com/vllm-project/vllm-ascend/issues/27278) 进行中
  - 中文：[RFC] 支持 Extensible KV 缓存 on Ascend NPU
  - 原文：[RFC]: Support Extensible KV Cache on Ascend NPU
  - 说明：Motivation. In vLLM ( v0.34+ ), Extensible KV 缓存 replaces pre-warmup heuristic KV 缓存 sizing ( gpu 显存 utilization=0.90/0.92 ) with post-warmup, measured sizing backed by low-level GPU Virtual 显存 Management (VMM): 1. During init
- [Issue #27274](https://github.com/vllm-project/vllm-ascend/issues/27274) 进行中
  - 中文：[Bug]：当 beta 为 0 时，批次不变的 Triton addmm 会将 NaN 和 Inf 从输入传播出去
  - 原文：[Bug]: Batch-invariant Triton addmm propagates NaN and Inf from input when beta is 0
- [Issue #27272](https://github.com/vllm-project/vllm-ascend/issues/27272) 进行中
  - 中文：[Bug]：批次不变的 Triton 矩阵乘法（matmul）会丢弃广播批次，而批次矩阵乘法（bmm）会跳过批次大小和空批次验证
  - 原文：[Bug]: Batch-invariant Triton matmul drops broadcast batches and bmm skips batch-size and empty-batch validation
- [Issue #27270](https://github.com/vllm-project/vllm-ascend/issues/27270) 进行中
  - 中文：[Bug]：当阈值 * u 溢出为零时，标准（非区块）熵验证接受目标概率为零的草稿代币
  - 原文：[Bug]: Standard (non-block) Entropy Verify accepts draft tokens with zero target probability when threshold * u underflows to zero
- [PR #27235](https://github.com/vllm-project/vllm-ascend/pull/27235) 已合并
  - 中文：[BugFix][v0.35.0rc][Engram] 当 DeepEP 无法找到本地域时，回退到 HostRegister UVA
  - 原文：[BugFix][v0.35.0rc][Engram] Fall back to HostRegister UVA when DeepEP cannot find a local domain
  - 说明：Backport 27223 to releases/v0.35.0rc . Some DeepEP builds abort during native domain discovery when the device reports no scale-up layer 1. This prevents eligible DeepSeek V4.1 MXFP8 Engram CPU 卸载 from starting. Check each physical dev
- [PR #23973](https://github.com/vllm-project/vllm-ascend/pull/23973) 已合并
  - 中文：[Feature][HiSparse][A5] 重叠打包的 C8 解码填充，带注意力机制和预取跟随者 KV
  - 原文：[Feature][HiSparse][A5] Overlap packed C8 decode refill with attention and prefetch follower KV
  - 说明：This PR uses the packed C8 operators from 23971 to 重叠 Host KV refill with 稀疏 注意力 on Ascend 950. Previously, the leader waited for a separate Gather to finish before starting 注意力. - Leader. The resolver produces physical
- [PR #26919](https://github.com/vllm-project/vllm-ascend/pull/26919) 已合并
  - 中文：[Performance][KV Pool] 避免在预填充块之间重复读取 Mooncake 前缀，并减少每个块的开销
  - 原文：[Performance][KV Pool] Avoid repeated Mooncake prefix reads across prefill chunks and reduce per-block overhead
  - 说明：On later 预填充 chunks, the session tracker can return earlier 前缀 hits even when there is no new load plan. This can reload hundreds of blocks into the same physical pages on every layer. - For Mooncake 预填充 producers with one full-
- [Issue #23201](https://github.com/vllm-project/vllm-ascend/issues/23201) 已关闭
  - 中文：[Bug] draft_model 投机解码在引擎初始化时崩溃：“function”对象没有“update_draft_model_metadata”属性
  - 原文：[Bug] draft_model speculative decoding crashes at engine init: 'function' object has no attribute 'update_draft_model_metadata'
- [PR #27239](https://github.com/vllm-project/vllm-ascend/pull/27239) 进行中
  - 中文：[Performance][汇编] 重新放置官能化 slice_scatter + copy_ buffer-mutation 尾声
  - 原文：[Performance][Compilation] Reinplace functionalized slice_scatter + copy_ buffer-mutation epilogues
  - 说明：[:num tokens] When a @支持 torch compile forward pass mutates a slice of a preallocated persistent buffer (such as self. mtp hidden buffer .copy (src) in MTP-启用 models), AOTAutograd functionalizes the write into a full-buffer aten.sli

#### 2026-12-19

- [PR #27213](https://github.com/vllm-project/vllm-ascend/pull/27213) 已合并
  - 中文：[BugFix][v0.35.0rc] 捆绑包A3 MegaMoe/SP、汇总PP缓存和专家池UT修复
  - 原文：[BugFix][v0.35.0rc] Bundle A3 MegaMoe/SP, pooled PP cache and expert-pool UT fixes
  - 说明：Bundle three related fixes against releases/v0.35.0rc : - Include 27175: 禁用 GEMM+ReduceScatter fusion while CANN MegaMoe is active. On A3 with 序列 parallelism, the operators compete for AI CPU 通信 resources and can fail
- [PR #27225](https://github.com/vllm-project/vllm-ascend/pull/27225) 已合并
  - 中文：[BugFix][Qwen4] 通过 QSA 缓存布局中的 spec.is_draft 识别 DFlash 草稿层 (0.34.0)
  - 原文：[BugFix][Qwen4] Identify DFlash draft layers via spec.is_draft in the QSA cache layout (0.34.0)
  - 说明：Fixes 26864 build qwen4 KV 缓存 layout identified DFlash draft sliding-window layers through group.is eagle group or group.manager 配置.manager cls . On vLLM 0.34.0 both are unavailable: get KV 缓存 groups() returns KVCacheGroupSpec , w
- [PR #27136](https://github.com/vllm-project/vllm-ascend/pull/27136) 已合并
  - 中文：[Performance][KV池] 批量月饼分层GET并预取第一层
  - 原文：[Performance][KV Pool] Batch Mooncake layerwise GETs and prefetch the first layer
  - 说明：Submit a configurable number of adjacent prefetched layers in one Mooncake key-major range GET. The receiver builds the destination addresses, sizes, and object offsets for each layer and publishes both completion events after processing
- [PR #26432](https://github.com/vllm-project/vllm-ascend/pull/26432) 已合并
  - 中文：[BugFix][KV 池] 通过跳过 AscendStore 中的空块来防止虚假前缀缓存命中
  - 原文：[BugFix][KV Pool] Prevent false prefix cache hits by skipping null blocks in AscendStore
  - 说明：Fixes 26431 In 26431, Mooncake reported one extra 896-token block on both full-prompt runs. Both runs generated 128 拷贝 of ! . The paired Memcache runs matched the cold references. How a null Mamba slot becomes a 前缀 hit 1. A logical
- [PR #26922](https://github.com/vllm-project/vllm-ascend/pull/26922) 已合并
  - 中文：[v0.34.0][Performance][KV池]避免在预填充区块中重复读取Mooncake前缀，并减少每个区块的开销
  - 原文：[v0.34.0][Performance][KV Pool] Avoid repeated Mooncake prefix reads across prefill chunks and reduce per-block overhead
  - 说明：Backport of 26919 to releases/v0.34.0 . The release tests use the corresponding fields directly on the request. On later 预填充 chunks, the session tracker can return earlier 前缀 hits even when there is no new load plan. This can reload
- [PR #25235](https://github.com/vllm-project/vllm-ascend/pull/25235) 已合并
  - 中文：[BugFix][SpecDecode] 在 build_fia_params 解码重播中绑定每层块表
  - 原文：[BugFix][SpecDecode] Bind per-layer block tables in build_fia_params decode replay
  - 说明：Fixes 25234 In Model Runner V2, AscendTargetDependentARSpeculator (the base class for autoregressive 投机 decoders such as Eagle, Multi-Token Prediction (MTP), and AscendGemma4Speculator ) builds 融合 Infer 注意力 (FIA) 更新 pa
- [PR #26967](https://github.com/vllm-project/vllm-ascend/pull/26967) 已合并
  - 中文：[releases/v0.34.0][Feature] 在 Ascend 950 上支持 FP32 和 BF16 Kimi KDA 验证记录和交错头对（来自 #26938）
  - 原文：[releases/v0.34.0][Feature] Support FP32 and BF16 Kimi KDA Verify records and interleave head pairs on Ascend 950 (from #26938)
  - 说明：Backport of 26938 to releases/v0.34.0 . Kimi ReplaySSM on Ascend 950 can now use TileLang Verify with BF16 or FP32 records and windows 2–8 . This covers the FP32 allocation in 26885. - Interleave head pairs across Cube cores to 改进 util
- [PR #26522](https://github.com/vllm-project/vllm-ascend/pull/26522) 已合并
  - 中文：[Performance][MiniMax-M3] 在 A5 上使用 AGMM V3 将 MXFP8 norm 和 QKV 投影融合
  - 原文：[Performance][MiniMax-M3] Fuse MXFP8 norm and QKV projection with AGMM V3 on A5
  - 说明：MiniMax-M3 on A5 can 融合 RMSNorm and dynamic MX 量化 for packed QKV and 索引器 projections. The input token layout determines whether the projection needs an AllGather. - Full-token inputs. 融合 on every eligible layer when sequen
- [PR #25885](https://github.com/vllm-project/vllm-ascend/pull/25885) 已合并
  - 中文：[Feature] 支持 batch-invariant mean on Ascend NPU
  - 原文：[Feature] Support batch-invariant mean on Ascend NPU
  - 说明：Register mean batch invariant for aten::mean.dim on NPU when batch-invariant mode is 启用 and Triton is available. Previously, torch.mean(x, dim=...) bypassed the Ascend helper, so changes to that helper alone would not reach inference.
- [PR #22162](https://github.com/vllm-project/vllm-ascend/pull/22162) 已合并
  - 中文：[BugFix] 修复了使用 cpu_offload 时 Engram 权重更新被忽略的问题
  - 原文：[BugFix] Fix Engram weight updates being ignored with cpu_offload
  - 说明：Engram 权重 were not 更新 in RL: AscendParallelEngramEmbedding. 权重 loader() ignored loaded 权重 and re-read the rows from the shard bound at startup, so start 权重 更新 .. finish 权重 更新 installed nothing - the table k

#### 2026-12-18

- [PR #25654](https://github.com/vllm-project/vllm-ascend/pull/25654) 已合并
  - 中文：[Feature][可中断的 ACLGraph][3/N] 将 GLM-5.3-Flash 从 torch.compile 中迁移出来
  - 原文：[Feature][Breakable ACLGraph][3/N] Migrate GLM-5.3-Flash away from torch.compile
  - 说明：This PR addresses 21081 by removing redundant model-level compilation decorators and custom operators from GLM-5.3-Flash, simplifying the execution path with Breakable ACL Graph. With explicit norm-quant fusion introduced in 23155, GLM-5.3-
- [PR #26451](https://github.com/vllm-project/vllm-ascend/pull/26451) 已合并
  - 中文：[Performance][EPLB] 批量无预算限制的STAIR候选人投放
  - 原文：[Performance][EPLB] Batch unlimited-budget STAIR candidate placement
  - 说明：With default dynamic STAIR EPLB under HIXL ( rank transfer limit=-1, cross node transfer limit=-1 ) and redundant experts ( replica search beam size=64 ), StairEplbPolicy.plan layer() evaluates up to 64 replica-count candidates serially in
- [PR #26968](https://github.com/vllm-project/vllm-ascend/pull/26968) 已合并
  - 中文：[BugFix][ci-gate] Stamp the gate report with its commit and state each problem once
  - 说明：The gate edits one PR comment in place, and the report showed neither the commit it described nor when it was computed: a verdict left over from an older commit looked identical to a fresh one (PR 26893). This PR: 1. Stamps the report heade
- [PR #26571](https://github.com/vllm-project/vllm-ascend/pull/26571) 已合并
  - 中文：[Performance][注意] Fuse MiniMax M3 Indexer CP 候选包装和 TopK 合并
  - 原文：[Performance][Attention] Fuse MiniMax M3 Indexer CP candidate packing and TopK merge
  - 说明：This PR optimizes MiniMax-M3.1-Flash 索引器 CP 解码 by fusing candidate processing before and after AllGather, reducing the number of compute 内核 from 7 to 2 . - 2.80% higher 吞吐 and 2.94% lower TPOT on 8 × Ascend 950DT. - 36.
- [PR #26966](https://github.com/vllm-project/vllm-ascend/pull/26966) 已合并
  - 中文：[Performance][v0.35.0][MRV2] 在 KV 消费者上保持锁步 DSpark MoE 草稿，无需每步 DP 全局规约
  - 原文：[Performance][v0.35.0][MRV2] Keep lockstep DSpark MoE drafting without per-step DP all-reduce on KV consumers
  - 说明：PR 25736 disabled skip dp coordination() whenever a MoE drafter runs with EP+DP so active and idle ranks can vote on skip drafts . On pure-解码 KV consumers with recompute 调度器 启用=True and MC2/融合 MC2, that reintroduces a per-s
- [PR #27012](https://github.com/vllm-project/vllm-ascend/pull/27012) 已合并
  - 中文：[BugFix][Test] test_glm_cache_views 中的 Stub flash_attn_npu_3
  - 原文：[BugFix][Test] Stub flash_attn_npu_3 in test_glm_cache_views
  - 说明：Fixes an xdist worker-order-dependent ModuleNotFoundError: No module named 'flash attn npu 3' in tests/ut/注意力/test glm 缓存 views.py::test sfa 索引器 dsa backends accept explicit hnd layout (introduced in 25388). vllm ascend/attenti
- [PR #21494](https://github.com/vllm-project/vllm-ascend/pull/21494) 已合并
  - 中文：[BugFix][注意] 将 SFA Q 投影保持在 65536 个打包 token 的批次不变性
  - 原文：[BugFix][Attention] Keep SFA Q projection batch-invariant at 65536 packed tokens
  - 说明：At 65,536 packed tokens, native SFA 切换 from npu transpose batchmatmul to torch.bmm . With batch invariance (BI) 启用, the latter dispatches to Triton. The rounding difference can change the first sampled token. Bypass the cutoff on
- [PR #19306](https://github.com/vllm-project/vllm-ascend/pull/19306) 已合并
  - 中文：[BugFix][SpecDecode] 重用 vLLM 请求状态和自定义推测器初始化
  - 原文：[BugFix][SpecDecode] Reuse vLLM request state and custom speculator initialization
  - 说明：本 PR 处理 10661（父任务 9079）中 Model Runner V2 的请求状态和投机解码器初始化。 vLLM 已按解码器配置创建请求状态。Ascend 原先为了读取 CPU 计数重新创建这份状态，丢失了自定义解码器指定的稠密历史配置，也把多模块 MTP 的预读缓冲区缩减到一行。分块预填充时，第二个 MTP 模块可能因此收到错误的 token。 - 保留 vLLM 创建的请求状态，直接在 PCP 使用的 num computed tokens np 上更新计数。保
- [PR #26399](https://github.com/vllm-project/vllm-ascend/pull/26399) 已合并
  - 中文：[Refactor][PR #61452 1A] 删除无用的 kv_cache_compat 代码并迁移 core/model 叶节点读取器
  - 原文：[Refactor][PR #61452 1A] Prune dead kv_cache_compat code and migrate core/model leaf readers
  - 说明：[1B][1C] Part of 26398 (Stage A — PR 1A, 拆分 into 3 independent PRs alongside 26787 and 26788 for smaller, faster reviews; reference Draft PoC: 26394). Prunes dead pre- 61452 KV 缓存 compat code and migrates zero-coupling core/model lea
- [PR #24105](https://github.com/vllm-project/vllm-ascend/pull/24105) 已合并
  - 中文：[Performance] 将分类抽样融合到一个 Triton 内核中
  - 原文：[Performance] Fuse categorical sampling into a single Triton kernel
  - 说明：The categorical sampling operator currently launches two Triton 内核 ( categorical prepare mass 内核 + categorical sample 内核 ) and allocates six intermediate workspace tensors per call. In 解码, this runs every step on the critic
- [PR #26886](https://github.com/vllm-project/vllm-ascend/pull/26886) 已合并
  - 中文：[BugFix][v0.34.0][Kimi] 为 ReplaySSM 保留 FP32 KDA 验证记录
  - 原文：[BugFix][v0.34.0][Kimi] Preserve FP32 KDA verify records for ReplaySSM
  - 说明：Kimi KDA computes decay and normalized keys in FP32 during 投机 verification. The default BF16 record buffers round these factors before ReplaySSM reconstructs the accepted state. For example, a decay of 0.999 rounds to 1.0, so repla
- [PR #26885](https://github.com/vllm-project/vllm-ascend/pull/26885) 已合并
  - 中文：[BugFix][Kimi] 为 ReplaySSM 保留 FP32 KDA 验证记录
  - 原文：[BugFix][Kimi] Preserve FP32 KDA verify records for ReplaySSM
  - 说明：Kimi KDA computes decay and normalized keys in FP32 during 投机 verification. The default BF16 record buffers round these factors before ReplaySSM reconstructs the accepted state. For example, a decay of 0.999 rounds to 1.0, so repla
- [PR #25138](https://github.com/vllm-project/vllm-ascend/pull/25138) 已合并
  - 中文：[Performance] 禁用HIXL中继缓冲区池以进行EPLB传输
  - 原文：[Performance] Disable HIXL relay buffer pool for EPLB transfer
  - 说明：Two related changes to the HIXL EPLB transfer path: 1. 禁用 the HIXL relay buffer pool ( BufferPool=0:0 ) by passing an init option at Hixl.初始化() . The relay pool (default 4:8 , i.e. 4 x 8 MB buffers) exists for small-block relaye
- [PR #26227](https://github.com/vllm-project/vllm-ascend/pull/26227) 已合并
  - 中文：[Feature][月饼] 支持分层 GQA 推送的 PCP-axis DCP
  - 原文：[Feature][Mooncake] Support PCP-axis DCP for layerwise GQA Push
  - 说明：With TP1/PCP2/DCP2 on 预填充 and TP2/DCP1 on 解码, Mooncake layerwise Push rejects the transfer before mapping blocks: ValueError: Push DCP does not 支持 缓存 spec FullAttentionSpec . Each sender owns only part of the 序列. Selec
- [PR #26776](https://github.com/vllm-project/vllm-ascend/pull/26776) 已合并
  - 中文：[Refactor][注意] 将 write_paged_cache 分派从 DeviceOperator 移至 SFA 后端
  - 原文：[Refactor][Attention] Move write_paged_cache dispatch from DeviceOperator to SFA backend
  - 说明：Follow-up cleanup for 25667: - Removes DeviceOperator.write paged 缓存 from vllm ascend/device/device op.py , which had no A2/A3/A5 hardware-specific dispatch and introduced a reverse dependency from vllm ascend/device/ onto vllm ascend/at
- [Issue #26940](https://github.com/vllm-project/vllm-ascend/issues/26940) 进行中
  - 中文：[Bug]：步骤 5 DSA/FIA/FA/FA3 注意力输出中的填充查询尾行仍未初始化（FlashComm1/SP 下的 NaN/垃圾数据）
  - 原文：[Bug]: Padded query tail rows in Step5 DSA / FIA / FA / FA3 attention outputs remain uninitialized (NaN/garbage under FlashComm1/SP)
- [PR #26774](https://github.com/vllm-project/vllm-ascend/pull/26774) 已合并
  - 中文：[Refactor] 删除未使用的 GLM-5.3-Flash Triton KPool 路径
  - 原文：[Refactor] Remove the unused GLM-5.3-Flash Triton KPool path
  - 说明：GLM-5.3-Flash switched to CANN KeyPool and PoolKeyIndexer in 16730. 移除 the unused Triton tail 压缩器 and Lightning 索引器, their model wrapper, and their dedicated tests and docs. Keep the Triton adapters that prepare inputs, write
- [PR #26908](https://github.com/vllm-project/vllm-ascend/pull/26908) 已合并
  - 中文：[BugFix][CI] 在 GitHub 无法解决线程时保留 AI 审核结果
  - 原文：[BugFix][CI] Keep AI Review results when GitHub cannot resolve a thread
  - 说明：Implements option A from 26899. Since 26730, GitHub can reject resolveReviewThread with Resource not accessible by integration . This aborts a completed review before its summary is saved. A waiver can also leave a reply on the PR without r
- [PR #26702](https://github.com/vllm-project/vllm-ascend/pull/26702) 已合并
  - 中文：[BugFix][Qwen4] 正确的 QSA INT8 键和查询近似半步的舍入
  - 原文：[BugFix][Qwen4] Correct QSA INT8 key and query rounding near half steps
  - 说明：On Ascend A3, dividing a BF16 key or query by its FP32 scale can produce 63.499996 instead of 63.5, or vice versa. Rounding that quotient changes the INT8 code by one. The difference is already present before the 缓存 is read. Reuse a row
- [Issue #26910](https://github.com/vllm-project/vllm-ascend/issues/26910) 进行中
  - 中文：[Bug]：MooncakeConnectorV1 可以省略为多模块 MTP 保留的滑动窗口 KV 块
  - 原文：[Bug]: MooncakeConnectorV1 can omit sliding-window KV blocks retained for multi-module MTP
  - 说明：MooncakeConnectorV1 clips prompt block IDs using the raw sliding window in MooncakeConnectorScheduler. The 缓存 manager can retain additional history for multi-module MTP. A missing page could leave the decoder with stale KV on a later pre

#### 2026-12-17

- [PR #26837](https://github.com/vllm-project/vllm-ascend/pull/26837) 已合并
  - 中文：[BugFix][v0.35.0rc] 恢复 MemCache and MemFabric hybrid to 1.3.1
  - 原文：[BugFix][v0.35.0rc] Restore MemCache and MemFabric hybrid to 1.3.1
  - 说明：Roll back memcache-hybrid and its companion memfabric-hybrid on releases/v0.35.0rc from 1.5.0.dev20261213 to 1.3.1 , as requested for this release branch. Apply identical exact pins to 运行时 requirements and isolated build requirements. T
- [PR #26525](https://github.com/vllm-project/vllm-ascend/pull/26525) 已合并
  - 中文：[BugFix][Model] Size the GLM-5.3-Flash image 缓存 by token limit
  - 原文：[BugFix][Model] Size the GLM-5.3-Flash image cache by token limit
  - 说明：Fixes 26523 The image processor resizes by max image tokens and ignores max pixels. Using the latter to size the encoder 缓存 can reject valid images. Profile with the image token limit from the flat or nested processor options, falling ba
- [PR #25004](https://github.com/vllm-project/vllm-ascend/pull/25004) 已合并
  - 中文：[Refactor][MRV2][PCP][Attention] Select 运行时 PCP layout from forward context
  - 原文：[Refactor][MRV2][PCP][Attention] Select runtime PCP layout from forward context
  - 说明：Fixes 25473 Part of 24321. Follow-up to 19800 and companion to vLLM 65643. A worker can belong to a 预填充 上下文并行 (PCP) group while a draft runs the same queries on every rank. Previously, DFlash and DSpark represented replicated
- [PR #26201](https://github.com/vllm-project/vllm-ascend/pull/26201) 已合并
  - 中文：[Feature][Breakable ACLGraph][1/N] Override upstream Breakable Graph allowlist
  - 说明：Following RFC 21115, we will 启用 breakable graph by default for all models and, as shown in PR 25342, deprecate torch.compile . In this PR, we introduce a temporary Ascend allowlist that overrides the upstream default allowlist. It start
- [PR #22791](https://github.com/vllm-project/vllm-ascend/pull/22791) 已合并
  - 中文：[BugFix] Resolve hybrid KV replay boundaries in a single lookup
  - 说明：In the reported Mooncake deployment, DP0 stores a longer 前缀 and DP1 requests an exact shorter 前缀. AscendStore could find a valid remote hit and then shorten its length to leave room for recomputation. 注意力 KV pages can exist th
- [PR #26622](https://github.com/vllm-project/vllm-ascend/pull/26622) 已合并
  - 中文：[BugFix][v0.34.0][MRV2] 修复 eager MTP dummy DP sync after 预填充 drains
  - 原文：[BugFix][v0.34.0][MRV2] Fix eager MTP dummy DP sync after prefill drains
  - 说明：Backport 24207 (69ab8e4b260a9108576709916cd289d862caeddb, by zmc1997) to releases/v0.34.0 . The earlier backport 24741 has a 合并 conflict in the imports of tests/ut/worker/v2/test speculator.py . This version keeps both sets of imports an
- [Issue #26648](https://github.com/vllm-project/vllm-ascend/issues/26648) 已关闭
  - 中文：[RFC] Validate GQA device-side tiling and 移除 CPU length synchronization in MRV2 投机解码
  - 原文：[RFC]: Validate GQA device-side tiling and remove CPU length synchronization in MRV2 speculative decoding
  - 说明：Merged into RFC 24284 — GQA implementation plan. Please track validation results and follow-ups there. The original proposal is preserved below. Motivation. 移除 the 每步 CPU wait for rejection-corrected lengths in MRV2 投机 de
- [Issue #26646](https://github.com/vllm-project/vllm-ascend/issues/26646) 进行中
  - 中文：Follow-up #26137
  - 说明：When several Host Source layers share a request's page mapping, this loop repeats the NumPy work in contiguous page ranges for each layer. Could we reuse the runs within the transfer bucket for identical mappings, as the regular Pull path d
- [Issue #26639](https://github.com/vllm-project/vllm-ascend/issues/26639) 进行中
  - 中文：[RFC] Deprecate and Sunset 共享专家 Mix Placement (mix_placement)
  - 原文：[RFC]: Deprecate and Sunset Shared Expert Mix Placement (mix_placement)
  - 说明：Motivation. 共享专家 mix placement ( additional 配置.mix placement , default false ) was introduced in 7188 (with Swift Balancer policy 支持 in 8035) to unify 共享 and routed experts into a single logical expert pool under the l
- [PR #26412](https://github.com/vllm-project/vllm-ascend/pull/26412) 已合并
  - 中文：[BugFix][KV Pool] Report both block counts in the PreemptOffload alignment warning
  - 说明：When the worker estimated 6 CPU blocks and the 调度器 requested 3, the alignment warning printed 3 twice. This made it impossible to tell how far the estimates differed. Log the worker's estimate before applying the 调度器's count. In
- [PR #26524](https://github.com/vllm-project/vllm-ascend/pull/26524) 已合并
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 修复 JSON braces and context-length units, 补充文档 section 5.3 parameters in Qwen tutorials (from #26516)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Fix JSON braces and context-length units, document section 5.3 parameters in Qwen tutorials (from #26516)
  - 说明：Cherry-pick of 26516 onto releases/v0.34.0 . Three documentation fixes for the Qwen hybrid-注意力 tutorials: 1. 修复 invalid JSON in the 优化 table ( Qwen3.8-27B.md ): the "优化 启用 by Default" table showed --compila
- [PR #25926](https://github.com/vllm-project/vllm-ascend/pull/25926) 已合并
  - 中文：[Performance][Model] 减少 MiniMax M3 projection and DSpark 通信
  - 原文：[Performance][Model] Reduce MiniMax M3 projection and DSpark communication
  - 说明：MiniMax M3 can combine projection and 通信 when the input layout and loaded 权重 permit it. The MiniMax M3.1 Flash draft also holds a large auxiliary projection 权重 on each TP rank. - Use AllGatherMatmul for eligible BF16 QKV
- [Issue #26616](https://github.com/vllm-project/vllm-ascend/issues/26616) 进行中
  - 中文：[RFC] Phased 支持 for Ascend 960 (A6) on vLLM Ascend
  - 原文：[RFC]: Phased Support for Ascend 960 (A6) on vLLM Ascend
  - 说明：Motivation Ascend 960 (A6 / ascend960dt , ascend960pr ) is the next-generation Ascend NPU architecture. While it shares core silicon and numeric capabilities (FP8 / MXFP / HiFloat4) with Ascend 950 (A5), its software stack, compiler toolcha
- [PR #25465](https://github.com/vllm-project/vllm-ascend/pull/25465) 已合并
  - 中文：[Refactor][Config] 移除 redundant NPU operator timeout field
  - 原文：[Refactor][Config] Remove redundant NPU operator timeout field
  - 说明：移除 the unused operator timeout ms field from AscendConfig . The field duplicated npu op timeout seconds and has no remaining code references. Keep npu op timeout seconds as the canonical fault-tolerance timeout setting and validate it d
- [PR #23384](https://github.com/vllm-project/vllm-ascend/pull/23384) 已合并
  - 中文：[Feature][Model] 支持 GLM-5.3-Flash SFA DCP with chunked 预填充 and 前缀缓存
  - 原文：[Feature][Model] Support GLM-5.3-Flash SFA DCP with chunked prefill and prefix caching
  - 说明：启用 sharded SFA 注意力 and KPool 索引器 history for standalone GLM-5.3-Flash. This includes chunked 预填充 and local HBM 前缀缓存 . It continues 20188 by @Zhaocen and incorporates the 检查点 changes previously reviewed in
- [PR #25730](https://github.com/vllm-project/vllm-ascend/pull/25730) 已合并
  - 中文：[Performance][Model] 新增 HY4 optimized execution over 共享 target
  - 原文：[Performance][Model] Add HY4 optimized execution over shared target
  - 说明：优化 HY4 execution over the merged 共享 target and DFly 支持 ( 25711/ 25715). This branch retains the model-owned iHC/MegaMHC, projection/MoE 重叠, vocabulary projection and specialized-input adapters, and adds persistent 解码
- [PR #26444](https://github.com/vllm-project/vllm-ascend/pull/26444) 已合并
  - 中文：[Performance][v0.34.0][Kimi] Use chunk64 V2 for KDA 预填充 across Ascend generations
  - 原文：[Performance][v0.34.0][Kimi] Use chunk64 V2 for KDA prefill across Ascend generations
  - 说明：Use the same 64-token FLA V2 path on all supported Ascend generations. This isolates the effect of in-内核 Q/K normalization and beta sigmoid while keeping the existing chunk length and 元数据. Unlike 24432 on main, this release change
- [PR #25393](https://github.com/vllm-project/vllm-ascend/pull/25393) 已合并
  - 中文：[Performance][v0.34.0][Backport] 重叠 KDA beta projection with QKV 量化 and QKV/beta AllToAll with G projection
  - 原文：[Performance][v0.34.0][Backport] Overlap KDA beta projection with QKV quantization and QKV/beta AllToAll with G projection
  - 说明：Backport the Kimi KDA local-TP schedule and Mooncake test 修复 from 24658 to releases/v0.34.0 in two commits. - Run beta projection on the auxiliary stream while the main stream quantizes the gathered QKV input. Wait for beta before the QKV
- [PR #26584](https://github.com/vllm-project/vllm-ascend/pull/26584) 已合并
  - 中文：[Performance][v0.34.0] Backport pipeline admission and backlog-based 预填充 sizing
  - 原文：[Performance][v0.34.0] Backport pipeline admission and backlog-based prefill sizing
  - 说明：Backport vllm-project/vllm 68614 to the standard V1 调度器 on the release branch pinned to vLLM v0.34.0. In a pipeline with short outputs, idle steps can fill available slots. A prompt arriving while the engine waits for the oldest batch

#### 2026-12-16

- [PR #26588](https://github.com/vllm-project/vllm-ascend/pull/26588) 已合并
  - 中文：[BugFix][MRV2] Drop the idle MTP uniform DP hint when graphs are disabled
  - 说明：An idle DP rank can fail on the first request with AssertionError: reusing a DP sync taken over a different batch in dispatch cg and sync dp . With MTP2, the target schedules one three-token dummy query. TP2 alignment pads the input to four
- [PR #26591](https://github.com/vllm-project/vllm-ascend/pull/26591) 已合并
  - 中文：[BugFix][v0.34.0][HiSparse] 支持 tuple and flat block IDs during warmup and 解码
  - 原文：[BugFix][v0.34.0][HiSparse] Support tuple and flat block IDs during warmup and decode
  - 说明：All 14 test recycled groups cases failed on A3 and A5 with TypeError: launch expects 16 arguments, got 47 . The worker calls the same prewarm path during HiSparse initialization. The worker compiles a tuple of 32 block IDs. The launcher in
- [PR #26510](https://github.com/vllm-project/vllm-ascend/pull/26510) 已合并
  - 中文：[Cherry-pick][releases/v0.34.0][Doc] 启用 FlashComm1 in the MiniMax-M3 950DT pooled 解码 example (from #26508)
  - 原文：[Cherry-pick][releases/v0.34.0][Doc] Enable FlashComm1 in the MiniMax-M3 950DT pooled Decode example (from #26508)
  - 说明：Cherry-pick of PR 26508 onto releases/v0.34.0 . Original PR: 26508 Original author: @yingyingzizi --- Section 5.3.2.3 instructs readers to keep the 服务 flags from Section 5.3.1 when switching to the KV 缓存 pool. The 950DT 解码 templ
- [PR #22892](https://github.com/vllm-project/vllm-ascend/pull/22892) 已合并
  - 中文：[Feature][SpecDecode] 支持 prefill_context_kv_only for DFlash-family P/D 预填充
  - 原文：[Feature][SpecDecode] Support prefill_context_kv_only for DFlash-family P/D prefill
  - 说明：In disaggregated P/D 投机解码 (DFlash / DSpark), 预填充 workers only compute Context KV once and transfer it to 解码 workers, while draft-and-verify 解码 runs on 解码. Without 预填充 context kv only , 预填充 still loa
- [PR #24658](https://github.com/vllm-project/vllm-ascend/pull/24658) 已合并
  - 中文：[Performance][KDA] 重叠 beta projection with QKV 量化 and QKV/beta AllToAll with G projection
  - 原文：[Performance][KDA] Overlap beta projection with QKV quantization and QKV/beta AllToAll with G projection
  - 说明：Kimi KDA local projection TP can run the beta projection while the main stream prepares quantized QKV inputs. Once QKV and beta are packed, the output gate projection can run independently of the exchange on non-AIV configurations. - Run th
- [PR #22755](https://github.com/vllm-project/vllm-ascend/pull/22755) 已合并
  - 中文：[Feature][Model] Use A8C4 GBSA with internal FP8 fallback for MiniMax-M3.1
  - 说明：Integrate MiniMax-M3.1 稀疏 注意力 with CANN GBSA mode 8 using compact FP4 K/V and group-16 BF16 scales. Compatible A5 profiles select the path internally, with native FP8 修复 at global layers 0–3 and 56–59. The other 52 layers use D
- [PR #26283](https://github.com/vllm-project/vllm-ascend/pull/26283) 已合并
  - 中文：[BugFix][SpecDecode] Allow Entropy Verify to work with Block Verification
  - 说明：Model Runner V2 (MRV2) raises a ValueError when users 启用 Entropy Verify with Block Verification. MRV1 allowed users to combine these features. This PR enables the combination in the 共享 MRV2 rejection sampler. For each candidate pref
- [PR #26397](https://github.com/vllm-project/vllm-ascend/pull/26397) 已合并
  - 中文：[BugFix] Upgrade triton-ascend to 3.6.0+dev20261215 and 支持 NumPy 2.3.5 typing
  - 原文：[BugFix] Upgrade triton-ascend to 3.6.0+dev20261215 and support NumPy 2.3.5 typing
  - 说明：This brings the Triton Ascend and NumPy compatibility work from 26381 to main . The 3.6.0.post2 wheel pinned NumPy to 1.26.4. The new wheel leaves NumPy unpinned, so a clean lint environment can resolve NumPy 2.3.5. That exposed type errors
- [PR #25924](https://github.com/vllm-project/vllm-ascend/pull/25924) 已合并
  - 中文：[Performance][KV Cache] Reuse local BF16 pages for MiniMax M3 DSpark 解码
  - 原文：[Performance][KV Cache] Reuse local BF16 pages for MiniMax M3 DSpark decode
  - 说明：The MiniMax M3 DSpark sliding-window layers and matching BF16 target layers use separate block IDs. Allocating a second physical buffer for the draft reduces the available block budget. - Share compatible BF16 backing tensors while keeping
- [PR #26172](https://github.com/vllm-project/vllm-ascend/pull/26172) 已合并
  - 中文：[Performance] Eliminate redundant in-place copy and masked fill after embedding
  - 说明：This PR optimizes the masking operation after the embedding lookup in AscendVocabParallelEmbedding . Profiling MiniMax-M3.1-Flash with TP4 × DP4 in a disaggregated 解码 deployment revealed that AOT compilation functionalizes masked fill i
- [PR #26311](https://github.com/vllm-project/vllm-ascend/pull/26311) 已合并
  - 中文：[Performance][HY4 Flash] Integrate sink-aware A5 CANN QSFA
  - 说明：Summary Integrate the Ascend 950 contiguous BSND FP8 KV QSFA path into HY4 Flash on main after 25711. - Import Yuan Bin's original QSFA commit as a separate commit, retaining its author and sign-off. - Route supported HY4 C8 注意力 calls
- [PR #26381](https://github.com/vllm-project/vllm-ascend/pull/26381) 已合并
  - 中文：[BugFix][v0.34.0] Upgrade triton-ascend to 3.6.0+dev20261215 and 修复 NumPy 2.3.5 typing
  - 原文：[BugFix][v0.34.0] Upgrade triton-ascend to 3.6.0+dev20261215 and fix NumPy 2.3.5 typing
  - 说明：This restores the Triton Ascend upgrade from 25849 after its rollback in 26374. The previous wheel 必填 NumPy 1.26.4. The new wheel leaves NumPy unpinned, so a fresh lint image can retain NumPy 2.3.5 even when an incremental install kee
- [PR #26287](https://github.com/vllm-project/vllm-ascend/pull/26287) 已合并
  - 中文：[BugFix][Cherry-pick][v0.34.0][SpecDecode] Allow Entropy Verify to work with Block Verification (from #26283)
  - 说明：Cherry-pick of 26283 ( 4661a8110 ) onto releases/v0.34.0 . The source PR is still open. MRV2 raises a ValueError when Entropy Verify and Block Verification are 启用 together. This change applies the entropy threshold at the last position
- [PR #26242](https://github.com/vllm-project/vllm-ascend/pull/26242) 已合并
  - 中文：[BugFix][Model] Preserve timestamp-based GLM prompts for precomputed video inputs
  - 说明：Fixes 26238. GLM-5.3-Flash replaces the inherited video prompt callback so it can apply request-local sampling options to raw frames. Applying the same callback to a dictionary of precomputed features unpacks the field names as if they were
- [PR #26234](https://github.com/vllm-project/vllm-ascend/pull/26234) 已合并
  - 中文：[BugFix][Model] 遵循 per-request patch_expand_factor for GLM videos
  - 原文：[BugFix][Model] Honor per-request patch_expand_factor for GLM videos
  - 说明：Fixes 26231. The GLM-5.3-Flash video processor overwrote every request's patch expand factor with the processor default. For a 28 × 28 video with a patch size of 14 and 合并 size of 2, requesting a factor of 2 still produced a 2 × 2 patch
- [PR #26228](https://github.com/vllm-project/vllm-ascend/pull/26228) 已合并
  - 中文：[BugFix][Model] Skip non-local GLM FP8 索引器 权重 during pipeline 加载
  - 原文：[BugFix][Model] Skip non-local GLM FP8 indexer weights during pipeline loading
  - 说明：Fixes 26226. When a GLM-5.3-Flash pipeline stage receives an FP8 索引器 权重 and its inverse scale for another stage, the loader tries to write the dequantized 权重 into a missing wk 权重 proj . The lookup fails with a KeyError befo
- [PR #25715](https://github.com/vllm-project/vllm-ascend/pull/25715) 已合并
  - 中文：[Feature][SpecDecode] 拆分 HY4 Flash DFly 运行时 for Ascend
  - 原文：[Feature][SpecDecode] Split HY4 Flash DFly runtime for Ascend
  - 说明：Proposal context follow-up Latest source: 62ea9fe4f45b08c1dcf8c77cc93305098cdbd948 , based on 77403e31 . propose() now composes proposal context() with the existing target-元数据 context. The helper restores the real local request count a
- [PR #26303](https://github.com/vllm-project/vllm-ascend/pull/26303) 已合并
  - 中文：[Performance][v0.34.0][KV Pool] Stagger layerwise Memcache GVA reads across PCP ranks
  - 说明：Backport of 26027 to releases/v0.34.0 . When 预填充 context parallelism (PCP) ranks read the same cached 前缀, starting at the same block can cause 显存 contention. For a batch of N blocks, rank r now starts at floor(N r / pcp size) an
- [PR #26027](https://github.com/vllm-project/vllm-ascend/pull/26027) 已合并
  - 中文：[Performance][KV Pool] Stagger layerwise Memcache GVA reads across PCP ranks
  - 说明：When 预填充 context parallelism (PCP) ranks read a 共享 前缀, they can all start at the same block and contend for the same 显存 region. This change gives each rank a different starting block. For a batch of N blocks, rank r starts a
- [PR #23742](https://github.com/vllm-project/vllm-ascend/pull/23742) 已合并
  - 中文：[BugFix][KV Pool] Do not emit a save job from the async-load 元数据 path
  - 原文：[BugFix][KV Pool] Do not emit a save job from the async-load metadata path
  - 说明：Fixes 26175. process async load request() builds 元数据 for requests that are not scheduled in the current step because their async KV load is still in flight. Unlike process new request() , process preempted cached request() , and proces

#### 2026-12-15

- [PR #26297](https://github.com/vllm-project/vllm-ascend/pull/26297) 已合并
  - 中文：[BugFix][SpecDecode][v0.34.0] 修复 A3 MLA returns and 优化 Kimi DFlash2 解码
  - 原文：[BugFix][SpecDecode][v0.34.0] Fix A3 MLA returns and optimize Kimi DFlash2 decode
  - 说明：This PR fixes A3 MLA history 注意力 and reduces Kimi DFlash2 解码 work on releases/v0.34.0 . A3 MLA return values ( 25618). With return softmax lse=True , flash-attn-npu 0.6.0.post2 returns (out, lse) . The adapter expected four values
- [PR #26090](https://github.com/vllm-project/vllm-ascend/pull/26090) 已合并
  - 中文：[Performance][FlashMLA] Reuse request offsets across 预填充 index tiles
  - 原文：[Performance][FlashMLA] Reuse request offsets across prefill index tiles
  - 说明：FlashMLA 预填充 in 25405 looks up the owning request and its KV buffer offsets once per column tile. A row with 128 sliding-window (SWA) and 512 compressed indices requires three or five lookups, depending on tile width. The whole-row path
- [PR #24843](https://github.com/vllm-project/vllm-ascend/pull/24843) 已合并
  - 中文：[Feature] 支持 adaptive verification for GLM-5.3-Flash
  - 原文：[Feature] Support adaptive verification for GLM-5.3-Flash
  - 说明：This PR enables adaptive verification for GLM-5.3-Flash on Ascend with MTP, DFlash2 and DSpark. The number of tokens to verify can vary across requests and between 解码 steps. For example, a request that accepted five tokens in the previo
- [PR #25839](https://github.com/vllm-project/vllm-ascend/pull/25839) 已合并
  - 中文：[Performance][SpecDecode] Skip CPU length sync for DFlash2 on A3 and A5
  - 说明：Qwen4Exp with DFlash2 on A3 and A5 copied the computed-token count from the NPU to the CPU and waited for that copy on every 解码 step. Both platforms can use the exact NPU 序列 lengths after draft rejection. This change extends the e
- [PR #25900](https://github.com/vllm-project/vllm-ascend/pull/25900) 已合并
  - 中文：[Performance][Kimi] 重叠 KDA QKV/beta AllToAll with the G projection on AIV
  - 原文：[Performance][Kimi] Overlap KDA QKV/beta AllToAll with the G projection on AIV
  - 说明：This is the main counterpart of 25899, which targets releases/v0.34.0 . It keeps the existing pack qkv beta helper and 融合 normalization paths on main . In Kimi KDA local TP, the G projection consumes its own input and can run while the p
- [PR #25749](https://github.com/vllm-project/vllm-ascend/pull/25749) 已合并
  - 中文：[BugFix] Sync int64 内核 offsets from upstream (reland #23344 内核)
  - 原文：[BugFix] Sync int64 kernel offsets from upstream (reland #23344 kernels)
  - 说明：Fixes 26819 Relands the int64 内核 offset fixes from 23344 (reverted in 25648 due to the separate MRV2 sampler warm-up interacting with eager FlashComm1 dummy padding and D-node MLAPO 权重 freeing; the sampler warm-up and eager dummy pa
- [PR #25899](https://github.com/vllm-project/vllm-ascend/pull/25899) 已合并
  - 中文：[Performance][v0.34.0][Kimi] 重叠 KDA QKV/beta AllToAll with the G projection on AIV
  - 原文：[Performance][v0.34.0][Kimi] Overlap KDA QKV/beta AllToAll with the G projection on AIV
  - 说明：In Kimi KDA local TP, the G projection consumes its own input and can run while the packed QKV/beta buffer is in flight. The current AIV path waits until the projection has finished to submit that exchange. For packed-convolution eligible l
- [PR #25711](https://github.com/vllm-project/vllm-ascend/pull/25711) 已合并
  - 中文：[Feature][Model] 新增 HY4 Flash text 服务 with PD and target ACLGraph
  - 原文：[Feature][Model] Add HY4 Flash text serving with PD and target ACLGraph
  - 说明：Current review follow-up: 5cd011219914b32a2a51bde040c4bcc85f914e6f , paired vLLM 9d86a6a39254f81fc16a0d45b6c1c4c6162f9d27 . Share the five target/draft 缓存/projection methods with 25715 in HY4MLACacheMixin . Numerical Torch/CANN helpers l
- [PR #25816](https://github.com/vllm-project/vllm-ascend/pull/25816) 已合并
  - 中文：[v0.34.0][BugFix][FT] Recover MC2 and decoder/DSpark graphs with A3 non-UCE bypass
  - 说明：Backport of 25815 to releases/v0.34.0 , retaining the graph-pool reset compatibility fallback. Repair MC2 and decoder/draft graph state during retry, including DSpark. A3 retries classified as non-UCE skip MC2 rebuilding and graph recapture
- [PR #26123](https://github.com/vllm-project/vllm-ascend/pull/26123) 已合并
  - 中文：[Performance][HiSparse][v0.34.0] 恢复 imported KV pages asynchronously for Mooncake Push and Pull
  - 原文：[Performance][HiSparse][v0.34.0] Restore imported KV pages asynchronously for Mooncake Push and Pull
  - 说明：Backport 26049 to releases/v0.34.0 . For HiSparse with MemFabric and Mooncake V2 Push or Pull, submit Host-to-Resident 拷贝 on a background thread and a separate NPU stream. The 调度器 defers the incoming request until its pending rest
- [PR #26049](https://github.com/vllm-project/vllm-ascend/pull/26049) 已合并
  - 中文：[Performance][HiSparse] 恢复 imported KV pages asynchronously for Mooncake Push and Pull
  - 原文：[Performance][HiSparse] Restore imported KV pages asynchronously for Mooncake Push and Pull
  - 说明：Restoring imported HiSparse KV pages on the 解码 execution path can stall unrelated requests when a long prompt arrives. For MemFabric PD with HiSparse and Mooncake V2 layerwise Push or Pull, this change submits restores on a background w
- [PR #25995](https://github.com/vllm-project/vllm-ascend/pull/25995) 已合并
  - 中文：[BugFix][v0.34.0][KV Cache] Preserve single-group MTP 前缀 hits on dedicated 预填充 producers
  - 原文：[BugFix][v0.34.0][KV Cache] Preserve single-group MTP prefix hits on dedicated prefill producers
  - 说明：A dedicated 预填充 producer with MTP and legacy block hashes can match 57 full 注意力 blocks in HBM and return only 56. Ascend already exempts this role in hybrid lookup. Single-group lookup delegates to Core's UnitaryKVCacheCoordinator
- [PR #26211](https://github.com/vllm-project/vllm-ascend/pull/26211) 已合并
  - 中文：[BugFix] Refactor capture_sizes to aggregate from _capture_descs.
  - 说明：修复 e2e bug: No. By e2e test. - vLLM main:
- [PR #26033](https://github.com/vllm-project/vllm-ascend/pull/26033) 已合并
  - 中文：[Performance] 对齐 Qwen4 BF16 QSA 缓存 slots to 128 bytes
  - 原文：[Performance] Align Qwen4 BF16 QSA cache slots to 128 bytes
  - 说明：Qwen4 Union GBSA reads BF16 K/V directly from the 共享 缓存. If the slot stride is not a multiple of 128 bytes, later slots can start at misaligned addresses even when the allocation base is aligned. This increases Union GBSA latency on
- [PR #25815](https://github.com/vllm-project/vllm-ascend/pull/25815) 已合并
  - 中文：[BugFix][FT] Recover MC2 and decoder/DSpark graphs with A3 non-UCE bypass
  - 说明：Repair MC2 and decoder/draft graph state during retry, including DSpark. A3 retries classified as non-UCE skip MC2 rebuilding and graph recapture. KV UCE retries on A3 and retries on other hardware retain recovery. The decision uses the sha
- [PR #26146](https://github.com/vllm-project/vllm-ascend/pull/26146) 已合并
  - 中文：[Feature][A5] Integrate prebuilt deep-gemm-pod wheel for Ascend 950
  - 说明：Following 25220, this PR integrates the prebuilt deep-gemm-pod wheel from the Huawei Cloud Ascend PyPI repo ( ASCEND INDEX URL ) into Ascend 950 (A5, aarch64 , CANN 9.3.0) image builds and A5 PR test workflows: 1. Pinned prebuilt wheel via
- [PR #26104](https://github.com/vllm-project/vllm-ascend/pull/26104) 已合并
  - 中文：[BugFix][Worker] Skip the V2 Triton warmup when LoRA is 启用
  - 原文：[BugFix][Worker] Skip the V2 Triton warmup when LoRA is enabled
  - 说明：Follow-up to 25279, which 新增 the V2 Triton warmup. On LoRA configs that warmup aborts engine startup; the v0.34.0 backport ( 25916) surfaced it. The upstream sampler warmup requests prompt logprobs=1 . Computing them runs a second comput
- [PR #26225](https://github.com/vllm-project/vllm-ascend/pull/26225) 已合并
  - 中文：[Feature][CI] Allow listed users to run `/presmoke --publish`
  - 说明：/presmoke --publish currently requires the maintain or admin repository role ( Check publish authorization in pr 夜间 command.yml ). Frequent release and integration contributors who only need to publish a presmoke build cannot use the c
- [PR #25804](https://github.com/vllm-project/vllm-ascend/pull/25804) 已合并
  - 中文：[Refactor][Worker] Inherit simple GPUWorker/WorkerBase methods and drop obsolete overrides (RFC #18920 Stage 1)
  - 说明：Part of 18920 (Stage 1 of incrementally converging NPUWorker onto inherited upstream GPUWorker / WorkerBase methods). This PR removes 8 declarations from NPUWorker ( vllm ascend/worker/worker.py ) that either duplicate upstream, diverged fr
- [PR #24850](https://github.com/vllm-project/vllm-ascend/pull/24850) 已合并
  - 中文：[Refactor][Platform] 移除 obsolete PP validation patch for 投机解码
  - 原文：[Refactor][Platform] Remove obsolete PP validation patch for speculative decoding
  - 说明：移除 patch pp mtp.py , its platform registration, its catalog entries and the tests for the wrapper. The wrapper copied the parallel 配置 and forced PP=1 only when a recognized local draft reached ModelConfig.verify with parallel

#### 2026-12-14

- [PR #25405](https://github.com/vllm-project/vllm-ascend/pull/25405) 已合并
  - 中文：[Performance][FlashMLA] 优化 预填充 KV indexing, Q 量化 and SWA writes
  - 原文：[Performance][FlashMLA] Optimize prefill KV indexing, Q quantization and SWA writes
  - 说明：Change Build FlashMLA 预填充 KV page descriptors from the device 块表 and 融合 index rebasing, validity masks, and output padding into a Triton 内核. Reuse page plans and contiguous int32 positions for matching inputs within a fo
- [PR #25103](https://github.com/vllm-project/vllm-ascend/pull/25103) 已合并
  - 中文：[Performance][Qwen4Exp] 优化 standalone GDN and PCP execution
  - 原文：[Performance][Qwen4Exp] Optimize standalone GDN and PCP execution
  - 说明：This PR reduces intermediate 拷贝, 内核 launches, and 通信 stages in Qwen4Exp standalone GDN and PCP. - Prepares dense QKV/B/A and clears the recurrent output buffer in one Triton launch while keeping Z as a view. The packed pa
- [PR #26124](https://github.com/vllm-project/vllm-ascend/pull/26124) 已合并
  - 中文：[Performance][Kimi][v0.34.0] 优化 A3 投机解码 and 修复 KV and verification state handling
  - 原文：[Performance][Kimi][v0.34.0] Optimize A3 speculative decoding and fix KV and verification state handling
  - 说明：Backport of 25957 to releases/v0.34.0 . During long-context Kimi 解码, moving a KV page could change greedy output, and a shorter verification step could read the wrong recurrent state. This PR consolidates the fixes and four optimizati
- [PR #24102](https://github.com/vllm-project/vllm-ascend/pull/24102) 已合并
  - 中文：[BugFix][KV Pool] Rotate DCP block-write ownership across replica groups to 恢复 PCP+DCP 前缀 hits
  - 原文：[BugFix][KV Pool] Rotate DCP block-write ownership across replica groups to restore PCP+DCP prefix hits
  - 说明：Fixes structurally zero KV-pool 前缀 hits when PCP 1 and DCP 1 are 启用 together (e.g. GLM-5.3 on TP2/PCP8/DCP8), replacing the previous replicated-write approach in this PR which proved racy on hardware. Root cause. With DCP, each ran
- [PR #25441](https://github.com/vllm-project/vllm-ascend/pull/25441) 已合并
  - 中文：[Feature][Qwen4Exp] 支持 A2/A3 INT8 C8 KV 缓存, Union 预填充, and P/D transfer
  - 原文：[Feature][Qwen4Exp] Support A2/A3 INT8 C8 KV cache, Union prefill, and P/D transfer
  - 说明：Follow-up to 24381 (based directly on main after 24381 merged at dd202b0c5 , with zero changes to vllm ascend/platform.py , vllm ascend/device/hardware profile.py , or mooncake/base worker.py ). This PR completes the Ascend A2/A3 ( 910B / 9
- [PR #25904](https://github.com/vllm-project/vllm-ascend/pull/25904) 已合并
  - 中文：[BugFix][Worker] Use one warmup token budget for all ranks
  - 说明：[0] The V2 Triton warmup ( 25279) sizes its synthetic batch from torch.npu.mem get info() , a rank-local reading. Free 显存 differs by a few tens of MB between ranks, which is enough to pick different max num tokens values (147 vs 151 out
- [PR #24757](https://github.com/vllm-project/vllm-ascend/pull/24757) 已合并
  - 中文：[BugFix][SpecDecode] Zero EAGLE draft redundant experts when EPLB is disabled
  - 说明：When the target model is MoE with EPLB 启用, eplb 配置.num redundant experts is 已解析 to a non-zero count (upstream compute eplb num redundant experts picks the minimum valid value). The EAGLE draft is dense, so AscendEagleSpeculato
- [PR #26140](https://github.com/vllm-project/vllm-ascend/pull/26140) 已合并
  - 中文：[BugFix][v0.34.0] Allow Kimi RecoverSSM with AscendStore and local 前缀缓存 disabled
  - 原文：[BugFix][v0.34.0] Allow Kimi RecoverSSM with AscendStore and local prefix caching disabled
  - 说明：Backports 24159 (57f7eb445f1497d0611b3537cdbd1c8b93c5f351) to releases/v0.34.0 . With the hybrid KV 缓存 manager 启用, AscendStore can select mamba 缓存 mode="对齐" to transfer recurrent state even when local 前缀缓存 is 禁用
- [PR #25932](https://github.com/vllm-project/vllm-ascend/pull/25932) 已合并
  - 中文：[Performance][v0.34.0][HiSparse] Backport batched recycled block invalidation for A3 and A5
  - 说明：Backport 25817 at 2e81cd99c to releases/v0.34.0 . This keeps the release worker interface and the existing fallback for unsupported tables, streams and capture. A3 previously ran separate searches per index group. A5 uploaded block IDs for
- [PR #25817](https://github.com/vllm-project/vllm-ascend/pull/25817) 已合并
  - 中文：[Performance][HiSparse] Share batched recycled block invalidation across A3 and A5
  - 说明：Batch HiSparse recycled Host block invalidation across index groups on A3 and A5. A3 previously ran Core searchsorted separately for each group. A5 uploaded an ID tensor and used binary search, which failed to compile on the tested A3 stack
- [PR #26039](https://github.com/vllm-project/vllm-ascend/pull/26039) 已合并
  - 中文：[BugFix][v0.34.0][Qwen4Exp] 避免 INT64 gather in 融合 QSA MRoPE position selection
  - 原文：[BugFix][v0.34.0][Qwen4Exp] Avoid INT64 gather in fused QSA MRoPE position selection
  - 说明：The A5 pre-smoke job for 25849 failed to compile the 融合 QSA path with Triton-Ascend 3.6.0.post3. The gather dtype table excludes INT64 source data. The QSA 索引器 uses INT64 for both current and cached MRoPE positions. Extract the tempo
- [PR #26047](https://github.com/vllm-project/vllm-ascend/pull/26047) 已合并
  - 中文：[BugFix][Qwen4Exp] 避免 INT64 gather in 融合 QSA MRoPE position selection
  - 原文：[BugFix][Qwen4Exp] Avoid INT64 gather in fused QSA MRoPE position selection
  - 说明：This is the main-branch counterpart of 26039. The A5 pre-smoke run on the release branch exposed an unsupported INT64 source operand in tl.gather with Triton-Ascend 3.6.0.post3. The same operation remains in main's compress qsa groups kerne
- [PR #24615](https://github.com/vllm-project/vllm-ascend/pull/24615) 已合并
  - 中文：[BugFix][FT] Validate MoE drafters before MC2 scale-down recovery
  - 说明：Validate MoE drafters before MC2 scale-down starts recovery. The target and drafter share an EP group and the same elastic info tensor, so their physical expert counts (logical plus redundant experts) must match. Reject mismatched counts an
- [PR #26101](https://github.com/vllm-project/vllm-ascend/pull/26101) 已合并
  - 中文：[Doc][v0.34.0] Modify the Step-5-Preview 补充文档 according to the suggestions of RP4 Agent
  - 原文： [Doc][v0.34.0] Modify the Step-5-Preview document according to the suggestions of RP4 Agent
  - 说明：更新 docs/source/tutorials/models/Step-5-Preview.md so the guide matches the current vLLM (v0.34.0) OpenAI-compatible response schema and the actual deployment prerequisites: 1. Field name 修复 ( reasoning content → reasoning ) : In the S
- [PR #23671](https://github.com/vllm-project/vllm-ascend/pull/23671) 已合并
  - 中文：[Feature] 移除 Host-Side Parameter 更新 form the original path
  - 原文：[Feature] Remove Host-Side Parameter Updates form the original path
  - 说明：Implements the UpdatableGraph design discussed in After 15908 21329 21019, we can 移除 Host-Side Parameter 更新 form the original path. No. Local test: Qwen3.5-35B-A3B on A5 and with dflas
- [PR #25665](https://github.com/vllm-project/vllm-ascend/pull/25665) 已合并
  - 中文：[BugFix] Install FlashInfer Ascend from Dockerfiles
  - 说明：Move FlashInfer Ascend out of the 共享 requirements. Install flashinfer-ascend-a2 in Dockerfile and Dockerfile.openEuler , and flashinfer-ascend-a3 in Dockerfile.a3 and Dockerfile.a3.openEuler . Each image uses its FLASHINFER ASCEND VERSI
- [PR #25024](https://github.com/vllm-project/vllm-ascend/pull/25024) 已合并
  - 中文：[Refactor][KV] Use the native DCP group in KV connectors
  - 说明：Read DCP group size and rank from vLLM's get dcp group() in Mooncake and AscendStore. The two local helpers already read these fields on the same group. Removing the wrappers makes the source of the rank and size explicit and keeps the exis
- [PR #26034](https://github.com/vllm-project/vllm-ascend/pull/26034) 已合并
  - 中文：[Performance][v0.34.0][HiSparse] Backport automatic batched 前缀 restoration for cold imports
  - 原文：[Performance][v0.34.0][HiSparse] Backport automatic batched prefix restoration for cold imports
  - 说明：On vLLM 0.34.0, HiSparse restores only the last page of a cold host import. Earlier pages can stay on the host even when the 解码 instance has room for them. This can increase time per output token (TPOT) after a 预填充-to-解码 transfe
- [PR #26084](https://github.com/vllm-project/vllm-ascend/pull/26084) 已合并
  - 中文：[BugFix][Qwen4] Match segmented QSA RMSNorm reduction to the reference on A5
  - 说明：[1, 128] Fixes the four segmented QSA failures in the A5 single-card 夜间 for chunks 342 and 1366, with and without positions. The segmented 内核 adds three FP32 partial sums over 32, 32 and 64 lanes. The reference reduces a tile along
- [PR #25971](https://github.com/vllm-project/vllm-ascend/pull/25971) 已合并
  - 中文：[BugFix][v0.34.0][GLM][A3] Preserve FP32 KDA Verify records for Commit
  - 说明：The Atlas A3 KDA record-based Commit 启用 by 25540 can lose GLM-5.3-Flash 精度 during long 投机解码. Verify computes decay and normalized keys in FP32. Storing those values in BF16 rounds near-one decay factors and normal
