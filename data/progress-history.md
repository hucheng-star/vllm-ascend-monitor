# vLLM-Ascend 各模型历史进展

更新时间：2026-12-03T23:00:25.356Z

收录 2026-11-04 以来仍被提到的模型相关 PR 与 Issue，按事件日期由近到远。中文在前，原文在后。

## DeepSeek

### DeepSeek V4.1

#### 2026-12-04

- [Issue #24545](https://github.com/vllm-project/vllm-ascend/issues/24545) 进行中
  - 中文：[Bug] usage.prompt_tokens_details always null when 前缀缓存 miss (cached_tokens=0 case), violating OpenAI spec
  - 原文：[Bug] usage.prompt_tokens_details always null when prefix cache miss (cached_tokens=0 case), violating OpenAI spec
  - 说明：Environment - vllm-ascend: v0.32.0rc1 (CANN 9.2.1, torch npu 2.10.0.post7) - Hardware: Atlas 300I A2 (Ascend 910B4, 8x64GB) - Model: DeepSeek-V4.1-Flash-1017 W4A8 (Eco-Tech), also confirmed on GLM-5.3-Flash W8A8 - vLLM: v0.32.0 (upstream) B

#### 2026-12-03

- [PR #24536](https://github.com/vllm-project/vllm-ascend/pull/24536) 进行中
  - 中文：[Doc][Recipe][Preview] Point the Ascend A2 W4A8 PD recipe at the v0.34 lane
  - 说明：Preview of the Ascend A2 lane of the DeepSeek-V4.1-Flash W4A8 预填充/解码 recipe, moved onto the v0.34 运行时. The preset's flags now match the validated two-node deployment. - Pin 夜间-releases-v0.34.0-openeuler (vLLM 0.34.0, CANN 9
- [PR #23583](https://github.com/vllm-project/vllm-ascend/pull/23583) 已合并
  - 中文：[Doc][Misc] 准备 v0.34.0rc1 版本
  - 原文：[Doc][Misc] Prepare v0.34.0rc1 release
  - 说明：Prepare v0.34.0rc1 release information on main , aligned with upstream vLLM v0.34.0. 新增 release notes for DeepSeek-V4.1-Flash and Kimi-K3.1-Pro , covering features, performance, dependencies, model deprecations, 配置 changes, docu
- [PR #24394](https://github.com/vllm-project/vllm-ascend/pull/24394) 已合并
  - 中文：[Doc][Recipe] 更新 DeepSeek-V4.1-Flash A3 and 950DT for v0.34 RC
  - 原文：[Doc][Recipe] Update DeepSeek-V4.1-Flash A3 and 950DT for v0.34 RC
  - 说明：Sync the DeepSeek-V4.1-Flash Recipes overlay with the 0.34 RC release tutorial. - 新增 the A3 W4A8 1P1D preset with a DP4/TP1/PCP4 预填充 server and a DP16/TP1 解码 server. Use native multi-port external DP with the PCP-aware Ascend super
- [PR #24439](https://github.com/vllm-project/vllm-ascend/pull/24439) 已合并
  - 中文：[Feature][Graph] Adapt DeepSeek V4.1 to PIECEWISE graphs
  - 说明：新增 vllm::dsa v41 forward to the PIECEWISE graph 拆分 list. This op reads 注意力 元数据 from the current forward context and runs layerwise KV connector hooks. Executing it at the 拆分 boundary lets each 预填充 step use its own meta
- [PR #24505](https://github.com/vllm-project/vllm-ascend/pull/24505) 已合并
  - 中文：[Doc] Link Kimi K3.1 Pro and DeepSeek V4.1 Flash tutorials to vLLM Recipes
  - 说明：新增 a link to each model's vLLM Recipes page in the opening note of the Kimi K3.1 Pro and DeepSeek V4.1 Flash deployment tutorials. The first numbered item directs readers to deployment configurations and scripts. The second keeps the exist
- [PR #24484](https://github.com/vllm-project/vllm-ascend/pull/24484) 已合并
  - 中文：[v0.34.0][Doc] Translated Doc files 2026-12-03
  - 说明：Auto-Translation Summary Translated 37 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/ai-review.po</code - <code /home/runner/ work/vllm-ascend/vllm-asce
- [PR #24036](https://github.com/vllm-project/vllm-ascend/pull/24036) 已合并
  - 中文：[Test] Use the semantic answer as the DeepSeek-V4.1 KV-pool oracle
  - 说明：Re-lands the DeepSeek-V4.1-Flash KV-pool A/B 夜间用例 with the exact token-identity oracle replaced by per-round semantic answer checks. Re-land context (2026-12-02) 24104 reverted 22205 (the pytest case plus its 夜间 配置.yaml ent
- [PR #24483](https://github.com/vllm-project/vllm-ascend/pull/24483) 草稿
  - 中文：[Performance][Engram] Shard high-EDP embedding rows with DeepEP
  - 说明：For DeepSeek V4.1 configurations where TP × EDP cannot evenly shard hash columns, use DeepEP for distributed HBM row storage and remote fetches. Include the sliced-检查点 load and cross-DP 配置 validation fixes. Backports Qwert
- [PR #24482](https://github.com/vllm-project/vllm-ascend/pull/24482) 草稿
  - 中文：[Performance][DeepSeek-V4.1] Score 解码 indices from existing KV pages
  - 原文：[Performance][DeepSeek-V4.1] Score decode indices from existing KV pages
  - 说明：Use paged DeepGEMM MQA and DeepSelect over the existing C1/C2 index pages during 解码. Reuse the C1 candidate plan across the layers that share it. Backports 9e8fdb34b and the 索引器 refinements from ef703d4d7 through 98bf787bd . 启用
- [PR #24481](https://github.com/vllm-project/vllm-ascend/pull/24481) 草稿
  - 中文：[Performance][DeepSeek-V4.1] 融合 C2 score and KV projections
  - 原文：[Performance][DeepSeek-V4.1] Fuse C2 score and KV projections
  - 说明：Pack the C2 score and KV 权重 for one BF16 DeepGEMM projection with FP32 output on the supported 256-row path. Pass the resulting strided views to the existing 池化 and ring 更新 内核. Backports ad9906048 and the surviving packed
- [PR #24480](https://github.com/vllm-project/vllm-ascend/pull/24480) 草稿
  - 中文：[Performance][DeepSeek-V4.1] Use DeepGEMM for replicated BF16 LMHead
  - 说明：新增 an opt-in BF16 vocabulary projection for the target model and DSpark on Ascend 950. The DeepGEMM GEMM is selected for eligible 192- and 256-row inputs with a replicated vocabulary 权重. Other layouts and token counts keep the existing
- [Issue #24467](https://github.com/vllm-project/vllm-ascend/issues/24467) 进行中
  - 中文：[Bug][DeepSeek-V4.1-Flash] 解码 DP16/TP1 with engram dp_shared_memory fails in profile_run: AclrtMapMem 507899 (devmm_msg_to_agent_mem_map ret=-22) for a 20 MiB expandable segment, followed by device heartbeat loss on the node
  - 原文：[Bug]: [DeepSeek-V4.1-Flash] Decode DP16/TP1 with engram dp_shared_memory fails in profile_run: AclrtMapMem 507899 (devmm_msg_to_agent_mem_map ret=-22) for a 20 MiB expandable segment, followed by device heartbeat loss on the node
- [PR #24462](https://github.com/vllm-project/vllm-ascend/pull/24462) 进行中
  - 中文：[Doc] Translated Doc files 2026-12-03
  - 说明：Auto-Translation Summary Translated 44 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/ai-review.po</code - <code /home/runner/ work/vllm-ascend/vllm-asce
- [PR #21526](https://github.com/vllm-project/vllm-ascend/pull/21526) 已关闭
  - 中文：[Performance][Kernel] 融合 DeepSeek-V4.1 索引器 prologue on Ascend A2/A3
  - 原文：[Performance][Kernel] Fuse DeepSeek-V4.1 indexer prologue on Ascend A2/A3
  - 说明：Ascend 950 already provides a packed-缓存-specific fusion for index-key 量化 and 缓存 publication. Building on this 优化 approach, this PR introduces a broader A2/A3 AscendC fusion that combines Wk projection, RMSNorm, par
- [PR #24460](https://github.com/vllm-project/vllm-ascend/pull/24460) 进行中
  - 中文：[Performance][Triton] Batch DeepSeek V4.1 packed-缓存 slot mapping across KV groups
  - 原文：[Performance][Triton] Batch DeepSeek V4.1 packed-cache slot mapping across KV groups
  - 说明：On Ascend 950 (A5), DeepSeek V4.1 runs with multiple homogeneous packed-缓存 KV groups (for example, 10 physical SWA groups on the 40-layer layout). In build attn 元数据 , AscendDSAV41MetadataBuilder. build 缓存 slots currently launches
- [Issue #24458](https://github.com/vllm-project/vllm-ascend/issues/24458) 进行中
  - 中文：[RFC] 支持 DeepSeek-V4.1 MegaKernel execution on Ascend
  - 原文：[RFC]: Support DeepSeek-V4.1 MegaKernel execution on Ascend
  - 说明：Motivation. During DeepSeek-V4.1 解码 inference on Ascend NPUs, executing fine-grained operators sequentially incurs noticeable 内核 launch, scheduling, and intermediate 显存 access overhead, which limits end-to-end 解码 latency (TP
- [PR #24166](https://github.com/vllm-project/vllm-ascend/pull/24166) 已关闭
  - 中文：[Doc] Translated Doc files 2026-12-01
  - 说明：Auto-Translation Summary Translated 34 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/versioning policy.po</code - <code /home/runner/ work/vllm-ascend/v
- [PR #24449](https://github.com/vllm-project/vllm-ascend/pull/24449) 进行中
  - 中文：[Performance][Attention] Reuse DeepSeek V4.1 cut-layer C1 缓存 on A3
  - 原文：[Performance][Attention] Reuse DeepSeek V4.1 cut-layer C1 cache on A3
  - 说明：During DeepSeek V4.1 Flash bounded replay, the cut layer first writes KV for the original batch. The compact forward then computes and writes long-context KV and index keys again for the retained rows. On Ascend A3 with PCP1, mark the compa
- [PR #24447](https://github.com/vllm-project/vllm-ascend/pull/24447) 草稿
  - 中文：[Doc][v0.34.0] 更新 the DeepSeek-V4.1-Flash A3 Docker image
  - 原文：[Doc][v0.34.0] Update the DeepSeek-V4.1-Flash A3 Docker image
  - 说明：更新 the A3 IMAGE export in Section 4.1 of the DeepSeek-V4.1-Flash tutorial to quay.io/ascend/vllm-ascend:v0.34.0rc1-a3 . The same tutorial 更新 is in 24093. The 共享 release version and publication are tracked in 24369. This PR is a
- [PR #24446](https://github.com/vllm-project/vllm-ascend/pull/24446) 已关闭
  - 中文：[Test] Cover the reduced Engram table in the V4.1 权重-transfer lane
  - 原文：[Test] Cover the reduced Engram table in the V4.1 weight-transfer lane
  - 说明：The DeepSeek-V4.1 权重-transfer lane was merged without an Engram table (see the TODO that referenced 22162). With 22162 the loader installs the rows a 权重 更新 transfers, so the table's value 更新 is observable again and the lane

#### 2026-12-02

- [PR #23990](https://github.com/vllm-project/vllm-ascend/pull/23990) 已合并
  - 中文：[Performance][DeepSeek-V4.1] 启用 layer-level BF16 MM ReduceScatter for wo_b under SP
  - 原文：[Performance][DeepSeek-V4.1] Enable layer-level BF16 MM ReduceScatter for wo_b under SP
  - 说明：Under 序列 parallelism ( 启用 flashcomm1=true ), DeepseekV41DecoderLayer runs the unquantized BF16 wo b output projection inside dsa v41 forward and then executes a separate sp 减少 scatter in the decoder layer. In DeepSeek-V4.1-Fla
- [PR #24351](https://github.com/vllm-project/vllm-ascend/pull/24351) 进行中
  - 中文：[Performance] 优化 DeepSeek V4.1 Flash 预填充 on A2
  - 原文：[Performance] Optimize DeepSeek V4.1 Flash prefill on A2
  - 说明：Summary 改进 DeepSeek V4.1 Flash 预填充 on Ascend A2 with Model Runner V2 by flattening eligible DP/PCP EP collectives, 路由 W4A8 tokens on the owner before gathering, and quantizing hidden states before the gather. 新增 bounded prefi
- [PR #24178](https://github.com/vllm-project/vllm-ascend/pull/24178) 已合并
  - 中文：[Doc] 补充文档 DSpark adaptive verification and ACL Graph for DeepSeek-V4.1-Flash
  - 原文：[Doc] Document DSpark adaptive verification and ACL Graph for DeepSeek-V4.1-Flash
  - 说明：更新 the DeepSeek-V4.1-Flash tutorial with an A3 single-node deployment example that combines DSpark adaptive verification with ACL Graph execution. - 补充文档 the Model Runner V2 and 检查点 requirements, the PCP and DCP restrictions,
- [PR #24209](https://github.com/vllm-project/vllm-ascend/pull/24209) 已合并
  - 中文：[Doc][v0.34.0] 补充文档 DeepSeek V4.1 Flash peak-performance configurations
  - 原文：[Doc][v0.34.0] Document DeepSeek V4.1 Flash peak-performance configurations
  - 说明：Backport 24093 to releases/v0.34.0 . - 恢复 DP4/PCP4/TP1 as the default A3 W4A8 预填充 topology in Sections 5.2 and 5.3. Both 1P1D proxy examples use four 预填充 endpoints and sixteen 解码 endpoints. - Move the optional 预填充 EPLB
- [PR #24336](https://github.com/vllm-project/vllm-ascend/pull/24336) 进行中
  - 中文：[Feature][KV Connector] 支持 DeepSeek V4.1 Flash 缓存-only handoff in Mooncake V2
  - 原文：[Feature][KV Connector] Support DeepSeek V4.1 Flash cache-only handoff in Mooncake V2
  - 说明：DeepSeek V4.1 Flash encoder-only 预填充 hands off KV after computing the full prompt and skips sampling on P. Mooncake V2 pull publishes only the block-aligned Main KV and 索引器 K groups. The allocation retains its existing group IDs, so
- [PR #24335](https://github.com/vllm-project/vllm-ascend/pull/24335) 进行中
  - 中文：[Feature][MRV2] Handle zero-output DeepSeek V4.1 Flash 预填充
  - 原文：[Feature][MRV2] Handle zero-output DeepSeek V4.1 Flash prefill
  - 说明：Depends on 24326. The Runner change for review is commit 95f4c7363 . The current comparison against main also includes the model cutoff from 24326. On a dedicated V4.1 Flash 缓存-only producer, Ascend MRV2 selects the model's L20 KV-write
- [PR #24334](https://github.com/vllm-project/vllm-ascend/pull/24334) 进行中
  - 中文：[Performance][Kernel] 融合 the DeepSeek V4.1 mHC 注意力 boundary w…
  - 原文：[Performance][Kernel] Fuse the DeepSeek V4.1 mHC attention boundary w…
  - 说明：On DeepSeek V4.1, DeepseekV41DecoderLayer.forward runs three operators at the 注意力-to-MoE boundary. npu hc post recombines the 注意力 output into the four residual streams, npu hc pre v3 collapses those streams with the delayed pre-
- [PR #24326](https://github.com/vllm-project/vllm-ascend/pull/24326) 进行中
  - 中文：[Feature][Model] 新增 encoder-only 预填充 forward for DeepSeek V4.1 Flash
  - 原文：[Feature][Model] Add encoder-only prefill forward for DeepSeek V4.1 Flash
  - 说明：DeepSeek V4.1 Flash produces its final 共享 Main KV and 索引器 K at L20. This change adds an explicit model-forward path for an eager, 缓存-only producer. It runs L0–L19, uses the existing Ascend KV writer at L20, and returns after the
- [Issue #24303](https://github.com/vllm-project/vllm-ascend/issues/24303) 进行中
  - 中文：[Bug][DeepSeek-V4.1-Flash] 解码 DP16/TP1 with engram dp_shared_memory fails: aclrtHostRegisterV2 rc=207001 when per-rank registered host 显存 approaches ~195–228 GiB
  - 原文：[Bug]: [DeepSeek-V4.1-Flash] Decode DP16/TP1 with engram dp_shared_memory fails: aclrtHostRegisterV2 rc=207001 when per-rank registered host memory approaches ~195–228 GiB
- [PR #24280](https://github.com/vllm-project/vllm-ascend/pull/24280) 进行中
  - 中文：[Performance][MRV2] 避免 redundant DeepSeek V4.1 replay 拷贝
  - 原文：[Performance][MRV2] Avoid redundant DeepSeek V4.1 replay copies
  - 说明：DeepSeek V4.1 Flash Model Runner V2 拷贝 replay floor 元数据 from host to device even when every request has a zero floor. If PCP is active, it also 拷贝 the global floors before checking whether the slot-masking 内核 will consume t
- [PR #23460](https://github.com/vllm-project/vllm-ascend/pull/23460) 已关闭
  - 中文：[Feature][KV 池][v0.30.0] 支持 DeepSeek V4.1 的 Memcache 分层传输
  - 原文：[Feature][KV Pool][v0.30.0] Support Memcache layerwise transfer for DeepSeek V4.1
  - 说明：Purpose Backport the Memcache GVA layerwise path for DeepSeek V4.1 共享 KV sources from 21949 to releases/v0.30.0 . The release branch uses one KV pool worker and 调度器 for bulk and layerwise transfers. Changes - Keep the source 缓存
- [PR #24272](https://github.com/vllm-project/vllm-ascend/pull/24272) 进行中
  - 中文：[Misc][Community] 新增 CODEOWNERS for Engram, Qwen PLE, and device ops
  - 原文：[Misc][Community] Add CODEOWNERS for Engram, Qwen PLE, and device ops
  - 说明：Adds @QwertyJack as an additional code owner for DeepSeek-V4.1 Engram, vllm ascend/patch/platform , and the focused vllm ascend/device/device op.py module, based on sustained contributions in these areas. It also adds focused ownership for
- [PR #24260](https://github.com/vllm-project/vllm-ascend/pull/24260) 进行中
  - 中文：[Performance][Attention] 减少 DeepSeek V4.1 SWA replay visibility indexing
  - 原文：[Performance][Attention] Reduce DeepSeek V4.1 SWA replay visibility indexing
  - 说明：DeepSeek V4.1 Flash SWA bounded replay computes a 可见 KV length for every query token. The current helper expands request IDs to query rows, then indexes the query starts, 序列 lengths, query lengths, and replay floors for each toke
- [PR #24255](https://github.com/vllm-project/vllm-ascend/pull/24255) 进行中
  - 中文：[Performance][PCP] Gather compact DeepSeek V4.1 sampling rows on A3
  - 说明：During PCP 预填充, Model Runner V2 gathers and restores the full target hidden states before selecting the rows that feed the LM head. This PR selects the candidates for those sampling rows before the PCP all-gather. It uses the existing r
- [PR #22677](https://github.com/vllm-project/vllm-ascend/pull/22677) 已合并
  - 中文：[BugFix][Quantization] Report unsupported W4A8-MXFP4 routed SwiGLU shards
  - 说明：Refs 21397 and 21396. With EP disabled, DeepSeek-V4.1-Flash under TP8 has 288 intermediate channels per routed expert on each rank. That produces 576 gate/up columns, which fails the routed MXFP4 SwiGLU 内核's 128-column alignment require
- [PR #24238](https://github.com/vllm-project/vllm-ascend/pull/24238) 进行中
  - 中文：[Doc][v0.30.0] Clarify DeepSeek-V4.1-Flash A2 配置 differences
  - 原文：[Doc][v0.30.0] Clarify DeepSeek-V4.1-Flash A2 configuration differences
  - 说明：The DeepSeek-V4.1-Flash A2 parameter description says both roles use the same additional 配置 as A3, but the A2 预填充 template omits 启用 融合 mc2: 1 . Clarify that 解码 matches A3 解码 and identify the 预填充 exception.
- [PR #24225](https://github.com/vllm-project/vllm-ascend/pull/24225) 已关闭
  - 中文：[Doc][v0.34.0] 禁用 EPLB and 预填充 layerwise 池化 for 950DT
  - 原文：[Doc][v0.34.0] Disable EPLB and Prefill layerwise pooling for 950DT
  - 说明：更新 the DeepSeek-V4.1-Flash 950DT examples on releases/v0.34.0 to run without 预填充 EPLB and layerwise Memcache access: - 移除 --启用-eplb and --eplb-配置 from the ordinary PD and Memcache 预填充 templates, together with their E
- [PR #24220](https://github.com/vllm-project/vllm-ascend/pull/24220) 进行中
  - 中文：[Performance][Model] Finalize compact DeepSeek V4.1 replay rows on A3
  - 说明：DeepSeek V4.1 Flash SWA bounded replay runs the decoder tail on the rows retained by the sliding window. The existing output path scatters the HC streams and pre-mix coefficients back into full-size tensors, then runs HC collapse and final
- [PR #24205](https://github.com/vllm-project/vllm-ascend/pull/24205) 进行中
  - 中文：[Performance][PCP] Balance DeepSeek V4.1 bounded replay across PCP ranks
  - 说明：With PCP 启用, the last 128 tokens of a 预填充 chunk can all land on one rank. After SWA bounded replay trims the chunk, that rank still owns all the useful rows, and the other ranks send padding in the replay AllGather. This PR splits
- [PR #24188](https://github.com/vllm-project/vllm-ascend/pull/24188) 进行中
  - 中文：[Feature][MRV2] Skip target sampling for non-final DeepSeek V4.1 Flash 预填充
  - 原文：[Feature][MRV2] Skip target sampling for non-final DeepSeek V4.1 Flash prefill
  - 说明：In DeepSeek V4.1 Flash P/D 服务, Model Runner V2 currently runs the target LM head and sampler for intermediate prompt chunks, then discards the sampled output. This change lets the 预填充 producer skip that work when every scheduled re

#### 2026-12-01

- [Issue #24165](https://github.com/vllm-project/vllm-ascend/issues/24165) 进行中
  - 中文：[Bug] deepseekv4.1-flash-1017模型在A5 0.32.0rc版本压测过程中出现节点崩溃
  - 原文：[Bug]: deepseekv4.1-flash-1017模型在A5 0.32.0rc版本压测过程中出现节点crash
- [PR #24163](https://github.com/vllm-project/vllm-ascend/pull/24163) 进行中
  - 中文：[Performance][Kernel] 融合 DeepSeek V4.1 post-注意力 hyper-connections on A3
  - 原文：[Performance][Kernel] Fuse DeepSeek V4.1 post-attention hyper-connections on A3
  - 说明：DeepSeek V4.1 currently launches HcPost, HcPre with the previous layer's pre-mix, and RMSNorm between 注意力 and MoE. On A3 this change runs that 序列 in one mixed 内核. The Vector cores mix pairs of output channels and normalize a
- [PR #24151](https://github.com/vllm-project/vllm-ascend/pull/24151) 进行中
  - 中文：[Feature] Bundle November DeepGEMM-Ascend and 新增 BF16 MegaMHC
  - 原文：[Feature] Bundle November DeepGEMM-Ascend and add BF16 MegaMHC
  - 说明：Part 1 of the DeepGEMM-Ascend integration bundles v0.1.6 (deepseek-ai/DeepGEMM-Ascend 35) for Ascend 950 and integrates BF16 MegaMHC in DeepSeek V4.1. The native extension and JIT headers ship together in the A5 wheel and csrc 缓存. The de
- [PR #24133](https://github.com/vllm-project/vllm-ascend/pull/24133) 已合并
  - 中文：[Test][v0.34.0] Temporarily revert #22205 (DeepSeek-V4.1-Flash KV-pool A/B cases)
  - 说明：The releases/v0.34.0 counterpart of 24012 (standby revert of 22205). releases/v0.34.0 was cut from main at c8602a87 and therefore contains the DeepSeek-V4.1-Flash KV-pool A/B 夜间用例 from 22205 ( tests/SIT/cases/features/kv pool/test d
- [PR #24104](https://github.com/vllm-project/vllm-ascend/pull/24104) 已合并
  - 中文：[Revert][Test] " 新增 A2 TP8 KV-pool A/B protection cases for DeepSeek-V4.1-Flash W4A8"
  - 原文：[Revert] "[Test] Add A2 TP8 KV-pool A/B protection cases for DeepSeek-V4.1-Flash W4A8"
  - 说明：Reverts vllm-project/vllm-ascend 22205 - vLLM main:
- [PR #24129](https://github.com/vllm-project/vllm-ascend/pull/24129) 进行中
  - 中文：[BugFix][Model] 遵循 explicit Engram table sharing on Model Runner V2
  - 原文：[BugFix][Model] Honor explicit Engram table sharing on Model Runner V2
  - 说明：Fixes 24082. DeepSeek V4.1 on Model Runner V2 could log dp 共享 显存=false at startup, then silently re-启用 Engram table sharing in the worker. Once private tables were 启用, 解码 startup profiling could also fail with Engram to
- [PR #24122](https://github.com/vllm-project/vllm-ascend/pull/24122) 草稿
  - 中文：[Feature][MoE] 新增 global expert-pool 路由 for resident TP8 DSpark
  - 原文：[Feature][MoE] Add global expert-pool routing for resident TP8 DSpark
  - 说明：新增 opt-in global expert-pool 路由 for resident DeepSeek-V4.1 target verification with ModelRunner V2, 修复-width DSpark, TP8/EP and MC2 dispatch-FFN-combine. Each request's protected 前缀 contributes Top-6 candidates; suffix position
- [PR #22369](https://github.com/vllm-project/vllm-ascend/pull/22369) 已关闭
  - 中文：[Feature] 新增 Dspark adaptive verification + Acl graph for Deepseek-v4.1
  - 原文：[Feature] add Dspark adaptive verification + Acl graph for Deepseek-v4.1
  - 说明：DeepSeek-V4.1-Flash DSpark can prepare the same uniform 注意力 元数据 twice for a draft FULL ACL graph: once in the proposal and again before replay. This PR lets replay consume the proposal's 元数据 once when the live request count,
- [PR #24093](https://github.com/vllm-project/vllm-ascend/pull/24093) 进行中
  - 中文：[Doc] 补充文档 DeepSeek V4.1 Flash peak-performance configurations
  - 原文：[Doc] Document DeepSeek V4.1 Flash peak-performance configurations
  - 说明：恢复 DP4/PCP4/TP1 as the default A3 W4A8 预填充 topology in Sections 5.2 and 5.3. The standard and Memcache 1P1D proxies use four 预填充 endpoints and sixteen 解码 endpoints again. - Move the 预填充 EPLB options from the four defa
- [PR #23776](https://github.com/vllm-project/vllm-ascend/pull/23776) 已合并
  - 中文：[BugFix][PCP] Bound DeepSeek V4.1 replay to local batch width
  - 说明：Fixes 23695. On A2 (Ascend 910B3), a DeepSeek V4.1 Flash W4A8 预填充 worker with PCP4, 前缀缓存, bounded SWA replay, and CANN MegaMoe can abort after a 前缀-缓存 hit. The replay plan pads each PCP rank to the size of the combined
- [PR #24055](https://github.com/vllm-project/vllm-ascend/pull/24055) 已关闭
  - 中文：[BugFix][PCP] 修复 DeepSeek V4.1 replay padding with expert parallelism disabled
  - 原文：[BugFix][PCP] Fix DeepSeek V4.1 replay padding with expert parallelism disabled
  - 说明：With expert parallelism disabled, DeepSeek V4.1 MoE routes rows gathered across all 预填充 上下文并行 (PCP) ranks. The MC2 mask tracks rows on one rank. If one data parallel (DP) replica compacts its decoder replay batch, a peer can
- [PR #24033](https://github.com/vllm-project/vllm-ascend/pull/24033) 草稿
  - 中文：[Test] 新增 A5 KV pool watch for P2 P4 P7
  - 原文：[Test] Add A5 KV pool watch for P2 P4 P7
  - 说明：Summary - 拆分 P2, P4 and P7 from 22953 into an independent change; the original PR is unchanged. - 新增 the DeepSeek-V4.1 A5 pool cases and the 必填 runner/CI plumbing. P8 and P9 are intentionally excluded. - Preserve the mainline 8-wa
- [PR #23625](https://github.com/vllm-project/vllm-ascend/pull/23625) 已合并
  - 中文：[Doc] 更新 DeepSeek V4.1 Flash A3 Memcache and proxy examples
  - 原文：[Doc] Update DeepSeek V4.1 Flash A3 Memcache and proxy examples
  - 说明：Set the A3 W4A8 预填充 topology to DP16/PCP1/TP1 in Sections 5.2 and 5.3 so that the launcher starts one engine per logical device. 更新 the topology summary and performance tuning guidance. - Use the same explicit non-layerwise PD pro
- [PR #24012](https://github.com/vllm-project/vllm-ascend/pull/24012) 进行中
  - 中文：[Test] Temporarily revert #22205 (DeepSeek-V4.1-Flash KV-pool A/B cases)
  - 说明：Temporarily reverts 22205 until the 夜间 runner image ships the missing CSRC operator. Reason The 2026-12-01 夜间 failed both DS scenarios with EngineDeadError: The runner image (12-01 build) lost the vllm-ascend CSRC operator from cs
- [PR #23110](https://github.com/vllm-project/vllm-ascend/pull/23110) 已合并
  - 中文：[Performance][SpecDecode] 跳过重复的 DeepSeek V4.1 DSpark 草稿元数据构建
  - 原文：[Performance][SpecDecode] Skip duplicate DeepSeek V4.1 DSpark draft metadata build
  - 说明：With Model Runner V2 and DeepSeek V4.1 DSpark, the inherited DFlash proposer builds draft 注意力 元数据 before FULL ACL graph replay. The Ascend graph manager then builds it again with the active request count and the captured padded s
- [PR #23651](https://github.com/vllm-project/vllm-ascend/pull/23651) 已合并
  - 中文：[Doc] Translated Doc files 2026-11-28
  - 说明：Auto-Translation Summary Translated 8 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/ai-review.po</code - <code /home/runner/ work/vllm-ascend/vllm-ascen
- [Issue #23983](https://github.com/vllm-project/vllm-ascend/issues/23983) 进行中
  - 中文：[Bug] 双机pd分离部署DeepSeek-V4.1-Flash-1017-w4a8模型，d节点报错
  - 原文：[Bug]: 双机pd分离部署DeepSeek-V4.1-Flash-1017-w4a8模型，d节点报错

#### 2026-11-30

- [PR #23933](https://github.com/vllm-project/vllm-ascend/pull/23933) 进行中
  - 中文：[BugFix][DeepSeek-V4.1] Preserve routed expert rows during decoder replay
  - 说明：On DeepSeek V4.1 with Model Runner V2, sliding-window bounded replay can drop early rows from a long 预填充 chunk. With --启用-return-routed-experts 启用, the later MoE layers then skip 路由 those tokens, so the returned routed exp
- [Issue #23909](https://github.com/vllm-project/vllm-ascend/issues/23909) 进行中
  - 中文：[Bug] 【A2】双机pd分离部署DeepSeek-V4.1-Flash-1017-w4a8模型，p节点正常，d节点报错
  - 原文：[Bug]: 【A2】双机pd分离部署DeepSeek-V4.1-Flash-1017-w4a8模型，p节点正常，d节点报错
- [PR #23878](https://github.com/vllm-project/vllm-ascend/pull/23878) 进行中
  - 中文：[Feature] 支持 DeepSeek-V4.1 W4A4 检查点 with FP4 packed KV 缓存
  - 原文：[Feature] Support DeepSeek-V4.1 W4A4 checkpoints with FP4 packed KV cache
  - 说明：DeepSeek-V4.1 W4A4 检查点 (for example the released DeepSeek-V4.1-Flash-1017-w4a4-mxfp4-a5 检查点) do not load and run on main's A5 packed-缓存 path: - The 检查点 text 配置 reports model type: deepseek v41 text , so its W8A8
- [PR #23389](https://github.com/vllm-project/vllm-ascend/pull/23389) 已合并
  - 中文：[Performance][DSpark] DeepSeek V4.1 中超连接扩展前的分片嵌入
  - 原文：[Performance][DSpark] Shard embeddings before hyper-connection expansion in DeepSeek V4.1
  - 说明：DeepSeek V4.1 DSpark currently expands the full embedding into hyper-connection (HC) streams before 序列-parallel sharding. Each TP rank materializes token rows that it immediately discards. This PR shards the embeddings first, then exp
- [PR #23870](https://github.com/vllm-project/vllm-ascend/pull/23870) 进行中
  - 中文：[BugFix][Model] 修复 DeepSeek-V4.1 dummy 权重 加载 with Engram 卸载
  - 原文：[BugFix][Model] Fix DeepSeek-V4.1 dummy weight loading with Engram offload
  - 说明：修复 DeepSeek-V4.1 --load-format dummy startup with valid 路由 IDs, NPU-safe initialization, and single-writer Engram table initialization. The worker patch only rebinds 初始化 single dummy 权重 in 权重 utils and dummy loader : it
- [PR #23856](https://github.com/vllm-project/vllm-ascend/pull/23856) 进行中
  - 中文：修复: 支持 BF16 non-packed KV 缓存 for DeepSeek V4.1
  - 原文：fix: support BF16 non-packed KV cache for DeepSeek V4.1
  - 说明：Explicit --kv-缓存-dtype bfloat16 on A5 previously stayed on the packed MXFP8/FP4 缓存 ABI, so the BF16 SparseFlashMla path could not be selected. Route 缓存 layout decisions through use v41 packed 缓存() and get v41 packed 缓存 ops():
- [PR #23855](https://github.com/vllm-project/vllm-ascend/pull/23855) 进行中
  - 中文：[Model][A5] Standalone DeepSeek-V4.1 HiSparse adaptation on pinned vLLM Core
  - 说明：Adapt DeepSeek-V4.1 (A5 MXFP4 packed KV + C1/C2 long-KV + 拆分/folded 索引器) to the common HiSparse selective KV 卸载 data plane directly on pinned vLLM Core ( c410543d9ffff03f5f6c4a8c0ae1d3ad082c4a15 ) without waiting for unmerged up
- [PR #23786](https://github.com/vllm-project/vllm-ascend/pull/23786) 进行中
  - 中文：[BugFix][v0.30.0] 修复 the Engram host-卸载 level-2 sleep and 权重 更新
  - 原文：[BugFix][v0.30.0] Fix the Engram host-offload level-2 sleep and weight update
  - 说明：Backport of the DeepSeek-V4.1 Engram fixes that landed on main ( 18491, 22162) to the v0.30.0 release line. Only their non-test code is carried over. On v0.30.0 the Engram table can live in registered host 显存 ( cpu 卸载 ), and two bu
- [PR #22982](https://github.com/vllm-project/vllm-ascend/pull/22982) 已关闭
  - 中文：[Performance][A5] Tile large MXFP4 query batches in the DeepSeek V4.1 索引器
  - 原文：[Performance][A5] Tile large MXFP4 query batches in the DeepSeek V4.1 indexer
  - 说明：The A5 DeepSeek V4.1 索引器 quantizes BF16 queries into packed MXFP4 and E8M0 scales. The original Triton 内核 handles one query row per program and loads the input twice. For 预填充 batches of at least 2,048 rows, process 32 rows per p
- [Issue #23779](https://github.com/vllm-project/vllm-ascend/issues/23779) 进行中
  - 中文：[Performance] deepseek v4.1 flash w8a8 在0.32.0rc1 版本上pefill性能对比0.30.0版本输入吞吐下降
  - 原文：[Performance]: deepseek v4.1 flash w8a8 在0.32.0rc1 版本上pefill性能对比0.30.0版本输入吞吐下降
  - 说明：Proposal to 改进 performance No response Report of performance 回退 PD分离部署 deepseek v4.1 flash w8a8， 输入32k 输出1， 44并发 80% 前缀缓存，测试纯预填充吞吐 测试命令如下： python3 aisbench test.py --input len 32768 --output len 1 --data num 176 --c
- [PR #23670](https://github.com/vllm-project/vllm-ascend/pull/23670) 已合并
  - 中文：[Doc] 更新 DeepSeek-V4.1-Flash 950DT Memcache deployment
  - 原文：[Doc] Update DeepSeek-V4.1-Flash 950DT Memcache deployment
  - 说明：Clarify the DeepSeek-V4.1-Flash 950DT Memcache and proxy examples in the Markdown tutorial. - 启用 layerwise transfer in the 预填充 and 解码 MooncakeConnectorV2 child configurations using their existing KV ports. - Show the matching la
- [PR #22205](https://github.com/vllm-project/vllm-ascend/pull/22205) 已合并
  - 中文：[Test] 新增 A2 TP8 KV-pool A/B protection cases for DeepSeek-V4.1-Flash W4A8
  - 原文：[Test] Add A2 TP8 KV-pool A/B protection cases for DeepSeek-V4.1-Flash W4A8
  - 说明：Adds the pytest A/B case for DeepSeek-V4.1-Flash W4A8 on one 8-NPU A2 node (TP8) with the mooncake backend. The GLM memcache case is 拆分 into a separate PR (needs the loop-provisioned a2b3-loop-8 runner pool whose AICPU 内核 加载 is

#### 2026-11-28

- [Issue #23666](https://github.com/vllm-project/vllm-ascend/issues/23666) 进行中
  - 中文：[Performance] Bound Q/MLA temporary 显存 during 32K PCP 预填充 on Ascend 950
  - 原文：[Performance]: Bound Q/MLA temporary memory during 32K PCP prefill on Ascend 950
  - 说明：Proposal to 改进 performance Can the DeepSeek V4.1 PCP 预填充 path bound the 显存 held by temporary Q and MLA outputs while keeping asynchronous 重叠? Two candidates are a bounded layer submission window and a small pool of event-f
- [PR #23640](https://github.com/vllm-project/vllm-ascend/pull/23640) 进行中
  - 中文：[Test] 新增 A5 DeepSeek V4.1 Flash TPOT50 夜间
  - 原文：[Test] Add A5 DeepSeek V4.1 Flash TPOT50 nightly
  - 说明：What does this PR do / why is it needed? 新增 a separate A5 夜间 YAML based on 20338's DeepSeek V4.1 Flash FP8 mixed 配置, and register it in the A5 single-node 夜间 list. The new case adds the perf TPOT50 16k 1 benchmark with
- [PR #20338](https://github.com/vllm-project/vllm-ascend/pull/20338) 已合并
  - 中文：[Test] 新增 A5 DeepSeek-V4.1 Flash FP8 mixed 夜间
  - 原文：[Test] Add A5 DeepSeek-V4.1 Flash FP8 mixed nightly
  - 说明：Adds an A5 single-node 夜间用例 for DeepSeek-V4.1 Flash FP8 with 预填充 and 解码 sharing eight NPUs (DP8/TP1/EP8). The case lives in tests/SIT/cases/models/configs/DeepSeek/ and is registered in the A5 夜间 matrix. The case uses m
- [PR #23569](https://github.com/vllm-project/vllm-ascend/pull/23569) 已合并
  - 中文：[Doc] 已翻译的 Doc 文件 2026-11-27
  - 原文：[Doc] Translated Doc files 2026-11-27
  - 说明：Auto-Translation Summary Translated 47 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/ai-review.po</code - <code /home/runner/ work/vllm-ascend/vllm-asce

#### 2026-11-27

- [Issue #23577](https://github.com/vllm-project/vllm-ascend/issues/23577) 进行中
  - 中文：[Bug]：DeepSeek v4.1 flash w8a8开启memcache SSD三级缓存压测过程used持续升高
  - 原文：[Bug]: DeepSeek v4.1 flash w8a8开启memcache SSD三级缓存压测过程used持续升高
- [PR #18290](https://github.com/vllm-project/vllm-ascend/pull/18290) 已关闭
  - 中文：【特点】支持MRV1、MRV2上DeepSeek V4.1解码器绑定重放
  - 原文：[Feature] Support DeepSeek V4.1 decoder bounded replay on MRV1 and MRV2
  - 说明：Reworks the DeepSeek V4.1 decoder bounded replay change from 17496 on the current community main baseline. This submission does not include or depend on PR 17742. It adds 支持 for both Model Runner V1 and Model Runner V2, and 更新 the
- [PR #23566](https://github.com/vllm-project/vllm-ascend/pull/23566) 进行中
  - 中文：[Feature][Engram] 支持 DeepSeek V4.1 的 SSD 卸载
  - 原文：[Feature][Engram] Support SSD offloading for DeepSeek V4.1
  - 说明：新增 SSD offloading for DeepSeek V4.1 Engram tables, reducing the DDR capacity 必填 to serve models with large Engram embeddings. The implementation includes: - Automatic preparation and reuse of SSD table artifacts. - A bounded DDR row
- [PR #21953](https://github.com/vllm-project/vllm-ascend/pull/21953) 已合并
  - 中文：[BugFix] 允许 DeepSeek V4.1 DSpark MXFP8 main_proj 和 DSA wo_a 布局
  - 原文：[BugFix] Allow DeepSeek V4.1 DSpark MXFP8 main_proj and DSA wo_a layouts
  - 说明：[n local groups, hidden, o lora rank] DeepSeek V4.1 DSpark on a ModelSlim W8A8 MXFP8 检查点 ( quant method: ascend ) built main proj as BF16, so the draft loader failed on main proj.scale . DSA wo a also needs an ND 权重 of for npu tr
- [PR #21519](https://github.com/vllm-project/vllm-ascend/pull/21519) 已合并
  - 中文：[Feature][模型] 支持 DeepSeek-V4.1 视觉编码器 ACL 图
  - 原文：[Feature][Model] Support DeepSeek-V4.1 vision encoder ACL graphs
  - 说明：DeepSeek-V4.1 on Ascend currently encodes images through per-image eager ViT and aligner calls. This PR connects the model to the existing encoder ACL graph manager so eligible image batches can replay captured encoder execution, reducing r
- [Issue #23556](https://github.com/vllm-project/vllm-ascend/issues/23556) 进行中
  - 中文：[Bug] DeepSeekv4.1 qwen3.8 qwen3.5 多卡推理均出线快慢卡问题，造成性能下降。
  - 原文：[Bug]: DeepSeekv4.1 qwen3.8 qwen3.5 多卡推理均出线快慢卡问题，造成性能下降。
- [Issue #18785](https://github.com/vllm-project/vllm-ascend/issues/18785) 已关闭
  - 中文：[Doc]：`/zh-cn/v0.30.0rc1/tutorials/models/DeepSeek-V4.1-Flash.html` 的反馈
  - 原文：[Doc]: Feedback for `/zh-cn/v0.30.0rc1/tutorials/models/DeepSeek-V4.1-Flash.html`
  - 说明：📚 The doc issue Memcache KV 缓存 Pool 的 1P1D 部署： <img width="940" height="556" alt="Image" src=" / 在A2上这个engine id是否重复配置？A2上使用这个配置会报错 Suggest a potential alternative/修复 No response
- [Issue #23551](https://github.com/vllm-project/vllm-ascend/issues/23551) 进行中
  - 中文：[Bug] DeepSeekv4.1 w4A8 moe 负载不均，造成性能下降
  - 原文：[Bug]: DeepSeekv4.1 w4A8 moe 负载不均，造成性能下降
- [Issue #23548](https://github.com/vllm-project/vllm-ascend/issues/23548) 进行中
  - 中文：[Bug] deepseek v4.1 w4a8 精度 degradation
  - 原文：[Bug]: deepseek v4.1 w4a8 accuracy degradation
- [PR #22727](https://github.com/vllm-project/vllm-ascend/pull/22727) 已合并
  - 中文：[Doc] 更新 DeepSeek V4.1 Flash A3 PD 和 Memcache 指南
  - 原文：[Doc] Update DeepSeek V4.1 Flash A3 PD and Memcache guides
  - 说明：更新 the DeepSeek V4.1 Flash guide to 对齐 the A3 deployment examples in sections 5.2 (1P1D PD) and 5.3 (Memcache KV 缓存 Pool), and 补充文档 an LM head tuning 配置 in section 9. - Embed the current official examples/external o
- [PR #23515](https://github.com/vllm-project/vllm-ascend/pull/23515) 进行中
  - 中文：[Feature][Attention] 新增 G64 INT8 long KV 缓存 for DeepSeek V4.1 Flash on A2/A3
  - 原文：[Feature][Attention] Add G64 INT8 long KV caching for DeepSeek V4.1 Flash on A2/A3
  - 说明：DeepSeek V4.1 Flash shares four long KV sources across 注意力 layers. On A2/A3, storing each long KV row in BF16 consumes 1,024 bytes. This change packs each 512-channel row into 512 INT8 bytes and eight FP32 scales (544 bytes). SparseFl
- [PR #19405](https://github.com/vllm-project/vllm-ascend/pull/19405) 已关闭
  - 中文：[Performance] DeepSeek V4.1 在 A2 上的原型候选-压缩 QLI 得分
  - 原文：[Performance] Prototype candidate-compacted QLI scoring for DeepSeek V4.1 on A2
  - 说明：The A2 DeepSeek V4.1 QLI consumer scores the full paged history before penalizing positions outside the candidate blocks. This draft adds a standalone experiment that physically compacts candidate index K and FP16 scales with Triton, invoke
- [PR #23472](https://github.com/vllm-project/vllm-ascend/pull/23472) 草稿
  - 中文：[BugFix] Ascend A2 的 QSLI 元数据包
  - 原文：[BugFix] Package QSLI metadata for Ascend A2
  - 说明：Fixes 23382. DeepSeek V4.1 Flash can use candidate filtering with the INT8 索引器 on Ascend 910B (A2). The consumer calls the native QSLI 元数据 operator, but the 910B custom-op package omits the operator and its workspace symbol. Model
- [PR #23365](https://github.com/vllm-project/vllm-ascend/pull/23365) 已合并
  - 中文：[Doc] 更新 DeepSeek V4.1 Flash 950DT PD 和 Memcache 配方
  - 原文：[Doc] Update DeepSeek V4.1 Flash 950DT PD and Memcache recipes
  - 说明：更新 the existing DeepSeek V4.1 Flash 950DT DP8/TP1 预填充 and 解码 recipes, including the Memcache variant, with the maintained external DP launcher, MegaMoE 共享-expert fusion, and the V2 KV-transfer connector. - 启用 启用 融合
- [PR #23464](https://github.com/vllm-project/vllm-ascend/pull/23464) 进行中
  - 中文：[Performance] 将 DeepSeek V4.1 SWA 辅助流限制为 20% 的 AIV 核心，并采用持久的 0-ULP RoPE+scatter
  - 原文：[Performance] Cap DeepSeek V4.1 SWA aux stream to 20% AIV cores with persistent 0-ULP RoPE+scatter
  - 说明：What this PR does Fixes high-concurrency Ascend 910C/A3 contention on DeepSeek-V4.1-Flash's dual-stream SWA 缓存 preparation path ( multistream qkv ) and delivers a 严格 0-ULP end-to-end speedup across all concurrencies ( C=1 to C=64 ) .
- [PR #20137](https://github.com/vllm-project/vllm-ascend/pull/20137) 已关闭
  - 中文：[Doc] 将 DeepSeek-V4.1-Flash 950DT 的部署和验证添加到主分支
  - 原文：[Doc] Add DeepSeek-V4.1-Flash 950DT deployment and verification to main
  - 说明：The main-branch DeepSeek-V4.1-Flash guide does not yet include the 950DT deployment workflows documented on releases/v0.30.0 . Port the merged guidance from 19988 together with the 950DT installation, colocated, PD, and Memcache sections ne
- [PR #20234](https://github.com/vllm-project/vllm-ascend/pull/20234) 已关闭
  - 中文：[BugFix][MoE] 与 DSpark 草稿共享 MegaMoE 对称存储
  - 原文：[BugFix][MoE] Share MegaMoE symmetric storage with the DSpark draft
  - 说明：DeepSeek V4.1 with DSpark and CANN MegaMoE can create separate symmetric buffers for the target and draft on the same MC2 group. Their native 通信 contexts interfere, preventing this 配置 from running on Ascend A5. Keep on
- [PR #20395](https://github.com/vllm-project/vllm-ascend/pull/20395) 已关闭
  - 中文：[Feature] 选择专用 V4.1 DeepInfer MegaMoE 模块
  - 原文：[Feature] Select a dedicated V4.1 DeepInfer MegaMoE module
  - 说明：在 Ascend 950 上为 DeepSeek V4.1 添加可选的 DeepInfer MegaMoE：路由的 MXFP4 和共享的 FP8 专家在一个调度/GEMM/SwiGLU/组合启动中执行。专用的 DeepGemmV41MoE 使用现有的 FusedMoEFactory 扩展点，并拥有 loc

#### 2026-11-26

- [PR #23438](https://github.com/vllm-project/vllm-ascend/pull/23438) 进行中
  - 中文：[Test] 添加 DeepSeek V4.1 Flash A5 单节点 test 机箱配置
  - 原文：[Test] Add DeepSeek V4.1 Flash A5 Single Node test case configuration
  - 说明：Adds single-node 夜间 coverage for DeepSeek V4.1 Flash on an eight-device Ascend A5 runner. The case runs GPQA 精度 and GSM8K-based 服务 performance checks. The 夜间 matrix registers the case using a Linux-compatible path. The
- [PR #23405](https://github.com/vllm-project/vllm-ascend/pull/23405) 草稿
  - 中文：[Performance][模型] 在 ACL 图中运行 DeepSeek-V4.1 解码器重放层，并在分段图中对其进行修剪
  - 原文：[Performance][Model] Run DeepSeek-V4.1 decoder replay layers in ACL graphs and trim them in PIECEWISE graphs
  - 说明：Ports vLLM's DeepSeek-V4.1 decoder replay graph work (vllm-project/vllm 59532) to Ascend: run the decoder replay layers in graphs of their own, and trim the replay batch inside PIECEWISE graphs. DeepSeek-V4.1's tail layers only read each re
- [PR #23397](https://github.com/vllm-project/vllm-ascend/pull/23397) 进行中
  - 中文：[Performance] 对 DeepSeek V4.1 Flash 使用上游 block-outer KV 布局
  - 原文：[Performance] Use upstream block-outer KV layout for DeepSeek V4.1 Flash
  - 说明：With BF16 KV and 128-token blocks, the default four-slot layout reserves 540,928 bytes per block ID for DeepSeek V4.1 Flash. The history tensors, including index scales, occupy 369,280 bytes. This change lets the Ascend MRV2 worker use vLLM
- [PR #23395](https://github.com/vllm-project/vllm-ascend/pull/23395) 进行中
  - 中文：[Performance][PCP] 支持 DeepSeek V4.1 在第 20 层对 PCP 进行有界重放
  - 原文：[Performance][PCP] Support DeepSeek V4.1 bounded replay on layer 20 for PCP
  - 说明：启用 bounded replay at layer 20 for PCP. Reusing the existing decoder replay and PCP 缓存-write paths, and 拆分 the inputs for KV and for query/MoE at layer 20. C1 KV and index keys still use the full chunk. Query projection, attentio
- [Issue #23391](https://github.com/vllm-project/vllm-ascend/issues/23391) 进行中
  - 中文：[Bug]：解码端全DP-rank伪活跃停顿 → shm_broadcast 60s ×3 → PD解耦的DeepSeek-V4.1-Flash服务中的矢量核心超时（acl_graph同步）
  - 原文：[Bug]: Decode-side all-DP-rank pseudo-liveness stall → shm_broadcast 60s ×3 → vector core timeout (acl_graph synchronize) in PD-disaggregated DeepSeek-V4.1-Flash serving
- [Issue #23382](https://github.com/vllm-project/vllm-ascend/issues/23382) 进行中
  - 中文：[Bug][A2] DeepSeek-V4.1-Flash fails to start on 910B due to missing QSLI 元数据 symbols
  - 原文：[Bug][A2] DeepSeek-V4.1-Flash fails to start on 910B due to missing QSLI metadata symbols
- [PR #21830](https://github.com/vllm-project/vllm-ascend/pull/21830) 已合并
  - 中文：[Performance] Auto-启用 the DeepSeek V4.1 Flash 索引器 QW prologue on A5
  - 原文：[Performance] Auto-enable the DeepSeek V4.1 Flash indexer QW prologue on A5
  - 说明：Reuse the main Q projection's quantized input in the 融合 DeepSeek V4.1 Flash 索引器 on Ascend 950 (A5), avoiding a second MXFP8 量化. 预填充 and 解码 select QW automatically on in
- [PR #23377](https://github.com/vllm-project/vllm-ascend/pull/23377) 草稿
  - 中文：[Feature][Model] 支持 eager 预填充-side DCP for DeepSeek V4.1 Flash on A5
  - 原文：[Feature][Model] Support eager prefill-side DCP for DeepSeek V4.1 Flash on A5
  - 说明：On a two-rank PD producer, stripe the persistent long-context and index caches across DCP ranks and retain a full sliding window and 压缩器 state on each rank. Gather the pages used by the scheduled requests before index selection and s
- [PR #23350](https://github.com/vllm-project/vllm-ascend/pull/23350) 进行中
  - 中文：[Performance][Attention] 优化 DeepSeek V4.1 PCP 缓存 gather and 重叠
  - 原文：[Performance][Attention] Optimize DeepSeek V4.1 PCP cache gather and overlap
  - 说明：This PR optimizes DeepSeek V4.1 预填充 上下文并行 (PCP) 注意力 execution in AscendDSAV41Impl and AscendDSAV41PCPImpl without introducing extra cross-stream event overhead: 1. A5 SWA zero-reorder gathered swa flat slot mapping : Pr
- [PR #23346](https://github.com/vllm-project/vllm-ascend/pull/23346) 进行中
  - 中文：[Performance][BugFix] 禁用 eager multistream 重叠 for small batches on A5
  - 原文：[Performance][BugFix] Disable eager multistream overlap for small batches on A5
  - 说明：Motivation On Ascend A5 in pure eager 模式 ( CUDAGraphMode.NONE ), small token batches ( <= 512 tokens across DP, such as DeepSeek-V4.1 bounded decoder replay tails L20–L39 or small eager steps) are host-launch bound. Leaving multistream ov
- [Issue #23325](https://github.com/vllm-project/vllm-ascend/issues/23325) 进行中
  - 中文：[Bug][A3] P profile_run at max_num_batched_tokens=12288 crashes with AI Core MTE fault (halHostRegister ret=65534, aicore retCode 0x26)
  - 说明：Summary On Ascend A3 (16 chips/node), starting the DeepSeek-V4.1-Flash 预填充 (P) engine with --max-num-batched-tokens 12288 reproducibly crashes during engine init: determine available 显存 - profile run - torch.accelerator.synchronize(
- [PR #23314](https://github.com/vllm-project/vllm-ascend/pull/23314) 进行中
  - 中文：[Doc] 补充文档 the hrn5 provider mount for the 950DT DeepSeek-V4.1-Flash example
  - 原文：[Doc] Document the hrn5 provider mount for the 950DT DeepSeek-V4.1-Flash example
  - 说明：What this PR does Documents the two extra mounts the 950DT DeepSeek-V4.1-Flash example needs on hosts that expose RoCE through the hrn5 provider. Closes 23165. The 950DT tab currently mounts the driver directory: The hrn5 provider descripti
- [Issue #23312](https://github.com/vllm-project/vllm-ascend/issues/23312) 进行中
  - 中文：[Perf] DeepSeek-V4.1 DSA 预填充: after consumer-tail (YOCO) truncation, ~90% of 32K 预填充 time is linear in tokens (quadratic only 8%) — 索引器 TopK still scans the full `seqused_k`. Ask for coarse-to-fine / cross-layer reusable candidate selection.
  - 原文：[Perf] DeepSeek-V4.1 DSA prefill: after consumer-tail (YOCO) truncation, ~90% of 32K prefill time is linear in tokens (quadratic only 8%) — indexer TopK still scans the full `seqused_k`. Ask for coarse-to-fine / cross-layer reusable candidate selection.
  - 说明：[Performance][DSv4] Post note (2026-11-26): we are now also testing v0.32.0rc1; the measurements below are from the v0.30.0 stack (see Environment). We noticed 21658 ( Shard 预填充 索引器 rows across TP ranks) attacks the same linear cost
- [PR #21116](https://github.com/vllm-project/vllm-ascend/pull/21116) 已关闭
  - 中文：[Feature][KV Pool] 新增 a cross-layer 共享 KV strategy under use_layerwise
  - 原文：[Feature][KV Pool] Add a cross-layer shared KV strategy under use_layerwise
  - 说明：DeepSeek V4.1 shares KV sources across consumer layers. This draft schedules Memcache GVA 拷贝 at source/consumer boundaries so earlier computation can 重叠 later transfers, under the existing use layerwise option. 路由 resolves the
- [PR #22988](https://github.com/vllm-project/vllm-ascend/pull/22988) 已合并
  - 中文：[Feature][KV Pool] 启用 Mooncake layerwise 池化 for DeepSeek V4.1
  - 原文：[Feature][KV Pool] Enable Mooncake layerwise pooling for DeepSeek V4.1
  - 说明：DeepSeek V4.1 预填充 can use Mooncake layerwise KV 池化 with the same composite callbacks, execution-layer slots, and kv source layer ids prefetch schedule introduced for Memcache in 21949. Layers without poolable 缓存 groups advance t

#### 2026-11-25

- [PR #22823](https://github.com/vllm-project/vllm-ascend/pull/22823) 已合并
  - 中文：[BugFix] 修复 DeepSeek V4.1 pipeline-parallel 元数据 and vision 加载
  - 原文：[BugFix] Fix DeepSeek V4.1 pipeline-parallel metadata and vision loading
  - 说明：Deferred A5 MLA 元数据 tasks can execute in learned first-consumption order rather than builder creation order. A ratio-1 task running before the designated ratio-2 refresher can hit assert 可见 is not None , or consume visibility reta
- [PR #23017](https://github.com/vllm-project/vllm-ascend/pull/23017) 已合并
  - 中文：[BugFix][MoE] Share the MegaMoE buffer for DeepSeek V4.1 DSpark on A5
  - 说明：DeepSeek V4.1 Flash with DSpark can have 384 routed experts and top-k 6 in the target, and 128 experts and top-k 3 in the draft. The different expert counts create distinct 融合 MC2 通信 objects. On Atlas A5, creating two CANN Meg
- [PR #23234](https://github.com/vllm-project/vllm-ascend/pull/23234) 已合并
  - 中文：[Doc] Translated Doc files 2026-11-25
  - 说明：Auto-Translation Summary Translated 116 file(s) using deepseek-v4.1-flash : - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/ai-review.po</code - <code /home/runner/ work/vllm-ascend/vllm-asc
- [PR #22394](https://github.com/vllm-project/vllm-ascend/pull/22394) 已合并
  - 中文：[BugFix][KV 池] 修复流水线并行下共享 KV 的分层回调索引
  - 原文：[BugFix][KV Pool] Fix layerwise callback indexing for shared KV under pipeline parallelism
  - 说明：A 共享-source KV 缓存 can register 缓存 views for a layer that runs on an earlier pipeline stage. For example, with a 24+16 拆分 of DeepSeek V4.1 Flash, stage 1 holds a mirror of layer 20 and runs decoder layers 24 through 39. The laye
- [PR #22585](https://github.com/vllm-project/vllm-ascend/pull/22585) 已关闭
  - 中文：[BugFix] 支持外部在线 DP 启动器示例中的 --pcp-size
  - 原文：[BugFix] Support --pcp-size in external online DP launcher example
  - 说明：The DeepSeek-V4.1-Flash A2 PD guide uses launch online dp.py --pcp-size ... and expects the eighth positional argument of run dp template.sh to be the PCP size. The checked-in example launcher only accepted seven arguments, allocated tp siz
- [PR #23196](https://github.com/vllm-project/vllm-ascend/pull/23196) 进行中
  - 中文：[Performance][Triton] Precompile the Engram replay slot-padding 内核
  - 原文：[Performance][Triton] Precompile the Engram replay slot-padding kernel
  - 说明：Register the DeepSeek V4.1 Engram replay slot-padding Triton 内核 ( pad v2 replayed slots 内核 ) with AscendTritonJitKernel warmup after KV 缓存 initialization so the first bounded 前缀-缓存 replay can reuse a precompiled 内核 ins
- [PR #23172](https://github.com/vllm-project/vllm-ascend/pull/23172) 进行中
  - 中文：[BugFix][KV Pool] Bound Memcache layerwise GVA read submissions
  - 说明：On a two-node Ascend 950DT deployment with DeepSeek V4.1 Flash and Memcache layerwise 池化 over device uboe , the 预填充 worker sometimes waited seconds for a synchronous Memcache GVA read. The longest observed native read took 14.396 s
- [PR #23143](https://github.com/vllm-project/vllm-ascend/pull/23143) 已合并
  - 中文：[Doc] 新增 FAQ for host pinned 显存 207001 / EL0018 and a DeepSeek-V4.1-Flash warning
  - 原文：[Doc] Add FAQ for host pinned memory 207001 / EL0018 and a DeepSeek-V4.1-Flash warning
  - 说明：Summary Engine startup or 服务 can fail with 207001 (torch npu) and EL0018 (CANN 运行时) while the host still reports plenty of free 显存, because the driver backs host pinned 显存 with 2 MB compound pages and the host only has 4 KB
- [Issue #23165](https://github.com/vllm-project/vllm-ascend/issues/23165) 进行中
  - 中文：[Doc] DeepSeek-V4.1-Flash 950DT参考官方文档配置环境无法正常拉起服务
  - 原文：[Doc]: DeepSeek-V4.1-Flash 950DT参考官方文档配置环境无法正常拉起服务
  - 说明：📚 The doc issue 文档链接： 存在问题： 1. 官方文档提供的HDK版本25.6.3.1不适用于所有系列，现场使用该版本发现不适配，是否有更加详细的HDK配套表。 2. 参考以下脚本拉起容器，发现服务无法正常拉起。 需要外挂以下路径： Suggest a potential alternative/fix No response
- [PR #23162](https://github.com/vllm-project/vllm-ascend/pull/23162) 进行中
  - 中文：[Performance][注意] 在 DeepSeek V4.1 PCP 预填充中跳过 SWA KV 重排序
  - 原文：[Performance][Attention] Skip SWA KV reordering in DeepSeek V4.1 PCP prefill
  - 说明：DeepSeek V4.1 预填充 context parallelism (PCP) currently restores gathered sliding-window 注意力 (SWA) KV rows to 调度器 order before each layer writes its 缓存. For eligible pure-预填充 batches, this PR arranges the physical SWA s

#### 2026-11-24

- [PR #23117](https://github.com/vllm-project/vllm-ascend/pull/23117) 进行中
  - 中文：[Feature][记忆痕迹]通过记忆织网卸载记忆痕迹
  - 原文：[Feature][Engram]engram offload via memfabric
  - 说明：Adds MemFabric worker-contributed Engram pools for DeepSeek-V4.1 through the existing 共享 engram 配置. Contributor ranks provide Host DRAM to a 共享 pool; consumer ranks can read the table from another node without keeping the
- [PR #22128](https://github.com/vllm-project/vllm-ascend/pull/22128) 已合并
  - 中文：[Feature][A3] 支持 W4A8 MegaMoe 共享-expert fusion
  - 原文：[Feature][A3] Support W4A8 MegaMoe shared-expert fusion
  - 说明：Builds on 22207 to 启用 MegaMoE 共享-expert fusion on A3 for DeepSeek V4.1 with W4A8 (INT4) routed experts and a dynamic W8A8 (INT8) 共享专家. - Passes 共享 权重 and scales through both W4A8 权重 storage paths to MegaMoE, re
- [PR #23082](https://github.com/vllm-project/vllm-ascend/pull/23082) 草稿
  - 中文：[Performance][Model] 避免 reading DeepSeek V4.1 FIA replay lengths back from NPU
  - 原文：[Performance][Model] Avoid reading DeepSeek V4.1 FIA replay lengths back from NPU
  - 说明：Keep DeepSeek V4.1 序列 boundaries on the host and pass them directly to FIA graph task 更新 during encoder replay. - vLLM main:
- [PR #19679](https://github.com/vllm-project/vllm-ascend/pull/19679) 已合并
  - 中文：[Performance][Model] Reuse DeepSeek V4.1 路由 input IDs across DP/PCP
  - 原文：[Performance][Model] Reuse DeepSeek V4.1 routing input IDs across DP/PCP
  - 说明：DeepSeek V4.1 hash and vision routers need token IDs in the same row order as the router logits. On the ALLGATHER path, successive MoE layers repeat the same collective within a decoder segment. The first eligible layer gathers the IDs afte
- [PR #23059](https://github.com/vllm-project/vllm-ascend/pull/23059) 进行中
  - 中文：[BugFix] Validate DeepSeek V4.1 Engram 检查点 shapes before table allocation
  - 原文：[BugFix] Validate DeepSeek V4.1 Engram checkpoint shapes before table allocation
  - 说明：[4, 1][4, 8][4, 7] On ed07ebefa , the local DeepSeek V4.1 Engram loader copied a single scale into every group of a row when the source scale tensor had shape and the destination had shape . A source also passed preflight, then failed dur
- [PR #23055](https://github.com/vllm-project/vllm-ascend/pull/23055) 进行中
  - 中文：[BugFix] Allow output buffers on native batch-invariant sum fallbacks
  - 说明：The non-bitpacked DeepSeek-V4.1 索引器 切换 to a separate valid-token count above 524,288 elements. It passes an INT32 destination to torch.sum . With batch invariance 启用, the AscendC wrapper raises TypeError before writing length
- [PR #23028](https://github.com/vllm-project/vllm-ascend/pull/23028) 已合并
  - 中文：[Doc] 新增 FAQ for host pinned 显存 207001 / EL0018 and a DeepSeek-V4.1-Flash warning
  - 原文：[Doc] Add FAQ for host pinned memory 207001 / EL0018 and a DeepSeek-V4.1-Flash warning
  - 说明：Summary Engine startup or 服务 can fail with 207001 (torch npu) and EL0018 (CANN 运行时) while the host still reports plenty of free 显存, because the driver backs host pinned 显存 with 2 MB compound pages and the host only has 4 KB
- [PR #23034](https://github.com/vllm-project/vllm-ascend/pull/23034) 进行中
  - 中文：[Model][A5] Adapt DeepSeek-V4.1 for HiSparse selective KV 卸载
  - 原文：[Model][A5] Adapt DeepSeek-V4.1 for HiSparse selective KV offload
  - 说明：Adapt DeepSeek-V4.1 (A5 MXFP4 packed KV + C2 compressed long-KV + 拆分/folded 索引器) to the common HiSparse selective KV 卸载 data plane: - Selective source grouping & spec resolution ( vllm ascend/models/deepseek v41/hisparse.py , kv
- [PR #21442](https://github.com/vllm-project/vllm-ascend/pull/21442) 已合并
  - 中文：[Performance][型号] Ascend A3上的Fuse旋转式Engram门
  - 原文：[Performance][Model] Fuse rotated Engram gate on Ascend A3
  - 说明：Rotated DeepSeek V4.1 检查点 on A3 currently expand Engram RMS normalization, weighted correlation, gate/mask and residual injection into many 内核. This adds an A3-specific Triton 内核 for those operations while retaining the sep
- [PR #22992](https://github.com/vllm-project/vllm-ascend/pull/22992) 进行中
  - 中文：[Doc][Model] DeepSeek-V4.1-Flash: 新增 A3 HCCS transport note for supernodes without cabled RoCE ports
  - 原文：[Doc][Model] DeepSeek-V4.1-Flash: add A3 HCCS transport note for supernodes without cabled RoCE ports
  - 说明：Documentation-only change to docs/source/tutorials/models/DeepSeek-V4.1-Flash.md . It adds a self-contained note to the two A3 sections that start the KV transfer path (1P1D PD disaggregation, and the Memcache KV 缓存 Pool variant): on an
- [PR #22636](https://github.com/vllm-project/vllm-ascend/pull/22636) 已合并
  - 中文：[BugFix][v0.32.0rc] 保留已确定的 DeepSeek V4.1 缓存块大小
  - 原文：[BugFix][v0.32.0rc] Preserve the settled DeepSeek V4.1 cache block size
  - 说明：Summary Backport 20826 ( 0f9d627996b3be5c67bde3d74a098c836364b3d9 ) to releases/v0.32.0rc . When --block-size is omitted, DeepSeek V4.1 can build its 缓存 with the settled 128-token block size and then have the upstream backend hook overwr
- [PR #22635](https://github.com/vllm-project/vllm-ascend/pull/22635) 已合并
  - 中文：[BugFix][v0.32.0rc] 在重播期间保留 V4.1 目标令牌评分行
  - 原文：[BugFix][v0.32.0rc] Preserve V4.1 target-token scoring rows during replay
  - 说明：Summary Backport 20394 ( 11c7d88b10db11a7d3f2f747256af2537c1f73cf ) to releases/v0.32.0rc . DeepSeek V4.1 bounded replay preserves all 预填充 rows for ordinary prompt logprobs, but the release omits the same 保留 for prompt logprob to
- [PR #22964](https://github.com/vllm-project/vllm-ascend/pull/22964) 已合并
  - 中文：[Revert][BugFix][MoE] Revert " Share DSpark MegaMoE contexts across CANN buffer APIs" (#21727)
  - 原文：[Revert] Revert "[BugFix][MoE] Share DSpark MegaMoE contexts across CANN buffer APIs" (#21727)
  - 说明：Revert of PR 21727 (merged onto main ). Original PR: 21727 Original author: @rikakuhi 合并 commit: 96ce11dc669b167d04402e94fc0fada32499a6b4 --- DeepSeek V4.1 with DSpark and CANN MegaMoE creates separate target and draft buffers on the sam

#### 2026-11-23

- [Issue #22864](https://github.com/vllm-project/vllm-ascend/issues/22864) 进行中
  - 中文：[Feature]：vllm-ascend 0.32.0rc1 将 dsa_cp 替换为 PCP，但 PCP 改变了拓扑结构，并在 1M 上下文下将 DeepSeek V4.1-Flash 的长上下文 performance 减半，权重保持不变。dsa_cp 和 PCP 能否同时支持？
  - 原文：[Feature]:vllm-ascend 0.32.0rc1 replaced dsa_cp with PCP, but PCP changes topology and halves long-context performance for DeepSeek V4.1-Flash at 1M context with same weights. Can dsa_cp and PCP be supported together?
  - 说明：<img width="845" height="475" alt="image" src=" / <img width="1311" height="795" alt="image" src=" / Alternatives No response Additional context environment info:
- [Issue #22854](https://github.com/vllm-project/vllm-ascend/issues/22854) 进行中
  - 中文：[Bug] DeepSeek-V4.1 (dsa_v41 缓存 backend): `enable_adaptive_verification` aborts at startup — `get_cudagraph_support` misses the ALWAYS override `dsa_v1` already has
  - 原文：[Bug] DeepSeek-V4.1 (dsa_v41 cache backend): `enable_adaptive_verification` aborts at startup — `get_cudagraph_support` misses the ALWAYS override `dsa_v1` already has
  - 说明：环境 ：vllm-ascend c09d3e20b （v0.30.0）、vLLM ced6857 （v0.30.0）、CANN 9.2.0、torch npu 2.10.0.post7、910B3 ×8（A2） 现象 ： --投机-配置 '{"method":"dspark","num 投机 tokens":5,"启用 adaptive verification":true}' 后， 每个 worker 起服即抛 ： 两机复
- [PR #21727](https://github.com/vllm-project/vllm-ascend/pull/21727) 已合并
  - 中文：[BugFix][MoE] 在 CANN 缓冲区 API 之间共享 DSpark MegaMoE 上下文
  - 原文：[BugFix][MoE] Share DSpark MegaMoE contexts across CANN buffer APIs
  - 说明：DeepSeek V4.1 with DSpark and CANN MegaMoE creates separate target and draft buffers on the same MC2 group. On A5, the second native context can contain zero peer-buffer addresses, causing MegaMoE to fail during startup profiling. Keep one
- [PR #22420](https://github.com/vllm-project/vllm-ascend/pull/22420) 已合并
  - 中文：[BugFix] 在有边界的回放中保留 DeepSeek-V4.1 MoE 光标
  - 原文：[BugFix] Preserve the DeepSeek-V4.1 MoE cursor during bounded replay
  - 说明：On a single Ascend A5 node 服务 预填充 and 解码 together, DeepSeek-V4.1-Flash GSM8K 精度 rose from 75.22% to 97.38% (+22.16 percentage points) with this 修复. These are three-round means among completed answers. Counting all schedu
- [PR #22575](https://github.com/vllm-project/vllm-ascend/pull/22575) 已合并
  - 中文：[Doc][配方] 添加 DeepSeek-V4.1-Flash 950DT 1P1D 配方
  - 原文：[Doc][Recipe] Add DeepSeek-V4.1-Flash 950DT 1P1D recipe
  - 说明：Publish the v0.32 RC DeepSeek-V4.1-Flash MXFP recipe for Ascend 950DT in a separate PR from the A3 recipe in 20065. The preset serves one 预填充 node and one 解码 node. Each node has eight NPUs and uses DP8/TP1 with expert parallelism. B
- [Issue #22816](https://github.com/vllm-project/vllm-ascend/issues/22816) 进行中
  - 中文：[Bug] 在910c机器上部署deepseek-v4.1-flash大模型，1P1D(1机组1P,1机组1D)组网，报错TransferEngine initialization failed with ret_value: -1
  - 原文：[Bug]: 在910c机器上部署deepseek-v4.1-flash大模型，1P1D(1机组1P,1机组1D)组网，报错TransferEngine initialization failed with ret_value: -1

#### 2026-11-22

- [PR #22785](https://github.com/vllm-project/vllm-ascend/pull/22785) 进行中
  - 中文：[Performance][Engram] 在 Atlas A2 预填充中限制 Host-UVA 查找网格
  - 原文：[Performance][Engram] Cap the Host-UVA lookup grid on Atlas A2 prefill
  - 说明：新增 an opt-in vector-core budget for DeepSeek V4.1 Flash Host-UVA Engram lookup on Atlas A2. The MRV2 Engram state passes the budget for eager, 预填充-only batches in colocated 服务 without a KV transfer 配置 and on dedicated P
- [PR #22782](https://github.com/vllm-project/vllm-ascend/pull/22782) 进行中
  - 中文：[Performance][Model] 融合 DeepSeek V4.1 Long KV writes on A2
  - 原文：[Performance][Model] Fuse DeepSeek V4.1 Long KV writes on A2
  - 说明：融合 RMSNorm, 交错 partial RoPE, and BF16 paged Long KV writes for DeepSeek V4.1 pure 解码 on Atlas A2. C1 runs the epilogue after its projection. C2 runs it inside token-aligned 池化 for completed pairs. Both paths emit the unr

#### 2026-11-20

- [PR #22521](https://github.com/vllm-project/vllm-ascend/pull/22521) 已合并
  - 中文：[BugFix] 修复 Ascend 上 DeepSeek V4.1 Engram 加载后的兼容性问题
  - 原文：[BugFix] Fix DeepSeek V4.1 Engram post-load compatibility on Ascend
  - 说明：Recent vLLM versions invoke process 权重 after 加载() on child modules at the end of a load or reload. DeepSeek V4.1's Ascend Engram embedding inherits a GPU peer-table finalizer that reads peer rows , which the Ascend constructor nev
- [PR #22655](https://github.com/vllm-project/vllm-ascend/pull/22655) 进行中
  - 中文：[Performance][Ops] 为未旋转的检查点启用A2/A3上的融合engram_gate
  - 原文：[Performance][Ops] Enable fused engram_gate on A2/A3 for unrotated checkpoints
  - 说明：启用 the 融合 engram gate triton 内核 ( ENGRAM UNROTATED GATE ) on A2/A3, so 910B unrotated DeepSeek V4.1 Engram 检查点 take the 融合 path instead of the bare FP32 fallback. Background DeepSeek V4.1 Engram is an n-gram 显存 bra
- [PR #22591](https://github.com/vllm-project/vllm-ascend/pull/22591) 已合并
  - 中文：[BugFix][v0.32.0rc] 在有边界的回放中保留 DeepSeek-V4.1 MoE 光标
  - 原文：[BugFix][v0.32.0rc] Preserve the DeepSeek-V4.1 MoE cursor during bounded replay
  - 说明：Backport of 22420 to releases/v0.32.0rc . On single-node Ascend A5 服务 with 预填充 and 解码 together, DeepSeek-V4.1-Flash GSM8K 精度 rose from 75.22% to 97.38% (+22.16 percentage points) across three rounds among completed answer
- [PR #19284](https://github.com/vllm-project/vllm-ascend/pull/19284) 已合并
  - 中文：[Feature][模型] 启用 DeepSeek V4.1 MRV2 PP，可任意划分层
  - 原文：[Feature][Model] Enable DeepSeek V4.1 MRV2 PP with arbitrary layer partitions
  - 说明：启用 experimental DeepSeek V4.1 pipeline parallelism on Model Runner V2 with arbitrary contiguous, nonempty layer partitions. For example, with 23,17 , the second stage still consumes KV/index data produced by layer 20, as well as 共享
- [Issue #22642](https://github.com/vllm-project/vllm-ascend/issues/22642) 进行中
  - 中文：[Bug]：4机A5，0.32.0RC1，3P1D+mmc，deepseek-V4.1-flash-1017，650E机器，池化拉起初始化失败报错Assert InitTransManager() == BM_OK，Failed to init trans manager。
  - 原文：[Bug]: 4机A5,0.32.0RC1,3P1D+mmc，deepseek-V4.1-flash-1017,650E机器，池化拉起初始化失败报错Assert InitTransManager() == BM_OK, Failed to init trans manager.
- [PR #22500](https://github.com/vllm-project/vllm-ascend/pull/22500) 已合并
  - 中文：[BugFix][v0.32.0rc] 反向移植 V4.1 DSpark 层捕获修复（#22122）
  - 原文：[BugFix][v0.32.0rc] Backport V4.1 DSpark layer capture fix (#22122)
  - 说明：Backport 22122 ( f29d21cdd82007d04b6fbf86778a538ec31e1a4a ) to releases/v0.32.0rc . DeepSeek V4.1 DSpark's MRV2 resolver preserves the 检查点's zero-based target layer IDs, but the target model compared them against layer idx + 1 . For
- [PR #22632](https://github.com/vllm-project/vllm-ascend/pull/22632) 进行中
  - 中文：[Performance] 为 DeepSeek V4.1 解码器重放元数据使用异步 H2D 副本
  - 原文：[Performance] use async H2D copies for DeepSeek V4.1 decoder replay metadata
  - 说明：Use async tensor h2d for the global replay row indices and query-start offsets in DecoderReplayState. build replay pcp context() . When SWA bounded replay compacts a PCP 预填充 batch, the existing CPU-to-NPU 拷贝 can make the host wait f
- [PR #22487](https://github.com/vllm-project/vllm-ascend/pull/22487) 已合并
  - 中文：[BugFix][模型][v0.32.0rc] 跳过 DSpark 的未使用 DeepSeek V4.1 HC 缓冲区
  - 原文：[BugFix][Model][v0.32.0rc] Skip unused DeepSeek V4.1 HC buffer for DSpark
  - 说明：DeepSeek V4.1 currently uses use eagle() to decide whether to allocate the full HC hidden-state buffer. That predicate includes DSpark, even though DSpark consumes the selected auxiliary hidden states through its own storage. 服务 with D
- [PR #22485](https://github.com/vllm-project/vllm-ascend/pull/22485) 已合并
  - 中文：[BugFix][模型] 跳过 DSpark 未使用的 DeepSeek V4.1 HC 缓冲区
  - 原文：[BugFix][Model] Skip unused DeepSeek V4.1 HC buffer for DSpark
  - 说明：DeepSeek V4.1 currently uses use eagle() to decide whether to allocate the full HC hidden-state buffer. That predicate includes DSpark, even though DSpark consumes the selected auxiliary hidden states through its own storage. 服务 with D
- [PR #22624](https://github.com/vllm-project/vllm-ascend/pull/22624) 草稿
  - 中文：[Refactor]对 DeepSeek V4.1 使用上游 KV 规划
  - 原文：[Refactor]use upstream KV planning for DeepSeek V4.1
  - 说明：Delegate V4.1 grouping, placement and capacity accounting to upstream vLLM with main128/SWA32 pages. Keep Ascend component views, strided 压缩器 rings and complete-page Mooncake transfers without extending upstream 缓存 descriptors. Va
- [PR #21825](https://github.com/vllm-project/vllm-ascend/pull/21825) 已合并
  - 中文：[Performance] 保持V4.1压缩机批次范围动态
  - 原文：[Performance] Keep V4.1 Compressor batch extents dynamic
  - 说明：Changing request count or allocated 缓存 pages should not specialize 压缩器 池化/state-更新 内核 when layout and math stay the same. Keep request/slot/page extents as 运行时 scalars and explicitly 禁用 scalar specialization
- [PR #22609](https://github.com/vllm-project/vllm-ascend/pull/22609) 进行中
  - 中文：[Feature][DeepSeek] 使用主机 VMM 卸载 DeepSeek V4.1 输入嵌入
  - 原文：[Feature][DeepSeek] Offload DeepSeek V4.1 input embeddings with Host VMM
  - 说明：DeepSeek V4.1 keeps its BF16 input vocabulary tables in HBM. Each lookup gathers only the rows for the current token IDs. This change lets the target and an optional DSpark draft read those rows from rank-local pinned host 显存 using the
- [Issue #22596](https://github.com/vllm-project/vllm-ascend/issues/22596) 进行中
  - 中文：[Bug]：在 Ascend 950DT 上为 DeepSeek-V4.1-Flash 进行 FULL_DECODE_ONLY ACL 图重放时，QuantSparseLightningIndexer（MIX 内核）发生陷阱
  - 原文：[Bug]: QuantSparseLightningIndexer (MIX kernel) traps under FULL_DECODE_ONLY ACL Graph replay for DeepSeek-V4.1-Flash on Ascend 950DT
- [PR #22595](https://github.com/vllm-project/vllm-ascend/pull/22595) 进行中
  - 中文：[Feature] 启用 A2 MegaMoe 和环境驱动的性能分析
  - 原文：[Feature] Enable A2 MegaMoe and env-driven profiling
  - 说明：Enables the validated A2 (910B) MegaMoe path for DeepSeek V4.1 Flash 预填充 and adds an environment-based profiling hook: - Adds the CANN MEGAMOE capability to the A2 hardware profile and a dedicated A2 eligibility predicate for the valida
- [PR #22335](https://github.com/vllm-project/vllm-ascend/pull/22335) 已合并
  - 中文：[BugFix][v0.32.0rc][内核] 修复有界重放期间的 A5 SWA 索引
  - 原文：[BugFix][v0.32.0rc][Kernel] Fix A5 SWA indices during bounded replay
  - 说明：Backports 21952 ( de69e8170e ) to releases/v0.32.0rc . After a DeepSeek V4.1 前缀-缓存 hit on A5, QSMLA reads the first N explicit sliding-window KV indices. During bounded replay, the release branch reduces N while the first index still
- [Issue #22583](https://github.com/vllm-project/vllm-ascend/issues/22583) 进行中
  - 中文：[Bug][Docs]：examples/external_online_dp/launch_online_dp.py 不支持 DeepSeek-V4.1-Flash A2 PD 部署使用的 --pcp-size
  - 原文：[Bug][Docs]: examples/external_online_dp/launch_online_dp.py does not support --pcp-size used by DeepSeek-V4.1-Flash A2 PD deployment
  - 说明：环境 - vLLM Ascend: v0.30.0（已在真实环境验证） - 硬件: Atlas A2（8 NPU/节点，PD 1P1D） - 模型: DeepSeek-V4.1-Flash - 参考文档: DeepSeek-V4.1-Flash 教程 5.2.2 A2 系列（latest） - 示例代码: 问题描述 当前 latest 文档中的 A2 PD 配置为 预填充 DP2/TP1/PCP4、解码 DP8/TP1，启动命令包含 --pcp-size ：
- [PR #22569](https://github.com/vllm-project/vllm-ascend/pull/22569) 草稿
  - 中文：[Performance] 在 Atlas A3 上融合 DeepSeek-V4.1 MLA 前导模块
  - 原文：[Performance] Fuse the DeepSeek-V4.1 MLA prologue on Atlas A3
  - 说明：Ports the A3 host-direct 融合 MLA prologue from 22431 (release branch) to main. The Q and KV paths follow FlashInfer-Ascend 2: 融合 projections, RMSNorm, dynamic INT8 Q activation 量化, Q projection, and partial RoPE. The operator
- [PR #22044](https://github.com/vllm-project/vllm-ascend/pull/22044) 已合并
  - 中文：[CI] 切换 DeepSeek-V4.1-Flash A3 PD 夜间用例 to W4A8
  - 原文：[CI] Switch DeepSeek-V4.1-Flash A3 PD nightly case to W4A8
  - 说明：The current DeepSeek-V4.1-Flash-w8a8-PD-MRV2 夜间用例 still runs an older 服务 layout ( 预填充 DP2 × TP2 × PCP4 , 解码 DP8 × TP2 , MooncakeConnectorV2 with explicit engine id , no SWA bounded replay). Neither the W4A8 nor the W8A8
- [Issue #22555](https://github.com/vllm-project/vllm-ascend/issues/22555) 进行中
  - 中文：[Bug]：在禁用 PP 的 Ascend 950 上，HYBM NOTIFY_WAIT (107020) 中的 P 端 Memcache 分层 KV 复制超时
  - 原文：[Bug]: P-side Memcache layerwise KV copies time out in HYBM NOTIFY_WAIT (107020) on Ascend 950 with PP disabled
  - 说明：Summary With DeepSeek V4.1 Flash and P-side Memcache layerwise 池化 over device uboe , a multi-rank KV copy can wait 60 seconds for a device notification and fail the request or stop the 预填充 engine. We reproduced the write failure wi
- [PR #21244](https://github.com/vllm-project/vllm-ascend/pull/21244) 已关闭
  - 中文：[Performance][MRV2] 重用 V4.1 SWA 回放可见长度
  - 原文：[Performance][MRV2] Reuse V4.1 SWA replay visible lengths
  - 说明：DeepSeek V4.1 bounded replay rebuilds the same per-token SWA 可见 lengths for multiple SWA groups. Reuse the result in the existing batch-local common v41 batch 元数据 dictionary, reducing 20 identical group computations to one. For re

#### 2026-11-19

- [PR #22528](https://github.com/vllm-project/vllm-ascend/pull/22528) 进行中
  - 中文：[Feature][Engram] 在本地 Ascend A5 实例之间共享 MXFP8 Engram 表
  - 原文：[Feature][Engram] Share MXFP8 Engram tables across local Ascend A5 instances
  - 说明：Adds opt-in node-local Engram sharing for independently launched DeepSeek-V4.1-Flash instances on the same Ascend A5 host. Each instance currently needs its own host backing for the MXFP8 table, even when its workers share 显存 within the
- [PR #20508](https://github.com/vllm-project/vllm-ascend/pull/20508) 已合并
  - 中文：[BugFix][Performance] 根据重播 KV 可视性制定 A5 MLA 计划
  - 原文：[BugFix][Performance] Prepare A5 MLA plans from replay KV visibility
  - 说明：A5 MLA planning must use the KV rows 可见 to the current request. Planning from 缓存 capacity or an unclipped compressed length can produce an incorrect plan and repeat 元数据 work across 缓存 groups. Prepare persistent plans per com
- [PR #22511](https://github.com/vllm-project/vllm-ascend/pull/22511) 进行中
  - 中文：[Feat][v0.32.0rc] 启用 CANN MegaMoe for DeepSeek-V4.1-Flash W4A8 预填充 on A2
  - 原文：[Feat][v0.32.0rc] Enable CANN MegaMoe for DeepSeek-V4.1-Flash W4A8 prefill on A2
  - 说明：What this PR does On A2 (910B) the MegaMoe route was unreachable: the hardware profile never advertised CANN MEGAMOE , so use cann megamoe() was always false there and routed experts kept falling back to the ordinary MC2/GMM comm path regar
- [PR #22509](https://github.com/vllm-project/vllm-ascend/pull/22509) 进行中
  - 中文：[Feature][MoE] 通过 enable_fused_mc2=2 在 910B3 W4A8 上支持 DeepSeek V4.1 A2 prefill MegaMoE
  - 原文：[Feature][MoE] Support DeepSeek V4.1 A2 prefill MegaMoE on 910B3 W4A8 via enable_fused_mc2=2
  - 说明：Replaces 22313: the head fork was deleted and recreated (new repository ID), so the original pull request could not be reopened. This PR carries the same branch plus an additional cpu-ut fixture 修复 (A3 hardware-profile mock in the ascend c
- [PR #22502](https://github.com/vllm-project/vllm-ascend/pull/22502) 进行中
  - 中文：[Feature][PCP] Opt-in owner-sharded KV 缓存 for DeepSeek V4.1 Flash on A3 (layer 1/2)
  - 原文：[Feature][PCP] Opt-in owner-sharded KV cache for DeepSeek V4.1 Flash on A3 (layer 1/2)
  - 说明：[Misc] Revision 更新 (2026-11-23): lineage reconciled, layer 1 of 2 This revision reconciles the two owner-KV lineages without rewriting published history: - Published head: 30416de31 ( Apply ruff format on top of 6b7ee9f83 ). - Staging/p
- [PR #21852](https://github.com/vllm-project/vllm-ascend/pull/21852) 已合并
  - 中文：[Doc][配方] 为 DeepSeek-V4.1-Flash Overlay 添加 Ascend 910B（Atlas 800I A2）W4A8 PD 支持
  - 原文：[Doc][Recipe] add Ascend 910B (Atlas 800I A2) W4A8 PD support to DeepSeek-V4.1-Flash overlay
  - 说明：Adds a deepseek-ai/DeepSeek-V4.1-Flash overlay with validated Ascend 910B (Atlas 800I A2 / 910B4) 支持 for the W4A8 检查点 in 预填充/解码 disaggregation, expressed with the generic PD pools introduced in 1226. Why: 1M-context W4A8
- [PR #22490](https://github.com/vllm-project/vllm-ascend/pull/22490) 进行中
  - 中文：修复（记忆痕迹）：在二级睡眠中保留主机卸载的表
  - 原文：fix(engram): keep the host-offloaded tables across a level-2 sleep
  - 说明：Backport of 18491 to the release branch. With --engram-配置 {"cpu 卸载": true} the DeepSeek-V4.1 Engram tables live in registered host 显存 and the gather 内核 reads them over UVA, but the per-chunk device address table ( ptrs ) wa
- [PR #22486](https://github.com/vllm-project/vllm-ascend/pull/22486) 进行中
  - 中文：[BugFix][模型][v0.30.0] 跳过 DSpark 的未使用 DeepSeek V4.1 HC 缓冲区
  - 原文：[BugFix][Model][v0.30.0] Skip unused DeepSeek V4.1 HC buffer for DSpark
  - 说明：DeepSeek V4.1 currently uses use eagle() to decide whether to allocate the full HC hidden-state buffer. That predicate includes DSpark, even though DSpark consumes the selected auxiliary hidden states through its own storage. 服务 with D
- [PR #22470](https://github.com/vllm-project/vllm-ascend/pull/22470) 进行中
  - 中文：[Performance] 添加选择加入 DeepSeek V4.1 目标元数据重叠（A3）
  - 原文：[Performance] Add opt-in DeepSeek V4.1 target metadata overlap on A3
  - 说明：DeepSeek V4.1 on A3 prepares SAS and QLI device 元数据 before model execution. This adds an opt-in Model Runner V2 adapter that submits those producers on the existing worker-owned 元数据 stream, allowing 重叠 with independent model
- [PR #22465](https://github.com/vllm-project/vllm-ascend/pull/22465) 草稿
  - 中文：[BugFix][模型] DeepSeek V4.1 的 Wire A3 QLI 候选长度和 QSLI 元数据
  - 原文：[BugFix][Model] Wire A3 QLI candidate lengths and QSLI metadata for DeepSeek V4.1
  - 说明：Complete the DeepSeek V4.1 candidate-driven QLI path on A3, paired with 21394. The source layer's per-row candidate lengths were discarded, and consumers reused ordinary QLI 元数据 even though QSLI schedules candidate tiles. Consumers now
- [Issue #22452](https://github.com/vllm-project/vllm-ascend/issues/22452) 进行中
  - 中文：[Bug]：AscendStore 同步月饼前缀命中可以恢复清零的 KV 页面，并在 A2 上产生错误答案
  - 原文：[Bug]: AscendStore synchronous Mooncake prefix hits can restore zeroed KV pages and produce wrong answers on A2
  - 说明：Environment Ascend A2, DeepSeek-V4.1-Flash (W4A8), 分离式预填充/解码. Reproduced on a downstream v0.32 build with Model Runner V2, 预填充 DP2/PCP8, 解码 DP16, local 前缀缓存 disabled on both, and 预填充 SWA bounded repl
- [PR #22384](https://github.com/vllm-project/vllm-ascend/pull/22384) 已合并
  - 中文：[Test] 修复双向推送断言和 C2 缓存夹具
  - 原文：[Test] Fix bilateral Push assertions and C2 cache fixture
  - 说明：修复 two CPU UT issues: intermittent bilateral Push completion assertions and the DeepSeek V4.1 C2 launch-bounds 缓存 fixture. Push workers send DONE notifications concurrently. wait for save() waits for those notifications, but Mock.call c
- [PR #22428](https://github.com/vllm-project/vllm-ascend/pull/22428) 进行中
  - 中文：[CI] Validate DeepSeek V4.1 Flash W4A8 PD 夜间 with 预填充 DP4
  - 原文：[CI] Validate DeepSeek V4.1 Flash W4A8 PD nightly with prefill DP4
  - 说明：This PR is for a parallel A3 夜间 validation of DeepSeek-V4.1-Flash W4A8 PD-MRV2. It starts from 22044 at b5b520e8 and uses a separate branch. - Run 预填充 as DP4 × TP2 × PCP2, with four local DP ranks on the existing 16-NPU node. Match
- [PR #22380](https://github.com/vllm-project/vllm-ascend/pull/22380) 已合并
  - 中文：[Bugfix][Test] 修复 DeepSeek V4.1 压缩器和 DFlash PP 嵌入夹具
  - 原文：[Bugfix][Test] Fix DeepSeek V4.1 compressor and DFlash PP embedding fixtures
  - 说明：修复 some ut failures: - The V4.1 压缩器 fixture now passes the 缓存 tensor directly, matching the MRV2 binding contract. introduced by 21083 and 21137 . - The DFlash PP test now mocks lmhead tp 启用 in quarot utils, where the rotatio
- [PR #22411](https://github.com/vllm-project/vllm-ascend/pull/22411) 进行中
  - 中文：[Doc][BugFix][v0.32.0rc] 从 DeepSeek-V4.1-Flash 指南中移除仅限 A2 的 enable_fused_mc2
  - 原文：[Doc][BugFix][v0.32.0rc] Remove A2-only enable_fused_mc2 from DeepSeek-V4.1-Flash guide
  - 说明：Fixes 21804. The DeepSeek-V4.1-Flash tutorial sets "启用 融合 mc2":1 in the A2 (910B) 1P1D 预填充 command (5.2.2.2) and in the A2 Mooncake 预填充 command (5.4.2). A2 does not 支持 the 融合 MC2 path: - A2's hardware profile uses MoE
- [PR #22410](https://github.com/vllm-project/vllm-ascend/pull/22410) 进行中
  - 中文：[Doc][BugFix] 从 DeepSeek-V4.1-Flash 指南中移除仅限 A2 的 enable_fused_mc2
  - 原文：[Doc][BugFix] Remove A2-only enable_fused_mc2 from DeepSeek-V4.1-Flash guide
  - 说明：Fixes 21804. The DeepSeek-V4.1-Flash tutorial sets "启用 融合 mc2":1 in the A2 (910B) 1P1D 预填充 command (5.2.2.2) and in the A2 Mooncake 预填充 command (5.4.2). A2 does not 支持 the 融合 MC2 path: - A2's hardware profile uses MoE
- [PR #22016](https://github.com/vllm-project/vllm-ascend/pull/22016) 已关闭
  - 中文：feat(moe): 新增 DeepSeek V4.1 A2 预填充 MegaMoE
  - 原文：feat(moe): add DeepSeek V4.1 A2 prefill MegaMoE
  - 说明：启用 opt-in P-only eager MegaMoE for W4A8 DP2/TP1/PCP8 with coordinated EP16 phase selection, ordinary draft/fallback 权重, padding masks and safe receive capacity. 新增 配置 docs, a release fragment, CPU 回退 coverage an
- [PR #22398](https://github.com/vllm-project/vllm-ascend/pull/22398) 草稿
  - 中文：[Feature][KVCache] 新增 DeepSeek V4.1 request-state pools for MRV2
  - 原文：[Feature][KVCache] Add DeepSeek V4.1 request-state pools for MRV2
  - 说明：Implements RFC 21324 for DeepSeek V4.1 Flash on Model Runner V2. Historical KV and 稀疏 indices grow with context length. Sliding-window 注意力 (SWA) and 压缩器 state each need bounded storage per active request. Separate pools let
- [Issue #22393](https://github.com/vllm-project/vllm-ascend/issues/22393) 进行中
  - 中文：[Doc]：`/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4.1-Flash.html` 的反馈
  - 原文：[Doc]: Feedback for `/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4.1-Flash.html`
  - 说明：📚 The doc issue A2——0.32.rc———deepseekv4.1f—— 两个角色都将 启用 flashcomm1 设置为 false；在 预填充 上这是 与 SWA bounded replay 兼容所必需的。预填充 启用 启用 融合 mc2 和 启用 共享专家 dp；解码 则启用 multistream 重叠 共享专家。 在30版本上推荐的参数是"ena
- [PR #21137](https://github.com/vllm-project/vllm-ascend/pull/21137) 已合并
  - 中文：[Feature] 新增 Dspark adaptive verification for Deepseek-v4.1
  - 原文：[Feature] add Dspark adaptive verification for Deepseek-v4.1
  - 说明：启用 DSpark adaptive verification for DeepSeek-V4.1-Flash on Ascend Model Runner V2, reusing vLLM’s common budget allocator and sampling flow. - 支持 bounded variable-length FULL 解码 graphs and preserve verification query-width boun

#### 2026-11-18

- [Issue #19721](https://github.com/vllm-project/vllm-ascend/issues/19721) 已关闭
  - 中文：[Bug] Mooncake KV 缓存 Pool fails to 初始化 on A2/910B4: Host 显存 registration errno 12
  - 原文：[Bug]: Mooncake KV Cache Pool fails to initialize on A2/910B4: Host memory registration errno 12
  - 说明：Failure: Mooncake KV 缓存 Pool cannot 初始化 When starting a four-node Ascend 910B4 PD deployment of DeepSeek-V4.1-Flash-1017-w8a8, the model 权重 and Engram CPU 卸载 load successfully, but the Mooncake-backed external KV 缓存 P
- [PR #22341](https://github.com/vllm-project/vllm-ascend/pull/22341) 草稿
  - 中文：[Feature][规格解码] 为 DeepSeek V4.1 添加 HCCL 批量分片 DSpark 采样
  - 原文：[Feature][Spec Decode] Add HCCL batch-sharded DSpark sampling for DeepSeek V4.1
  - 说明：This PR adds an experimental, opt-in HCCL-based request-sharded draft-sampling path for DeepSeek V4.1 DSpark on Ascend NPU with Model Runner V2 . It builds on vLLM's existing batch-sharded sampling 支持 for target-side logits and extends
- [PR #22331](https://github.com/vllm-project/vllm-ascend/pull/22331) 进行中
  - 中文：[Performance] 优化 DeepSeek V4.1 PCP C2 packing
  - 原文：[Performance] Optimize DeepSeek V4.1 PCP C2 packing
  - 说明：DeepSeek V4.1 PCP 缓存 更新 allocate temporary tensors for padding, All-Gather output, and row restoration on repeated calls. The C2 exchange path also concatenates the complete KV and gate-score projections before selecting and copying
- [PR #21623](https://github.com/vllm-project/vllm-ascend/pull/21623) 已合并
  - 中文：[Feature][Engram] 新增 local host VMM for 共享 A3 tables
  - 原文：[Feature][Engram] Add local host VMM for shared A3 tables
  - 说明：On A3 with DeepSeek-V4.1 Flash, TP1/DP16 and 共享 CPU-offloaded Engram, registering the second table's scales can fail with aclrtHostRegisterV2 error 207001. Correlated device logs show remap pfn range returning -ENOMEM ; the exhausted de
- [PR #22313](https://github.com/vllm-project/vllm-ascend/pull/22313) 进行中
  - 中文：[Feature][MoE] 通过 enable_fused_mc2=2 在 910B3 W4A8 上支持 DeepSeek V4.1 A2 prefill MegaMoE
  - 原文：[Feature][MoE] Support DeepSeek V4.1 A2 prefill MegaMoE on 910B3 W4A8 via enable_fused_mc2=2
  - 说明：Enables the CANN MegaMoe operator for DeepSeek-V4.1-Flash W4A8 预填充 on A2 (910B3), reusing the existing A3/A5 启用 融合 mc2=2 enablement chain instead of a separate opt-in backend. PR 22243 explores the alternative of a dedicated a2 m
- [Issue #22308](https://github.com/vllm-project/vllm-ascend/issues/22308) 进行中
  - 中文：[Feature]：为跨独立 A5 实例的共享 MXFP8 Engram 表添加节点本地直接 UVA
  - 原文：[Feature]: Add node-local direct UVA for shared MXFP8 Engram tables across independent A5 instances
  - 说明：We run four independently launched DeepSeek-V4.1-Flash 预填充 instances on one Ascend A5 host, each with DP2 × PCP2 × TP1. With cpu 卸载=true and dp 共享 显存=true , workers within each instance share a host Engram table. Each indep
- [Issue #22306](https://github.com/vllm-project/vllm-ascend/issues/22306) 进行中
  - 中文：[Bug][A5] 共享 Engram cold-start tail in aclrtHostRegisterV2 with 4 KiB-backed tmpfs
  - 原文：[Bug][A5] Shared Engram cold-start tail in aclrtHostRegisterV2 with 4 KiB-backed tmpfs
  - 说明：Problem During a 16-device DeepSeek-V4.1-Flash 1017 2P2D cold start on Ascend 950PR, the four ranks of one 解码 replica took 5,302.8–5,503.8 seconds to register the second 共享 Engram codes table. The longest was 91 minutes 44 seconds f
- [PR #22105](https://github.com/vllm-project/vllm-ascend/pull/22105) 已关闭
  - 中文：[BugFix] 启用 layerwise KV save hooks for DeepSeek V4.1
  - 原文：[BugFix] Enable layerwise KV save hooks for DeepSeek V4.1
  - 说明：DeepSeek V4.1 executes 注意力 through its dedicated dsa v41 forward custom operator. This path does not reach the layerwise KV save hook used by the existing DSA/MLA implementations, so a connector can only discover these caches through
- [PR #22261](https://github.com/vllm-project/vllm-ascend/pull/22261) 进行中
  - 中文：[Feature] 启用 DeepSeek V4.1 DSpark adaptive verification with PCP on MRV2
  - 原文：[Feature] Enable DeepSeek V4.1 DSpark adaptive verification with PCP on MRV2
  - 说明：Enables DeepSeek V4.1 DSpark adaptive verification with PCP 1 on the Ascend V2 model runner. Adaptive verification changes per-request token counts after scheduling. This PR makes PCP partitioning use the admitted query boundaries, synchron
- [PR #22256](https://github.com/vllm-project/vllm-ascend/pull/22256) 进行中
  - 中文：[Feature][KV 池] 为 DeepSeek V4.1 共享源 KV 缓存启用 Mooncake 分层池化
  - 原文：[Feature][KV Pool] Enable Mooncake layerwise pooling for DeepSeek V4.1 shared-source KV caches
  - 说明：DeepSeek V4.1 uses a CED architecture with 共享 long-range KV sources. The existing 共享-source callbacks and layer scheduling 支持 the Memcache GVA path, while Mooncake's block-key layerwise path also needs to participate in those c
- [PR #22243](https://github.com/vllm-project/vllm-ascend/pull/22243) 进行中
  - 中文：[Feature][MoE] 支持 DeepSeek V4.1 A2 预填充 MegaMoE on 910B3 W4A8
  - 原文：[Feature][MoE] Support DeepSeek V4.1 A2 prefill MegaMoE on 910B3 W4A8
  - 说明：Enables the CANN MegaMoe operator for DeepSeek-V4.1-Flash W4A8 预填充 on A2 (910B3), reusing the existing A3/A5 启用 融合 mc2=2 enablement chain instead of a separate opt-in backend. An earlier revision of this PR introduced a dedicated
- [PR #22234](https://github.com/vllm-project/vllm-ascend/pull/22234) 草稿
  - 中文：[Doc][配方] 添加 deepseek-ai/DeepSeek-V4.1-Flash Ascend 配方覆盖
  - 原文：[Doc][Recipe] Add deepseek-ai/DeepSeek-V4.1-Flash Ascend recipe overlay
  - 说明：新增 recipes/overlays/deepseek-ai/DeepSeek-V4.1-Flash.yaml with three Ascend variants (A3 W4A8, A2 W4A8, 950DT MXFP) and four presets: A3 single-node TP4/DP4, A2 two-node TP8/DP2/EP16, 950DT single-node TP1/DP8/EP8, and an opt-in 950DT 1P1D

#### 2026-11-17

- [PR #21949](https://github.com/vllm-project/vllm-ascend/pull/21949) 已合并
  - 中文：[Feature][KV Pool] Reuse GVA layerwise transfer for DS4.1 共享 KV
  - 原文：[Feature][KV Pool] Reuse GVA layerwise transfer for DS4.1 shared KV
  - 说明：DeepSeek V4.1 stores 共享 KV only at selected source layers. Use the existing GVA layerwise worker, task queues, and lifecycle. There is no new cross-layer transfer mode or worker. - Detect 共享 sources from kv source layer ids , retain
- [PR #22122](https://github.com/vllm-project/vllm-ascend/pull/22122) 已合并
  - 中文：[Bugfix] Correct DeepSeek V4.1 DSpark auxiliary layer capture
  - 说明：[37, 38, 39] 修复 auxiliary hidden-state capture for DeepSeek V4.1 DSpark. The MRV2 resolver preserves zero-based 检查点 layer IDs, but the target previously applied a one-based comparison. For example, IDs selected the inputs to layers
- [PR #18491](https://github.com/vllm-project/vllm-ascend/pull/18491) 已合并
  - 中文：[BugFix] 修复 sleep mode bug of deepseekv4.1 and 新增 dsv41 ipc e2e test
  - 原文：[BugFix] fix sleep mode bug of deepseekv4.1 and add dsv41 ipc e2e test
  - 说明：[BugFix] 修复 sleep mode bug of deepseekv4.1 With --engram-配置 {"cpu 卸载": true} the DeepSeek-V4.1 Engram tables live in registered host 显存 and the gather 内核 reads them over UVA. vLLM's layerwise reload — the path a 检查点
- [PR #22142](https://github.com/vllm-project/vllm-ascend/pull/22142) 进行中
  - 中文：[Performance] 在昇腾上融合 DeepSeek V4.1 mHC 边界和重叠系数计算
  - 原文：[Performance] Fuse DeepSeek V4.1 mHC boundaries and overlap coefficient computation on Ascend
  - 说明：On vLLM-Ascend main, the boundary between two DeepSeek V4.1 sublayers runs HcPost , HcPreV3 , and RMSNorm in 序列. HcPreV3 both collapses the four residual streams using the incoming pre mix and computes three new coefficients ( pre , p

#### 2026-11-16

- [PR #21813](https://github.com/vllm-project/vllm-ascend/pull/21813) 已关闭
  - 中文：[Feature][KV Connector][Mooncake] 新增 layerwise and SWA replay for deepseek v4.1 flash
  - 原文：[Feature][KV Connector][Mooncake] Add layerwise and SWA replay for deepseek v4.1 flash
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [PR #22047](https://github.com/vllm-project/vllm-ascend/pull/22047) 进行中
  - 中文：[Bugfix] 修复 DeepSeek V4.1 SWA replay-floor handling on Ascend A5
  - 原文：[Bugfix]Fix DeepSeek V4.1 SWA replay-floor handling on Ascend A5
  - 说明：following , 修复 SWA window indices for DeepSeek V4.1 on Ascend A5 when a 前缀-缓存 hit triggers bounded replay. Apply per-request replay floors while preserving the current token, isolate window 元数据 across SWA 缓存 groups, and clea
- [PR #21129](https://github.com/vllm-project/vllm-ascend/pull/21129) 已关闭
  - 中文：[Feature][Model][v0.32.0rc] 启用 compact SP replay and 修复 compiled replay for DeepSeek V4.1
  - 原文：[Feature][Model][v0.32.0rc] Enable compact SP replay and fix compiled replay for DeepSeek V4.1
  - 说明：SP currently disables DeepSeek V4.1 decoder bounded replay. This change enables the MRV2 path with PCP size 1 by computing an original-to-compact SP plan for each eligible eager 预填充. Each rank selects its locally retained rows before a
- [PR #21993](https://github.com/vllm-project/vllm-ascend/pull/21993) 草稿
  - 中文：[CI] Re-run DeepSeek V4.1 DSpark PCP 夜间 startup test
  - 原文：[CI] Re-run DeepSeek V4.1 DSpark PCP nightly startup test
  - 说明：Temporary CI rerun PR; please do not 合并. Re-run DeepSeek-V4.1-Flash-W8A8-DSpark-PCP on the A3-560T 夜间 runners to check whether the startup/readiness timeout seen in run 43724679824, job 132857240359 recurs. The only change is two co
- [Issue #21818](https://github.com/vllm-project/vllm-ascend/issues/21818) 已关闭
  - 中文：[Bug] DeepSeekv4.1-flash+vLLM v0.30.0 1P1D A2, request return content with gibberish
  - 原文：[Bug]: DeepSeekv4.1-flash+vLLM v0.30.0 1P1D A2, request return content with gibberish
- [Issue #21942](https://github.com/vllm-project/vllm-ascend/issues/21942) 进行中
  - 中文：[Performance] 避免 full-capacity MTP hidden-state 拷贝 when DeepSeek V4.1 runs compiled (mode=3)
  - 原文：[Performance]: Avoid full-capacity MTP hidden-state copies when DeepSeek V4.1 runs compiled (mode=3)
  - 说明：Proposal to 改进 performance With DeepSeek V4.1 + MTP/DSpark and compilation 配置.mode=3 , the model writes its persistent MTP hidden-state buffer with a slice in-place copy inside forward() : The buffer is sized for the 预填充 capaci
- [PR #21923](https://github.com/vllm-project/vllm-ascend/pull/21923) 已关闭
  - 中文：[Doc][配方] 为 DeepSeek-V4.1-Flash Overlay 添加 Ascend 910B（Atlas 800I A2）W4A8 PD 支持
  - 原文：[Doc][Recipe] add Ascend 910B (Atlas 800I A2) W4A8 PD support to DeepSeek-V4.1-Flash overlay
  - 说明：Adds a deepseek-ai/DeepSeek-V4.1-Flash overlay with validated Ascend 910B (Atlas 800I A2 / 910B4) 支持 for the W4A8 检查点 in 预填充/解码 disaggregation, expressed with the generic PD pools introduced in 1226. Why: 1M-context W4A8
- [PR #21922](https://github.com/vllm-project/vllm-ascend/pull/21922) 进行中
  - 中文：[Feature][模型] 为 DeepSeek V4.1 启用紧凑型 SP 重放
  - 原文：[Feature][Model] Enable compact SP replay for DeepSeek V4.1
  - 说明：启用 DeepSeek V4.1 decoder bounded replay with MRV2 序列 parallelism on main. For a 4,096-token 预填充 retaining 128 rows at TP8, the late decoder runs on 16 rows per rank. The CPU planner sweeps retained request intervals and origin

#### 2026-11-14

- [Issue #21884](https://github.com/vllm-project/vllm-ascend/issues/21884) 进行中
  - 中文：[Bug]：Atlas 650E 单机部署 DeepSeek V4.1 Flash 推理时报错 AICore Error
  - 原文：[Bug]: Atlas650E 单机部署DeepSeek V4.1 Flash推理时报错AICore Error
- [PR #21703](https://github.com/vllm-project/vllm-ascend/pull/21703) 已关闭
  - 中文：[BugFix] 允许 DeepSeek V4.1 DSpark MXFP8 main_proj 和 DSA wo_a 布局
  - 原文：[BugFix] Allow DeepSeek V4.1 DSpark MXFP8 main_proj and DSA wo_a layouts
  - 说明：[n local groups, hidden, o lora rank] DeepSeek V4.1 DSpark on a ModelSlim W8A8 MXFP8 检查点 ( quant method: ascend ) built main proj as BF16, so the draft loader failed on main proj.scale . DSA wo a also needs an ND 权重 of for npu tr

#### 2026-11-13

- [PR #20612](https://github.com/vllm-project/vllm-ascend/pull/20612) 已合并
  - 中文：[Feature][Engram] Share A2/A5 host tables across P/D instances via RDMA
  - 说明：Independent DeepSeek V4.1 预填充 and 解码 instances otherwise retain separate host Engram tables. This opt-in A2/A5 backend keeps one immutable table in an owner process and fetches selected rows over HIXL. On A5 it uses the UB endpoint
- [PR #21223](https://github.com/vllm-project/vllm-ascend/pull/21223) 已合并
  - 中文：[CI] 新增 每周 测试用例
  - 原文：[CI] Add Weekly test cases
  - 说明：1、新增 每周 测试用例: A.DeepSeek-V4.1-Flash-W8A8-1M-PD B.MiniMax-M3-w8a8-1M-PD 2、移除 the environment variable ASCEND BUFFER POOL: "4:8". 3、更新 baseline No by running the 测试用例 ---
- [PR #21847](https://github.com/vllm-project/vllm-ascend/pull/21847) 已关闭
  - 中文：[Feature][P/D] Composite KV save boundaries for DeepSeek V4.1 池化 and layerwise push
  - 原文：[Feature][P/D] Composite KV save boundaries for DeepSeek V4.1 pooling and layerwise push
  - 说明：DeepSeek V4.1 needs to run KV 池化 and Mooncake V2 layerwise push in the same AscendMultiConnector , saving each 注意力 layer's finished KV to both backends from one boundary. This PR contains only the pieces that are independent of t
- [PR #21826](https://github.com/vllm-project/vllm-ascend/pull/21826) 草稿
  - 中文：[Performance][Model] Integrate the 融合 DeepSeek V4.1 注意力 epilogue on A5
  - 原文：[Performance][Model] Integrate the fused DeepSeek V4.1 attention epilogue on A5
  - 说明：Integrate the A5 CannBotDSL 注意力 epilogue into V4.1: inverse RoPE and both MX projections write directly to the caller-owned output, including zeroing graph padding. 权重 packing happens once during 加载; forward does not 新增 layo
- [PR #21823](https://github.com/vllm-project/vllm-ascend/pull/21823) 草稿
  - 中文：[Performance][MoE] 每次转发时准备 DeepSeek V4.1 哈希路由输入
  - 原文：[Performance][MoE] Prepare DeepSeek V4.1 hash routing inputs once per forward
  - 说明：Prepare normalized 路由 IDs and the image sentinel mask once per V4.1 target or draft forward and share them across MoE layers. Preserve the original IDs consumed by embedding and Engram. The optional prepared mask passes through 路由
- [PR #21801](https://github.com/vllm-project/vllm-ascend/pull/21801) 已合并
  - 中文：[releases/v0.32.0rc][Doc][Misc] 对齐 DeepSeek V4.1 colocated replay settings (from #21800)
  - 原文：[releases/v0.32.0rc][Doc][Misc] Align DeepSeek V4.1 colocated replay settings (from #21800)
  - 说明：Backport 21800 onto releases/v0.32.0rc . 更新 Section 5.1, Single-Node Colocated Deployment , in the DeepSeek-V4.1-Flash documentation: - Change the 950DT (A5) and A3 examples from --swa-bounded-replay to --no-swa-bounded-replay . - 新增 -
- [PR #21800](https://github.com/vllm-project/vllm-ascend/pull/21800) 已合并
  - 中文：[Doc] 对齐 DeepSeek-V4.1 colocated replay settings
  - 原文：[Doc] Align DeepSeek-V4.1 colocated replay settings
  - 说明：更新 Section 5.1, Single-Node Colocated Deployment , in the DeepSeek-V4.1-Flash documentation: - Change the 950DT (A5) and A3 examples from --swa-bounded-replay to --no-swa-bounded-replay . - 新增 --投机-配置 '{"method":"dspark","
- [PR #20060](https://github.com/vllm-project/vllm-ascend/pull/20060) 已关闭
  - 中文：[Performance][DSpark] Skip redundant context projections for long prefills
  - 说明：Ports the 优化 from vLLM 63710 to the default MRV2 DSpark speculator. For DeepSeek-V4.1 DSpark long prefills, MRV2 selects only the context suffix 必填 by sliding-window 注意力 before hidden-state and context-KV projections.
- [Issue #21804](https://github.com/vllm-project/vllm-ascend/issues/21804) 进行中
  - 中文：[Doc]：`/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4.1-Flash.html` 的反馈
  - 原文：[Doc]: Feedback for `/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4.1-Flash.html`
  - 说明：📚 The doc issue A2系列1p1d pd分离部署中 --additional-配置 参数加了 "启用 融合 mc2":1,意思是在0.32版本中A2也支持这个算子了吗?看了代码目前是不支持的，请问笔误还是什么 <!-- Failed to upload "image.png" -- Suggest a potential alternative/修复 No response
- [PR #21803](https://github.com/vllm-project/vllm-ascend/pull/21803) 进行中
  - 中文：[Doc][模型] DeepSeek-V4.1-Flash：为 A3 添加 hccs:device 资源配置，标记仅限 A2 的 RoCE 变量，同步 scheduler_config 键
  - 原文：[Doc][Model] DeepSeek-V4.1-Flash: add hccs:device resource config for A3, mark A2-only RoCE vars, sync scheduler_config key
  - 说明：Fixes 19881 Related: kvcache-ai/Mooncake 4872, kvcache-ai/Mooncake 4363, kvcache-ai/Mooncake 4892, vllm-project/vllm-ascend 19551 The DeepSeek-V4.1-Flash tutorial (section 5.2, "A3 series") instructs readers to launch on Ascend 910C (A3) wi

#### 2026-11-12

- [Issue #21718](https://github.com/vllm-project/vllm-ascend/issues/21718) 进行中
  - 中文：[Bug] 使用pd分离部署方式在910c机器上部署deepseek-v4.1-flash大模型，1P1D(1机组1P,1机组1D)组网，报错TransferEngine initialization failed with ret_value: -1
  - 原文：[Bug]: 使用pd分离部署方式在910c机器上部署deepseek-v4.1-flash大模型，1P1D(1机组1P,1机组1D)组网，报错TransferEngine initialization failed with ret_value: -1
- [Issue #21704](https://github.com/vllm-project/vllm-ascend/issues/21704) 进行中
  - 中文：[Bug] 910b使用vllm-ascend==0.30.0版本进行2机协同部署deepseek-v4.1-flash w8a8模型，报错call aclnnMoeDistributeDispatchV4 failed, error code is 561002
  - 原文：[Bug]: 910b使用vllm-ascend==0.30.0版本进行2机协同部署deepseek-v4.1-flash w8a8模型，报错call aclnnMoeDistributeDispatchV4 failed, error code is 561002
- [Issue #21684](https://github.com/vllm-project/vllm-ascend/issues/21684) 进行中
  - 中文：[Bug] BF16 target logits change DeepSeek V4.1 DSpark verification on A3
  - 原文：[Bug]: BF16 target logits change DeepSeek V4.1 DSpark verification on A3
  - 说明：DeepSeek-V4.1-Flash-1017 W4A8 on Ascend A3 can reject a DSpark candidate because the target head rounds its logits to BF16 before verification. With the target hidden state, head 权重 and proposed token 修复, preserving FP32 logits chan
- [PR #21659](https://github.com/vllm-project/vllm-ascend/pull/21659) 草稿
  - 中文：[Feature][DeepSeek-V4.1] 启用 A3 元数据 multistream execution
  - 原文：[Feature][DeepSeek-V4.1] Enable A3 metadata multistream execution
  - 说明：变更摘要 (Summary) DeepSeek-V4.1-Flash's MRV2 元数据 stream is currently restricted to the A5 packed-缓存 backend. 启用 the same target-owned execution protocol for A3's native INT8 稀疏 backend. - Select the existing TargetDeviceMetadat
- [PR #21658](https://github.com/vllm-project/vllm-ascend/pull/21658) 进行中
  - 中文：[Performance][DSV4.1] 跨 TP 排名的分片 DeepSeek V4.1 索引器查询行
  - 原文：[Performance][DSV4.1] Shard DeepSeek V4.1 indexer query rows across TP ranks
  - 说明：DeepSeek V4.1 replicates the 索引器 across tensor-parallel ranks. Each rank projects and scores the same query rows against its local copy of Index K. This PR assigns query rows to TP ranks before the 索引器 projections, RoPE, and quantiz
- [PR #21648](https://github.com/vllm-project/vllm-ascend/pull/21648) 进行中
  - 中文：[Doc][BugFix] 修复中文版 DeepSeek-V4.1-Flash 启动器链接 docs
  - 原文：[Doc][BugFix] Fix DeepSeek-V4.1-Flash launcher links in Chinese docs
  - 说明：修复 21597 The Chinese DeepSeek-V4.1-Flash guide links to English heading anchors for the DP launchers, but the translated headings generate different IDs. Clicking these links therefore does not navigate to the launcher scripts. This PR 新增

#### 2026-11-11

- [PR #21628](https://github.com/vllm-project/vllm-ascend/pull/21628) 草稿
  - 中文：[Performance] 重叠 PCP hidden-state all-gather with local Q_a projection for DeepSeek V4.1
  - 原文：[Performance] Overlap PCP hidden-state all-gather with local Q_a projection for DeepSeek V4.1
  - 说明：DeepSeek V4.1 PCP gathers and restores hidden states to 更新 replicated caches. Previously, local Q a projection waited for this gather even though it only consumes rank-local query inputs. This PR launches the hidden-state all-gather asy
- [PR #21625](https://github.com/vllm-project/vllm-ascend/pull/21625) 进行中
  - 中文：[Performance] Fuse DeepSeek V4.1 索引器 K 缓存写入和 C2 RMSNorm
  - 原文：[Performance] Fuse DeepSeek V4.1 indexer K cache writes and C2 RMSNorm
  - 说明：DeepSeek V4.1 currently publishes 索引器 K through separate RMSNorm, partial RoPE, dynamic INT8 量化, and K/scale 缓存 scatter operations. Its ratio-2 压缩器 also normalizes pooled output in a separate operation. These interme
- [PR #21621](https://github.com/vllm-project/vllm-ascend/pull/21621) 进行中
  - 中文：[BugFix][DSpark][EPLB] 修复 V4.1 draft expert 加载 and registration
  - 原文：[BugFix][DSpark][EPLB] Fix V4.1 draft expert loading and registration
  - 说明：DeepSeek V4.1 DSpark has two EPLB integration bugs: 1. Draft MoE discovery does not set num moe layers , so MRv2 EPLB cannot reliably register the draft model. 2. The 检查点 loader builds its expert mapping with zero redundant experts e
- [Issue #21608](https://github.com/vllm-project/vllm-ascend/issues/21608) 进行中
  - 中文：[Bug][EPLB] DeepSeek V4.1 DSpark misses draft MoE registration and redundant expert mapping
  - 说明：Description DeepSeek V4.1 DSpark does not register its draft MoE layers for EPLB, and its 检查点 loader builds the expert mapping with zero redundant experts even when the physical layout has replicas. In vllm ascend/models/deepseek v41
- [PR #21477](https://github.com/vllm-project/vllm-ascend/pull/21477) 已合并
  - 中文：[Doc] 启用 SWA bounded replay for A5 V4.1 colocated deployment
  - 原文：[Doc] Enable SWA bounded replay for A5 V4.1 colocated deployment
  - 说明：The 950DT (A5) single-node colocated DeepSeek-V4.1-Flash example omits --swa-bounded-replay . 新增 this option so the documented deployment explicitly enables SWA bounded replay. No. Documentati
- [PR #21478](https://github.com/vllm-project/vllm-ascend/pull/21478) 已合并
  - 中文：[Doc][v0.32.0rc] 启用 SWA bounded replay for A5 V4.1 colocated deployment
  - 原文：[Doc][v0.32.0rc] Enable SWA bounded replay for A5 V4.1 colocated deployment
  - 说明：The 950DT (A5) single-node colocated DeepSeek-V4.1-Flash example omits --swa-bounded-replay . 新增 this option so the documented deployment explicitly enables SWA bounded replay. No. Documentati
- [Issue #21597](https://github.com/vllm-project/vllm-ascend/issues/21597) 进行中
  - 中文：[Doc]：`/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4.1-Flash.html` 的反馈
  - 原文：[Doc]: Feedback for `/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4.1-Flash.html`
  - 说明：📚 The doc issue The section <img width="1370" height="346" alt="image" src=" / click the link，cannot get the new launch online dp.py file content. Suggest a potential alternative/修复 No response
- [PR #21581](https://github.com/vllm-project/vllm-ascend/pull/21581) 草稿
  - 中文：[Performance][DSpark] 融合 V4.1 context KV preparation across draft layers
  - 原文：[Performance][DSpark] Fuse V4.1 context KV preparation across draft layers
  - 说明：DeepSeek V4.1 DSpark already 合并 the context WKV projection across draft layers, but the projected KV still goes through per-layer RMSNorm, partial RoPE, and paged SWA 缓存 writes. This PR fuses that post-WKV work for 2–4 eligible draft
- [PR #21567](https://github.com/vllm-project/vllm-ascend/pull/21567) 进行中
  - 中文：修复 Engram host registration on CANN driver 26.1.1
  - 原文：Fix Engram host registration on CANN driver 26.1.1
  - 说明：What this PR does DeepSeek V4.1 (an Engram model) fails to start on CANN driver 26.1.1: the single-shot aclrtHostRegisterV2 of the full Engram host table (~91.5 GiB) exceeds the driver's new per-call cap (~5.8 GiB) and returns rc=207001. Th

#### 2026-11-10

- [PR #21483](https://github.com/vllm-project/vllm-ascend/pull/21483) 进行中
  - 中文：[Performance] 将 DSpark SWA 草稿索引直接写入持久缓冲区
  - 原文：[Performance] Write DSpark SWA draft indices straight into persistent buffers
  - 说明：The DeepSeek-V4.1 draft path (DSpark, 投机解码) rebuilds its non-causal SWA 稀疏 indices on every 解码 step . The current implementation does this in two stages: 1. build dspark swa indices() allocates two fresh temporary te
- [PR #21355](https://github.com/vllm-project/vllm-ascend/pull/21355) 已合并
  - 中文：[BugFix][v0.32.0rc] Use configured block size for DeepSeek V4.1 SWA 缓存
  - 原文：[BugFix][v0.32.0rc] Use configured block size for DeepSeek V4.1 SWA cache
  - 说明：Cherry-pick of 21243 to the releases/v0.32.0rc branch. AscendDeepseekV41SWACache currently remaps 缓存 配置.block size through DSV4 BLOCK SIZES : The V4.1 SWA 缓存 should use the configured block size directly instead of going through t
- [Issue #21471](https://github.com/vllm-project/vllm-ascend/issues/21471) 进行中
  - 中文：[Feature] After enabling MemCache for DeepSeek V4.1 Flash, 吞吐 is noticeably lower than Mooncake. We suspect this is 导致 by 显存 read/write contention.
  - 原文：[Feature]: After enabling MemCache for DeepSeek V4.1 Flash, throughput is noticeably lower than Mooncake. We suspect this is caused by memory read/write contention.
  - 说明：<img width="1510" height="807" alt="Image" src=" / <img width="1538" height="756" alt="Image" src=" / Our vLLM-Ascend environment is the official release version 0.30.0. The DeepSeek V4.1 Flash model is configured with CPU 卸载. Under id
- [Issue #21463](https://github.com/vllm-project/vllm-ascend/issues/21463) 进行中
  - 中文：[RFC] Sharing and sharding Engram/PLE tables across instances
  - 原文：[RFC]: Sharing and sharding Engram/PLE tables across instances
  - 说明：Related vLLM RFC: Motivation DeepSeek V4.1 Engram tables / PLE tables can consume substantial host 显存. Host offloading reduces HBM usage, but independently launched model instances may still load separate 拷贝 of the same immutable ta
- [Issue #21461](https://github.com/vllm-project/vllm-ascend/issues/21461) 进行中
  - 中文：[Performance] DeepSeek V4.1 bounded-replay tail ACL graph validation (PR #19286)
  - 原文：[Performance]: DeepSeek V4.1 bounded-replay tail ACL graph validation (PR #19286)
  - 说明：[Feature][Model] Scope and existing implementation This issue tracks the P-side bounded-replay 预填充-tail graph path and the surrounding Host submission gaps in DeepSeek V4.1. An implementation already exists in 19286: 支持 DeepSeek V4
- [PR #21417](https://github.com/vllm-project/vllm-ascend/pull/21417) 进行中
  - 中文：[Performance][模型] 默认情况下，使用 PCP=1 跳过 DeepSeek V4.1 AllGather MoE 填充
  - 原文：[Performance][Model] Skip DeepSeek V4.1 AllGather MoE padding by default with PCP=1
  - 说明：DeepSeek-V4.1 pads token rows for graph replay and 序列 parallelism (SP). On the AllGather MoE path, those rows can be routed to local experts and consume grouped GEMM work. Implementation After Top-k selection, each EP rank rewrites th
- [PR #21411](https://github.com/vllm-project/vllm-ascend/pull/21411) 进行中
  - 中文：[Feature] 新增 Ascend overlay for deepseek-ai/DeepSeek-V4.1-Flash
  - 原文：[Feature] Add Ascend overlay for deepseek-ai/DeepSeek-V4.1-Flash
  - 说明：新增 the Huawei Ascend hardware overlay for deepseek-ai/DeepSeek-V4.1-Flash under recipes/overlays/ , carrying the NPU-specific launch arguments, environment, image pin and strategy 支持 captured from a live vLLM-Ascend deployment. Does t
- [PR #21405](https://github.com/vllm-project/vllm-ascend/pull/21405) 进行中
  - 中文：[BugFix][Attention] 初始化 A5 SMLA length rows for DeepSeek-V4.1 DSA
  - 原文：[BugFix][Attention] Initialize A5 SMLA length rows for DeepSeek-V4.1 DSA
  - 说明：The deferred A5 SMLA 元数据 task reads a5 smla length rows as its per-token (ori, cmp) length rows. The persistent buffer is allocated with torch.empty and never written, so FULL graph capture baked uninitialized values into the SMLA task
- [Issue #21397](https://github.com/vllm-project/vllm-ascend/issues/21397) 进行中
  - 中文：[Bug][Quantization][A5] W4A8-MXFP4 MoE SwiGLU quant requires 128-aligned reduction dim; TP=8 structurally violates it for DeepSeek-V4.1-Flash
  - 说明：After fixing the two odd-scale-group bugs this sits on top of ( 21395, 21396) plus the existing deepseek v41 quant-配置 recognition and 20398/ 20573, --tensor-parallel-size 8 for this model's native-FP8 检查点 gets all the way through
- [Issue #21390](https://github.com/vllm-project/vllm-ascend/issues/21390) 进行中
  - 中文：[Bug] v0.30.0，deepseekv4.1-flash，A3，1P+1D,服务运行一段时间后出现oom
  - 原文：[Bug]: v0.30.0，deepseekv4.1-flash，A3，1P+1D,服务运行一段时间后出现oom

#### 2026-11-09

- [PR #21364](https://github.com/vllm-project/vllm-ascend/pull/21364) 草稿
  - 中文：[BugFix] 启用 layerwise KV save hooks for DeepSeek V4.1
  - 原文：[BugFix] Enable layerwise KV save hooks for DeepSeek V4.1
  - 说明：DeepSeek V4.1 executes 注意力 through its dedicated dsa v41 forward custom operator. This path does not reach the layerwise KV save hook used by the existing DSA/MLA implementations, so a connector can only discover these caches through
- [PR #21241](https://github.com/vllm-project/vllm-ascend/pull/21241) 已合并
  - 中文：[Doc] 更新 DeepSeek-V4.1-Flash A2 deployment guide to W4A8
  - 原文：[Doc] Update DeepSeek-V4.1-Flash A2 deployment guide to W4A8
  - 说明：更新 the A2 part of the DeepSeek-V4.1-Flash tutorial to the W4A8 检查点 and model runner V2, based on the 配置 validated on two Atlas 800 A2 servers (8 x 64 GB per node). - Rewrite the A2 PD section for the two-node W4A8 layo
- [PR #21242](https://github.com/vllm-project/vllm-ascend/pull/21242) 已合并
  - 中文：[Cherry-pick][releases/v0.32.0rc][Doc] 更新 DeepSeek-V4.1-Flash A2 deployment guide to W4A8 (from #21241)
  - 原文：[Cherry-pick][releases/v0.32.0rc][Doc] Update DeepSeek-V4.1-Flash A2 deployment guide to W4A8 (from #21241)
  - 说明：Cherry-pick of 21241 to the releases/v0.32.0rc branch. 更新 the A2 part of the DeepSeek-V4.1-Flash tutorial from the W8A8 deployment to W4A8 with model runner V2, matching the 配置 that has been validated on two Atlas 800 A2 serv
- [PR #21243](https://github.com/vllm-project/vllm-ascend/pull/21243) 已合并
  - 中文：[BugFix] Use configured block size for DeepSeek V4.1 SWA 缓存
  - 原文：[BugFix] Use configured block size for DeepSeek V4.1 SWA cache
  - 说明：AscendDeepseekV41SWACache currently remaps 缓存 配置.block size through DSV4 BLOCK SIZES : The V4.1 SWA 缓存 should use the configured block size directly instead of going through the DeepSeek V4 block-size table. This PR removes the ta
- [Issue #21324](https://github.com/vllm-project/vllm-ascend/issues/21324) 进行中
  - 中文：[RFC] Separate pools for history pages and request state in hybrid KV caches
  - 原文：[RFC]: Separate pools for history pages and request state in hybrid KV caches
  - 说明：Motivation. In DeepSeek V4.1 Flash, historical KV and 稀疏 index data grow with the number of processed tokens. Sliding-window 注意力 (SWA) retains the most recent 128 tokens, and the 压缩器 maintains bounded intermediate state. Hi

### DeepSeek V4

#### 2026-12-03

- [PR #24527](https://github.com/vllm-project/vllm-ascend/pull/24527) 已关闭
  - 中文：[Closed][Wont-backport] layer-20 trim needs the ForwardContext/custom-op infra from main (bf074627)
  - 说明：[Performance][DSv4.1][no piecewise] What Backport of main-branch commit bf074627 ( Trim the last KV-source layer in bounded replay) onto releases/v0.32.0rc . The last KV-source layer ( cut = max(kv source layer ids) = 20 ) writes its full-ba
- [PR #24498](https://github.com/vllm-project/vllm-ascend/pull/24498) 草稿
  - 中文：[Feature] 新增 VQ2A8 GS32 mixed-量化 inference for DeepSeek-V4
  - 原文：[Feature] Add VQ2A8 GS32 mixed-quantization inference for DeepSeek-V4
  - 说明：新增 VQ2A8 GS32 mixed-量化 inference for DeepSeek-V4 on Ascend 950. 支持 source-v3 检查点 with VQ2 and MXFP4 expert projections through the standard 量化 配置 and 权重-加载 interfaces. Integrate GS32 com
- [PR #24475](https://github.com/vllm-project/vllm-ascend/pull/24475) 草稿
  - 中文：[Feature][Performance] 新增 FlashMLA for the DeepSeek V4 family
  - 原文：[Feature][Performance] Add FlashMLA for the DeepSeek V4 family
  - 说明：Bundle the FlashMLA Ascend 稀疏-注意力 operators used by the DeepSeek V4 family into the A5 wheel, following the delivery pattern of the bundled DeepGEMM. CMake fetches a pinned FlashMLA revision and tools/flashmla/build.py compiles it
- [Issue #9220](https://github.com/vllm-project/vllm-ascend/issues/9220) 已关闭
  - 中文：[Bug] DeepSeek-V4-Flash-W8A8 PD Disaggration intermittent error when transferring KVCache, resulting garbled inference result
  - 原文：[Bug]: DeepSeek-V4-Flash-W8A8 PD Disaggration intermittent error when transferring KVCache, resulting garbled inference result
- [PR #17806](https://github.com/vllm-project/vllm-ascend/pull/17806) 已关闭
  - 中文：feat(kv-缓存): 支持 DeepSeek V4 layerwise component reuse
  - 原文：feat(kv-cache): support DeepSeek V4 layerwise component reuse
  - 说明：What this PR does Enables DeepSeek V4 layerwise component reuse on Ascend: layers whose execution windows do not 重叠 can share the same physical KV 缓存 显存. Since different DSV4 physical layers may use different compression ratios,

#### 2026-12-02

- [PR #24309](https://github.com/vllm-project/vllm-ascend/pull/24309) 进行中
  - 中文：[BugFix][Graph] Limit multistream SuperKernel exclusions to capture
  - 说明：The DeepSeek V4 索引器 and 共享-expert MoE paths emit native exclusion markers whenever 重叠 is active, including in eager 模式. A forward error also leaves the inner scope open. Route both through the existing scope manager so marker
- [Issue #24308](https://github.com/vllm-project/vllm-ascend/issues/24308) 进行中
  - 中文：[Bug] Multistream SuperKernel exclusions run outside capture and stay open after a forward error
  - 原文：[Bug]: Multistream SuperKernel exclusions run outside capture and stay open after a forward error
  - 说明：What happened? Since 23353, the DeepSeek V4 索引器 and 共享-expert MoE emit native SuperKernel markers whenever their auxiliary stream paths run. This includes eager runs and runs with SuperKernel disabled. The markers still require the
- [PR #24197](https://github.com/vllm-project/vllm-ascend/pull/24197) 已合并
  - 中文：[Test] Trim 吞吐 extremes in DeepSeek V4 TP4 KV pool A/B
  - 原文：[Test] Trim throughput extremes in DeepSeek V4 TP4 KV pool A/B
  - 说明：The DeepSeek V4 Flash W4A8 TP4 KV-pool A/B check can fail when one timed wave is unusually slow. In 夜间 run 46612144620, A's fourth wave took 14.52 s and the other four timed waves took 9.07–9.26 s. The reported A/B ratio was 84.91%, ju
- [PR #24200](https://github.com/vllm-project/vllm-ascend/pull/24200) 进行中
  - 中文：[BugFix][release/v0.34.0] Preserve multistream 重叠 with SuperKernel 启用
  - 原文：[BugFix][release/v0.34.0] Preserve multistream overlap with SuperKernel enabled
  - 说明：Backport 23353 to releases/v0.34.0 . Preserve multistream 重叠 in the DeepSeek V4 索引器 and 共享专家 paths when SuperKernel is 启用. Cherry-picked from the merged main commit ece89b061b5cce1da458def0d36b8a6793a3af77 . Related t
- [PR #24182](https://github.com/vllm-project/vllm-ascend/pull/24182) 草稿
  - 中文：[BugFix][Quantization] Preserve DeepSeek V4 MXFP8 wo_a layout
  - 说明：[] …direct reload --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, of
- [Issue #9960](https://github.com/vllm-project/vllm-ascend/issues/9960) 已关闭
  - 中文：[Bug][v0.20.2] 池化 bug in the DeepSeek V4 model within vLLM-Ascend version 0.20.2.
  - 原文：[Bug][v0.20.2]: Pooling bug in the DeepSeek V4 model within vLLM-Ascend version 0.20.2.

#### 2026-12-01

- [Issue #23695](https://github.com/vllm-project/vllm-ascend/issues/23695) 已关闭
  - 中文：[Bug][PCP][MoE] MegaMoe symmetric-buffer capacity misses the compact PCP decoder-replay window (PCP>1 + --swa-bounded-replay)
- [PR #24075](https://github.com/vllm-project/vllm-ascend/pull/24075) 进行中
  - 中文：[BugFix][v0.32.0rc] Count MTP tuple slots in DeepSeek-V4 KV 缓存 admission
  - 原文：[BugFix][v0.32.0rc] Count MTP tuple slots in DeepSeek-V4 KV cache admission
  - 说明：Backport of the DeepSeek-V4 KV 缓存 admission 修复 to releases/v0.32.0rc . The Ascend DeepSeek-V4 planner sizes one 缓存 block as sum(page sizes) num tuple slots , where num tuple slots is the largest per-page-size bucket plus one trailing
- [PR #24074](https://github.com/vllm-project/vllm-ascend/pull/24074) 进行中
  - 中文：[BugFix][v0.30.0] Count MTP tuple slots in DeepSeek-V4 KV 缓存 admission
  - 原文：[BugFix][v0.30.0] Count MTP tuple slots in DeepSeek-V4 KV cache admission
  - 说明：The Ascend DeepSeek-V4 KV 缓存 planner sizes one 缓存 block as sum(page sizes) num tuple slots , where num tuple slots is the largest per-page-size bucket plus one trailing tuple slot per MTP (draft) layer. The byte guard that decides whe
- [PR #24026](https://github.com/vllm-project/vllm-ascend/pull/24026) 进行中
  - 中文：[Test] Re-run a3 karc-fed E2E without DSpark PCP 精度 test
  - 原文：[Test] Re-run a3 karc-fed E2E without DSpark PCP accuracy test
  - 说明：Fork-only CI validation, do not 合并. Re-runs the a3 karc-fed E2E suite (same 配置 as 23943 / run 46423405802), with the unstable test deepseek v4 dsa pcp dspark 精度 test 移除 (same change as 23269). - a3-2/a3-4 routed to linux-a
- [PR #23993](https://github.com/vllm-project/vllm-ascend/pull/23993) 草稿
  - 中文：[Feature][MoE] 新增 共享-NZ CPU expert execution for DeepSeek V4
  - 原文：[Feature][MoE] Add shared-NZ CPU expert execution for DeepSeek V4
  - 说明：What this PR does 新增 an opt-in CPU expert backend to the single-device Model Runner V2 expert 卸载 path. The adapter passes prepared host 权重, resident slots, and the framework router's final IDs and 权重 to the backend. It joins
- [Issue #23989](https://github.com/vllm-project/vllm-ascend/issues/23989) 进行中
  - 中文：[Bug] deepseek-v4-w8a8,vllm,0.23.0,1P1D，服务接收多模态请求导致服务卡死
  - 原文：[Bug]: deepseek-v4-w8a8,vllm,0.23.0,1P1D，服务接收多模态请求导致服务卡死

#### 2026-11-30

- [Issue #23967](https://github.com/vllm-project/vllm-ascend/issues/23967) 进行中
  - 中文：[Bug] DSA SAS 元数据 buffer size is hard-coded, breaking DeepSeek-V4 on A5 with CANN 9.2.x
  - 原文：[Bug]: DSA SAS metadata buffer size is hard-coded, breaking DeepSeek-V4 on A5 with CANN 9.2.x
- [PR #23917](https://github.com/vllm-project/vllm-ascend/pull/23917) 进行中
  - 中文：[BugFix][KV Cache] Report an unreachable max-model-len at engine startup
  - 说明：On hybrid KV caches that reserve a length-independent block floor (DeepSeek-V4 groups capped at 2 x --max-num-batched-tokens , GLM5-Next, HiSparse, mamba/circular state groups), the upstream startup guard only compares the KV bytes a max-le
- [PR #23848](https://github.com/vllm-project/vllm-ascend/pull/23848) 进行中
  - 中文：[BugFix][Engram] Unlink SharedUvaBuffer /dev/shm after mmap barrier
  - 说明：On vllm-ascend@a83d21d40 , SharedUvaBuffer. init () ( vllm ascend/models/deepseek v41/engram/npu.py:318-383 ) keeps the /dev/shm/psm directory entry linked throughout slow host registration ( madvise hugepage() and aclrtHostRegisterV2() ),
- [PR #23842](https://github.com/vllm-project/vllm-ascend/pull/23842) 进行中
  - 中文：[CI] Recheck DeepSeek V4 PCP/MTP KV pool 吞吐 on A3
  - 原文：[CI] Recheck DeepSeek V4 PCP/MTP KV pool throughput on A3
  - 说明：This CI-only PR adds an empty commit on top of a34371913c406dacec7f3c38e6e76921c4a8e666 to check whether the DeepSeek V4 KV pool 吞吐 failure reproduces. The original run used vLLM c410543d9ffff03f5f6c4a8c0ae1d3ad082c4a15 . In test de
- [PR #23589](https://github.com/vllm-project/vllm-ascend/pull/23589) 已合并
  - 中文：[Test] 添加剩余的 KV 池 A/B 案例：DSV4 DP2、Qwen3.8 PP2 MTP、GLM-5.3-Flash TP4
  - 原文：[Test] Add remaining KV pool A/B cases: DSV4 DP2, Qwen3.8 PP2 MTP, GLM-5.3-Flash TP4
  - 说明：Purpose 新增 the remaining KV-pool A/B watch cases and harden the 共享 helper. Cases: - four card/model runner v2/test spec 解码 data parallel.py : DSpark spec 解码 DP2xTP2 with the memcache pool. - four card/model runner v2/test qwen3
- [Issue #23818](https://github.com/vllm-project/vllm-ascend/issues/23818) 进行中
  - 中文：[Bug] DeepSeek-V4 C4 压缩器 state 缓存 wastes 50% of its KV page (16,384 B of 32,768 B) and inflates per-request admission to 22,560 blocks
  - 原文：[Bug]: DeepSeek-V4 C4 compressor state cache wastes 50% of its KV page (16,384 B of 32,768 B) and inflates per-request admission to 22,560 blocks
- [PR #14632](https://github.com/vllm-project/vllm-ascend/pull/14632) 已关闭
  - 中文：[BugFix][Frontend] 对齐 DeepSeek V4 frontend behavior
  - 原文：[BugFix][Frontend] Align DeepSeek V4 frontend behavior
  - 说明：The vLLM-Ascend main branch now supports vLLM v0.30.0 . This PR keeps the two DeepSeek V4 frontend gaps that still exist in that supported pin: - attach request-level tools to the first existing system message (or create one when none exist
- [Issue #9131](https://github.com/vllm-project/vllm-ascend/issues/9131) 已关闭
  - 中文：[Bug] v0.18.0 DeepSeek-V4-Pro reasoning截断：finish_reason=stop 但推理未完成、content 为 null
  - 原文：[Bug]: v0.18.0 DeepSeek-V4-Pro reasoning截断：finish_reason=stop 但推理未完成、content 为 null
  - 说明：环境信息 项目 值 ------ ----- 模型 DeepSeek-V4-Pro (W4A8 量化 + MTP) 推理框架 vllm + vllm-ascend (社区镜像 v0.18.0) 部署方式 2 节点 × 8 卡 TP，DP=4 NPU 昇腾 max-model-len 16384 max-num-batched-tokens 4096 max-num-seqs 4 问题描述 对同一个 curl 请求多次调用（并发或串连均可）， 概率性复现 reasoning 字
- [Issue #8994](https://github.com/vllm-project/vllm-ascend/issues/8994) 已关闭
  - 中文：[Bug] v0.18.0 社区镜像运行 DeepSeek-V4-Pro/Flash 时出现复读问题
  - 原文：[Bug]: v0.18.0 社区镜像运行 DeepSeek-V4-Pro/Flash 时出现复读问题
- [PR #21728](https://github.com/vllm-project/vllm-ascend/pull/21728) 已关闭
  - 中文：[Performance] Use plain NZ matmul for DSA o_proj wo_a with a single local group
  - 说明：[n local groups, hidden size, o lora rank] DeepSeek-V4(-V4.1) DSA o\ proj low-rank projection wo a is always dispatched to npu transpose batchmatmul on a 3D 权重 of shape . When all o\ groups land on the current TP rank ( n local groups =
- [PR #23171](https://github.com/vllm-project/vllm-ascend/pull/23171) 已关闭
  - 中文：[Performance][MoE] 在 DeepSeek V4 PCP 中收集 MXFP8 激活
  - 原文：[Performance][MoE] Gather MXFP8 activations in DeepSeek V4 PCP
  - 说明：DeepSeek V4 W4A8MXFP 预填充 currently gathers BF16 activations across PCP ranks before quantizing them for routed experts. On the native sqrtsoftplus 路由 path, this change quantizes the padded local activations before the PCP all-gathe
- [Issue #23779](https://github.com/vllm-project/vllm-ascend/issues/23779) 进行中
  - 中文：[Performance] deepseek v4.1 flash w8a8 在0.32.0rc1 版本上pefill性能对比0.30.0版本输入吞吐下降
  - 原文：[Performance]: deepseek v4.1 flash w8a8 在0.32.0rc1 版本上pefill性能对比0.30.0版本输入吞吐下降
  - 说明：Proposal to 改进 performance No response Report of performance 回退 PD分离部署 deepseek v4.1 flash w8a8， 输入32k 输出1， 44并发 80% 前缀缓存，测试纯预填充吞吐 测试命令如下： python3 aisbench test.py --input len 32768 --output len 1 --data num 176 --c
- [Issue #23775](https://github.com/vllm-project/vllm-ascend/issues/23775) 进行中
  - 中文：[BUG] 参考官网vllm 32.0.rc + 双机A3 + DSV4.1-W4A8报错oom
  - 原文：[BUG]: 参考官网vllm 32.0.rc + 双机A3 + DSV4.1-W4A8报错oom
  - 说明：[ERROR] 📚 The doc issue 参考官网配置 vllm 32.0.rc + 双机A3 + DSV4.1-W4A8 +hdk26.1.1 通过k8s部署节点启动后每次会加载权重，出现HCCLcreater failed，910C卡出现warning告警，tp1情况下预备分配KV 缓存时，观察npu加载权重到30g 会报warning plog显示oom 改成tp2可以成功拉起模型。 plog： 运行时(1970,):2026-11-26-13:2

#### 2026-11-29

- [Issue #23766](https://github.com/vllm-project/vllm-ascend/issues/23766) 进行中
  - 中文：[Feature][KV Transfer] MooncakeConnectorV1: let the 预填充-side KV sender tolerate a not-yet-ready 解码 (connect timeout / retry-until-ready)
  - 原文：[Feature][KV Transfer] MooncakeConnectorV1: let the prefill-side KV sender tolerate a not-yet-ready decode (connect timeout / retry-until-ready)
  - 说明：Motivation On a 1P1D PD-disaggregated deployment (vLLM 0.32.0 + vllm-ascend 0.32.0rc1, MooncakeConnectorV1, 2 nodes × 8 Ascend 910B3, TP8 per side, DeepSeek-V4.1-Flash W4A8 + DSpark K=5 on 解码), the startup order of P and D is load-beari
- [PR #23765](https://github.com/vllm-project/vllm-ascend/pull/23765) 进行中
  - 中文：[Performance][DSA] Gate DSA V4.1 aux-stream 重叠 during small-batch eager execution
  - 原文：[Performance][DSA] Gate DSA V4.1 aux-stream overlap during small-batch eager execution
  - 说明：[Performance][DSA] PR title : Gate eager dsa v41 aux-stream 重叠 on host-bound shapes (M <= 512) and 遵循 multistream dsv4 dsa 重叠 across all 3 sites 1. Motivation, Structural Trigger, and Impact In vllm ascend/注意力/dsa v41.py
- [PR #17624](https://github.com/vllm-project/vllm-ascend/pull/17624) 已关闭
  - 中文：[Test] 新增 KV 池化 to DSV4-Flash 夜间 (PD / A5 / A3 / MTP3)
  - 原文：[Test] Add KV pooling to DSV4-Flash nightly (PD / A5 / A3 / MTP3)
  - 说明：Motivation KV 池化 (AscendStoreConnector, both memcache and mooncake backends, with/without use layerwise ) currently has no 夜间 coverage : a 池化 回退 would not be caught until a manual 每周/CI run happens. This PR brings

#### 2026-11-28

- [PR #23637](https://github.com/vllm-project/vllm-ascend/pull/23637) 进行中
  - 中文：[BugFix][Model] Skip reserved-block writes in the DeepSeek V4 压缩器
  - 原文：[BugFix][Model] Skip reserved-block writes in the DeepSeek V4 compressor
  - 说明：Where this came from: the original A6 observation The motivation is a report from a fork of this repository (wangyao-i/vllm-ascend 65), where the failure was observed end to end: - 配置: A6, DP4 with 专家并行, FP8 KV 缓存,

#### 2026-11-27

- [PR #21782](https://github.com/vllm-project/vllm-ascend/pull/21782) 已合并
  - 中文：[Performance] 将小批量单组 DSA o_proj wo_a 分派到纯 2D matmul
  - 原文：[Performance] Dispatch small-batch single-group DSA o_proj wo_a to the plain 2D matmul
  - 说明：[n local groups, hidden size, o lora rank] DeepSeek-V4(-V4.1) DSA o\ proj low-rank projection wo a is always dispatched to npu transpose batchmatmul on a 3D 权重 of shape . When all o\ groups land on the current TP rank ( n local groups =
- [PR #23560](https://github.com/vllm-project/vllm-ascend/pull/23560) 进行中
  - 中文：[Performance][DSV4.1] 将最终的 RMSNorm 移至序列并行全聚合之前
  - 原文：[Performance][DSV4.1] Move final RMSNorm before sequence parallel all-gather
  - 说明：[ceil(T/P), H][T, H] Move DeepSeek V4.1's final RMSNorm before the 序列-parallel all-gather to 避免 normalizing the same tokens on every TP rank. RMSNorm is token-local with replicated 权重, so each rank can normalize instead of .
- [PR #22360](https://github.com/vllm-project/vllm-ascend/pull/22360) 已关闭
  - 中文：[Doc] 删除特权模式并记录 DeepSeek-V4 示例的 Docker 版本
  - 原文：[Doc] Remove privileged mode and document Docker version for DeepSeek-V4 examples
  - 说明：Removes --privileged=true from the Docker run examples in the DeepSeek-V4-Flash, DeepSeek-V4.1-Flash, and DeepSeek-V4-Pro tutorials, so the containers no longer run in privileged mode. The explicit --device mounts, host networking, 共享 m
- [PR #22024](https://github.com/vllm-project/vllm-ascend/pull/22024) 已合并
  - 中文：[Feature][KV 池] 支持 DeepSeek-V4 分层 KV 卸载
  - 原文：[Feature][KV Pool] Support DeepSeek-V4 layerwise KV offload
  - 说明：启用 DeepSeek-V4 Flash and Pro to reuse 共享 HBM buffers on the 预填充 side with the layerwise KV 卸载 framework from 21256. Layerwise reuse lowers the HBM footprint per global KV block so the same 预填充 KV budget can hold more bl
- [PR #19305](https://github.com/vllm-project/vllm-ascend/pull/19305) 已关闭
  - 中文：[Performance] 对于 A2 预混路径，使用 Sinkhorn 将 mHC 预/后重叠
  - 原文：[Performance] Overlap mHC pre/post with Sinkhorn for the A2 preMix path
  - 说明：Summary The Atlas A2 (non-arch35) preMix path of npu hc pre v3 is ~1.5x slower than the non-premix path at large token counts. DSV4.1 calls hc pre twice per decoder layer and both calls use the delayed pre mix , so this is on the 预填充 ho
- [PR #23500](https://github.com/vllm-project/vllm-ascend/pull/23500) 进行中
  - 中文：[Performance][DSV4.1] 在 PCP 所有者之间分片 DSpark 草稿查询
  - 原文：[Performance][DSV4.1] Shard DSpark draft queries across PCP owners
  - 说明：DeepSeek V4.1 target verification assigns each 解码 request to a PCP owner. The current DSpark path repeats the globally 恢复 batch's draft queries on every PCP group. This PR makes three changes for eligible 解码 batches. - Reuse t
- [PR #19355](https://github.com/vllm-project/vllm-ascend/pull/19355) 已关闭
  - 中文：[Performance][MRV2] 跳过 DeepSeek V4 的 CPU 长度同步
  - 原文：[Performance][MRV2] Skip CPU length synchronization for DeepSeek V4
  - 说明：MRV2 exempts DeepSeek V4.1 from copying rejection-corrected token counts back to the CPU and waiting for that copy on the next step, but V4 takes the synchronous path even though its 注意力 uses device 序列 lengths. This can interrup
- [PR #23462](https://github.com/vllm-project/vllm-ascend/pull/23462) 已关闭
  - 中文：[Test] 在 A3 上延长 DeepSeek V4 池读取租期
  - 原文：[Test] Extend the DeepSeek V4 pool read lease on A3
  - 说明：The single-node Mooncake test master grants an 11-second read lease. The A3 TP4 DeepSeek V4 pool case holds read sessions across layer transfers for a 16K-token 前缀. On the first 缓存 hit, TP3 rejected incomplete KV while the no-pool co

#### 2026-11-26

- [PR #23403](https://github.com/vllm-project/vllm-ascend/pull/23403) 进行中
  - 中文：[Performance][DSV4.1] 在 A2/A3 上跨解码器边界融合 mHC 和 RMSNorm
  - 原文：[Performance][DSV4.1] Fuse mHC and RMSNorm across decoder boundaries on A2/A3
  - 说明：DeepSeek V4.1 Flash runs mHC Post, mHC Pre, and RMSNorm as separate operators at the boundaries between 注意力 and FFN. This PR adds a single AscendC operator, HcPostPreNorm , to combine those stages on Ascend A2/A3. The fusion reduces o
- [PR #21511](https://github.com/vllm-project/vllm-ascend/pull/21511) 已关闭
  - 中文：[Feature][DSV4.1] 新增 PIECEWISE 运行时 支持
  - 原文：[Feature][DSV4.1] Add PIECEWISE runtime support
  - 说明：DS4.1 PIECEWISE execution needs current-request replay/Engram state outside captured graph segments. This draft separates that model-运行时 work from the cross-layer KV pool feature in 21116, so it can be reviewed and validated independent
- [PR #23241](https://github.com/vllm-project/vllm-ascend/pull/23241) 已关闭
  - 中文：[Performance][MoE] Pack MXFP8 activations and local TopK 路由 into one PCP all-gather
  - 原文：[Performance][MoE] Pack MXFP8 activations and local TopK routing into one PCP all-gather
  - 说明：In DeepSeek V4 W4A8MXFP 预填充 with pcp size 1 on Ascend A5 ( AllGatherCommImpl ), PrepareAndFinalizeWithAllGather. prepare with dp group previously gathered full BF16 activations ( 2.0 B/elem ), issued a second pcp group.all gather for [l

#### 2026-11-25

- [PR #23269](https://github.com/vllm-project/vllm-ascend/pull/23269) 进行中
  - 中文：[Test] 移除 unstable DeepSeek-V4 DSpark PCP test
  - 原文：[Test] Remove unstable DeepSeek-V4 DSpark PCP test
  - 说明：What 移除 test deepseek v4 dsa pcp dspark from tests/e2e/pull request/four card/上下文并行/test deepseek v4.py , along with its DSpark-only constants ( DSPARK MODEL , DSPARK NUM 投机 TOKENS , DSPARK MIN ACCEPTANCE RATES ). Th
- [PR #23163](https://github.com/vllm-project/vllm-ascend/pull/23163) 进行中
  - 中文：[Doc] Unify HCCL execution timeouts in DeepSeek V4 tutorials
  - 说明：The DeepSeek V4 deployment tutorials currently use both 204 and 2040 for HCCL EXEC TIMEOUT . Standardize every explicit assignment to 2048 seconds across DeepSeek-V4.1-Flash (7 assignments), DeepSeek-V4-Flash (14), and DeepSeek-V4-Pro (16),

#### 2026-11-24

- [PR #22997](https://github.com/vllm-project/vllm-ascend/pull/22997) 已合并
  - 中文：[Misc][Refactor] 移除 leftover DeepSeek V4 legacy KV 缓存 allocation code
  - 原文：[Misc][Refactor] Remove leftover DeepSeek V4 legacy KV cache allocation code
  - 说明：Follow-up cleanup for 21083 (RFC 21053). In 21083, DeepSeek V4 and V4.1 KV 缓存 allocation was migrated to unified allocate KV 缓存 in allocate KV 缓存 main and the legacy DSV4/V4.1 reshape branches in reshape KV 缓存 v2 were 移除. H
- [Issue #21396](https://github.com/vllm-project/vllm-ascend/issues/21396) 已关闭
  - 中文：[Bug][Quantization][A5] W4A8-MXFP4 MoE down_proj scale reshape crashes on odd TP scale-group count
  - 说明：AscendW4A8MXFPDynamicFusedMoEMethod.process 权重 after 加载 ( vllm ascend/量化/methods/w4a8/w4a8 mxfp4.py ) reshapes w2 权重 scale 's last dimension into pairs of MX groups: k is intermediate size per partition // group size
- [PR #22673](https://github.com/vllm-project/vllm-ascend/pull/22673) 已合并
  - 中文：[Performance][Ops] 恢复 A3 HC 内核 优化 with the workspace minimum
  - 原文：[Performance][Ops] Restore A3 HC kernel optimizations with the workspace minimum
  - 说明：恢复 the A3 hc pre and hc post 内核 优化 and operator tests from 22187. 22637 temporarily reverted them to unblock main after the DeepSeek V4 Flash sleep/wake 夜间 failure. Keep the workspace 修复 from 22638 in the same PR a
- [PR #23001](https://github.com/vllm-project/vllm-ascend/pull/23001) 进行中
  - 中文：[Performance] 为 DeepSeek-V4 压缩的 MLA 组启用精细前缀缓存命中
  - 原文：[Performance] Enable fine-grained prefix-cache hits for DeepSeek-V4 compressed MLA groups
  - 说明：[Core] 启用 fine-grained 前缀-缓存 hits for DeepSeek-V4 compressed MLA groups Problem DeepSeek-V4 (v4.0) MLA groups fold storage block size compress ratio into the spec's block size — 4096 raw tokens for the C128 main group (32 × 128).
- [PR #20479](https://github.com/vllm-project/vllm-ascend/pull/20479) 已合并
  - 中文：[Refactor][KV Cache] 移除 DSV4 exclusion from hybrid allocation
  - 原文：[Refactor][KV Cache] Remove DSV4 exclusion from hybrid allocation
  - 说明：Refactor DeepSeek-V4 KV 缓存 allocation so the generic hybrid-allocation path no longer needs a DSV4-specific exclusion. - Determine the DSV4 model from hf 配置.model type == "deepseek v4" instead of probing the compress ratios attribute

#### 2026-11-23

- [PR #18102](https://github.com/vllm-project/vllm-ascend/pull/18102) 已合并
  - 中文：[Performance] Use GateLinear for DeepSeek V4 & V4.1 routers
  - 说明：切换 DeepSeek V4 and V4.1 router projections from ReplicatedLinear with precast fp32 权重 to GateLinear with FP32 output. This uses the dedicated router GEMM path while preserving FP32 router logits. 移除 cast operator around router.
- [PR #22872](https://github.com/vllm-project/vllm-ascend/pull/22872) 进行中
  - 中文：[Performance][DSv4] 优化 DSA 注意力和 MoE MXFP8 收集中的 PCP 预填充
  - 原文：[Performance][DSv4] Optimize PCP prefill across DSA attention and MoE MXFP8 gather
  - 说明：This PR consolidates three 预填充 优化 for DeepSeek-V4 ( W4A8MXFP ) under 预填充 Context Parallelism ( pcp size 1 ) on Ascend A5 (superseding closed 23241 and rebased cleanly on origin/main 3a58e9ab4 , compatible with merged 2223
- [Issue #22854](https://github.com/vllm-project/vllm-ascend/issues/22854) 进行中
  - 中文：[Bug] DeepSeek-V4.1 (dsa_v41 缓存 backend): `enable_adaptive_verification` aborts at startup — `get_cudagraph_support` misses the ALWAYS override `dsa_v1` already has
  - 原文：[Bug] DeepSeek-V4.1 (dsa_v41 cache backend): `enable_adaptive_verification` aborts at startup — `get_cudagraph_support` misses the ALWAYS override `dsa_v1` already has
  - 说明：环境 ：vllm-ascend c09d3e20b （v0.30.0）、vLLM ced6857 （v0.30.0）、CANN 9.2.0、torch npu 2.10.0.post7、910B3 ×8（A2） 现象 ： --投机-配置 '{"method":"dspark","num 投机 tokens":5,"启用 adaptive verification":true}' 后， 每个 worker 起服即抛 ： 两机复
- [Issue #22816](https://github.com/vllm-project/vllm-ascend/issues/22816) 进行中
  - 中文：[Bug] 在910c机器上部署deepseek-v4.1-flash大模型，1P1D(1机组1P,1机组1D)组网，报错TransferEngine initialization failed with ret_value: -1
  - 原文：[Bug]: 在910c机器上部署deepseek-v4.1-flash大模型，1P1D(1机组1P,1机组1D)组网，报错TransferEngine initialization failed with ret_value: -1

#### 2026-11-20

- [PR #22678](https://github.com/vllm-project/vllm-ascend/pull/22678) 草稿
  - 中文：[Refactor][KV Cache] Move DeepSeek V4 grouping to the model hook
  - 说明：This draft depends on 21572. Once 21572 is merged, I’ll rebase this branch onto main and mark this PR ready for review. The follow-up diff shows the changes on top of 21572. Follow-up to 21572 and the model-owned grouping discussion. DeepSe
- [PR #22637](https://github.com/vllm-project/vllm-ascend/pull/22637) 已合并
  - 中文：[BugFix][Ops] 恢复 A3 HC 优化前后的状态 (#22187)
  - 原文：[BugFix][Ops] Revert A3 HC pre and post optimizations (#22187)
  - 说明：Reverts 22187 ( eaec064fdb6c15d11dbd121738ff6979664ca62a ) to test whether restoring the pre-PR A3 HC pre/post implementation resolves the DeepSeek V4 sleep/wake 回退. In the failing 夜间 job, the plain MC2 dispatch 内核 reports
- [PR #22553](https://github.com/vllm-project/vllm-ascend/pull/22553) 已合并
  - 中文：[BugFix][DSV4] 使用前加载 KV 缓存尾部
  - 原文：[BugFix][DSV4] Load KV cache epilog before use
  - 说明：修复 DeepSeek V4 FP8 KV-缓存 writes that reach kv compress epilog before its CANN package has been imported. An empty-query PCP worker still 更新 global KV, but can skip the query 元数据 path that previously registered the operator. Re
- [PR #22645](https://github.com/vllm-project/vllm-ascend/pull/22645) 进行中
  - 中文：[Test] 对engram_gate数值正确性进行参数化
  - 原文：[Test] Parametrize engram_gate numerical correctness
  - 说明：新增 parametrized cpu-ut for the bare engram gate path in vllm ascend/models/deepseek v41/engram/common.py . Pure test addition — no production code changed, no existing test modified — establishing a 回退 baseline for upcoming engram
- [PR #20538](https://github.com/vllm-project/vllm-ascend/pull/20538) 已合并
  - 中文：[BugFix][KVPool] 为稀疏索引器模型请求延迟存储初始化
  - 原文：[BugFix][KVPool] Request lazy store init for sparse-indexer models
  - 说明：KVPoolWorker requests lazy init from the storage backend only for compressed models ( use compress , DSV4 compress ratios ) — the deferral introduced for that family in 9771. Models that run the packed C8 稀疏-索引器 KV pool path route t
- [PR #22165](https://github.com/vllm-project/vllm-ascend/pull/22165) 已合并
  - 中文：[BugFix] 将 NZ 模式应用于 DeepSeek V4/V4.1 wo_a 权重
  - 原文：[BugFix] Apply NZ mode to DeepSeek V4/V4.1 wo_a weights
  - 说明：DeepSeek V4/V4.1 unquantized grouped output projections skip NZ conversion for wo a even when the user selects 权重 nz mode=2 . This change removes the bypass and finalizes the grouped 3D layout before applying the existing conversion pol
- [PR #22559](https://github.com/vllm-project/vllm-ascend/pull/22559) 进行中
  - 中文：[CI] Test DeepSeek V4 休眠/唤醒，无需额外清理
  - 原文：[CI] Test DeepSeek V4 sleep/wakeup without extra cleanup
  - 说明：Set rl 配置.sleep mode extra cleanup from true to false only in DeepSeek-V4-Flash-w8a8-sleep-wakeup.yaml for a diagnostic CI rerun. The failed 夜间 job reports a MoE Dispatch assertion with actual CCL BUFFSIZE=0 Bytes after sleep/wakeu

#### 2026-11-19

- [PR #22505](https://github.com/vllm-project/vllm-ascend/pull/22505) 进行中
  - 中文：[BugFix][LoRA] 应用 DeepSeek V4 压缩器和 wo_a 适配器
  - 原文：[BugFix][LoRA] Apply DeepSeek V4 compressor and wo_a adapters
  - 说明：DeepSeek V4 declares LoRA 支持, but Ascend's 融合 压缩器 and grouped output BMM read base 权重 directly. Nonzero adapters for main/索引器 压缩器.wkv , 压缩器.wgate , and wo a therefore have no effect. This is the Ascend
- [PR #22472](https://github.com/vllm-project/vllm-ascend/pull/22472) 进行中
  - 中文：[Test] dsv4 memcache 案例
  - 原文：[Test] dsv4 memcache cases
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [Issue #22416](https://github.com/vllm-project/vllm-ascend/issues/22416) 进行中
  - 中文：[Bug]：DSV4.1 PCP 前缀缓存命中，SWA 绑定重播在 Ascend A2 上返回 EOS
  - 原文：[Bug]: DSV4.1 PCP prefix-cache hit with SWA bounded replay returns EOS on Ascend A2
  - 说明：The rc2 build additionally needs: - engram local vmm=false : the rc2 build does not ship the host-VMM 共享 library; the default true fails at model load. - 启用 mc2 hierarchy comm=true : the rc2 MoE dispatch op requires a non-empty expe
- [PR #22364](https://github.com/vllm-project/vllm-ascend/pull/22364) 进行中
  - 中文：[Bugfix] Keep all SWA layers when V4.1 缓存 groups are uneven
  - 原文：[Bugfix] Keep all SWA layers when V4.1 cache groups are uneven
  - 说明：group 缓存 specs() in vllm ascend/models/deepseek v41/缓存 配置.py transposes the per-tuple SWA layer columns with zip( swa columns) . zip silently truncates to the shortest column, so when the SWA layers do not divide evenly across the
- [PR #21083](https://github.com/vllm-project/vllm-ascend/pull/21083) 已合并
  - 中文：[Misc][Refactor] Use unified KV 缓存 allocation interface for deepseek v4 and v4.1
  - 原文：[Misc][Refactor]Use unified kv cache allocation interface for deepseek v4 and v4.1
  - 说明：1st of RFC: 21053 This PR attempts to propose a unified KV 缓存 allocation interface in MRV2. We use deepseek v4 and v4.1 as the first two model candidates to use this interface. There are other 2 minor modifications: 1. The old codes retu

#### 2026-11-18

- [Issue #19658](https://github.com/vllm-project/vllm-ascend/issues/19658) 已关闭
  - 中文：[Bug]: 4机A2 PD分离部署的DSV4.1 1017在调用responses接口时出现D节点推理超时挂死问题
- [PR #22276](https://github.com/vllm-project/vllm-ascend/pull/22276) 进行中
  - 中文：[Refactor][Ops] Consolidate the Triton scale-and-新增 operator
  - 原文：[Refactor][Ops] Consolidate the Triton scale-and-add operator
  - 说明：The DeepSeek V4/V4.1 model paths and the vLLM custom-op registration use two byte-identical 拷贝 of the same Triton 内核. Consolidate the implementation in vllm ascend/ops/triton/scale and 新增.py , which computes x scale + y . - 更新

#### 2026-11-17

- [Issue #22182](https://github.com/vllm-project/vllm-ascend/issues/22182) 进行中
  - 中文：[Bug][v0.32.0rc] 预填充 崩溃 with DeepSeek-V41-Flash model on 950DT. Possible issue with QuantSparseLightningIndexer.
  - 原文：[Bug][v0.32.0rc]: Prefill crash with DeepSeek-V41-Flash model on 950DT. Possible issue with QuantSparseLightningIndexer.
- [PR #22174](https://github.com/vllm-project/vllm-ascend/pull/22174) 草稿
  - 中文：[Feature][DeepseekV41] 添加选择加入 A3 INT8 CSA 打包 KV 缓存路径
  - 原文：[Feature][DeepseekV41] Add opt-in A3 INT8 CSA packed KV cache path
  - 说明：Summary 新增 an opt-in INT8 CSA 缓存 path for DeepSeek-V4.1-Flash on Atlas A3. The path packs the MLA KV 缓存 into the 608-byte record consumed by mixed quant 稀疏 flash mla(quant mode=1) and uses that operator for CSA layers instead of
- [Issue #17094](https://github.com/vllm-project/vllm-ascend/issues/17094) 已关闭
  - 中文：[Bug] DeepSeek V4 DSpark target 权重 overwrite draft head/HC depending on 检查点 load order
  - 原文：[Bug]: DeepSeek V4 DSpark target weights overwrite draft head/HC depending on checkpoint load order
- [PR #17095](https://github.com/vllm-project/vllm-ascend/pull/17095) 已合并
  - 中文：[BugFix][Spec Decode] Preserve DeepSeek V4 DSpark heads during 权重 加载
  - 原文：[BugFix][Spec Decode] Preserve DeepSeek V4 DSpark heads during weight loading
  - 说明：Fixes 17094. DeepSeek V4 DSpark maps both target and MTP-specific head/embed/HC 检查点 keys to the same parameters. If mtp.2.head.权重 arrives before the target head.权重 , the latter silently overwrites the trained draft head. Unor

#### 2026-11-16

- [Issue #22046](https://github.com/vllm-project/vllm-ascend/issues/22046) 进行中
  - 中文：[Bug][DSV4.1][V1 runner] TypeError: 'NoneType' object is not subscriptable in 解码 graph capture with multistream_engram_overlap (v0.32.0rc1)
  - 原文：[Bug][DSV4.1][V1 runner] TypeError: 'NoneType' object is not subscriptable in decode graph capture with multistream_engram_overlap (v0.32.0rc1)
  - 说明：Summary DeepSeek-V4.1-Flash on the V1 model runner ( VLLM USE V2 MODEL RUNNER=0 ) with cudagraph mode=FULL 解码 ONLY and multistream engram 重叠 启用 (the default) crashes on every 解码 DP rank during init, at the first 解码 FUL
- [PR #16526](https://github.com/vllm-project/vllm-ascend/pull/16526) 已关闭
  - 中文：[Performance][Attention] 重叠 DSA-CP KV AllGather with Q projection
  - 原文：[Performance][Attention] Overlap DSA-CP KV AllGather with Q projection
  - 说明：This PR closes two DSA-CP 通信/computation 重叠 gaps: - Legacy DeepSeek V4 DSA-CP now launches the hidden-state/KV AllGather before the local Q branch and waits only at the first KV consumer. This allows the collective to overla
- [PR #21384](https://github.com/vllm-project/vllm-ascend/pull/21384) 已合并
  - 中文：[BugFix][Model] Reuse upstream DeepSeek V4 image preprocessing
  - 说明：The local DeepSeek V4 vision processor still expects four arguments in call hf processor , while current vLLM passes two. With vLLM main 24420b7a , DeepSeek-V4-Flash-Vision-Exp fails during service initialization: The local copy was introdu
- [PR #21951](https://github.com/vllm-project/vllm-ascend/pull/21951) 已合并
  - 中文：[Cherry-pick][releases/v0.32.0rc][Doc][Misc] 新增 ModelScope download links for DeepSeek-V4 models (from #21948)
  - 原文：[Cherry-pick][releases/v0.32.0rc][Doc][Misc] Add ModelScope download links for DeepSeek-V4 models (from #21948)
  - 说明：Cherry-pick of PR 21948 onto releases/v0.32.0rc . Original PR: 21948 Original author: @herizhen --- This PR adds ModelScope download links for DeepSeek-V4-Flash and DeepSeek-V4-Pro models in the documentation. Does this PR introduce any use
- [PR #21950](https://github.com/vllm-project/vllm-ascend/pull/21950) 已合并
  - 中文：[Cherry-pick][releases/v0.30.0][Doc][Misc] 新增 ModelScope download links for DeepSeek-V4 models (from #21948)
  - 原文：[Cherry-pick][releases/v0.30.0][Doc][Misc] Add ModelScope download links for DeepSeek-V4 models (from #21948)
  - 说明：Cherry-pick of PR 21948 onto releases/v0.30.0 . Original PR: 21948 Original author: @herizhen --- This PR adds ModelScope download links for DeepSeek-V4-Flash and DeepSeek-V4-Pro models in the documentation. Does this PR introduce any user-
- [PR #21948](https://github.com/vllm-project/vllm-ascend/pull/21948) 已合并
  - 中文：[Doc][Misc] 新增 ModelScope download links for DeepSeek-V4 models
  - 原文：[Doc][Misc] Add ModelScope download links for DeepSeek-V4 models
  - 说明：This PR adds ModelScope download links for DeepSeek-V4-Flash and DeepSeek-V4-Pro models in the documentation. No, documentation-only 更新 are not considered user-facing changes. No tests are
- [PR #21946](https://github.com/vllm-project/vllm-ascend/pull/21946) 进行中
  - 中文：[Performance][DSv4.1] 避免 full-capacity MTP hidden-state 拷贝 under compile
  - 原文：[Performance][DSv4.1] Avoid full-capacity MTP hidden-state copies under compile
  - 说明：With DeepSeek V4.1 + MTP/DSpark under compilation 配置.mode=3 , the model writes its persistent MTP hidden-state buffer with a slice in-place copy inside forward() : The buffer is sized for the 预填充 capacity ( max num batched tokens hc
- [Issue #21942](https://github.com/vllm-project/vllm-ascend/issues/21942) 进行中
  - 中文：[Performance] 避免 full-capacity MTP hidden-state 拷贝 when DeepSeek V4.1 runs compiled (mode=3)
  - 原文：[Performance]: Avoid full-capacity MTP hidden-state copies when DeepSeek V4.1 runs compiled (mode=3)
  - 说明：Proposal to 改进 performance With DeepSeek V4.1 + MTP/DSpark and compilation 配置.mode=3 , the model writes its persistent MTP hidden-state buffer with a slice in-place copy inside forward() : The buffer is sized for the 预填充 capaci

#### 2026-11-15

- [PR #21896](https://github.com/vllm-project/vllm-ascend/pull/21896) 进行中
  - 中文：[Performance][DSV4.1] Capture native 解码 元数据 with first-consumer SWA priority
  - 原文：[Performance][DSV4.1] Capture native decode metadata with first-consumer SWA priority
  - 说明：On non-packed-缓存 (native) DeepSeek-V4.1-Flash FULL 解码 ONLY execution, main currently restricts TargetDeviceMetadata to the A5 packed-缓存 backend, leaving native slot coordinate conversion, C2 compressed lengths, and SMLA / QLI meta

#### 2026-11-14

- [Issue #21884](https://github.com/vllm-project/vllm-ascend/issues/21884) 进行中
  - 中文：[Bug]：Atlas 650E 单机部署 DeepSeek V4.1 Flash 推理时报错 AICore Error
  - 原文：[Bug]: Atlas650E 单机部署DeepSeek V4.1 Flash推理时报错AICore Error

#### 2026-11-13

- [Issue #21821](https://github.com/vllm-project/vllm-ascend/issues/21821) 进行中
  - 中文：[Bug] A2 X86 部署dsv4.1-flash-1017-w8a8模型PD分离时，D节点出现: Mooncake transfer failed for request.
  - 原文：[Bug]: A2 X86 部署dsv4.1-flash-1017-w8a8模型PD分离时，D节点出现: Mooncake transfer failed for request.
- [PR #20789](https://github.com/vllm-project/vllm-ascend/pull/20789) 已合并
  - 中文：[Feature] 对齐 adaptive verification interface and 启用 online estimation for dsv4/glm53
  - 原文：[Feature] Align adaptive verification interface and enable online estimation for dsv4/glm53
  - 说明：对齐 the DSA and SFA backend capability declarations with upstream vLLM interfaces, and 启用 adaptive verification using the upstream online acceptance estimator. 新增 workarounds for two idle DP dummy-batch issues: - DFlash/DSpark metada
- [PR #21780](https://github.com/vllm-project/vllm-ascend/pull/21780) 草稿
  - 中文：[Performance][DSv4.1] 融合 standard TP logits packing and FP32 cast for MRV2 sampling
  - 原文：[Performance][DSv4.1] Fuse standard TP logits packing and FP32 cast for MRV2 sampling
  - 说明：[rows, vocab] For DeepSeek-V4.1-Flash on Ascend A2 and A3 with Model Runner V2 and standard vocabulary TP, gather target LM head shards along rows with the existing HCCL collective. A Triton-Ascend 内核 writes the contiguous layout, trims

#### 2026-11-12

- [PR #21708](https://github.com/vllm-project/vllm-ascend/pull/21708) 进行中
  - 中文：[Feature][LoRA] 扩展 DeepSeek-V4 LoRA 目标映射和量化 MoE 支持
  - 原文：[Feature][LoRA] Extend DeepSeek-V4 LoRA target mapping and quantized MoE support
  - 说明：Extends Ascend DeepSeek-V4.1 注意力, 共享-expert, and quantized MoE LoRA 支持 (stacked on our companion DeepSeek-V4.1 LoRA base changes; will rebase to the 7-file DeepSeek-V4 delta once the base PR 合并) to DeepSeek-V4 text and mu
- [PR #21333](https://github.com/vllm-project/vllm-ascend/pull/21333) 已合并
  - 中文：[BugFix] 恢复 DSpark 检查点 state for RFork
  - 原文：[BugFix] Restore DSpark checkpoint state for RFork
  - 说明：RFork 拷贝 post-load tensors and does not run the draft model's load 权重 . DeepSeek V4/V4.1 DSpark drafts set has own embed tokens / has own lm head in load 权重 from the 检查点 权重 names, so under RFork these flags kept the
- [PR #20257](https://github.com/vllm-project/vllm-ascend/pull/20257) 已关闭
  - 中文：[Test] Check v0.23 baseline CI without DeepSeek-V4 changes
  - 说明：This empty PR checks whether the following failures from 17200 also occur without its changes: - DeepSeek-V2-Lite graph logprob mismatch - Llama TP2 base-model output mismatch with fully sharded loras=False Please run the same 测试用例 an
- [PR #21658](https://github.com/vllm-project/vllm-ascend/pull/21658) 进行中
  - 中文：[Performance][DSV4.1] 跨 TP 排名的分片 DeepSeek V4.1 索引器查询行
  - 原文：[Performance][DSV4.1] Shard DeepSeek V4.1 indexer query rows across TP ranks
  - 说明：DeepSeek V4.1 replicates the 索引器 across tensor-parallel ranks. Each rank projects and scores the same query rows against its local copy of Index K. This PR assigns query rows to TP ranks before the 索引器 projections, RoPE, and quantiz
- [PR #21652](https://github.com/vllm-project/vllm-ascend/pull/21652) 进行中
  - 中文：[BugFix] 遵循 NZ mode for DeepSeek V4/V4.1 grouped output projections
  - 原文：[BugFix] Honor NZ mode for DeepSeek V4/V4.1 grouped output projections
  - 说明：DeepSeek V4/V4.1 marks wo a with skip 权重 nz conversion=True , so 权重 nz mode=2 cannot 启用 NZ for this BF16 output projection. The underlying torch npu.npu transpose batchmatmul already dispatches ND-input/NZ-权重 calls to aclnnT
- [Issue #19382](https://github.com/vllm-project/vllm-ascend/issues/19382) 已关闭
  - 中文：夜间 Daily test failure on 2026-10-21 16:00 - please check
  - 原文：Nightly Daily test failure on 2026-10-21 16:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 16:00 on 2026-10-21. Failed on: a3-4 card-(part 2-5) Failed 测试用例: - test deepseek v4 w4a8 tp4 basic greedy — psutil.NoSuchProcess: process no longer exists (pid=48828) Failed

#### 2026-11-11

- [Issue #19137](https://github.com/vllm-project/vllm-ascend/issues/19137) 已关闭
  - 中文：分层与稀疏KV缓存卸载可以使用deepseekV4系列的么
  - 说明：📚 The doc issue 分层与稀疏KV缓存卸载可以使用deepseekV4系列的么 Suggest a potential alternative/修复 No response
- [PR #21578](https://github.com/vllm-project/vllm-ascend/pull/21578) 已关闭
  - 中文：[Test] One-off DSV4 DSpark PP2 baseline probe
  - 说明：Throwaway probe PR. No functional change: adds one comment marker in an unrelated e2e file, so CI can run an existing baseline case from main unchanged. Purpose: run tests/e2e/pull request/four card/model runner v2/test spec pp 精度.py:
- [PR #21576](https://github.com/vllm-project/vllm-ascend/pull/21576) 进行中
  - 中文：[Performance] 在设备上缓存 DeepSeek V4 和 V4.1 ViT RoPE 表
  - 原文：[Performance] Cache DeepSeek V4 and V4.1 ViT RoPE tables on device
  - 说明：DeepSeek V4 and V4.1 ViT forwards fetch FP32 RoPE cosine and sine tables from a CPU 缓存 and transfer both tensors to the NPU on every forward. Images with the same patch grid can reuse these tables because the rotation coefficients depend
- [PR #21572](https://github.com/vllm-project/vllm-ascend/pull/21572) 进行中
  - 中文：[Refactor][KV 缓存] 集中化共享元组缓存规划
  - 原文：[Refactor][KV Cache] Centralize shared-tuple cache planning
  - 说明：Centralizes DeepSeek V4’s 共享-tuple grouping, page buckets, trailing MTP slots, admission divisor, and tensor descriptors in vllm ascend/models/deepseek v4/缓存 配置.py as part of 21053. AscendKVCacheConfigBuilder.get KV 缓存 配置
- [PR #21543](https://github.com/vllm-project/vllm-ascend/pull/21543) 进行中
  - 中文：[Performance][Ops] 添加 SwiGLU 图融合通道
  - 原文：[Performance][Ops] Add SwiGLU graph fusion pass
  - 说明：Why Some model paths write the SwiGLU activation with raw aten ops instead of going through AscendSiluAndMul / npu swiglu . For example DeepseekV4VisionMLP.forward : This keeps the chunk - silu - mul 序列 as separate graph ops, with int
- [PR #20484](https://github.com/vllm-project/vllm-ascend/pull/20484) 已关闭
  - 中文：[Performance] 减少 PCP 解码 overhead for DSV4 and DSV4.1
  - 原文：[Performance] Reduce PCP decode overhead for DSV4 and DSV4.1
  - 说明：Skip redundant zeroing of fully overwritten DSV4 O-projection inputs and reuse DSV4.1 PCP RoPE lookups per step. Preserve zero padding/empty outputs and separate global KV/local Q buffers. Lowe
- [PR #21513](https://github.com/vllm-project/vllm-ascend/pull/21513) 进行中
  - 中文：[Doc] 新增 deepseek_v41_qli_candidate to nav and 修复 FAQ anchor
  - 原文：[Doc] Add deepseek_v41_qli_candidate to nav and fix FAQ anchor
  - 说明：Two doc-only fixes: 1. mkdocs.yml : deepseek v41 qli candidate.md (新增 in 19586) was not listed in the Design Documents nav, so the page was unreachable from the docs sidebar despite existing in the repo. 2. platform.py : the OOM FAQ comm

#### 2026-11-10

- [PR #18994](https://github.com/vllm-project/vllm-ascend/pull/18994) 已关闭
  - 中文：[CI] dsv4 mooncake
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [Issue #20563](https://github.com/vllm-project/vllm-ascend/issues/20563) 已关闭
  - 中文：[Recipes] overlay 无法更新 DeepSeek-V4-Flash 的 A3 配置（新增-only 与 modes.variants 限制）
  - 原文：[Recipes] overlay 无法更新 DeepSeek-V4-Flash 的 A3 配置（add-only 与 modes.variants 限制）
  - 说明：现象 尝试用 recipes/overlays/deepseek-ai/DeepSeek-V4-Flash.yaml 更新 Ascend 910C（A3）的实测配置（ v0.30.0rc2-a3 ），CI Recipes / Validate 三种写法全部失败： 1. 新增 variant（ ascend w8a8 mtp a3 / ascend w8a8 dspark a3 ）： features.spec 解码 has no mode available fo
- [PR #20336](https://github.com/vllm-project/vllm-ascend/pull/20336) 已关闭
  - 中文：[Doc][Feature] 新增 DeepSeek-V4 支持 matrix for A2/A3
  - 原文：[Doc][Feature] Add DeepSeek-V4 support matrix for A2/A3
  - 说明：This pull request adds a 支持 matrix for DeepSeek-V4-Pro and DeepSeek-V4-Flash models on A2/A3 products in the documentation, and enables the markdown tables extended extension in mkdocs.yml . Feedback: The newly 新增 tab block in the d
- [PR #21092](https://github.com/vllm-project/vllm-ascend/pull/21092) 已关闭
  - 中文：[Performance][Model] Skip padded DSV4.1 expert routes by default
  - 说明：DSV4.1 pads token rows for graph replay and 序列 parallelism. On the AllGather MoE path, 路由 those rows to local experts adds work to the grouped GEMMs. This change filters padding after the router selects experts. Hash 路由 uses
- [Issue #21406](https://github.com/vllm-project/vllm-ascend/issues/21406) 进行中
  - 中文：[Bug] DSV4.1 on A2 "Failed to mount segment: INVALID_PARAMS" while 启用 mooncake 池化
  - 原文：[Bug]: DSV4.1 on A2 "Failed to mount segment: INVALID_PARAMS" while enable mooncake pooling
- [PR #16710](https://github.com/vllm-project/vllm-ascend/pull/16710) 已关闭
  - 中文：[CI] 优化 DeepSeek-V4 DSpark test duration
  - 原文：[CI] Optimize DeepSeek-V4 DSpark test duration
  - 说明：优化 the execution time of the DeepSeek-V4 DSpark 投机解码 PR test. The current estimated execution time of tests/e2e/pull request/four card/spec 解码/test dspark deepseekv4.py is about 1280 seconds. This PR first adds per

#### 2026-11-09

- [PR #21168](https://github.com/vllm-project/vllm-ascend/pull/21168) 已合并
  - 中文：[BugFix][DSpark][EPLB] 修复 DeepSeek V4 expert 权重 mapping with redundant experts
  - 原文：[BugFix][DSpark][EPLB] Fix DeepSeek V4 expert weight mapping with redundant experts
  - 说明：DeepSeek V4 DSpark creates MoE layers with the configured redundant experts, but its 检查点 loader builds the expert mapping with num redundant experts=0 . Under MRv2, this can load incorrect logical experts into physical slots and leav
- [Issue #21335](https://github.com/vllm-project/vllm-ascend/issues/21335) 进行中
  - 中文：[Doc] Feedback for `/en/v0.30.0/tutorials/models/DeepSeek-V4-Flash.html`，启动模型报HCCL函数错误：hcclGetRootInfo(&hcclID)，错误代码为19（调用网络API失败）
  - 原文：[Doc]: Feedback for `/en/v0.30.0/tutorials/models/DeepSeek-V4-Flash.html`，启动模型报HCCL函数错误：hcclGetRootInfo(&hcclID)，错误代码为19（调用网络API失败）
  - 说明：[multiproc executor.py:944][ERROR] 📚 The doc issue A2单机用vllm v0.30启动DeepSeek V4 Flash，报HCCL函数错误：hcclGetRootInfo(&hcclID)，错误代码为19（调用网络API失败）下面为错误详情： Worker TP0 EP0 pid=8713) ERROR 11-09 11:23:33 2026-11-09-11:23:31 (PID:8713, Device:0, Ran

### DeepSeek V4 Flash

#### 2026-12-03

- [PR #24496](https://github.com/vllm-project/vllm-ascend/pull/24496) 进行中
  - 中文：[Test] 新增 DeepSeek-V4 Flash 1P1D PD 池化 e2e case
  - 原文：[Test] Add DeepSeek-V4 Flash 1P1D PD pooling e2e case
  - 说明：Extends the plain 1P1D PD case from 24455 with the pool-watch coverage of 22849 , on the same single-host 16-die A3 topology (prefiller on dies 0-7 / cards 0-3, decoder on dies 8-15 / cards 4-7, both TP8+EP): - Leg A (pool) : PD disaggregat
- [PR #24478](https://github.com/vllm-project/vllm-ascend/pull/24478) 进行中
  - 中文：[BugFix][KV Pool] Fall back to local 预填充 when MemCache KV blocks do not fit
  - 原文：[BugFix][KV Pool] Fall back to local prefill when MemCache KV blocks do not fit
  - 说明：Refs 22545 An A3 four-card DeepSeek V4 Flash DSpark W4A8 end-to-end run stalls on its first 36,408-token request with MemCache 启用. The 7.03 GiB KV 缓存 budget holds 49,986 tokens, but the request needs a local suffix in addition to it
- [Issue #9220](https://github.com/vllm-project/vllm-ascend/issues/9220) 已关闭
  - 中文：[Bug] DeepSeek-V4-Flash-W8A8 PD Disaggration intermittent error when transferring KVCache, resulting garbled inference result
  - 原文：[Bug]: DeepSeek-V4-Flash-W8A8 PD Disaggration intermittent error when transferring KVCache, resulting garbled inference result
- [PR #24455](https://github.com/vllm-project/vllm-ascend/pull/24455) 进行中
  - 中文：[Test] 新增 DeepSeek-V4 Flash 1P1D PD disaggregation e2e case
  - 原文：[Test] Add DeepSeek-V4 Flash 1P1D PD disaggregation e2e case
  - 说明：Adapts the colocated TP4 DeepSeek-V4 Flash W4A8 MTP case ( four card/test deepseek v4.py ) to a single-host 1P1D PD disaggregated deployment : - One TP8 prefiller ( kv producer , dies 0-7 / cards 0-3, eager) and one TP8 decoder ( kv consume

#### 2026-12-02

- [PR #23077](https://github.com/vllm-project/vllm-ascend/pull/23077) 已合并
  - 中文：[CI] 将 DeepSeek V4 Flash A5 DSpark 猜测设置为五个代币
  - 原文：[CI] Set DeepSeek V4 Flash A5 DSpark speculation to five tokens
  - 说明：更新 the A5 DeepSeek V4 Flash DSpark 夜间 配置 to request five 投机 tokens instead of 15 for both the static and adaptive-verification cases. The 配置 file and 夜间用例 name now use K5. Both performance cas
- [PR #16233](https://github.com/vllm-project/vllm-ascend/pull/16233) 已关闭
  - 中文：[CI][nightly] 新增 DeepSeek-V4-Flash-DSpark-W4A8 spec 解码 夜间 tests
  - 原文：[CI][nightly] Add DeepSeek-V4-Flash-DSpark-W4A8 spec decode nightly tests
  - 说明：新增 a 夜间 test for DeepSeek-V4-Flash-DSpark-w4a8 acceptance rate per position. No Nighly test passed. - vLLM main:
- [PR #23629](https://github.com/vllm-project/vllm-ascend/pull/23629) 已关闭
  - 中文：[v0.30.0][BugFix][WeightTransfer] 修复 DeepSeek-V4 Flash Vision 重新加载问题
  - 原文：[v0.30.0][BugFix][WeightTransfer] Fix DeepSeek-V4 Flash Vision reload
  - 说明：Backport the production fixes from 18199 and 19328 to releases/v0.30.0 for DeepSeek-V4-Flash-Vision-Exp. - Build image-marker tables from live parameters instead of retaining a detached table across 权重 更新 and sleep/wake cycles. - R
- [Issue #24031](https://github.com/vllm-project/vllm-ascend/issues/24031) 已关闭
  - 中文：[Bug][Ascend950PR] DSA SAS 元数据 buffer is undersized with CANN 9.3.0
  - 原文：[Bug][Ascend950PR] DSA SAS metadata buffer is undersized with CANN 9.3.0
  - 说明：Bug Description On Ascend950PR with CANN 9.3.0, DeepSeek-V4-Flash fails during EngineCore initialization after integrating upstream PR 23510. The failure occurs while building DSA SAS 元数据. The device-core-based sizing formula calculate
- [Issue #24198](https://github.com/vllm-project/vllm-ascend/issues/24198) 进行中
  - 中文：[Doc] Feedback for `/en/v0.30.0/tutorials/models/DeepSeek-V4-Flash.html`1P1D社区配置，dp2,pcp8场景下，无法跑256K请求
  - 原文：[Doc]: Feedback for `/en/v0.30.0/tutorials/models/DeepSeek-V4-Flash.html`1P1D社区配置，dp2,pcp8场景下，无法跑256K请求
  - 说明：📚 The doc issue Feedback for /en/v0.30.0/tutorials/models/DeepSeek-V4-Flash.html 1P1D社区配置，dp2,pcp8场景下，无法跑256K请求 Suggest a potential alternative/修复 No response
- [PR #24181](https://github.com/vllm-project/vllm-ascend/pull/24181) 进行中
  - 中文：[Doc][Misc] 补充文档 IndexCache enablement for DeepSeek-V4-Flash
  - 原文：[Doc][Misc] Document IndexCache enablement for DeepSeek-V4-Flash
  - 说明：Documents IndexCache on the DeepSeek-V4-Flash tutorial page. IndexCache (merged in 9390) reuses the top-k KV block indices selected by the LightningIndexer across 解码 steps, skipping the 索引器 recomputation on most layers. It is curren

#### 2026-12-01

- [Issue #24053](https://github.com/vllm-project/vllm-ascend/issues/24053) 进行中
  - 中文：[Doc] Feedback for `/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4-Flash.html`
  - 原文：[Doc]: Feedback for `/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4-Flash.html`
  - 说明：📚 The doc issue DeepSeek-V4-Flash指导文档的“5.1 单节点在线部署”章节，A2系列的在线推理脚本中参数设置--gpu-显存-utilization 0.9 \可能会导致在A2系统设备上实际运行有时会出现NPU out of 显存，建议将参数设置为--gpu-显存-utilization 0.95 \能有效避免出现NPU out of 显存 Suggest a potential alternative/修复
- [PR #23927](https://github.com/vllm-project/vllm-ascend/pull/23927) 已关闭
  - 中文：[Test] Cover APC in Qwen3.8 and DeepSeek V4 Flash 夜间用例
  - 原文：[Test] Cover APC in Qwen3.8 and DeepSeek V4 Flash nightly cases
  - 说明：新增 an automatic 前缀缓存 (APC) probe to two registered 夜间用例. - Qwen3.8-27B W8A8 + MTP (A3) uses a 32,768-token 共享 前缀 to cross the 16,384-token 预填充 batch budget. Warm requests must reuse at least 95% of the 共享
- [PR #24020](https://github.com/vllm-project/vllm-ascend/pull/24020) 进行中
  - 中文：[Test][CI][Nightly] Cover APC in Qwen3.8 and DeepSeek V4 Flash 夜间用例
  - 原文：[Test][CI][Nightly] Cover APC in Qwen3.8 and DeepSeek V4 Flash nightly cases
  - 说明：新增 an automatic 前缀缓存 (APC) probe to two registered 夜间用例. - Qwen3.8-27B W8A8 + MTP (A3) uses a 32,768-token 共享 前缀 to cross the 16,384-token 预填充 batch budget. Warm requests must reuse at least 95% of the 共享
- [PR #24007](https://github.com/vllm-project/vllm-ascend/pull/24007) 进行中
  - 中文：[Feature][KV Pool] 支持 Mooncake layerwise KV 卸载 for DeepSeek V4 Flash
  - 原文：[Feature][KV Pool] Support Mooncake layerwise KV offload for DeepSeek V4 Flash
  - 说明：This PR extends Mooncake layerwise KV 卸载 to the sliding-window 缓存 groups in DeepSeek V4 Flash. 共享 HBM buffers are reused across layers, so the KV and 压缩器 state needed by the next 预填充 chunk must be preserved before tho

#### 2026-11-30

- [PR #21680](https://github.com/vllm-project/vllm-ascend/pull/21680) 已合并
  - 中文：[Feature][MoE] 添加选择加入 DSpark 专家池路由，以便将个别设备专家移交
  - 原文：[Feature][MoE] Add opt-in DSpark expert-pool routing for single-device expert offload
  - 说明：Offloading some MoE expert 权重 to CPU 显存 makes it possible to serve DeepSeek-V4-Flash on a single Ascend 950PR or 950DT device ( 18604). During inference, the NPU can stall while waiting for selected expert 权重 to arrive from CP
- [PR #23889](https://github.com/vllm-project/vllm-ascend/pull/23889) 进行中
  - 中文：[v0.32.0rc][Doc] Set A3 预填充 max-num-batched-tokens to 8192
  - 原文：[v0.32.0rc][Doc] Set A3 prefill max-num-batched-tokens to 8192
  - 说明：Docs only. Lower the A3 预填充 (P) node --max-num-batched-tokens from 16384 to 8192 in the DeepSeek-V4-Flash tutorial, so the A3 PD separation examples match the settings that keep long-context requests admissible: - §5.2 PD Separation Dep
- [PR #23888](https://github.com/vllm-project/vllm-ascend/pull/23888) 进行中
  - 中文：[v0.30.0][Doc] Set A3 预填充 max-num-batched-tokens to 8192
  - 原文：[v0.30.0][Doc] Set A3 prefill max-num-batched-tokens to 8192
  - 说明：Docs only. Lower the A3 预填充 (P) node --max-num-batched-tokens from 16384 to 8192 in the DeepSeek-V4-Flash tutorial, so the A3 PD separation examples match the settings that keep long-context requests admissible: - §5.2 PD Separation Dep

#### 2026-11-29

- [PR #17624](https://github.com/vllm-project/vllm-ascend/pull/17624) 已关闭
  - 中文：[Test] 新增 KV 池化 to DSV4-Flash 夜间 (PD / A5 / A3 / MTP3)
  - 原文：[Test] Add KV pooling to DSV4-Flash nightly (PD / A5 / A3 / MTP3)
  - 说明：Motivation KV 池化 (AscendStoreConnector, both memcache and mooncake backends, with/without use layerwise ) currently has no 夜间 coverage : a 池化 回退 would not be caught until a manual 每周/CI run happens. This PR brings

#### 2026-11-28

- [PR #23650](https://github.com/vllm-project/vllm-ascend/pull/23650) 进行中
  - 中文：[Feature] 支持 direct reload for BF16 DeepSeek-V4-Flash on Ascend
  - 原文：[Feature] Support direct reload for BF16 DeepSeek-V4-Flash on Ascend
  - 说明：启用 direct 权重 reload for unquantized BF16 DeepSeek-V4-Flash on Ascend 950DT. A running rollout worker can load a new 检查点 and continue 服务 in eager 模式 or replay its captured 解码 graph. DeepSeek-V4-Flash stores wo a.wei
- [PR #23624](https://github.com/vllm-project/vllm-ascend/pull/23624) 进行中
  - 中文：[CI][夜间] 为 DeepSeek V4 Flash 和步骤 3.7 添加 A5 猜测接受基准
  - 原文：[CI][Nightly] Add A5 speculative acceptance baselines for DeepSeek V4 Flash and Step 3.7
  - 说明：This PR adds 投机-解码 acceptance checks to two A5 single-node 夜间 configurations: - DeepSeek V4 Flash A5 : 新增 spec 解码 acceptance to test content , bind acceptance sampling to the GPQA 精度 benchmark acc , and record
- [PR #23590](https://github.com/vllm-project/vllm-ascend/pull/23590) 进行中
  - 中文：[BugFix][v0.30.0] 修复 Qwen, GLM and DeepSeek 权重 reload
  - 原文：[BugFix][v0.30.0] Fix Qwen, GLM and DeepSeek weight reload
  - 说明：修复 repeated 权重 reload and constant-buffer handling on the matched vLLM v0.30.0 baseline for Qwen3.5-VL, GLM-5.3-Flash and DeepSeek-V4 Flash Vision. Integrates the release repairs from 23627 and 23629 with repository 回退 tests. T

#### 2026-11-26

- [PR #23408](https://github.com/vllm-project/vllm-ascend/pull/23408) 草稿
  - 中文：[Doc][配方] 为 DeepSeek-V4-Flash 添加 A3 PD 预设
  - 原文：[Doc][Recipe] Add A3 PD preset for DeepSeek-V4-Flash
  - 说明：新增 an opt-in Ascend A3 PD preset for DeepSeek-V4-Flash using the W8A8 0731 检查点 and the v0.32.0rc1 A3 image. It uses one 预填充 node (DP2, TP1, PCP8) and one 解码 node (DP16, TP1), with MRV2, DSpark, and MooncakeHybridConnector. T
- [PR #23317](https://github.com/vllm-project/vllm-ascend/pull/23317) 进行中
  - 中文：[CI] 配置单节点 A5 PD 夜间 test
  - 原文：[CI] Configure single-node A5 PD nightly test
  - 说明：Replace the contents of tests/SIT/cases/models/configs/DeepSeek/DeepSeek V4 Flash A5.yaml with the single-node PD 配置 from guxin's PR 21149, removing VLLM USE V2 MODEL RUNNER: "1" . The 预填充 and 解码 kv connector extra 配置
- [Issue #23306](https://github.com/vllm-project/vllm-ascend/issues/23306) 进行中
  - 中文：[Doc] Feedback for `/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4-Flash.html`
  - 原文：[Doc]: Feedback for `/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4-Flash.html`
  - 说明：📚 The doc issue PD 分离部署模块，预填充节点和解码节点的 --max-model-len 配置不同，请教一下是否有专门的考量？其余模型的PD分离脚本该参数均一致； P节点： --max-model-len 150000 D节点： --max-model-len 508576 Suggest a potential alternative/修复 No response

#### 2026-11-25

- [PR #22746](https://github.com/vllm-project/vllm-ascend/pull/22746) 已合并
  - 中文：[Feature][Recipe] 新增 Ascend 910B (A2) W8A8 0731 支持 to DeepSeek-V4-Flash overlay
  - 原文：[Feature][Recipe] Add Ascend 910B (A2) W8A8 0731 support to DeepSeek-V4-Flash overlay
  - 说明：Adds Atlas 800I A2 (Ascend 910B4) 支持 for DeepSeek-V4-Flash-0731 on Ascend, mirroring the A2 overlay work in 21852 (V4.1-Flash) and the A3 measured 配置 in 20562. The new variants.ascend w8a8 0731 serves Eco-Tech/DeepSeek-V4-Flash-073

#### 2026-11-24

- [PR #23064](https://github.com/vllm-project/vllm-ascend/pull/23064) 进行中
  - 中文：[CI] 配置单节点 A5 PD 夜间 test
  - 原文：[CI] Configure single-node A5 PD nightly test
  - 说明：Reproduces the current changes in vllm-project/vllm-ascend 21149 by @guxin108: configure the DeepSeek-V4-Flash-0731 A5 夜间用例 for single-node 预填充/解码 disaggregation and 新增 it to the A5 夜间 matrix. The original commits and
- [PR #23014](https://github.com/vllm-project/vllm-ascend/pull/23014) 草稿
  - 中文：[Test] Refresh DeepSeek V4 Flash A5 夜间 with whitespace change
  - 原文：[Test] Refresh DeepSeek V4 Flash A5 nightly with whitespace change
  - 说明：新增 one blank line to the 共享 environment block in tests/SIT/cases/models/configs/DeepSeek/DeepSeek V4 Flash A5.yaml to create a fresh PR revision for rerunning the DeepSeek V4 Flash A5 夜间用例. This is a whitespace-only change. It

#### 2026-11-23

- [PR #22849](https://github.com/vllm-project/vllm-ascend/pull/22849) 已合并
  - 中文：[Test] 新增 KV pool A/B hit watch to DeepSeek-V4-Flash A3 four-card e2e cases
  - 原文：[Test] Add KV pool A/B hit watch to DeepSeek-V4-Flash A3 four-card e2e cases
  - 说明：Adds the 共享 KV-pool A/B hit-watch harness and three four-card A3 e2e cases that already pass and require no product-code changes: - four card/test deepseek v4.py : DeepSeek-V4-Flash TP4+EP, MTP1, mooncake block-key layerwise. - four car
- [PR #22886](https://github.com/vllm-project/vllm-ascend/pull/22886) 草稿
  - 中文：[Feature][KV Pool] 支持 DeepSeek-V4-Flash Mooncake layerwise 卸载
  - 原文：[Feature][KV Pool] Support DeepSeek-V4-Flash Mooncake layerwise offload
  - 说明：启用 Mooncake layerwise KV 卸载 for DeepSeek-V4-Flash in 预填充/解码 disaggregation. The patch integrates named 缓存 components with 共享-buffer planning and accounts for the physical buffers in the KV 缓存 budget. It also adds
- [PR #19328](https://github.com/vllm-project/vllm-ascend/pull/19328) 已合并
  - 中文：[BugFix][WeightTransfer] 修复 DeepSeek-V4 Flash Vision reload 权重 and 新增 ipc e2e test for V4 Vision
  - 原文：[BugFix][WeightTransfer] Fix DeepSeek-V4 Flash Vision reload weight and add ipc e2e test for V4 Vision
  - 说明：修复 DeepSeek-V4 Flash Vision reload after level-2 sleep and 新增 a TP2 NPU IPC 回退 using the 共享 权重-transfer framework from 20535. The fixes 1. Preserve weightless normalization state. Register the existing 权重 tensor as a n

#### 2026-11-20

- [PR #22628](https://github.com/vllm-project/vllm-ascend/pull/22628) 进行中
  - 中文：[Test] DeepSeek V4 Flash 在 A5 上的夜间验证
  - 原文：[Test] Nightly verification for DeepSeek V4 Flash on A5
  - 说明：Create a verification-only PR to run /夜间 DeepSeek V4 Flash A5 , following 22460. Based on main at c6165f8234748e54bb2b2791ce17ebe7f6ce931b , which includes 22350. This PR adds only a Markdown verification marker and is not intended for
- [PR #22626](https://github.com/vllm-project/vllm-ascend/pull/22626) 进行中
  - 中文：[CI] 新增 prompt_tokens validation to the DeepSeek_V4_Flash_K15_dspark_A5 测试用例
  - 原文：[CI] Add prompt_tokens validation to the DeepSeek_V4_Flash_K15_dspark_A5 test case
  - 说明：Changes in the DeepSeek V4 Flash K15 dspark A5 测试用例： 新增 validation for prompt tokens. No by running the 测试用例 - vLLM main:
- [Issue #22104](https://github.com/vllm-project/vllm-ascend/issues/22104) 已关闭
  - 中文：[Bug]：在PD解耦的DeepSeek-V4-Flash（单Atlas 650E节点）中启用Memcache KV缓存池后，在请求时创建通道失败
  - 原文：[Bug]: [HIXL] create Channel failed at request time after enabling Memcache KV Cache Pool in PD-disaggregated DeepSeek-V4-Flash (single Atlas 650E node)

#### 2026-11-19

- [Issue #22402](https://github.com/vllm-project/vllm-ascend/issues/22402) 进行中
  - 中文：[Doc]：关于`/en/v0.30.0/tutorials/models/DeepSeek-V4-Flash.html`的反馈【Worker层KV传输失败】
  - 原文：[Doc]: Feedback for `/en/v0.30.0/tutorials/models/DeepSeek-V4-Flash.html`【Worker层KV传输失败】
  - 说明：📚 文档问题建议潜在的替代方案/解决方案无响应

#### 2026-11-18

- [Issue #19605](https://github.com/vllm-project/vllm-ascend/issues/19605) 已关闭
  - 中文：[Bug][DeepSeekV4-flash-0731] Mooncake connector E1021 06:26:49.437224 6454 transfer_executor_base.cpp:263] Failed to connect to target: 10.233.1.248:20335, status: 103905, errmsg: E19999: Inner Error!
  - 原文：[Bug]: [DeepSeekV4-flash-0731] Mooncake connector E1021 06:26:49.437224  6454 transfer_executor_base.cpp:263] Failed to connect to target: 10.233.1.248:20335, status: 103905, errmsg: E19999: Inner Error!
- [PR #18604](https://github.com/vllm-project/vllm-ascend/pull/18604) 已合并
  - 中文：[功能] [教育部]为V2 eager添加精确的专家卸载并解码ACL图
  - 原文：[Feature][MoE] Add exact expert offload for V2 eager and decode ACL graphs
  - 说明：This PR adds exact MoE expert 卸载 for single-device inference on Ascend 950PR/950DT (A5). It enables large MoE 检查点, including DeepSeek-V4-Flash-0731 and GLM-5.3-Flash , to run when their full expert 权重 exceed NPU 显存 cap

#### 2026-11-17

- [PR #22196](https://github.com/vllm-project/vllm-ascend/pull/22196) 草稿
  - 中文：[Feature] 支持 DeepSeek-V4-Flash Mooncake layerwise KV 卸载
  - 原文：[Feature] Support DeepSeek-V4-Flash Mooncake layerwise KV offload
  - 说明：Adds DeepSeek-V4-Flash to the Mooncake layerwise KV 卸载 path for 分离式预填充 and 解码. Builds on 21301 and uses 22024 as a reference for model 缓存 components. - Plan 共享 slots for compressed KV history, sliding-window K
- [PR #22137](https://github.com/vllm-project/vllm-ascend/pull/22137) 进行中
  - 中文：[Doc] 修复 DeepSeek-V4-Flash HCCL 缓冲区说明和 Qwen3.8-Flash-Next 容器挂载
  - 原文：[Doc] Fix DeepSeek-V4-Flash HCCL buffer note and Qwen3.8-Flash-Next container mounts
  - 说明：Changes Two tutorial doc fixes from community feedback: 1. DeepSeek-V4-Flash — HCCL buffer note (Fixes 22111) On A3 single-node deployment the service can abort during startup with: and VLLM ENGINE READY TIMEOUT S may need to be raised or t
- [Issue #22111](https://github.com/vllm-project/vllm-ascend/issues/22111) 进行中
  - 中文：[Doc] Feedback for `/en/latest/tutorials/models/DeepSeek-V4-Flash.html`
  - 原文：[Doc]: Feedback for `/en/latest/tutorials/models/DeepSeek-V4-Flash.html`
  - 说明：[AIV Block 45/48][ASSERT] 📚 The doc issue For A3 single node deployment, hccl buffer is insufficient, need to be increased. /usr1/cann eco/ops/ops-transformer/build/binary/ascend910 93/src/moe distribute dispatch v2 a3/op 内核/arch22/mo
- [Issue #22096](https://github.com/vllm-project/vllm-ascend/issues/22096) 进行中
  - 中文：[Bug: v0.30.0] DSpark 投机解码 acceptance collapses to near-zero on DeepSeek-V4-Flash (worked on a 0.25.1-based build)
  - 原文：[Bug: v0.30.0] DSpark speculative decoding acceptance collapses to near-zero on DeepSeek-V4-Flash (worked on a 0.25.1-based build)

#### 2026-11-16

- [PR #22003](https://github.com/vllm-project/vllm-ascend/pull/22003) 草稿
  - 中文：[CI] Re-run DeepSeek V4 Flash K15 DSpark A5 夜间 test
  - 原文：[CI] Re-run DeepSeek V4 Flash K15 DSpark A5 nightly test
  - 说明：Temporary 夜间 validation PR; please do not 合并. Follows the rerun-only approach in 21993. Validate DeepSeek V4 Flash K15 dspark A5 on the A5 夜间 runners, including both DeepSeek-V4-Flash-DSpark-Static and DeepSeek-V4-Flash-DSpark-

#### 2026-11-12

- [Issue #21538](https://github.com/vllm-project/vllm-ascend/issues/21538) 已关闭
  - 中文：夜间 Daily test failure on 2026-11-11 12:00 - please check
  - 原文：Nightly Daily test failure on 2026-11-11 12:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 12:00 on 2026-11-11. Failed on: DeepSeek-V4-Flash-W8A8-A3 Failed 测试用例: - test single node — RuntimeError: Server at 0.0.0.0 exited unexpectedly. Failed run(s): Merged PRs in
- [Issue #21515](https://github.com/vllm-project/vllm-ascend/issues/21515) 已关闭
  - 中文：夜间 Daily test failure on 2026-11-11 08:00 - please check
  - 原文：Nightly Daily test failure on 2026-11-11 08:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 08:00 on 2026-11-11. Failed on: DeepSeek-V4-Flash-W8A8-A3, Kimi-K2.6-w4a8-A3, MiniMax-M3-BF16-A3 Failed 测试用例: - test single node — AssertionError: some aisbench cases failed,
- [Issue #20077](https://github.com/vllm-project/vllm-ascend/issues/20077) 已关闭
  - 中文：夜间 Daily test failure on 2026-10-28 12:00 - please check
  - 原文：Nightly Daily test failure on 2026-10-28 12:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 12:00 on 2026-10-28. Failed on: DeepSeek-V4-Flash-W8A8-A3 Failed 测试用例: - test single node — AssertionError: some aisbench cases failed, info were shown above. Failed run(s):
- [Issue #20530](https://github.com/vllm-project/vllm-ascend/issues/20530) 已关闭
  - 中文：夜间 Daily test failure on 2026-11-01 08:00 - please check
  - 原文：Nightly Daily test failure on 2026-11-01 08:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 08:00 on 2026-11-01. Failed on: a3-4 card-(part 2-5), DeepSeek-V4-Flash-W8A8-A3, Qwen3-32B-QuaRot, Kimi-K2.6-w4a8-A3, MiniMax-M3-BF16-A3, glm-5.2-w4a8-dspark Failed 测试用例: - t
- [Issue #19779](https://github.com/vllm-project/vllm-ascend/issues/19779) 已关闭
  - 中文：夜间 Daily test failure on 2026-10-26 08:00 - please check
  - 原文：Nightly Daily test failure on 2026-10-26 08:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 08:00 on 2026-10-26. Failed on: a2-1 card-(part 4-7), DeepSeek-V4-Flash-W8A8-A3 Failed 测试用例: - TestPauseResume::test pause mode keep resumes frozen request — RuntimeError: vl
- [Issue #19830](https://github.com/vllm-project/vllm-ascend/issues/19830) 已关闭
  - 中文：夜间 Daily test failure on 2026-10-26 08:00 - please check
  - 原文：Nightly Daily test failure on 2026-10-26 08:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 08:00 on 2026-10-26. Failed on: a2-1 card-(part 4-7), DeepSeek-V4-Flash-W8A8-A3 Failed 测试用例: - TestPauseResume::test pause mode keep resumes frozen request — RuntimeError: vl
- [Issue #19829](https://github.com/vllm-project/vllm-ascend/issues/19829) 已关闭
  - 中文：夜间 Daily test failure on 2026-10-26 08:00 - please check
  - 原文：Nightly Daily test failure on 2026-10-26 08:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 08:00 on 2026-10-26. Failed on: a2-1 card-(part 4-7), DeepSeek-V4-Flash-W8A8-A3 Failed 测试用例: - TestPauseResume::test pause mode keep resumes frozen request — RuntimeError: vl
- [Issue #19343](https://github.com/vllm-project/vllm-ascend/issues/19343) 已关闭
  - 中文：夜间 Daily test failure on 2026-10-21 12:00 - please check
  - 原文：Nightly Daily test failure on 2026-10-21 12:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 12:00 on 2026-10-21. Failed on: a3-4 card-(part 2-5), DeepSeek-V4-Flash-W8A8-A3 Failed 测试用例: - test deepseek v4 w4a8 tp4 basic greedy — psutil.NoSuchProcess: process no longe

#### 2026-11-11

- [PR #21631](https://github.com/vllm-project/vllm-ascend/pull/21631) 进行中
  - 中文：[Feature] 新增 Ascend overlay for deepseek-ai/DeepSeek-V4-Flash
  - 原文：[Feature] Add Ascend overlay for deepseek-ai/DeepSeek-V4-Flash
  - 说明：Closing: accidentally opened by platform E2E verification against a test batch (tuning 230420). The existing community-maintained overlay at this path must not be overwritten by auto-generated test data. Sorry for the noise. - vLLM main:

#### 2026-11-10

- [PR #20263](https://github.com/vllm-project/vllm-ascend/pull/20263) 已关闭
  - 中文：[CI] 新增 DeepSeek-V4-Flash Mooncake 池化 coverage on A3
  - 原文：[CI] Add DeepSeek-V4-Flash Mooncake pooling coverage on A3
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [PR #21438](https://github.com/vllm-project/vllm-ascend/pull/21438) 已合并
  - 中文：[Doc][Misc] Rectify A3 DeepSeek V4 Flash model tutorial deployment for main
  - 说明：This PR 更新 the DeepSeek-V4-Flash tutorial deployment configurations for v30. It corrects the parameter from to in the A3 series deployment examples to prevent potential out-of-显存 (OOM) issues during short-序列 deployment. It al
- [PR #21436](https://github.com/vllm-project/vllm-ascend/pull/21436) 已合并
  - 中文：[Doc][Misc] Rectify A3 DeepSeek V4 Flash model tutorial deployment for v32
  - 说明：This PR 更新 the DeepSeek-V4-Flash tutorial deployment configurations for v30. It corrects the parameter from to in the A3 series deployment examples to prevent potential out-of-显存 (OOM) issues during short-序列 deployment. It al
- [PR #21222](https://github.com/vllm-project/vllm-ascend/pull/21222) 已合并
  - 中文：[Doc][Misc] Rectify A3 DeepSeek V4 Flash model tutorial deployment for v30
  - 说明：This PR 更新 the DeepSeek-V4-Flash tutorial deployment configurations for v30. It corrects the --max-model-len parameter from 1048576 to 512000 in the A3 series deployment examples to prevent potential out-of-显存 (OOM) issues during s
- [Issue #20563](https://github.com/vllm-project/vllm-ascend/issues/20563) 已关闭
  - 中文：[Recipes] overlay 无法更新 DeepSeek-V4-Flash 的 A3 配置（新增-only 与 modes.variants 限制）
  - 原文：[Recipes] overlay 无法更新 DeepSeek-V4-Flash 的 A3 配置（add-only 与 modes.variants 限制）
  - 说明：现象 尝试用 recipes/overlays/deepseek-ai/DeepSeek-V4-Flash.yaml 更新 Ascend 910C（A3）的实测配置（ v0.30.0rc2-a3 ），CI Recipes / Validate 三种写法全部失败： 1. 新增 variant（ ascend w8a8 mtp a3 / ascend w8a8 dspark a3 ）： features.spec 解码 has no mode available fo
- [PR #18630](https://github.com/vllm-project/vllm-ascend/pull/18630) 已关闭
  - 中文：【特点】【WeightTransfer】支持DeepSeek-V4 Flash Vision权重转移
  - 原文：[Feature][WeightTransfer] Support DeepSeek-V4 Flash Vision weight transfer
  - 说明：Adds a DeepSeek-V4-Flash-Vision lane to the one-card NPU IPC 权重-transfer e2e test, and fixes the defects in the --启用-sleep-mode + layerwise 权重-更新 + ACL-graph-replay path that the multimodal model exposes. The vision tower is
- [PR #19248](https://github.com/vllm-project/vllm-ascend/pull/19248) 已关闭
  - 中文：[BugFix][WeightTransfer] 修复 DeepSeek-V4 Flash Vision reload across sleep and wake
  - 原文：[BugFix][WeightTransfer] Fix DeepSeek-V4 Flash Vision reload across sleep and wake
  - 说明：Adds a one-card DeepSeek-V4 Flash Vision NPU IPC 权重-transfer lane and fixes the sleep → wake → layerwise reload → graph replay path. This follows 18630 and reuses the already-merged Worker sleep preserve parameter names mechanism from 1

#### 2026-11-09

- [Issue #21335](https://github.com/vllm-project/vllm-ascend/issues/21335) 进行中
  - 中文：[Doc] Feedback for `/en/v0.30.0/tutorials/models/DeepSeek-V4-Flash.html`，启动模型报HCCL函数错误：hcclGetRootInfo(&hcclID)，错误代码为19（调用网络API失败）
  - 原文：[Doc]: Feedback for `/en/v0.30.0/tutorials/models/DeepSeek-V4-Flash.html`，启动模型报HCCL函数错误：hcclGetRootInfo(&hcclID)，错误代码为19（调用网络API失败）
  - 说明：[multiproc executor.py:944][ERROR] 📚 The doc issue A2单机用vllm v0.30启动DeepSeek V4 Flash，报HCCL函数错误：hcclGetRootInfo(&hcclID)，错误代码为19（调用网络API失败）下面为错误详情： Worker TP0 EP0 pid=8713) ERROR 11-09 11:23:33 2026-11-09-11:23:31 (PID:8713, Device:0, Ran

### DeepSeek V4 Pro

#### 2026-12-03

- [PR #22606](https://github.com/vllm-project/vllm-ascend/pull/22606) 已合并
  - 中文：[Doc][配方] 添加 DeepSeek-V4-Pro Ascend 覆盖层
  - 原文：[Doc][Recipe] Add DeepSeek-V4-Pro Ascend overlay
  - 说明：Adds the Huawei-scoped recipe overlay for DeepSeek-V4-Pro: recipes/overlays/deepseek-ai/DeepSeek-V4-Pro.yaml vllm-project/vllm already ships the base recipe recipes/models/deepseek-ai/DeepSeek-V4-Pro.yaml with no Ascend content, so this is

#### 2026-11-30

- [Issue #9131](https://github.com/vllm-project/vllm-ascend/issues/9131) 已关闭
  - 中文：[Bug] v0.18.0 DeepSeek-V4-Pro reasoning截断：finish_reason=stop 但推理未完成、content 为 null
  - 原文：[Bug]: v0.18.0 DeepSeek-V4-Pro reasoning截断：finish_reason=stop 但推理未完成、content 为 null
  - 说明：环境信息 项目 值 ------ ----- 模型 DeepSeek-V4-Pro (W4A8 量化 + MTP) 推理框架 vllm + vllm-ascend (社区镜像 v0.18.0) 部署方式 2 节点 × 8 卡 TP，DP=4 NPU 昇腾 max-model-len 16384 max-num-batched-tokens 4096 max-num-seqs 4 问题描述 对同一个 curl 请求多次调用（并发或串连均可）， 概率性复现 reasoning 字
- [Issue #8994](https://github.com/vllm-project/vllm-ascend/issues/8994) 已关闭
  - 中文：[Bug] v0.18.0 社区镜像运行 DeepSeek-V4-Pro/Flash 时出现复读问题
  - 原文：[Bug]: v0.18.0 社区镜像运行 DeepSeek-V4-Pro/Flash 时出现复读问题

#### 2026-11-27

- [PR #23563](https://github.com/vllm-project/vllm-ascend/pull/23563) 进行中
  - 中文：[Doc] 将 DeepSeek-V4-Pro 950DT PD 分离更新为 PP4/PCP4
  - 原文：[Doc] Update DeepSeek-V4-Pro 950DT PD separation to PP4/PCP4
  - 说明：更新 the DeepSeek-V4-Pro deployment tutorial for Ascend 950DT PD separation and KV 缓存 Pool scenarios: - Change PP2/PCP8 to PP4/PCP4 - 更新 VLLM PP LAYER PARTITION from "32,29" to "16,16,16,13" - Sync the recommended 配置 tab

#### 2026-11-26

- [PR #23409](https://github.com/vllm-project/vllm-ascend/pull/23409) 草稿
  - 中文：[Doc][配方] 为 DeepSeek-V4-Pro 添加 A3 PD 预设
  - 原文：[Doc][Recipe] Add A3 PD preset for DeepSeek-V4-Pro
  - 说明：新增 an opt-in Ascend A3 PD preset for DeepSeek-V4-Pro using the W4A8 0813 检查点 and the v0.32.0rc1 A3 image. It uses two 预填充 nodes (DP1, TP2, PCP8, PP2) and two 解码 nodes (global DP16, TP2), with MRV2, DSpark, and MooncakeConnec
- [Issue #22397](https://github.com/vllm-project/vllm-ascend/issues/22397) 已关闭
  - 中文：[Doc] Feedback for `/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4-Pro.html`
  - 原文：[Doc]: Feedback for `/zh-cn/v0.32.0rc/tutorials/models/DeepSeek-V4-Pro.html`
  - 说明：📚 The doc issue 解码 node 0 python launch online dp.py --dp-size 4 --tp-size 8 --dp-size-local 1 --dp-rank-start 0 --dp-address xx.xx.xx.2 --dp-rpc-port 12321 --vllm-start-port 8000 解码 node 1 python launch online dp.py --dp-size 4 --
- [PR #23246](https://github.com/vllm-project/vllm-ascend/pull/23246) 已合并
  - 中文：[Doc] 修复 解码 DP address in DeepSeek-V4-Pro PD launch commands
  - 原文：[Doc] Fix Decode DP address in DeepSeek-V4-Pro PD launch commands
  - 说明：Fixes 22397. The DeepSeek-V4-Pro 1P1D examples start the four 解码 nodes with local ip=xx.xx.xx.5/6/7/8 , but their launch online dp.py commands still pass --dp-address xx.xx.xx.2 , which belongs to the 预填充 pool. --dp-address is the D
- [PR #23301](https://github.com/vllm-project/vllm-ascend/pull/23301) 已合并
  - 中文：[Doc] 修复 解码 DP address in DeepSeek-V4-Pro PD launch commands
  - 原文：[Doc] Fix Decode DP address in DeepSeek-V4-Pro PD launch commands
  - 说明：Fixes 22397 for the releases/v0.30.0 branch. The DeepSeek-V4-Pro 1P1D examples start the four 解码 nodes with local ip=xx.xx.xx.5/6/7/8 , but their launch online dp.py commands still pass --dp-address xx.xx.xx.2 , which belongs to the Pre
- [PR #23302](https://github.com/vllm-project/vllm-ascend/pull/23302) 已合并
  - 中文：[Doc] 修复 解码 DP address in DeepSeek-V4-Pro PD launch commands
  - 原文：[Doc] Fix Decode DP address in DeepSeek-V4-Pro PD launch commands
  - 说明：Fixes 22397 for the releases/v0.32.0rc branch. The DeepSeek-V4-Pro 1P1D examples start the four 解码 nodes with local ip=xx.xx.xx.5/6/7/8 , but their launch online dp.py commands still pass --dp-address xx.xx.xx.2 , which belongs to the P

#### 2026-11-25

- [PR #23242](https://github.com/vllm-project/vllm-ascend/pull/23242) 进行中
  - 中文：[Doc] 修复DeepSeek-V4-Pro指南中的混合DP节点启动问题
  - 原文：[Doc] Fix hybrid DP node startup in DeepSeek-V4-Pro guide
  - 说明：Fixes 22991. The reported failure is Remote engine 1 must not use --headless in external or hybrid dp lb mode . The affected non-master commands set --data-parallel-start-rank and therefore must not 禁用 their API servers. This PR 移除
- [PR #22438](https://github.com/vllm-project/vllm-ascend/pull/22438) 已合并
  - 中文：[Doc][配方] 添加 deepseek-ai/DeepSeek-V4-Pro Ascend 配方覆盖
  - 原文：[Doc][Recipe] Add deepseek-ai/DeepSeek-V4-Pro Ascend recipe overlay
  - 说明：[Doc][Recipe] PR title 新增 deepseek-ai/DeepSeek-V4-Pro Ascend recipe overlay Summary 新增 an Atlas 800I A2 (910B4) W4A8 overlay for DeepSeek-V4-Pro: a four-node co-located pool, DP4 x TP8 with expert parallelism (EP32), one local DP rank per

#### 2026-11-24

- [Issue #22991](https://github.com/vllm-project/vllm-ascend/issues/22991) 进行中
  - 中文：模型教程：DeepSeek-V4-Pro章节的多节点部署的node1节点的模型启动脚本“--headless”参数执行报错
  - 说明：📚 The doc issue DeepSeek-V4-Pro章节的多节点部署的node1节点的模型启动脚本“--headless”参数执行报错，该参数非必要 <img width="865" height="151" alt="图片" src=" / Suggest a potential alternative/修复 建议在node1节点的启动脚本中删除该参数，并添加负载均衡的说明，避免请求只在node0节点处理。 <img width="1817" height="

#### 2026-11-20

- [PR #22395](https://github.com/vllm-project/vllm-ascend/pull/22395) 已合并
  - 中文：[CI] 更新 the 测试用例 of DeepSeek-V4-Pro-0813-w4a8
  - 原文：[CI] update the test case of DeepSeek-V4-Pro-0813-w4a8
  - 说明：更新 the model version No By running the 测试用例 - vLLM main:

#### 2026-11-19

- [PR #22436](https://github.com/vllm-project/vllm-ascend/pull/22436) 进行中
  - 中文：[Doc] 修复 DeepSeek-V4-Pro PD 启动命令中的解码 DP 地址
  - 原文：[Doc] fix Decode DP address in DeepSeek-V4-Pro PD launch commands
  - 说明：Summary The DeepSeek-V4-Pro PD deployment example sets the 解码 nodes to local ip=xx.xx.xx.5/6/7/8 , but the 解码 launch online dp.py commands use --dp-address xx.xx.xx.2 . That address is not 解码 node 0 and contradicts the launch te

#### 2026-11-11

- [PR #19670](https://github.com/vllm-project/vllm-ascend/pull/19670) 已关闭
  - 中文：[Doc][v0.30.0] 新增 Memcache KV 缓存 Pool deployment to DeepSeek-V4-Pro Tutorial for v0.30.0
  - 原文：[Doc][v0.30.0] Add Memcache KV Cache Pool deployment to DeepSeek-V4-Pro Tutorial for v0.30.0
  - 说明：This pull request adds a new section (Section 5.3) to the DeepSeek-V4-Pro tutorial documentation. This section provides a comprehensive guide for deploying a multi-node 预填充-解码 (PD) separation setup using the Memcache KV 缓存 Pool o

#### 2026-11-09

- [PR #17765](https://github.com/vllm-project/vllm-ascend/pull/17765) 已关闭
  - 中文：[CI][MRV2] 更新 existing DeepSeek V4 Pro PD cases for DSpark
  - 原文：[CI][MRV2] Update existing DeepSeek V4 Pro PD cases for DSpark
  - 说明：更新 the existing DeepSeek-V4-Pro-w4a8-1M-PD.yaml and DeepSeek-V4-Pro-w4a8-前缀-缓存-PD.yaml cases to use the four-node DSpark/MRV2 deployment configurations with Eco-Tech/DeepSeek-V4-Pro-0813-w4a8 . Keep both existing case names, all

### DeepSeek V3.1

#### 2026-12-03

- [PR #24392](https://github.com/vllm-project/vllm-ascend/pull/24392) 进行中
  - 中文：[BugFix][MLA] 禁用 PROLOG_V3 writer when static W8A8 projections carry quant_bias
  - 原文：[BugFix][MLA] Disable PROLOG_V3 writer when static W8A8 projections carry quant_bias
  - 说明：Fixes 23953. On static W8A8 检查点 (such as DeepSeek-V3.1-Terminus-w8a8-mtp-QuaRot ), AscendW8A8LinearMethod projections ( 融合 qkv a proj , q proj ) carry per-channel INT32 quant bias (including input-offset compensation) and static

#### 2026-12-01

- [PR #22604](https://github.com/vllm-project/vllm-ascend/pull/22604) 已合并
  - 中文：[Doc][配方] 添加 DeepSeek-V3.1 Ascend 覆盖层
  - 原文：[Doc][Recipe] Add DeepSeek-V3.1 Ascend overlay
  - 说明：Adds the Huawei-scoped recipe overlay for DeepSeek-V3.1: recipes/overlays/deepseek-ai/DeepSeek-V3.1.yaml vllm-project/vllm already ships the base recipe recipes/models/deepseek-ai/DeepSeek-V3.1.yaml with no Ascend content, so this is an 新增

### DeepSeek V3

#### 2026-12-01

- [PR #23979](https://github.com/vllm-project/vllm-ascend/pull/23979) 草稿
  - 中文：[Feature][KV Pool] 新增 compact MemCache keys for configured shards
  - 原文：[Feature][KV Pool] Add compact MemCache keys for configured shards
  - 说明：A full-block MemCache key repeats the physical shard identity for every cached block. This is expensive in large 元数据 indexes. The ordinary DeepSeek-V3 example in the documentation uses 153 ASCII bytes. The single-group layerwise exampl

### DeepSeek R1

#### 2026-11-18

- [Issue #2086](https://github.com/vllm-project/vllm-ascend/issues/2086) 已关闭
  - 中文：[Usage]: 是否支持两台8卡的机器通过直连的方式部署？
  - 说明：当前两台8卡（ascend910B3）的机器通过交换机组网的方式部署deepseek-R1-W8A8，想请教一下，是否支持两台8卡（ascend910B3）的机器通过直连的方式部署deepseek-R1-W8A8？

#### 2026-11-13

- [PR #21854](https://github.com/vllm-project/vllm-ascend/pull/21854) 进行中
  - 中文：[Doc][Feature] 新增 DeepSeek-R1-Distill-Qwen-32B 支持
  - 原文：[Doc][Feature] Add DeepSeek-R1-Distill-Qwen-32B support
  - 说明：This PR adds community model 支持 for DeepSeek-R1-Distill-Qwen-32B, including: - An end-to-end 精度 配置 ( tests/e2e/models/configs/DeepSeek-R1-Distill-Qwen-32B.yaml ) with TP=4, BF16 on Atlas A2, registered in 精度.txt

#### 2026-11-11

- [Issue #21564](https://github.com/vllm-project/vllm-ascend/issues/21564) 已关闭
  - 中文：[User Story] Ascend310P3上固定1.5B模型的28层解码 MegaKernel案例
  - 原文：[User Story] Ascend310P3上固定1.5B模型的28层Decode MegaKernel案例
  - 说明：Title Ascend310P3单请求推理的28层MegaKernel实现、增量收益与数值验证。 About / Introduction 项目研究资源受限的边缘推理，在开发服务器的Ascend310P3上评估DeepSeek-R1-Distill-Qwen-1.5B原FP16模型。vLLM-Ascend负责请求、KV缓存、预填充、图执行和采样，项目实现可选的解码模型主体。 公开参考实现与结果采用固定提交 660bda0fd19f51266953326d5e

### DeepSeek V3.2

#### 2026-11-13

- [Issue #21760](https://github.com/vllm-project/vllm-ascend/issues/21760) 进行中
  - 中文：[Bug][MRV2] Burst arrivals during a 预填充 step cause a TTFT tail on DP2/TP8/EP (bs4/2048)
  - 原文：[Bug][MRV2] Burst arrivals during a prefill step cause a TTFT tail on DP2/TP8/EP (bs4/2048)
  - 说明：On a single exclusive Atlas 800T A3 (16 NPU), DeepSeek V3.2 W8A8 with DP2 + TP8 + EP, MTP3, FULL 解码 ONLY , a burst of 4 requests at seq=2048 is sometimes coalesced into fewer 预填充 steps and sometimes 拆分. When it splits, the traili

## Qwen

### Qwen3.5

#### 2026-12-03

- [PR #20979](https://github.com/vllm-project/vllm-ascend/pull/20979) 已合并
  - 中文：[Doc][Recipe] 新增 first-party A3 (ascend_910c) validation and W8A8 TP16 variant for Qwen3.5-397B-A17B
  - 原文：[Doc][Recipe] Add first-party A3 (ascend_910c) validation and W8A8 TP16 variant for Qwen3.5-397B-A17B
  - 说明：The initial overlay import for Qwen/Qwen3.5-397B-A17B ( 19381) carries only the two 950DT variants (W8A8 / W4A4-mxfp4) extracted from the vLLM base recipe, with ascend 950dt: verified . No Atlas 800I A3 (ascend 910c) 配置 existed u
- [PR #21193](https://github.com/vllm-project/vllm-ascend/pull/21193) 已关闭
  - 中文：[Performance][Model][v0.32.0rc] 启用 Qwen4Exp device preprocessing and host ViT 元数据
  - 原文：[Performance][Model][v0.32.0rc] Enable Qwen4Exp device preprocessing and host ViT metadata
  - 说明：Qwen4Exp (Qwen3.8-Flash-Next) inherits the upstream multimodal processor and therefore misses the Ascend raw-image preprocessing path already used by Qwen3.5-VL. Register the existing Ascend processor and preprocessing mixin while preservin
- [PR #24373](https://github.com/vllm-project/vllm-ascend/pull/24373) 草稿
  - 中文：[Refactor] Integrate RecoverSSM for A5 Next and A3 Qwen3.5-397B
  - 说明：Integrate RecoverSSM for A5 Qwen4Exp / Flash Next and A3 Qwen3.5-397B , paired with 24372. Keep Next-specific PLE, draft isolation and pooled 缓存 layout under models/qwen4 exp/ ; share GDN 元数据, per-group Commit ownership and persiste
- [PR #24372](https://github.com/vllm-project/vllm-ascend/pull/24372) 草稿
  - 中文：[Feature][Ops] 新增 standalone Ascend A5/A3 TileLang GDN RecoverSSM 内核
  - 原文：[Feature][Ops] Add standalone Ascend A5/A3 TileLang GDN RecoverSSM kernels
  - 说明：Provide tensor-only TileLang GDN Verify/Compact/Commit for A5 and the measured FP32 A3 Qwen3.5-397B path. Model admission, 缓存 ownership and graph scheduling belong to companion 24373. The A3 recovery entrypoint receives tensors and prebo

#### 2026-12-02

- [PR #24363](https://github.com/vllm-project/vllm-ascend/pull/24363) 进行中
  - 中文：[BugFix] Load quantized Qwen3.5 共享-expert gates on Ascend
  - 原文：[BugFix] Load quantized Qwen3.5 shared-expert gates on Ascend
  - 说明：Ascend ModelSlim 检查点 may store Qwen3.5/Qwen3-Next 共享专家 gate as W8A8 DYNAMIC (including MTP), while upstream constructs that linear with quant 配置=None . This makes 权重 加载 fail on 共享专家 gate.权重 scale o
- [PR #24343](https://github.com/vllm-project/vllm-ascend/pull/24343) 进行中
  - 中文：[Performance][Qwen3.5] 融合 inline RoPE 缓存 gather and unit offset in AscendQwen3NextAttention
  - 原文：[Performance][Qwen3.5] Fuse inline RoPE cache gather and unit offset in AscendQwen3NextAttention
  - 说明：[positions] In AscendQwen3NextAttention.forward ( vllm ascend/patch/worker/patch qwen3 5.py ), the multimodal RoPE path still materializes self.rotary emb.cos sin 缓存 , casts it to qkv.dtype , and allocates 1.0 + self.q norm.权重 / 1.0 +
- [PR #22265](https://github.com/vllm-project/vllm-ascend/pull/22265) 已合并
  - 中文：[Doc][配方] 为 Qwen3.5-27B/Qwen3.6-27B 添加并对齐 Ascend 覆盖层
  - 原文：[Doc][Recipe] Add and align Ascend overlays for Qwen3.5-27B / Qwen3.6-27B
  - 说明：Adds the Ascend overlay for Qwen/Qwen3.5-27B and aligns Qwen/Qwen3.6-27B with the v0.30.0 line. Both changes are Huawei-scoped. - recipes/overlays/Qwen/Qwen3.5-27B.yaml (new) : default BF16 TP2; ascend w8a8 a3 (TP2 + DP8, 133120 context, MT
- [PR #24301](https://github.com/vllm-project/vllm-ascend/pull/24301) 进行中
  - 中文：[Doc] 新增 Qwen3.5-397B-A17B pooled PD guides and 切换 A3 PD to MooncakeConnectorV2
  - 原文：[Doc] Add Qwen3.5-397B-A17B pooled PD guides and switch A3 PD to MooncakeConnectorV2
  - 说明：Adds the Qwen3.5-397B-A17B MemCache-pooled PD documentation on top of the current main (base ece89b0 ) and closes the inconsistencies that are still open in the two existing documentation PRs listed at the bottom. - 新增 the pooled PD sectio
- [PR #23352](https://github.com/vllm-project/vllm-ascend/pull/23352) 已合并
  - 中文：[Feature][xlite] 支持 GLM-5.3-Flash and Qwen3.5 on the xlite backend
  - 原文：[Feature][xlite] Support GLM-5.3-Flash and Qwen3.5 on the xlite backend
  - 说明：[Refactor][xlite] This PR enables the xlite (GVirt) backend for two model families on vLLM-Ascend, together with the fixes 必填 to serve them correctly on the vLLM 0.34 stack: - Centralize 权重 binding helpers : consolidates duplicate
- [PR #24287](https://github.com/vllm-project/vllm-ascend/pull/24287) 已关闭
  - 中文：[Doc] 更新 Qwen3.5 pooled PD and use MooncakeConnectorV2 on A3 (supersedes #24081)
  - 原文：[Doc] Update Qwen3.5 pooled PD and use MooncakeConnectorV2 on A3 (supersedes #24081)
  - 说明：This PR supersedes 24081. It carries the same documentation change (Qwen3.5-397B-A17B pooled PD on 950DT and A3, and MooncakeConnectorV2 for the A3 PD recipes) plus two consistency fixes found during review: - Section 5.9.2 described the A3
- [PR #24189](https://github.com/vllm-project/vllm-ascend/pull/24189) 已合并
  - 中文：[Doc] Polish Qwen3.5/3.6/3.8-27B deployment tutorials
  - 说明：This PR polishes the Qwen3.5-27B / Qwen3.6-27B / Qwen3.8-27B deployment tutorials: 1. Replace hardcoded docker image tags (e.g. qwen3.8-a5 , v0.23.0-310p ) with the {{ vllm ascend version }} template variable, so the tutorials stay in sync
- [PR #24195](https://github.com/vllm-project/vllm-ascend/pull/24195) 进行中
  - 中文：[Feature][Model] 融合 MC2 comm+GEMM operators for dense-SP W8A8 int8 layers on A3
  - 原文：[Feature][Model] Fuse MC2 comm+GEMM operators for dense-SP W8A8 int8 layers on A3
  - 说明：Fuses the MC2 matmul-collective operators into the dense 序列-parallel path for W8A8 dynamic-quant int8 models on A3 (Qwen3.5 dense family, stacked on the dense-SP infrastructure of 20756): - AllGather + GEMM fusion : the 序列 all-g

#### 2026-12-01

- [PR #24081](https://github.com/vllm-project/vllm-ascend/pull/24081) 进行中
  - 中文：[Doc] 更新 Qwen3.5 pooled PD and use MooncakeConnectorV2 on A3
  - 原文：[Doc] Update Qwen3.5 pooled PD and use MooncakeConnectorV2 on A3
  - 说明：This PR brings the documentation commits from 23955 together with the A3 Mooncake 更新 in one change targeting main . - 补充文档 MemCache-pooled PD for Qwen3.5-397B-A17B on 950DT and A3, and 更新 the 950DT W4A8C8 launch 配置. -
- [Issue #24077](https://github.com/vllm-project/vllm-ascend/issues/24077) 进行中
  - 中文：[Bug][Upstream] MTP aligned_indices Triton 内核 fails TritonToUnstructure MLIR compilation case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py
  - 原文：[Bug][Upstream]: MTP aligned_indices Triton kernel fails TritonToUnstructure MLIR compilation case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py
- [Issue #9873](https://github.com/vllm-project/vllm-ascend/issues/9873) 已关闭
  - 中文：[Bug] Qwen 3.5 397b DP=2 with TP=8 on Ascend 910_9391 causes HCCL vector core exception (AIV AllGather MTE out-of-range)
  - 说明：When launching vLLM with --dp 2 --tp 8 on Ascend 910 9391 (A3 pod, 16 NPU), the DP1 worker processes 崩溃 during initialization with an HCCL vector core exception. The error originates from the aiv all gather int32 t 内核 where an MTE in
- [PR #24032](https://github.com/vllm-project/vllm-ascend/pull/24032) 进行中
  - 中文：[Doc] Polish Qwen3.5/3.6/3.8-27B deployment tutorials
  - 说明：This PR polishes the Qwen3.5-27B / Qwen3.6-27B / Qwen3.8-27B deployment tutorials: 1. Replace hardcoded docker image tags (e.g. qwen3.8-a5 , v0.23.0-310p ) with the {{ vllm ascend version }} template variable, so the tutorials stay in sync
- [PR #23396](https://github.com/vllm-project/vllm-ascend/pull/23396) 已关闭
  - 中文：[Doc] 更新 Qwen3.5-397B-A17B 教程，以使用 Model Runner V2
  - 原文：[Doc] Update Qwen3.5-397B-A17B tutorial to use Model Runner V2
  - 说明：现在 vllm 和 vllm-ascend 都已经移除了 MRV1（显式设置 VLLM USE V2 MODEL RUNNER=0 启动会直接报错），这里把 Qwen3.5-397B-A17B.md 教程里的启动脚本和对应参数说明统一改成 VLLM USE V2 MODEL RUNNER=1 （Model Runner V2）。 Fixes 23359 无，仅更新文档。 本地跑过了
- [PR #23972](https://github.com/vllm-project/vllm-ascend/pull/23972) 草稿
  - 中文：[Feature][A3] Integrate Qwen3.5-397B TileLang RecoverSSM for PD 服务
  - 原文：[Feature][A3] Integrate Qwen3.5-397B TileLang RecoverSSM for PD serving
  - 说明：启用 opt-in RecoverSSM for Qwen3.5-397B-A17B on Ascend A3 , including an FP32 TileLang backend and the framework wiring needed for disaggregated 服务. This consolidates the relevant framework work from 23310 / 23335 and the A3 内核 a

#### 2026-11-30

- [PR #23955](https://github.com/vllm-project/vllm-ascend/pull/23955) 进行中
  - 中文：[Doc] 新增 Qwen3.5-397B-A17B pooled PD deployment on 950DT
  - 原文：[Doc] Add Qwen3.5-397B-A17B pooled PD deployment on 950DT
  - 说明：Adds a 950DT UB pooled deployment example for Qwen3.5-397B-A17B W4A8C8. It documents MetaService, the in-process MemCache DRAM pool, and complete 预填充 and 解码 launchers using Mooncake V2 and AscendStore. - 更新 the existing 950DT
- [PR #23944](https://github.com/vllm-project/vllm-ascend/pull/23944) 草稿
  - 中文：[Performance][SpecDecode] Use device-side FA3 for single-token Qwen MTP
  - 说明：启用 device-side FA3 tiling for full-注意力 layers in eligible Qwen3-Next and Qwen3.5-family deployments using single-token MTP on Ascend A2/A3. This covers the target verification and the native MTP draft. The MTP draft uses the targe
- [PR #23866](https://github.com/vllm-project/vllm-ascend/pull/23866) 进行中
  - 中文：[BugFix][Model] 对齐 Qwen3.5-VL NPU image normalization with Hugging Face
  - 原文：[BugFix][Model] Align Qwen3.5-VL NPU image normalization with Hugging Face
  - 说明：21797 reports a train–inference logprob 回退 with Qwen3.5-VL NPU image preprocessing in verl GRPO. On vLLM-Ascend v0.30.0, the reported step-1 MAE was 0.0479 with NPU preprocessing and 0.0143 with CPU preprocessing (3.35×). This PR ad
- [PR #21582](https://github.com/vllm-project/vllm-ascend/pull/21582) 已合并
  - 中文：[BugFix][Attention] 遵循 EncoderOnlyAttentionSpec in Ascend 注意力 元数据
  - 原文：[BugFix][Attention] Honor EncoderOnlyAttentionSpec in Ascend attention metadata
  - 说明：Qwen3.5-family hybrid models run bidirectional full-注意力 layers when is causal=False . vLLM marks those layers ENCODER ONLY and the model runner creates an EncoderOnlyAttentionSpec group that keeps no KV 缓存. On GPU, the backend disp
- [Issue #7863](https://github.com/vllm-project/vllm-ascend/issues/7863) 已关闭
  - 中文：[Bug] Qwen3.5-397B w8a8 hybrid deployment returns gdn_attention_core ERROR in high-concurrency 精度 test
  - 原文：[Bug] Qwen3.5-397B w8a8 hybrid deployment returns gdn_attention_core ERROR in high-concurrency precision test
  - 说明：<!-- Failed to upload "service.log" --

#### 2026-11-28

- [PR #22690](https://github.com/vllm-project/vllm-ascend/pull/22690) 已合并
  - 中文：[Ops][Feature] 为 Qwen/Qwen3.5-122B-A10B 添加 Ascend 覆盖层
  - 原文：[Ops][Feature] Add Ascend overlay for Qwen/Qwen3.5-122B-A10B
  - 说明：新增 the Huawei Ascend hardware overlay for Qwen/Qwen3.5-122B-A10B under recipes/overlays/ , carrying the NPU-specific launch arguments, environment, image pin and strategy 支持 captured from a live vLLM-Ascend deployment. Does this PR in
- [PR #23590](https://github.com/vllm-project/vllm-ascend/pull/23590) 进行中
  - 中文：[BugFix][v0.30.0] 修复 Qwen, GLM and DeepSeek 权重 reload
  - 原文：[BugFix][v0.30.0] Fix Qwen, GLM and DeepSeek weight reload
  - 说明：修复 repeated 权重 reload and constant-buffer handling on the matched vLLM v0.30.0 baseline for Qwen3.5-VL, GLM-5.3-Flash and DeepSeek-V4 Flash Vision. Integrates the release repairs from 23627 and 23629 with repository 回退 tests. T

#### 2026-11-27

- [Issue #23556](https://github.com/vllm-project/vllm-ascend/issues/23556) 进行中
  - 中文：[Bug] DeepSeekv4.1 qwen3.8 qwen3.5 多卡推理均出线快慢卡问题，造成性能下降。
  - 原文：[Bug]: DeepSeekv4.1 qwen3.8 qwen3.5 多卡推理均出线快慢卡问题，造成性能下降。
- [Issue #23499](https://github.com/vllm-project/vllm-ascend/issues/23499) 进行中
  - 中文：[Bug]：MTP（qwen3_5_mtp）多请求并发解码首步 EngineCore 崩溃——spec_decode proposer block table 形状不匹配（310P3，vllm-ascend v0.30.0）
  - 原文：[Bug]: MTP（qwen3_5_mtp）多请求并发解码首步 EngineCore 崩溃——spec_decode proposer block table 形状不匹配（310P3, vllm-ascend v0.30.0）
- [Issue #23498](https://github.com/vllm-project/vllm-ascend/issues/23498) 进行中
  - 中文：[Bug]：Qwen3.5-4B（qwen3_5 hybrid GDN+full 混合架构）开启 LoRA 后，prefill 性能下降约 5.6 倍，decode 性能下降约 1.9 倍（310P3/Atlas 300I Duo，vllm-ascend v0.30.0）
  - 原文：[Bug]: Qwen3.5-4B（qwen3_5 hybrid GDN+full 混合架构）开启 LoRA 后 prefill 劣化约 5.6 倍、decode 劣化约 1.9 倍（310P3 / Atlas 300I Duo，vllm-ascend v0.30.0）
- [Issue #23496](https://github.com/vllm-project/vllm-ascend/issues/23496) 进行中
  - 中文：[Bug]：Qwen3.5-4B（混合 GDN + 全混合架构 + 单层 MTP）开启投机解码（qwen3_5_mtp，K=3）后，decode TPS 无收益，并发下严重负收益（310P3 与 910B，vllm-ascend v0.30.0）
  - 原文：[Bug]: Qwen3.5-4B（hybrid GDN+full 混合架构 + 单层 MTP）开启投机解码（qwen3_5_mtp, K=3）后 decode TPS 无收益、并发下严重负收益（310P3 与 910B，vllm-ascend v0.30.0）
- [Issue #23490](https://github.com/vllm-project/vllm-ascend/issues/23490) 已关闭
  - 中文：[Bug]：Qwen3.5-4B（混合 GDN+全量，单层 MTP）支持推测性解码（qwen3_5_mtp，K=3），在 310P3 和 910B（vllm-ascend v0.30.0）上并发时没有解码 TPS 增益，甚至出现严重退化。
  - 原文：[Bug]: Qwen3.5-4B (hybrid GDN+full, single-layer MTP) enabling speculative decoding (qwen3_5_mtp, K=3) gives no decode TPS gain or even severe regression under concurrency on 310P3 and 910B (vllm-ascend v0.30.0)
- [Issue #23491](https://github.com/vllm-project/vllm-ascend/issues/23491) 已关闭
  - 中文：[Bug]：在 310P3（Atlas 300I Duo，vllm-ascend v0.30.0）上启用 LoRA 的 Qwen3.5-4B（qwen3_5 混合 GDN + 全量）会使预填充（约 5.6 倍）和解码（约 1.9 倍）吞吐量都下降。
  - 原文：[Bug]: Qwen3.5-4B (qwen3_5 hybrid GDN+full) enabling LoRA degrades both prefill (~5.6x) and decode (~1.9x) throughput on 310P3 (Atlas 300I Duo, vllm-ascend v0.30.0)

#### 2026-11-26

- [PR #23440](https://github.com/vllm-project/vllm-ascend/pull/23440) 进行中
  - 中文：[BugFix] 使用区块 quant 配置构建 Qwen3.5 MoE shared_expert_gate
  - 原文：[BugFix] Build Qwen3.5 MoE shared_expert_gate with the block quant config
  - 说明：vLLM builds the Qwen3Next / Qwen3.5 MoE 共享专家 gate (a hidden - 1 projection) with quant 配置=None , so that layer is always created as an unquantized linear. A 检查点 that stores the gate as a quantized tensor therefore cannot
- [PR #23375](https://github.com/vllm-project/vllm-ascend/pull/23375) 进行中
  - 中文：[Refactor] 对 Qwen GQA 和 GDN 使用统一的 KV 缓存分配
  - 原文：[Refactor] Use unified KV cache allocation for Qwen GQA and GDN
  - 说明：This PR extends the unified Model Runner V2 KV 缓存 allocator to Qwen models with qwen3 5 text or qwen3 5 moe text text configs. This includes Qwen3.5 dense and MoE variants and Qwen3.6 检查点 that use those configs. Dense GQA KV tens

#### 2026-11-25

- [PR #21444](https://github.com/vllm-project/vllm-ascend/pull/21444) 已合并
  - 中文：[Performance][DFlash2] Use device-length FA3 for Qwen DFlash2 drafts
  - 说明：On Ascend A2/A3, the 注意力 selector can use FA3 for both the full-注意力 layers in a supported Qwen3-Next or Qwen3.5 hybrid target and the 注意力 layers in its DFlash2 draft. Both roles require the DFlash 投机 method and a
- [Issue #23210](https://github.com/vllm-project/vllm-ascend/issues/23210) 进行中
  - 中文：[Bug] Recurrent degeneration loops (answer-repetition / two-token cycles) in Qwen3.5-122B-A10B long-form generation on Ascend 910C, ~1.6% of samples
  - 原文：[Bug]: Recurrent degeneration loops (answer-repetition / two-token cycles) in Qwen3.5-122B-A10B long-form generation on Ascend 910C, ~1.6% of samples
- [PR #23199](https://github.com/vllm-project/vllm-ascend/pull/23199) 进行中
  - 中文：[Doc][配方]更新 Qwen3.5-397B-A17B.yaml，以支持 Qwen3.5-397B-A17B-w4a8-mtp 的 Ascend 910B
  - 原文：[Doc][recipe]update Qwen3.5-397B-A17B.yaml to support ascend 910B for Qwen3.5-397B-A17B-w4a8-mtp
  - 说明：更新 Qwen3.5-397B-A17B.yaml to 支持 ascend 910B for Qwen3.5-397B-A17B-w4a8-mtp No. Recipes 元数据 only (builder output for Huawei hardware on recipes.vllm.ai), no code, API, or 运行时 b
- [PR #23175](https://github.com/vllm-project/vllm-ascend/pull/23175) 进行中
  - 中文：[CI] Bind Qwen3.5-122B MTP acceptance rates to AIME 2025 on A3
  - 说明：Bind the three MTP draft-position acceptance checks for Qwen3.5-122B-A10B-W8A8-A3 to the AIME 2025 精度 workload. The case also runs a GSM8K performance benchmark, so the counter window must end before its requests begin. Per-benchmark
- [PR #23135](https://github.com/vllm-project/vllm-ascend/pull/23135) 进行中
  - 中文：[BugFix] 在 MRv2 中进行月饼拉取入院后恢复 C8 V 标尺
  - 原文：[BugFix] Restore C8 V scales after Mooncake Pull admission in MRv2
  - 说明：Fixes the C8 MXFP V-scale corruption observed when Mooncake Pull admits a Qwen3.5 request into a physical KV page whose untransferred tail was overwritten by Mamba state copying. The static V scales are 恢复 after the Pull connector's p

#### 2026-11-21

- [PR #22735](https://github.com/vllm-project/vllm-ascend/pull/22735) 进行中
  - 中文：[BugFix][Model] 对齐 Qwen3.5-VL device bicubic resize with separable half-up uint8 resampling
  - 原文：[BugFix][Model] Align Qwen3.5-VL device bicubic resize with separable half-up uint8 resampling
  - 说明：Refs 21797. With mm device do normalize=True (default since 16996), AscendVLPreprocessMixin. resize and patchify runs a single 2D F.interpolate(..., mode="bicubic", 对齐 corners=False, antialias=True) plus clamp(0, 255).round() . Across fi
- [Issue #22689](https://github.com/vllm-project/vllm-ascend/issues/22689) 进行中
  - 中文：[Bug][Ascend 950][Batch Invariance] Two A5 operator-level invariance gaps under MXFP8 + MTP (npu_quant_matmul M-tiling & TND FIA q_len > 1)
  - 说明：In the Batch Invariance guide (tracking issue 5487, related to 21742), Qwen/Qwen3.5-35B-A3B on Ascend 950&950DT is currently marked unsupported ( ❌ ). While investigating batch / 投机-width divergence on Ascend 950 ( Ascend 950 , tor
- [PR #22688](https://github.com/vllm-project/vllm-ascend/pull/22688) 进行中
  - 中文：[BugFix][Quantization] Use ceil scaling for Qwen3.5 MXFP8 量化
  - 原文：[BugFix][Quantization] Use ceil scaling for Qwen3.5 MXFP8 quantization
  - 说明：Use ceil scaling ( scale alg=1 ) for Qwen3.5 MXFP8 权重 and activations on Ascend 950 while preserving the existing MC2 通信 mode ( mode=4 ). With floor/max-exponent scaling ( scale alg=0 ), DynamicMxQuantV3 clamps values in [44

#### 2026-11-20

- [PR #22120](https://github.com/vllm-project/vllm-ascend/pull/22120) 已合并
  - 中文：[CI] 修复 984k scenario 测试用例 under 每周
  - 原文：[CI] Fix 984k scenario test cases under weekly
  - 说明：1、修复 984k scenario 测试用例: Qwen3.5-122B-A10B-w4a8-A3 Qwen3.6-35B-A3B-w4a8-A3 2、Increase the output length limit for AIME 精度 cases — the current limit is too short and causes a severe 精度 drop due to truncation. 3、更新 the
- [PR #22567](https://github.com/vllm-project/vllm-ascend/pull/22567) 进行中
  - 中文：[Feature] 迁移 the norm + quant compiler fusion in the Qwen3_5 dense model to explicit model calls.
  - 原文：[Feature] Migrate the norm + quant compiler fusion in the Qwen3_5 dense model to explicit model calls.
  - 说明：This is an implementation of an RFC Change the 融合 operator that previously could only be obtained via the torch.compile compile-time fusion pass ( 融合 norm quant ) to an explicit call to an NPU 融合 内核 in the model forward: The nor
- [PR #22556](https://github.com/vllm-project/vllm-ascend/pull/22556) 已关闭
  - 中文：[Ops][Feature] 为 Qwen/Qwen3.5-122B-A10B 添加 Ascend 覆盖层
  - 原文：[Ops][Feature] Add Ascend overlay for Qwen/Qwen3.5-122B-A10B
  - 说明：新增 the Huawei Ascend hardware overlay for Qwen/Qwen3.5-122B-A10B under recipes/overlays/ , carrying the NPU-specific launch arguments, environment, image pin and strategy 支持 captured from a live vLLM-Ascend deployment. Does this PR in

#### 2026-11-19

- [PR #22498](https://github.com/vllm-project/vllm-ascend/pull/22498) 草稿
  - 中文：[Feature][Model] 融合 MXFP8 dense MLP 序列-parallel collectives
  - 原文：[Feature][Model] Fuse MXFP8 dense MLP sequence-parallel collectives
  - 说明：新增 an opt-in MXFP8 通信-融合 MLP path to the existing Qwen3.5-family dense 序列-parallel decoder. With FlashComm and compilation 配置.pass 配置.融合 gemm comms 启用, eligible ModelSlim W8A8 MXFP8 projections use AG+QMM
- [PR #22288](https://github.com/vllm-project/vllm-ascend/pull/22288) 已合并
  - 中文：[BugFix][CI]验证有效的Ascend配方配置
  - 原文：[BugFix][CI] Validate effective Ascend recipe configurations
  - 说明：The Ascend checker scans hidden restricted hardware and forces a baseline command with features disabled. This produces fallback errors for inherited variants while missing the Ascend PD preset declared by the recipe. - Match the builder/AP
- [PR #22425](https://github.com/vllm-project/vllm-ascend/pull/22425) 已关闭
  - 中文：[Ops][Feature] 为 Qwen/Qwen3.5-122B-A10B 添加 Ascend 覆盖层
  - 原文：[Ops][Feature] Add Ascend overlay for Qwen/Qwen3.5-122B-A10B
  - 说明：新增 the Huawei Ascend hardware overlay for Qwen/Qwen3.5-122B-A10B under recipes/overlays/ , carrying the NPU-specific launch arguments, environment, image pin and strategy 支持 captured from a live vLLM-Ascend deployment. Does this PR in
- [Issue #8153](https://github.com/vllm-project/vllm-ascend/issues/8153) 已关闭
  - 中文：[Bug] Qwen3.5-397B-A17B-w8a8 service 崩溃 when doing multimodel perf test
  - 原文：[Bug]: Qwen3.5-397B-A17B-w8a8 service crash when doing multimodel perf test
- [PR #19887](https://github.com/vllm-project/vllm-ascend/pull/19887) 已关闭
  - 中文：perf(qwen3.5): quantize 注意力 inputs once, before the SP all-gather
  - 原文：perf(qwen3.5): quantize attention inputs once, before the SP all-gather
  - 说明：The GDN in proj projections all consume the same hidden states, so each one ran its own dynamic activation 量化 on identical input. Share one quantized activation across the group via CVLinearWrapper, removing 1-2 redundant quant op

#### 2026-11-18

- [PR #22298](https://github.com/vllm-project/vllm-ascend/pull/22298) 已关闭
  - 中文：[Ops][Feature] 为 Qwen/Qwen3.5-122B-A10B 添加 Ascend 覆盖层
  - 原文：[Ops][Feature] Add Ascend overlay for Qwen/Qwen3.5-122B-A10B
  - 说明：新增 the Huawei Ascend hardware overlay for Qwen/Qwen3.5-122B-A10B under recipes/overlays/ , carrying the NPU-specific launch arguments, environment, image pin and strategy 支持 captured from a live vLLM-Ascend deployment. Does this PR in
- [PR #22245](https://github.com/vllm-project/vllm-ascend/pull/22245) 进行中
  - 中文：[Refactor] Use unified KV 缓存 allocation interface for GQA
  - 原文：[Refactor] Use unified kv cache allocation interface for GQA
  - 说明：Extend the MRV2 unified KV 缓存 allocation path to Qwen3.5 hybrid GQA/GDN models. The GQA backend describes separate K/V 运行时 shapes and dtypes, including manager-to-内核 block splitting, and formats the resulting views for NHD and HN
- [PR #16707](https://github.com/vllm-project/vllm-ascend/pull/16707) 已关闭
  - 中文：[WIP][Qwen3.5-VL] 卸载 image rescale+normalize to NPU
  - 原文：[WIP][Qwen3.5-VL] Offload image rescale+normalize to NPU
  - 说明：First of three steps moving Qwen3.5-VL image preprocessing off the CPU front-end and onto the NPU worker. This step handles rescale+normalize; patchify and resize follow in separate PRs. The CPU-side rescale+normalize run in the API-server

#### 2026-11-17

- [PR #22218](https://github.com/vllm-project/vllm-ascend/pull/22218) 草稿
  - 中文：[Feature] 新增 opt-in Qwen3.5 reduced-expert functional debugging
  - 原文：[Feature] Add opt-in Qwen3.5 reduced-expert functional debugging
  - 说明：新增 opt-in 前缀 expert reduction for Qwen3.5 MoE functional debugging on Ascend. Retain experts [0, N), slice router rows, and skip excluded per-expert 权重 and scales while 加载 the original 检查点. The implementation lives ent
- [PR #19442](https://github.com/vllm-project/vllm-ascend/pull/19442) 已合并
  - 中文：[BugFix][Test] Declare GDN batch-invariance 支持 and cover Qwen3.5-35B-A3B in the TP4 e2e
  - 原文：[BugFix][Test] Declare GDN batch-invariance support and cover Qwen3.5-35B-A3B in the TP4 e2e
  - 说明：The TP4 batch-invariance e2e only covered Qwen/Qwen3-30B-A3B : all full 注意力, MoE 路由 at 128 experts with no 共享专家. Qwen/Qwen3.5-35B-A3B is a hybrid MoE whose 40 layers repeat a 3:1 pattern, so 30 are gated-delta-net linear
- [PR #22160](https://github.com/vllm-project/vllm-ascend/pull/22160) 草稿
  - 中文：[Refactor][MRV2] Reuse upstream KV allocation for Qwen3.5 hybrid 缓存
  - 原文：[Refactor][MRV2] Reuse upstream KV allocation for Qwen3.5 hybrid cache
  - 说明：Reuse the vLLM v0.33.0 KV-缓存 allocator for Qwen3.5-style FullAttention/GDN hybrid models in MRV2. The upstream allocator places complete manager pages in the 共享 backing allocation. Ascend then splits those pages into K/V 内核-block

#### 2026-11-16

- [PR #20934](https://github.com/vllm-project/vllm-ascend/pull/20934) 已关闭
  - 中文：[Performance][Model] 融合 the dense-SP boundary collectives into their GEMMs (MC2, stacked on dense SP)
  - 原文：[Performance][Model] Fuse the dense-SP boundary collectives into their GEMMs (MC2, stacked on dense SP)
  - 说明：Stacked on 20756 (dense 序列 parallelism for the Qwen3.5 family) — 合并 after it. Only the last commit is unique to this PR. Dense SP replaces each per-layer TP all-减少 with a 减少-scatter + all-gather pair around the layer bounda
- [PR #20756](https://github.com/vllm-project/vllm-ascend/pull/20756) 已合并
  - 中文：[BugFix][Model] 支持 dense 序列 parallelism for the Qwen3.5 family (Qwen3.8-27B)
  - 原文：[BugFix][Model] Support dense sequence parallelism for the Qwen3.5 family (Qwen3.8-27B)
  - 说明：Port of 19001 ( releases/v0.30.0 ) to main. Same content. Upstream vLLM gates 序列 parallelism on use 序列 parallel moe , which requires an MoE 检查点 with expert parallelism. As a result, dense Qwen3.5-family 检查点 (Qwen3

#### 2026-11-13

- [Issue #13741](https://github.com/vllm-project/vllm-ascend/issues/13741) 已关闭
  - 中文：[Test][MRV2] Qwen3.5-35B-A3B DSpark 精度和性能对比 v2 vs v1
  - 说明：背景 vllm-ascend 正在进行 Model Runner V2 (MRV2) 重构。重构后 v2 与 v1 在投机推理（投机解码）路径上存在实现差异（v2 采用 speculator 多重继承 + monkey-patch 架构，v1 为 proposer 路径）。需要系统验证 v2 与 v1 的 精度和性能差异，确保重构不引入功能回归或性能退化。 任务 对 Qwen3.5-35B-A3B + DSpark 组合，在 MRV2 (v2
- [PR #21832](https://github.com/vllm-project/vllm-ascend/pull/21832) 草稿
  - 中文：[Performance][Qwen3.5][SP] 融合 注意力 通信 and MatMul
  - 原文：[Performance][Qwen3.5][SP] Fuse attention communication and MatMul
  - 说明：Qwen3.5 MoE 序列 parallelism currently launches standalone collectives around every 注意力 layer: - AllGather before full/GDN 注意力 - ReduceScatter after the 注意力 output projection This PR adds two Ascend 运行时 fusions for
- [Issue #21797](https://github.com/vllm-project/vllm-ascend/issues/21797) 进行中
  - 中文：[Bug][Model] mm_device_do_normalize device-side preprocessing breaks train-inference logprob parity for Qwen3.5-VL on 950DT (v0.30.0, from #16996/#18443)
  - 说明：Since v0.30.0, Qwen3.5-VL image preprocessing (resize / patchify / rescale+normalize) is offloaded to the NPU worker ( 16996 on main, 18443 on the release branch), on by default via mm device do normalize . In an RL training loop (verl GRPO

#### 2026-11-12

- [Issue #21743](https://github.com/vllm-project/vllm-ascend/issues/21743) 进行中
  - 中文：[Test] Qwen3.6/Qwen3.5 spec-解码 acceptance goldens are stale and not reproducible
  - 原文：[Test] Qwen3.6/Qwen3.5 spec-decode acceptance goldens are stale and not reproducible
  - 说明：Summary Three in-tree spec-解码 acceptance tests assert a 修复 golden value with an 8-10% tolerance. On vLLM-Ascend v0.30.0 (CANN 9.1.0, driver 25.5.0, Atlas 800T A3) all three measure higher , two of them fail, and the dense case additi
- [Issue #21731](https://github.com/vllm-project/vllm-ascend/issues/21731) 进行中
  - 中文：[Doc] Feedback for `/en/latest/user_guide/support_matrix/supported_models.html`
  - 原文：[Doc]: Feedback for `/en/latest/user_guide/support_matrix/supported_models.html`
  - 说明：📚 The doc issue 1、从vLLM-Ascend社区模型支持列表上看，Qwen3.5 Dense/Moe都不支持池化，但从Ascend Inference Solution 26.2.0版本来看应该是支持的，需核实 2、vLLM-Ascend社区模型支持列表，看不出PD分离KV transfer这个子特性的支持情况，只有池化特性，需补充。 Suggest a potential alternative/修复 No response
- [PR #21715](https://github.com/vllm-project/vllm-ascend/pull/21715) 进行中
  - 中文：[Performance] 融合 matmul-collective ops for dense 序列 parallelism (MC2)
  - 原文：[Performance] Fuse matmul-collective ops for dense sequence parallelism (MC2)
  - 说明：This PR adds MC2 (matmul-collective) fusion for dense 序列 parallelism on the Qwen3.5 family. It fuses the 序列 all-gather into column GEMMs ( npu all gather base mm ) and the 减少-scatter into row GEMMs ( npu mm 减少 scatter ba
- [PR #16998](https://github.com/vllm-project/vllm-ascend/pull/16998) 已关闭
  - 中文：【性能】【型号】Fuse matmul + allreduce for Qwen3.5 row-parallel linears on Ascend
  - 原文：[Performance][Model] Fuse matmul+allreduce for Qwen3.5 row-parallel linears on Ascend
  - 说明：Under TP, every row-parallel linear in Qwen3.5 (注意力 o proj , MLP down proj , GDN out proj ) runs a matmul followed by an all-减少: the all-减少 (减少-scatter + all-gather on the ring) makes the activation cross the HCCL link twi
- [PR #20621](https://github.com/vllm-project/vllm-ascend/pull/20621) 已关闭
  - 中文：[Feature][Model] 启用 dense 序列 parallelism for all dense decoder families
  - 原文：[Feature][Model] Enable dense sequence parallelism for all dense decoder families
  - 说明：The FlashComm 切换 previously 启用 dense 序列 parallelism only for the Qwen3.5 family, through a model-type whitelist and a per-family decoder-layer patch. This moves the layout to the generic layer primitives every dense family sh
- [PR #21649](https://github.com/vllm-project/vllm-ascend/pull/21649) 进行中
  - 中文：[Doc][Misc] 修复 Supported Features link in Qwen3.5-27B/Qwen3.6-27B tutorial
  - 原文：[Doc][Misc] Fix Supported Features link in Qwen3.5-27B/Qwen3.6-27B tutorial
  - 说明：The first link in the "Supported Features" section of the Qwen3.5-27B & Qwen3.6-27B tutorial is labeled "Supported Features List", but it pointed to user guide/支持 matrix/supported models.md (the Supported Models page). This PR points i

#### 2026-11-11

- [PR #21592](https://github.com/vllm-project/vllm-ascend/pull/21592) 进行中
  - 中文：[Bugfix] Mark Mamba groups non-transferable for native offloading
  - 说明：Fixes 21590 Purpose Native KV offloading (OffloadingConnector) crashes on hybrid 注意力 models (e.g. Qwen3.5 with GDN linear 注意力 + full 注意力) because AscendOffloadingConnectorWorker.register kv caches() attempts to build int8
- [PR #21445](https://github.com/vllm-project/vllm-ascend/pull/21445) 已合并
  - 中文：[Model][Feature] 支持 CLEF decision models on Ascend
  - 原文：[Model][Feature] Support CLEF decision models on Ascend
  - 说明：Adds Ascend 支持 for Cloudflare/clef and Cloudflare/clef-flash by reusing the upstream joint-schema implementation with Ascend Qwen3.5 multimodal preprocessing. Both 检查点 use the upstream ClefFlashForJointSchema architecture selec

#### 2026-11-09

- [PR #19804](https://github.com/vllm-project/vllm-ascend/pull/19804) 已合并
  - 中文：[Model][Feature] 支持 D3 decision models on Ascend
  - 原文：[Model][Feature] Support D3 decision models on Ascend
  - 说明：Adds an Ascend adapter and model registration for upstream Decision 3.0 (D3) 检查点. D3 uses a Qwen3.5 multimodal backbone with a separate answer-code readout. The adapter reuses Ascend's Qwen3.5 path and vLLM's 序列-classification
- [Issue #21366](https://github.com/vllm-project/vllm-ascend/issues/21366) 进行中
  - 中文：GDN (Qwen3.5/linear-注意力) 解码 内核 dominate step time at small batch on Ascend 950DT: RecurrentGatedDeltaRule ~180us/layer plus multi-ms stable argsort/cumsum in gdn_attn_builder
  - 原文：GDN (Qwen3.5/linear-attention) decode kernels dominate step time at small batch on Ascend 950DT: RecurrentGatedDeltaRule ~180us/layer plus multi-ms stable argsort/cumsum in gdn_attn_builder
  - 说明：Environment - vLLM-Ascend: v0.30.0-a5 image (CANN 9.2.1, torch npu 2.10.0.post7) - Hardware: Ascend 950DT (8x96GB HBM) - Model: Qwen3.8-27B w8a8c8-mxfp8 (hybrid: 48x GDN/linear-注意力 layers + 16x full 注意力), MTP spec 解码 k=3, DP
- [Issue #19918](https://github.com/vllm-project/vllm-ascend/issues/19918) 已关闭
  - 中文：[Bug] ENCODER_ONLY 注意力 layers run causal in 池化 models of hybrid architectures (e.g. Qwen3.5-based)
  - 原文：[Bug]: ENCODER_ONLY attention layers run causal in pooling models of hybrid architectures (e.g. Qwen3.5-based)
- [PR #21194](https://github.com/vllm-project/vllm-ascend/pull/21194) 已合并
  - 中文：[Performance][Model] 启用 Qwen4Exp device preprocessing and host ViT 元数据
  - 原文：[Performance][Model] Enable Qwen4Exp device preprocessing and host ViT metadata
  - 说明：Qwen4Exp (Qwen3.8-Flash-Next) inherits the upstream multimodal processor and therefore misses the Ascend raw-image preprocessing path already used by Qwen3.5-VL. Register the existing Ascend processor and preprocessing mixin while preservin

### Qwen3.8

#### 2026-12-03

- [PR #22444](https://github.com/vllm-project/vllm-ascend/pull/22444) 已合并
  - 中文：[Doc] Refresh Kimi and Qwen 上下文并行 支持 tables
  - 原文：[Doc] Refresh Kimi and Qwen context parallel support tables
  - 说明：The CP tables omit Kimi-K3 PCP/DCP, Kimi-K3.1-Pro DCP and Qwen3.8-Flash-Next PCP. The model matrix also incorrectly marks Kimi-K3 PCP as unimplemented. - 新增 explicit KDA + MLA (Kimi-K3) PCP and A3 and 950PR/950DT DCP rows, alongside KDA +
- [PR #21697](https://github.com/vllm-project/vllm-ascend/pull/21697) 已合并
  - 中文：[BugFix][CI] 添加 Qwen3.8-Flash-Next TP2 解包 IPC 覆盖范围
  - 原文：[BugFix][CI] Add Qwen3.8-Flash-Next TP2 unpacked IPC coverage
  - 说明：新增 TP2 unpacked IPC 权重-transfer coverage for Qwen3.8-Flash-Next in test qwen ipc.py via pytest qwen38 flash reload cases("npu ipc") (merged into test npu ipc 权重 transfer transaction , unpacked + layerwise only), exercising a four
- [PR #24465](https://github.com/vllm-project/vllm-ascend/pull/24465) 草稿
  - 中文：[CI][Nightly] 新增 Qwen3.8 A5 共享 PD performance and full GPQA
  - 原文：[CI][Nightly] Add Qwen3.8 A5 shared PD performance and full GPQA
  - 说明：拆分 the Qwen3.8 Flash Next W4A8-MXFP A5 夜间用例 out of 22291 so A3 and A5 can be reviewed and validated independently. This PR targets main and contains the unchanged A5 YAML, its A5 夜间 registration and A5 model preload. - Model
- [PR #21193](https://github.com/vllm-project/vllm-ascend/pull/21193) 已关闭
  - 中文：[Performance][Model][v0.32.0rc] 启用 Qwen4Exp device preprocessing and host ViT 元数据
  - 原文：[Performance][Model][v0.32.0rc] Enable Qwen4Exp device preprocessing and host ViT metadata
  - 说明：Qwen4Exp (Qwen3.8-Flash-Next) inherits the upstream multimodal processor and therefore misses the Ascend raw-image preprocessing path already used by Qwen3.5-VL. Register the existing Ascend processor and preprocessing mixin while preservin
- [PR #24288](https://github.com/vllm-project/vllm-ascend/pull/24288) 已合并
  - 中文：[Doc] 新增 HCCL AIV for Qwen3.8-Flash-Next A2/A3 colocated and PD 解码 examples
  - 原文：[Doc] Add HCCL AIV for Qwen3.8-Flash-Next A2/A3 colocated and PD decode examples
  - 说明：What this PR does 新增 export HCCL OP EXPANSION MODE=AIV to: - the Atlas 800I A2/A3 single-node (colocated) examples; - the A2/A3 解码 nodes in the PD separation sections 5.2-5.5. 预填充 nodes keep the default AI CPU expansion because lon
- [PR #24302](https://github.com/vllm-project/vllm-ascend/pull/24302) 已合并
  - 中文：[Doc] 启用 HCCL AIV for Qwen3.8-27B Atlas 800I A2/A3 colocated example
  - 原文：[Doc] Enable HCCL AIV for Qwen3.8-27B Atlas 800I A2/A3 colocated example
  - 说明：What this PR does 新增 HCCL OP EXPANSION MODE="AIV" to the Atlas 800I A3/A2 single-node example for Qwen3.8-27B, with a note that it should be unset for long-input 预填充-heavy workloads. Why The PD section of this tutorial already enables
- [PR #24425](https://github.com/vllm-project/vllm-ascend/pull/24425) 草稿
  - 中文：[Feature][Attention] Integrate unified GDN RecoverSSM for A3 and A5 Qwen models
  - 说明：Wire GDN RecoverSSM to the companion operators in 24424. This brings the A3 Qwen3.8 Flash Next integration from 23966 together with the A5 Flash Next and A3 Qwen3.5-397B framework from 24373. Each 缓存 group binds the model-appropriate Ver

#### 2026-12-02

- [PR #24320](https://github.com/vllm-project/vllm-ascend/pull/24320) 进行中
  - 中文：[BugFix][Communicator] Isolate draft ACL graph HCCL domains
  - 说明：Multiple captured draft graphs 共享 one HCCL communicator. On Atlas A5 (Ascend 950PR) with Qwen3.8-Flash-Next W4A8, TP2, target+draft FULL ACL graphs and qwen3 5 mtp ×3, dynamic batch transitions can fail with: - EI0018 Execution Error UB
- [Issue #24298](https://github.com/vllm-project/vllm-ascend/issues/24298) 进行中
  - 中文：[Docs][Bug] Qwen3.8-Flash-Next tutorial W4A8 commands 崩溃 with "Ascend PLE 卸载 requires BF16 权重" (cpu_offload must be false for this 检查点)
  - 原文：[Docs][Bug] Qwen3.8-Flash-Next tutorial W4A8 commands crash with "Ascend PLE offload requires BF16 weights" (cpu_offload must be false for this checkpoint)
  - 说明：What happened Following the tutorial Qwen3.8-Flash-Next §5.1 (A3 series, single-node) verbatim on v0.32.0rc1-a3-openeuler crashes at model init on all 8 workers: Root cause: the tutorial instructs downloading the W4A8 检查点 ( Eco-Tech/
- [PR #21638](https://github.com/vllm-project/vllm-ascend/pull/21638) 已合并
  - 中文：[Feature][Qwen] 重复使用共享的 Engram 后端，用于 PLE 表
  - 原文：[Feature][Qwen] Reuse shared Engram backends for PLE tables
  - 说明：Allow independent Qwen3.8-Flash-Next services to share one immutable BF16 PLE table through the 共享 Engram backends already on main. This integration uses one owner; static multi-owner sharding remains in 21246. - Reuses AscendConfig.sha
- [Issue #24212](https://github.com/vllm-project/vllm-ascend/issues/24212) 进行中
  - 中文：[Doc] 参照 tutorials/models/Qwen3.8-Flash-Next.html 文档无法实现 PD 混部与 PD 分离部署
  - 原文：[Doc]: 参照 tutorials/models/Qwen3.8-Flash-Next.html 文档无法实现 PD 混部与 PD 分离部署
  - 说明：📚 The doc issue 1. 环境与结论概览 项目 取值 ---- --------------------------------------------------------- 服务器 8 × Ascend 950DT(96 GB/卡),Driver/HDK 25.6.rc3.1,卡间全 UB 互联 镜像版本 quay.io/ascend/vllm-ascend:v0.32.0rc1-a5 模型信息 Qwen3.8-Flash-Next, w4a8-mxfp

#### 2026-12-01

- [PR #24124](https://github.com/vllm-project/vllm-ascend/pull/24124) 进行中
  - 中文：[Feature][KV Pool] 启用 Mooncake 共享-buffer 卸载 for Qwen Fla…
  - 原文：[Feature][KV Pool] Enable Mooncake shared-buffer offload for Qwen Fla…
  - 说明：启用 producer-side Mooncake Store layerwise KV 卸载 with 共享 buffers for Qwen3.8-Flash-Next (Qwen4Exp). Previously, Qwen could use 共享-buffer 卸载 with MemCache, but the 缓存 planner rejected Mooncake for this 配置.
- [PR #24112](https://github.com/vllm-project/vllm-ascend/pull/24112) 进行中
  - 中文：[Performance] 新增 opt-in 融合 TileLang ChunkGDN on A3
  - 原文：[Performance] Add opt-in fused TileLang ChunkGDN on A3
  - 说明：Adds an opt-in, precompiled A3 TileLang/AscendC Chunk64 backend for Qwen3.8 Flash Next . Prepare combines strided input loads, Q/K normalization, gate 前缀 sums, triangular solve and U/W construction. A second 内核 performs recurrent H/
- [PR #24050](https://github.com/vllm-project/vllm-ascend/pull/24050) 已关闭
  - 中文：[Feature][HiSparse] 启用 解码 graphs for Qwen3.8-Flash-Next
  - 原文：[Feature][HiSparse] Enable decode graphs for Qwen3.8-Flash-Next
  - 说明：This change is included in the HiSparse foundation PR 23980. 启用 FULL 解码 ONLY for colocated Qwen3.8-Flash-Next with HiSparse. The QSA builder exposes uniform 解码 元数据 for capture and reuses the HiSparse helper that skips Host
- [PR #24057](https://github.com/vllm-project/vllm-ascend/pull/24057) 已关闭
  - 中文：[Feature][HiSparse] 启用 MTP for Qwen3.8-Flash-Next
  - 原文：[Feature][HiSparse] Enable MTP for Qwen3.8-Flash-Next
  - 说明：This change is included in the HiSparse foundation PR 23980. 支持 MTP with Qwen3.8-Flash-Next HiSparse. Use the configured 投机 verification width for target 解码 元数据. Bind the dense draft 缓存 through page-local K/V views
- [PR #24058](https://github.com/vllm-project/vllm-ascend/pull/24058) 草稿
  - 中文：[Feature][HiSparse] 支持 PCP and AscendStore for Qwen3.8-Flash-Next
  - 原文：[Feature][HiSparse] Support PCP and AscendStore for Qwen3.8-Flash-Next
  - 说明：Review scope Depends on 23980 and the vLLM Core sync in 22176. Review the single PCP and AscendStore commit. 启用 PCP and AscendStore for colocated Qwen3.8-Flash-Next HiSparse. Write gathered rows in the connector's rank-major slot order
- [PR #23927](https://github.com/vllm-project/vllm-ascend/pull/23927) 已关闭
  - 中文：[Test] Cover APC in Qwen3.8 and DeepSeek V4 Flash 夜间用例
  - 原文：[Test] Cover APC in Qwen3.8 and DeepSeek V4 Flash nightly cases
  - 说明：新增 an automatic 前缀缓存 (APC) probe to two registered 夜间用例. - Qwen3.8-27B W8A8 + MTP (A3) uses a 32,768-token 共享 前缀 to cross the 16,384-token 预填充 batch budget. Warm requests must reuse at least 95% of the 共享
- [PR #24020](https://github.com/vllm-project/vllm-ascend/pull/24020) 进行中
  - 中文：[Test][CI][Nightly] Cover APC in Qwen3.8 and DeepSeek V4 Flash 夜间用例
  - 原文：[Test][CI][Nightly] Cover APC in Qwen3.8 and DeepSeek V4 Flash nightly cases
  - 说明：新增 an automatic 前缀缓存 (APC) probe to two registered 夜间用例. - Qwen3.8-27B W8A8 + MTP (A3) uses a 32,768-token 共享 前缀 to cross the 16,384-token 预填充 batch budget. Warm requests must reuse at least 95% of the 共享
- [PR #24003](https://github.com/vllm-project/vllm-ascend/pull/24003) 已关闭
  - 中文：[Feature][Model] 支持 Qwen3.8-Flash-Next QSA MXFP4 KV 缓存 on Ascend 950
  - 原文：[Feature][Model] Support Qwen3.8-Flash-Next QSA MXFP4 KV cache on Ascend 950
  - 说明：Superseded by Karryking3/vllm-ascend 1. The new draft targets the source branch of 22351, which provides the 必填 QSA 缓存 layout and operator 路由. Adds MXFP4 QSA KV-缓存 支持 for Qwen3.8-Flash-Next on Ascend 950. 解码 uses G
- [PR #23105](https://github.com/vllm-project/vllm-ascend/pull/23105) 已关闭
  - 中文：[Feature] 启用 colocated Qwen3.8-Flash-Next QSA HiSparse on Ascend
  - 原文：[Feature] Enable colocated Qwen3.8-Flash-Next QSA HiSparse on Ascend
  - 说明：启用 colocated Qwen3.8-Flash-Next QSA HiSparse on Ascend. The Ascend platform hook selects Core's HiSparse KV planner. The Qwen model state binds its GDN and QSA side-缓存 views before connector registration, while the connector retains
- [PR #23998](https://github.com/vllm-project/vllm-ascend/pull/23998) 草稿
  - 中文：[Feature][HiSparse] Adapt Mooncake P/D Pull for Qwen3.8-Flash-Next on A5 (950DT)
  - 说明：Review scope Depends on 23980. Review the P/D-only diff for the files below. GitHub's Files changed tab compares against main and also includes 23980. - release notes/fragments/23998.yaml - tests/ut/KV 卸载/mooncake v2/test connector.py
- [PR #21788](https://github.com/vllm-project/vllm-ascend/pull/21788) 已合并
  - 中文：[Doc] 移除 standalone Qwen3.8 Mooncake 池化 note
  - 原文：[Doc] Remove standalone Qwen3.8 Mooncake pooling note
  - 说明：移除 docs/qwen38 mooncake basic 池化.md . It sits outside the published docs/source tree and has no repository references. The Qwen3.8 Flash Next model deployment guide is already listed in the docs navigation. Does this PR introduce a
- [PR #23980](https://github.com/vllm-project/vllm-ascend/pull/23980) 草稿
  - 中文：[Feature] 支持 colocated HiSparse for Qwen3.8-Flash-Next
  - 原文：[Feature] Support colocated HiSparse for Qwen3.8-Flash-Next
  - 说明：Review scope 合并 dependency: 22176 must synchronize the repository's vLLM Core pin before this feature is ready. The sync candidate d2bd7d9e pins Core c98998bb , which provides Qwen4ExpQSAAttention.get KV 缓存 配置 . Keep this PR in dr

#### 2026-11-30

- [PR #23022](https://github.com/vllm-project/vllm-ascend/pull/23022) 已合并
  - 中文：[Performance][模型] 每个 Qwen3.8 LIv2 页面使用 128 个压缩键
  - 原文：[Performance][Model] Use 128 compressed keys per Qwen3.8 LIv2 page
  - 说明：This change builds on vLLM Ascend 20758, which brings the per- AttentionGroup 内核 block mapping from vLLM 57169 to Ascend Model Runner V2. It uses the native CANN Torch LightningIndexerV2 interface integrated in vLLM Ascend 21771. Use la
- [PR #23914](https://github.com/vllm-project/vllm-ascend/pull/23914) 进行中
  - 中文：Integrate Qwen3.8-Next A3 operator 优化
  - 原文：Integrate Qwen3.8-Next A3 operator optimizations
  - 说明：Summary This PR rebases the validated Qwen3.8-Next A3 优化 stack onto the latest vLLM Ascend main branch. Included work Source PR Scope --- --- 23824 QSA, GDN, and MoE hot-path operator 优化 23576 A3 修复 for single-row QSA
- [PR #23892](https://github.com/vllm-project/vllm-ascend/pull/23892) 已关闭
  - 中文：[Doc] 更新 Ascend Qwen3.8-Flash-Next A3 overlay
  - 原文：[Doc] Update Ascend Qwen3.8-Flash-Next A3 overlay
  - 说明：Purpose 新增 Ascend recipe content for this model on Atlas / Ascend. Changes - recipes/overlays/Qwen/Qwen3.8-Flash-Next.yaml - vLLM main:
- [PR #23877](https://github.com/vllm-project/vllm-ascend/pull/23877) 草稿
  - 中文：[Feature][SpecDecode][Tree] 新增 draft-tree topology, hardware-tile-aligned planner, and vectorized greedy accept (PR 1/5)
  - 原文：[Feature][SpecDecode][Tree] Add draft-tree topology, hardware-tile-aligned planner, and vectorized greedy accept (PR 1/5)
  - 说明：This is PR 1/5 of a stacked series introducing Draft-Tree 投机解码 for hybrid GDN + Full-注意力 MTP models (such as Qwen3.8-27B) on vllm-ascend. Why we need it - Standard linear-chain MTP verification wastes draft budget on l
- [PR #23876](https://github.com/vllm-project/vllm-ascend/pull/23876) 进行中
  - 中文：[CI] Pilot Recipe-rendered single-node 夜间 on A2
  - 原文：[CI] Pilot Recipe-rendered single-node Nightly on A2
  - 说明：Pilot Recipe-rendered startup for the existing Qwen3.8-27B W8A8 single-node A2 夜间用例. The 夜间 matrix opts in through run-on-recipe , and the same SIT YAML selects the model, hardware and variant. - Use the official renderer's str
- [PR #23857](https://github.com/vllm-project/vllm-ascend/pull/23857) 草稿
  - 中文：[Feature][KV Pool] 支持 Qwen3.8-Flash-Next Mooncake layerwise 池化 with PP
  - 原文：[Feature][KV Pool] Support Qwen3.8-Flash-Next Mooncake layerwise pooling with PP
  - 说明：Qwen3.8-Flash-Next (48 layers, QSA every 4th layer, one PLE short-conv state, and one MTP layer) uses TP2 x PP4 x DP1 for 预填充. vLLM projects global KV 缓存 groups onto each PP worker, so PP1-PP3 legitimately see an empty PLE group. Moo
- [PR #23589](https://github.com/vllm-project/vllm-ascend/pull/23589) 已合并
  - 中文：[Test] 添加剩余的 KV 池 A/B 案例：DSV4 DP2、Qwen3.8 PP2 MTP、GLM-5.3-Flash TP4
  - 原文：[Test] Add remaining KV pool A/B cases: DSV4 DP2, Qwen3.8 PP2 MTP, GLM-5.3-Flash TP4
  - 说明：Purpose 新增 the remaining KV-pool A/B watch cases and harden the 共享 helper. Cases: - four card/model runner v2/test spec 解码 data parallel.py : DSpark spec 解码 DP2xTP2 with the memcache pool. - four card/model runner v2/test qwen3
- [PR #23824](https://github.com/vllm-project/vllm-ascend/pull/23824) 草稿
  - 中文：[Performance][Qwen4Exp] Integrate QSA, GDN and MoE hot-path 优化 on main
  - 原文：[Performance][Qwen4Exp] Integrate QSA, GDN and MoE hot-path optimizations on main
  - 说明：Integrate the remaining Qwen3.8-Flash-Next hot-path 优化 onto main (base refreshed through 9ae0974ef ) with the current vLLM and released FLA contracts. The changes cover: - GDN packed projection preparation, convolution Q/K/V stor
- [PR #22957](https://github.com/vllm-project/vllm-ascend/pull/22957) 已关闭
  - 中文：[BugFix][KV Cache] Use unified allocation for Qwen4Exp caches
  - 说明：Qwen3.8-Flash-Next's text 配置 uses qwen4 exp text , which currently misses the MRV2 unified-allocation dispatch. QSA groups also need descriptor-native 运行时 views for main K/V, raw rings and compressed 索引器 keys alongside GDN, PLE
- [Issue #23777](https://github.com/vllm-project/vllm-ascend/issues/23777) 进行中
  - 中文：[Feature][Kernel] Qwen4Exp Triton 内核 not in the JIT-warmup registry -> ~45s first-request latency; propose register_qwen4exp_warmup
  - 原文：[Feature][Kernel] Qwen4Exp Triton kernels not in the JIT-warmup registry -> ~45s first-request latency; propose register_qwen4exp_warmup
  - 说明：Summary Qwen3.8-Flash-Next ( Qwen4Exp ) relies on a large set of Ascend Triton 内核 that are not registered with the JIT-warmup framework , so they are all compiled lazily on the shapes the first request uses. On a fresh container this m

#### 2026-11-29

- [PR #23761](https://github.com/vllm-project/vllm-ascend/pull/23761) 进行中
  - 中文：[Performance][Qwen4Exp] 融合 HyperConnection combine, norm, and FRACTAL_NZ projections into HcGatedResidualNz
  - 原文：[Performance][Qwen4Exp] Fuse HyperConnection combine, norm, and FRACTAL_NZ projections into HcGatedResidualNz
  - 说明：Accelerates Qwen3.8-Next ( Qwen4Exp ) HyperConnection ( HC ) residual mixing and final-权重 combine on Atlas A3 ( csrc/moe/hc gated residual nz/ , vllm ascend/models/qwen4 exp/hc 融合.py , vllm ascend/ops/triton/qwen4 exp/hc.py ): 1. Sin
- [PR #23760](https://github.com/vllm-project/vllm-ascend/pull/23760) 进行中
  - 中文：[Performance][Qwen4Exp] 优化 QSA 解码 preparation, compression, and rotary paths
  - 原文：[Performance][Qwen4Exp] Optimize QSA decode preparation, compression, and rotary paths
  - 说明：Accelerates the Qwen3.8-Next ( Qwen4Exp ) QSA 解码 and 投机 verification ( MTP ) hotpath on Ascend via four orthogonal, model-specific 优化 in vllm ascend/models/qwen4 exp/ and vllm ascend/ops/triton/ : 1. Sorted GBSA comp
- [Issue #22821](https://github.com/vllm-project/vllm-ascend/issues/22821) 已关闭
  - 中文：[Bug] Ascend KV Pool: hybrid（Mamba）检查点 边界语义不一致，导致 mamba 组零入池 / 尾部少一个 block
  - 原文：[Bug] Ascend KV Pool: hybrid（Mamba）checkpoint 边界语义不一致，导致 mamba 组零入池 / 尾部少一个 block
  - 说明：[Bug] Ascend KV Pool: hybrid（Mamba）检查点 边界语义不一致，导致 mamba 组零入池 / 尾部少一个 block 摘要 Qwen3.8-27B 是 hybrid（Mamba）结构，4 个 KV 缓存 group：group 0 为 注意力 KV，group 1–3 为 对齐-state（mamba）组。启用 Ascend KV Pool（AscendStoreConnector + memcache）后
- [PR #23733](https://github.com/vllm-project/vllm-ascend/pull/23733) 进行中
  - 中文：[Doc] 新增 a function calling section to the Qwen3.8-27B tutorial
  - 原文：[Doc] Add a function calling section to the Qwen3.8-27B tutorial
  - 说明：Hi there, I 新增 a section 6.1 on Function Calling to the Qwen3.8-27B tutorial; I checked the qwen3 coder parser name against the vLLM recipe, but the curl example never ran on an NPU. The launch commands in the Qwen3.8-27B tutorial start

#### 2026-11-28

- [Issue #23616](https://github.com/vllm-project/vllm-ascend/issues/23616) 进行中
  - 中文：[Doc]：Qwen 模型教程省略了 --tool-call-parser / --enable-auto-tool-choice，因此发送 tool_choice: "auto" 的客户端会收到 HTTP 400 错误。
  - 原文：[Doc]: Qwen model tutorials omit --tool-call-parser / --enable-auto-tool-choice, so clients that send tool_choice: "auto" get HTTP 400
  - 说明：📚 The doc issue Summary Deploying a Qwen model by following the Ascend model tutorials (checked on Qwen3.8-27B ) yields a server that rejects every request carrying tools + tool choice: "auto" with HTTP 400: Agent-style clients (any harnes

#### 2026-11-27

- [PR #23564](https://github.com/vllm-project/vllm-ascend/pull/23564) 草稿
  - 中文：[草稿][Perf] 优化 Qwen3.8 Flash Next 的预填充热路径
  - 原文：[Draft][Perf] Optimize Qwen3.8 Flash Next prefill hot paths
  - 说明：What this PR does This draft carries the Qwen3.8-Flash-Next 优化 that are still missing from the current main baseline, after auditing the previous integration stack and excluding changes that have already landed or were superseded
- [Issue #23556](https://github.com/vllm-project/vllm-ascend/issues/23556) 进行中
  - 中文：[Bug] DeepSeekv4.1 qwen3.8 qwen3.5 多卡推理均出线快慢卡问题，造成性能下降。
  - 原文：[Bug]: DeepSeekv4.1 qwen3.8 qwen3.5 多卡推理均出线快慢卡问题，造成性能下降。
- [PR #17224](https://github.com/vllm-project/vllm-ascend/pull/17224) 已关闭
  - 中文：[Performance][Qwen4Exp] 将 K/V 缓存更新融合到一个 Triton 内核中
  - 原文：[Performance][Qwen4Exp] Fuse K/V cache updates into a single Triton kernel
  - 说明：This PR is based on 16981 for Qwen3.8-flash-Next. QSA previously launched two 缓存-store 内核 per KV 缓存 更新, one for K and one for V. Both 内核 read the same slot mapping and repeat the page-address calculations. This PR introd
- [PR #23497](https://github.com/vllm-project/vllm-ascend/pull/23497) 进行中
  - 中文：[BugFix][Performance] 支持 Qwen3.8 C8 P/D transfer and 优化 A3 C8 schedules
  - 原文：[BugFix][Performance] Support Qwen3.8 C8 P/D transfer and optimize A3 C8 schedules
  - 说明：Summary Self-contained end-to-end 支持 and performance 优化 for Qwen3.8-Flash-Next INT8 C8 KV 缓存 ( QK INT8 DYNAMIC V INT8 PER CHANNEL ) on Ascend A3 (P/D Disaggregation + MTP) — rebased on latest main ( 0a4b531a4 ) with zero c
- [PR #23493](https://github.com/vllm-project/vllm-ascend/pull/23493) 进行中
  - 中文：[Doc][模型] Qwen3.8-Flash-Next：修复 A2 图像标签和文档首次请求 JIT 编译延迟
  - 原文：[Doc][Model] Qwen3.8-Flash-Next: fix A2 image tag and document first-request JIT compile latency
  - 说明：Problem Two documentation defects in docs/source/tutorials/models/Qwen3.8-Flash-Next.md : 1. Wrong A2 image tag. The A2 docker sections export IMAGE=quay.io/ascend/vllm-ascend:<version -a2 , but no -a2 tag is published on quay.io for any re
- [PR #23456](https://github.com/vllm-project/vllm-ascend/pull/23456) 进行中
  - 中文：还原“[Performance][EPLB] 重新应用专家映射和加载记录优化（#23316）”
  - 原文：Revert "[Performance][EPLB] Reapply expert mapping and load recording optimizations (#23316)"
  - 说明：This reverts commit 37ee863ed60ab66f68715b9a001aa2c43ff90b90. Why Tertiary suspect for the 夜间-A3-560T (run 45850750880) failure on 2026-11-26 ( Qwen3.8-27B-w8a8 crashed in profile run: MTP draft forward raised KeyError: '权重 scale'
- [PR #23455](https://github.com/vllm-project/vllm-ascend/pull/23455) 进行中
  - 中文：还原“[Misc] 删除过时的密集草稿 EP 补丁（#23075）”
  - 原文：Revert "[Misc] Remove obsolete dense draft EP patch (#23075)"
  - 说明：This reverts commit 5da436cf72c171571464f3028649b359fde64fc4. Why Secondary suspect for the 夜间-A3-560T (run 45850750880) failure on 2026-11-26: Qwen3.8-27B-w8a8 crashed during the profile run with KeyError: '权重 scale' raised from q

#### 2026-11-26

- [PR #23373](https://github.com/vllm-project/vllm-ascend/pull/23373) 已合并
  - 中文：[Performance] 通过 Union GBSA 路由 Qwen4Exp 短预填充
  - 原文：[Performance] Route Qwen4Exp short prefill through Union GBSA
  - 说明：What this PR does Use Union GBSA for Qwen3.8-Flash-Next 预填充 chunks that previously used FIA. The dispatcher introduced in 20304 selected FIA when a chunk started with less than 24K cached KV tokens. With the Union GBSA path from 21627,
- [PR #23410](https://github.com/vllm-project/vllm-ascend/pull/23410) 进行中
  - 中文：[BugFix]：保留QSA完整组和MTP尾部可见性
  - 原文：[BugFix]: preserve QSA full groups and MTP tail visibility
  - 说明：While adapting Qwen3.8 DCP, we compared QSA tail handling with upstream vLLM. 22669 had already 修复 the standard FIA and GBSA paths, but the review exposed two remaining cases that do not depend on DCP and can also occur on a single card:
- [PR #23392](https://github.com/vllm-project/vllm-ascend/pull/23392) 进行中
  - 中文：[Doc] 更新 Qwen3.8-Flash-Next A3 和 A5 基本 PD 部署
  - 原文：[Doc] Update Qwen3.8-Flash-Next A3 and A5 basic PD deployment
  - 说明：更新 the Qwen3.8-Flash-Next tutorial's A3 and 950DT (A5) basic PD deployment examples in Section 5.2 with the reference scripts' 服务 settings, while omitting optional single-host 通信 and initialization overrides. - Set A3 De
- [PR #20949](https://github.com/vllm-project/vllm-ascend/pull/20949) 已合并
  - 中文：[Feature][KV Pool] 启用 Qwen4Exp 预填充 卸载 with model reuse rules
  - 原文：[Feature][KV Pool] Enable Qwen4Exp prefill offload with model reuse rules
  - 说明：Qwen4Exp 128K 预填充/解码 validation (2026-11-24) The benchmark ran on one host (114) with eight Ascend 950DT NPUs, driver 25.6.0, CANN 9.2.1, and the r50 container image ( aa5e2bf3ec92 ). It used Qwen4Exp (Qwen3.8-Flash-Next W8A8), with
- [PR #23067](https://github.com/vllm-project/vllm-ascend/pull/23067) 已合并
  - 中文：[BugFix][KVPool] 对 qwen38-flash-next 启用延迟初始化，并设置 FabricMem=1
  - 原文：[BugFix][KVPool] Enable lazy-init with FabricMem=1 for qwen38-flash-next
  - 说明：["Qwen4ExpForConditionalGeneration"] Qwen3.8-Flash-Next 检查点 report architectures= without compress ratios . The existing compressed-model and 稀疏 packed-C8 ( fp8 / int8 ) gates do not cover this architecture with non-C8 KV 缓存 d
- [PR #21730](https://github.com/vllm-project/vllm-ascend/pull/21730) 已合并
  - 中文：[BugFix] Correct Qwen3.8-Flash-Next Mamba state and PLE numerical 精度
  - 原文：[BugFix] Correct Qwen3.8-Flash-Next Mamba state and PLE numerical precision
  - 说明：修复 Qwen3.8 inference correctness on Ascend in four related paths: - Use persistent request slots for Mamba state 拷贝 and rebuild the alignment context during KV-缓存 initialization. - Perform PLE embedding lookup and tensor-parallel re
- [PR #23283](https://github.com/vllm-project/vllm-ascend/pull/23283) 进行中
  - 中文：[BugFix] 修复 Qwen3.8 Flash Next 推理和工具调用解析
  - 原文：[BugFix] Fix Qwen3.8 Flash Next reasoning and tool call parsing
  - 说明：In non-streaming Qwen3.8 Flash Next responses, a quoted <工具调用 example can end reasoning early, and automatic tool selection can return calls to functions absent from the request's tools list. - Keep quoted tool markup before a valid </

#### 2026-11-25

- [PR #21627](https://github.com/vllm-project/vllm-ascend/pull/21627) 已合并
  - 中文：[Performance] 为 Qwen4Exp 集成 union GBSA 预填充
  - 原文：[Performance] Integrate union GBSA prefill for Qwen4Exp
  - 说明：融合 稀疏-index preparation for Qwen3.8-Flash-Next GBSA 预填充 and call the official GBSA 元数据 and 注意力 operators. Performance results 128K input / 1-token output A3 Both versions used the same Qwen3.8-Flash-Next W4A8 权重, 8
- [PR #20311](https://github.com/vllm-project/vllm-ascend/pull/20311) 已合并
  - 中文：[Feature][模型] 启用 Qwen3.8 Flash Next PP 和 SP
  - 原文：[Feature][Model] Enable Qwen3.8 Flash Next PP and SP
  - 说明：Summary 启用 Qwen3.8 Flash Next (Qwen4-Exp) pipeline parallelism (PP), 序列 parallelism (SP/FlashComm1), MTP 投机解码, and pipeline-disaggregated three-tier KV-缓存 池化 on Model Runner V2. This is a thin current- main
- [PR #23243](https://github.com/vllm-project/vllm-ascend/pull/23243) 进行中
  - 中文：[Doc][A5 POC]为 Qwen3.8-27B 950DT 示例添加 Agent 标记
  - 原文：[Doc][A5 POC]Add Agent flags to Qwen3.8-27B 950DT example
  - 说明：This PR 更新 only the Ascend 950DT co-located PD example in the Qwen3.8-27B tutorial (section 5.1, single-node online deployment). The 950DT startup command omits three flags, which causes two separate Agent integration problems. Problem
- [PR #23068](https://github.com/vllm-project/vllm-ascend/pull/23068) 已合并
  - 中文：[BugFix][v0.32][KVPool] 对 qwen38-flash-next 启用延迟初始化，并设置 FabricMem=1
  - 原文：[BugFix][v0.32][KVPool] Enable lazy-init with FabricMem=1 for qwen38-flash-next
  - 说明：["Qwen4ExpForConditionalGeneration"] Qwen3.8-Flash-Next 检查点 report architectures= without compress ratios . The existing gate only checks compress ratios , so this 检查点 requests eager Store initialization. With FabricMem 启用
- [PR #23183](https://github.com/vllm-project/vllm-ascend/pull/23183) 进行中
  - 中文：[Feature][LoRA] 启用 LoRA inference on Ascend A5 and preserve active LoRAs in DP idle steps
  - 原文：[Feature][LoRA] Enable LoRA inference on Ascend A5 and preserve active LoRAs in DP idle steps
  - 说明：This PR enables LoRA inference on Ascend A5 ( Ascend950DT , tested on Qwen3.8-Flash-Next / Qwen4Exp ) and fixes two multi-DP/EP LoRA bugs when running with DP 1 + EP 1 AlltoAll: 1. 移除 invalid LORA CUSTOM OPS capability on A5 & 新增 graph
- [PR #23182](https://github.com/vllm-project/vllm-ascend/pull/23182) 进行中
  - 中文：[Doc] Qwen3.8-Flash-Next: mount hccl_rootinfo.json for 950DT
  - 说明：The 950DT container launch command in the Qwen3.8-Flash-Next tutorial mounts /etc/hixlep but not /etc/hccl rootinfo.json , so the HCCL 配置 generated on the host is not available inside the container and HCCL initialization fails (
- [PR #23070](https://github.com/vllm-project/vllm-ascend/pull/23070) 已合并
  - 中文：[Doc] 新增 PD disaggregation guide for Qwen3.8-27B
  - 原文：[Doc] Add PD disaggregation guide for Qwen3.8-27B
  - 说明：Adds 预填充-解码 (PD) disaggregation deployment guidance to the Qwen3.8-27B tutorial, which previously only covered single-node online deployment: - Section 5.2 (Atlas 800I A3) : 3P1D single-host layout on 16 NPUs, TP2 per group, with co
- [PR #23159](https://github.com/vllm-project/vllm-ascend/pull/23159) 草稿
  - 中文：[Performance][Qwen4Exp] 优化 QSA preparation and 索引器 pipeline
  - 原文：[Performance][Qwen4Exp] Optimize QSA preparation and Indexer pipeline
  - 说明：This draft continues the Qwen4Exp/Qwen3.8-Flash-Next QSA hot-path work from 22777 so that the implementation can be reviewed, validated, and revised through a dedicated review branch. The original commits and author 元数据 from 22777 are
- [PR #22517](https://github.com/vllm-project/vllm-ascend/pull/22517) 已合并
  - 中文：[Performance][模型] 为 Qwen4Exp 集成 AscendC HC 前向算子
  - 原文：[Performance][Model] Integrate AscendC HC forward operator for Qwen4Exp
  - 说明：Integrates the AscendC TextGatedResidual forward operator into Qwen4Exp / Qwen3.8-Flash-Next HyperConnections on main , porting the HC integration from 21794. - Replaces the existing Triton + Linear HC mix pipeline with the 融合 operator:
- [PR #23144](https://github.com/vllm-project/vllm-ascend/pull/23144) 草稿
  - 中文：[Feature][Attention] 支持 Qwen3.8 PCP-axis DCP with bounded history
  - 原文：[Feature][Attention] Support Qwen3.8 PCP-axis DCP with bounded history
  - 说明：Part 3 of the 拆分. Depends on TopK 24043 and KV chunks 24044. Review only the QSA changes: 32 files. Until the prerequisites 合并, GitHub's main-based Files changed view also includes their changes; this compare isolates the QSA commit.

#### 2026-11-24

- [PR #23115](https://github.com/vllm-project/vllm-ascend/pull/23115) 进行中
  - 中文：[Refactor][MRV2] 对 Qwen4Exp 使用统一的 KV 缓存分配
  - 原文：[Refactor][MRV2] Use unified KV cache allocation for Qwen4Exp
  - 说明：Use the existing MRV2 descriptor allocator for Qwen3.8-Flash-Next (Qwen4Exp), including pipeline ranks with GDN only. The model planner budgets and places QSA, GDN, PLE, and hidden-state caches in one backing allocation. Compatible QSA and
- [PR #22201](https://github.com/vllm-project/vllm-ascend/pull/22201) 已合并
  - 中文：[BugFix] 更正主分支上的 Qwen3.8-Flash-Next Mamba 状态副本
  - 原文：[BugFix] Correct Qwen3.8-Flash-Next Mamba state copies on main
  - 说明：修复 Qwen3.8-Flash-Next Mamba state ownership when requests are reordered or 缓存 blocks are copied, porting the state-copy 修复 from 21730 to current main . This PR contains the Mamba state-copy 修复 ( 9ce90eba9 ) and the release note ( f113
- [PR #22827](https://github.com/vllm-project/vllm-ascend/pull/22827) 已关闭
  - 中文：[BugFix][KV Cache] Use unified allocation for Qwen4Exp caches
  - 说明：Qwen3.8-Flash-Next's text 配置 uses qwen4 exp text , which currently misses the MRV2 unified-allocation dispatch. QSA groups also need descriptor-native 运行时 views for main K/V, raw rings and compressed 索引器 keys alongside GDN, PLE
- [Issue #22994](https://github.com/vllm-project/vllm-ascend/issues/22994) 进行中
  - 中文：[Doc] vLLM Ascend (中文) Qwen3.8-Flash-Next的模型教程章节的Ascend 950DT系列的容器启动脚本缺少““-v /etc/hccl_rootinfo.json:/etc/hccl_rootinfo.json \””
  - 原文：[Doc]: vLLM Ascend (中文) Qwen3.8-Flash-Next的模型教程章节的Ascend 950DT系列的容器启动脚本缺少““-v /etc/hccl_rootinfo.json:/etc/hccl_rootinfo.json \””
  - 说明：📚 The doc issue Qwen3.8-Flash-Next的模型教程章节的Ascend 950DT系列的容器启动脚本缺少“-v /etc/hccl rootinfo.json:/etc/hccl rootinfo.json \”，导致模型启动时有hccl报错问题 <img width="865" height="394" alt="图片" src=" / Suggest a potential alternative/修复 建议刷新950的容器启动脚本，添加“-

#### 2026-11-23

- [PR #21693](https://github.com/vllm-project/vllm-ascend/pull/21693) 已合并
  - 中文：[Feature][模型] 支持 Qwen3.8-Flash-Next 的预填充上下文并行性
  - 原文：[Feature][Model] Support prefill context parallelism for Qwen3.8-Flash-Next
  - 说明：启用 预填充 context parallelism (PCP) for Qwen3.8-Flash-Next on Model Runner V2. Reuse the KDA projection sharding over TP × PCP for Gated DeltaNet and process each rank's heads in global causal token order. Share pcp gather tokens and p
- [PR #22880](https://github.com/vllm-project/vllm-ascend/pull/22880) 进行中
  - 中文：[Performance][Qwen3.8] Vectorize 融合 QSA group compression
  - 原文：[Performance][Qwen3.8] Vectorize fused QSA group compression
  - 说明：What this PR optimizes Qwen3.8 Flash Next compresses every completed ratio-4 索引器-key group before writing the compressed key 缓存. The previous implementation processed one logical row per Triton program and spent most of its device ti
- [PR #22857](https://github.com/vllm-project/vllm-ascend/pull/22857) 草稿
  - 中文：[BugFix] Save Mamba tail 检查点 to AscendStore
  - 原文：[BugFix] Save Mamba tail checkpoints to AscendStore
  - 说明：Related to 22821. Evidence Observation --- --- Qwen3.8 on idle A3, v0.30.0-a3-openeuler, two seed lengths and four follow-up requests External hits stayed at 114688 / 131072 tokens (87.5%) . 注意力 saved 6 or 10 tail blocks; each of thre
- [PR #22454](https://github.com/vllm-project/vllm-ascend/pull/22454) 已合并
  - 中文：[Doc][配方] 为 A3 和 950DT 添加 Qwen3.8-Flash-Next 预设
  - 原文：[Doc][Recipe] Add Qwen3.8-Flash-Next presets for A3 and 950DT
  - 说明：新增 Ascend deployment presets for Qwen3.8-Flash-Next from the model tutorial, covering single-host A3 and 950DT workers. - A2 and A3 share the W4A8 检查点. The A2 and A3 hardware selections

#### 2026-11-22

- [PR #22784](https://github.com/vllm-project/vllm-ascend/pull/22784) 进行中
  - 中文：[Performance][KV Pool] Right-size layerwise GVA group allocations
  - 说明：Ran a Qwen4Exp (Qwen3.8-Flash-Next W8A8) 分离式预填充/解码 benchmark on two matching Ascend 950DT hosts. The reference A–D runs used one host. The two D runs with PR 22784 used the other. Each host had eight NPUs, four per role,
- [PR #22777](https://github.com/vllm-project/vllm-ascend/pull/22777) 进行中
  - 中文：[Performance][Qwen4Exp] 优化 QSA preparation and 索引器 pipeline
  - 原文：[Performance][Qwen4Exp] Optimize QSA preparation and Indexer pipeline
  - 说明：This is the self-contained QSA functional slice extracted from 22373. It reduces Qwen4Exp/Qwen3.8-Flash-Next QSA hot-path preparation overhead and overlaps compatible 索引器 work with the main QKV path. The branch is based directly on main

#### 2026-11-19

- [PR #22086](https://github.com/vllm-project/vllm-ascend/pull/22086) 已合并
  - 中文：[Performance][Qwen4Exp] Fuse QSA 准备路径
  - 原文：[Performance][Qwen4Exp] Fuse QSA preparation paths
  - 说明：Continue the Qwen3.8-Flash-Next (Qwen4Exp) QSA preparation 优化 from 21957 on this branch. The implementation originates from 20943, 20944 and 20947; original authorship, contributor attribution and DCO sign-offs are retained. Orig
- [PR #21856](https://github.com/vllm-project/vllm-ascend/pull/21856) 已合并
  - 中文：[Ops][Feature] 配方：为 Qwen3.8-Flash-Next 添加 Ascend 910B PD 分离支持
  - 原文：[Ops][Feature] recipes: Add Ascend 910B PD separation support for Qwen3.8-Flash-Next
  - 说明：新增 new file Qwen3.8-Flash-Next.yaml under vllm-ascend/recipes/overlays/Qwen, 新增 Ascend 910B w4a8 PD separation 支持 for Qwen3.8-Flash-Next No. Recipes 元数据 only (builder output for Hua
- [PR #22388](https://github.com/vllm-project/vllm-ascend/pull/22388) 已合并
  - 中文：[Doc][配方]更新 Qwen3.8-27B.yaml 以支持 Ascend 910B
  - 原文：[Doc][recipe]update Qwen3.8-27B.yaml to support ascend 910B
  - 说明：更新 Qwen3.8-27B.yaml under vllm-ascend/recipes/overlays/Qwen, 新增 Ascend 910B 支持 for Qwen3.8-27B-w8a8 No. Recipes 元数据 only (builder output for Huawei hardware on recipes.vllm.ai),
- [Issue #20352](https://github.com/vllm-project/vllm-ascend/issues/20352) 已关闭
  - 中文：[bug]：[v0.26][Qwen3.8 Flash-Next] KVPool 禁用已验证的 GDN 重组
  - 原文：[bug]:[v0.26][Qwen3.8 Flash-Next] KVPool disables validated GDN regrouping
- [Issue #20342](https://github.com/vllm-project/vllm-ascend/issues/20342) 已关闭
  - 中文：[bug]:[v0.26.0][qwen3.8-flash-next] ASCEND_ENABLE_USE_FABRIC_MEM=1，使用 AscendStoreConnector 时，在图捕获时挂起（在 eager 下为 EI0002）
  - 原文：[bug]:[v0.26.0][qwen3.8-flash-next] ASCEND_ENABLE_USE_FABRIC_MEM=1 with AscendStoreConnector hangs at graph capture (EI0002 under eager)
- [Issue #20353](https://github.com/vllm-project/vllm-ascend/issues/20353) 已关闭
  - 中文：[bug]：[v0.26][Qwen3.8 Flash-Next] 请求本地环将外部缓存命中数强制设为零
  - 原文：[bug]:[v0.26][Qwen3.8 Flash-Next] Request-local ring forces external cache hits to zero
- [Issue #20354](https://github.com/vllm-project/vllm-ascend/issues/20354) 已关闭
  - 中文：[bug]:[v0.26][Qwen3.8 Flash-Next] AscendStore 将 768 个 token 的请求哈希值误读为 8 个 token 的哈希值
  - 原文：[bug]:[v0.26][Qwen3.8 Flash-Next] AscendStore misreads 768-token request hashes as 8-token hashes
- [PR #22327](https://github.com/vllm-project/vllm-ascend/pull/22327) 已合并
  - 中文：[Misc]交错 Qwen4 GDN 缓存组
  - 原文：[Misc]interleave Qwen4 GDN cache groups
  - 说明：This PR changes the way that the GDN layers are grouped for Qwen3.8-Next. Before it's like consecutive layers: group 0: 0, 1, 2, ... now it's enqueued by intervals (according to num groups): group 0: 0, 4, 8, ... Does this PR introduce any
- [PR #22352](https://github.com/vllm-project/vllm-ascend/pull/22352) 已关闭
  - 中文：新增 recipe for 910B(atlas 800I A2)
  - 原文：add recipe for 910B(atlas 800I A2)
  - 说明：更新 Qwen3.8-27B.yaml under vllm-ascend/recipes/overlays/Qwen, 新增 Ascend 910B 支持 for Qwen3.8-27B-w8a8 No. Recipes 元数据 only (builder output for Huawei hardware on recipes.vllm.ai),
- [PR #22373](https://github.com/vllm-project/vllm-ascend/pull/22373) 草稿
  - 中文：[Performance][Qwen4Exp] Fuse QSA 准备内核
  - 原文：[Performance][Qwen4Exp] Fuse QSA preparation kernels
  - 说明：What this PR does This is the first QSA-focused 拆分 from 22365. It reduces Qwen4Exp/Qwen3.8-Flash-Next QSA preparation overhead by moving repeated step 元数据 work out of layer forward paths, fusing adjacent preparation/store operations

#### 2026-11-18

- [PR #22351](https://github.com/vllm-project/vllm-ascend/pull/22351) 进行中
  - 中文：[Feature] 在 Ascend 950 上为 Qwen3.8 提供 MXFP8 GBSA KV 缓存支持
  - 原文：[Feature] Support MXFP8 GBSA KV cache for Qwen3.8 on Ascend 950
  - 说明：Route Qwen3.8 QSA 预填充 and 解码 through ordinary GBSA. 新增 MXFP8 缓存 writes, scale handling for MTP, and per-token E4M3 LightningIndexerV2 for layers with the matching 量化 recipe. 支持 strided K/V views and mixed MXFP8/BF
- [PR #22077](https://github.com/vllm-project/vllm-ascend/pull/22077) 已合并
  - 中文：[Feature] 支持 ModelSlim INT8 and MXFP8 PLE embeddings for Qwen3.8
  - 原文：[Feature] Support ModelSlim INT8 and MXFP8 PLE embeddings for Qwen3.8
  - 说明：启用 ModelSlim group-32 INT8 and MXFP8 PLE embeddings for Qwen3.8-Flash-Next. Quantized PLE tables remain compact on the NPU or in registered host 显存; lookup dequantizes only requested rows to BF16 instead of expanding the full table.
- [PR #22291](https://github.com/vllm-project/vllm-ascend/pull/22291) 进行中
  - 中文：[CI][Nightly] 新增 Qwen3.8 A3-560T 共享 PD performance and full GPQA
  - 原文：[CI][Nightly] Add Qwen3.8 A3-560T shared PD performance and full GPQA
  - 说明：新增 Qwen3.8 Flash Next W4A8 夜间 coverage on A3-560T. One 共享 PD service lifecycle starts P, D and the proxy once, then runs four performance cases and full GPQA Diamond. - Model: Eco-Tech/Qwen3.8-Flash-Next-w4a8 . - 16 logical device
- [PR #22278](https://github.com/vllm-project/vllm-ascend/pull/22278) 进行中
  - 中文：功能：为Qwen3.8 Flash Next添加原生INT8 C8支持
  - 原文：feat: add native INT8 C8 support for Qwen3.8 Flash Next
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [Issue #22268](https://github.com/vllm-project/vllm-ascend/issues/22268) 进行中
  - 中文：[RFC] Residency-aware QSA 预填充 卸载 for PP and asymmetric P/D DCP
  - 原文：[RFC]: Residency-aware QSA prefill offload for PP and asymmetric P/D DCP
  - 说明：Motivation. Qwen3.8-Flash-Next combines QSA 注意力/索引器 caches with recurrent GDN/Mamba state. Rotating 预填充 layers through 共享 HBM buffers can increase logical 缓存 capacity, but a cold-前缀 long request still needs its own
- [PR #22266](https://github.com/vllm-project/vllm-ascend/pull/22266) 草稿
  - 中文：[Doc][Qwen] Clarify PLE host 卸载 setup
  - 原文：[Doc][Qwen] Clarify PLE host offload setup
  - 说明：补充文档 the Qwen3.8-Flash-Next PLE host 卸载 backend merged in 21751. Explain its BF16, Model Runner V2, ETP and 共享-显存 requirements, and give users a way to recover from the startup error in older images. 移除 six VLLM ASCEND
- [PR #19430](https://github.com/vllm-project/vllm-ascend/pull/19430) 已关闭
  - 中文：[Feature] 启用 Qwen3.8 Flash Next DFlash2 on Ascend
  - 原文：[Feature] Enable Qwen3.8 Flash Next DFlash2 on Ascend
  - 说明：新增 the minimal TP-path changes needed to 初始化 and run Qwen3.8-Flash-Next with a DFlash2 draft on Ascend: - Allow the dflash 投机 method when the draft architecture is DFlash2DraftModel , while preserving other Qwen4Exp validat
- [PR #22253](https://github.com/vllm-project/vllm-ascend/pull/22253) 进行中
  - 中文：[Feature] 启用 Qwen3.8 Flash Next DFlash2 on Ascend TP
  - 原文：[Feature] Enable Qwen3.8 Flash Next DFlash2 on Ascend TP
  - 说明：新增 only the three core changes 必填 to 初始化 and run Qwen3.8-Flash-Next with a DFlash2 draft on the Ascend TP path: - Allow the dflash 投机 method for DFlash2DraftModel while preserving all unrelated Qwen4Exp validation err

#### 2026-11-17

- [PR #22185](https://github.com/vllm-project/vllm-ascend/pull/22185) 草稿
  - 中文：[Integration][Draft] Preserve DT Qwen3.8-Flash-Next 优化 stack
  - 原文：[Integration][Draft] Preserve DT Qwen3.8-Flash-Next optimization stack
  - 说明：Purpose This draft PR preserves the complete Qwen3.8-Flash-Next 优化 stack used in the DT performance and profiling environment. It is intended for code review, environment reproduction, and sharing with collaborators; it is not cur
- [PR #21758](https://github.com/vllm-project/vllm-ascend/pull/21758) 已合并
  - 中文：[Performance] Skip QSA CPU length sync for Ascend builder
  - 说明：Qwen3.8-Flash-Next with MTP can skip the per-解码-step CPU 序列-length synchronization when every 元数据 consumer accepts the optimistic CPU upper bound and uses rejection-corrected lengths on device. The capability guard already al
- [PR #21362](https://github.com/vllm-project/vllm-ascend/pull/21362) 已合并
  - 中文：[BugFix] 修复 Qwen4Exp MTP position 缓存 for 长上下文
  - 原文：[BugFix] Fix Qwen4Exp MTP position cache for long context
  - 说明：What this PR does Fixes the long-context MTP position-缓存 mismatch for Qwen3.8-Flash-Next on the main branch while keeping the behavior change scoped to the Qwen4Exp model implementation. When the target model is started with --max-model-
- [PR #22137](https://github.com/vllm-project/vllm-ascend/pull/22137) 进行中
  - 中文：[Doc] 修复 DeepSeek-V4-Flash HCCL 缓冲区说明和 Qwen3.8-Flash-Next 容器挂载
  - 原文：[Doc] Fix DeepSeek-V4-Flash HCCL buffer note and Qwen3.8-Flash-Next container mounts
  - 说明：Changes Two tutorial doc fixes from community feedback: 1. DeepSeek-V4-Flash — HCCL buffer note (Fixes 22111) On A3 single-node deployment the service can abort during startup with: and VLLM ENGINE READY TIMEOUT S may need to be raised or t

#### 2026-11-16

- [PR #21751](https://github.com/vllm-project/vllm-ascend/pull/21751) 已合并
  - 中文：[Feature][Model] 新增 Qwen PLE UVA host 卸载 with DP 显存 sharing
  - 原文：[Feature][Model] Add Qwen PLE UVA host offload with DP memory sharing
  - 说明：新增 a UVA implementation of Qwen3.8-Flash-Next PLE host 卸载 on main. This carries the host lookup approach from 20560 onto the current model interfaces. - Register AscendPLEHostEmbedding through upstream register oot , without rebinding
- [PR #21988](https://github.com/vllm-project/vllm-ascend/pull/21988) 已关闭
  - 中文：Qwen3.8 flash next 修复 bug 1
  - 原文：Qwen3.8 flash next fix bug 1
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [PR #21979](https://github.com/vllm-project/vllm-ascend/pull/21979) 进行中
  - 中文：[BugFix][v0.32.0rc] Fall back for Qwen4 QSA norm and RoPE
  - 说明：On releases/v0.32.0rc , Qwen3.8-Flash-Next can fail warmup with QSA main-注意力 融合 norm+RoPE ABI is not satisfied ; ineligible 索引器 query/compressed-key inputs also raise. Fall back to RMSNorm plus the existing Ascend RoPE helper f
- [PR #20756](https://github.com/vllm-project/vllm-ascend/pull/20756) 已合并
  - 中文：[BugFix][Model] 支持 dense 序列 parallelism for the Qwen3.5 family (Qwen3.8-27B)
  - 原文：[BugFix][Model] Support dense sequence parallelism for the Qwen3.5 family (Qwen3.8-27B)
  - 说明：Port of 19001 ( releases/v0.30.0 ) to main. Same content. Upstream vLLM gates 序列 parallelism on use 序列 parallel moe , which requires an MoE 检查点 with expert parallelism. As a result, dense Qwen3.5-family 检查点 (Qwen3

#### 2026-11-14

- [PR #21861](https://github.com/vllm-project/vllm-ascend/pull/21861) 进行中
  - 中文：[Doc] Drop enable_flashcomm1 from single-card Qwen3.8-27B examples
  - 说明：Fixes 21189 The 950DT and 950PR single-card examples in docs/source/tutorials/models/Qwen3.8-27B.md run vllm serve with --tensor-parallel-size 1 while also passing --additional-配置 '{"启用 cpu binding": true, "启用 flashcomm1": true}

#### 2026-11-13

- [PR #21851](https://github.com/vllm-project/vllm-ascend/pull/21851) 进行中
  - 中文：[Feature] Port RecoverSSM, PP/SP, 解码-PP and PCP stack to main
  - 原文：[Feature] Port RecoverSSM, PP/SP, Decode-PP and PCP stack to main
  - 说明：Summary This PR ports the Qwen3.8 Flash Next work from 21636 to the current main branch and folds the related changes into one reviewable stack. The stack includes: - the PRs referenced by 21636: 20485, 21627, 21589, 20943, 20944, and 20947
- [PR #21844](https://github.com/vllm-project/vllm-ascend/pull/21844) 进行中
  - 中文：[Test] 为 Qwen3.8-27B W8A8 添加 A2 KV 池保护案例
  - 原文：[Test] Add A2 KV-pool protection cases for Qwen3.8-27B W8A8
  - 说明：Adds A2 KV-pool protection cases for the hybrid-GDN Qwen3.8-27B W8A8 model. Two mooncake scenarios run on a single A2 card (TP=1) on the 共享 a2-1 pool, where the per-job NUMA cpuset binding keeps the A/B ratios measurable: scenario backe
- [PR #21829](https://github.com/vllm-project/vllm-ascend/pull/21829) 进行中
  - 中文：[Doc][BugFix] 修复 FlashComm1 settings in Qwen3.8-27B TP=1 examples
  - 原文：[Doc][BugFix] Fix FlashComm1 settings in Qwen3.8-27B TP=1 examples
  - 说明：The Qwen3.8-27B tutorial enables 启用 flashcomm1 in the 950DT and 950PR examples even though both use --tensor-parallel-size 1 . FlashComm should be 启用 only for supported TP 1 configurations. The v0.23.0 运行时 shown in 21189 reject
- [PR #21773](https://github.com/vllm-project/vllm-ascend/pull/21773) 已合并
  - 中文：[Doc][releases/v0.32.0rc] Clarify Qwen3.8-Flash-Next PD 运行时 requirements
  - 原文：[Doc][releases/v0.32.0rc] Clarify Qwen3.8-Flash-Next PD runtime requirements
  - 说明：Follow-up to 21752. 启用 Engram DP 共享 显存 explicitly in the A3 three-tier 池化 预填充 and 950DT image-and-text 10K 解码 examples. Clarify the Mooncake prerequisite, local image paths, 1M MTP 运行时 requirements, and the per-
- [PR #21774](https://github.com/vllm-project/vllm-ascend/pull/21774) 已合并
  - 中文：[Doc] Clarify Qwen3.8-Flash-Next PD 运行时 requirements
  - 原文：[Doc] Clarify Qwen3.8-Flash-Next PD runtime requirements
  - 说明：Follow-up to 21692. 启用 Engram DP 共享 显存 explicitly in the A3 three-tier 池化 预填充 and 950DT image-and-text 10K 解码 examples. Clarify the Mooncake prerequisite, local image paths, 1M MTP 运行时 requirements, and the per-
- [PR #21771](https://github.com/vllm-project/vllm-ascend/pull/21771) 进行中
  - 中文：[Feature][Model] Integrate CANN LightningIndexerV2 via its Torch interface for QSA
  - 说明：Replace Qwen3.8/Qwen4Exp QSA's per-query LightningIndexer V1 path with request-batched LightningIndexerV2 through the CANN-provided cann ops transformer Torch interface. - Keep one adapter in models/qwen4 exp/lightning 索引器.py , calling
- [PR #21692](https://github.com/vllm-project/vllm-ascend/pull/21692) 已合并
  - 中文：[Doc] Expand Qwen3.8-Flash-Next A3 PD deployment guidance
  - 说明：新增 A3 image-and-text 10K and 1M long-context PD examples. The image-and-text example uses vision-encoder data parallelism on 预填充 and exposes a separate API per 解码 DP rank. - 对齐 the basic and base 池化 A3 commands with the r
- [PR #21752](https://github.com/vllm-project/vllm-ascend/pull/21752) 已合并
  - 中文：[Doc][releases/v0.32.0rc] Sync Qwen3.8 Flash Next PD deployment guide
  - 说明：Backports the seven documentation commits from 21692 to releases/v0.32.0rc . This adds the A2 and A3 image-and-text and long-context PD examples, aligns the A3 three-tier 池化 topology, and makes the host huge-page troubleshooting note a

#### 2026-11-12

- [Issue #21641](https://github.com/vllm-project/vllm-ascend/issues/21641) 已关闭
  - 中文：[Feature] 310P运行Qwen3.8-27B-w8a8-310p，出现DIST call hccl api failed
  - 原文：[Feature]: 310P运行Qwen3.8-27B-w8a8-310p，出现DIST call hccl api failed
  - 说明：启动容器的命令： docker run -it -d \ --shm-size=1g \ --net=host \ --name Qwen3.8-27B \ --device=/dev/davinci0 \ --device=/dev/davinci1 \ --device=/dev/davinci2 \ --device=/dev/davinci3 \ --device /dev/davinci manager \ --device /dev/devmm svm \ --d
- [Issue #21647](https://github.com/vllm-project/vllm-ascend/issues/21647) 进行中
  - 中文：[Bug] Fail to load Qwen3.8-Flash-Next model.
  - 原文：[Bug]: Fail to load Qwen3.8-Flash-Next model.

#### 2026-11-11

- [PR #21589](https://github.com/vllm-project/vllm-ascend/pull/21589) 草稿
  - 中文：[Performance] Skip QSA CPU length sync for Ascend builder
  - 说明：Qwen3.8-Flash-Next with MTP can skip the per-解码-step CPU 序列-length synchronization when every 元数据 consumer accepts the optimistic CPU upper bound and uses rejection-corrected lengths on device. The capability guard already al
- [Issue #21529](https://github.com/vllm-project/vllm-ascend/issues/21529) 进行中
  - 中文：MTP acceptance 回退 on v0.32.0rc-a5 vs v0.30.0-a5 (Qwen3.8-27B, mxfp8 KV, same CLI): 49% -> 41.6%
  - 原文：MTP acceptance regression on v0.32.0rc-a5 vs v0.30.0-a5 (Qwen3.8-27B, mxfp8 KV, same CLI): 49% -> 41.6%
  - 说明：拆分 from 21285 as suggested there: MTP acceptance 回退 on the v0.32 line, independent of the KV 缓存 layout question. Setup (unchanged between the two runs) - Atlas 950DT (8x96GB), Docker, driver 25.1.rc2 - Model: Qwen3.8-27B w8a8c
- [Issue #21528](https://github.com/vllm-project/vllm-ascend/issues/21528) 进行中
  - 中文：[Feature] MXFP8 KV 缓存: per-query indexed (top-k) 注意力 reads from the PA_NZ packet layout
  - 原文：[Feature]: MXFP8 KV cache: per-query indexed (top-k) attention reads from the PA_NZ packet layout
  - 说明：Follow-up to 21285 (triaged as feature request). Use case: 稀疏 注意力 (LSA/QSA) reads on Qwen3.8-27B full-注意力 layers (16 of 64) on 950DT, CANN 9.2.1, vllm-ascend v0.30.0-a5, --kv-缓存-dtype mxfp8 . What we'd want the feature re

#### 2026-11-10

- [PR #21432](https://github.com/vllm-project/vllm-ascend/pull/21432) 已合并
  - 中文：[Doc] 对齐 Qwen3.8 950DT PD examples with tested settings
  - 原文：[Doc] Align Qwen3.8 950DT PD examples with tested settings
  - 说明：对齐 the Qwen3.8-Flash-Next 950DT products basic PD limits and 池化 connectors with the supplied tested settings. For basic PD, set both 预填充 and 解码 to --max-model-len 143360 and --max-num-seqs 64 . 更新 the deployment table an
- [PR #21433](https://github.com/vllm-project/vllm-ascend/pull/21433) 已合并
  - 中文：[Doc][releases/v0.32.0rc] 对齐 Qwen3.8 950DT PD examples
  - 原文：[Doc][releases/v0.32.0rc] Align Qwen3.8 950DT PD examples
  - 说明：对齐 the Qwen3.8-Flash-Next 950DT products basic PD limits and 池化 connectors with the supplied tested settings. For basic PD, set both 预填充 and 解码 to --max-model-len 143360 and --max-num-seqs 64 . 更新 the deployment table an
- [PR #21367](https://github.com/vllm-project/vllm-ascend/pull/21367) 已合并
  - 中文：[Doc] 新增 950DT long-context PD case for Qwen3.8-Flash-Next
  - 原文：[Doc] Add 950DT long-context PD case for Qwen3.8-Flash-Next
  - 说明：新增 a 950DT products long-context PD example after the image-and-text 10K case. Both roles use TP4 × DP1, a maximum model length of 1,010,000 tokens, 16 sequences, 4096 batch tokens, and matching YaRN factor-4 overrides. Retain the supplied
- [PR #21369](https://github.com/vllm-project/vllm-ascend/pull/21369) 已合并
  - 中文：[Doc][releases/v0.32.0rc] 新增 Qwen3.8-Flash-Next long-context PD case
  - 原文：[Doc][releases/v0.32.0rc] Add Qwen3.8-Flash-Next long-context PD case
  - 说明：新增 a 950DT products long-context PD example after the image-and-text 10K case. Both roles use TP4 × DP1, a maximum model length of 1,010,000 tokens, 16 sequences, 4096 batch tokens, and matching YaRN factor-4 overrides. Retain the supplied

#### 2026-11-09

- [PR #21347](https://github.com/vllm-project/vllm-ascend/pull/21347) 已合并
  - 中文：[BugFix] 修复 Qwen4Exp MTP position 缓存 for 长上下文
  - 原文：[BugFix] Fix Qwen4Exp MTP position cache for long context
  - 说明：What this PR does Fixes the long-context MTP position-缓存 mismatch for Qwen3.8-Flash-Next while keeping the behavior change scoped to the Qwen4Exp model implementation. When the target model is started with --max-model-len 1010000 and YaR
- [PR #21194](https://github.com/vllm-project/vllm-ascend/pull/21194) 已合并
  - 中文：[Performance][Model] 启用 Qwen4Exp device preprocessing and host ViT 元数据
  - 原文：[Performance][Model] Enable Qwen4Exp device preprocessing and host ViT metadata
  - 说明：Qwen4Exp (Qwen3.8-Flash-Next) inherits the upstream multimodal processor and therefore misses the Ascend raw-image preprocessing path already used by Qwen3.5-VL. Register the existing Ascend processor and preprocessing mixin while preservin
- [Issue #21341](https://github.com/vllm-project/vllm-ascend/issues/21341) 进行中
  - 中文：[Performance] Qwen3.8-Flash-Next on 910B4: async scheduling improves 解码 but can worsen short-burst TTFT
  - 原文：[Performance]: Qwen3.8-Flash-Next on 910B4: async scheduling improves decode but can worsen short-burst TTFT
  - 说明：Proposal to 改进 performance We run Qwen3.8-Flash-Next W8A8 on four Ascend 910B4 NPUs, with TP4, expert parallelism and no 投机解码 . Native async scheduling made 解码 much faster, but TTFT became slower and less consistent
- [PR #21230](https://github.com/vllm-project/vllm-ascend/pull/21230) 已合并
  - 中文：[CI] Use W4A8 检查点 for Qwen3.8 Flash-Next A5 夜间
  - 原文：[CI] Use W4A8 checkpoint for Qwen3.8 Flash-Next A5 nightly
  - 说明：Use Eco-Tech/Qwen3.8-Flash-Next-w4a8-mxfp for the Qwen3.8 Flash-Next A5 夜间 on releases/v0.32.0rc , keeping the existing Eco-Tech/ ModelScope namespace. - 更新 the model identifier and matching served model name. - 重命名 only this A5
- [PR #21312](https://github.com/vllm-project/vllm-ascend/pull/21312) 进行中
  - 中文：[BugFix][Spec Decode] Size nested MTP draft position 缓存
  - 原文：[BugFix][Spec Decode] Size nested MTP draft position cache
  - 说明：What this PR does Fixes long-context MTP startup/运行时 failures for models whose text 配置 is nested under hf text 配置 (for example Qwen3.8-style configs). The vLLM revision currently pinned by vLLM Ascend tries to size the MT

### Qwen3.6

#### 2026-12-03

- [Issue #24429](https://github.com/vllm-project/vllm-ascend/issues/24429) 进行中
  - 中文：[Doc] Feedback for `/zh-cn/v0.30.0/tutorials/models/Qwen3.6-35B-A3B.html`A3社区配置和基线不一致，社区配置也达不到基线
  - 原文：[Doc]: Feedback for `/zh-cn/v0.30.0/tutorials/models/Qwen3.6-35B-A3B.html`A3社区配置和基线不一致，社区配置也达不到基线
  - 说明：📚 The doc issue wiki里有基线配置为 现在基线上一般都是默认为社区配置的，所以最好社区配置和基线配置保持一致 Suggest a potential alternative/修复 No response
- [PR #23959](https://github.com/vllm-project/vllm-ascend/pull/23959) 已合并
  - 中文：[Doc] 新增 Qwen3.6-35B A3 PD deployment example
  - 原文：[Doc] Add Qwen3.6-35B A3 PD deployment example
  - 说明：Adds a Qwen3.6-35B-A3B W8A8 A3 预填充-解码 deployment example, following the structure of 23900 while using the supplied A3 colocated 配置 as the starting point. - Single-host 1P1D on four A3 NPUs: P uses devices 4/5 and D uses

#### 2026-12-02

- [PR #22265](https://github.com/vllm-project/vllm-ascend/pull/22265) 已合并
  - 中文：[Doc][配方] 为 Qwen3.5-27B/Qwen3.6-27B 添加并对齐 Ascend 覆盖层
  - 原文：[Doc][Recipe] Add and align Ascend overlays for Qwen3.5-27B / Qwen3.6-27B
  - 说明：Adds the Ascend overlay for Qwen/Qwen3.5-27B and aligns Qwen/Qwen3.6-27B with the v0.30.0 line. Both changes are Huawei-scoped. - recipes/overlays/Qwen/Qwen3.5-27B.yaml (new) : default BF16 TP2; ascend w8a8 a3 (TP2 + DP8, 133120 context, MT
- [PR #24291](https://github.com/vllm-project/vllm-ascend/pull/24291) 进行中
  - 中文：[Doc] 新增 Qwen3.6-35B A3 and 950DT pooled PD examples
  - 原文：[Doc] Add Qwen3.6-35B A3 and 950DT pooled PD examples
  - 说明：What this PR does Adds Section 5.4 to the Qwen3.6-35B-A3B model guide with separate A3 Series and 950DT Products tabs for 预填充-解码 disaggregation with a 共享 MemCache DRAM KV 缓存 pool. - Reuses the ordinary PD launchers and Moonca

#### 2026-12-01

- [PR #23978](https://github.com/vllm-project/vllm-ascend/pull/23978) 进行中
  - 中文：[BugFix] Select the 融合 MoE scaling contract from the native factory
  - 原文：[BugFix] Select the fused MoE scaling contract from the native factory
  - 说明：After fixing worker-patch import in 23977, Qwen3.6-35B-A3B MXFP8 TP2 + EP reached model construction but failed because Ascend forwarded apply routed scale to output to a core factory that accepts routed scale mode . The pinned main checkou
- [PR #23977](https://github.com/vllm-project/vllm-ascend/pull/23977) 进行中
  - 中文：[BugFix] Select the DeepSeek Eagle relay by core API capability
  - 说明：On the pinned vLLM main commit, a Qwen3.6 MXFP8 TP2 launch failed while eagerly importing Ascend's worker patches. The DeepSeek patch selected the legacy relay using the version label 0.34.0 and tried to copy EagleModelMixin. aux upstream t

#### 2026-11-30

- [PR #23900](https://github.com/vllm-project/vllm-ascend/pull/23900) 进行中
  - 中文：[Doc] 新增 Qwen3.6 950DT PD deployment example
  - 原文：[Doc] Add Qwen3.6 950DT PD deployment example
  - 说明：Adds an English 950DT 预填充-解码 disaggregation example to the Qwen3.6-35B-A3B model guide. The example runs 1P1D on two NPUs of one host (TP1/DP1 per service), with MooncakeConnectorV2, HIXL endpoint 配置, a Pull proxy, and re
- [PR #23108](https://github.com/vllm-project/vllm-ascend/pull/23108) 已合并
  - 中文：[BugFix][Worker] Drop the hard divisibility check for hybrid KV pages
  - 说明：The Ascend worker 必填 unpadded hybrid KV page sizes to divide evenly so it could pack an integer number of smaller 内核 pages into each 共享 调度器 page. It rejected non-divisible layouts before physical page padding. vLLM-Ascen

#### 2026-11-28

- [PR #23620](https://github.com/vllm-project/vllm-ascend/pull/23620) 进行中
  - 中文：[Doc][配方] 将 Qwen/Qwen3.6-35B-A3B A3 W8A8 预设与教程对齐
  - 原文：[Doc][Recipe] Align Qwen/Qwen3.6-35B-A3B A3 W8A8 preset with tutorial
  - 说明：Adds ascend a3 w8a8 tp2 ep as the default Recipes preset for Qwen/Qwen3.6-35B-A3B → Ascend A3 ( ascend 910c ) → W8A8 → single-node TP . The tutorial uses two NPUs to serve this 稀疏 MoE 检查点. The preset makes that deployment selecta
- [PR #23580](https://github.com/vllm-project/vllm-ascend/pull/23580) 草稿
  - 中文：[Feature] 将预填充图像网格转发到 PD 代理进行解码
  - 原文：[Feature] Forward prefill image grids to decode in the PD proxy
  - 说明：The PD example proxy currently forwards original images to 解码 after 预填充 has already processed them. For the validated Qwen3.6 deployment, forward the 预填充 image grids so 解码 can construct multimodal placeholders while skipping

#### 2026-11-27

- [PR #9529](https://github.com/vllm-project/vllm-ascend/pull/9529) 已关闭
  - 中文：[CI][Doc] 添加对 Qwen3.6 模型的支持并更新 E2E tests
  - 原文：[CI][Doc] Add Qwen3.6 model support and update E2E tests
  - 说明：新增 Qwen3.6 model 支持 and 更新 E2E tests Qwen/Qwen3.5-35B-A3B --- Qwen/Qwen3.6-35B-A3B Qwen/Qwen3.5-27B --- Qwen/Qwen3.6-27B 1. 新增 Qwen/Qwen3.6-27B and Qwen/Qwen3.6-35B-A3B to the model/dataset download list for CI 重命名 4-cards E2E

#### 2026-11-25

- [PR #23262](https://github.com/vllm-project/vllm-ascend/pull/23262) 草稿
  - 中文：[Feature] 新增 Qwen3.6-27B DMTP 投机解码 on Ascend
  - 原文：[Feature] Add Qwen3.6-27B DMTP speculative decoding on Ascend
  - 说明：新增 experimental Piggy12/Qwen3.6-27B-DMTP 支持 in Ascend Model Runner V2. The target's native MTP head proposes T1, its normalized hidden state conditions the DFlash2 residual, and DFlash2 proposes T2–T7. The Qwen3.6-27B target verifies
- [Issue #23260](https://github.com/vllm-project/vllm-ascend/issues/23260) 进行中
  - 中文：[RFC] Qwen3.6-27B DMTP 投机解码 on Ascend A3
  - 原文：[RFC]: Qwen3.6-27B DMTP speculative decoding on Ascend A3
  - 说明：Motivation. This is an implementation follow-up to @HF-001’s DMTP RFC 21947. We propose an opt-in dmtp method for Qwen/Qwen3.6-27B on Ascend Model Runner V2. The target already has a native multi-token prediction (MTP) head. The DMTP checkp
- [PR #23211](https://github.com/vllm-project/vllm-ascend/pull/23211) 草稿
  - 中文：[Performance][310P] Async MTP step 0 and 减少 post-MTP host preparation overhead
  - 原文：[Performance][310P] Async MTP step 0 and reduce post-MTP host preparation overhead
  - 说明：On Ascend 310P MRv2 with MTP 投机解码 (e.g., Qwen3.6-35B-A3B W8A8, Qwen3.6-27B), profiling showed two major host-side 解码 bubbles compared to the MRv1 baseline: 1. Main Graph → MTP Draft Graph serialization bubble (~3.8–4.2 m
- [PR #22588](https://github.com/vllm-project/vllm-ascend/pull/22588) 已合并
  - 中文：[Doc][配方] 为 Qwen3.6-35B-A3B Ascend 配方添加 ascend_910b 支持
  - 原文：[Doc][Recipe] Add ascend_910b support for Qwen3.6-35B-A3B Ascend recipe
  - 说明：更新 Qwen3.6-35B-A3B.yaml under vllm-ascend/recipes/overlays/Qwen, 新增 Ascend 910B 支持 for Qwen3.6-35B-A3B. No. Recipes 元数据 only (builder output for Huawei hardware on recipes.vllm.a
- [PR #22546](https://github.com/vllm-project/vllm-ascend/pull/22546) 已合并
  - 中文：[Doc][配方]更新 Qwen3.6-27B.yaml 以支持 Ascend 910B
  - 原文：[Doc][recipe]update Qwen3.6-27B.yaml to support ascend 910B
  - 说明：更新 Qwen3.6-27B.yaml under vllm-ascend/recipes/overlays/Qwen, 新增 Ascend 910B 支持 for Qwen3.6-27B-w8a8 No. Recipes 元数据 only (builder output for Huawei hardware on recipes.vllm.ai),
- [PR #23127](https://github.com/vllm-project/vllm-ascend/pull/23127) 草稿
  - 中文：[Performance] Reuse Qwen vision RoPE coefficients on A5
  - 说明：This PR reduces Qwen3.6 vision-预填充 launch overhead on Ascend A5 (950PR/950DT) while retaining the existing ACLNN rotary-position-embedding and FusedInferAttention paths. AscendApplyRotaryEmb expands half-width NeoX cosine and sine tenso

#### 2026-11-20

- [PR #22166](https://github.com/vllm-project/vllm-ascend/pull/22166) 已关闭
  - 中文：[BugFix][MRV2] 为 DFlash2 对齐不可分割的混合注意力页面
  - 原文：[BugFix][MRV2] Align non-divisible hybrid attention pages for DFlash2
  - 说明：Qwen3.6-35B-A3B with a DFlash2 draft can fail during MRV2 hybrid KV-缓存 initialization because the largest dense 注意力 page is not necessarily divisible by every smaller page. In the tested TP=2 配置, the target's unpadded at
- [PR #22120](https://github.com/vllm-project/vllm-ascend/pull/22120) 已合并
  - 中文：[CI] 修复 984k scenario 测试用例 under 每周
  - 原文：[CI] Fix 984k scenario test cases under weekly
  - 说明：1、修复 984k scenario 测试用例: Qwen3.5-122B-A10B-w4a8-A3 Qwen3.6-35B-A3B-w4a8-A3 2、Increase the output length limit for AIME 精度 cases — the current limit is too short and causes a severe 精度 drop due to truncation. 3、更新 the

#### 2026-11-19

- [PR #22489](https://github.com/vllm-project/vllm-ascend/pull/22489) 草稿
  - 中文：[Performance][A3] 集成 Qwen3.6 GDN 和注意力优化
  - 原文：[Performance][A3] Integrate Qwen3.6 GDN and attention optimizations
  - 说明：Consolidates the current Qwen3.6-35B-A3B adaptation and 优化 work into one reviewable integration snapshot, based on 6abfc9dee6bc6e14067e0f7704ee5636416b87a5 . - Integrates head-first GDN 预填充 layout work from 22010, the minimal

#### 2026-11-17

- [PR #22117](https://github.com/vllm-project/vllm-ascend/pull/22117) 进行中
  - 中文：[BugFix][KV Transfer] 修复 Mooncake TP1 pull with MXFP8 KV 缓存
  - 原文：[BugFix][KV Transfer] Fix Mooncake TP1 pull with MXFP8 KV cache
  - 说明：Fixes 22110 MooncakeConnectorV2 rejects the four-dimensional physical PA NZ block during KV 缓存 registration for Qwen3.6-35B-A3B with MXFP8 KV 缓存 and Model Runner V2. The GQA layout parser expects three dimensions. Register the PA NZ v
- [Issue #22110](https://github.com/vllm-project/vllm-ascend/issues/22110) 进行中
  - 中文：[Bug] MooncakeConnectorV2 rejects the MXFP8 KV block on Qwen3.6-35B-A3B with Model Runner V2
  - 原文：[Bug]: MooncakeConnectorV2 rejects the MXFP8 KV block on Qwen3.6-35B-A3B with Model Runner V2

#### 2026-11-13

- [PR #20808](https://github.com/vllm-project/vllm-ascend/pull/20808) 已合并
  - 中文：[Doc][Recipe] 新增 Ascend overlay for Qwen3.6-35B-A3B
  - 原文：[Doc][Recipe] Add Ascend overlay for Qwen3.6-35B-A3B
  - 说明：This PR adds the Huawei-scoped recipe overlay for Qwen/Qwen3.6-35B-A3B . Variants: - ascend w8a8 a3 (Ascend 910C): W8A8 检查点, variant tp: 2 , BF16 activations, no 专家并行, 135168 context, FULL AND PIECEWISE ACLGraph, HCCL BUFF
- [PR #21757](https://github.com/vllm-project/vllm-ascend/pull/21757) 进行中
  - 中文：[Doc] 避免 disabling ACLGraph in Qwen3.6 MTP guidance
  - 原文：[Doc] Avoid disabling ACLGraph in Qwen3.6 MTP guidance
  - 说明：移除 enforce eager: true from the Qwen3.6 MTP performance-tuning example. On Model Runner V2, this option forces the draft model's compilation mode to NONE ; the multi-module MTP speculator also sets its ACLGraph mode to NONE . Following

#### 2026-11-12

- [Issue #20609](https://github.com/vllm-project/vllm-ascend/issues/20609) 已关闭
  - 中文：[MRV2] Qwen3.6-35B-A3B batched MTP is not batch-invariant: identical prompts in one batch diverge (MRV1 and MRV2)
  - 说明：Summary On Atlas 800T A3, Qwen3.6-35B-A3B W8A8 with qwen3 5 mtp and two concurrent prompts is not reproducible within either MRV1 or MRV2. Both runners exceed the 解码 tolerance on the second prompt and both eventually diverge on token id
- [Issue #20608](https://github.com/vllm-project/vllm-ascend/issues/20608) 已关闭
  - 中文：[MRV2] Qwen3.6-35B-A3B 预填充 TTFT 回退: host ACLNN workspace/tiling is not reused
  - 原文：[MRV2] Qwen3.6-35B-A3B prefill TTFT regression: host ACLNN workspace/tiling is not reused
  - 说明：Summary On Atlas 800T A3, with Qwen3.6-35B-A3B W8A8, TP=2, MTP=3 and ACL Graph 启用, the MRV2 model runner is 25.4% slower than MRV1 on 预填充 TTFT for batch=4, prompt len=2048, max tokens=1 . The 回退 is reproducible and is not c
- [Issue #20153](https://github.com/vllm-project/vllm-ascend/issues/20153) 已关闭
  - 中文：[MRV2] Complete Qwen3.6 adaptation on Model Runner v2 and ensure 精度/performance parity with MRV1
  - 原文：[MRV2] Complete Qwen3.6 adaptation on Model Runner v2 and ensure accuracy/performance parity with MRV1
  - 说明：Motivation Model Runner v2 is the next-generation worker path in vllm-ascend ( vllm ascend/worker/v2/ ), and the Qwen3.6 family (dense 27B and MoE 35B-A3B) is currently exercised on MRV1 only. Existing reports show the MRV2 path is not read
- [PR #20624](https://github.com/vllm-project/vllm-ascend/pull/20624) 已关闭
  - 中文：test: 新增 Qwen3.6 MRV1/MRV2 parity e2e coverage
  - 原文：test: add Qwen3.6 MRV1/MRV2 parity e2e coverage
  - 说明：Summary Adds tests/e2e/pull request/one card/model runner v2/test qwen3 6 mrv2.py covering the Qwen3.6 family on Model Runner V2 versus Model Runner V1. Coverage: - batch=1 parity: TP1 and TP2, eager and FULL 解码 ONLY , greedy and random
- [PR #20623](https://github.com/vllm-project/vllm-ascend/pull/20623) 已关闭
  - 中文：docs: 补充文档 Qwen3.6 Model Runner V2 支持 and known issues
  - 原文：docs: document Qwen3.6 Model Runner V2 support and known issues
  - 说明：Summary - 35B-A3B tutorial: 新增 Known Issues for Model Runner V2 covering the 预填充 TTFT host overhead ( 20608) and the batch 1 divergence ( 20609); renumber FAQ to 11 and 更新 its in-page reference. - 27B tutorial: 新增 a Model Runner V
- [Issue #21749](https://github.com/vllm-project/vllm-ascend/issues/21749) 进行中
  - 中文：[MRV2] Qwen3.6 在 Model Runner v2 上的适配以及与 Model Runner v1 的准确性/performance 对比
  - 原文：[MRV2] Qwen3.6 adaptation on Model Runner v2 and accuracy/performance parity with Model Runner v1
  - 说明：Objective Complete Qwen3.6 adaptation on Model Runner V2 and establish 精度 / performance parity with the frozen Model Runner V1 reference, on a reproducible environment. Reference environment for every number below: vLLM-Ascend v0.30.0
- [PR #21748](https://github.com/vllm-project/vllm-ascend/pull/21748) 进行中
  - 中文：[Misc][MRV2] 公开 ACLNN_CACHE_LIMIT 以诊断 Qwen3.6 预填充开销
  - 原文：[Misc][MRV2] Expose ACLNN_CACHE_LIMIT to diagnose Qwen3.6 prefill overhead
  - 说明：Branch status (2026-12-02): rebased onto main 8409f73f . The FAQ section was renumbered to 27 after the current FAQ list; the advisory, env comment and test keep the per-thread / process-wide wording. CI runs the unit test on the current tr
- [PR #21747](https://github.com/vllm-project/vllm-ascend/pull/21747) 进行中
  - 中文：[Doc][MRV2] Document Qwen3.6 模型运行器 V2 支持和已知问题
  - 原文：[Doc][MRV2] Document Qwen3.6 Model Runner V2 support and known issues
  - 说明：Documents how Qwen3.6 runs on Model Runner V2 and what is currently known to be imperfect: - docs/source/user guide/支持 matrix/supported models.md : notes that Model Runner V2 is the only runner in this release and links the two open V2
- [PR #21746](https://github.com/vllm-project/vllm-ascend/pull/21746) 进行中
  - 中文：[Test][MRV2] 添加 Qwen3.6 MRV1/MRV2 准确性奇偶校验案例和记录的黄金标准
  - 原文：[Test][MRV2] Add Qwen3.6 MRV1/MRV2 accuracy parity cases and recorded goldens
  - 说明：Branch status (2026-12-02): rebased onto main 8409f73f . The three CI lists were re-applied to the current entries (only the Qwen3.6 rows were 新增; existing estimates were kept), and the test modules were adjusted to the current lint rule
- [PR #21745](https://github.com/vllm-project/vllm-ascend/pull/21745) 进行中
  - 中文：[Feature][模型][MRV2] 在 Model Runner V2 上启用 Qwen3.6 dense/MoE W8A8，并与 Model Runner V1 保持一致
  - 原文：[Feature][Model][MRV2] Enable Qwen3.6 dense/MoE W8A8 on Model Runner V2 with Model Runner V1 parity
  - 说明：Task scope This is the main (code) pull request of the task "Complete Qwen3.6 adaptation on Model Runner V2 and ensure 精度/performance parity with Model Runner V1" . - Sibling PRs: 21746 (parity tests + recorded goldens), 21747 (suppor
- [Issue #21743](https://github.com/vllm-project/vllm-ascend/issues/21743) 进行中
  - 中文：[Test] Qwen3.6/Qwen3.5 spec-解码 acceptance goldens are stale and not reproducible
  - 原文：[Test] Qwen3.6/Qwen3.5 spec-decode acceptance goldens are stale and not reproducible
  - 说明：Summary Three in-tree spec-解码 acceptance tests assert a 修复 golden value with an 8-10% tolerance. On vLLM-Ascend v0.30.0 (CANN 9.1.0, driver 25.5.0, Atlas 800T A3) all three measure higher , two of them fail, and the dense case additi
- [Issue #21742](https://github.com/vllm-project/vllm-ascend/issues/21742) 进行中
  - 中文：[MRV2] Qwen3.6-35B-A3B batched MTP is not batch-invariant: identical prompts diverge at index 10-22
  - 说明：Summary With more than one 序列 in a 调度器 batch and MTP 投机解码 启用, two identical prompts can produce different final token sequences , on Model Runner V1 as well as on Model Runner V2. The first divergent token i
- [Issue #21741](https://github.com/vllm-project/vllm-ascend/issues/21741) 进行中
  - 中文：[MRV2] Qwen3.6 预填充：主机端 ACLNN 工作空间/分块开销随着算子工作集增加而增加
  - 原文：[MRV2] Qwen3.6 prefill: host-side ACLNN workspace/tiling overhead grows with the operator working set
  - 说明：Summary On Model Runner V2 with 投机解码 and ACL Graph, the host side of a 预填充 wave costs more than on Model Runner V1: the NPU executes the same operators at the same speed, but aclnn GetWorkspaceSize / Tiling calls occupy
- [Issue #21740](https://github.com/vllm-project/vllm-ascend/issues/21740) 进行中
  - 中文：[MRV2] Qwen3.6 long-context 预填充 is ~36% slower on Model Runner V2: the blocking seq-len sync removes stream 重叠
  - 原文：[MRV2] Qwen3.6 long-context prefill is ~36% slower on Model Runner V2: the blocking seq-len sync removes stream overlap
  - 说明：Summary On Atlas 800T A3, Qwen3.6-27B W8A8 with TP=2, Model Runner V2 needs +36% wall time for a ~200k-token 预填充 while executing the same operators, the same number of times, at the same speed as Model Runner V1 (+0.4% NPU time, +2.4% h
- [PR #21649](https://github.com/vllm-project/vllm-ascend/pull/21649) 进行中
  - 中文：[Doc][Misc] 修复 Supported Features link in Qwen3.5-27B/Qwen3.6-27B tutorial
  - 原文：[Doc][Misc] Fix Supported Features link in Qwen3.5-27B/Qwen3.6-27B tutorial
  - 说明：The first link in the "Supported Features" section of the Qwen3.5-27B & Qwen3.6-27B tutorial is labeled "Supported Features List", but it pointed to user guide/支持 matrix/supported models.md (the Supported Models page). This PR points i

#### 2026-11-11

- [PR #21365](https://github.com/vllm-project/vllm-ascend/pull/21365) 已合并
  - 中文：[Test][DSpark] Make the 修复 Qwen3.6 logprob comparison opt-in
  - 原文：[Test][DSpark] Make the fixed Qwen3.6 logprob comparison opt-in
  - 说明：The Qwen3.6-27B DSpark graph replay test intermittently fails when comparing ordinary 解码 with 修复 DSpark. In the reported failure, both paths selected the same token, but their logprobs differed by 0.1472 , exceeding the 0.1378 tole
- [Issue #21532](https://github.com/vllm-project/vllm-ascend/issues/21532) 已关闭
  - 中文：[Doc] Qwen3.6-35B-A3B A2/A3 w8a8 example still uses --dtype float16 and fails with aclnn 161002 (page not covered by #12919)
  - 原文：[Doc]: Qwen3.6-35B-A3B A2/A3 w8a8 example still uses --dtype float16 and fails with aclnn 161002 (page not covered by #12919)
  - 说明：📚 The doc issue Page : tutorials/models/Qwen3.6-35B-A3B.html — both the zh-cn latest (dev) and the stable v0.30.0 source are affected. Section 5.1 "A2 Series / A3 Series" still ships the following startup example for the W8A8 检查点 Ec
- [PR #21559](https://github.com/vllm-project/vllm-ascend/pull/21559) 已合并
  - 中文：[Doc] Drop --dtype from Qwen3.6-35B-A3B A2/A3 w8a8 example
  - 说明：The Qwen3.6-35B-A3B tutorial ("A2 Series / A3 Series" deployment tab) forces --dtype float16 for the Eco-Tech/Qwen3.6-35B-A3B-w8a8 检查点. On Atlas 800I A3/A2 the CANN A8W8 quantized-matmul 内核 ( aclnnGroupedMatmulWeightNz , aclnnQu
- [PR #21561](https://github.com/vllm-project/vllm-ascend/pull/21561) 已合并
  - 中文：[v0.32.0rc][Doc] Drop --dtype from Qwen3.6-35B-A3B A2/A3 w8a8 example
  - 说明：This is a backport of Doc PR 21559 to the v0.32.0rc branch. The releases/v0.32.0rc branch of the Qwen3.6-35B-A3B tutorial ("A2 Series / A3 Series" deployment tab) still ships --dtype float16 for the Eco-Tech/Qwen3.6-35B-A3B-w8a8 检查点.
- [PR #21560](https://github.com/vllm-project/vllm-ascend/pull/21560) 已合并
  - 中文：[v0.30.0][Doc] Drop --dtype from Qwen3.6-35B-A3B A2/A3 w8a8 example
  - 说明：This is a backport of Doc PR 21559 to the v0.30.0 branch. The releases/v0.30.0 branch of the Qwen3.6-35B-A3B tutorial ("A2 Series / A3 Series" deployment tab) still ships --dtype float16 for the Eco-Tech/Qwen3.6-35B-A3B-w8a8 检查点. On

#### 2026-11-10

- [Issue #21462](https://github.com/vllm-project/vllm-ascend/issues/21462) 进行中
  - 中文：[Bug] Qwen3.6-35B-A3B MoE W8A8（compressed-tensors）在 vllm-ascend v0.30.0rc2 输出乱码，v0.18 正常
  - 原文：[Bug]:Qwen3.6-35B-A3B MoE W8A8（compressed-tensors）在 vllm-ascend v0.30.0rc2 输出乱码，v0.18 正常
- [PR #20253](https://github.com/vllm-project/vllm-ascend/pull/20253) 已关闭
  - 中文：Recon struction
  - 说明：[] qwen3.6-mtp、MiniMax-M3 on A3 --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/
- [Issue #10401](https://github.com/vllm-project/vllm-ascend/issues/10401) 已关闭
  - 中文：[Bug] v0.20.2rc1 2*910B3 部署 Qwen3.6-27B 推理速度较慢，不到10 tokens/s
  - 原文：[Bug]: v0.20.2rc1  2*910B3  部署 Qwen3.6-27B 推理速度较慢，不到10 tokens/s

### Qwen3 MoE

#### 2026-12-03

- [PR #22304](https://github.com/vllm-project/vllm-ascend/pull/22304) 已合并
  - 中文：[Doc] 完成 Qwen3-30B-A3B Ascend 配方指南
  - 原文：[Doc] Complete Qwen3-30B-A3B Ascend recipe guidance
  - 说明：Complete the existing Qwen3-30B-A3B Ascend overlay with 检查点 selection, actual chat-inference verification, and reproducible 精度/performance guidance from the official tutorial. Distinguish the existing TP4 W8A8 validation from B

#### 2026-12-02

- [PR #24202](https://github.com/vllm-project/vllm-ascend/pull/24202) 已关闭
  - 中文：[BugFix][EPLB] Revert " Record MRv2 expert load group-wide on non-AllGather paths (#23178)"
  - 原文：Revert "[BugFix][EPLB] Record MRv2 expert load group-wide on non-AllGather paths (#23178)"
  - 说明：This reverts 23178 (commit eb730e74f9). Why revert On Atlas A3 P/D disaggregated Qwen3-235B ( 解码 = DP32/TP1/EP32, --启用-eplb , 已解析 EPLBConfig(policy='stair', window size=4000, step interval=4200, use async=True) ), the new EplbS

#### 2026-12-01

- [PR #24064](https://github.com/vllm-project/vllm-ascend/pull/24064) 已合并
  - 中文：[CI] 移除 retired model 每周 cases and YAML configs
  - 原文：[CI] Remove retired model weekly cases and YAML configs
  - 说明：移除 the 每周 测试用例 and their YAML files for the following retired models (matched by left-前缀 on the model field of each case YAML): - Qwen3-30B-A3B - Qwen3-32B - Qwen3.5-27B - Qwen3.5-122B-A10B - Kimi-K2.6 - Kimi-K2.7-Code - G
- [Issue #6671](https://github.com/vllm-project/vllm-ascend/issues/6671) 已关闭
  - 中文：[Bug] vllm-ascend 0.14.0rc1-a3镜像使用tp1,dp2方式运行qwen3-30b-a3b存在精度问题
  - 原文：[Bug]: vllm-ascend 0.14.0rc1-a3镜像使用tp1,dp2方式运行qwen3-30b-a3b存在精度问题

#### 2026-11-30

- [PR #23887](https://github.com/vllm-project/vllm-ascend/pull/23887) 进行中
  - 中文：[Doc] 新增 Ascend A3 Qwen3-235B-A22B PD overlay
  - 原文：[Doc] Add Ascend A3 Qwen3-235B-A22B PD overlay
  - 说明：Purpose 新增 Ascend Qwen3-235B-A22B PD overlay (W8A8 1P+2D) verified on Atlas 800 A3. Changes - recipes/overlays/Qwen/Qwen3-235B-A22B-Instruct-2507.yaml - vLLM main:

#### 2026-11-28

- [PR #23634](https://github.com/vllm-project/vllm-ascend/pull/23634) 已合并
  - 中文：[CI] TMG 已弃用机型的夜间个案
  - 原文：[CI] Sunset nightly cases for TMG-deprecated models
  - 说明：Sunsets the 夜间 registrations of cases built on TMG-deprecated models (the model team's review rules out these base models: Qwen3-30B-A3B, Qwen3-32B, Qwen3-235B-A22B, Qwen3.5-27B, Qwen3.5-122B-A10B, Kimi-K2.6, GLM-5.1). Follows up on 23
- [PR #22359](https://github.com/vllm-project/vllm-ascend/pull/22359) 已合并
  - 中文：[Doc][配方] 添加 Qwen3-Coder-30B-A3B-Instruct Ascend 配方
  - 原文：[Doc][Recipe] Add Qwen3-Coder-30B-A3B-Instruct Ascend recipe
  - 说明：Summary Adds a complete Ascend-only recipe for Qwen/Qwen3-Coder-30B-A3B-Instruct under recipes/models/Qwen/ . The recipe is based on the historical vLLM-Ascend tutorial and was re-validated on the current v0.30.0 stack. It contains three At
- [PR #23216](https://github.com/vllm-project/vllm-ascend/pull/23216) 已合并
  - 中文：[BugFix][Test] 按墙上时钟时间限制异步 EPLB 周期等待
  - 原文：[BugFix][Test] Bound the async EPLB cycle wait by wall-clock time
  - 说明：tests/e2e/pull request/four card/test qwen3 mrv2 eplb.py::test qwen3 moe w8a8 dp2 tp2 async eplb 精度 fails intermittently on A3 with AssertionError: No asynchronous EPLB cycle completed . The captured log then ends with Async EPLB rear

#### 2026-11-26

- [PR #23316](https://github.com/vllm-project/vllm-ascend/pull/23316) 已合并
  - 中文：[Performance][EPLB] 重新应用专家映射和加载记录优化
  - 原文：[Performance][EPLB] Reapply expert mapping and load recording optimizations
  - 说明：Reapplies 17579 on 7d06b8db . 23274 reverted the 优化 to investigate a Qwen3-235B A3 PD decoder startup failure during piecewise graph capture. This PR restores it so the same 夜间用例 can exercise the optimized 内核 again. T

#### 2026-11-25

- [PR #23274](https://github.com/vllm-project/vllm-ascend/pull/23274) 已合并
  - 中文：[CI][EPLB] Revert #17579 to diagnose Qwen3-235B PD decoder startup
  - 说明：Reverts 17579 on main 6e1ed5a7 to test whether the EPLB changes contribute to the Qwen3-235B A3 PD decoder startup failure. In the original run, decoder workers had EPLB 启用 and failed during piecewise graph capture. The device log repo

#### 2026-11-20

- [PR #22534](https://github.com/vllm-project/vllm-ascend/pull/22534) 进行中
  - 中文：[Doc][v0.32.0rc] 反向移植 #22090：修复损坏的 --random-input 标志
  - 原文：[Doc][v0.32.0rc] Backport #22090: fix broken --random-input flag
  - 说明：Backport 22090 to releases/v0.32.0rc . The v0.32.0rc Qwen3-30B-A3B tutorial still uses the invalid --random-input flag. vllm bench serve expects --random-input-len , so the documented command fails with an unrecognized-arguments error. This

#### 2026-11-18

- [PR #22285](https://github.com/vllm-project/vllm-ascend/pull/22285) 进行中
  - 中文：[Doc][Misc] 补充文档 batch-invariant ACLGraph 支持 for Qwen3-30B-A3B
  - 原文：[Doc][Misc] Document batch-invariant ACLGraph support for Qwen3-30B-A3B
  - 说明：Batch invariance does not require eager execution: FULL 解码 ONLY can be captured with VLLM BATCH INVARIANT=1 on Atlas A3 and 950DT Products. The docs never claimed the opposite — they simply never mentioned 图模式. Two small edits: 1

#### 2026-11-17

- [PR #22090](https://github.com/vllm-project/vllm-ascend/pull/22090) 已合并
  - 中文：[Doc] 修复 broken --random-input flag in Qwen3-30B-A3B tutorial
  - 原文：[Doc] Fix broken --random-input flag in Qwen3-30B-A3B tutorial
  - 说明：修复 the invalid --random-input flag in the Qwen3-30B-A3B benchmark command. vllm bench serve uses --random-input-len ; --random-input is not a valid argparse option, so the documented command fails with an unrecognized-arguments error. Chan

#### 2026-11-16

- [Issue #6050](https://github.com/vllm-project/vllm-ascend/issues/6050) 已关闭
  - 中文：[Bug] vllm-ascend-v0.13.0rc1运行https://modelscope.cn/models/vllm-ascend/Qwen3-235B-A22B-W8A8输出异常
  - 原文：[Bug]: vllm-ascend-v0.13.0rc1运行https://modelscope.cn/models/vllm-ascend/Qwen3-235B-A22B-W8A8输出异常
- [Issue #5785](https://github.com/vllm-project/vllm-ascend/issues/5785) 已关闭
  - 中文：[Usage]: 当前支持哪些模型的投机推理？Qwen3-235B-A22B支持吗？

#### 2026-11-13

- [PR #21833](https://github.com/vllm-project/vllm-ascend/pull/21833) 草稿
  - 中文：[Feature] 新增 dynamic token deferral, state restoration and rebatching for MoE 解码
  - 原文：[Feature] Add dynamic token deferral, state restoration and rebatching for MoE decoding
  - 说明：this PR introduces dynamic token deferral and rebatching for MoE 解码 on Ascend, initially targeting Qwen3-MoE on Ascend A3. During expert-parallel 解码, uneven token 路由 can create imbalanced expert workloads and increase step

### Qwen3-Next

#### 2026-12-02

- [PR #24343](https://github.com/vllm-project/vllm-ascend/pull/24343) 进行中
  - 中文：[Performance][Qwen3.5] 融合 inline RoPE 缓存 gather and unit offset in AscendQwen3NextAttention
  - 原文：[Performance][Qwen3.5] Fuse inline RoPE cache gather and unit offset in AscendQwen3NextAttention
  - 说明：[positions] In AscendQwen3NextAttention.forward ( vllm ascend/patch/worker/patch qwen3 5.py ), the multimodal RoPE path still materializes self.rotary emb.cos sin 缓存 , casts it to qkv.dtype , and allocates 1.0 + self.q norm.权重 / 1.0 +

#### 2026-11-30

- [PR #23944](https://github.com/vllm-project/vllm-ascend/pull/23944) 草稿
  - 中文：[Performance][SpecDecode] Use device-side FA3 for single-token Qwen MTP
  - 说明：启用 device-side FA3 tiling for full-注意力 layers in eligible Qwen3-Next and Qwen3.5-family deployments using single-token MTP on Ascend A2/A3. This covers the target verification and the native MTP draft. The MTP draft uses the targe

#### 2026-11-25

- [PR #21444](https://github.com/vllm-project/vllm-ascend/pull/21444) 已合并
  - 中文：[Performance][DFlash2] Use device-length FA3 for Qwen DFlash2 drafts
  - 说明：On Ascend A2/A3, the 注意力 selector can use FA3 for both the full-注意力 layers in a supported Qwen3-Next or Qwen3.5 hybrid target and the 注意力 layers in its DFlash2 draft. Both roles require the DFlash 投机 method and a

#### 2026-11-24

- [PR #23076](https://github.com/vllm-project/vllm-ascend/pull/23076) 进行中
  - 中文：[BugFix][310P] 修复 MoE gating 崩溃 for >64-expert MoE models (Qwen3-Next-80B-A3B)
  - 原文：[BugFix][310P] Fix MoE gating crash for >64-expert MoE models (Qwen3-Next-80B-A3B)
  - 说明：Problem On Ascend 310P, npu moe gating top k softmax crashes with an AICore MTE out-of-bounds error (error code 507903) when the number of experts exceeds ~466. Measured boundary (subprocess-isolated, k=10): - E=464: OK, E=468: 崩溃 - E=80
- [Issue #18611](https://github.com/vllm-project/vllm-ascend/issues/18611) 已关闭
  - 中文：[Bug]: qwen3-8-flash-next （ GDN 混合架构） ~ 1% 请求推理跑飞：推理无限循环打满max_tokens、空回 （ GPU sglang/vllm 均无此问题）
  - 原文：[Bug]: qwen3-8-flash-next（GDN 混合架构）~1% 请求推理跑飞：reasoning 无限循环打满 max_tokens、空回（GPU sglang/vllm 均无此问题）
  - 说明：环境 项 值 --- --- 硬件 Atlas 800I A3（hpu910a3）16 卡 拓扑 TP8 × DP2， --max-num-seqs 8 （每 DP 槽 8 并发） 模型 qwen3-8-flash-next（GDN 混合架构，内部模型） 镜像 qwen3.8-next-a3-openeuler （ 0day 镜像，run a 轮所用——首次发现跑飞的运行环境） vllm 0.26.1.dev18+g3310aa047 vllm-ascend 内部构建（未开

#### 2026-11-13

- [PR #21552](https://github.com/vllm-project/vllm-ascend/pull/21552) 已合并
  - 中文：[Doc][Recipe] 新增 Ascend overlay for Qwen3-Next-80B-A3B-Instruct
  - 原文：[Doc][Recipe] Add Ascend overlay for Qwen3-Next-80B-A3B-Instruct
  - 说明：Adds recipes/overlays/Qwen/Qwen3-Next-80B-A3B-Instruct.yaml for Qwen/Qwen3-Next-80B-A3B-Instruct . - ascend bf16 a3 : the BF16 检查点 with TP=4, --max-model-len 32768 , --gpu-显存-utilization 0.8 and FULL 解码 ONLY ACLGraph — the si

#### 2026-11-12

- [PR #19959](https://github.com/vllm-project/vllm-ascend/pull/19959) 已关闭
  - 中文：[BugFix][Platform] 修复 prefix_cache_retention_interval silently ignored on hybrid models
  - 原文：[BugFix][Platform] Fix prefix_cache_retention_interval silently ignored on hybrid models
  - 说明：Fixes 19241 --前缀-缓存-保留-interval is silently ignored when 服务 hybrid models (e.g. Qwen3-Next) on Ascend: invalid values do not raise and the feature never takes effect. Root cause: upstream vLLM promoted VLLM 前缀缓存 R

### Qwen3

#### 2026-12-01

- [PR #22484](https://github.com/vllm-project/vllm-ascend/pull/22484) 已合并
  - 中文：[Doc] 添加 Qwen3 Dense BF16 Ascend 配方
  - 原文：[Doc] Add Qwen3 Dense BF16 Ascend recipes
  - 说明：Adds single-node BF16 deployment configurations for Qwen3-0.6B, 1.7B, 4B and 8B on Ascend 910B and 910C to the source consumed by recipes.vllm.ai. The 0.6B model has a standalone Ascend recipe. The other models use Huawei-scoped overlays th
- [Issue #24077](https://github.com/vllm-project/vllm-ascend/issues/24077) 进行中
  - 中文：[Bug][Upstream] MTP aligned_indices Triton 内核 fails TritonToUnstructure MLIR compilation case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py
  - 原文：[Bug][Upstream]: MTP aligned_indices Triton kernel fails TritonToUnstructure MLIR compilation case failed: tests/v1/e2e/spec_decode/mtp/qwen3_5/test_rejected_placeholders.py
- [Issue #24071](https://github.com/vllm-project/vllm-ascend/issues/24071) 进行中
  - 中文：[Bug] vllm-omni:v0.33.0rc1-Qwen3-TTS模型拉起警告VLLM 主框架版本 `0.33.0` 与 VLLM-Omni 插件版本 `0.1.dev1...` 不匹配
  - 原文：[Bug]: vllm-omni:v0.33.0rc1-Qwen3-TTS模型拉起警告VLLM 主框架版本 `0.33.0` 与 VLLM-Omni 插件版本 `0.1.dev1...` 不匹配
- [PR #17091](https://github.com/vllm-project/vllm-ascend/pull/17091) 已关闭
  - 中文：[Test][Qwen3] Warm up QuaRot Eagle3 graph benchmark
  - 说明：This 更新 the Qwen3-32B-QuaRot Eagle3 single-node benchmark to run with graph execution 启用 by default and adds a short performance warmup before the measured benchmark. The warmup uses the same dataset, request 配置, batch
- [PR #23193](https://github.com/vllm-project/vllm-ascend/pull/23193) 已合并
  - 中文：[BugFix] 修复 DFlash2 grouped conv block_size for anchor-first query layout
  - 原文：[BugFix] Fix DFlash2 grouped conv block_size for anchor-first query layout
  - 说明：Previously, DFlash2Qwen3DecoderLayer. init hardcoded block size = 1 + num 投机 tokens for DFlashGroupedConv . When the active speculator uses an anchor-first query layout that packs K draft query tokens per request instead of 1 + K ,

#### 2026-11-30

- [PR #23894](https://github.com/vllm-project/vllm-ascend/pull/23894) 进行中
  - 中文：[Doc] 新增 Ascend Qwen3-Reranker recipe
  - 原文：[Doc] Add Ascend Qwen3-Reranker recipe
  - 说明：Purpose 新增 Ascend Qwen3-Reranker recipe verified on Atlas 800 A3. Changes - recipes/models/Qwen/Qwen3-Reranker.yaml Test - A3 single-NPU: /v1/models and /v1/rerank HTTP 200; Beijing ~0.99946 - vLLM main:
- [PR #23885](https://github.com/vllm-project/vllm-ascend/pull/23885) 进行中
  - 中文：[Doc] 修复 issues reported in the Qwen3-Dense guide review
  - 原文：[Doc] Fix issues reported in the Qwen3-Dense guide review
  - 说明：Fixes the documentation problems reported by the AI review of 23823. That PR only 新增 a test-only copy of this guide, so the same issues exist in the source 补充文档: - F002 : the High 吞吐 example passed 权重 prefetch 配置 in -
- [PR #23823](https://github.com/vllm-project/vllm-ascend/pull/23823) 进行中
  - 中文：[Doc] test: full-copy Qwen3-Dense guide for AI review coverage
  - 说明：仅测试，不合入。 新增 an unmodified copy of the Qwen3-Dense model deployment guide so the entire 补充文档 appears in the PR diff. This lets AI Review evaluate the full text with all dimensions instead of isolated edits. Test-only change; not for mer

#### 2026-11-29

- [PR #23718](https://github.com/vllm-project/vllm-ascend/pull/23718) 进行中
  - 中文：[BugFix][SpecDecode] Reuse vocab-parallel TopK in AscendLogitsProcessor for DFlash2
  - 说明：Refs 21719. DFlash2Qwen3ForCausalLM.compute candidates() previously duplicated candidate selection and distributed TopK gathering logic on Ascend, and only masked num org vocab padding — when sharing a larger target model LM head whose voca

#### 2026-11-28

- [PR #23634](https://github.com/vllm-project/vllm-ascend/pull/23634) 已合并
  - 中文：[CI] TMG 已弃用机型的夜间个案
  - 原文：[CI] Sunset nightly cases for TMG-deprecated models
  - 说明：Sunsets the 夜间 registrations of cases built on TMG-deprecated models (the model team's review rules out these base models: Qwen3-30B-A3B, Qwen3-32B, Qwen3-235B-A22B, Qwen3.5-27B, Qwen3.5-122B-A10B, Kimi-K2.6, GLM-5.1). Follows up on 23
- [PR #23216](https://github.com/vllm-project/vllm-ascend/pull/23216) 已合并
  - 中文：[BugFix][Test] 按墙上时钟时间限制异步 EPLB 周期等待
  - 原文：[BugFix][Test] Bound the async EPLB cycle wait by wall-clock time
  - 说明：tests/e2e/pull request/four card/test qwen3 mrv2 eplb.py::test qwen3 moe w8a8 dp2 tp2 async eplb 精度 fails intermittently on A3 with AssertionError: No asynchronous EPLB cycle completed . The captured log then ends with Async EPLB rear

#### 2026-11-27

- [Issue #23559](https://github.com/vllm-project/vllm-ascend/issues/23559) 进行中
  - 中文：[Bug]：基于vllm-ascend0.18.0的Qwen3-TTS无法使用--stage-configs-path参数
  - 原文：[Bug]: Qwen3-TTS基于vllm-ascend0.18.0无法使用--stage-configs-path参数
- [Issue #23499](https://github.com/vllm-project/vllm-ascend/issues/23499) 进行中
  - 中文：[Bug]：MTP（qwen3_5_mtp）多请求并发解码首步 EngineCore 崩溃——spec_decode proposer block table 形状不匹配（310P3，vllm-ascend v0.30.0）
  - 原文：[Bug]: MTP（qwen3_5_mtp）多请求并发解码首步 EngineCore 崩溃——spec_decode proposer block table 形状不匹配（310P3, vllm-ascend v0.30.0）
- [Issue #23498](https://github.com/vllm-project/vllm-ascend/issues/23498) 进行中
  - 中文：[Bug]：Qwen3.5-4B（qwen3_5 hybrid GDN+full 混合架构）开启 LoRA 后，prefill 性能下降约 5.6 倍，decode 性能下降约 1.9 倍（310P3/Atlas 300I Duo，vllm-ascend v0.30.0）
  - 原文：[Bug]: Qwen3.5-4B（qwen3_5 hybrid GDN+full 混合架构）开启 LoRA 后 prefill 劣化约 5.6 倍、decode 劣化约 1.9 倍（310P3 / Atlas 300I Duo，vllm-ascend v0.30.0）
- [Issue #23496](https://github.com/vllm-project/vllm-ascend/issues/23496) 进行中
  - 中文：[Bug]：Qwen3.5-4B（混合 GDN + 全混合架构 + 单层 MTP）开启投机解码（qwen3_5_mtp，K=3）后，decode TPS 无收益，并发下严重负收益（310P3 与 910B，vllm-ascend v0.30.0）
  - 原文：[Bug]: Qwen3.5-4B（hybrid GDN+full 混合架构 + 单层 MTP）开启投机解码（qwen3_5_mtp, K=3）后 decode TPS 无收益、并发下严重负收益（310P3 与 910B，vllm-ascend v0.30.0）
- [Issue #23490](https://github.com/vllm-project/vllm-ascend/issues/23490) 已关闭
  - 中文：[Bug]：Qwen3.5-4B（混合 GDN+全量，单层 MTP）支持推测性解码（qwen3_5_mtp，K=3），在 310P3 和 910B（vllm-ascend v0.30.0）上并发时没有解码 TPS 增益，甚至出现严重退化。
  - 原文：[Bug]: Qwen3.5-4B (hybrid GDN+full, single-layer MTP) enabling speculative decoding (qwen3_5_mtp, K=3) gives no decode TPS gain or even severe regression under concurrency on 310P3 and 910B (vllm-ascend v0.30.0)
- [Issue #23491](https://github.com/vllm-project/vllm-ascend/issues/23491) 已关闭
  - 中文：[Bug]：在 310P3（Atlas 300I Duo，vllm-ascend v0.30.0）上启用 LoRA 的 Qwen3.5-4B（qwen3_5 混合 GDN + 全量）会使预填充（约 5.6 倍）和解码（约 1.9 倍）吞吐量都下降。
  - 原文：[Bug]: Qwen3.5-4B (qwen3_5 hybrid GDN+full) enabling LoRA degrades both prefill (~5.6x) and decode (~1.9x) throughput on 310P3 (Atlas 300I Duo, vllm-ascend v0.30.0)

#### 2026-11-26

- [PR #23326](https://github.com/vllm-project/vllm-ascend/pull/23326) 进行中
  - 中文：fusion-maybe qknorm_rope
  - 说明：Move Q/K RMSNorm + RoPE fusion selection into the Qwen3 注意力 forward path for supported BF16 shapes. The helper calls the existing Ascend 融合 operator explicitly and falls back to the original operations for unsupported inputs. Qwen3

#### 2026-11-25

- [PR #23177](https://github.com/vllm-project/vllm-ascend/pull/23177) 进行中
  - 中文：[BugFix][Attention] 修复 Kimi GQA DSpark caches and 启用 device-length FlashAttn
  - 原文：[BugFix][Attention] Fix Kimi GQA DSpark caches and enable device-length FlashAttn
  - 说明：Kimi K3.1 targets paired with Qwen3 GQA DSpark drafts need independent sliding-window 缓存 ownership and rejection-corrected device lengths. Currently, a draft with the same DCP sharding can be merged into the target's full-history 缓存 g
- [PR #23150](https://github.com/vllm-project/vllm-ascend/pull/23150) 已合并
  - 中文：[Doc][BugFix] 修复 invalid --random-input argument in Qwen3-Dense benchmark command
  - 原文：[Doc][BugFix] Fix invalid --random-input argument in Qwen3-Dense benchmark command
  - 说明：This PR fixes an invalid --random-input argument in the vllm bench serve command within the Qwen3-Dense.md tutorial. The correct argument is --random-input-len (see the random dataset options in vLLM vllm/benchmarks/datasets/datasets.py ),

#### 2026-11-20

- [PR #22567](https://github.com/vllm-project/vllm-ascend/pull/22567) 进行中
  - 中文：[Feature] 迁移 the norm + quant compiler fusion in the Qwen3_5 dense model to explicit model calls.
  - 原文：[Feature] Migrate the norm + quant compiler fusion in the Qwen3_5 dense model to explicit model calls.
  - 说明：This is an implementation of an RFC Change the 融合 operator that previously could only be obtained via the torch.compile compile-time fusion pass ( 融合 norm quant ) to an explicit call to an NPU 融合 内核 in the model forward: The nor

#### 2026-11-19

- [PR #22520](https://github.com/vllm-project/vllm-ascend/pull/22520) 进行中
  - 中文：[Feature][Specdecode] 在昇腾上支持 XPress 投机性解码
  - 原文：[Feature][Specdecode] Support XPress speculative decoding on Ascend
  - 说明：Adds initial XPress 投机解码 支持 on Ascend for Qwen3XPressModel and DFlashQwen3XPressModel draft 检查点. - Reuses upstream XPress model 加载 and draft execution together with Ascend DFlash 注意力 and KV-缓存 hand
- [PR #21796](https://github.com/vllm-project/vllm-ascend/pull/21796) 已关闭
  - 中文：Qwen3p8/a2 megamoe pure 预填充
  - 原文：Qwen3p8/a2 megamoe pure prefill
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque

#### 2026-11-18

- [Issue #12582](https://github.com/vllm-project/vllm-ascend/issues/12582) 已关闭
  - 中文：[Doc]: 淬火行动20260722-石莹-Qwen3-32B-W4A4 部署与性能测试
  - 说明：📚 The doc issue Qwen3-32B-W4A4 昇腾 vLLM 部署与性能压测 本项目基于 vLLM-Ascend 实现 Qwen3-32B-W4A4 昇腾W4A4量化模型的推理部署与精细化性能基准测试，所有脚本均在淬火行动官方镜像环境调试通过，可复现性强。 环境信息（固定测试环境） - 镜像名称：淬火行动 vllm-ascend - 镜像版本：0.18.0rc1 - 操作系统：Ubuntu 22.04 - Python 版本：3.11 - 包管理工具：apt
- [Issue #12617](https://github.com/vllm-project/vllm-ascend/issues/12617) 已关闭
  - 中文：[Doc]: 淬火行动-方志强-Qwen3-32B-W4A4性能测试
  - 说明：📚 The doc issue 1.部署单一NPU在线服务 /workspace vllm serve 共享 assets/models/Qwen/Qwen3-32B-W4A4 --served-model-name "qwen3-32b-w4a4" --max-model-len 4096 --量化 ascend 淬火行动-方志强-Qwen3-32B-W4A4性能测试.docx Suggest a potential alternative/f
- [Issue #12576](https://github.com/vllm-project/vllm-ascend/issues/12576) 已关闭
  - 中文：[Doc] 淬火行动-qwen3-32b-王意群
  - 原文：[Doc]: 淬火行动-qwen3-32b-王意群
  - 说明：📚 The doc issue HidevLab-0722上午实践结果.docx Suggest a potential alternative/修复 No response
- [PR #22246](https://github.com/vllm-project/vllm-ascend/pull/22246) 进行中
  - 中文：[CI] 将每周 5 个 A3-800T 案例移至夜间 560T 矩阵
  - 原文：[CI] Move five A3-800T weekly cases to the nightly 560T matrix
  - 说明：Moves five A3-800T 每周 single-node cases to the 夜间 A3-560T matrix so they run with higher frequency on the 560T runner pool: - structured output qwen3 and test qwen3 grid exceed 65536 : already registered in 夜间 a3-560t.multi ca

#### 2026-11-17

- [PR #22080](https://github.com/vllm-project/vllm-ascend/pull/22080) 已合并
  - 中文：[Cherry-pick][releases/v0.30.0][Doc] 新增 anchor to Single-Node Online Deployment section in Qwen3-Dense tutorial (from #22078)
  - 原文：[Cherry-pick][releases/v0.30.0][Doc] Add anchor to Single-Node Online Deployment section in Qwen3-Dense tutorial (from #22078)
  - 说明：Cherry-pick of PR 22078 onto releases/v0.30.0 . Original PR: 22078 Original author: @herizhen --- This PR adds an anchor ID to the "5.1 Single-Node Online Deployment" section header in both the English markdown documentation and the Chinese
- [PR #22079](https://github.com/vllm-project/vllm-ascend/pull/22079) 已合并
  - 中文：[Cherry-pick][releases/v0.32.0rc][Doc] 新增 anchor to Single-Node Online Deployment section in Qwen3-Dense tutorial (from #22078)
  - 原文：[Cherry-pick][releases/v0.32.0rc][Doc] Add anchor to Single-Node Online Deployment section in Qwen3-Dense tutorial (from #22078)
  - 说明：Cherry-pick of PR 22078 onto releases/v0.32.0rc . Original PR: 22078 Original author: @herizhen --- This PR adds an anchor ID to the "5.1 Single-Node Online Deployment" section header in both the English markdown documentation and the Chine
- [PR #22078](https://github.com/vllm-project/vllm-ascend/pull/22078) 已合并
  - 中文：[Doc] 新增 anchor to Single-Node Online Deployment section in Qwen3-Dense tutorial
  - 原文：[Doc] Add anchor to Single-Node Online Deployment section in Qwen3-Dense tutorial
  - 说明：This PR adds an anchor ID to the "5.1 Single-Node Online Deployment" section header in both the English markdown documentation and the Chinese translation file for the Qwen3-Dense tutorial. No,

#### 2026-11-13

- [PR #20816](https://github.com/vllm-project/vllm-ascend/pull/20816) 已合并
  - 中文：[Doc][Recipe] 新增 Qwen3-Embedding-0.6B Ascend recipe
  - 原文：[Doc][Recipe] Add Qwen3-Embedding-0.6B Ascend recipe
  - 说明：Adds recipes/models/Qwen/Qwen3-Embedding-0.6B.yaml as an Ascend-only recipe for Qwen/Qwen3-Embedding-0.6B under the PR1160 source layout. The corresponding core recipe does not exist in vllm-project/vllm , so this is a whole Ascend-owned re
- [PR #20994](https://github.com/vllm-project/vllm-ascend/pull/20994) 已合并
  - 中文：[Doc][Recipe] 新增 historical Qwen3-Reranker Ascend deployment
  - 原文：[Doc][Recipe] Add historical Qwen3-Reranker Ascend deployment
  - 说明：新增 a historical Ascend-only recipes/models/Qwen/Qwen3-Reranker-0.6B.yaml , restricted to A3 / ascend 910c , BF16, TP=1 and max-model-len=1024. The official model revision and v0.23.0rc1-a3 image are pinned. Use the existing guide field for
- [PR #21785](https://github.com/vllm-project/vllm-ascend/pull/21785) 已合并
  - 中文：[Doc] 修复 broken --投机-配置 flag in Qwen3 MTP guidance
  - 原文：[Doc] Fix broken --speculative-config flag in Qwen3 MTP guidance
  - 说明：修复 the typo --投机 配置 - --投机-配置 in the MTP guidance bullet points. The underscore form is not recognized by argparse, so a user copying this into their vllm serve command fails with unrecognized arguments: --specula

#### 2026-11-12

- [PR #21726](https://github.com/vllm-project/vllm-ascend/pull/21726) 进行中
  - 中文：[Performance][Core][Kernel] 新增 opt-in Qwen3 customization with 运行时-adaptive AscendC operator
  - 原文：[Performance][Core][Kernel] Add opt-in Qwen3 customization with runtime-adaptive AscendC operator
  - 说明：This PR is a reference implementation of 20851 - Model-layer definition : vllm ascend/models/custom/qwen3 4b 14b 910b.py , defining AscendQwen3CustomForCausalLM (inheriting from Qwen3ForCausalLM ). - AscendC operators : csrc/custom/qwen3 4b
- [Issue #4395](https://github.com/vllm-project/vllm-ascend/issues/4395) 已关闭
  - 中文：[性能需求]: tpot不如mindIE，期待优化
  - 说明：Anything you want to discuss about vllm on ascend. 环境：vllm0110基于cann8.3rc1，910b4，qwen3模型的dense和moe 问题：相比mindIE，vllm的ttft快，tpot慢，期待优化 压测： 框架 环境 ttft 1000/tpot ------ ------ ------ ------------ vllm qwen3-235b-int8，单机8卡，2k输入，16并发 1.3s 14tok/s

#### 2026-11-11

- [PR #21580](https://github.com/vllm-project/vllm-ascend/pull/21580) 进行中
  - 中文：[Feature][Attention] 支持 quant_mode=5 pseudo-quant for MTP 解码 in C8 backend
  - 原文：[Feature][Attention] Support quant_mode=5 pseudo-quant for MTP decode in C8 backend
  - 说明：AscendC8AttentionBackendImpl (INT8 KV 缓存, e.g. ModelSlim C8-quantized Qwen3-style dense models) has no correct fast path for MTP / 投机解码: - The V2 model runner reports 投机解码 as ChunkedPrefill , and multi-tok
- [PR #18613](https://github.com/vllm-project/vllm-ascend/pull/18613) 已合并
  - 中文：[性能] [MRV2] Optimize_punties_kernel词汇网格以削减标量开销
  - 原文：[Performance][MRV2] Optimize _penalties_kernel vocab grid to cut scalar overhead
  - 说明：apply penalties launches penalties 内核 on a 2-D grid (num tokens, vocab grid size) , where the second axis was sized as: With Qwen3's vocabulary (151936) and BLOCK SIZE = 4096 there are 38 vocab blocks, and 65535 // num tokens = 38 for e
- [PR #21170](https://github.com/vllm-project/vllm-ascend/pull/21170) 已合并
  - 中文：[Doc][Misc] 改进 MiniMax, Qwen3 and Step-5 deployment tutorials
  - 原文：[Doc][Misc] Improve MiniMax, Qwen3 and Step-5 deployment tutorials
  - 说明：改进 five model deployment tutorials so users can prepare the environment, select the correct 权重 and service endpoints, and understand verification and evaluation results. - MiniMax-M3.1-Flash: explain Ascend-adapted 权重 sources

### Qwen3-Omni

#### 2026-12-01

- [Issue #24087](https://github.com/vllm-project/vllm-ascend/issues/24087) 进行中
  - 中文：[Bug] vllm bench 执行中已经指定model名称，依然会调用https://huggingface.co/qwen3-Omni/resolve/main/配置.json
  - 原文：[Bug]:  vllm bench 执行中已经指定model名称，依然会调用https://huggingface.co/qwen3-Omni/resolve/main/config.json
- [Issue #6972](https://github.com/vllm-project/vllm-ascend/issues/6972) 已关闭
  - 中文：[Bug][1,2,4,8,16,24,48] vllm 启动 qwen3-omni 模型，尝试命令行方式--compilation-配置 '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes": }' 或yaml 文件方式，FULL_DECODE_ONLY均未生效
  - 原文：[Bug]: vllm 启动 qwen3-omni 模型，尝试命令行方式--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY", "cudagraph_capture_sizes":[1,2,4,8,16,24,48]}'  或yaml 文件方式，FULL_DECODE_ONLY均未生效

#### 2026-11-28

- [PR #22358](https://github.com/vllm-project/vllm-ascend/pull/22358) 已合并
  - 中文：[Doc][配方] 添加 Qwen3-Omni-30B-A3B-Thinking Ascend 配方
  - 原文：[Doc][Recipe] Add Qwen3-Omni-30B-A3B-Thinking Ascend recipe
  - 说明：Summary Adds a complete Ascend-only recipe for Qwen/Qwen3-Omni-30B-A3B-Thinking under recipes/models/Qwen/ . The recipe is based on the historical vLLM-Ascend tutorial and was re-validated on the current v0.30.0 stack. It contains three Atl

#### 2026-11-26

- [Issue #23447](https://github.com/vllm-project/vllm-ascend/issues/23447) 进行中
  - 中文：[Bug][Performance][A3] Qwen3-Omni TP2 在 v0.34 上因长时间的 aclmdlRIExecuteAsync 调用而持续出现解码停顿
  - 原文：[Bug][Performance][A3] Qwen3-Omni TP2 sustained decode stalls with prolonged aclmdlRIExecuteAsync calls on v0.34
  - 说明：Observed problem Qwen/Qwen3-Omni-30B-A3B-Instruct develops intermittent slow Thinker 解码 steps under sustained no-async-chunk concurrency 16. A controlled run on an A3 host completed all 64 requests, with Thinker and Talker output length

### Qwen2.5

#### 2026-12-01

- [Issue #22415](https://github.com/vllm-project/vllm-ascend/issues/22415) 已关闭
  - 中文：Qwen2.5-Omni-7b的安装与部署
  - 说明：Proposal to 改进 performance 已完成Qwen2.5-Omni-7b的安装与部署 <img width="1626" height="1170" alt="image" src=" / Report of performance 回退 No response Misc discussion on performance No response
- [Issue #23811](https://github.com/vllm-project/vllm-ascend/issues/23811) 已关闭
  - 中文：[Doc]: 任务完成，Qwen2.5-Omni-7B模型测试结果如下：
  - 说明：📚 The doc issue <img width="1918" height="1039" alt="a758e731d027ede91833ae70a2068a54" src=" / <img width="1902" height="910" alt="83846d5f60936f5db8323dbca33d26de" src=" / <img width="1917" height="718" alt="b1a97e2bf90d32868e3be506e1a9f9

#### 2026-11-27

- [Issue #19424](https://github.com/vllm-project/vllm-ascend/issues/19424) 已关闭
  - 中文：[Doc]: 任务完成，Qwen2.5-Omni-7B模型测试报告如下：
  - 说明：📚 The doc issue <img width="1687" height="900" alt="Image" src=" / Suggest a potential alternative/修复 No response

#### 2026-11-25

- [PR #22935](https://github.com/vllm-project/vllm-ascend/pull/22935) 已合并
  - 中文：[Feature][8, 12, 12] 支持 mrope_section in 融合 MRoPE
  - 原文：[Feature] Support mrope_section [8, 12, 12] in fused MRoPE
  - 说明：[16, 24, 24][8, 12, 12] 3708 introduced the 融合 MRoPE operator but only whitelisted mrope section == (validated for Qwen2.5-VL at the time). MinerU2.5-Pro-2605-1.2B (Qwen2-VL) uses mrope section: , so it silently fell back to the decompo
- [Issue #23133](https://github.com/vllm-project/vllm-ascend/issues/23133) 进行中
  - 中文：Degenerate repetitive output on dense Qwen2.5-32B-Instruct at ~32K context with word-repetition-only filler (needle-in-haystack)
  - 说明：["word"] Summary On Ascend 950DT with vllm-ascend 0.32.0, a dense Qwen2.5-32B-Instruct serve produces degenerate parrot output ("word word word ...") on a needle-in-a-haystack prompt when the haystack filler is a single repeated word ( n fi

### Qwen3-VL

#### 2026-11-30

- [PR #23891](https://github.com/vllm-project/vllm-ascend/pull/23891) 已关闭
  - 中文：[Doc] 新增 Ascend Qwen3-VL-Embedding-2B recipe
  - 原文：[Doc] Add Ascend Qwen3-VL-Embedding-2B recipe
  - 说明：Purpose 新增 Ascend recipe content for this model on Atlas / Ascend. Changes - recipes/models/Qwen/Qwen3-VL-Embedding-2B.yaml - vLLM main:

#### 2026-11-29

- [PR #23730](https://github.com/vllm-project/vllm-ascend/pull/23730) 进行中
  - 中文：[Doc] 新增 Ascend Qwen3-VL-Dense recipes (8B/32B A3)
  - 原文：[Doc] Add Ascend Qwen3-VL-Dense recipes (8B/32B A3)
  - 说明：Summary - 新增 Ascend-owned recipes/models/Qwen/Qwen3-VL-Dense.yaml for dense Qwen3-VL Instruct (8B/32B) on Atlas A3 BF16. - Variants: 8B TP1 and 32B TP2. A5 / 950DT W8A8 variants are deferred (权重 unavailable). - Migrates content from t

#### 2026-11-28

- [PR #23681](https://github.com/vllm-project/vllm-ascend/pull/23681) 进行中
  - 中文：[Feature][EC Transfer] 新增 opt-in pHash/SSIM similarity 缓存 for ECMemcacheConnector
  - 原文：[Feature][EC Transfer] Add opt-in pHash/SSIM similarity cache for ECMemcacheConnector
  - 说明：Model: Qwen3-VL-8B - Dataset: Docvqa blur2.0 - Evaluation Result: Passed (Meets Standard) --- Detailed Test Results A3 Test Report: Datasets: Docvqa blur2.0 related versions: vLLM main: memcache hybrid 1.3.0 DRAM=200GB, HBM = 0GB Env thro

#### 2026-11-27

- [PR #23151](https://github.com/vllm-project/vllm-ascend/pull/23151) 已合并
  - 中文：[Doc][BugFix] 修复 Qwen3-VL-30B-A3B-Instruct 基准测试命令中的无效 --random-input 参数
  - 原文：[Doc][BugFix] Fix invalid --random-input argument in Qwen3-VL-30B-A3B-Instruct benchmark command
  - 说明：This PR fixes an invalid --random-input argument in the vllm bench serve command within the Qwen3-VL-30B-A3B-Instruct.md tutorial. The correct argument is --random-input-len (see the random dataset options in vLLM vllm/benchmarks/datasets/d

#### 2026-11-19

- [PR #22464](https://github.com/vllm-project/vllm-ascend/pull/22464) 进行中
  - 中文：[Doc] 修复 Qwen3-VL-8B 单 NPU 服务和 Qwen-VL-Dense 中的基准测试示例
  - 原文：[Doc] Fix Qwen3-VL-8B single-NPU serve and benchmark examples in Qwen-VL-Dense
  - 说明：Purpose 修复 the documentation issues found while validating Qwen3-VL-8B-Instruct on a single Atlas 800I A2 / Atlas 300I DUO deployment (community validation task 11751, report: 11751 (comment)). The affected 补充文档 is docs/source/tutorial

#### 2026-11-18

- [Issue #12567](https://github.com/vllm-project/vllm-ascend/issues/12567) 已关闭
  - 中文：[Doc] 北京淬火行动-邓皓-Qwen3-VL-8B-Instruct 昇腾 NPU 部署与性能测试报告
  - 原文：[Doc]: 北京淬火行动-邓皓-Qwen3-VL-8B-Instruct 昇腾 NPU 部署与性能测试报告
  - 说明：📚 The doc issue 北京淬火行动-邓皓-Qwen3-VL-8B-Instruct 昇腾 NPU 部署与性能测试报告.docx Suggest a potential alternative/修复 No response
- [Issue #12565](https://github.com/vllm-project/vllm-ascend/issues/12565) 已关闭
  - 中文：[Doc]
  - 原文：[Doc]:
  - 说明：📚 The doc issue 淬火行动--姜涛--vllm-ascend-Qwen3-VL-8B-Instruct.docx Suggest a potential alternative/修复 No response
- [Issue #12571](https://github.com/vllm-project/vllm-ascend/issues/12571) 已关闭
  - 中文：[Doc]: 淬火行动-杨飞-vllm性能测试部署流程
  - 说明：📚 The doc issue 1. 服务启动 在单 NPU 环境下，使用 vLLM 启动 Qwen3-VL-8B-Instruct 模型服务的命令如下： vllm serve /workspace/共享 assets/models/Qwen/Qwen3-VL-8B-Instruct \ --dtype bfloat16 \ --max-model-len 16384 \ --max-num-batched-tokens 16384 关键参数说明： 数据类型（dty
- [Issue #12552](https://github.com/vllm-project/vllm-ascend/issues/12552) 已关闭
  - 中文：[Doc] 于永超-北京淬火-Qwen3-VL-8B-Instruct 部署验证
  - 原文：[Doc]: 于永超-北京淬火-Qwen3-VL-8B-Instruct 部署验证
  - 说明：📚 The doc issue 于永超-北京淬火-Qwen3-VL-8B-Instruct 部署验证.docx Suggest a potential alternative/修复 No response
- [Issue #12562](https://github.com/vllm-project/vllm-ascend/issues/12562) 已关闭
  - 中文：[Doc] 淬火行动1-Task1-0722am
  - 原文：[Doc]: 淬火行动1-Task1-0722am
  - 说明：📚 The doc issue 1. 基本信息 - 测试模型 ： Qwen3-VL-8B-Instruct - 硬件环境 ：Atlas 800I A2 (1卡) - 镜像版本 ： vllm-ascend:v0.18.0 - 模型文件路径 ： /workspace/共享 assets/QuenchingAction/Infer/Model/models/Qwen3-VL-8B-Instruct 2. 部署与验证过程 启动服务命令： Bash 启动成功日志： Plain

#### 2026-11-13

- [PR #20817](https://github.com/vllm-project/vllm-ascend/pull/20817) 已合并
  - 中文：[Doc][Recipe] 新增 Qwen3-VL-Reranker-2B Ascend recipe
  - 原文：[Doc][Recipe] Add Qwen3-VL-Reranker-2B Ascend recipe
  - 说明：Adds recipes/models/Qwen/Qwen3-VL-Reranker-2B.yaml as an Ascend-only recipe for Qwen/Qwen3-VL-Reranker-2B under the PR1160 source layout. The corresponding core recipe does not exist in vllm-project/vllm , so this is a whole Ascend-owned re
- [PR #21553](https://github.com/vllm-project/vllm-ascend/pull/21553) 已合并
  - 中文：[Doc][Recipe] 新增 Ascend overlay for Qwen3-VL-235B-A22B-Instruct
  - 原文：[Doc][Recipe] Add Ascend overlay for Qwen3-VL-235B-A22B-Instruct
  - 说明：Adds recipes/overlays/Qwen/Qwen3-VL-235B-A22B-Instruct.yaml for Qwen/Qwen3-VL-235B-A22B-Instruct . - ascend w8a8 quarot a3 : ModelSlim W8A8-QuaRot 检查点 for one Atlas 800 A3 node, variant tp: 16 with --启用-expert-parallel (the whole
- [Issue #21768](https://github.com/vllm-project/vllm-ascend/issues/21768) 进行中
  - 中文：[Misc] 关于qwen3-VL-32B-Instryct-w8a8sc-310-vllm（TP2）场景部署的相关问题
  - 原文：[Misc]: 关于qwen3-VL-32B-Instryct-w8a8sc-310-vllm（TP2）场景部署的相关问题
  - 说明：Anything you want to discuss about vllm on ascend. 现有模型为 W8A8 TP2 分片（--tensor-parallel-size 2），需同时使用两张卡。机器为 2× Ascend 310P3。希望在 TP2 推理服务已占用两卡的前提下，再跑另一个也需要 NPU 的独立进程（显存占用约数 GB 级）。 请教： TP2 已占两卡时，另一进程能否与某一 TP worker 共卡？对挂载、ASCEND RT 可见 DE

### Qwen3-ASR

#### 2026-11-30

- [PR #23890](https://github.com/vllm-project/vllm-ascend/pull/23890) 已关闭
  - 中文：[Doc] 新增 Ascend Qwen3-ASR-1.7B recipe overlay
  - 原文：[Doc] Add Ascend Qwen3-ASR-1.7B recipe overlay
  - 说明：Purpose 新增 Ascend recipe content for this model on Atlas / Ascend. Changes - recipes/overlays/Qwen/Qwen3-ASR-1.7B.yaml - vLLM main:

#### 2026-11-18

- [PR #22348](https://github.com/vllm-project/vllm-ascend/pull/22348) 进行中
  - 中文：[Performance] Keep the Qwen3-ASR/Omni audio tower bookkeeping on the host
  - 说明：The Qwen3-Omni audio tower (used by Qwen3-ASR and Qwen3-Omni) does its chunk bookkeeping on the device and then reads it back several times per call: - feature lens after cnn.max().item() on a device tensor, - chunk lengths.tolist() and aft

#### 2026-11-17

- [PR #22217](https://github.com/vllm-project/vllm-ascend/pull/22217) 进行中
  - 中文：[Performance] Speed up Qwen3-ASR on Ascend: audio tower graph capture, sync-free prelude and M-RoPE index_select
  - 说明：Target branch: this PR is against releases/v0.23.0 , not main . The imported audio tower patch was written for vllm-ascend v0.23.0 and that is where it is needed; the branch was rebased onto releases/v0.23.0 for that reason. If maintainers

## GLM

### GLM-5

#### 2026-12-03

- [Issue #24485](https://github.com/vllm-project/vllm-ascend/issues/24485) 进行中
  - 中文：[Bug] GLM-5.3 W4A4C8 MTP startup failure on A5 (v0.34.0rc1)
  - 原文：[Bug]: GLM-5.3 W4A4C8 MTP startup failure on A5 (v0.34.0rc1)
  - 说明：GLM-5.3 W4A4C8 + MTP ( Eco-Tech/GLM-5.3-w4a4c8-mxfp4 ) still has startup problems when directly running on v0.34.0rc1 on Ascend A5. The supporting 夜间-A5 job fails during engine initialization and never reaches a healthy 服务 state.
- [Issue #24375](https://github.com/vllm-project/vllm-ascend/issues/24375) 进行中
  - 中文：[Bug] A5 GLM-5.3-W8A8C8-mxfp8 解码 侧首个真实请求触发 NPUGraph.replay 永久挂死（AICore 99% 空转内核死循环）
  - 原文：[Bug]: A5 GLM-5.3-W8A8C8-mxfp8 decode 侧首个真实请求触发 NPUGraph.replay 永久挂死（AICore 99% 空转内核死循环）
  - 说明：12-02 构建的 夜间-main-a5 镜像上，D 侧 engine 启动正常（graph capture 977s 完成、 4 engine /health 全 200），但 处理第一个真实请求时 EngineCore 永久挂死 ： 时间线（D0 节点日志）： P 侧等待 KV lease 过期后 force free 请求（ Force freed expired Mooncake request ... after KV lease expired ）。重启
- [PR #24374](https://github.com/vllm-project/vllm-ascend/pull/24374) 进行中
  - 中文：[Feature] 新增 optional Ascend DeepSelect TopK adapter for GLM-5-Next 索引器
  - 原文：[Feature] Add optional Ascend DeepSelect TopK adapter for GLM-5-Next indexer
  - 说明：Adds an optional native Ascend DeepSelect TopK adapter ( vllm ascend/ops/deep select.py ) and wires glm5 next lightning 索引器 triton to dispatch through it when the optional deep select package is installed and input constraints are met,

#### 2026-12-02

- [PR #24331](https://github.com/vllm-project/vllm-ascend/pull/24331) 草稿
  - 中文：[Feature] 新增 an opt-in GLM host TCP KV connector
  - 原文：[Feature] Add an opt-in GLM host TCP KV connector
  - 说明：Summary - Register an independent Glm53H2HConnector via kv connector module path . Both endpoints 切换 to this connector through kv transfer 配置 . - Reuse the Mooncake 调度器 and TP mapping. Keep mooncake connector.py byte-for-byte
- [Issue #24294](https://github.com/vllm-project/vllm-ascend/issues/24294) 进行中
  - 中文：[Doc] Feedback for `/zh-cn/v0.34.0rc/tutorials/models/GLM5.2.html`
  - 原文：[Doc]: Feedback for `/zh-cn/v0.34.0rc/tutorials/models/GLM5.2.html`
  - 说明：[multiproc executor.py:1223] 📚 The doc issue 采用社区v0.34默认配置，使用12月2日最新0.32镜像，A5单机混部GLM5.2，报错如下，相同配置在0.32镜像环境中可以正常拉起。 (Worker TP3 EP3 pid=3129388) ERROR 12-02 15:33:08 gm result = self.run 内核( args, kwargs) (Worker TP3 EP3 pid=3129388) ER
- [PR #24267](https://github.com/vllm-project/vllm-ascend/pull/24267) 进行中
  - 中文：[Model][BugFix] Glm5DSpark: load speculators training 检查点 directly (fc/hidden_norm name mapping)
  - 原文：[Model][BugFix] Glm5DSpark: load speculators training checkpoints directly (fc/hidden_norm name mapping)
  - 说明：What Glm5DSparkForCausalLM.load 权重 maps norm.权重 → final norm.权重 , but draft 检查点 saved by the speculators training repo (sunny-infra/speculators, glm52-mla-dspark ) use the backbone names fc.权重 (context projection) a
- [Issue #24266](https://github.com/vllm-project/vllm-ascend/issues/24266) 进行中
  - 中文：[Bug][Model] Glm5DSpark cannot load draft 检查点 saved by the speculators training repo (fc/hidden_norm key mismatch)
  - 原文：[Bug][Model] Glm5DSpark cannot load draft checkpoints saved by the speculators training repo (fc/hidden_norm key mismatch)
  - 说明：What happens Training a GLM-5.3 DSpark draft with the speculators training repo (sunny-infra/speculators, branch glm52-mla-dspark ) and 服务 it with: fails at draft 权重 加载. Glm5DSparkForCausalLM.load 权重 expects model.context

#### 2026-11-30

- [Issue #23928](https://github.com/vllm-project/vllm-ascend/issues/23928) 已关闭
  - 中文：[缺陷] A5-4 GLM-5.3-Flash PD 用例 KV 传输端点匹配失败
  - 原文：[缺陷]: A5-4 GLM-5.3-Flash PD 用例 KV 传输端点匹配失败
  - 说明：- 任务 ：PR E2E，GLM-5.3-Flash PD（ test glm53flash pcp2 dp2 ，P/D 同 pod 内 4 卡） - 执行过程 ：服务正常启动、模型加载完成，首次 prefill 请求 200，KV 传输阶段 decode 500 - 出现的问题 ：同型号（950DT）、同版本代码本地 14/14 请求全通过，社区 a5-4 runner 上稳定失败 错误信息
- [PR #23917](https://github.com/vllm-project/vllm-ascend/pull/23917) 进行中
  - 中文：[BugFix][KV Cache] Report an unreachable max-model-len at engine startup
  - 说明：On hybrid KV caches that reserve a length-independent block floor (DeepSeek-V4 groups capped at 2 x --max-num-batched-tokens , GLM5-Next, HiSparse, mamba/circular state groups), the upstream startup guard only compares the KV bytes a max-le
- [Issue #13983](https://github.com/vllm-project/vllm-ascend/issues/13983) 已关闭
  - 中文：[Bug]: 0.23.0 8月10日日构建版本 + glm-5.2 w4a8c8模型，开启enable_sparse_sfa_c8有精度问题（简单curl一条就乱码），注w8a8c8量化权重没问题（更新：9月2日，现网部署的w8c8a8权重发现了乱码的精度问题）
- [Issue #23783](https://github.com/vllm-project/vllm-ascend/issues/23783) 进行中
  - 中文：[Doc] 基于950DT部署GLM5.3-Flash，mc2特性无法开启
  - 原文：[Doc]: 基于950DT部署GLM5.3-Flash，mc2特性无法开启
  - 说明：📚 The doc issue 参照官方指导 双机PD分离部署，mc2=2在启动服务时会被强行重置为0，日志报megamoe不支持 Suggest a potential alternative/修复 <img width="1519" height="22" alt="image" src=" /

#### 2026-11-28

- [PR #23437](https://github.com/vllm-project/vllm-ascend/pull/23437) 已合并
  - 中文：[Test] 新增 HIF8 C8 KV 缓存 e2e for GLM-5.3-Flash
  - 原文：[Test] Add HIF8 C8 KV cache e2e for GLM-5.3-Flash
  - 说明：Related RFC: Adds the four-card e2e coverage for the HIF8 C8 KV 缓存 path merged in 22750 (feature) — that PR shipped UT coverage only, and the existing GLM-5.3-Flash functional smoke ( 17273) has a standing TODO: dummy 权重 cannot vali

#### 2026-11-27

- [Issue #23468](https://github.com/vllm-project/vllm-ascend/issues/23468) 进行中
  - 中文：[Bug]：v0.30.0 部署glm5.3-w8a8c8 四机Atlas 800I A3 PD分离部署报错 ValueDisableforconfig"tls"isinvalid.Expectedvalue:"Allranksareconsistent."
  - 原文：[Bug]: v0.30.0 部署glm5.3-w8a8c8 四机Atlas 800I A3 PD分离部署报 ValueDisableforconfig"tls"isinvalid.Expectedvalue:"Allranksareconsistent."

#### 2026-11-26

- [PR #23394](https://github.com/vllm-project/vllm-ascend/pull/23394) 进行中
  - 中文：[Bugfix] 在序列并行填充中避免使用 PythonMod，以修复 npugraph_ex NameError
  - 原文：[Bugfix] Avoid PythonMod in sequence parallel padding to fix npugraph_ex NameError
  - 说明：This PR is only a workaround/mitigation, not a root-cause 修复. The underlying bug still exists. Bug: Reproduction conditions: model based on GLM5Next + sp + mtp + piecewise + npugraph ex Root cause: a bug in the lower-level npugraph ex code

#### 2026-11-25

- [Issue #23237](https://github.com/vllm-project/vllm-ascend/issues/23237) 进行中
  - 中文：[Bug] GLM-5.3-Flash-w8a8基于vllm-ascend:0.32.0rc1版本1P1D部署启动成功，4K/1K性能测试，48并发OK，64并发崩溃
  - 原文：[Bug]: GLM-5.3-Flash-w8a8基于vllm-ascend:0.32.0rc1版本1P1D部署启动成功，4K/1K性能测试，48并发OK，64并发崩溃
- [PR #22750](https://github.com/vllm-project/vllm-ascend/pull/22750) 已合并
  - 中文：[Feature][Quantization] 支持 HiF8 C8 KV 缓存 for 稀疏-注意力 MLA
  - 原文：[Feature][Quantization] Support HiF8 C8 KV cache for sparse-attention MLA
  - 说明：related RFC: Adds HIF8 (HiFloat8) C8 KV 缓存 量化 for the NoPE 稀疏-注意力 MLA layers of GLM-5.3-Flash (glm5next) on Ascend 950 (A5), driven by ModelSlim QK HIF8 PER TENSOR layer recipes and 启用 via --kv-缓存-dtype hif8 .
- [PR #23231](https://github.com/vllm-project/vllm-ascend/pull/23231) 草稿
  - 中文：[内核] 在 Ascend A3 上进行全层 TileLang KDA 基准测试验证
  - 原文：[Kernel] Benchmark full-layer TileLang KDA verification on Ascend A3
  - 说明：Six-token BF16 ReplaySSM comparison The standalone GLM5Next KDA benchmark compares unfused Native and TileLang on two Ascend910 9362 modules, using one die per module. Both paths run the same synthetic BF16 inputs using seed 724311 plus the
- [PR #23072](https://github.com/vllm-project/vllm-ascend/pull/23072) 已关闭
  - 中文：[BugFix] Register GLM-5 预填充 KV 卸载 buffer reuse
  - 原文：[BugFix] Register GLM-5 prefill KV offload buffer reuse
  - 说明：GLM-5 models with model type=glm moe dsa are absent from the model-specific 预填充 卸载 reuse registry. Even when layerwise num 共享 buffers is configured, reuse planning returns None and retains the native full-layer KV allocation in

#### 2026-11-24

- [PR #23071](https://github.com/vllm-project/vllm-ascend/pull/23071) 进行中
  - 中文：[BugFix] Correct physical GLM-5 预填充 卸载 缓存 descriptors
  - 原文：[BugFix] Correct physical GLM-5 prefill offload cache descriptors
  - 说明：GLM-5 MLA uses AscendMLAAttentionSpec.num heads as query-head 元数据, while the generic LBNHC descriptor calculation treats it as physically stored KV heads. With 64 query heads and C8, block size 128 produces a 5,373,952-byte stride for
- [Issue #19929](https://github.com/vllm-project/vllm-ascend/issues/19929) 已关闭
  - 中文：[Bug] GLM-5.2 IndexShare reuses incorrect Top-K indices across PP stages with DSA-CP
  - 原文：[Bug]: GLM-5.2 IndexShare reuses incorrect Top-K indices across PP stages with DSA-CP
  - 说明：With GLM-5.2, pipeline parallelism (PP), and DSA-CP 启用, a 共享-索引器 layer can consume another tensor-parallel (TP) rank's Top-K indices when its 索引器-sharing dependency crosses a PP boundary. Expected: Each receiving TP rank re
- [PR #22172](https://github.com/vllm-project/vllm-ascend/pull/22172) 已合并
  - 中文：[Feature][SpecDecode] 启用 GLM-5.3-Flash DFlash2 graph in PD 服务
  - 原文：[Feature][SpecDecode] Enable GLM-5.3-Flash DFlash2 graph in PD serving
  - 说明：启用 GLM-5.3-Flash DFlash2 投机解码 to use FA3 and ACL Graph in both single-node PD-mixed and two-node PD-disaggregated 服务. This extends the basic DFlash2 支持 新增 by 21439. The change: - allows supported GLM DFlash2
- [Issue #23042](https://github.com/vllm-project/vllm-ascend/issues/23042) 进行中
  - 中文：[Bug] GLM-5.3 A5 MTP and DFlash2 acceptance below A3 at temperature 1.0
  - 原文：[Bug]: GLM-5.3 A5 MTP and DFlash2 acceptance below A3 at temperature 1.0
- [PR #20758](https://github.com/vllm-project/vllm-ascend/pull/20758) 已合并
  - 中文：[Refactor][V2] 将内核块处理移至 AttentionGroup
  - 原文：[Refactor][V2] Move kernel block handling into AttentionGroup
  - 说明：Following vLLM PR 57169, move 内核 block size selection and mapping into AttentionGroup in Ascend V2. 注意力 groups within the same KV 缓存 group can use different 内核 block sizes. - Keep 块表 and slot mappings at manager-b

#### 2026-11-23

- [Issue #22356](https://github.com/vllm-project/vllm-ascend/issues/22356) 已关闭
  - 中文：[Bug] GLM-5.3-Flash PCP embedding pads to static capacity during MRV2 input preparation
  - 原文：[Bug]: GLM-5.3-Flash PCP embedding pads to static capacity during MRV2 input preparation
- [Issue #22859](https://github.com/vllm-project/vllm-ascend/issues/22859) 进行中
  - 中文：[Bug] GLM-5.2 预填充 layerwise KV reuse is skipped, blocking 1M PD startup
  - 原文：[Bug]: GLM-5.2 Prefill layerwise KV reuse is skipped, blocking 1M PD startup

#### 2026-11-21

- [Issue #22697](https://github.com/vllm-project/vllm-ascend/issues/22697) 进行中
  - 中文：[Bug] dispatch_ffn_combine tiling failure (EZ1008) crashes 预填充 EngineCore on GLM-5.3 W8A8C8 A3 PCP16/DCP16 — all 16 ranks fail synchronously on a 64-request/16963-token batch
  - 原文：[Bug]: dispatch_ffn_combine tiling failure (EZ1008) crashes prefill EngineCore on GLM-5.3 W8A8C8 A3 PCP16/DCP16 — all 16 ranks fail synchronously on a 64-request/16963-token batch
  - 说明：实例稳定运行约 17 小时（8161 次 chat completion，locust 压测与 evalscope mmlu-pro 精度测试混合流量）后， 预填充 EngineCore 在单个调度步内整体崩溃 ：16 个 PCP/DCP worker rank（PID 383–398）在 同一时间戳 抛出 完全相同 的 aclnnDispatchFFNCombine tiling 失败，随后 APIServer 对 10 个在途请求返回 EngineDeadErro
- [PR #22691](https://github.com/vllm-project/vllm-ascend/pull/22691) 进行中
  - 中文：[Refactor][模型] 将 GLM5Next 最后阶段的目标嵌入与 MTP 共享
  - 原文：[Refactor][Model] Share GLM5Next last-stage target embedding with MTP
  - 说明：Glm5NextModel already provisions embed tokens on non-first PP stages when spec 解码 needs target embed(vllm 配置) holds, yet Glm5NextMTP.load 权重() still reloaded global model.embed tokens.权重 into the draft model as a fallback.

#### 2026-11-19

- [PR #22496](https://github.com/vllm-project/vllm-ascend/pull/22496) 进行中
  - 中文：[BugFix][EPLB] 通过 V2 传递 HIXL 拓扑选项并修复 A5 GLM test
  - 原文：[BugFix][EPLB] Pass HIXL topology options through V2 and fix the A5 GLM test
  - 说明：The single-node A5 GLM5 1 W4A4 A5.yaml test can fail during async EPLB startup with HIXL EPLB connect to rank 1 failed with status 103901 , as in this 夜间 job. On the reproduced Atlas 850 node, HIXL selected an unavailable CLOS link whi
- [PR #22370](https://github.com/vllm-project/vllm-ascend/pull/22370) 草稿
  - 中文：[Feature] 新增 拆分-projection 融合 KDA verification for GLM5Next on Ascend 950
  - 原文：[Feature] Add split-projection fused KDA verification for GLM5Next on Ascend 950
  - 说明：新增 a BF16 GLM5Next KDA verifier for uniform windows of 1–16 tokens per request on Ascend 950. WholeKDA launches three stages on the current stream. 1. An independent GEMM projects the hidden states into Q/K/V and gate inputs. 2. A 融合 Ti

#### 2026-11-18

- [PR #22211](https://github.com/vllm-project/vllm-ascend/pull/22211) 已合并
  - 中文：[Doc] 修复 typos and casing in GLM documentation
  - 原文：[Doc] Fix typos and casing in GLM documentation
  - 说明：This pull request cleans up the documentation for GLM-5.2, GLM-5.3-Flash, and GLM-5 models by correcting casing, fixing typos and standardizing link names. No, these are documentation-only upda

#### 2026-11-16

- [Issue #19349](https://github.com/vllm-project/vllm-ascend/issues/19349) 已关闭
  - 中文：[Bug] GLM5.3 FLASH 采集profilling时报错
  - 原文：[Bug]: GLM5.3 FLASH 采集profilling时报错
- [Issue #19386](https://github.com/vllm-project/vllm-ascend/issues/19386) 已关闭
  - 中文：[Bug]:基于A3单机+vllm 0.30.rc2镜像部署glm5.3-flash模型，在删除mtp参数后进行8并发性能测试，vllm服务崩溃
- [PR #22057](https://github.com/vllm-project/vllm-ascend/pull/22057) 已合并
  - 中文：[Community] 更新 KDA RecoverSSM file ownership
  - 原文：[Community] Update KDA RecoverSSM file ownership
  - 说明：List @drslark and @chenxi-hh on 16 KDA RecoverSSM file rules, including the GLM KDA and Kimi 元数据 rules 新增 in 22050. 1. vllm ascend/models/glm5next/recoverssm 配置.py and vllm ascend/models/glm5next/recoverssm 元数据.py for GLM c
- [PR #22050](https://github.com/vllm-project/vllm-ascend/pull/22050) 已合并
  - 中文：[Community] 新增 drslark as a GLM and Kimi RecoverSSM code owner
  - 原文：[Community] Add drslark as a GLM and Kimi RecoverSSM code owner
  - 说明：新增 @drslark to the file-level ownership rules for two RecoverSSM integration files. 1. vllm ascend/models/glm5next/kda.py for GLM KDA integration changes such as 22000. 2. vllm ascend/models/kimi k3/recoverssm 元数据.py for Kimi RecoverS

#### 2026-11-14

- [Issue #19553](https://github.com/vllm-project/vllm-ascend/issues/19553) 已关闭
  - 中文：[Bug] 客户四机A3 PD分离 VLLM0.30.rc2版本部署GLM5.3+memcache压测服务挂掉
  - 原文：[Bug]: 客户四机A3 PD分离 VLLM0.30.rc2版本部署GLM5.3+memcache压测服务挂掉
- [PR #21859](https://github.com/vllm-project/vllm-ascend/pull/21859) 进行中
  - 中文：[BugFix][Model] GLM-5.3-Flash: build the multimodal processor with the engine tokenizer
  - 说明：Glm5NextProcessingInfo builds the vendored Glm5NextProcessor from the model path only: and Glm5NextProcessor.from pretrained then loads a second tokenizer itself with AutoTokenizer.from pretrained(model path) and no kwargs. This ignores sev

#### 2026-11-13

- [PR #20789](https://github.com/vllm-project/vllm-ascend/pull/20789) 已合并
  - 中文：[Feature] 对齐 adaptive verification interface and 启用 online estimation for dsv4/glm53
  - 原文：[Feature] Align adaptive verification interface and enable online estimation for dsv4/glm53
  - 说明：对齐 the DSA and SFA backend capability declarations with upstream vLLM interfaces, and 启用 adaptive verification using the upstream online acceptance estimator. 新增 workarounds for two idle DP dummy-batch issues: - DFlash/DSpark metada
- [PR #17552](https://github.com/vllm-project/vllm-ascend/pull/17552) 已关闭
  - 中文：[BugFix][Model] Skip zero-width GLM5-Next 索引器 RoPE for NoPE
  - 原文：[BugFix][Model] Skip zero-width GLM5-Next indexer RoPE for NoPE
  - 说明：GLM-5.3-Flash NoPE 检查点 set qk rope head dim=0 . The 稀疏 索引器 currently constructs a zero-width rotary embedding anyway, and its 交错 缓存 reshape aborts model initialization. Construct the 索引器 RoPE only when the ro

#### 2026-11-12

- [PR #21439](https://github.com/vllm-project/vllm-ascend/pull/21439) 已合并
  - 中文：[Feature][SpecDecode] 支持 GLM-5.3-Flash DFlash2
  - 原文：[Feature][SpecDecode] Support GLM-5.3-Flash DFlash2
  - 说明：GLM-5.3-Flash could not start DFlash2 投机解码 because the target did not expose the 必填 Eagle3 auxiliary hidden-state interface. This PR adds the GLM-5.3-Flash target-side integration for DFlash2: - exposes target auxiliar

#### 2026-11-11

- [Issue #21598](https://github.com/vllm-project/vllm-ascend/issues/21598) 进行中
  - 中文：[Bug] MemCache layerwise allocates ~4× the KV payload for GLM-5.3-Flash with PP=1
  - 原文：[Bug]: MemCache layerwise allocates ~4× the KV payload for GLM-5.3-Flash with PP=1
  - 说明：Your current environment - Ascend A3, GLM-5.3-Flash-W8A8, BF16 KV ( --kv-缓存-dtype auto ) - vLLM 0.32.0, vLLM Ascend d96c01e5c2, using the unmodified base image - P/D disaggregation with TP8 on each side, PP=1, PCP=1, DCP=1, MTP with 3 dr
- [PR #21544](https://github.com/vllm-project/vllm-ascend/pull/21544) 草稿
  - 中文：perf(glm5next): replicate the input embedding to skip its mask and all-减少
  - 原文：perf(glm5next): replicate the input embedding to skip its mask and all-reduce
  - 说明：新增 a VLLM ASCEND GLM REPLICATED EMBED 切换 that keeps the GLM input embedding table unsharded. The input embedding currently always uses VocabParallelEmbedding, which shards the table over TP and so does three things on every lookup: - g
- [PR #21539](https://github.com/vllm-project/vllm-ascend/pull/21539) 草稿
  - 中文：perf(glm5next): 融合 KDA projections with AllGather and ReduceScatter
  - 原文：perf(glm5next): fuse KDA projections with AllGather and ReduceScatter
  - 说明：新增 opt-in 通信-compute fusion for the GLM-5.3-Flash KDA input and output projections during 序列-parallel 预填充. The current decoder gathers token shards before the merged KDA input projection, then 减少-scatters the outpu

#### 2026-11-10

- [Issue #21501](https://github.com/vllm-project/vllm-ascend/issues/21501) 进行中
  - 中文：[RFC] GLM-5.3-Flash target-side architecture for 投机解码 (draft-method-agnostic)
  - 原文：[RFC]: GLM-5.3-Flash target-side architecture for speculative decoding (draft-method-agnostic)
  - 说明：Motivation. GLM-5.3-Flash ( Glm5NextForCausalLM / Glm5NextForConditionalGeneration ; hybrid KDA + 稀疏-MLA + MoE + multi-head latent hyper-connections) currently cannot run 投机解码 on Model Runner V2. Two independent blockers
- [Issue #21486](https://github.com/vllm-project/vllm-ascend/issues/21486) 进行中
  - 中文：[0.32.0RC vLLM-Ascend][A3] Intermittent, low-probability D-node service 挂起 during GLM-5.3-Flash W8A8 stress testing
  - 原文：[0.32.0RC vLLM-Ascend][A3] Intermittent, low-probability D-node service hang during GLM-5.3-Flash W8A8 stress testing
  - 说明：Description During stress testing of GLM-5.3-Flash W8A8 on A3 with vLLM-Ascend 0.32.0RC, the D node in a 池化 PD-disaggregated service encountered a worker exception after running for approximately 30 hours and 41 minutes. The EngineCore
- [Issue #21485](https://github.com/vllm-project/vllm-ascend/issues/21485) 进行中
  - 中文：[0.32.0RC vLLM-Ascend][A5] GLM-5.3-Flash 池化 D-node 吞吐 回退 of up to 50% in multi-前缀 scenarios
  - 原文：[0.32.0RC vLLM-Ascend][A5] GLM-5.3-Flash pooling D-node throughput regression of up to 50% in multi-prefix scenarios
  - 说明：Description In vLLM-Ascend 0.32.0RC on A5, the D-node 吞吐 for GLM-5.3-Flash 池化 in multi-前缀 scenarios regresses significantly in certain cases compared with v0.30.0. The observed 吞吐 drop is up to approximately 50%. -
- [PR #21431](https://github.com/vllm-project/vllm-ascend/pull/21431) 已关闭
  - 中文：[Feature][SpecDecode] 支持 GLM-5.3-Flash DFlash2 on Ascend
  - 原文：[Feature][SpecDecode] Support GLM-5.3-Flash DFlash2 on Ascend
  - 说明：GLM-5.3-Flash ( Glm5NextForConditionalGeneration ) could not start 投机解码 with a DFlash2 draft. The v2 model runner enables use aux hidden state outputs for method="dflash" and then calls set eagle3 aux hidden state layers , w
- [PR #21435](https://github.com/vllm-project/vllm-ascend/pull/21435) 进行中
  - 中文：[Performance][Model] Skip unused GLM-5.3-Flash MTP 检查点 shards
  - 原文：[Performance][Model] Skip unused GLM-5.3-Flash MTP checkpoint shards
  - 说明：Glm5NextMTP.load 权重 already ignores the target decoder's tensors as it consumes the 检查点. When the target and drafter share a Safetensors 检查点, the loader still passes all shards to the drafter's tensor iterator. Implement

#### 2026-11-09

- [PR #20873](https://github.com/vllm-project/vllm-ascend/pull/20873) 已合并
  - 中文：[Performance] Prepare in-内核 Q/K L2 normalization 支持 for chunk KDA
  - 原文：[Performance] Prepare in-kernel Q/K L2 normalization support for chunk KDA
  - 说明：Prewire in-内核 Q/K L2 normalization 支持 for chunk KDA through the 共享 use qk l2norm in 内核 flag, which defaults to False . GLM explicitly passes use qk l2norm in 内核=False , so current chunk-KDA model callers retain external

### GLM-5.2

#### 2026-12-03

- [PR #24389](https://github.com/vllm-project/vllm-ascend/pull/24389) 已合并
  - 中文：[BugFix][MRV2] Implement unified 运行时 shapes for FlashAttention draft backends
  - 原文：[BugFix][MRV2] Implement unified runtime shapes for FlashAttention draft backends
  - 说明：Fixes the GLM-5.2-W4A4C8-DSpark-GQA-A5-V2 夜间 回退 introduced by 22440 by natively adapting the FlashAttention draft backends used with GLM ( glm moe dsa ) 投机解码 to the unified MRV2 KV 缓存 运行时 view interface (
- [PR #24385](https://github.com/vllm-project/vllm-ascend/pull/24385) 已关闭
  - 中文：[BugFix][MRV2] Revert GLM SFA unified KV 缓存 allocation (#22440)
  - 原文：[BugFix][MRV2] Revert GLM SFA unified KV cache allocation (#22440)
  - 说明：Revert 22440 (commit 34ee28956e5ca95647487408a5eaa2715c212e08 ). In the GLM-5.2 W4A4C8 DSpark GQA A5 夜间, MRV2 failed during startup while constructing unified KV 缓存 运行时 views. The admission check accepted AscendFlashAttentionBac
- [PR #24390](https://github.com/vllm-project/vllm-ascend/pull/24390) 进行中
  - 中文：[Revert][Refactor][MRV2] Revert " Reuse descriptor allocation for GLM SFA 缓存 views (#22440)"
  - 原文：[Revert] Revert "[Refactor][MRV2] Reuse descriptor allocation for GLM SFA cache views (#22440)"
  - 说明：Reverts 22440 ( 34ee28956e5ca95647487408a5eaa2715c212e08 ) per release policy to 恢复 main 夜间 stability after the A5 smoke 回退 on GLM-5.2-W4A4C8-DSpark-GQA-A5-V2 : Conflict resolution against main ( 23156 Main2Main 1125): - P

#### 2026-12-02

- [PR #24251](https://github.com/vllm-project/vllm-ascend/pull/24251) 已合并
  - 中文：[CI] Retire non-C8 GLM 权重 from 夜间
  - 原文：[CI] Retire non-C8 GLM weights from nightly
  - 说明：Retire the three scheduled GLM-5.2 夜间用例 using non-C8 检查点: - multi-node-GLM-5.2-w8a8-A3 (W8A8) - glm-5.2-w4a8-dspark-v2 (W4A8) - glm-5.2-w4a8-mtp-v2 (W4A8) The 夜间 matrix retains the five C8 GLM cases and both active GLM
- [Issue #24294](https://github.com/vllm-project/vllm-ascend/issues/24294) 进行中
  - 中文：[Doc] Feedback for `/zh-cn/v0.34.0rc/tutorials/models/GLM5.2.html`
  - 原文：[Doc]: Feedback for `/zh-cn/v0.34.0rc/tutorials/models/GLM5.2.html`
  - 说明：[multiproc executor.py:1223] 📚 The doc issue 采用社区v0.34默认配置，使用12月2日最新0.32镜像，A5单机混部GLM5.2，报错如下，相同配置在0.32镜像环境中可以正常拉起。 (Worker TP3 EP3 pid=3129388) ERROR 12-02 15:33:08 gm result = self.run 内核( args, kwargs) (Worker TP3 EP3 pid=3129388) ER
- [PR #24230](https://github.com/vllm-project/vllm-ascend/pull/24230) 进行中
  - 中文：[Doc][Recipe] 新增 Ascend 950DT W8A8 MXFP8 PD 支持 to GLM-5.2 overlay
  - 原文：[Doc][Recipe] Add Ascend 950DT W8A8 MXFP8 PD support to GLM-5.2 overlay
  - 说明：更新 the existing zai-org/GLM-5.2 overlay with an Ascend 950DT (Atlas A5) W8A8 MXFP8 预填充/解码 disaggregated deployment lane. The overlay currently carries only the ascend 910b (W8A8C8) path, so the recipes command builder has no se

#### 2026-12-01

- [PR #22589](https://github.com/vllm-project/vllm-ascend/pull/22589) 已合并
  - 中文：[Doc][方案] 为 GLM-5.2 添加 Ascend 910B W8A8C8 PD 叠加
  - 原文：[Doc][Recipe] Add Ascend 910B W8A8C8 PD overlay for GLM-5.2
  - 说明：Adds a new vllm-ascend overlay for zai-org/GLM-5.2 that carries an Ascend 910B (Atlas 800I A2) W8A8C8 预填充/解码 disaggregated deployment. Previously there was no GLM-5.2 overlay in this repository, so the recipes command builder had no
- [PR #17027](https://github.com/vllm-project/vllm-ascend/pull/17027) 已关闭
  - 中文：[Performance][CI] 新增 GLM 5.2 static and dynamic ITL benchmarks
  - 原文：[Performance][CI] Add GLM 5.2 static and dynamic ITL benchmarks
  - 说明：Adds paired 每周-A3 single-node GLM 5.2 W4A8 MTP performance cases for comparing 解码 with static 内核 启用 and disabled. Both cases use the same TP8/DP2 startup 配置 and benchmark workload so their ITL/TPOT results can b

#### 2026-11-30

- [PR #23908](https://github.com/vllm-project/vllm-ascend/pull/23908) 进行中
  - 中文：[Feature][KV Transfer] PCP-sharded H2D 恢复 with LI/SFA 重叠
  - 原文：[Feature][KV Transfer] PCP-sharded H2D restore with LI/SFA overlap
  - 说明：Model: GLM-5.2 W4A8C8. Deployment: one 预填充 instance with 8 Ascend A5 NPUs, PCP8/TP1/DCP1/PP1/DP1, layerwise 卸载, 启用 融合 mc2=2 , and SFA/LI C8. Workload: 1,000,000 input tokens, 1 output token, 8 requests, concurrency 2, 99% sh
- [PR #23853](https://github.com/vllm-project/vllm-ascend/pull/23853) 进行中
  - 中文：[CI][Nightly] 更新 GLM-5.2 DSpark A5 GSM8K acceptance baseline
  - 原文：[CI][Nightly] Update GLM-5.2 DSpark A5 GSM8K acceptance baseline
  - 说明：更新 the existing single-node A5 夜间 配置 for GLM-5.2-W4A4C8-DSpark-GQA-A5-V2 with the five-position 投机 acceptance baselines measured by the colleague: - Keep the model as the ModelScope repository id Eco-Tech/GLM-5.
- [Issue #13983](https://github.com/vllm-project/vllm-ascend/issues/13983) 已关闭
  - 中文：[Bug]: 0.23.0 8月10日日构建版本 + glm-5.2 w4a8c8模型，开启enable_sparse_sfa_c8有精度问题（简单curl一条就乱码），注w8a8c8量化权重没问题（更新：9月2日，现网部署的w8c8a8权重发现了乱码的精度问题）

#### 2026-11-28

- [PR #23714](https://github.com/vllm-project/vllm-ascend/pull/23714) 进行中
  - 中文：test：添加可重现的 GLM-5.2 DCP 准确性验证
  - 原文：test: add reproducible GLM-5.2 DCP accuracy validation
  - 说明：背景 GLM-5.2 的公开 检查点 使用 GlmMoeDsaForCausalLM 、稀疏 MLA 和 replicated 索引器，不是 Issue 中标注的普通 GQA。PCP1 场景下，当前实现支持 DCP1 或 DCP=TP。本 PR 增加真实 检查点 的功能探针和 GSM8K 精度验证工具。 改动内容 - 增加 tests/e2e/models/glm52 dcp probe.py ： - 覆盖短输入及精确 4K/16K
- [Issue #23285](https://github.com/vllm-project/vllm-ascend/issues/23285) 已关闭
  - 中文：[Bug][DCP] GLM-5.2 稀疏 MLA DCP 通过了功能矩阵，但未通过严格的贪婪标记相等性
  - 原文：[Bug][DCP] GLM-5.2 sparse-MLA DCP passes functional matrix but fails strict greedy token equality

#### 2026-11-26

- [PR #23374](https://github.com/vllm-project/vllm-ascend/pull/23374) 进行中
  - 中文：[Refactor][MRV2] 对 GLM 5.2/5.3 使用统一的 KV 缓存分配和运行时视图
  - 原文：[Refactor][MRV2] Use unified KV cache allocation and runtime views for GLM 5.2/5.3
  - 说明：Part of RFC: 21053 (follow-up to 21083). This PR extends the unified MRV2 KV 缓存 allocation and backend-owned 运行时 view interface ( unified allocate KV 缓存 / create KV 缓存 运行时 views ) to the GLM-5.2 / GLM-5.3 ( glm moe dsa , no
- [PR #23337](https://github.com/vllm-project/vllm-ascend/pull/23337) 草稿
  - 中文：[Feature] 为 GLM-5.2 和 GLM-5.3 添加运行时 SFA 缓存布局
  - 原文：[Feature] Add runtime SFA cache layouts for GLM-5.2 and GLM-5.3
  - 说明：Extend the 运行时 KV 缓存 interface from 21083 to the GLM-5.2 and GLM-5.3 SFA backends in Model Runner V2. Both the 注意力 owner and the 索引器 describe their physical components through get 运行时 shapes . The contiguous layout stor
- [PR #23288](https://github.com/vllm-project/vllm-ascend/pull/23288) 已关闭
  - 中文：[Test][DCP] 添加可重现的 GLM-5.2 检查点验证探针
  - 原文：[Test][DCP] Add reproducible GLM-5.2 checkpoint validation probe

#### 2026-11-24

- [Issue #19929](https://github.com/vllm-project/vllm-ascend/issues/19929) 已关闭
  - 中文：[Bug] GLM-5.2 IndexShare reuses incorrect Top-K indices across PP stages with DSA-CP
  - 原文：[Bug]: GLM-5.2 IndexShare reuses incorrect Top-K indices across PP stages with DSA-CP
  - 说明：With GLM-5.2, pipeline parallelism (PP), and DSA-CP 启用, a 共享-索引器 layer can consume another tensor-parallel (TP) rank's Top-K indices when its 索引器-sharing dependency crosses a PP boundary. Expected: Each receiving TP rank re

#### 2026-11-23

- [Issue #22859](https://github.com/vllm-project/vllm-ascend/issues/22859) 进行中
  - 中文：[Bug] GLM-5.2 预填充 layerwise KV reuse is skipped, blocking 1M PD startup
  - 原文：[Bug]: GLM-5.2 Prefill layerwise KV reuse is skipped, blocking 1M PD startup

#### 2026-11-18

- [PR #22211](https://github.com/vllm-project/vllm-ascend/pull/22211) 已合并
  - 中文：[Doc] 修复 typos and casing in GLM documentation
  - 原文：[Doc] Fix typos and casing in GLM documentation
  - 说明：This pull request cleans up the documentation for GLM-5.2, GLM-5.3-Flash, and GLM-5 models by correcting casing, fixing typos and standardizing link names. No, these are documentation-only upda

#### 2026-11-17

- [Issue #22193](https://github.com/vllm-project/vllm-ascend/issues/22193) 已关闭
  - 中文：[Feature] 新增 a synchronization hook for 索引器 缓存 加载 before 稀疏 top-k execution
  - 原文：[Feature]: Add a synchronization hook for indexer cache loading before sparse top-k execution
  - 说明：Motivation: We encountered 精度 degradation on long-context evaluation datasets when 服务 GLM-5.2 with vLLM 0.27.1 on two H100 nodes using UCM layerwise external KV 缓存 加载. Our investigation indicated that the 索引器 could co

#### 2026-11-16

- [PR #18535](https://github.com/vllm-project/vllm-ascend/pull/18535) 已关闭
  - 中文：[文档] [杂项]刷新支持矩阵、功能指南和模型权重条目
  - 原文：[Doc][Misc] Refresh support matrix, feature guides and model weight entries
  - 说明：Refresh the Ascend documentation for recently verified capabilities: - 支持 matrix/supported models.md : 更新 the max-model-len of GLM-5.2 from 200k to 1M . - 支持 matrix/supported features.md : 新增 a DSpark row (Experimental, verif
- [PR #14644](https://github.com/vllm-project/vllm-ascend/pull/14644) 已关闭
  - 中文：[Bugfix] 修复 glm5.2 mtp aclgraph
  - 原文：[Bugfix] fix glm5.2 mtp aclgraph
  - 说明：vLLM version: v0.27.1 - vLLM main:
- [PR #15564](https://github.com/vllm-project/vllm-ascend/pull/15564) 已关闭
  - 中文：[Feature] Revert " GLM5.2 rotation v2 Dspark 支持"
  - 原文：Revert "[Feature] GLM5.2 rotation v2 Dspark support"
  - 说明：Reverts vllm-project/vllm-ascend 15210 - vLLM main:

#### 2026-11-13

- [PR #12397](https://github.com/vllm-project/vllm-ascend/pull/12397) 已关闭
  - 中文：[Doc][Misc] 更新 GLM5.2 配置
  - 原文：[Doc][Misc] update GLM5.2 config
  - 说明：vLLM version: v0.23.0 - vLLM main:

#### 2026-11-12

- [Issue #19646](https://github.com/vllm-project/vllm-ascend/issues/19646) 已关闭
  - 中文：夜间 Daily test failure on 2026-10-23 16:00 - please check
  - 原文：Nightly Daily test failure on 2026-10-23 16:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 16:00 on 2026-10-23. Failed on: a3-4 card-(part 1-5), MiniMax-M3-BF16-A3, glm-5.2-w4a8-dspark Failed 测试用例: - test k3 mla pd tp2 — RuntimeError: Timeout: these nodes did not b

#### 2026-11-10

- [PR #16679](https://github.com/vllm-project/vllm-ascend/pull/16679) 已关闭
  - 中文：[CI][nightly] 新增 GLM-5.2 DSpark adaptive verification coverage
  - 原文：[CI][nightly] Add GLM-5.2 DSpark adaptive verification coverage
  - 说明：新增 夜间 coverage for GLM-5.2 W4A8 DSpark adaptive verification on Model Runner V2. The existing 夜间用例 covers 修复 verification. This PR adds coverage for the adaptive verification path before removing the corresponding PR CI tes

#### 2026-11-09

- [PR #21174](https://github.com/vllm-project/vllm-ascend/pull/21174) 已合并
  - 中文：[Doc] 更新 GLM-5.3 to MRV2 and ordinary PD 预填充 PCP
  - 原文：[Doc] Update GLM-5.3 to MRV2 and ordinary PD Prefill PCP
  - 说明：切换 the GLM-5.2/GLM-5.3 guide to MRV2 and 迁移 only ordinary PD 预填充 parallelism following the 夜间 GLM-5.3 A3 PP+PCP recipe. - Keep explicit MRV2 in all 32 服务 scripts and 移除 obsolete 启用 dsa cp guidance. - Ordinary

### GLM-5.1

#### 2026-11-30

- [PR #23797](https://github.com/vllm-project/vllm-ascend/pull/23797) 进行中
  - 中文：[wip][Performance][Attention] 优化 strided LayerNorm for SFA 索引器 keys on A3
  - 原文：[wip][Performance][Attention] Optimize strided LayerNorm for SFA indexer keys on A3
  - 说明：The SFA 索引器 takes its key from the first 128 channels of a joint projection. On GLM-5.1, adjacent key rows start 160 elements apart. Each Triton program reads a pair of key rows at the original stride, applies LayerNorm in FP32, and wri

#### 2026-11-28

- [PR #23256](https://github.com/vllm-project/vllm-ascend/pull/23256) 已合并
  - 中文：[CI] 迁移 GLM5.1 A5 feature coverage to GLM5.3
  - 原文：[CI] Migrate GLM5.1 A5 feature coverage to GLM5.3
  - 说明：Retiring GLM5.1 would otherwise lose the A5 PCP + asynchronous EPLB + 缓存 配置. Move that coverage into the existing GLM5.3 W4A4C8 A5 夜间用例: - Change TP8 to TP2 / PCP4, retaining DP1 / EP and the same eight-device allocati

#### 2026-11-27

- [PR #23520](https://github.com/vllm-project/vllm-ascend/pull/23520) 已合并
  - 中文：[CI] 从夜间矩阵中移除所有 GLM-5.1 个案
  - 原文：[CI] Remove all GLM-5.1 cases from the nightly matrix
  - 说明：Removes all GLM-5.1 cases from the 夜间 matrix (A2, A3 and A3-560T pools): - multi-node-GLM-5.1-w8a8-A2 (a2 multi node) — commit e259fc406 - multi-node-GLM-5.1-W8A8C8-MTP-A3 198k function (a3 double node) - multi-node-GLM-5.1-W8A8C8-A3 1

#### 2026-11-20

- [PR #22608](https://github.com/vllm-project/vllm-ascend/pull/22608) 进行中
  - 中文：[Docs] 纠正 GLM 教程审核不一致之处
  - 原文：[Docs] Correct GLM tutorial review inconsistencies
  - 说明：Correct GLM tutorial inconsistencies reported in the documentation review: A2 MTP counts and PP4 startup wording, GLM-5.1 local/global DP descriptions and response identifiers, and the Flash A3 local model path. Clarify the function-calling

#### 2026-11-19

- [PR #21772](https://github.com/vllm-project/vllm-ascend/pull/21772) 已合并
  - 中文：[BugFix][MRv2] 使用主动 CPU 预取保留 NZ 专家权重
  - 原文：[BugFix][MRv2] Preserve NZ expert weights with eager CPU prefetch
  - 说明：Before this 修复, GLM-5.1 W8A8C8 could fail at startup with EZ1001 on A3 when MRv2 ran in eager 模式 with explicit CPU 权重 prefetch. 量化 post-processing produced FRACTAL NZ expert 权重. The upstream offloader bound those param

#### 2026-11-18

- [PR #22281](https://github.com/vllm-project/vllm-ascend/pull/22281) 进行中
  - 中文：[Docs] 纠正 GLM 教程审核不一致之处
  - 原文：[Docs] Correct GLM tutorial review inconsistencies
  - 说明：Correct documentation review findings: A2 MTP counts and PP4 startup instructions, GLM-5.1 global/local DP descriptions and response identifiers, Flash A3 local model-path notation, 索引器-option spelling and DRAM terminology, and clarific
- [PR #22277](https://github.com/vllm-project/vllm-ascend/pull/22277) 进行中
  - 中文：[CI] 移除 GLM-5.1 A5 夜间 and 每周 tests
  - 原文：[CI] Remove GLM-5.1 A5 nightly and weekly tests
  - 说明：GLM-5.1 no longer needs ongoing CI coverage. 移除 its W4A4 夜间 and 每周 tests on A5: - Delete GLM5 1 W4A4 A5.yaml and GLM5 1 W4A4 A5 每周.yaml under tests/SIT/cases/models/configs/GLM/ . - 移除 the corresponding GLM5 1 W4A4 A5 e

#### 2026-11-13

- [PR #21811](https://github.com/vllm-project/vllm-ascend/pull/21811) 已合并
  - 中文：[Doc] 修复 Max Num Seqs values in GLM-5.1 tutorial table
  - 原文：[Doc] Fix Max Num Seqs values in GLM-5.1 tutorial table
  - 说明：Table 9.1.1 in docs/source/tutorials/models/GLM5.md introduces itself with "The TP/DP columns show the values per node as configured in the Deployment scripts", but the two 950DT Products PD — Server-P Node rows (PD 135K High 吞吐 and

#### 2026-11-10

- [PR #21376](https://github.com/vllm-project/vllm-ascend/pull/21376) 已合并
  - 中文：[Doc][BugFix] 对齐 GLM-5.1 PD KV topology with PCP16
  - 原文：[Doc][BugFix] Align GLM-5.1 PD KV topology with PCP16
  - 说明：The GLM-5.1 A3 PD 服务 commands and topology use 预填充 PP2/TP1/PCP16, but the four KV 配置 blocks still declare TP16 without PCP. 对齐 all four declarations to TP1/PCP16 while retaining DP1, PP2 and the 41/37 layer partition.
- [PR #21377](https://github.com/vllm-project/vllm-ascend/pull/21377) 已合并
  - 中文：[v0.32.0rc][Doc][BugFix] 对齐 GLM-5.1 PD KV topology with PCP16
  - 原文：[v0.32.0rc][Doc][BugFix] Align GLM-5.1 PD KV topology with PCP16
  - 说明：The GLM-5.1 A3 PD 服务 commands and topology use 预填充 PP2/TP1/PCP16, but the four KV 配置 blocks still declare TP16 without PCP. 对齐 all four declarations to TP1/PCP16 while retaining DP1, PP2 and the 41/37 layer partition.

#### 2026-11-09

- [PR #21343](https://github.com/vllm-project/vllm-ascend/pull/21343) 已关闭
  - 中文：[Test] Reproduce GLM-5.1 权重 卸载 startup failure
  - 原文：[Test] Reproduce GLM-5.1 weight offload startup failure
  - 说明：Adds a reproduction note to the existing GLM-5.1-w8a8c8-MTP-卸载-test-perf case. The branch starts at 3725f6b36 for a single-case 每周-A3 reproduction of the MRv2 expert 权重 卸载 startup failure. The original job failed during me

### GLM-4.7

#### 2026-11-19

- [PR #22424](https://github.com/vllm-project/vllm-ascend/pull/22424) 进行中
  - 中文：[BugFix][注意] 对于不支持的……，请回退到标准的 MLA 预处理。
  - 原文：[BugFix][Attention] Fall back to standard MLA preprocess for unsuppor…
  - 说明：Fixes 22423 What does this PR do? This PR resolves a 运行时 崩溃 when 服务 MLA models with non-DeepSeek query LoRA ranks (such as GLM-4.7-Flash , which uses q lora rank = 768 ) in standalone mode on Ascend NPUs. Root Cause The CANN fus
- [Issue #22423](https://github.com/vllm-project/vllm-ascend/issues/22423) 进行中
  - 中文：[Bug]：在独立模式下提供GLM-4.7-Flash时，MlaPrologV3因EZ0024（参数Hcq值不正确，值为768）而失败
  - 原文：[Bug]: MlaPrologV3 fails with EZ0024 (Parameter Hcq incorrect value 768) when serving GLM-4.7-Flash in standalone mode

### GLM-4

#### 2026-11-19

- [Issue #22423](https://github.com/vllm-project/vllm-ascend/issues/22423) 进行中
  - 中文：[Bug]：在独立模式下提供GLM-4.7-Flash时，MlaPrologV3因EZ0024（参数Hcq值不正确，值为768）而失败
  - 原文：[Bug]: MlaPrologV3 fails with EZ0024 (Parameter Hcq incorrect value 768) when serving GLM-4.7-Flash in standalone mode

#### 2026-11-18

- [Issue #2258](https://github.com/vllm-project/vllm-ascend/issues/2258) 已关闭
  - 中文：[Bug] ZhipuAI/GLM-4-32B-0414 failed to start in enage and graph model
  - 原文：[Bug]: ZhipuAI/GLM-4-32B-0414 failed to start in enage and graph model

#### 2026-11-09

- [Issue #17874](https://github.com/vllm-project/vllm-ascend/issues/17874) 已关闭
  - 中文：[错误] ： GLM-4.6V视觉编码器在910C上没有有效的TP并行度—并发图像请求通过编码器串行化
  - 原文：[Bug]: GLM-4.6V vision encoder has no effective TP parallelism on 910C — concurrent image requests serialize through the encoder

## Kimi

### Kimi K3

#### 2026-12-03

- [PR #23511](https://github.com/vllm-project/vllm-ascend/pull/23511) 已关闭
  - 中文：[Doc] 在 Kimi K3.1 Pro 指南中说明预填充和解码实例数
  - 原文：[Doc] Clarify Prefill and Decode instance counts in the Kimi K3.1 Pro guide
  - 说明：The previous 4P4D shorthand could be read as four 预填充 instances and four 解码 instances. The basic, 1M, and pooled Kimi K3.1 Pro examples on Atlas 800I A3 and 950DT Products use one 预填充 instance across P0–P3 and one 解码 instanc
- [PR #23583](https://github.com/vllm-project/vllm-ascend/pull/23583) 已合并
  - 中文：[Doc][Misc] 准备 v0.34.0rc1 版本
  - 原文：[Doc][Misc] Prepare v0.34.0rc1 release
  - 说明：Prepare v0.34.0rc1 release information on main , aligned with upstream vLLM v0.34.0. 新增 release notes for DeepSeek-V4.1-Flash and Kimi-K3.1-Pro , covering features, performance, dependencies, model deprecations, 配置 changes, docu
- [PR #24341](https://github.com/vllm-project/vllm-ascend/pull/24341) 已合并
  - 中文：[Doc] 更新 the Kimi K3.1 Pro deployment guide
  - 原文：[Doc] Update the Kimi K3.1 Pro deployment guide
  - 说明：更新 the Kimi K3.1 Pro A3 Ubuntu and openEuler examples to 夜间-releases-v0.34.0-a3 and 夜间-releases-v0.34.0-a3-openeuler . - Refresh the A3 non-pooled and pooled 预填充 and 解码 templates from the A3 reference configurations.
- [PR #24466](https://github.com/vllm-project/vllm-ascend/pull/24466) 已合并
  - 中文：[Doc] 更新 the Kimi K3.1 Pro deployment guide
  - 原文：[Doc] Update the Kimi K3.1 Pro deployment guide
  - 说明：Backport the English Kimi K3 and Kimi K3.1 Pro documentation from 24341 to releases/v0.34.0 . The source snapshot is 3ce4a53d0ee5ddc2f63a7259978ecaad6f5ab596 . The changes apply cleanly to release base 5e7e865d9 . The backport includes the
- [PR #24505](https://github.com/vllm-project/vllm-ascend/pull/24505) 已合并
  - 中文：[Doc] Link Kimi K3.1 Pro and DeepSeek V4.1 Flash tutorials to vLLM Recipes
  - 说明：新增 a link to each model's vLLM Recipes page in the opening note of the Kimi K3.1 Pro and DeepSeek V4.1 Flash deployment tutorials. The first numbered item directs readers to deployment configurations and scripts. The second keeps the exist
- [PR #24401](https://github.com/vllm-project/vllm-ascend/pull/24401) 已合并
  - 中文：[Doc][Recipe] Use ModelScope hub for Kimi-K3 950DT
  - 说明：Set hub: modelscope on Kimi-K3's Ascend 950DT MXFP variant and 移除 its redundant manual VLLM USE MODELSCOPE override. The 检查点 already uses ModelScope, but the renderer previously treated the variant as Hugging Face: the selected c
- [PR #23164](https://github.com/vllm-project/vllm-ascend/pull/23164) 已合并
  - 中文：[Doc][Recipe] 新增 Kimi-K3.1-Pro A3/A5 PD and EP64 presets
  - 原文：[Doc][Recipe] Add Kimi-K3.1-Pro A3/A5 PD and EP64 presets
  - 说明：新增 three Kimi-K3.1-Pro deployment presets to Recipes for 分离式预填充 and 解码 on Atlas 800I A3 (910C) and Ascend 950DT (A5). All three configure a maximum context of 1,048,576 tokens, including input and output. Hardware and pr
- [PR #22444](https://github.com/vllm-project/vllm-ascend/pull/22444) 已合并
  - 中文：[Doc] Refresh Kimi and Qwen 上下文并行 支持 tables
  - 原文：[Doc] Refresh Kimi and Qwen context parallel support tables
  - 说明：The CP tables omit Kimi-K3 PCP/DCP, Kimi-K3.1-Pro DCP and Qwen3.8-Flash-Next PCP. The model matrix also incorrectly marks Kimi-K3 PCP as unimplemented. - 新增 explicit KDA + MLA (Kimi-K3) PCP and A3 and 950PR/950DT DCP rows, alongside KDA +
- [PR #24470](https://github.com/vllm-project/vllm-ascend/pull/24470) 进行中
  - 中文：[Performance][Kimi] Port K3.1 A5 解码 operators and HiSparse integration to main
  - 原文：[Performance][Kimi] Port K3.1 A5 decode operators and HiSparse integration to main
  - 说明：Port the Kimi K3.1 A5 解码 integration to main at 34253261a4 . Reuse the upstream fine-grained TP, KDA verify records, Kimi 解码 operator, and DSpark C8 implementations already on main . Bring over the remaining A5 内核 and integrati
- [PR #24387](https://github.com/vllm-project/vllm-ascend/pull/24387) 已关闭
  - 中文：[Doc][releases/v0.34.0] 更新 Kimi K3.1 Pro deployment configurations
  - 原文：[Doc][releases/v0.34.0] Update Kimi K3.1 Pro deployment configurations
  - 说明：Synchronize the complete English Kimi K3.1 Pro tutorial with main PR 24341 on releases/v0.34.0 . - Refresh the Kimi K3.1 Pro A3 and 950DT Products deployment examples for vLLM v0.34.0 and vLLM-Ascend releases/v0.34.0 , using the matching Ub
- [PR #24364](https://github.com/vllm-project/vllm-ascend/pull/24364) 已关闭
  - 中文：[Doc] 更新 Kimi K3.1 Pro deployment configurations for v0.34.0
  - 原文：[Doc] Update Kimi K3.1 Pro deployment configurations for v0.34.0
  - 说明：Superseded by 24341, which now includes these A5 changes together with the 更新 A3 templates and the EP64 预填充/解码 example. The synchronized v0.34.0 backport remains in 24387. 更新 the Kimi K3.1 Pro deployment guide on main . The
- [PR #24378](https://github.com/vllm-project/vllm-ascend/pull/24378) 进行中
  - 中文：[BugFix][Model] 启用 FULL_AND_PIECEWISE / PIECEWISE ACLGraph for Kimi K3
  - 原文：[BugFix][Model] Enable FULL_AND_PIECEWISE / PIECEWISE ACLGraph for Kimi K3
  - 说明：["output"] vllm ascend/ops/kimi kda.py : - Register vllm::kimi kda forward with output (decorated with @eager break during capture , mutates args= , fake impl ) and vllm::kimi kda forward (returning variant with symbolic SymInt fake impl c

#### 2026-12-02

- [Issue #24289](https://github.com/vllm-project/vllm-ascend/issues/24289) 进行中
  - 中文：[Bug] v0.30.0 中 Kimi K3 开启 DSpark 生成结构化 JSON 时偶发 HTTP 500
  - 原文：[Bug]: v0.30.0 中 Kimi K3 开启 DSpark 生成结构化 JSON 时偶发 HTTP 500
  - 说明：问题现象 在 vLLM-Ascend 0.30 系列的 Ascend A3 环境中，Kimi K3 开启 DSpark 投机解码，使用 kimi k3 推理解析器和 XGrammar，要求输出空 JSON 对象 {}。部分请求在结束思考、开始生成 JSON 时返回 HTTP 500。日志中的 token 163587 对应 < open。 在原始提示词后追加现场已生成的 33 个 token，固定 seed，通过 /v1/completions 串行重放 100 次。修复
- [PR #24186](https://github.com/vllm-project/vllm-ascend/pull/24186) 草稿
  - 中文：[Performance][HiSparse] Reuse Kimi KDA 解码 元数据 across KV 缓存 groups
  - 原文：[Performance][HiSparse] Reuse Kimi KDA decode metadata across KV cache groups
  - 说明：Depends on 23038. Review the single incremental commit. With HiSparse, Kimi K3.1 can have 69 KDA 缓存 groups. When preparing a full-graph 解码 step, the CPU rebuilds the same request 元数据 for groups with the same layout. This change
- [PR #24174](https://github.com/vllm-project/vllm-ascend/pull/24174) 进行中
  - 中文：[BugFix][KV Pool] Gate MemCache layerwise FULL graphs
  - 说明：Refs 23463, 23873, and 24149. 23463 启用 MemCache layerwise transfer outside the captured model graph. The change exposed two correctness failures in Kimi-K3.1 PCP/DCP + SSM + pooled-缓存 deployments: TP1/PCP=DCP ranks could address the

#### 2026-12-01

- [PR #24100](https://github.com/vllm-project/vllm-ascend/pull/24100) 草稿
  - 中文：[BugFix][Attention] Preserve MXFP8 SFA graph inputs during 权重 reload
  - 原文：[BugFix][Attention] Preserve MXFP8 SFA graph inputs during weight reload
  - 说明：Fixes a 解码 回退 when directly reloading Kimi-K3.1 MXFP8 权重 with an existing ACL graph. The SFA PROLOG V3 preprocessing step rebuilt three projection 权重 and three scale tensors and rebound their attributes. A captured gra
- [PR #23774](https://github.com/vllm-project/vllm-ascend/pull/23774) 已合并
  - 中文：[BugFix][Attention] Preserve FP8 索引器 writes in large 共享 缓存 views
  - 原文：[BugFix][Attention] Preserve FP8 indexer writes in large shared cache views
  - 说明：Work around incorrect FP8 索引器 缓存 writes in supported page-strided layouts by reusing the existing explicit-stride K/scale store. 量化, PCP input gathering and unsupported-layout fallback 路由 remain unchanged. 新增 a TODO a
- [Issue #23984](https://github.com/vllm-project/vllm-ascend/issues/23984) 进行中
  - 中文：[Bug]：在A3上使用0.32.0rc1镜像运行kimi-k3 PD分离报错Transdata op, groups should be greater than 1
  - 原文：[Bug]: A3上使用0.32.0rc1镜像跑kimi-k3 PD分离报错Transdata op, groups should be greater than 1

#### 2026-11-30

- [PR #23883](https://github.com/vllm-project/vllm-ascend/pull/23883) 进行中
  - 中文：[BugFix][Attention] Defer INT8 NZ conversion for Kimi-K3 NoPE MLAPO
  - 说明：On A3 with Kimi-K3 INT8 NoPE 注意力 and MLAPO 启用, the MLA loader splits a combined Q/KV projection. The 权重 ownership check introduced in 20689 covers the Prolog V3 writer but misses this NoPE path. The 量化 loader can th
- [PR #23835](https://github.com/vllm-project/vllm-ascend/pull/23835) 进行中
  - 中文：[Doc] Recommend seven 投机 tokens with probabilistic draft sam…
  - 原文：[Doc] Recommend seven speculative tokens with probabilistic draft sam…
  - 说明：…pling for Kimi K3.1 Pro on A3 更新 the A3 DSpark templates in sections 5.1/5.3 (and the zh CN translation) from num 投机 tokens=3 with greedy draft sampling to num 投机 tokens=7 with probabilistic draft sampling. Measured o
- [PR #23732](https://github.com/vllm-project/vllm-ascend/pull/23732) 已关闭
  - 中文：[BugFix] Allocate Kimi RecoverSSM records with the PCP-local head count
  - 说明：Kimi K3.1 partitions KDA heads across tensor and 预填充 上下文并行 ranks. With TP1 and PCP16, each rank owns 6 of 96 heads, but the parent constructor allocates RecoverSSM records for all 96. Binding the commit context then fails its
- [PR #22855](https://github.com/vllm-project/vllm-ascend/pull/22855) 已合并
  - 中文：[BugFix] 推测后保存分层 DSpark 草稿 KV
  - 原文：[BugFix] Save layerwise DSpark draft KV after speculation
  - 说明：Kimi K3.1 with DSpark can miss an external 前缀 when layerwise 池化 places draft KV in a 缓存 group with target KV. The draft KV is written after the target forward, so ordinary per-layer callbacks can leave the group unpublished. Reg
- [PR #22516](https://github.com/vllm-project/vllm-ascend/pull/22516) 已合并
  - 中文：[Performance] 在A5状态提交中重用KDA验证记录
  - 原文：[Performance] Reuse KDA verify records in A5 state commit
  - 说明：A5 KDA commit reuses two BF16 verify records. On Kimi K3.1 (W4A8), one paired 服务 comparison showed 0.79% higher steady-state output 吞吐. The BF16 build scored 186/198 on GPQA Diamond. On A5, all 91 KDA 夜间 tests passed with

#### 2026-11-29

- [PR #23721](https://github.com/vllm-project/vllm-ascend/pull/23721) 进行中
  - 中文：[BugFix] Shard Kimi RecoverSSM 记录缓冲区跨 PCP 头
  - 原文：[BugFix] Shard Kimi RecoverSSM record buffers across PCP heads
  - 说明：Kimi K3.1 with RecoverSSM and 预填充 context parallelism can fail when the commit context validates its record buffers against the recurrent state. For example, TP1/PCP16 with 96 total heads leaves the parent-allocated records at 96 heads

#### 2026-11-28

- [PR #23691](https://github.com/vllm-project/vllm-ascend/pull/23691) 进行中
  - 中文：[BugFix][模型] KimiK3 attn_res 路径中的零初始化 block_residual，用于修复分块预填充 NaN
  - 原文：[BugFix][Model] Zero-init block_residual in KimiK3 attn_res path to fix chunked-prefill NaN
  - 说明：服务 Kimi-K3 ( KimiLinearForCausalLM ) on Ascend with chunked 预填充 produces NaN in intermediate hidden states for any request whose 预填充 spans multiple chunks. The failure is deterministic per request and consistent across DP ranks
- [Issue #23685](https://github.com/vllm-project/vllm-ascend/issues/23685) 进行中
  - 中文：[Bug] KimiK3 / KimiLinear — NaN in hidden states when chunked 预填充 spans multiple chunks: uninitialized block_residual in the attn_res path
  - 原文：[Bug]: KimiK3 / KimiLinear — NaN in hidden states when chunked prefill spans multiple chunks: uninitialized block_residual in the attn_res path
- [PR #23662](https://github.com/vllm-project/vllm-ascend/pull/23662) 进行中
  - 中文：[CI] Register A5 Kimi K3.1 Pro 1P1D GSM8K 夜间用例
  - 原文：[CI] Register A5 Kimi K3.1 Pro 1P1D GSM8K nightly case
  - 说明：新增 a 夜间 GSM8K 精度 check for Kimi K3.1 Pro W4A8 E256 with an FP8 注意力 索引器 on A5. The SIT case runs 预填充 on node 0 and 解码 on node 1, using eight NPUs per node, TP8 and MooncakeConnectorV2 for KV transfer. - Both ser
- [PR #23618](https://github.com/vllm-project/vllm-ascend/pull/23618) 草稿
  - 中文：[Feature][KV池]kimi k3适配Layerwise复用sharedbuffer
  - 原文：[Feature][KV pool]kimi k3 adapt Layerwise reuse sharedbuffer
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [Issue #23615](https://github.com/vllm-project/vllm-ascend/issues/23615) 进行中
  - 中文：[Bug]：在A3上使用0.32.0rc1镜像运行kimi-k3 PD分离报错Transdata op, groups should be greater than 1
  - 原文：[Bug]: A3上使用0.32.0rc1镜像跑kimi-k3 PD分离报错Transdata op, groups should be greater than 1
- [PR #22570](https://github.com/vllm-project/vllm-ascend/pull/22570) 已合并
  - 中文：[Feature] 删除 Kimi RecoverSSM 的 KV 连接器允许列表
  - 原文：[Feature] Remove KV connector allowlist for Kimi RecoverSSM
  - 说明：The Kimi RecoverSSM validator used an allowlist of KV connector names, which blocked pooled P/D configurations that use MultiConnector . 移除 the connector-name check and leave connector 配置 to the connector implementation. Reco
- [PR #22904](https://github.com/vllm-project/vllm-ascend/pull/22904) 已合并
  - 中文：[Test] 添加 Kimi-K3 A3 双节点 PD 前 100 条准确率覆盖
  - 原文：[Test] Add Kimi-K3 A3 two-node PD First100 accuracy coverage
  - 说明：新增 夜间 精度 coverage for the 256-expert Kimi-K3 W4A8 model on two A3 nodes with 分离式预填充/解码. Run the first 100 GSM8K prompts at concurrency 60 for five serial rounds on the same service. - 新增 and register Kimi-K3-

#### 2026-11-27

- [PR #23573](https://github.com/vllm-project/vllm-ascend/pull/23573) 进行中
  - 中文：[Doc] Clarify 1P1D instance counts for Kimi K3.1 Pro on 950DT
  - 说明：Clarify how the Kimi K3.1 Pro basic and 1M examples count 预填充 and 解码 instances on 950DT Products. The eight-node example is 1P1D. P0–P3 form one PP4 预填充 instance, and D0–D3 form one DP4 解码 instance. Each 解码 node runs one
- [PR #21675](https://github.com/vllm-project/vllm-ascend/pull/21675) 已合并
  - 中文：[Feature] 支持 Kimi-K3.1 DFlash2 草稿模型的 MLA 注意力模式
  - 原文：[Feature] support MLA attention mode for Kimi-K3.1 DFlash2 draft models
  - 说明：检查点 such as RadixArk/Kimi-K3.1-Dflash2-Preview declare dflash 配置.注意力 mode="mla" and store DeepSeek-style MLA draft 权重 ( q a proj / kv a proj with mqa / kv a layernorm / kv b proj / q b proj / o proj ), which the GQA-o
- [PR #22346](https://github.com/vllm-project/vllm-ascend/pull/22346) 已合并
  - 中文：[Performance] 从Kimi解码运算符中移除冗余工作
  - 原文：[Performance] Remove redundant work from Kimi decode operators
  - 说明：A3 QLI with return value=1 was returning FP32 scores. This change restores BF16 output, matching A5. A3 native local candidates ( return value=2 ) still return FP32 scores. 运行时 allocation, Meta inference and host dtype validation follow
- [PR #19991](https://github.com/vllm-project/vllm-ascend/pull/19991) 已合并
  - 中文：[Doc][方案] 配置 Kimi-K3 进阶变体和 950DT MXFP 4P4D
  - 原文：[Doc][Recipe] Configure Kimi-K3 Ascend variants and 950DT MXFP 4P4D
  - 说明：Use Eco-Tech/Kimi-K3-w4a8 on Ascend 910C and Eco-Tech/Kimi-K3-w4a8-mxfp-QuaRot on Ascend 950DT. The 950DT MXFP 检查点 is publicly available on ModelScope. The Recipes sizing estimate is 1823 GB, calculated from the indexed tensor size
- [Issue #23523](https://github.com/vllm-project/vllm-ascend/issues/23523) 进行中
  - 中文：[Bug]: Kimi K3 thinking 模式下部分视觉请求退化为连续 `!`，耗尽输出 token 后无最终回答
- [PR #23221](https://github.com/vllm-project/vllm-ascend/pull/23221) 已合并
  - 中文：[Feature][A3] 将 K3.1 DSpark MLA 与设备端平铺集成
  - 原文：[Feature][A3] Integrate K3.1 DSpark MLA with device-side tiling
  - 说明：Integrate the community A3 MLA provider for eligible Kimi K3.1 DSpark draft 解码. The draft prepares a schedule from device lengths with get 调度器 元数据 and passes it to flash attn with kvcache . If the provider or a 必填 entry
- [PR #23424](https://github.com/vllm-project/vllm-ascend/pull/23424) 已合并
  - 中文：[Doc] MiniMax-M3 和 Kimi-K3 的文档层级 MMRS 资格矩阵
  - 原文：[Doc] Document layer-level MMRS eligibility matrix for MiniMax-M3 and Kimi-K3
  - 说明：The 序列 parallelism guide's "Matmul 减少-scatter fusion" section only described the graph-level 融合 gemm comms pass. MiniMax-M3 ( SequenceParallelMMReduceScatterOp in vllm ascend/ops/mmrs.py ) and Kimi-K3 ( KimiOProjMMReduceScatterO
- [PR #23505](https://github.com/vllm-project/vllm-ascend/pull/23505) 进行中
  - 中文：[BugFix] 修复 Kimi K3.1 DSpark 前缀命中分层池的问题
  - 原文：[BugFix] Fix Kimi K3.1 DSpark prefix hits in layerwise pools
  - 说明：This combines 22855, originally authored by @LifeOfCoffee, with the equivalent Mooncake draft-KV 修复 validated on Ascend A5. In layerwise Kimi K3.1 池化, DSpark draft KV can share a 缓存 group with target 注意力 KV. The draft 缓存 i
- [PR #22905](https://github.com/vllm-project/vllm-ascend/pull/22905) 已关闭
  - 中文：[Test][v0.30.0] 添加 Kimi-K3 A3 双节点 PD First100 准确率覆盖范围
  - 原文：[Test][v0.30.0] Add Kimi-K3 A3 two-node PD First100 accuracy coverage
  - 说明：新增 夜间 精度 coverage for the 256-expert Kimi-K3 W4A8 model on two A3 nodes with 分离式预填充/解码. The case runs the first 100 GSM8K prompts at concurrency 60 for five serial rounds on the same running service. - 新增 tes
- [Issue #14575](https://github.com/vllm-project/vllm-ascend/issues/14575) 已关闭
  - 中文：[Bug]：带 BF16 DSpark 的 Kimi-K3 W4A8-C8 无法实现 MLA + Mamba 的 KV 缓存页面大小统一
  - 原文：[Bug]: Kimi-K3 W4A8-C8 with BF16 DSpark fails KV-cache page-size unification for MLA + Mamba

#### 2026-11-26

- [PR #22999](https://github.com/vllm-project/vllm-ascend/pull/22999) 已合并
  - 中文：[Test] 添加 Kimi K3.1 Pro A3 1P1D 夜间准确率覆盖范围
  - 原文：[Test] Add Kimi K3.1 Pro A3 1P1D nightly accuracy coverage
  - 说明：Adds 夜间 GSM8K 精度 coverage for Kimi K3.1 Pro W4A8 E256 on two Ascend A3 nodes in a 1P1D 配置. A single 夜间 job starts the service once and runs five sequential 精度 passes. Each pass uses the first 300 examples, c
- [PR #23167](https://github.com/vllm-project/vllm-ascend/pull/23167) 已合并
  - 中文：[Doc] 澄清 Kimi K3 在 A3 和 A5 上的检查点支持
  - 原文：[Doc] Clarify Kimi K3 checkpoint support on A3 and A5
  - 说明：移除 Ascend 950DT (A5) from the ModelSlim Kimi-K3-w4a8 row in section 3.1 of the English and Chinese deployment tutorials. The existing mixed deployment configurations cover Atlas 800I A3 and A2, and the existing PD 配置 covers
- [PR #23379](https://github.com/vllm-project/vllm-ascend/pull/23379) 进行中
  - 中文：[Performance][Triton] 添加选择加入 Ascend Triton KDA 预填检查点
  - 原文：[Performance][Triton] Add opt-in Ascend Triton KDA prefill checkpoints
  - 说明：When 服务 hybrid KDA / Mamba linear-注意力 models (such as GLM-5.3-Flash / Kimi-K3) with 前缀缓存 ( mamba 缓存 mode="对齐" ), partial 前缀 hits inside a long 预填充 previously had to recompute recurrent states from the star
- [PR #23334](https://github.com/vllm-project/vllm-ascend/pull/23334) 草稿
  - 中文：[Test][RLHF] Cover Kimi K3.1 Pro TP2 unpacked IPC 权重 transfer
  - 原文：[Test][RLHF] Cover Kimi K3.1 Pro TP2 unpacked IPC weight transfer
  - 说明：Adds a TP2 unpacked NPU IPC 权重-transfer case for the Kimi K3.1 Pro text tower integrated in 20878. The four-layer BF16 配置 retains three KDA layers, one gated DSA layer and eight routed experts (top-4). Its 修复-random payloa

#### 2026-11-25

- [PR #21624](https://github.com/vllm-project/vllm-ascend/pull/21624) 已合并
  - 中文：[Feature][模型] 添加 Kimi 精细投影和共享专家 TP
  - 原文：[Feature][Model] Add Kimi fine-grained projection and shared-expert TP
  - 说明：减少 per-device Kimi-K3.1 projection and 共享-expert 权重 storage by sharding selected 权重 over independent DP-axis groups. 注意力, convolution and recurrent state remain on the original request owner. - Reuse GLM projection in
- [Issue #23249](https://github.com/vllm-project/vllm-ascend/issues/23249) 进行中
  - 中文：[Bug] Kimi-K3-w4a8基于vllm-ascend:0.30.0版本TPOT性能劣化
  - 原文：[Bug]: Kimi-K3-w4a8基于vllm-ascend:0.30.0版本TPOT性能劣化
- [PR #23177](https://github.com/vllm-project/vllm-ascend/pull/23177) 进行中
  - 中文：[BugFix][Attention] 修复 Kimi GQA DSpark caches and 启用 device-length FlashAttn
  - 原文：[BugFix][Attention] Fix Kimi GQA DSpark caches and enable device-length FlashAttn
  - 说明：Kimi K3.1 targets paired with Qwen3 GQA DSpark drafts need independent sliding-window 缓存 ownership and rejection-corrected device lengths. Currently, a draft with the same DCP sharding can be merged into the target's full-history 缓存 g
- [PR #23173](https://github.com/vllm-project/vllm-ascend/pull/23173) 进行中
  - 中文：[Refactor][Attention] Share GLM and Kimi KDA PCP execution
  - 说明：Share KDA PCP execution between GLM-5.3-Flash and Kimi K3.1 after the K3.1 integration ( 20878) and the GLM TP × PCP enablement ( 21510). - Share TP-major head sharding, replicated 检查点 loaders, and row-parallel output reduction. GLM'
- [Issue #23148](https://github.com/vllm-project/vllm-ascend/issues/23148) 进行中
  - 中文：[Bug]: A3上Kimi-K3 PD分离投机解码采信率低
- [PR #21838](https://github.com/vllm-project/vllm-ascend/pull/21838) 已关闭
  - 中文：[Feature][Attention] Use ops-transformer QSFA for Kimi K3.1 on A3
  - 说明：Move Kimi K3.1 INT8 KV 注意力 on Ascend A3 from the repository-local KvQuantSparseFlashAttentionVllm operator to cann ops transformer.ops.kv quant 稀疏 flash 注意力 . The packaged Torch entry calls KvQuantSparseFlashAttentionV2 , wh

#### 2026-11-24

- [PR #23054](https://github.com/vllm-project/vllm-ascend/pull/23054) 草稿
  - 中文：[Feature][Kimi] Integrate localTP, C8 draft preprocessing, KDA commit and MegaKDA/MegaDSA 解码
  - 原文：[Feature][Kimi] Integrate localTP, C8 draft preprocessing, KDA commit and MegaKDA/MegaDSA decode
  - 说明：Integrate the Kimi K3.1 解码 changes on Ascend main. The integration started at b776261e32 . The primary eight-node benchmark and the single-node C8 ablations both use four concurrent requests per NPU. Change Implementation and dispatch -
- [PR #23038](https://github.com/vllm-project/vllm-ascend/pull/23038) 进行中
  - 中文：[Feature][HiSparse] 在 Ascend A3 和 A5 上支持 Kimi K3.1
  - 原文：[Feature][HiSparse] Support Kimi K3.1 on Ascend A3 and A5
  - 说明：The following feature combinations with HiSparse require further validation or fixes: - HiSparse + AscendStore 池化 — External 前缀 reuse passed on A3 with a separate H2D DMA 修复. The 修复 is outside this PR, so this combination remains
- [PR #21385](https://github.com/vllm-project/vllm-ascend/pull/21385) 已关闭
  - 中文：[releases/v0.30.0][Test][Feature] 在 A5 上添加 Kimi-K3 W4A8 E256 准确率 test
  - 原文：[releases/v0.30.0][Test][Feature] Add Kimi-K3 W4A8 E256 accuracy test on A5
  - 说明：新增 Kimi-K3-W4A8-E256-A5-GSM8K-First500 to the A5 夜间 matrix: evaluate the first 500 GSM8K questions, batch size 60, for five independent rounds (2,500 evaluations of the same 500-question subset). - 新增 the model/server/benchmark YAML
- [PR #15298](https://github.com/vllm-project/vllm-ascend/pull/15298) 已关闭
  - 中文：[Feature] qkv cat multi-stream for Kimi-K3
  - 原文：[Feature]qkv cat multi-stream for Kimi-K3
  - 说明：vLLM main:
- [PR #23003](https://github.com/vllm-project/vllm-ascend/pull/23003) 草稿
  - 中文：[BugFix] Preserve Kimi attempt34 source on server baseline
  - 说明：What this draft preserves - 恢复 captured server-era package source and inherited overlays, including the original single-file vllm ascend/models/kimi k3.py layout, layer-output/post-注意力 traces, merged-normalization output, and pen
- [PR #23002](https://github.com/vllm-project/vllm-ascend/pull/23002) 草稿
  - 中文：[Feature] Integrate MegaRecurrentKda for Kimi 解码 on A5
  - 原文：[Feature] Integrate MegaRecurrentKda for Kimi decode on A5
  - 说明：新增 an optional MegaKDA backend for Kimi K3.1 disaggregated 解码 on Ascend 950. This 更新 incorporates the A5 device-plan reuse and direct output handling from 23113 and adds request-indexed verification for external RecoverSSM. In a pu
- [Issue #17518](https://github.com/vllm-project/vllm-ascend/issues/17518) 已关闭
  - 中文：[Bug][MLA / torch_npu] npu_gather_pa_kv_cache 不兼容 PR #16456 后段 commit 引入的 BNBD MLA KV 池布局，且不支持非连续交错视图（507035 / EZ9999）
  - 说明：问题概述 Kimi-K3 部署（MLA + MegaMoe，TP16 × 16 张 Ascend 910 93）在 预填充 跨 chunk 边界的第一步稳定打挂引擎。通过进程内探针定位到失败调用是 MLAChunkedPrefill. compute 预填充 context （ vllm ascend/注意力/mla v1.py， 15219 引入的 chunked-context 循环）里的 DeviceOperator.KV 缓存 lo
- [Issue #17084](https://github.com/vllm-project/vllm-ascend/issues/17084) 已关闭
  - 中文：[CANN 9.2.0] aclnnFusedInferAttentionScoreV4 解码 崩溃: keyRope stride-view invalid offset (int32 overflow signature) on Kimi-K3 W4A8 TP16
  - 原文：[CANN 9.2.0] aclnnFusedInferAttentionScoreV4 decode crash: keyRope stride-view invalid offset (int32 overflow signature) on Kimi-K3 W4A8 TP16
  - 说明：Summary On CANN 9.2.0 (aarch64, Atlas 800I A3), Kimi-K3 W4A8 (13-layer reduced hybrid linear/MLA variant, KimiLinearForCausalLM ) served with vLLM-Ascend TP16+EP crashes in 解码 at the first real request: The failing op is aclnnFusedInfer
- [Issue #16914](https://github.com/vllm-project/vllm-ascend/issues/16914) 已关闭
  - 中文：[Bug] Kimi K3上的MegaMoe （ A3 ， PD分解的4P4D ）产生乱码输出和矢量核心崩溃（ acl错误507035 ）
  - 原文：[Bug] MegaMoe on Kimi K3 (A3, PD-disaggregated 4P4D) produces garbled output and vector-core crash (acl error 507035)
  - 说明：[Bug] MegaMoe on Kimi K3 (A3, PD-disaggregated 4P4D) produces garbled output and vector-core 崩溃 (acl error 507035) Summary When enabling MegaMoe ( 启用 融合 mc2: 2 + 启用 预填充 mc2: true ) for Kimi K3 W4A8 on Atlas 800I A3, every
- [Issue #15465](https://github.com/vllm-project/vllm-ascend/issues/15465) 已关闭
  - 中文：[bug][v0.26.0rc][kimi-k3] PR #14495 MegaMoe blocked by kill-切换, SiTU fallback and capture failure
  - 原文：[bug]:[v0.26.0rc][kimi-k3] PR #14495 MegaMoe blocked by kill-switch, SiTU fallback and capture failure
- [Issue #22986](https://github.com/vllm-project/vllm-ascend/issues/22986) 进行中
  - 中文：[Bug] AscendKimiK3 models construct KimiK3DeltaAttention unconditionally for all linear-attn layers, breaking Kimi-Linear (no full-rank gate)
  - 原文：[Bug]: AscendKimiK3 models construct KimiK3DeltaAttention unconditionally for all linear-attn layers, breaking Kimi-Linear (no full-rank gate)
  - 说明：vllm ascend/models/kimi k3.py (~line 525, decoder layer init ) constructs AscendKimiK3DeltaAttention unconditionally for every linear-注意力 layer. The upstream implementation in vllm/model executor/models/kimi k3/nvidia/model.py (~line

#### 2026-11-23

- [PR #22978](https://github.com/vllm-project/vllm-ascend/pull/22978) 草稿
  - 中文：[BugFix][Attention] 启用 FlashMLA for TP16 Kimi K3.1 DSpark
  - 原文：[BugFix][Attention] Enable FlashMLA for TP16 Kimi K3.1 DSpark
  - 说明：Kimi K3.1 DSpark has 96 query heads, which gives TP16 six logical heads per rank. The Ascend FlashMLA selector excludes six, so the draft uses FIA. FIA needs exact host-side lengths and DSpark blocks on a device-to-host 序列-length copy
- [PR #22959](https://github.com/vllm-project/vllm-ascend/pull/22959) 草稿
  - 中文：[Feature] Integrate CANNBot FlashKDA for Kimi K3.1 预填充
  - 原文：[Feature] Integrate CANNBot FlashKDA for Kimi K3.1 prefill
  - 说明：新增 CANNBot FlashKDA as a 预填充 backend for Kimi K3.1 on Ascend 950. When a compatible operator package is available, the Kimi builders prepare one packed-序列 schedule per batch and reuse it across KDA layers. The 共享 chunk runner
- [PR #22780](https://github.com/vllm-project/vllm-ascend/pull/22780) 已合并
  - 中文：[BugFix][Quantization] Route native Kimi-K3 MXFP4 检查点 through Ascend (v0.30.0)
  - 原文：[BugFix][Quantization] Route native Kimi-K3 MXFP4 checkpoints through Ascend (v0.30.0)
  - 说明：Native Kimi-K3 检查点 store compressed-tensors packed MXFP4 权重 without an input activation recipe. Upstream vLLM 0.30.0 normalizes their 量化 method to mxfp4 , which currently fails the NPU platform's supported-method chec
- [PR #22913](https://github.com/vllm-project/vllm-ascend/pull/22913) 草稿
  - 中文：[Performance] 简化 Kimi MoE 加法，并跳过 A3 和 950dt 上的 DCP 索引器填充
  - 原文：[Performance] Simplify Kimi MoE addition and skip DCP indexer fills on A3 and 950dt
  - 说明：Integrate the MoE 新增 and 索引器 fill 优化 from 22346 (e21956b2230b1de0fe197ad2c0499c75205220cb) for Kimi K3.1 on Ascend A3 and 950dt. That commit is an ancestor of this branch. - MoE output addition. Kimi K3.1 combines one 共享
- [PR #22733](https://github.com/vllm-project/vllm-ascend/pull/22733) 已合并
  - 中文：[Doc] Correct Kimi-K2.6 and Kimi-K3.1-Pro tutorial examples
  - 说明：Correct inconsistent deployment examples and terminology in the Kimi-K2.6 and Kimi-K3.1-Pro tutorials. Kimi-K2.6 - 新增 use ascend direct: true to the second 预填充 node's Mooncake 配置. - 新增 the same setting to both 解码 nodes

#### 2026-11-22

- [PR #22779](https://github.com/vllm-project/vllm-ascend/pull/22779) 进行中
  - 中文：[BugFix][Quantization] Route native Kimi-K3 MXFP4 检查点 through Ascend
  - 原文：[BugFix][Quantization] Route native Kimi-K3 MXFP4 checkpoints through Ascend
  - 说明：Native Kimi-K3 检查点 store compressed-tensors packed MXFP4 权重 without an input activation recipe. Upstream vLLM normalizes their 量化 method to mxfp4 , which currently fails the NPU platform's supported-method check befor

#### 2026-11-20

- [PR #22647](https://github.com/vllm-project/vllm-ascend/pull/22647) 草稿
  - 中文：[Feature][Ops] 对 Ascend 950 上的 Kimi K3.1 使用 CANN QSFA V2
  - 原文：[Feature][Ops] Use CANN QSFA V2 for Kimi K3.1 on Ascend 950
  - 说明：Use the installed CANN QSFA V2 operator for Kimi K3.1's 12- and 96-head packed FP8 注意力 calls on Ascend 950. Kimi's DSA layers retain their learned 64-wide tail when RoPE rotation is disabled. The CANN call returns the softmax statisti
- [Issue #22601](https://github.com/vllm-project/vllm-ascend/issues/22601) 进行中
  - 中文：[Feature]：允许 Kimi-K3.1-Pro KDA 状态的 AscendStore KV 池具有 TP>1 和 PCP>1（池恢复在 TP4 x PCP4 上进行测量）
  - 原文：[Feature]: Allow AscendStore KV pool with TP>1 and PCP>1 for Kimi-K3.1-Pro KDA state (pool restore measured on TP4 x PCP4)
  - 说明：What we are asking for Please allow AscendStoreConnector (bulk / non-layerwise mode) to be used when TP 1 and PCP 1 at the same time for Kimi-K3 / Kimi-K3.1-Pro, or, if there is a remaining reason not to, 补充文档 that restriction in the PC
- [Issue #17202](https://github.com/vllm-project/vllm-ascend/issues/17202) 已关闭
  - 中文：[Bug] mega_moe_max_tokens=6144（之前的默认值）在第一次预填充时因 HCCL 507057 而严重崩溃（A3、EP16、Kimi-K3）
  - 原文：[Bug] mega_moe_max_tokens=6144 (previous default) hard-crashes with HCCL 507057 on first prefill (A3, EP16, Kimi-K3)
  - 说明：Environment - Hardware: Atlas 800I A3 (910 93), 16 NPUs, supernode deployment - Deployment: Kimi-K3 (W4A8, reduced-layer variant, 13 MoE layers) TP16 = EP16, PD-separated 预填充 node, max num batched tokens=8192 , MoE topk=16 - Software: v

#### 2026-11-19

- [PR #22449](https://github.com/vllm-project/vllm-ascend/pull/22449) 已合并
  - 中文：[Doc] 更新PCP、DCP和KVPP支持矩阵
  - 原文：[Doc] Refresh PCP, DCP, and KVPP support matrices
  - 说明：新增 PCP compatibility rows for GLM-5.3-Flash (KDA + SFA/KPool) and Kimi-K3.1-Pro (KDA + SFA). - Mark PCP as supported for GLM-5.3 on 950DT. Mark PCP and DCP as experimental for Kimi-K3.1-Pro on both platforms. - Mark KVPP as supported for
- [PR #22451](https://github.com/vllm-project/vllm-ascend/pull/22451) 草稿
  - 中文：[Doc][Misc] 修复过时的文档链接
  - 原文：[Doc][Misc] Fix stale documentation links
  - 说明：This PR fixes five stale documentation links in the vllm-ascend repository: - benchmarks/README.md - docs/source/tutorials/models/Kimi-K3.1-Pro.md - docs/source/tutorials/models/Qwen3.5-397B-A17B.md - vllm ascend/ops/triton/docs/entropy ver

#### 2026-11-18

- [PR #22349](https://github.com/vllm-project/vllm-ascend/pull/22349) 进行中
  - 中文：[BugFix][v0.30.0] Preserve the first Kimi 投机 grammar boundary
  - 原文：[BugFix][v0.30.0] Preserve the first Kimi speculative grammar boundary
  - 说明：将已合入上游 vLLM 的修复回移至 releases/v0.30.0 。Kimi K3 开启 DSpark 和 JSON 结构化输出时，如果同一组 draft token 先结束 think、随后又尝试打开 think，旧实现可能漏掉中间的 JSON 约束，导致 XGrammar 在提交 < open 时拒绝请求并返回 HTTP 500。上游修复 68112 · 上游问题 68277
- [PR #22347](https://github.com/vllm-project/vllm-ascend/pull/22347) 进行中
  - 中文：[BugFix][Structured Output] Preserve the first Kimi 投机 grammar boundary
  - 原文：[BugFix][Structured Output] Preserve the first Kimi speculative grammar boundary
  - 说明：为 Ascend main 当前支持的 vLLM 版本回移 Kimi K3 结构化输出修复。DSpark 的候选 token 先结束 think、随后又尝试打开 think 时，按整个候选序列判断会漏掉中间的 JSON 约束。上游 vLLM 已合入修复。上游 PR 68112 · 上游问题 68277 这是可选的 main 兼容补丁。当前两个测试版本（ v0.34.0 和 c410543d9f ）都早于上游修复。如果后续 Main2Main 对齐后支持的版本均已包含 6811
- [PR #22292](https://github.com/vllm-project/vllm-ascend/pull/22292) 已关闭
  - 中文：[Test] 新增 Kimi-K3.1 EP256 dual-node A5 PD 精度 coverage
  - 原文：[Test] Add Kimi-K3.1 EP256 dual-node A5 PD accuracy coverage
  - 说明：新增 a YAML-driven GPQA Diamond 精度 case for Kimi-K3.1 EP256 on two Ascend A5 hosts, with one 预填充 host and one 解码 host (8 NPUs each), and register it under a5.multi node.test 配置 in 夜间 配置.yaml with size: 2 . The case
- [PR #21941](https://github.com/vllm-project/vllm-ascend/pull/21941) 已合并
  - 中文：[Feature] 启用 PCP for Kimi RecoverSSM
  - 原文：[Feature] Enable PCP for Kimi RecoverSSM
  - 说明：启用 experimental 预填充 context parallelism (PCP) for Kimi K3 and K3.1 with RecoverSSM by providing the permutation and mask 元数据 必填 by the KDA path. Share the PCP capture-配置 and buffer initialization between the or
- [PR #22249](https://github.com/vllm-project/vllm-ascend/pull/22249) 草稿
  - 中文：[BugFix] Skip redundant DSpark FlashMLA 元数据 before target 解码
  - 原文：[BugFix] Skip redundant DSpark FlashMLA metadata before target decode
  - 说明：With Kimi K3.1 DSpark and DCP, target 元数据 preparation traverses draft-only MLA groups and calls FlashMlaMetadata after the draft graph and before target 解码. DSpark already builds its own FlashMLA 元数据 from draft inputs. In the
- [PR #22247](https://github.com/vllm-project/vllm-ascend/pull/22247) 进行中
  - 中文：合并-test-kimi-k31-to-v0.30.0
  - 原文：merge-test-kimi-k31-to-v0.30.0
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [Issue #22228](https://github.com/vllm-project/vllm-ascend/issues/22228) 进行中
  - 中文：[Bug] Kimi-K3 PD分离开启思考模式不生效，返回结果中reasoning_tokens显示为0
  - 原文：[Bug]: Kimi-K3 PD分离开启思考模式不生效，返回结果中reasoning_tokens显示为0

#### 2026-11-17

- [PR #21284](https://github.com/vllm-project/vllm-ascend/pull/21284) 已合并
  - 中文：[Test] 新增 five-round Kimi-K3 Experts256 A5 夜间 coverage
  - 原文：[Test] Add five-round Kimi-K3 Experts256 A5 nightly coverage
  - 说明：新增 five-round Kimi-K3 W4A8 E256 精度 coverage to the A5 夜间 matrix to track 精度 variation across repeated runs. - Register a single-node, eight-NPU A5 case using the 256-expert 检查点. - Evaluate the first 100 GSM8K questi

#### 2026-11-16

- [PR #22064](https://github.com/vllm-project/vllm-ascend/pull/22064) 进行中
  - 中文：[BugFix][RLHF] 新增 Kimi-K3 TP2 权重-transfer coverage and 修复 KDA reload
  - 原文：[BugFix][RLHF] Add Kimi-K3 TP2 weight-transfer coverage and fix KDA reload
  - 说明：Replace the skipped Kimi-K3 权重-transfer case from 17752 with an 启用 TP2 unpacked IPC test. Both services 启用 前缀缓存 and use the default 调度器 序列 limit. The reference loads the reduced BF16 检查点 at startup.
- [PR #14343](https://github.com/vllm-project/vllm-ascend/pull/14343) 已关闭
  - 中文：[v0.26.0rc][Bugfix][MoE] 修复 SiTU activation raising NotImplementedError in unquantized MoE MLP path
  - 原文：[v0.26.0rc][Bugfix][MoE] Fix SiTU activation raising NotImplementedError in unquantized MoE MLP path
  - 说明：Kimi K3 支持 ( 12950) 新增 the SiTU gated activation for MoE. On the quantized W4A8 path ( quant apply mlp - w4a8 situ apply mlp ), SiTU must be 融合 with the 量化 内核 ( situ mx quant / dequant situ quant ) because the GMM
- [PR #21933](https://github.com/vllm-project/vllm-ascend/pull/21933) 已合并
  - 中文：[Test][Misc] 更新 Kimi-K3 performance baseline
  - 原文：[Test][Misc] Update Kimi-K3 performance baseline
  - 说明：This PR 更新 the performance baseline for the Kimi-K3-W4A8-A3-1M-PD model benchmark from 608.891 to 557.6156 to 对齐 with the latest 夜间 test results. No. Tested via 夜间 SIT perform
- [PR #21927](https://github.com/vllm-project/vllm-ascend/pull/21927) 草稿
  - 中文：支持 DSpark adaptive verificaiton for Kimi K3
  - 原文：Support DSpark adaptive verificaiton for Kimi K3
  - 说明：支持 DSpark adaptive verificaiton for Kimi K3 N/A To be supplyment - vLLM main:

#### 2026-11-15

- [PR #21549](https://github.com/vllm-project/vllm-ascend/pull/21549) 已合并
  - 中文：[Feature] 新增 experimental Kimi KDA RecoverSSM 支持
  - 原文：[Feature] Add experimental Kimi KDA RecoverSSM support
  - 说明：新增 an experimental, opt-in Ascend KDA RecoverSSM path for Kimi K3 and K3.1 投机解码. Verification keeps the recurrent 检查点 unchanged and writes request-indexed records; after sampling, the accepted state and convolution h
- [PR #21903](https://github.com/vllm-project/vllm-ascend/pull/21903) 进行中
  - 中文：[Refactor][MRV2] 为 Kimi K3 和 K3.1Pro 复用统一的 KV 缓存分配
  - 原文：[Refactor][MRV2] Reuse unified KV cache allocation for Kimi K3 and K3.1Pro
  - 说明：Port the Kimi K3 MRV2 changes onto the merged 21083 allocator ( e0ea2e623 ). MRV2 models whose text 配置 reports kimi linear now use descriptor offsets and strides to build their 缓存 views from the 共享 backing. - KDA uses the state s

#### 2026-11-14

- [PR #21876](https://github.com/vllm-project/vllm-ascend/pull/21876) 进行中
  - 中文：[Feature][A3] Connect K3.1 DSpark MLA to the 910 operator release
  - 说明：This is the native-backend half of the 拆分 requested in review. It adds A3 Kimi K3.1 DSpark MLA and the DCP 支持 for the tested deployment. The V2 runner retains the baseline 投机 token-count copy and next-step event wait. The l

#### 2026-11-13

- [PR #21849](https://github.com/vllm-project/vllm-ascend/pull/21849) 进行中
  - 中文：[Feature][Kimi-K3.1] 将配对的 KV 缓存替换为规格驱动的打包行
  - 原文：[Feature][Kimi-K3.1] Replace paired KV cache with spec-driven packed rows
  - 说明：Replace Kimi K3.1's paired-page KV 缓存 with a spec-driven block-outermost pool, defaulting to BLNHC . Layer counts, dtypes, actual draft pages and raw KDA 检查点 sizes determine allocation. The old paired implementation is 移除. -
- [PR #21542](https://github.com/vllm-project/vllm-ascend/pull/21542) 已合并
  - 中文：[Performance][SpecDecode] 启用 Kimi K3.1 DSpark FlashMLA async 解码
  - 原文：[Performance][SpecDecode] Enable Kimi K3.1 DSpark FlashMLA async decode
  - 说明：启用 the existing A5 FlashMLA draft path for Kimi K3.1 with a K3DSparkModel draft, and 避免 an unnecessary worker-main-thread 序列-length synchronization between the draft and the next target step. - 移除 the unconditional kimi k31

#### 2026-11-12

- [PR #21657](https://github.com/vllm-project/vllm-ascend/pull/21657) 已合并
  - 中文：[Test][Misc] 更新 Kimi-K3 benchmark configurations and baselines
  - 原文：[Test][Misc] Update Kimi-K3 benchmark configurations and baselines
  - 说明：This PR 更新 the benchmark configurations for the Kimi-K3 model ( Kimi-K3-W4A8-A3-1M-PD.yaml ): 1. Removes the acc aime2025 精度 benchmark. 2. 更新 the baseline for the acc gpqa 精度 benchmark from 93 to 93.5 . 3. Adds a new p
- [PR #21601](https://github.com/vllm-project/vllm-ascend/pull/21601) 已合并
  - 中文：[BugFix][Model] Normalize Kimi image patches on NPU
  - 说明：新增 CPU-reference-exact NPU pixel normalization for Kimi-K3/K3.1 image inputs. The vision tower receives normalized BF16/FP16 patches before patch projection when mm device do normalize is 启用. - 支持 14x14 RGB patches with mean/std
- [PR #15851](https://github.com/vllm-project/vllm-ascend/pull/15851) 已合并
  - 中文：[Feature] 支持 Kimi K3 GQA DSpark with target DCP
  - 原文：[Feature] Support Kimi K3 GQA DSpark with target DCP
  - 说明：启用 Kimi K3 DCP with the GQA draft model RadixArk/Kimi-K3-DSpark on Ascend Model Runner V2. - 传递 dcp sharded through 缓存 specs, grouping, 显存 accounting, slot mapping, 注意力 元数据, 调度器 block spans, and 前缀-cac
- [PR #21602](https://github.com/vllm-project/vllm-ascend/pull/21602) 已合并
  - 中文：[BugFix][Test] 修复 singlecard operator regressions after Kimi integration
  - 原文：[BugFix][Test] Fix singlecard operator regressions after Kimi integration
  - 说明：修复 the singlecard operator test regressions reported after 20878: - Set is kimi k31=True in the native-head QSFA fixture so it exercises the custom 内核's native-head and three-result contract, including when return lse=False , rather th
- [PR #21491](https://github.com/vllm-project/vllm-ascend/pull/21491) 已合并
  - 中文：[Test] 新增 Kimi K3.1 Pro to A3 每周 PD tests
  - 原文：[Test] Add Kimi K3.1 Pro to A3 Weekly PD tests
  - 说明：新增 an eight-node A3 每周用例 for Kimi K3.1 Pro W4A8 using the documented 4P4D deployment with a 1M-token context limit. The case runs GPQA, a 128K warm-up, and a 128K 吞吐 benchmark. - Move both eight-node Kimi cases into the A3

#### 2026-11-11

- [PR #21569](https://github.com/vllm-project/vllm-ascend/pull/21569) 进行中
  - 中文：[Feature][Model] 支持 Kimi K3 C8 QuantFlashMLA 解码
  - 原文：[Feature][Model] Support Kimi K3 C8 QuantFlashMLA decode
  - 说明：Adds Kimi K3 C8 解码 支持 on Ascend Model Runner V2 through the current CANN quant flash mla 元数据 and quant flash mla interfaces. The integration: - selects QuantFlashMLA only for compatible Kimi K3/Kimi Linear FP8-注意力 配置
- [PR #21554](https://github.com/vllm-project/vllm-ascend/pull/21554) 进行中
  - 中文：[BugFix][模型] 分层重新加载后重新打包 Kimi K3.1 Pro KDA 转换权重
  - 原文：[BugFix][Model] Re-pack Kimi K3.1 Pro KDA conv weight after layerwise reload
  - 说明：[3C, 1, W][W, 3C] The Kimi K3.1 Pro KDA layer ( AscendKimiK3DeltaAttention ) registers ascend conv1d 权重 , a derived parameter that converts the 检查点's FP32 conv 权重 into the activation-dtype layout consumed by fla npu 's causa
- [PR #21001](https://github.com/vllm-project/vllm-ascend/pull/21001) 已合并
  - 中文：[Test][Misc] Adjust Kimi-K3-MRV2-A3 GPQA baseline to 95
  - 说明：This PR 更新 the GPQA 精度 assertion for the Kimi-K3-MRV2-A3 E2E test. The range check changes from baseline: 93 / threshold: 3 to baseline: 95 / threshold: 5 . AisbenchRunner defaults verify mode to range and asserts baseline - thre

#### 2026-11-10

- [PR #20778](https://github.com/vllm-project/vllm-ascend/pull/20778) 已关闭
  - 中文：[Doc] 新增 Kimi-K3.1 A5 PD deployment guide
  - 原文：[Doc] Add Kimi-K3.1 A5 PD deployment guide
  - 说明：新增 docs/source/tutorials/models/Kimi-K3.1.md and its model-tutorial navigation entry. The guide covers eight-node 950DT (A5) PD deployment with separate DP4/TP8 预填充 and 解码 groups, PP1, a 140000-token context limit, DCP8 on 解码,
- [PR #21496](https://github.com/vllm-project/vllm-ascend/pull/21496) 进行中
  - 中文：修复: decouple GDN RecoverSSM from KDA builder to 支持 DSpark on GD…
  - 原文：fix: decouple GDN RecoverSSM from KDA builder to support DSpark on GD…
  - 说明：…N hybrid The GDN RecoverSSM 元数据 builder previously inherited from AscendKDARecoverSSMMetadataBuilder, which routes through KimiK3KDAMetadataBuilder. The KDA builder's spec-解码 batch-splitting assumes MTP-style sequential drafting;
- [PR #20878](https://github.com/vllm-project/vllm-ascend/pull/20878) 已合并
  - 中文：[Feature][Model] Integrate Kimi K3.1 on main
  - 说明：Targeted A3/A5 Triton operator validation is recorded below. Full-model and multi-card behavior remain outside this follow-up's validation. Ports the Kimi K3.1 changes from the v0.30.0 development line to the current main baseline. The chan
- [PR #21422](https://github.com/vllm-project/vllm-ascend/pull/21422) 已合并
  - 中文：[Doc][Misc] Set Kimi-K3 pooled PD templates to 1M context (v0.30.0)
  - 说明：对齐 Section 5.4 pooled PD 服务 with the 1M 配置 in Section 5.3: set --max-model-len 1048576 in all four 950DT/A3 预填充 and 解码 templates, and 启用 解码 DCP with size 8 on 950DT products and 16 on A3. 更新 the Englis
- [PR #21421](https://github.com/vllm-project/vllm-ascend/pull/21421) 已合并
  - 中文：[Doc][Misc] Set Kimi-K3 pooled PD templates to 1M context
  - 说明：对齐 Section 5.4 pooled PD 服务 with the 1M 配置 in Section 5.3: set --max-model-len 1048576 in all four 950DT/A3 预填充 and 解码 templates, and 启用 解码 DCP with size 8 on 950DT products and 16 on A3. 更新 the Englis
- [PR #21447](https://github.com/vllm-project/vllm-ascend/pull/21447) 已合并
  - 中文：[Test][Misc] 更新 test 配置 paths to SIT and configure Kimi-K3 torch extensions directory
  - 原文：[Test][Misc] Update test configuration paths to SIT and configure Kimi-K3 torch extensions directory
  - 说明：This PR 更新 the paths of model test configurations from tests/e2e/cases/models/configs/ to tests/SIT/cases/models/configs/ across documentation, translations, and test scripts. Additionally, it adds the TORCH EXTENSIONS DIR environment
- [PR #21379](https://github.com/vllm-project/vllm-ascend/pull/21379) 已关闭
  - 中文：[Test] Change the torch 缓存 path to 避免 the JIT lock conflict
  - 原文：[Test] Change the torch cache path to avoid the JIT lock conflict
  - 说明：This PR configures the TORCH EXTENSIONS DIR environment variable to use a node- and rank-specific path ( /tmp/kimi k3 torch extensions/node-${NODE INDEX}/dp-${DP RANK} ) for the Kimi-K3 model 配置. This avoids JIT compilation lock
- [Issue #21441](https://github.com/vllm-project/vllm-ascend/issues/21441) 进行中
  - 中文：[Misc] Track Kimi K3.1 follow-up work after #20878
  - 原文：[Misc]: Track Kimi K3.1 follow-up work after #20878
  - 说明：Context PR 20878 integrates Kimi K3.1 on Ascend. This issue tracks four follow-up items that need focused fixes and validation after the integration. The work can be 拆分 into separate PRs; please link them here as each item progresses. 1.
- [Issue #21424](https://github.com/vllm-project/vllm-ascend/issues/21424) 进行中
  - 中文：[Bug] Kimi-K3 with DSpark on Ascend: seeded output changes with concurrency on the same DP rank
  - 原文：[Bug]: Kimi-K3 with DSpark on Ascend: seeded output changes with concurrency on the same DP rank

### Kimi K2

#### 2026-12-02

- [PR #24210](https://github.com/vllm-project/vllm-ascend/pull/24210) 进行中
  - 中文：[Feature] Use MLA PrologV3 for sharded PCP 解码 and keep 预填充 native
  - 原文：[Feature] Use MLA PrologV3 for sharded PCP decode and keep prefill native
  - 说明：Kimi-K2.6's native MLA 预填充 path consumes a 128-dimensional unabsorbed query, while PrologV3 returns a 512-dimensional absorbed query. The 解码 注意力 内核 can consume the latter directly. This change keeps pure 预填充 on the exi

#### 2026-12-01

- [PR #23895](https://github.com/vllm-project/vllm-ascend/pull/23895) 已合并
  - 中文：[Doc][Recipe] Drop unvalidated feature pills and flag unsupported options on the Kimi-K2.7-Code A2 W4A8 lane
  - 说明：What this changes Two edits to recipes/overlays/moonshotai/Kimi-K2.7-Code.yaml , both scoped to the Ascend 910B (Atlas 800I A2) W4A8 PD lane. 1. 移除 the unqualified Text Only and Encoder Parallel pills. The validated lane loads the visio
- [PR #22605](https://github.com/vllm-project/vllm-ascend/pull/22605) 已合并
  - 中文：[Doc][食谱] 添加Kimi-K2.6升华叠加
  - 原文：[Doc][Recipe] Add Kimi-K2.6 Ascend overlay
  - 说明：Adds the Huawei-scoped recipe overlay for Kimi-K2.6: recipes/overlays/moonshotai/Kimi-K2.6.yaml vllm-project/vllm already ships the base recipe recipes/models/moonshotai/Kimi-K2.6.yaml with no Ascend content, so this is an 新增-only overlay:
- [Issue #7387](https://github.com/vllm-project/vllm-ascend/issues/7387) 已关闭
  - 中文：[Bug] vllm-ascend部署Kimi-K2.5模型，调用模型推理，服务端log_stats日志缺失
  - 原文：[Bug]: vllm-ascend部署Kimi-K2.5模型，调用模型推理，服务端log_stats日志缺失
  - 说明：服务部署 推理请求 推理日志

#### 2026-11-30

- [PR #23904](https://github.com/vllm-project/vllm-ascend/pull/23904) 进行中
  - 中文：[Doc][Recipe] 新增 ascend_910c BF16 TP16 variant for Kimi-K2-Thinking
  - 原文：[Doc][Recipe] Add ascend_910c BF16 TP16 variant for Kimi-K2-Thinking
  - 说明：[Doc][Recipe] 新增 ascend 910c BF16 TP16 variant for Kimi-K2-Thinking The base recipe for moonshotai/Kimi-K2-Thinking (vllm-project/vllm) carries GPU-only variants (native INT4 QAT / NVFP4 / FP8). No Ascend 配置 existed upstream. Th
- [PR #23273](https://github.com/vllm-project/vllm-ascend/pull/23273) 已关闭
  - 中文：[Refactor][MRV2] 对独立 Kimi K2.6 MLA 使用统一的 KV 缓存分配
  - 原文：[Refactor][MRV2] Use unified KV cache allocation for standalone Kimi K2.6 MLA
  - 说明：What this PR does Builds on 21903. In MRV2, standalone Kimi K2.6 can use the unified KV 缓存 allocator when its MLA layers 支持 component-major strided writes. The planner uses the number of stored KV heads to compute the physical page
- [PR #23827](https://github.com/vllm-project/vllm-ascend/pull/23827) 已合并
  - 中文：[CI] Sunset the Kimi K2.6 夜间用例 per TMG review
  - 原文：[CI] Sunset the Kimi K2.6 nightly cases per TMG review
  - 说明：Sunsets the Kimi-K2.6 夜间 registrations per the TMG review verdict (Kimi-K2.6 deprecated). Follows up on 23634, where these cases were temporarily 恢复 pending the Kimi re-review. Removes 4 夜间 registrations and their case yamls

#### 2026-11-29

- [PR #23737](https://github.com/vllm-project/vllm-ascend/pull/23737) 已合并
  - 中文：[BugFix][CI] 恢复 the 16-NPU runner for Kimi PCP/DCP
  - 原文：[BugFix][CI] Restore the 16-NPU runner for Kimi PCP/DCP
  - 说明：恢复 the 16-NPU A3-560T runner for Kimi-K2.6-W4A8-PCP-DCP . The test uses DP=2, TP=4, and PCP=2, which requires 16 可见 devices. Since 23634 assigned it to an 8-NPU runner, workers for logical device IDs 8–15 have failed in torch.npu.

#### 2026-11-27

- [PR #21280](https://github.com/vllm-project/vllm-ascend/pull/21280) 已合并
  - 中文：[Doc][配方] 添加 Kimi-K2.6 升维 W4A8 部署配方
  - 原文：[Doc][Recipe] Add Kimi-K2.6 Ascend W4A8 deployment recipe
  - 说明：新增 the Kimi-K2.6 Ascend overlay in recipes/overlays/moonshotai/Kimi-K2.6.yaml , following the source ownership policy in recipes PR 1208. Replaces 20795. - 新增 the ModelScope Eco-Tech/Kimi-K2.6-w4a8 检查点 for Ascend 910C and 950DT. -

#### 2026-11-25

- [PR #22726](https://github.com/vllm-project/vllm-ascend/pull/22726) 已合并
  - 中文：[Doc][Recipe] 新增 Ascend 910B (Atlas 800I A2) W4A8 PD 支持 to Kimi-K2.7-Code overlay
  - 原文：[Doc][Recipe] add Ascend 910B (Atlas 800I A2) W4A8 PD support to Kimi-K2.7-Code overlay
  - 说明：Adds a moonshotai/Kimi-K2.7-Code overlay with validated Ascend 910B (Atlas 800I A2 / 910B4) 支持 for the W4A8 检查点 in 预填充/解码 disaggregation, expressed with the generic PD pools introduced in 1226. Why: Kimi-K2.7-Code is a 1

#### 2026-11-23

- [PR #22733](https://github.com/vllm-project/vllm-ascend/pull/22733) 已合并
  - 中文：[Doc] Correct Kimi-K2.6 and Kimi-K3.1-Pro tutorial examples
  - 说明：Correct inconsistent deployment examples and terminology in the Kimi-K2.6 and Kimi-K3.1-Pro tutorials. Kimi-K2.6 - 新增 use ascend direct: true to the second 预填充 node's Mooncake 配置. - 新增 the same setting to both 解码 nodes

#### 2026-11-21

- [PR #22705](https://github.com/vllm-project/vllm-ascend/pull/22705) 已合并
  - 中文：[CI] Revert " Move five A3-800T 每周 cases to the 夜间 560T matrix (#22246)" and the Kimi-K2.6-64k max_out_len bump from #22120
  - 原文：Revert "[CI] Move five A3-800T weekly cases to the nightly 560T matrix (#22246)" and the Kimi-K2.6-64k max_out_len bump from #22120
  - 说明：[CI] Reverts 22246 ( Move five A3-800T 每周 cases to the 夜间 560T matrix , commit 277933b8c). On the first 夜间 runs after the 合并 (e.g. run 44741073960), 2 of the 3 newly migrated cases failed consistently: - Qwen3.6 35B 27B A3
- [PR #22700](https://github.com/vllm-project/vllm-ascend/pull/22700) 进行中
  - 中文：[BugFix] Raise Kimi 64K PD context limit for AIME2025
  - 说明：夜间-A3's Kimi K2.6 64K PD case fails during AIME2025 warmup. AISBench requests up to 81920 output tokens, and the 解码 server rejects the request with HTTP 400 because --max-model-len is 68000 . See the failed 夜间-A3 job. Set --ma

#### 2026-11-19

- [PR #22527](https://github.com/vllm-project/vllm-ascend/pull/22527) 进行中
  - 中文：[Test][MRV2] 添加 Kimi-K2.6 W4A8 MRV1/MRV2 端到端奇偶校验，以提高准确性，以及 performance
  - 原文：[Test][MRV2] Add Kimi-K2.6 W4A8 MRV1/MRV2 parity e2e for accuracy and performance
  - 说明：Adds same-input MRV1/MRV2 parity coverage for Kimi-K2.6-W4A8 on a single Atlas 800T A3 node (16 × 64 GB). The patch is 新增-only : - tests/e2e/cases/models/configs/Kimi/Kimi-K2.6-w4a8-MRV-A3.yaml — two cases that share every argument and dif
- [Issue #22525](https://github.com/vllm-project/vllm-ascend/issues/22525) 进行中
  - 中文：[Bug][Precision] Kimi-K2.6 W4A8：贪婪解码在相同的请求中不可重现，与推测性解码无关
  - 原文：[Bug][Precision] Kimi-K2.6 W4A8: greedy decoding is not reproducible across identical requests, independent of speculative decoding
  - 说明：Describe the bug 同一台机器、同一镜像、同一配置， temperature=0 、 seed=1234 、关闭前缀缓存： 1. 跨进程 ：同一 runner 重启两次后，同一 prompt 的 greedy 输出在 token 级不一致； 2. 同进程 ：在 同一个服务 里把同一 prompt 连发 3–5 次，同样不一致。 配对 最大 \ Δlogprob\ 平均 首分歧位置（5 个 prompt） --- --- --- --- A1 vs A2（都是 M
- [Issue #22524](https://github.com/vllm-project/vllm-ascend/issues/22524) 进行中
  - 中文：[Bug][MRV2] Kimi-K2.6 W4A8：MRV2 上的短提示 TTFT +52~82 ms，定位到预填充步骤
  - 原文：[Bug][MRV2] Kimi-K2.6 W4A8: short-prompt TTFT +52~82 ms on MRV2, localized to the prefill step
  - 说明：Describe the bug 在 16 die A3 单机上，同一套服务配置（TP8/DP2/EP16、FULL 解码 ONLY、DFlash n=7）对比 VLLM USE V2 MODEL RUNNER=0/1 ：MRV2 在 短 prompt（137 tokens） 的首 token 延迟稳定更高， bs1/128 +14.9% / +12.2%、bs4/128 +19.4% / +21.9%、bs8/128 +17.4% / +12.6% （两套臂序各一组

#### 2026-11-14

- [Issue #21894](https://github.com/vllm-project/vllm-ascend/issues/21894) 进行中
  - 中文：[Bug] Intermittent duplicated JSON braces with identical greedy requests on Kimi-K2.6 / A3
  - 原文：[Bug]: Intermittent duplicated JSON braces with identical greedy requests on Kimi-K2.6 / A3

#### 2026-11-13

- [PR #21810](https://github.com/vllm-project/vllm-ascend/pull/21810) 已合并
  - 中文：[Doc] 修复 nonexistent release tags in Kimi-K2.6 tutorial
  - 原文：[Doc] Fix nonexistent release tags in Kimi-K2.6 tutorial
  - 说明：docs/source/tutorials/models/Kimi-K2.6.md references release tags that do not exist in this repository: - "Kimi-K2.6 was first supported in vLLM-Ascend v0.20.0rc1" - there is no v0.20.0rc1 tag ( git tag -l "v0.20 " returns only v0.20.2rc1 )
- [Issue #21644](https://github.com/vllm-project/vllm-ascend/issues/21644) 已关闭
  - 中文：夜间 Daily test failure on 2026-11-12 08:00 - please check
  - 原文：Nightly Daily test failure on 2026-11-12 08:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 08:00 on 2026-11-12. Failed on: Kimi-K2.6-w4a8-A3 Failed 测试用例: - test single node — AssertionError: some aisbench cases failed, info were shown above. Failed run(s): Merged P

#### 2026-11-12

- [Issue #21515](https://github.com/vllm-project/vllm-ascend/issues/21515) 已关闭
  - 中文：夜间 Daily test failure on 2026-11-11 08:00 - please check
  - 原文：Nightly Daily test failure on 2026-11-11 08:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 08:00 on 2026-11-11. Failed on: DeepSeek-V4-Flash-W8A8-A3, Kimi-K2.6-w4a8-A3, MiniMax-M3-BF16-A3 Failed 测试用例: - test single node — AssertionError: some aisbench cases failed,
- [Issue #21161](https://github.com/vllm-project/vllm-ascend/issues/21161) 已关闭
  - 中文：夜间 Daily test failure on 2026-11-06 12:00 - please check
  - 原文：Nightly Daily test failure on 2026-11-06 12:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 12:00 on 2026-11-06. Failed on: Kimi-K2.6-w4a8-A3, MiniMax-M3-BF16-A3 Failed 测试用例: - test single node — RuntimeError: Server at 0.0.0.0 exited unexpectedly. Failed run(s): Me
- [Issue #19939](https://github.com/vllm-project/vllm-ascend/issues/19939) 已关闭
  - 中文：夜间 Daily test failure on 2026-10-27 08:00 - please check
  - 原文：Nightly Daily test failure on 2026-10-27 08:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 08:00 on 2026-10-27. Failed on: Kimi-K2.6-w4a8-A3, MiniMax-M3-BF16-A3 Failed 测试用例: - test single node — AssertionError: some aisbench cases failed, info were shown above. Fai
- [Issue #18833](https://github.com/vllm-project/vllm-ascend/issues/18833) 已关闭
  - 中文：夜间 Daily test failure on 2026-10-15 12:00 - please check
  - 原文：Nightly Daily test failure on 2026-10-15 12:00 - please check
  - 说明：The 夜间 Daily test for vllm-ascend reported failures at 12:00 on 2026-10-15. Failed on: a3-2 card-(part 5-5), Kimi-K2.6-w4a8-A3, MiniMax-M3-BF16-A3 Failed 测试用例: - test hccl 权重 transfer transaction — AssertionError: qwen3.5-35b

## MiniMax

### MiniMax-M2.7

#### 2026-12-02

- [PR #22801](https://github.com/vllm-project/vllm-ascend/pull/22801) 已合并
  - 中文：[Doc][方案] 添加 MiniMax-M2.7 Ascend A3 部署方案
  - 原文：[Doc][Recipe] Add MiniMax-M2.7 Ascend A3 deployment recipe
  - 说明：Summary 新增 an explicit Atlas A3 W8A8 QuaRot / Python variant to the MiniMax-M2.7 recipe. The generated A3 commands cover the single-node short-context 配置. The Guide also records the 修复 single-node long-context and two-node 1P

### MiniMax-M2.5

#### 2026-12-01

- [Issue #7159](https://github.com/vllm-project/vllm-ascend/issues/7159) 已关闭
  - 中文：[Bug] Multi node MiniMax-M2.5
  - 原文：[Bug]: Multi node MiniMax-M2.5

### MiniMax-M2

#### 2026-11-24

- [PR #23120](https://github.com/vllm-project/vllm-ascend/pull/23120) 进行中
  - 中文：[BugFix][310P] Resolve MiniMax-M2 ModelSlim MoE prefixes
  - 说明：MiniMax-M2 ModelSlim MoE 元数据 can use either the 检查点's block 稀疏 moe namespace or the mlp namespace produced by a vLLM 权重 mapper. The 310P loader could raise a KeyError when the 运行时 前缀 used mlp and the 元数据 use

#### 2026-11-19

- [PR #22056](https://github.com/vllm-project/vllm-ascend/pull/22056) 已合并
  - 中文：[Refactor][补丁] 删除过时的 MiniMax-M2 配置补丁
  - 原文：[Refactor][Patch] Remove obsolete MiniMax-M2 config patches
  - 说明：Supersedes 16569. The commit is co-authored by @AceCoder0 (original author). 移除 vllm ascend/patch/platform/patch minimax m2 配置.py entirely. The file contained two 配置-time monkey-patches that are obsolete on current main: 1. Mode

## Gemma

### Gemma4

#### 2026-12-01

- [PR #24164](https://github.com/vllm-project/vllm-ascend/pull/24164) 进行中
  - 中文：[BugFix][Quantization] Accept bare Q/K 元数据 for replicated V shards
  - 原文：[BugFix][Quantization] Accept bare Q/K metadata for replicated V shards
  - 说明：ModelSlim now checks whether a Gemma4 full-注意力 layer actually reuses K as V before allowing it to omit the v proj entry. The check uses the text 配置's 注意力 k eq v flag and the layer's 注意力 type. In those layers, the exist

#### 2026-11-28

- [PR #23712](https://github.com/vllm-project/vllm-ascend/pull/23712) 进行中
  - 中文：test：添加 Gemma4 E2B/E4B 多模态覆盖范围和文档
  - 原文：test: add Gemma4 E2B/E4B multimodal coverage and documentation
  - 说明：背景 Gemma4 E2B/E4B 包含 256/512 head dimension 和 KV 缓存 层间共享路径。主线已通过 23008 引入 共享-KV 首次 预填充 的生产修复。本 PR 补齐任务 10663 的测试配置、E2E 覆盖、部署文档和验证 Skill。 改动内容 - 增加 E2B/E4B 真实 检查点 的 E2E 配置： - tests/e2e/models/configs/gemma-4-E2B-it.yaml - t

#### 2026-11-27

- [Issue #21972](https://github.com/vllm-project/vllm-ascend/issues/21972) 已关闭
  - 中文：[Bug][上游]：test_mtp 用例失败：tests/v1/e2e/spec_decode/mtp/gemma4/test_mtp.py
  - 原文：[Bug][Upstream]: test_mtp case failed: tests/v1/e2e/spec_decode/mtp/gemma4/test_mtp.py

#### 2026-11-26

- [PR #23125](https://github.com/vllm-project/vllm-ascend/pull/23125) 已合并
  - 中文：[注意][Feature] Gemma4 512-dim MTP（v0.32.0rc）的分页验证
  - 原文：[Attention][Feature] B1 paged verify for Gemma4 512-dim MTP (v0.32.0rc)
  - 说明：Summary Backport the B1 paged-verify backend from 20125 onto releases/v0.32.0rc , and fold in the design changes settled during the 22275 review. On A2/A3, the Gemma4 MTP verify step runs k+1 queries per request on head dim=512 global-atten
- [PR #23287](https://github.com/vllm-project/vllm-ascend/pull/23287) 已关闭
  - 中文：[BugFix][模型] 支持 Gemma4 E2B/E4B 共享 KV 多模态预填充
  - 原文：[BugFix][Model] Support Gemma4 E2B/E4B shared-KV multimodal prefill

#### 2026-11-18

- [PR #22275](https://github.com/vllm-project/vllm-ascend/pull/22275) 进行中
  - 中文：[Feature][注意] 为 Gemma4 512 维 MTP 验证添加 B1 分页验证
  - 原文：[Feature][Attention] Add B1 paged verify for Gemma4 512-dim MTP verify
  - 说明：This is a rebased and adapted continuation of 20125 on current main, where Model Runner V1 has been 移除. The Gemma4 target runs its MTP verify step with k+1 queries per request on head dim=512 global-注意力 layers. On A2/A3, FIA TND

#### 2026-11-16

- [PR #10364](https://github.com/vllm-project/vllm-ascend/pull/10364) 已关闭
  - 中文：[Feature][Gemma4][A5] 支持 Gemma4 for A5 Device
  - 原文：[Feature][Gemma4][A5]: Support Gemma4 for A5 Device
  - 说明：vLLM version: v0.22.1 - vLLM main:

#### 2026-11-10

- [PR #9222](https://github.com/vllm-project/vllm-ascend/pull/9222) 已关闭
  - 中文：[Feature][Attention][Kernel] 支持 Gemma4 inference on Ascend
  - 原文：[Feature][Attention][Kernel] Support Gemma4 inference on Ascend
  - 说明：[Feature][Attention][Kernel] 支持 Gemma4 large-head and KV-sharing inference on Ascend What This PR Does This PR fixes Gemma4 inference failures on vLLM-Ascend without changing vLLM core. Main changes: - 新增 Ascend 注意力 fallback for

## Step

### Step3

#### 2026-11-19

- [PR #22232](https://github.com/vllm-project/vllm-ascend/pull/22232) 已关闭
  - 中文：[Test] 夜间test，用于step3p7 DTS
  - 原文：[Test] Nightly test for step3p7 DTS
  - 说明：夜间 test for step3p7 DTS. DTS2026111744184 No. 夜间 test. - vLLM main:

#### 2026-11-17

- [PR #22100](https://github.com/vllm-project/vllm-ascend/pull/22100) 已合并
  - 中文：[CI][Misc] Modify cudagraph_mode for step3p7 夜间
  - 原文：[CI][Misc] Modify cudagraph_mode for step3p7 nightly
  - 说明：Setting cudagraph mode to FULL AND PIECEWISE causes a clear 预填充 回退 for long inputs. For step3p7 the 预填充 chunk is on the order of 16k tokens, far above the cudagraph capture limit (288), so 预填充 is never replayed from a ca

#### 2026-11-10

- [PR #21386](https://github.com/vllm-project/vllm-ascend/pull/21386) 已合并
  - 中文：[BugFix] 对齐 Step3.5 注意力 initialization with vLLM 0.33
  - 原文：[BugFix] Align Step3.5 attention initialization with vLLM 0.33
  - 说明：修复 Step3.5/Step3.7 model initialization after the vLLM 0.33 upgrade. The Ascend decoder patch still passes 移除 arguments such as rope theta to Step3p5Attention , which now takes per-layer rope parameters and use rope . - Reuse upstream

## Bailing

### Bailing

#### 2026-11-27

- [PR #23552](https://github.com/vllm-project/vllm-ascend/pull/23552) 进行中
  - 中文：[Feature][型号] A3 支持凌拜灵 MoE V3 混合 KDA 和 MLA
  - 原文：[Feature][Model] Support Ling BailingMoE V3 hybrid KDA and MLA on A3
  - 说明：启用 the BailingMoeV3ForCausalLM (Ling) hybrid KDA and MLA inference path on Ascend A3. The upstream model supplies projections, 检查点 加载, output gating and an 注意力 自定义算子. The Ascend layer implements that op's worker ca

#### 2026-11-17

- [Issue #8677](https://github.com/vllm-project/vllm-ascend/issues/8677) 已关闭
  - 中文：[Misc] Technical Debt - 移除 temporary patches of bailing model
  - 原文：[Misc]: Technical Debt - Remove temporary patches of bailing model
  - 说明：Anything you want to discuss about vllm on ascend. Summary This issue tracks the technical debt created by temporary patches implemented in our vllm-ascend integration PR for the Bailing 2.6 model. These patches were 新增 as emergency work

## 其他

### InternVL

#### 2026-12-03

- [Issue #2064](https://github.com/vllm-project/vllm-ascend/issues/2064) 已关闭
  - 中文：[Bug] OpenGVLab/InternVL3-9B failed to start in graph and eager 模式
  - 原文：[Bug]: OpenGVLab/InternVL3-9B failed to start in graph and eager mode

#### 2026-12-02

- [PR #22803](https://github.com/vllm-project/vllm-ascend/pull/22803) 已合并
  - 中文：[Doc][配方] 添加 InternVL3.5 38B 和 241B-A28B Ascend A3 部署配方
  - 原文：[Doc][Recipe] Add InternVL3.5 38B and 241B-A28B Ascend A3 deployment recipe
  - 说明：Summary 新增 separate Atlas A3 W8A8 recipes for InternVL3.5 38B and 241B-A28B. The existing notes link to the 修复 Guide's image request. The 38B Guide uses four logical devices and port 2002. The 241B Guide uses eight logical devices and p

### Llama

#### 2026-11-17

- [PR #22114](https://github.com/vllm-project/vllm-ascend/pull/22114) 进行中
  - 中文：[Doc][模型] 添加 Llama-3.2-3B-Instruct 教程和支持矩阵条目
  - 原文：[Doc][Model] Add Llama-3.2-3B-Instruct tutorial and support matrix entry
  - 说明：This PR adds a deployment tutorial for Llama-3.2-3B-Instruct and adds the model to the 支持 matrix. There is no model code here, and that is intentional. The model is a plain LlamaForCausalLM, vLLM already ships it, and vllm-ascend does

## 平台与通用

### 平台与通用

#### 2026-12-03

- [PR #23401](https://github.com/vllm-project/vllm-ascend/pull/23401) 已合并
  - 中文：[Performance] Unify GDN preparation with adaptive row tiling
  - 说明：Warmup descriptor registration cleanup The layout eligibility check and final projection descriptor construction now live directly in AscendGDNAttentionMetadataBuilder. init , beside register gdn prepare warmup . The standalone gdn prepare
- [PR #24311](https://github.com/vllm-project/vllm-ascend/pull/24311) 已合并
  - 中文：[BugFix][RFork] 修复 MLA 权重 transfer with strided projections
  - 原文：[BugFix][RFork] Fix MLA weight transfer with strided projections
  - 说明：MLA post-load processing can leave the layer's W UV and W UK T as strided views into kv b proj . For example, RFork rejected a W UV of shape (4, 512, 128) and stride (131072, 1, 512) , then fell back to the default loader. The RFork loader
- [PR #24445](https://github.com/vllm-project/vllm-ascend/pull/24445) 已合并
  - 中文：[BugFix][xlite] Stop using kv_cache_compat LegacyMambaSpec
  - 说明：After the main2main 更新 ( 23156), vLLM exposes native KVCacheGroup and MambaSpec APIs ( distinct specs , manager 配置.params ) instead of the legacy single KV 缓存 spec . The xlite hybrid path still used KV 缓存 compat.LegacyMambaSpe
- [Issue #24489](https://github.com/vllm-project/vllm-ascend/issues/24489) 进行中
  - 中文：[Bug] Step-3.7-Flash W8A8 MXFP8 MTP startup failure on A5 (v0.34.0rc1)
  - 原文：[Bug]: Step-3.7-Flash W8A8 MXFP8 MTP startup failure on A5 (v0.34.0rc1)
  - 说明：Step-3.7-Flash W8A8 MXFP8 + MTP ( Eco-Tech/Step-3.7-Flash-w8a8-mxfp8 ) still has startup problems when directly running on v0.34.0rc1 on Ascend A5. The supporting 夜间-A5 job fails during engine initialization and never reaches a healthy
- [Issue #24487](https://github.com/vllm-project/vllm-ascend/issues/24487) 进行中
  - 中文：[Bug] QLI candidate source emits invalid block IDs on 36-core Ascend 950DT, causing QSLI VEC UB 341 (507015)
  - 原文：[Bug]: QLI candidate source emits invalid block IDs on 36-core Ascend 950DT, causing QSLI VEC UB 341 (507015)
  - 说明：QLI leaves candidate rows unwritten on 36-core Ascend 950DT because four scratch tensor views are hard-coded to 64 slots , while allocation and scheduling 支持 72 slots. This reproduces in eager 模式. Stale positive candidate IDs can sub
- [Issue #24476](https://github.com/vllm-project/vllm-ascend/issues/24476) 进行中
  - 中文：[RFC] KV 缓存 Pool Roadmap — Layerwise PD and 共享 D2RH Pool
  - 原文：[RFC]: KV Cache Pool Roadmap — Layerwise PD and Shared D2RH Pool
  - 说明：Motivation. KV 缓存 池化 and PD disaggregation already have layerwise paths in vLLM Ascend, but they still use separate KV handoff and 缓存 lifecycles. The current D2RH connector stages KV in a selected 解码 instance's local Host mem
- [Issue #15052](https://github.com/vllm-project/vllm-ascend/issues/15052) 已关闭
  - 中文：[Feature] model-支持 GLM-5.3-Flash
  - 原文：[Feature]: model-support GLM-5.3-Flash
  - 说明：支持 Alternatives No response Additional context No response
- [Issue #24463](https://github.com/vllm-project/vllm-ascend/issues/24463) 进行中
  - 中文：[RFC] Batch static 内核 compilation across capture shapes and local workers
  - 原文：[RFC]: Batch static kernel compilation across capture shapes and local workers
  - 说明：Motivation. Static 内核 preparation can contribute substantially to startup latency when a model captures many shapes. Preparing 内核 separately for each shape divides compilation work into small rounds and can repeat compiler startup,
- [PR #23661](https://github.com/vllm-project/vllm-ascend/pull/23661) 已合并
  - 中文：[Refactor][BugFix] Use upstream hook for routed-experts capture
  - 说明：Supersedes closed 20765 now that vllm-project/vllm 64689 has merged. AscendMoERunner provides the upstream 恢复 routed experts rows(topk ids, ctx) hook. Upstream continues to own capture() , buffer writes, microbatch offsets, snapshots a
- [PR #24369](https://github.com/vllm-project/vllm-ascend/pull/24369) 已合并
  - 中文：[v0.34.0][Doc][Misc] Prepare v0.34.0rc1 release
  - 说明：Prepare v0.34.0rc1 release information on releases/v0.34.0 (synced from 23583), aligned with upstream vLLM v0.34.0. - 新增 v0.34.0rc1 release notes for DeepSeek-V4.1-Flash and Kimi-K3.1-Pro in docs/source/user guide/release notes.md , coveri
- [PR #23836](https://github.com/vllm-project/vllm-ascend/pull/23836) 已合并
  - 中文：[BugFix] 重命名 sparse_flash_mla to sparse_flash_mla_vllm
  - 原文：[BugFix] Rename sparse_flash_mla to sparse_flash_mla_vllm
  - 说明：重命名 the bundled 稀疏 Flash MLA CANN operator to 稀疏 flash mla vllm / SparseFlashMlaVllm on main so its ACLNN symbols do not collide with CANN's implementation. 更新 the host and 内核 registrations, package selection, adapter dis
- [PR #24388](https://github.com/vllm-project/vllm-ascend/pull/24388) 已合并
  - 中文：[Revert][BugFix][SpecDecode] Revert " Fail fast on defective QuaRot target 权重 missing the rotation map" (#24023)
  - 原文：[Revert] Revert "[BugFix][SpecDecode] Fail fast on defective QuaRot target weights missing the rotation map" (#24023)
  - 说明：Revert of PR 24023 (merged onto main ). Original PR: 24023 Original author: @lcz479 合并 commit: 43fd43d18185e4b503c0081f83a33b02e80874af --- This PR has two commits: the first reverts 23439; the second re-applies a gated fail-fast on the
- [PR #24094](https://github.com/vllm-project/vllm-ascend/pull/24094) 已合并
  - 中文：feat: squash frozen 0.32 release with minimal replay compatibility
  - 说明：Integrate the 62 release commits after content base 21609b11e through 59ac83a4ba1b483dc8b3db2d10ec7ba3141cded4 (2026-11-30 19:18:53 +0800). Keep one commit directly above rfc/vllm cann 75a4bb73e. Preserve the RFC's MXFP compatibility module
- [PR #24131](https://github.com/vllm-project/vllm-ascend/pull/24131) 已合并
  - 中文：[BugFix][v0.34.0] Use MAPPED-only host UVA registration for Engram and PLE
  - 说明：Port the host-UVA registration 修复 from 23529 to releases/v0.34.0 . The main-branch PR is still open; this is its release-branch counterpart. Engram and PLE CPU 卸载 can fail at startup with aclrtHostRegisterV2 error 107000 on affected n
- [PR #22054](https://github.com/vllm-project/vllm-ascend/pull/22054) 已合并
  - 中文：[Feature][Observability] 新增 序列 parallel padding and MoE comm selection metrics
  - 原文：[Feature][Observability] Add sequence parallel padding and MoE comm selection metrics
  - 说明：Adds two detail metrics that explain MoE forward cost on ModelRunner V2: - parallel:sp padding ratio - allocated tokens over real tokens in sp padding mask , i.e. how much 序列-parallel padding each model forward pays for. - parallel:mo
- [Issue #24386](https://github.com/vllm-project/vllm-ascend/issues/24386) 进行中
  - 中文：[RFC] 对齐 MRV2 initialization and ReplaySSM page trackers with vLLM #65510
  - 原文：[RFC]: Align MRV2 initialization and ReplaySSM page trackers with vLLM #65510
  - 说明：Motivation. Track the Ascend main-to-main compatibility changes 必填 by vLLM 65510, which moves ReplaySSM ring trackers into each Mamba page and reorders the Mamba2 rings. Parent tracking RFC is 19120. Broader Mamba2 ReplaySSM feature w
- [Issue #24382](https://github.com/vllm-project/vllm-ascend/issues/24382) 已关闭
  - 中文：.
- [Issue #24383](https://github.com/vllm-project/vllm-ascend/issues/24383) 进行中
  - 中文：[RFC] Preserve target-only tokens in Ascend narrow-draft rejection sampling
  - 原文：[RFC]: Preserve target-only tokens in Ascend narrow-draft rejection sampling
  - 说明：Motivation. Adapt upstream vLLM 61152 so Ascend verification and resampling preserve target-only tokens when draft logits have a narrower vocabulary. Parent tracking RFC is 19120. At Ascend main 18a3175db5d543ae4a9095ecbc8c8dde4e49d64b with
- [PR #23541](https://github.com/vllm-project/vllm-ascend/pull/23541) 已合并
  - 中文：[Refactor]：移除多余的DCP等级映射和月饼V2版本检查
  - 原文：[Refactor]: Remove redundant DCP rank maps and the Mooncake V2 version check
  - 说明：This PR depends on 23156 . Both vLLM v0.34.0 and the 更新 main pin order each DCP group by ascending global rank, matching the order of HCCL AllGather output. MLA and SFA can therefore use the DCP rank directly to locate gathered KV bloc
- [PR #24337](https://github.com/vllm-project/vllm-ascend/pull/24337) 已合并
  - 中文：[BugFix][KVTransfer] 恢复 共享 registration and prepare staging within SFA
  - 原文：[BugFix][KVTransfer] Restore shared registration and prepare staging within SFA
  - 说明：修复 the ordinary MooncakeConnectorV2/AscendStore startup 回退 from 19212 while preserving SFA KV 卸载 and its initialization-time staging registration. The 共享 GlobalTE.register buffer() method is 恢复 to its pre- 19212 firs

#### 2026-12-02

- [PR #23529](https://github.com/vllm-project/vllm-ascend/pull/23529) 已合并
  - 中文：[BugFix] Drop redundant ACL_HOST_REG_PINNED in STANDARD host_register_flags
  - 说明：aclrtHostRegisterV2 returns rc=107000 ( ACL ERROR RT PARAM INVALID ) on newer HDK runtimes when the flags include ACL HOST REG PINNED . On A2 (910B) with driver 26.2 / CANN 9.2.0 and on the 26.3rc HDK reported in 24015, that rejection fails
- [PR #23833](https://github.com/vllm-project/vllm-ascend/pull/23833) 已合并
  - 中文：[Performance][KV Pool] Decouple AscendStore layerwise prefetch and save scheduling
  - 说明：AscendStore layerwise KV prefetch and layer-end PUT submission use separate synchronization boundaries, with explicit protection before reusing HBM buffers. - Release future-layer GET prefetch after the current layer's load is ready. Keep t
- [PR #24207](https://github.com/vllm-project/vllm-ascend/pull/24207) 已合并
  - 中文：[BugFix] Drop uniform DP hints for eager MTP dummy runs
  - 说明：When a DP rank goes idle with an eager MTP drafter, it can reuse the target's uniform query-length hint for a dummy batch with a different local query layout. This can trigger the DP synchronization assertion after active requests have drai
- [PR #23802](https://github.com/vllm-project/vllm-ascend/pull/23802) 已合并
  - 中文：[BugFix][Observability] 修复 request attribution and missing draft KV in 运行时 Guard dumps
  - 原文：[BugFix][Observability] Fix request attribution and missing draft KV in Runtime Guard dumps
  - 说明：A delayed 运行时 Guard alert can outlive the batch row where it was detected. A dump for request A could then contain request B's prompt, generated tokens and KV pages while both the JSON and the tensor shard still identified A. Separately
- [PR #22545](https://github.com/vllm-project/vllm-ascend/pull/22545) 已合并
  - 中文：[BugFix][Worker] Preserve measured non-KV 显存 when sizing the KV 缓存
  - 原文：[BugFix][Worker] Preserve measured non-KV memory when sizing the KV cache
  - 说明：Fixes 22448. Related upstream work: - Upstream accounting basis: vllm-project/vllm 49208 (merged), which addressed vllm-project/vllm 37096. - 37096 concerned CUDA/CuMem 显存 accounting. This PR applies the upstream Core-measured non-KV ac
- [PR #24239](https://github.com/vllm-project/vllm-ascend/pull/24239) 已合并
  - 中文：[BugFix][MoE] Guard W8A8/W4A8 共享-expert SwiGLU fusion on unaligned TP widths
  - 原文：[BugFix][MoE] Guard W8A8/W4A8 shared-expert SwiGLU fusion on unaligned TP widths
  - 说明：服务 W8A8/W4A8 MoE models on Ascend A2/A3 crashes during warmup when the TP-sharded 共享-expert gate up width ( 2 moe intermediate size / tp ) is not a multiple of 64 (or < 128 ). For example, GLM-4.6V W8A8 ( moe intermediate size = 14
- [PR #24226](https://github.com/vllm-project/vllm-ascend/pull/24226) 已合并
  - 中文：[BugFix] 恢复 AISBench benchmark summaries in 夜间 console logs
  - 原文：[BugFix] Restore AISBench benchmark summaries in nightly console logs
  - 说明：After 22904, AisbenchRunner. wait for task() reads the complete per-run log but prints only the result-path marker. 夜间 console output therefore omits AISBench progress messages and 精度/performance summaries even though they remain
- [PR #24023](https://github.com/vllm-project/vllm-ascend/pull/24023) 已合并
  - 中文：[BugFix][SpecDecode] Fail fast on defective QuaRot target 权重 missing the rotation map
  - 原文：[BugFix][SpecDecode] Fail fast on defective QuaRot target weights missing the rotation map
  - 说明：This PR has two commits: the first reverts 23439; the second re-applies a gated fail-fast on the pre- 23439 base. 23439's fallback guessed a rotation matrix from a conventional file. This PR reports the defective 检查点 directly, but on
- [PR #23495](https://github.com/vllm-project/vllm-ascend/pull/23495) 已合并
  - 中文：[Feature][HiSparse] 支持 Mooncake V2 layerwise Push from offloaded 预填充 to HiSparse 解码
  - 原文：[Feature][HiSparse] Support Mooncake V2 layerwise Push from offloaded Prefill to HiSparse Decode
  - 说明：This change uses the MemFabric and HiSparse Host 显存 支持 merged in 22109 ( bd6c06fc ). The Files changed tab shows the layerwise Push changes against main . A 预填充 instance doing layerwise AscendStore 卸载 needs to send both re
- [PR #24329](https://github.com/vllm-project/vllm-ascend/pull/24329) 已合并
  - 中文：[Revert][v0.34.0][BugFix][EPLB] Revert " Record MRv2 expert load group-wide on non-AllGather paths" (#23178)
  - 原文：[Revert][v0.34.0] Revert "[BugFix][EPLB] Record MRv2 expert load group-wide on non-AllGather paths" (#23178)
  - 说明：Revert of PR 23178 (cherry-picked onto releases/v0.34.0 as eb730e74f ). Original PR: 23178 Original author: @xiayingqing Cherry-pick commit: eb730e74f93dbba77af1bbd8a6280ad89310a3b9 Reference (main revert): 24257 --- PR 23178 broke a collec
- [PR #24067](https://github.com/vllm-project/vllm-ascend/pull/24067) 已合并
  - 中文：[Performance][A5] Release redundant 共享专家 权重 after MegaMoe fusion
  - 原文：[Performance][A5] Release redundant shared expert weights after MegaMoe fusion
  - 说明：On Ascend A5, standalone 共享-expert gate up proj and down proj linears hold (out, in) 权重 (as well as mxfp8 权重 buf and mxfp8 scale buf on the MXFP8 path), while AscendSharedExperts. collect megamoe 共享 权重() builds newly al
- [Issue #24321](https://github.com/vllm-project/vllm-ascend/issues/24321) 进行中
  - 中文：[RFC] Long-Context Feature Roadmap Q4 2026
  - 原文：[RFC]: Long-Context Feature Roadmap Q4 2026
  - 说明：Motivation. This roadmap tracks Q4 2026 work on long-context inference in vLLM Ascend, covering 预填充 Context Parallelism (PCP), 解码 Context Parallelism (DCP), and KV Pipeline Parallelism (KVPP). It follows the Q3 roadmap ( 14582). Pro
- [PR #24206](https://github.com/vllm-project/vllm-ascend/pull/24206) 已合并
  - 中文：[BugFix][v0.34.0][EPLB] Load GLM-5.3-Flash redundant expert 权重 for EPLB
  - 原文：[BugFix][v0.34.0][EPLB] Load GLM-5.3-Flash redundant expert weights for EPLB
  - 说明：Backport of 23459 to releases/v0.34.0. 修复 GLM-5.3-Flash redundant expert 权重 加载 for EPLB and MTP by making both the target and draft loaders cover the allocated redundant physical expert slots and 遵循 权重 loader(..., return su
- [PR #23353](https://github.com/vllm-project/vllm-ascend/pull/23353) 已合并
  - 中文：[BugFix] Preserve multistream 重叠 with SuperKernel 启用
  - 原文：[BugFix] Preserve multistream overlap with SuperKernel enabled
  - 说明：Exclude 切换-controlled multistream regions from SuperKernel during capture. Preserve multistream 重叠 in the 索引器 and 共享专家 paths when SuperKernel is 启用. Fixes 24146 It ma
- [PR #22033](https://github.com/vllm-project/vllm-ascend/pull/22033) 已合并
  - 中文：[BugFix][Observability] spec_acceptance: ignore padded width for draft_len
  - 说明：Fallback draft len = len(sampled)-1 counted adaptive -1 pads as drafts and understated acceptance rate. Prefer num draft tokens per req / prev num draft len , else strip pads from already-normalized ids. Fixes 22027. Does this PR introduce
- [PR #24185](https://github.com/vllm-project/vllm-ascend/pull/24185) 已合并
  - 中文：[BugFix][v0.34.0][KV Pool] Skip unowned layers in Memcache KVPP transfers
  - 说明：Backports 23565 to releases/v0.34.0 . With KVPP and layerwise Memcache 池化 启用, each 预填充 上下文并行 rank executes every layer in its pipeline stage but registers storage only for its own layers. For example, PP0/PCP0 regis
- [PR #24273](https://github.com/vllm-project/vllm-ascend/pull/24273) 已合并
  - 中文：[BugFix] 修复 FP8 索引器 缓存 dispatch test expectations
  - 原文：[BugFix] Fix FP8 indexer cache dispatch test expectations
  - 说明：Forward-port of 24199, already merged into releases/v0.34.0 . The main-branch 索引器 缓存 test still expects two generic scatter calls for page-strided FP8 keys with FP32 scales. Production write 缓存 instead selects one 融合 Triton sto
- [Issue #24284](https://github.com/vllm-project/vllm-ascend/issues/24284) 进行中
  - 中文：[RFC] 移除 host-tiling dependencies from MRV2 context-parallel 投机解码
  - 原文：[RFC]: Remove host-tiling dependencies from MRV2 context-parallel speculative decoding
  - 说明：Motivation. This is a context-parallelism work item under the MRV2 投机-解码 refactor in 24277. It follows the 融合 multi-step 解码 work in 16057 and uses the device-side backend coverage tracked in 19523. The current draft pa
- [PR #24256](https://github.com/vllm-project/vllm-ascend/pull/24256) 已合并
  - 中文：[BugFix][v0.34.0] Allow GLM RecoverSSM with aligned AscendStore 解码
  - 原文：[BugFix][v0.34.0] Allow GLM RecoverSSM with aligned AscendStore Decode
  - 说明：Backports 24155 to releases/v0.34.0 after 24152 恢复 the old GLM RecoverSSM 缓存-mode check. Hybrid AscendStore can select 对齐 on 解码 with local 前缀缓存 disabled. Use the layout chosen during Mamba 缓存 initialization and
- [PR #24279](https://github.com/vllm-project/vllm-ascend/pull/24279) 进行中
  - 中文：[Feature] 新增 dskv4 索引器 mxfp4
  - 原文：[Feature] add dskv4 indexer mxfp4
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque

#### 2026-12-01

- [PR #23945](https://github.com/vllm-project/vllm-ascend/pull/23945) 已合并
  - 中文：[BugFix][KV Offload] Forward the request's real blocks to every MultiConnector child
  - 说明：AscendMultiConnector.更新 state after alloc() forwarded blocks.new empty() to every child connector that was not the chosen one. That is the pre-vllm-project/vllm 46865 upstream behaviour, and it silently disables the upstream block-reuse
- [PR #24152](https://github.com/vllm-project/vllm-ascend/pull/24152) 已合并
  - 中文：[Feature] Revert " 支持 MemCache layerwise for GLM-5.3 DFlash2 and MTP under FULL graphs"
  - 原文：Revert "[Feature] Support MemCache layerwise for GLM-5.3 DFlash2 and MTP under FULL graphs"
  - 说明：Reverts vllm-project/vllm-ascend 23463. - vLLM main:
- [PR #24101](https://github.com/vllm-project/vllm-ascend/pull/24101) 已合并
  - 中文：[Community] 更新 RecoverSSM and 投机解码 CODEOWNERS
  - 原文：[Community] Update RecoverSSM and speculative decoding CODEOWNERS
  - 说明：List drslark, chenxi-hh, ShyRa1n, and Biuapha as co-owners for 38 RecoverSSM paths across KDA and GDN. This covers implementation, model integration, 配置, patches, documentation, and tests. 新增 drslark, slippersss, zhenwenqi2024,
- [PR #23525](https://github.com/vllm-project/vllm-ascend/pull/23525) 已合并
  - 中文：[Feature] 新增 A5 TileLang infrastructure
  - 原文：[Feature] Add A5 TileLang infrastructure
  - 说明：新增 TileLang infrastructure for 950PR&950DT Products: pin release wheels in A5 images and CI while preserving installed Torch and NumPy, expose lightweight HAS TILELANG detection, and reuse upstream VllmTileLangJitKernel with NPU device and
- [PR #22665](https://github.com/vllm-project/vllm-ascend/pull/22665) 已合并
  - 中文：[Feature] 支持 DiffusionGemma on Ascend
  - 原文：[Feature] Support DiffusionGemma on Ascend
  - 说明：启用 DiffusionGemma text generation from text or image inputs on Ascend 950DT through the standard vLLM 服务 API. The implementation reuses the upstream model, sampler and 调度器. The upstream structured diffusion server also suppor
- [Issue #24085](https://github.com/vllm-project/vllm-ascend/issues/24085) 进行中
  - 中文：[RFC] Test directory layout conventions for tests/ut and tests/e2e/pull_request
  - 原文：[RFC]: Test directory layout conventions for tests/ut and tests/e2e/pull_request
  - 说明：Measured cost ordering: drop card layer feature/card card/feature (current) . Option Cost Benefit --- --- --- Drop card dirs entirely Card count must move to a new 元数据 channel (markers need collection, which fails on CPU runners due to
- [Issue #24082](https://github.com/vllm-project/vllm-ascend/issues/24082) 进行中
  - 中文：[Bug] A2 4机pd分离 部署 deepseek4.1 vllm0.32设置engram_config不能完全关闭dp-share-显存
  - 原文：[Bug]: A2 4机pd分离 部署 deepseek4.1 vllm0.32设置engram_config不能完全关闭dp-share-memory
- [PR #23630](https://github.com/vllm-project/vllm-ascend/pull/23630) 已合并
  - 中文：[Feature] Automatically configure DCP KV 缓存 interleave for P/D and KV 池化
  - 原文：[Feature] Automatically configure DCP KV cache interleave for P/D and KV pooling
  - 说明：Automatically set the DCP KV 缓存 interleave size for P/D disaggregation and KV 池化, including MultiConnector . vLLM Ascend derives the value from the final KV 缓存 block size after global 缓存 grouping and uses it before workers ini
- [Issue #24070](https://github.com/vllm-project/vllm-ascend/issues/24070) 进行中
  - 中文：[Bug] file log sink is always on, shares the console level, and never deletes rotated segments
  - 原文：[Bug]: file log sink is always on, shares the console level, and never deletes rotated segments
- [PR #23091](https://github.com/vllm-project/vllm-ascend/pull/23091) 已合并
  - 中文：[Performance][KV Transfer] Use Mooncake batch_transfer_sync_*_arrays with legacy fallback
  - 说明：When Mooncake P2P workers execute batch transfer sync write or batch transfer sync read , converting vectorized NumPy uint64 descriptor arrays to Python lists via .tolist() adds pure-Python boxing overhead on every batch transfer. Mooncake
- [PR #23799](https://github.com/vllm-project/vllm-ascend/pull/23799) 已合并
  - 中文：[Feature][XLite] Size each xlite HCCL buffer from its collective payload
  - 说明：xlite creates one HCCL communicator per collective kind (TP / DP / EP), but the buffer size of all of them is still governed by the process-wide HCCL BUFFSIZE environment variable, which defaults to 200 MB. That default is sized for 预填充
- [PR #23643](https://github.com/vllm-project/vllm-ascend/pull/23643) 已合并
  - 中文：[BugFix] Materialize the 稀疏 AscendStore replay 检查点 during 预填充
  - 原文：[BugFix] Materialize the sparse AscendStore replay checkpoint during prefill
  - 说明：For 稀疏 index-kpool models using AscendStore with kv both , an ordinary 预填充 chunk can cross the last complete replay page before the 调度器 saves its recurrent state. End that chunk at the page boundary so the 检查点 is availa
- [Issue #24052](https://github.com/vllm-project/vllm-ascend/issues/24052) 进行中
  - 中文：[Bug] MoE LoRA with EP fails ACLGraph capture in AlltoAllV on Ascend A5
  - 原文：[Bug]: MoE LoRA with EP fails ACLGraph capture in AlltoAllV on Ascend A5
- [PR #22911](https://github.com/vllm-project/vllm-ascend/pull/22911) 已合并
  - 中文：[Feature][MoE] 融合 softmax and sigmoid gating with EPLB mapping
  - 原文：[Feature][MoE] Fuse softmax and sigmoid gating with EPLB mapping
  - 说明：With 专家并行 load balancing (EPLB), the router selects logical experts and maps their IDs to physical replicas. This PR extends the 融合 path from 21587 to eligible softmax and renormalized sigmoid routes. It computes top-k 权重
- [PR #23826](https://github.com/vllm-project/vllm-ascend/pull/23826) 已合并
  - 中文：[BugFix][Spec Decode] 遵循 the draft revision for GLM DSpARK
  - 原文：[BugFix][Spec Decode] Honor the draft revision for GLM DSpARK
  - 说明：The GLM MLA DSpARK compatibility shim rereads raw Speculators 元数据 to recover the original draft architecture. ModelConfig loads the draft from the configured revision, but the shim reads the default revision. If the two revisions adver
- [PR #23178](https://github.com/vllm-project/vllm-ascend/pull/23178) 已合并
  - 中文：[BugFix][EPLB] Record MRv2 expert load group-wide on non-AllGather paths
  - 说明：On the MC2, FusedMC2 and All2All MoE paths the operator reports how many tokens each local expert executed . That count covers the tokens every data-parallel rank sent, so it is complete only when every EP rank keeps its share. An idle DP r
- [PR #23800](https://github.com/vllm-project/vllm-ascend/pull/23800) 已合并
  - 中文：[BugFix][A2] Build quant_sparse_lightning_indexer_metadata for ascend910b
  - 说明：[Build][A2] PR: 新增 quant 稀疏 lightning 索引器 元数据 to ascend910b list Summary Build quant 稀疏 lightning 索引器 元数据 for A2 ( ascend910b ). It is currently only built for A3 ( ascend910 93 ), but DSV4.1 calls the correspondi
- [PR #24019](https://github.com/vllm-project/vllm-ascend/pull/24019) 进行中
  - 中文：[Feature][Engram] Share native MXFP8 tables across independent A5 services on main
  - 说明：Brings the A5 node-local MXFP8 Engram implementation from @walliampeace's 0.32 release PR 22528 to main , including the generation-guarded drain follow-up. Related to 22308. Two independently started services can attach to the same host-res
- [Issue #24015](https://github.com/vllm-project/vllm-ascend/issues/24015) 进行中
  - 中文：[Bug] hdk26.3rc版本aclrtHostRegisterV2不支持PINNED flag
  - 原文：[Bug]: hdk26.3rc版本aclrtHostRegisterV2不支持PINNED flag
- [Issue #24008](https://github.com/vllm-project/vllm-ascend/issues/24008) 进行中
  - 中文：[Bug][Quantization] Ascend 量化 methods re-create Parameter objects in process_weights_after_loading (vllm#62405)
  - 原文：[Bug]: [Quantization] Ascend quantization methods re-create Parameter objects in process_weights_after_loading (vllm#62405)

#### 2026-11-30

- [PR #23422](https://github.com/vllm-project/vllm-ascend/pull/23422) 已合并
  - 中文：[Feature][HiSparse] Stack AscendStore KV 池化 with PCP
  - 原文：[Feature][HiSparse] Stack AscendStore KV pooling with PCP
  - 说明：HiSparse can already reuse AscendStore (MemCache) 前缀 hits at 预填充 上下文并行 size=1 . This PR extends the same path to PCP 1, so every TP × PCP worker restores the Host Source and NPU 索引器 pages for its KV partition. The Cor
- [PR #19683](https://github.com/vllm-project/vllm-ascend/pull/19683) 已合并
  - 中文：[BugFix][KVTransfer] Serialize invalid KV block ID 更新 under the 共享 lock
  - 原文：[BugFix][KVTransfer] Serialize invalid KV block ID updates under the shared lock
  - 说明：Fixes 14150. KVPoolWorker. invalid block ids is 共享 (same set object, same Lock object) between the pool worker and the transfer threads. The worker records block IDs whose KV load failed, and the model runner drains them once per forwar
- [PR #23597](https://github.com/vllm-project/vllm-ascend/pull/23597) 已合并
  - 中文：[BugFix][Attention] Skip 注意力 dispatch on empty PCP ranks
  - 原文：[BugFix][Attention] Skip attention dispatch on empty PCP ranks
  - 说明：During PCP-sharded 解码, a rank can have no local query tokens while its query tensor still contains padding. For example, a one-token 解码 step with PCP=2 leaves one PCP shard with no local query. The 注意力 path previously still di
- [PR #23683](https://github.com/vllm-project/vllm-ascend/pull/23683) 已合并
  - 中文：[BugFix][HiSparse] Allow Host mirror 重叠 for padded 解码 batches
  - 原文：[BugFix][HiSparse] Allow Host mirror overlap for padded decode batches
  - 说明：ACL graph padding currently disables HiSparse Target Host mirror 重叠 even for pure 解码 batches. For example, a 解码 step with one real token padded to eight takes the regular connector finish path because the eligibility check requ
- [PR #23463](https://github.com/vllm-project/vllm-ascend/pull/23463) 已合并
  - 中文：[Feature] 支持 MemCache layerwise for GLM-5.3 DFlash2 and MTP under FULL graphs
  - 原文：[Feature] Support MemCache layerwise for GLM-5.3 DFlash2 and MTP under FULL graphs
  - 说明：Final CI status - PR head: 10fac0f76551606a75ccb9ebc1cf7f73e97d2d12 - Upstream base: a34371913c406dacec7f3c38e6e76921c4a8e666 - Run: - Result: Success . All 22 selected-test matrix jobs, both CPU UT matrices, the upstream selected test, and
- [PR #23439](https://github.com/vllm-project/vllm-ascend/pull/23439) 已合并
  - 中文：[BugFix][SpecDecode] Recover QuaRot draft alignment from a lost rotation-map entry for all draft families
  - 说明：A QuaRot target sets is rot used=true , but its quant model description.json may lack the optional.quarot.rotation map.global rotation entry. This is a batch defect of the exporting toolchain (msModelSlim multi-rank 合并 cleared the top-le
- [PR #23638](https://github.com/vllm-project/vllm-ascend/pull/23638) 已合并
  - 中文：[Feature][KVCache] 支持 PCP with KVPP in Mooncake layerwise 池化
  - 原文：[Feature][KVCache] Support PCP with KVPP in Mooncake layerwise pooling
  - 说明：This builds on @LeeonDaa's 21253 and carries the original commits forward to the current AscendStore code. With 预填充 context parallelism (PCP) and KV 缓存 pipeline parallelism (KVPP) 启用 together, each TP × PCP owner writes its assi
- [PR #19212](https://github.com/vllm-project/vllm-ascend/pull/19212) 已合并
  - 中文：[Feature][KVTransfer] 支持 Mooncake V2 with SFA-managed Host KV
  - 原文：[Feature][KVTransfer] Support Mooncake V2 with SFA-managed Host KV
  - 说明：启用 Mooncake V2 Pull to receive 稀疏-注意力 KV into the existing SFA SparseKVOffloadManager on Atlas A3. The manager owns Host KV and rank-private hot/tail buffers; the transport borrows these buffers, partitions 共享 Host destina
- [PR #23704](https://github.com/vllm-project/vllm-ascend/pull/23704) 已合并
  - 中文：[Feature][HiSparse] 支持 unequal P/D 张量并行 sizes
  - 原文：[Feature][HiSparse] Support unequal P/D tensor parallel sizes
  - 说明：HiSparse P/D Pull over MemFabric now accepts different 预填充 and 解码 张量并行 sizes while retaining 解码 PCP=1 and 预填充 DCP=1. The change removes the equal-TP guard. This PR does not change Mooncake's ordinary 注意力 KV
- [PR #23639](https://github.com/vllm-project/vllm-ascend/pull/23639) 已合并
  - 中文：[BugFix][Model] 移除 the stale MiniMax DSpark activation check
  - 原文：[BugFix][Model] Remove the stale MiniMax DSpark activation check
  - 说明：Transformers' MiniMaxM3VLTextConfig normalizes hidden act to silu , while MiniMax's actual gate/up computation remains SwiGLU-OAI. In 21469, vllm-ascend already adapted MiniMaxM3MLP to accept silu with mlp layer types and select MiniMaxM3Sw
- [PR #23642](https://github.com/vllm-project/vllm-ascend/pull/23642) 已合并
  - 中文：[Performance][A3] Reuse INT8 共享专家 权重 in MegaMoe
  - 原文：[Performance][A3] Reuse INT8 shared expert weights in MegaMoe
  - 说明：On Ascend A3, the W8A8 共享 linear and the 融合 MegaMoe operator both consume an INT8 权重 in (in, out) order and FRACTAL NZ format. During 加载, the collector converts the linear's 权重 from NZ to ND and back to NZ. The 共享 li
- [PR #21655](https://github.com/vllm-project/vllm-ascend/pull/21655) 已合并
  - 中文：[Performance] 融合 A2/A3/A5 recurrent GDN preprocessing and refresh gate bias after reload
  - 原文：[Performance] Fuse A2/A3/A5 recurrent GDN preprocessing and refresh gate bias after reload
  - 说明：Draft of the A2/A3/A5 recurrent GDN integration, 更新 by merging upstream main at 77cf58266 (2026-11-12). - 融合 gate calculation, beta sigmoid, and Q/K L2 normalization into the native recurrent GDN operator when the hardware and instal
- [Issue #8484](https://github.com/vllm-project/vllm-ascend/issues/8484) 已关闭
  - 中文：[Bug][Performance] AscendSharedFusedMoE performance degraded when 共享 experts use TP
  - 原文：[Bug][Performance]: AscendSharedFusedMoE performance degraded when shared experts use TP
- [PR #23884](https://github.com/vllm-project/vllm-ascend/pull/23884) 已合并
  - 中文：[Test][AscendStore] Revert " Stabilize pooled-layer unit test coverage…
  - 原文：Revert "[Test][AscendStore] Stabilize pooled-layer unit test coverage…
  - 说明：Reverts 19700 ( 6171a120b ). 19700 新增 AscendStore pooled-layer tests that assert VllmConfig.use v2 model runner . vLLM main is V2-only and no longer exposes that attribute, so cpu-ut fails 12 cases on both the vLLM main pin and v0.34.0:
- [PR #22737](https://github.com/vllm-project/vllm-ascend/pull/22737) 已合并
  - 中文：[Performance][MoE] Pipeline 预填充 expert 卸载 and reuse resident 权重
  - 原文：[Performance][MoE] Pipeline prefill expert offload and reuse resident weights
  - 说明：With exact expert 卸载 启用, 预填充 currently reloads every expert from host 显存 into one 共享 full-layer pool. This change allocates exactly two reusable full-layer buffers, 拷贝 resident experts locally on the device, and tr
- [PR #23510](https://github.com/vllm-project/vllm-ascend/pull/23510) 已合并
  - 中文：[BugFix] Size DSA SAS 元数据 plans from device cores
  - 原文：[BugFix] Size DSA SAS metadata plans from device cores
  - 说明：On NPU, size SparseFlashMla SAS 元数据 buffers from the device's AIC and AIV core counts and round the result up to a multiple of 1024 elements. - Parameterized unit coverage includes 32 AICs / 64 AIVs (1024 elements) and 96 AICs / 192 AI
- [PR #23673](https://github.com/vllm-project/vllm-ascend/pull/23673) 已合并
  - 中文：[BugFix][ExampleProxy] Forward complete decoder frames exactly once
  - 说明：修复 response forwarding in both PD load-balance proxies after 22787. The parser correctly recognizes multiple events, but the forwarding loop sends the entire network chunk once per event. Four coalesced events therefore become sixteen even
- [PR #23736](https://github.com/vllm-project/vllm-ascend/pull/23736) 已合并
  - 中文：[BugFix][CI] Fetch historical commits for multi-node tests
  - 说明：An A3 double-node presmoke run stopped before the test started because the shallow clone in the test pod lacked the requested historical vllm-ascend commit. When a full 40-character SHA does not match a PR head, the multi-node setup now fet
- [PR #23815](https://github.com/vllm-project/vllm-ascend/pull/23815) 已合并
  - 中文：[BugFix] Skip AOTAutograd 缓存 for Ascend graphs
  - 原文：[BugFix] Skip AOTAutograd caching for Ascend graphs
  - 说明：禁用 the local and remote AOTAutograd caches while compiling Ascend graphs. PyTorch 2.13's bundled 缓存 expects Inductor OutputCode , but npugraph ex returns its own compiled graph type. This raises an assertion during warmup in the A2
- [Issue #23867](https://github.com/vllm-project/vllm-ascend/issues/23867) 进行中
  - 中文：[Bug] `MemcacheBackend` unchunked bulk GET/PUT exceeds HCOM `host_tcp` 512-segment queue depth and deadlocks under non-layerwise KV 缓存 Pool
  - 原文：[Bug]: `MemcacheBackend` unchunked bulk GET/PUT exceeds HCOM `host_tcp` 512-segment queue depth and deadlocks under non-layerwise KV Cache Pool

#### 2026-11-29

- [PR #18612](https://github.com/vllm-project/vllm-ascend/pull/18612) 已合并
  - 中文：[BugFix][GDN] Preserve state when grammar trims all MTP drafts
  - 说明：Fixes GDN state selection after an MTP verification step, including the structured-output case in 17837 where grammar validation leaves a request with no draft tokens. The next one-token 解码 must still select the recurrent state using th
- [PR #23668](https://github.com/vllm-project/vllm-ascend/pull/23668) 已合并
  - 中文：[Feature] Bump CANN base image to 9.3.0_20261128161700
  - 说明：将镜像构建使用的 CANN 基础镜像时间戳从 20261113161300 更新为 20261128161700 ，以配套 CANN 9.3.0.B063 构建。 本次仅变更镜像 tag 中的时间戳，镜像仓库、CANN 版本号、OS 与 Python 版本均保持不变： 同步范围包括所有 Dockerfile 变体，以及 CI 测试 runner 和 csrc 构建缓存中引用 同一批镜像 tag 的配置，确保 CI 验证与镜像构建使用一致的 CANN 版本。 修改文件 镜像（8
- [PR #23750](https://github.com/vllm-project/vllm-ascend/pull/23750) 已合并
  - 中文：[BugFix] 对齐 A3 DCP 夜间 warmup signature
  - 原文：[BugFix] Align A3 DCP nightly warmup signature
  - 说明：Include False in the mocked warmup signature in test a3 static warmed signature matches reference . Since 23220, A3 static dispatch includes whether local output mask is present in the warmup key. This test calls combine without a mask. Its
- [PR #23179](https://github.com/vllm-project/vllm-ascend/pull/23179) 已合并
  - 中文：[BugFix][KV Pool] Retain SWA blocks until bulk saves complete
  - 说明：A bulk sliding-window save must retain the device pages the sender can read after the request drops its references. Use Core's 每步 block-table snapshot to 新增 live SWA pages to the source list for normal save jobs. Combine these with e
- [PR #23180](https://github.com/vllm-project/vllm-ascend/pull/23180) 已合并
  - 中文：[BugFix][v0.30.0][KV Pool] Retain SWA blocks until bulk saves complete
  - 说明：During chunked 预填充, the sliding window can advance while a bulk KV Pool PUT still refers to physical source slots from an earlier chunk. Refreshing the SWA 块表 filters positions the request has already released. The 调度器 al
- [PR #22895](https://github.com/vllm-project/vllm-ascend/pull/22895) 已合并
  - 中文：[Feature][EPLB] 为目标和MTP草稿添加静态MRv2 EPLB
  - 原文：[Feature][EPLB] Add static MRv2 EPLB for the target and the MTP draft
  - 说明：新增 eplb 配置.mode="static" under --additional-配置 to 初始化 static EPLB placements directly from a version: 1 snapshot JSON (exported by 21260 via eplb 配置.expert placement path ) during 检查点 加载: - Direct load-time e
- [PR #22034](https://github.com/vllm-project/vllm-ascend/pull/22034) 已合并
  - 中文：[BugFix][可观测性] 转储路径标签：拆分 pcp*/dcp*，从 pcp_manager 读取 pcp
  - 原文：[BugFix][Observability] Dump path tags: split pcp*/dcp*, read pcp from pcp_manager
  - 说明：KV dump directories used a single folded tag cp = pcp rank dcp size + dcp rank , and the PCP component was read from runner.pcp rank (usually unset → 0). Under PCP, every rank wrote … cp0 and overwrote each other. This PR: - Reads PCP rank
- [PR #23584](https://github.com/vllm-project/vllm-ascend/pull/23584) 已合并
  - 中文：[BugFix][HiSparse] 恢复同地部署的 AscendStore 的专用主机池
  - 原文：[BugFix][HiSparse] Restore private Host pools for colocated AscendStore
  - 说明：Fixes 23579. 22109 advertised 共享 HiSparse Host 支持 for every Ascend 配置. With TP 1 and PCP=1, this could cause colocated MemCache to register a Host range already registered by MemFabric. 恢复 one private Host Source pe

#### 2026-11-28

- [PR #23656](https://github.com/vllm-project/vllm-ascend/pull/23656) 已合并
  - 中文：[BugFix][可观测性] logits_finite：拒绝行→请求猜测，不进行映射
  - 原文：[BugFix][Observability] logits_finite: refuse row→req guess without mapping
  - 说明：[row][A, A, B] logits finite attributed non-finite logits by indexing req ids whenever logits indices was missing — including when nrows != num reqs . Spec / multi-token layouts such as three logits rows belonging to then mis-fired: a NaN o
- [PR #23571](https://github.com/vllm-project/vllm-ascend/pull/23571) 已合并
  - 中文：[BugFix][Kimi] 跟踪PCP下的融合BFG检查点碎片
  - 原文：[BugFix][Kimi] Track fused BFG checkpoint shards under PCP
  - 说明：Kimi KDA can fail to load under PCP with AttributeError: ' KDAFusedBFGLinear' object has no attribute 'shard ids' . Its explicit head-parallel path bypasses the upstream stacked linear initializer. 初始化 the 检查点 shard IDs and lo
- [PR #23294](https://github.com/vllm-project/vllm-ascend/pull/23294) 已合并
  - 中文：[平台][Doc] 为余额调度添加弃用警告和文档（主）
  - 原文：[Platform][Doc] Add sunset deprecation warnings and documentation for balance scheduling (main)
  - 说明：This PR adds startup deprecation warnings and documentation for Ascend balance scheduling, implementing Phase 1 of RFC 23229. Deprecation is planned to start in v0.33.0. Feature removal will be a separate change; the removal release is not
- [PR #21943](https://github.com/vllm-project/vllm-ascend/pull/21943) 已合并
  - 中文：[Refactor][KV 缓存] 将核心块计数直接传递给模型规划器
  - 原文：[Refactor][KV Cache] Pass Core block counts directly to model planners
  - 说明：Core ( vllm.v1.core.KV 缓存 planning.get KV 缓存 configs ) already resolves the final num blocks across all workers—including num gpu blocks override , null-block reservation, auto-fit, capacity checks, and cross-rank convergence—before c
- [PR #23131](https://github.com/vllm-project/vllm-ascend/pull/23131) 已合并
  - 中文：[Feature][xlite] 支持 EAGLE3/extract_hidden_states/dflash/dspark 投机解码
  - 原文：[Feature][xlite] Support EAGLE3/extract_hidden_states/dflash/dspark speculative decoding
  - 说明：Extends the xlite frontend to the 投机-解码 methods whose drafters consume intermediate target hidden states (EAGLE 3, extract hidden states , DFlash, DSpark), on top of the xlite backend's aux-hidden-states capture (xlite bd5020
- [PR #20434](https://github.com/vllm-project/vllm-ascend/pull/20434) 已合并
  - 中文：[BugFix][Sample] 恢复 MRV2 NPU score bindings and custom token scores
  - 原文：[BugFix][Sample] Restore MRV2 NPU score bindings and custom token scores
  - 说明：Refs vllm-project/vllm 42259 and vllm-project/vllm 46746. 恢复 Ascend MRV2 compute topk scores bindings for sampler, prompt-logprob and rejection-sampler callers. The patch 更新 the local references in those three callers. 支持 cus
- [PR #23126](https://github.com/vllm-project/vllm-ascend/pull/23126) 已合并
  - 中文：[BugFix] 支持使用 PCP 进行 MXFP4 索引器缓存收集
  - 原文：[BugFix] Support MXFP4 indexer cache gathering with PCP
  - 说明：PCP inference with --kv-缓存-dtype fp8 --注意力 配置.索引器 kv dtype mxfp4 can start successfully but fail on the first real 预填充 with RuntimeError: Unsupported data type for HCCL process group . The 索引器 forwards its E8M0 scal
- [PR #22789](https://github.com/vllm-project/vllm-ascend/pull/22789) 已合并
  - 中文：[BugFix] 在各层之间重复使用 A5 C4 索引器元数据
  - 原文：[BugFix] Reuse A5 C4 indexer metadata across layers
  - 说明：A5 C4 currently builds QLI 元数据 separately in each layer. This change prepares it once per compatible 元数据 group for the current forward, then lets the group's layers reuse it. This is the C4 follow-up to the merged 22720. It is syn
- [PR #23600](https://github.com/vllm-project/vllm-ascend/pull/23600) 已合并
  - 中文：[BugFix] 删除所有 mrv2 标记
  - 原文：[BugFix] Remove all mrv2 flag
  - 说明：[] 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty input, single/zero element, min/max values, off-by-one, seque
- [Issue #23632](https://github.com/vllm-project/vllm-ascend/issues/23632) 进行中
  - 中文：[RFC]：用于 PD 解码服务的虚拟推理运行状况探测
  - 原文：[RFC]: Virtual inference health probes for PD Decode services
  - 说明：Motivation PD-disaggregated deployments need a way to check whether a 解码 (D) service can schedule and execute an inference request independently of a 预填充 (P) service. A lightweight health endpoint does not necessarily exercise model
- [Issue #23621](https://github.com/vllm-project/vllm-ascend/issues/23621) 进行中
  - 中文：[Feature]：添加新的 A5 e2e test 会通过 test_config.yaml（additive runner_mapping/curated_tests 条目）强制执行完整的 CI 套件
  - 原文：[Feature]: Adding a new A5 e2e test forces the full CI suite via test_config.yaml (additive runner_mapping/curated_tests entries)
  - 说明：This is a CI design improvement proposal, not a bug report. Motivating case — 23437 (a test-only PR, merged as f4e85acf1): it adds exactly one new A5 e2e test, tests/e2e/pull request/four card/test glm5 3 flash hif8.py . Because the test ta
- [PR #22052](https://github.com/vllm-project/vllm-ascend/pull/22052) 已合并
  - 中文：[Feature][可观测性] 报告 RL 生命周期和路由器重播状态指标
  - 原文：[Feature][Observability] Report RL lifecycle and router-replay state metrics
  - 说明：Adds RL lifecycle duration metrics for NPUWorker , both at the basic level. - lifecycle:sleep:duration ms - wall clock of NPUWorker.sleep - lifecycle:wake:duration ms - wall clock of NPUWorker.wake up Both are symbol hooks declared in confi
- [PR #23526](https://github.com/vllm-project/vllm-ascend/pull/23526) 已合并
  - 中文：[Performance][模型] 在 MiniMax-M3 索引 TopK 融合中消耗运算符 sparseCount
  - 原文：[Performance][Model] Consume operator sparseCount in MiniMax-M3 index TopK fusion
  - 说明：The MSAIndexScore 融合 TopK path for MiniMax-M3 still paid for a block-count reduction that the operator can now produce itself. After minimax m3 index score topk returns the 稀疏 block indices, every 解码 step derived the number of va
- [PR #23588](https://github.com/vllm-project/vllm-ascend/pull/23588) 已合并
  - 中文：[社区] 提名 freyfwt 为提交者
  - 原文：[Community] nominate freyfwt as committer
  - 说明：Nomination The main reason I nominated myself is my work on EPLB for Model Runner V2: I designed it through RFCs, delivered it end to end, and is now the code owner of the EPLB code paths ( 21062). Since April 2026 I have delivered 55 合并
- [Issue #21926](https://github.com/vllm-project/vllm-ascend/issues/21926) 已关闭
  - 中文：[Bug][PD] v0.32.0rc1 MooncakeHybridConnector 密集 KV 视图产生重叠的注册区域
  - 原文：[Bug][PD] v0.32.0rc1 MooncakeHybridConnector dense KV views produce overlapping registration regions
- [PR #21940](https://github.com/vllm-project/vllm-ascend/pull/21940) 已合并
  - 中文：[BugFix][PD] 保留密集的月饼 KV 后台存储和块步长
  - 原文：[BugFix][PD] Preserve dense Mooncake KV backing storage and block strides
  - 说明：Fixes 21926. Dense K/V caches may be 交错 views of one backing allocation. MooncakeHybridConnector registered each logical view independently, causing overlapping-region startup errors. Registration alone is insufficient: dense READ
- [PR #21535](https://github.com/vllm-project/vllm-ascend/pull/21535) 已合并
  - 中文：[BugFix][员工] 在PD休眠前断开Ascend Direct对等连接
  - 原文：[BugFix][Worker] Disconnect Ascend Direct peers before PD sleep
  - 说明：Related PRs: - verl 8645: on Ascend PD, vLLMPDReplica.sleep calls collective rpc("disconnect kv transfer peers") on every 预填充 and 解码 server, then sleep() . - Mooncake 5362: TransferEngine.disconnect all peers() for Ascend Direct. On
- [PR #23484](https://github.com/vllm-project/vllm-ascend/pull/23484) 已合并
  - 中文：[BugFix][KV 池] 修复 GLM DSA 预填充 KV 卸载头部插槽
  - 原文：[BugFix][KV Pool] Fix GLM DSA prefill KV offload head slots
  - 说明：修复 GLM DSA ( glm moe dsa ) 预填充 KV 卸载 after 22742. Common setup. The worker collects each layer's spec and returns it to the engine. AscendKVCacheConfigBuilder delegates GLM DSA layout calculation to vLLM. The planner reads spec.nu
- [PR #23568](https://github.com/vllm-project/vllm-ascend/pull/23568) 已合并
  - 中文：[v0.32.0rc][Doc] 已翻译的 Doc 文件 2026-11-27
  - 原文：[v0.32.0rc][Doc] Translated Doc files 2026-11-27
  - 说明：Auto-Translation Summary Translated 9 file(s): - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/getting started/installation/install vllm ascend.inc.po</code - <code /home/runner/ work/vllm-ascend/vllm
- [PR #23567](https://github.com/vllm-project/vllm-ascend/pull/23567) 已合并
  - 中文：[v0.30.0][Doc] 已翻译的 Doc 文件 2026-11-27
  - 原文：[v0.30.0][Doc] Translated Doc files 2026-11-27
  - 说明：Auto-Translation Summary Translated 4 file(s): - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/faqs.po</code - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tut

#### 2026-11-27

- [PR #23220](https://github.com/vllm-project/vllm-ascend/pull/23220) 已合并
  - 中文：[Feature][DCP] 支持拆分查询 MLA 和掩码 DCP 输出合并
  - 原文：[Feature][DCP] Support split-query MLA and masked DCP output merging
  - 说明：Alternative review 拆分 of 21876 and 23214. This PR contains only the DCP execution changes for 拆分-query MLA. It supports separate latent/RoPE tensors and current KV pages, keeps independent history and current output masks, and feeds t
- [PR #22804](https://github.com/vllm-project/vllm-ascend/pull/22804) 已合并
  - 中文：[Refactor][SpecDecode] 将 MRV2 init_speculator 分派与上游 vLLM 对齐
  - 原文：[Refactor][SpecDecode] Align MRV2 init_speculator dispatch with upstream vLLM
  - 说明：Aligns MRV2 init speculator() dispatch in vllm ascend/worker/v2/spec 解码/ init .py with upstream vLLM's speculator 配置.speculator class mapping instead of hardcoded method-name if/elif branches: - Maps 已解析 upstream speculator cla
- [PR #20345](https://github.com/vllm-project/vllm-ascend/pull/20345) 已合并
  - 中文：[Performance][Worker] 在缓存组之间重复使用 V2 注意力元数据，并批量写入 GDN 状态
  - 原文：[Performance][Worker] Reuse V2 attention metadata across cache groups and batch GDN state writes
  - 说明：Model Runner V2 builds the same request layout repeatedly when a hybrid model has several compatible GDN 缓存 groups. The Mamba model state now builds one layout per 缓存 spec and builder type. Each remaining group binds its own physical
- [PR #23342](https://github.com/vllm-project/vllm-ascend/pull/23342) 已合并
  - 中文：[Feature] 将 flash-linear-attention-npu 升级到 26.11.0.dev20261126
  - 原文：[Feature] Bump flash-linear-attention-npu to 26.11.0.dev20261126
  - 说明：配套 FLA（flash-linear-注意力-npu）生态仓 26.11.0 版本变更，将 vLLM Ascend 的 FLA 依赖 pin 从 26.10.0+feature 升级到 26.11.0.dev20261126。 - 镜像构建：A2 / A3 / A5 的 Ubuntu 与 openEuler 镜像全部同步。 - CI 安装：selected tests、upstream tests、schedule e2e upstream、main2main
- [PR #23442](https://github.com/vllm-project/vllm-ascend/pull/23442) 已合并
  - 中文：[BugFix][HiSparse] 绑定 MemCache 设备 GET 批次
  - 原文：[BugFix][HiSparse] Bound MemCache Device GET batches
  - 说明：MemCache acquires a read lease for both Host and Device bulk GETs. The HiSparse AscendStore path applied its 256 MiB batch budget only to Host reads. On A5 TP8 with a near-1M GLM-5.3 前缀, each rank submitted all 8,183 C8 索引器 keys in
- [PR #22493](https://github.com/vllm-project/vllm-ascend/pull/22493) 已合并
  - 中文：[Feature] 支持在 Ascend 上直接重新加载 BF16 Qwen
  - 原文：[Feature] support direct reload for BF16 Qwen on Ascend
  - 说明：启用 direct 权重 reload for unquantized BF16 Qwen on Ascend over disk 检查点 and unpacked HCCL. This lets a running rollout worker 更新 its 权重 in place and continue 服务 in eager 模式 or replaying its captured 解码 grap
- [PR #23015](https://github.com/vllm-project/vllm-ascend/pull/23015) 已合并
  - 中文：[Performance][BugFix] 优化 DSpark C8 QuantFlashMLA 解码并修复收缩批次图重放
  - 原文：[Performance][BugFix] Optimize DSpark C8 QuantFlashMLA decode and fix shrinking-batch graph replay
  - 说明：融合 BF16 projection and RoPE with npu mla prolog v3 before converting Q and KV to FP8 for eligible Kimi DSpark C8 解码. With DCP, gather Q heads before 量化 and retain the full current KV chunk for 拆分 注意力. - 修复 QuantF
- [PR #21605](https://github.com/vllm-project/vllm-ascend/pull/21605) 已合并
  - 中文：[Performance][A3][A5] 加速打包的 DCP 注意力输出组合
  - 原文：[Performance][A3][A5] Speed up packed DCP attention output combine
  - 说明：The 共享 DCP 注意力 path 合并 partial outputs from separate K/V shards, including an optional local result in 拆分 MLA 注意力. For BF16 head scatter, this PR decodes each packed LSE once per output row and reuses the rank 权重
- [PR #11641](https://github.com/vllm-project/vllm-ascend/pull/11641) 已合并
  - 中文：[BugFix][SpecDecode][v0.32.0rc] 处理宽 GDN 验证窗口
  - 原文：[BugFix][SpecDecode][v0.32.0rc] Handle wide GDN verification windows
  - 说明：Fixes garbled output and 0% 投机 acceptance on releases/v0.32.0rc when Gated Delta Net (GDN) 投机 verification uses wide verification windows ( 8 slots, e.g., num 投机 tokens = 7 or 8 on Qwen3.6-35B-A3B + DSpark): - vll
- [Issue #23532](https://github.com/vllm-project/vllm-ascend/issues/23532) 进行中
  - 中文：[Bug]：当设置 ACL_HOST_REG_PINNED 时，Engram cpu_offload 在 A2 (910B3) 上失败，aclrtHostRegisterV2 rc=107000
  - 原文：[Bug]: Engram cpu_offload fails on A2 (910B3) with aclrtHostRegisterV2 rc=107000 when ACL_HOST_REG_PINNED is set
- [PR #23428](https://github.com/vllm-project/vllm-ascend/pull/23428) 已合并
  - 中文：[BugFix] 将PCP纳入DP主管设备分片
  - 原文：[BugFix] Include PCP in DP supervisor device sharding
  - 说明：With --data-parallel-multi-port-external-lb , the DP supervisor in vLLM v0.34.0 assigns each child TP × PP devices. An Ascend worker with PCP 启用 needs TP × PP × PCP . For example, with TP=2, PP=1 and PCP=2, the second local DP rank rec
- [PR #22230](https://github.com/vllm-project/vllm-ascend/pull/22230) 已合并
  - 中文：[Performance][MoE] 在 PCP AllGather 之前量化 W8A8 激活
  - 原文：[Performance][MoE] Quantize W8A8 activations before PCP AllGather
  - 说明：The Ascend MoE ALLGATHER path gathers floating-point activations across 预填充 context-parallel (PCP) ranks. Each rank then quantizes the gathered rows during expert dispatch. For W8A8 INT8 and A5 W8A8 MXFP8 MoE, this change quantizes loca
- [PR #22983](https://github.com/vllm-project/vllm-ascend/pull/22983) 已合并
  - 中文：[Performance][PCP] 减少短预填充复制和 MegaMoE 缓冲区预留
  - 原文：[Performance][PCP] Reduce short-prefill replication and MegaMoE buffer reservations
  - 说明：With 预填充 context parallelism (PCP) and 解码 context parallelism (DCP) 启用, an empty tail chunk could cause every rank to process an entire 预填充 request. For example, a 225-token 预填充 on PCP8 fills fifteen 15-token chunks and
- [PR #23008](https://github.com/vllm-project/vllm-ascend/pull/23008) 已合并
  - 中文：[BugFix] 修复 KV 共享消费者层的预填充崩溃问题（Gemma-4）
  - 原文：[BugFix] Fix prefill crash for KV-sharing consumer layers (Gemma-4)
  - 说明：Fixes 21972 Gemma-4 uses YOCO-style KV sharing: layers marked is kv 共享 layer have no k proj / v proj and call 注意力 as attn(q, None, None) . They produce no K/V of their own and can only read the KV 缓存 written by their producer l
- [PR #22661](https://github.com/vllm-project/vllm-ascend/pull/22661) 已合并
  - 中文：[Performance][KV 转移] 优化 Mooncake V2 地址和 SWA 元数据
  - 原文：[Performance][KV Transfer] Optimize Mooncake V2 addresses and SWA metadata
  - 说明：Long-context Mooncake V2 transfers spend CPU time building per-block Python objects and repeating address arithmetic across layers. Pull 元数据 also carries SWA block IDs outside the retained window. This PR: - Represents block transfer r
- [PR #23122](https://github.com/vllm-project/vllm-ascend/pull/23122) 已合并
  - 中文：[Feature][模型] 采用融合的 MsaIndexScore TopK，并支持强制分块
  - 原文：[Feature][Model] Adopt fused MsaIndexScore TopK with forced-block support
  - 说明：MiniMax-M3's 融合 index-score Top-K ( cann ops transformer.msa index score with return choice ) was gated behind a new hardware capability, HardwareCapability.MINIMAX M3 INDEX SCORE TOPK FUSION , and therefore 启用 on A5 only. A2, A3 an
- [PR #22629](https://github.com/vllm-project/vllm-ascend/pull/22629) 已合并
  - 中文：[Feature][Sleep Mode] Discard parameter-only 权重 at level 2
  - 原文：[Feature][Sleep Mode] Discard parameter-only weights at level 2
  - 说明：This is the P2 follow-up to the merged P1 integration ( 22822) of P1 moved Ascend sleep/wake onto SleepModeBackend ; this PR implements the upstream discardable level-2 contract so level 2 no longer keeps Python 拷贝 of the whole model. C
- [PR #22109](https://github.com/vllm-project/vllm-ascend/pull/22109) 已合并
  - 中文：[Feature][HiSparse] Mooncake MemFabric 拉入共享卸载主机
  - 原文：[Feature][HiSparse] Mooncake MemFabric Pull into shared Offload Host
  - 说明：What changes Extend 20926 with direct P/D Pull from ordinary 预填充 KV into HiSparse on 解码. Set transfer backend=memfabric in MooncakeConnectorV2 to select the native MemFabric TransferEngine. 解码 pulls MLA main KV directly into its
- [Issue #23512](https://github.com/vllm-project/vllm-ascend/issues/23512) 进行中
  - 中文：[Bug]: OS兼容性问题汇总
- [Issue #15983](https://github.com/vllm-project/vllm-ascend/issues/15983) 已关闭
  - 中文：[Bug]：vLLM-Ascend v0.26.0 版本下采集性能分析时出现服务崩溃的问题
  - 原文：[Bug]: vLLM-Ascend v0.26.0版本下采集profile出现服务崩溃的问题

#### 2026-11-26

- [PR #22969](https://github.com/vllm-project/vllm-ascend/pull/22969) 已合并
  - 中文：[Performance] 在图模式之外使用纯张量加法进行 MoE 尾部组合
  - 原文：[Performance] Use a plain tensor add for the MoE tail combine outside graph modes
  - 说明：MoE layers with both 共享 and routed experts 合并 the two outputs once per layer, at the end of the block. The Ascend runner mirrors upstream's MoERunner.forward and performs that combine with Both operands are ordinary activation tensor
- [PR #23195](https://github.com/vllm-project/vllm-ascend/pull/23195) 已合并
  - 中文：[BugFix][KVPool] 在块清零后，对 Memcache 批量 KV 加载进行排序
  - 原文：[BugFix][KVPool] Order Memcache bulk KV loads after block zeroing
  - 说明：Fixes 22798 for synchronous Memcache bulk KV loads. PR 22488 orders native GET after block zeroing, but its Mooncake-only condition leaves Memcache exposed to the same race: a queued compute-stream zero can overwrite KV 恢复 by the nati
- [Issue #23371](https://github.com/vllm-project/vllm-ascend/issues/23371) 进行中
  - 中文：[RFC] TileLang 支持 for Ascend A3
  - 原文：[RFC]: TileLang support for Ascend A3
  - 说明：Motivation. TileLang-Ascend provides A3 compute 内核 and device-side 通信 primitives. This RFC defines their dependency and execution integration under parent RFC 23252, alongside the A5 proposal. Proposed Change. Use the TileLa
- [Issue #23369](https://github.com/vllm-project/vllm-ascend/issues/23369) 进行中
  - 中文：[Bug] Mooncake Store 在多 TP 场景下读取相同 KV 缓存 Key 时出现数据不一致
  - 原文：[Bug]: Mooncake Store 在多 TP 场景下读取相同 KV Cache Key 时出现数据不一致
- [Issue #23351](https://github.com/vllm-project/vllm-ascend/issues/23351) 进行中
  - 中文：[Bug] HCCL_OP_EXPANSION_MODE=AIV breaks EPLB HIXL communicator session initialization on Ascend 950DT (A5) — all 预填充 ranks fail collectively
  - 原文：[Bug]: HCCL_OP_EXPANSION_MODE=AIV breaks EPLB HIXL communicator session initialization on Ascend 950DT (A5) — all prefill ranks fail collectively
- [PR #23293](https://github.com/vllm-project/vllm-ascend/pull/23293) 已合并
  - 中文：[BugFix][MoE] Preserve rectangular BF16 expert layout before NZ packing
  - 说明：The MiniMax-M3 BF16 A3-560T 夜间 scored 0% on GSM8K-lite and TextVQA-lite with vLLM v0.34.0. With 融合 MC2 disabled and 权重 nz mode=2 , both rectangular expert 权重 still go through maybe trans nz() . After 22198, replace paramete
- [PR #21700](https://github.com/vllm-project/vllm-ascend/pull/21700) 已合并
  - 中文：[BugFix] Surface actionable MemCache driver-version init errors
  - 说明：Addresses 20929 (suggestions 3 and 4). The MemCache backend failed with a bare \^Gssert res == 0\ after \store.init()\ when memfabric rejects the Ascend driver version. Users saw only a context-free \AssertionError\ plus memfabric's mislead
- [Issue #23332](https://github.com/vllm-project/vllm-ascend/issues/23332) 进行中
  - 中文：[RFC] TileLang 支持 for Ascend 950 (A5)
  - 原文：[RFC]: TileLang support for Ascend 950 (A5)
  - 说明：Motivation. Existing TileLang operator PRs need reproducible A5 compiler/运行时 dependencies and 共享 startup/graph integration. This RFC specifies the A5 implementation of parent RFC 23252. Proposed Change. Use the upstream Ascend 950 b
- [PR #22488](https://github.com/vllm-project/vllm-ascend/pull/22488) 已合并
  - 中文：[BugFix][KVPool] Order synchronous Mooncake 前缀 restores after NPU block zeroing
  - 原文：[BugFix][KVPool] Order synchronous Mooncake prefix restores after NPU block zeroing
  - 说明：Fixes 22452. On a externel kvpool 前缀 hit, AscendStore can 恢复 a 前缀 into device pages that still have a zeroing operation queued on the current NPU stream. Waiting for the native GET to return does not order that transfer against
- [PR #22068](https://github.com/vllm-project/vllm-ascend/pull/22068) 已合并
  - 中文：[BugFix][KV Offload] Sync PCP snapshots and validate 共享-buffer reuse fences
  - 原文：[BugFix][KV Offload] Sync PCP snapshots and validate shared-buffer reuse fences
  - 说明：Fixes 共享-buffer 预填充 卸载 safety for GLM-5.3-Flash with PP/PCP and MultiConnector. - Drain local deferred saves, then synchronize TP and PCP workers before reading previous-step snapshots. All ranks participate based on configurat
- [Issue #23313](https://github.com/vllm-project/vllm-ascend/issues/23313) 已关闭
  - 中文：[RFC] 移除 Model Runner V1
  - 原文：[RFC]: Remove Model Runner V1
  - 说明：[Core] Motivation. Upstream vLLM 移除 Model Runner V1 (vllm-project/vllm 63373, 移除 Model Runner V1 ), and vllm-ascend follows the upstream timeline: Model Runner V2 has been the default since the v0.29.0 line, and the deprecation RFC
- [Issue #2386](https://github.com/vllm-project/vllm-ascend/issues/2386) 已关闭
  - 中文：[RFC] Automatic 内核 Fusion via torch.fx.graph and graph rewriter for vLLM-Ascend
  - 原文：[RFC]: Automatic Kernel Fusion via torch.fx.graph and graph rewriter for vLLM-Ascend
  - 说明：Motivation. Currently, the vLLM project’s high-performance execution path relies heavily on PyTorch Inductor to perform automatic 内核 fusion. However, for vLLM-Ascend , we face two major limitations: 1. No Inductor 支持 in torch npu -
- [Issue #23300](https://github.com/vllm-project/vllm-ascend/issues/23300) 已关闭
  - 中文：[RFC] 支持 HiSparse with AscendStore KV 池化 under PCP
  - 原文：[RFC]: Support HiSparse with AscendStore KV pooling under PCP
  - 说明：[!NOTE] Draft RFC. This is an initial draft to collect early feedback on scope, key design and ownership. A detailed design (module-level interfaces, 序列 diagrams and the step-by-step change list) will follow in this issue, and the bod
- [Issue #23303](https://github.com/vllm-project/vllm-ascend/issues/23303) 进行中
  - 中文：[RFC] 支持 HiSparse with AscendStore KV 池化 under PCP
  - 原文：[RFC]: Support HiSparse with AscendStore KV pooling under PCP
  - 说明：Assign PUT writers by absolute logical page ordinal ( chunk id % lanes == lane ) instead of a post-filter counter, so ownership no longer depends on per-rank retry state. This fixes asymmetric retry page drops for both PCP=1 and PCP 1 , and
- [PR #23138](https://github.com/vllm-project/vllm-ascend/pull/23138) 已合并
  - 中文：[BugFix][KV Transfer] Resume Mooncake buffer re-registration after a partial unregister
  - 说明：Found while answering a review comment on 22865. Refs 22572 GlobalTE.unregister buffer() unregisters the KV buffers one by one, but only cleared is register buffer after the last one. If a later buffer failed, the earlier ones stayed unregi
- [PR #23123](https://github.com/vllm-project/vllm-ascend/pull/23123) 已合并
  - 中文：[Refactor][KV Cache] 移除 legacy storage_block_size shims and unify on num_states
  - 原文：[Refactor][KV Cache] Remove legacy storage_block_size shims and unify on num_states
  - 说明：Upstream vLLM standardized compressed KV 缓存 geometry around AttentionSpec.tokens per state and KVCacheSpec.num states / get num 内核 states() (vLLM 51718) and 移除 MLAAttentionSpec.storage block size (vLLM 57169) across both v0.34.0
- [PR #21924](https://github.com/vllm-project/vllm-ascend/pull/21924) 已合并
  - 中文：[Feature][HiSparse] 启用 bulk AscendStore 池化 in colocated 服务
  - 原文：[Feature][HiSparse] Enable bulk AscendStore pooling in colocated serving
  - 说明：启用 whole-block AscendStore 前缀 reuse alongside HiSparse on one Ascend 950 node. HiSparse offloads historical main KV to local DDR and manages Resident and Hot pages. AscendStore saves and restores Host Source and NPU 索引器 pages. T

#### 2026-11-25

- [PR #23277](https://github.com/vllm-project/vllm-ascend/pull/23277) 已合并
  - 中文：[Performance][Qwen4Exp] Revert " Write GBSA results directly to caller…
  - 原文：Revert "[Performance][Qwen4Exp] Write GBSA results directly to caller…
  - 说明：[x] … output …" This reverts commit da5c303cb81f96b5e973961023b0800cf3a27383. --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions
- [PR #22453](https://github.com/vllm-project/vllm-ascend/pull/22453) 已合并
  - 中文：[BugFix][PCP] Compact decoder replay across PCP ranks on 前缀 hits
  - 原文：[BugFix][PCP] Compact decoder replay across PCP ranks on prefix hits
  - 说明：[1] Fixes 22416. With 预填充 context parallelism ( PCP 1 ), 前缀缓存 and --swa-bounded-replay , a 缓存 hit can return an immediate EOS ( token ids= ) instead of the expected continuation. Cold prefills and PCP=1 hits are fine. Root c
- [PR #22375](https://github.com/vllm-project/vllm-ascend/pull/22375) 已合并
  - 中文：[Performance][Qwen4Exp] Write GBSA results directly to caller output
  - 说明：What this PR optimizes Generic Block 稀疏 注意力 previously allocated its own output tensor and the QSA caller copied that same-shape result into the graph-owned 注意力 buffer, producing an extra TensorMove after GBSA. This PR adds
- [Issue #23252](https://github.com/vllm-project/vllm-ascend/issues/23252) 进行中
  - 中文：[RFC] vLLM-Ascend supports TileLang
  - 原文：[RFC]: vLLM-Ascend supports TileLang
  - 说明：Motivation. vLLM-Ascend supports TileLang. We observed that the megaKda operator developed with TileLang outperforms the version composed of small Ascend C operators. Proposed Change. 1. Introduce external dependencies for TileLang. 2. Inte
- [PR #22316](https://github.com/vllm-project/vllm-ascend/pull/22316) 已合并
  - 中文：[Performance] 优化 QSFA candidate trimming and address preparation
  - 原文：[Performance] optimize QSFA candidate trimming and address preparation
  - 说明：Use binary search to trim invalid candidate suffixes while preserving all-masked rows. Bound the cached page table by full KV length and extend address preparation to RoPE with 运行时 layout dimensions. Does this PR introduce any user-faci
- [PR #23174](https://github.com/vllm-project/vllm-ascend/pull/23174) 已合并
  - 中文：[BugFix][310P] Keep default preferred block size at 128
  - 说明：[Core] 修复 a 310P paged 解码 performance 回退 on Qwen3-32B-w8a8sc-310p 夜间 CI (e.g., run 45481439104 / job 138756093908) introduced after upgrading vLLM from v0.33.0 to v0.34.0 ( 22198). Root Cause - Upstream vLLM PR 63231 ( Cha
- [PR #21373](https://github.com/vllm-project/vllm-ascend/pull/21373) 已合并
  - 中文：[Feature][Graph] Compile static 内核 during graph warmup
  - 原文：[Feature][Graph] Compile static kernels during graph warmup
  - 说明：Compile static 内核 during GraphManager warmup when model-level compilation is disabled. Target and draft managers collect operators through the torch npu helper before capturing each graph. SuperKernel 优化 runs after FULL captu
- [Issue #20628](https://github.com/vllm-project/vllm-ascend/issues/20628) 已关闭
  - 中文：[Bug] MooncakeConnectorV1 starts only the receive thread with kv_role=kv_both
  - 原文：[Bug]: MooncakeConnectorV1 starts only the receive thread with kv_role=kv_both
- [PR #21138](https://github.com/vllm-project/vllm-ascend/pull/21138) 已合并
  - 中文：[BugFix] Prevent MooncakeConnectorV1 from silently failing with kv_role='kv_both'
  - 说明：Fixes 20628 MooncakeConnectorV1 matched kv role with exact string equality, so kv role="kv both" silently started only the receive thread and 预填充-to-解码 KV transfer never happened. This PR rejects kv both at startup: - validate the c
- [PR #23192](https://github.com/vllm-project/vllm-ascend/pull/23192) 已合并
  - 中文：[BugFix] Keep Qwen QSA tiling buffers stable for padded 解码 graphs
  - 原文：[BugFix] Keep Qwen QSA tiling buffers stable for padded decode graphs
  - 说明：修复 stale QSA tiling 元数据 when MRV2 replays a non-PCP full 解码 graph with fewer live rows than the captured shape. For example, with three MTP draft tokens, 15 requests use 60 rows and replay the graph captured for 64. The QSA input
- [PR #20676](https://github.com/vllm-project/vllm-ascend/pull/20676) 已合并
  - 中文：[Refactor][WeightTransfer] Reuse vLLM packed loops and 共享 unpacking
  - 原文：[Refactor][WeightTransfer] Reuse vLLM packed loops and shared unpacking
  - 说明：Reuse vLLM's packed HCCL producer and consumer loops, including packing, cached slot streams, rotation and normal-path drains. Keep Ascend's native HCCL stream dispatch/ordering, failure cleanup and 修复-buffer NPU IPC implementation. Reus
- [PR #21688](https://github.com/vllm-project/vllm-ascend/pull/21688) 已合并
  - 中文：[Feature][PCP] 对齐 short-预填充 dispatch across 注意力 backends
  - 原文：[Feature][PCP] Align short-prefill dispatch across attention backends
  - 说明：When a request has an existing computed 前缀 and only one new prompt token to process, it can still be in the 预填充 lifecycle. Under PCP, partitioning that request as 预填充 while 注意力 runs it as 解码 can make request ownership,
- [PR #22113](https://github.com/vllm-project/vllm-ascend/pull/22113) 已合并
  - 中文：[BugFix] 重命名 sparse_flash_attention to sparse_flash_attention_vllm
  - 原文：[BugFix] Rename sparse_flash_attention to sparse_flash_attention_vllm
  - 说明：Namespace the bundled SFA CANN implementation on releases/v0.30.0 as 稀疏 flash 注意力 vllm / SparseFlashAttentionVllm so its ACLNN entry points do not collide with other CANN implementations. This extracts the SFA 重命名 from 18440. U
- [Issue #23207](https://github.com/vllm-project/vllm-ascend/issues/23207) 进行中
  - 中文：[Bug] Cross-host EP32 INT64 HCCL AllReduce fails with CANN 9.2.1: error 507018 / AICPU 0x2a
  - 原文：[Bug]: Cross-host EP32 INT64 HCCL AllReduce fails with CANN 9.2.1: error 507018 / AICPU 0x2a
- [Issue #23206](https://github.com/vllm-project/vllm-ascend/issues/23206) 进行中
  - 中文：[Feature] enable_extensible_kv_cache
  - 原文：[Feature]: enable_extensible_kv_cache
  - 说明：下个版本有计划支持可扩展KV的特性计划吗？目前VLLM已经支持了(main branch; vllm\vllm\v1\engine\core.py : 304)，当前打通CUDA和ROCm两个平台，Ascend有支持计划吗？如果有大概是哪个版本？ 可扩展KV特性在对KV的分配上提供更精准的测算估计，应该对性能和运行稳定性提升很大 Alternatives No response Additional context No response
- [PR #22599](https://github.com/vllm-project/vllm-ascend/pull/22599) 已合并
  - 中文：[BugFix] 对齐 Mooncake DCP 路由 with vLLM rank order
  - 原文：[BugFix]: align Mooncake DCP routing with vLLM rank order
  - 说明：vLLM v0.34.0 sorts DCP group members by global rank, while the verified main pin c410543d uses PCP-first ordering. Mooncake Push and Pull now share a worker rank to dcp rank helper that maps worker IDs to the correct KV shards for each vers
- [Issue #23204](https://github.com/vllm-project/vllm-ascend/issues/23204) 进行中
  - 中文：[Bug] 开启--cpu-卸载-gb报错ValueError: get_accelerator_view_from_cpu_tensor is currently not supported in: npu
  - 原文：[Bug]: 开启--cpu-offload-gb报错ValueError: get_accelerator_view_from_cpu_tensor is currently not supported in: npu
- [PR #22670](https://github.com/vllm-project/vllm-ascend/pull/22670) 已合并
  - 中文：[BugFix] 重命名 sparse_flash_attention to sparse_flash_attention_vllm
  - 原文：[BugFix] Rename sparse_flash_attention to sparse_flash_attention_vllm
  - 说明：Main-branch counterpart of 22113. Namespace the bundled SFA CANN implementation as 稀疏 flash 注意力 vllm / SparseFlashAttentionVllm to 避免 collisions with CANN's SFA operator and ACLNN symbols. 更新 SFA implementation paths, OpDef
- [PR #22307](https://github.com/vllm-project/vllm-ascend/pull/22307) 已合并
  - 中文：[Refactor] Make Ascend code paths Model Runner V2 only
  - 说明：Make the Ascend code paths Model Runner V2 only. - 移除 the remaining 运行时 VllmConfig.use v2 model runner branches from the worker, platform, schedulers, 注意力, models, 量化, EPLB, KV-trace, and patch code. - Drop V1-only u
- [PR #22383](https://github.com/vllm-project/vllm-ascend/pull/22383) 已合并
  - 中文：[BugFix] 修复 SFA C16 with CANN 9.3 SparseFlashMla
  - 原文：[BugFix] Fix SFA C16 with CANN 9.3 SparseFlashMla
  - 说明：CANN 9.3.0 returns a 2048-entry SparseFlashMla plan. Allocate persistent storage for the entire plan in SFA and pass a view sized to the native plan, including legacy 1024-entry plans. Call the CANN 注意力 operator directly in SFA so its

#### 2026-11-24

- [PR #22742](https://github.com/vllm-project/vllm-ascend/pull/22742) 已合并
  - 中文：[Feature][KV Pool] 启用 预填充 KV 卸载 for GLM-5.3
  - 原文：[Feature][KV Pool] Enable prefill KV offload for GLM-5.3
  - 说明：启用 GLM-5.3 预填充 KV 卸载 with BF16 and FP8 C8. For single-group 卸载, reshape the 共享 slot to match the component layout with 卸载 disabled so P/D can use the same transfer layout. Mooncake Push with 卸载 depends on 218
- [PR #21399](https://github.com/vllm-project/vllm-ascend/pull/21399) 已合并
  - 中文：[BugFix][Quantization] Pad odd W4A8-MXFP4 MoE down_proj scale groups under TP
  - 说明：AscendW4A8MXFPDynamicFusedMoEMethod.process 权重 after 加载 reshapes w2 权重 scale 's last dimension into pairs of MX groups. A TP shard can leave intermediate size per partition // group size odd (e.g. moe intermediate size=2304 ,
- [Issue #23010](https://github.com/vllm-project/vllm-ascend/issues/23010) 已关闭
  - 中文：Daily test failure on 2026-11-24 12:00 - run 45323293673 - please check
  - 说明：<!-- vllm-ascend-daily:45323293673 -- Schedule Daily Tests Run 45323293673 UT <!-- daily-failure:04c0e079981f3f868829a045a2d9374d3f1626a7290b8f969bc0b0f4be6f7b53 -- - run-all-tests (v0.33.0) / a3-2 card-(part 2-5) <!-- daily-failure:92f17b7
- [Issue #6424](https://github.com/vllm-project/vllm-ascend/issues/6424) 已关闭
  - 中文：[Bug] vLLM-Ascend: bge-m3推理请求客户端卡死，服务端显示200 OK
- [PR #23026](https://github.com/vllm-project/vllm-ascend/pull/23026) 已合并
  - 中文：[BugFix] 将 PR 插槽映射 tests 与管理器块语义对齐
  - 原文：[BugFix] Align PR slot mapping tests with manager block semantics
  - 说明：After 20758 移除 内核 block sizes from the slot-mapping 内核, the PR E2E copy still passed the old positional argument. This shifts the remaining arguments and assigns CP SIZE twice, failing all eight CP variants with: The failure wa
- [PR #22942](https://github.com/vllm-project/vllm-ascend/pull/22942) 已合并
  - 中文：[BugFix] Construct the Qwen4Exp PLE once with 预填充 context parallelism
  - 原文：[BugFix] Construct the Qwen4Exp PLE once with prefill context parallelism
  - 说明：During Qwen4Exp initialization with PCP 启用, the decoder builds a base PLE, allocates its host embedding table and registers it. The Ascend backbone then deletes the registration and constructs a PCP PLE for the same layer. This repeats
- [PR #23004](https://github.com/vllm-project/vllm-ascend/pull/23004) 已合并
  - 中文：[BugFix][v0.32.0rc] Make KV transfer QoS opt-in and allow priorities 0–7
  - 说明：Backports 22229 ( 0c002b4 ) from releases/v0.30.0 to releases/v0.32.0rc . The only cherry-pick conflict was in tests/ut/distributed/ascend store/test backend.py . The Memcache QoS 5 test keeps the release branch's MagicMock() fixture and ta
- [PR #17579](https://github.com/vllm-project/vllm-ascend/pull/17579) 已合并
  - 中文：[Performance][EPLB] 优化 expert mapping and load recording
  - 原文：[Performance][EPLB] Optimize expert mapping and load recording
  - 说明：In Model Runner V2, EPLB maps each token’s top-k logical expert IDs to physical experts and records how many tokens each local expert processed. On main, the map 内核 uses a 修复 tile of 256 assignments for both 解码 and 预填充, and t
- [Issue #23035](https://github.com/vllm-project/vllm-ascend/issues/23035) 进行中
  - 中文：[Bug] MRv2 EPLB drops or accumulates owner-side expert load across idle and mixed-phase DP ranks on non-AllGather paths
  - 原文：[Bug]: MRv2 EPLB drops or accumulates owner-side expert load across idle and mixed-phase DP ranks on non-AllGather paths
- [PR #22542](https://github.com/vllm-project/vllm-ascend/pull/22542) 已合并
  - 中文：[BugFix] Skip multimodal lookup on empty MRV2 PCP ranks
  - 说明：A short multimodal 预填充 can leave an MRV2 PCP rank with zero local tokens. If that rank's empty query window falls inside an image placeholder, the vLLM encoder runner asserts before the rank can enter the padded token embedding collecti
- [PR #22231](https://github.com/vllm-project/vllm-ascend/pull/22231) 已合并
  - 中文：[BugFix][MRV2] (lmhead): Bound dummy MTP sampling by synchronized DP request capacity
  - 原文：[BugFix][MRV2](lmhead): Bound dummy MTP sampling by synchronized DP request capacity
  - 说明：修复 MTP draft LMHead TP capacity errors when a FULL target graph pads an idle DP batch to more request slots than the synchronized real request count. Keep LMHead capacity derived from dp sync state.num reqs. In the Ascend 预填充() overrid
- [PR #22447](https://github.com/vllm-project/vllm-ascend/pull/22447) 已合并
  - 中文：[Refactor][Worker] Reuse inherited 权重 transfer helpers
  - 原文：[Refactor][Worker] Reuse inherited weight transfer helpers
  - 说明：Follow-up to 20865. 移除 the NPUWorker overrides for check 权重 transfer engine , init 权重 transfer engine , and 权重 checksum 前缀 , so the worker uses the equivalent GPUWorker implementations. 权重 transfer initialization sti
- [PR #22914](https://github.com/vllm-project/vllm-ascend/pull/22914) 已合并
  - 中文：[BugFix][CI] Handle pytest collection skips in selected device tests
  - 说明：In the selected-device test runner, report SKIPPED when pytest returns exit code 5 and its collection summary reports zero items and at least one skip. The job can then continue to the next target. Empty collections without skips and pytest
- [PR #20629](https://github.com/vllm-project/vllm-ascend/pull/20629) 已合并
  - 中文：[Feature] 启用 A5 chunk32 GDN 预填充 with prebuilt 元数据
  - 原文：[Feature] Enable A5 chunk32 GDN prefill with prebuilt metadata
  - 说明：启用 A5 chunk32 GDN 预填充 with compacted host descriptors built once per 元数据 batch and reused across layers. The same A5-only hardware capability gates descriptor construction, raw-beta 路由, and the adaptor's chunk-size selecti
- [PR #22938](https://github.com/vllm-project/vllm-ascend/pull/22938) 已合并
  - 中文：[BugFix] Revert 融合 rotated Engram gate on A3 (#21660)
  - 原文：[BugFix] Revert Fuse rotated Engram gate on A3 (#21660)
  - 说明：[] This reverts commit 984ee29a6341c7e04ec5d418614b2d05ca36c63f. --- 清单 Testing - Boundary / edge-case coverage : I reviewed whether this change involves boundary conditions (e.g. empty
- [PR #21019](https://github.com/vllm-project/vllm-ascend/pull/21019) 已合并
  - 中文：[Refactor] 迁移 MLA DCP graph parameter 更新 to UpdatableGraph
  - 原文：[Refactor] Migrate MLA DCP graph parameter updates to UpdatableGraph
  - 说明：Refactor MLA DCP ACL graph parameter 更新 to use UpdatableGraph. This moves captured 注意力 task management into the graph and reduces manual graph parameter bookkeeping. No. This is an i
- [PR #22902](https://github.com/vllm-project/vllm-ascend/pull/22902) 已合并
  - 中文：[Feature][MoE] 启用 CANN MegaMoe on Atlas A2
  - 原文：[Feature][MoE] Enable CANN MegaMoe on Atlas A2
  - 说明：Atlas A2 ships the CANN MegaMoe operator for the INT quant paths (arch22 内核, e.g. mega moe 内核 a2 bf16 w4a8.hpp ), but vllm-ascend keeps three doors closed on A2: 1. the A2 HardwareProfile does not grant HardwareCapability.CANN MEGA
- [PR #22822](https://github.com/vllm-project/vllm-ascend/pull/22822) 已合并
  - 中文：[Feature] Integrate Ascend sleep mode backend
  - 说明：对齐 vLLM Ascend sleep mode with the upstream pluggable sleep-backend interface (vllm-project/vllm 44074). Today NPUWorker.sleep/wake up talks to CaMemAllocator directly. Upstream now dispatches sleep through SleepModeBackend and SleepMode
- [PR #22787](https://github.com/vllm-project/vllm-ascend/pull/22787) 已合并
  - 中文：[BugFix] Reassemble SSE frames in the PD load balance proxies
  - 说明：[DONE] Fixes 22478. The PD disaggregation load balance proxies parsed each network chunk of the 解码 backend's response on its own: The 解码 backend answers with SSE ( data: {json} frames terminated by data: ), but the network does not
- [PR #22412](https://github.com/vllm-project/vllm-ascend/pull/22412) 已合并
  - 中文：[Refactor][xlite] XliteWorker inherits NPUWorker.init_device via a _make_model_runner hook
  - 说明：XliteWorker.init device was a hand-copy of NPUWorker.init device whose only real difference was runner selection. The copy had drifted — it dropped register ascend fla customop() (latent: no xlite-supported architecture consumes FusedRMSNor

#### 2026-11-23

- [PR #22973](https://github.com/vllm-project/vllm-ascend/pull/22973) 已合并
  - 中文：[BugFix] drive dsh through an OpenAI-protocol gateway provider patch
  - 说明：Follow-up to 22971 (already merged). The 22198 review failure ( AUTH 401 ) is a protocol mismatch, not a bad key: dsh's built-in DeepSeek route speaks the Anthropic Messages protocol ( POST /v1/messages + x-api-key ), while the AI REVIEW AP
- [PR #22747](https://github.com/vllm-project/vllm-ascend/pull/22747) 已合并
  - 中文：[Feature] Unify PCP and PP arguments in the external DP launcher
  - 说明：The external DP example only accepts TP, so deployments that also use PCP or PP need their own launcher and template conventions. 新增 --pcp-size and --pp-size , pass TP/PCP/PP together as template arguments 7/8/9, and allocate TP × PCP × PP
- [PR #22956](https://github.com/vllm-project/vllm-ascend/pull/22956) 已合并
  - 中文：[CI] Revert " Verify 精度 against the lower bound only by default (#22679)"
  - 原文：Revert "[CI] Verify accuracy against the lower bound only by default (#22679)"
  - 说明：[CI] Reverts 22679 (" Verify 精度 against the lower bound only by default"). The ge mode as merged verifies acc = baseline , which drops threshold from the lower-bound check. That is stricter than the old range mode on the lower side and
- [PR #22971](https://github.com/vllm-project/vllm-ascend/pull/22971) 已合并
  - 中文：[BugFix] drive dsh through an OpenAI-protocol gateway provider patch
  - 说明：The 22198 review failure ( AUTH 401 ) is a protocol mismatch, not a bad key: dsh's built-in DeepSeek route speaks the Anthropic Messages protocol ( POST /v1/messages + x-api-key ), while the AI REVIEW API gateway only accepts OpenAI style (
- [PR #22960](https://github.com/vllm-project/vllm-ascend/pull/22960) 已合并
  - 中文：[BugFix] ai-review fixes: gh errors, GH_REPO, state trust, finding fallback
  - 说明：ai-review 修复 line, consolidated: 1. gh diagnostics : the orchestrator captured and dropped gh's stderr — on failure it now prints the exact gh error, and GH REPO is pinned so repo inference never depends on cwd (first labeled round on 2219
- [PR #22721](https://github.com/vllm-project/vllm-ascend/pull/22721) 已合并
  - 中文：[BugFix] Use epsilon-free L2 normalization for KDA RecoverSSM
  - 说明：Fixes 22719. Normalize nonzero Q/K to unit L2 norm in RecoverSSM verify, regular commit, and grouped commit on A3 and A5. Preserve zero vectors with a zero-norm guard. Use the independent PyTorch FP64 recurrence as the KDA arithmetic refere
- [PR #22907](https://github.com/vllm-project/vllm-ascend/pull/22907) 已合并
  - 中文：[Feature] Unify A5 cannbot wheel installation on ARM64 and x86_64
  - 说明：切换 the Ubuntu and openEuler A5 images to the canonical Ascend mirror distributions cannbotdsl===0.8.2 and cannbot-arena-net-ops===0.3.0 . Install the same pinned pair on Linux ARM64 and x86 64 so pip selects the native CPython 3.12 whee
- [PR #22720](https://github.com/vllm-project/vllm-ascend/pull/22720) 已合并
  - 中文：[Performance] 迁移 A5 FP8 索引器 to V2 and reuse 元数据 across layers
  - 原文：[Performance] Migrate A5 FP8 indexer to V2 and reuse metadata across layers
  - 说明：A5 FP8 C8 indexing currently uses the older QLI interface in each layer. This change uses CANN V2 and prepares batch 元数据 once per compatible 索引器 缓存 group during 元数据 build, so all layers in the group consume the same result.
- [PR #22761](https://github.com/vllm-project/vllm-ascend/pull/22761) 已合并
  - 中文：[BugFix][Attention] Keep SFA draft 缓存 formats consistent with owner specs
  - 原文：[BugFix][Attention] Keep SFA draft cache formats consistent with owner specs
  - 说明：修复 the SFA mixed-缓存-format inconsistency exposed by the owner-spec migration in 21370. With target INT8 and draft auto/BF16, spec construction now uses the layer implementation's dtype, while packed MRV2 reshape still uses the target-gl
- [Issue #22916](https://github.com/vllm-project/vllm-ascend/issues/22916) 进行中
  - 中文：[Refactor] Eliminate retained input_batch from MRV2 DFlash/DSpark host-tiling replay
  - 原文：[Refactor]: Eliminate retained input_batch from MRV2 DFlash/DSpark host-tiling replay
  - 说明：Motivation 移除 the persistent self.input batch dependency used by Ascend MRV2 DFlash/DSpark FULL replay to rebuild host-side 注意力 元数据 for host tiling and parameter 更新. This follow-up comes from reviewing 22656 at 72b11f73d
- [PR #22319](https://github.com/vllm-project/vllm-ascend/pull/22319) 已合并
  - 中文：[Feature] 新增 AI review POC with gray release
  - 原文：[Feature] Add AI review POC with gray release
  - 说明：Implements phase 2 of the AI review RFC ( 21451): a label-triggered deep review agent behind a small-scope gray release. CODEOWNERS auto-路由 ( 21062) and gemini-code-assist first-pass screening are live; this adds the opt-in deep review
- [PR #20796](https://github.com/vllm-project/vllm-ascend/pull/20796) 已合并
  - 中文：[BugFix] 支持 batch-共享 with adaptive verification
  - 原文：[BugFix] Support batch-shared with adaptive verification
  - 说明：This PR adds 支持 for batch-sharded sampling combined with adaptive verification. Follow upstream 58466 and 修复 22171 No. 1. Test Overview Item Description --- --- Workload Online 服务, 3
- [PR #22656](https://github.com/vllm-project/vllm-ascend/pull/22656) 已合并
  - 中文：[BugFix][PCP] Use rank-local target batches for DFlash and DSpark profiling
  - 说明：DFlash and DSpark consume a full target context for draft KV precomputation. With target PCP 启用, using the global token budget for target startup profiling also inflates the 预填充 MC2/MegaMoE capacity on each rank. This can 减少 th
- [PR #22903](https://github.com/vllm-project/vllm-ascend/pull/22903) 已合并
  - 中文：[BugFix][CI] 修复 silent checkout failure when 夜间 dispatches with a branch ref
  - 原文：[BugFix][CI] Fix silent checkout failure when nightly dispatches with a branch ref
  - 说明：Manually dispatched multi-node nightlies die silently when vllm ascend ref is a branch name (e.g. the workflow default main ). In checkout src() the script runs under set -euo pipefail and resolves the ref against PR refs: When the ref is m
- [PR #21196](https://github.com/vllm-project/vllm-ascend/pull/21196) 已合并
  - 中文：[Performance] 融合 the mamba 对齐 block-table gather into one Triton 内核 on Ascend
  - 原文：[Performance] Fuse the mamba align block-table gather into one Triton kernel on Ascend
  - 说明：Description Port of vLLM 58737 to vllm-ascend. mamba get 块表 tensor 's "对齐" branch takes the last 1 + num 投机 blocks block-table entries of each request. As PyTorch ops this expands to seven eager 内核 launches over a (
- [PR #22405](https://github.com/vllm-project/vllm-ascend/pull/22405) 已合并
  - 中文：[BugFix] 遵循 per-layer SwiGLU limits in Ascend MoE
  - 原文：[BugFix] Honor per-layer SwiGLU limits in Ascend MoE
  - 说明：Ling routed experts need to apply each layer's configured SwiGLU gate limit after SiLU. This PR adapts the upstream 修复 to Ascend. vLLM 65088 - Select swiglustep for Ling routed layers with a configured limit on v0.33.0 . The factory patch
- [PR #22357](https://github.com/vllm-project/vllm-ascend/pull/22357) 已合并
  - 中文：[BugFix][GLM] Use current PCP batch span for embedding exchange
  - 说明：Fixes 22356. GLM-5.3-Flash MRV2 embedding preparation runs before ForwardContext. The runner already publishes the current PCP-common padded token count through an optional model hook, but both GLM model wrappers omit that hook. The vocabul
- [PR #20289](https://github.com/vllm-project/vllm-ascend/pull/20289) 已合并
  - 中文：[Performance][KV Offload] Delayed batch D2H for 稀疏 KV 卸载 on Model Runner V2
  - 原文：[Performance][KV Offload] Delayed batch D2H for sparse KV offload on Model Runner V2
  - 说明：This PR optimizes the 稀疏 KV 卸载 path on Model Runner V2 with two changes: 1. Delayed block-wise async D2H pipeline — replaces the per-layer synchronous device-to-host KV 拷贝 with a batch pipeline that overlaps the forward pass: -
- [PR #22899](https://github.com/vllm-project/vllm-ascend/pull/22899) 进行中
  - 中文：[BugFix][Ops] Replace hardcoded 压缩器 assert with clear ValueError
  - 原文：[BugFix][Ops] Replace hardcoded compressor assert with clear ValueError
  - 说明：Replace the hardcoded assert in the 压缩器 triton entry point with a clear ValueError , and 新增 cpu-ut covering the guards. Background 压缩器 ( vllm ascend/ops/triton/压缩器/压缩器 triton.py ) is parameterized by hidden dim
- [PR #21831](https://github.com/vllm-project/vllm-ascend/pull/21831) 已合并
  - 中文：[Feature][SpecDecode] 支持 GLM-5.3-Flash DFlash2 and PP
  - 原文：[Feature][SpecDecode] Support GLM-5.3-Flash DFlash2 and PP
  - 说明：Builds on 21439 to 启用 GLM-5.3-Flash DFlash2 with pipeline parallelism in Model Runner V2. - Capture the requested auxiliary hidden states by global layer index and relay them in order through vLLM's existing Eagle3 PP transport. Complet

#### 2026-11-22

- [PR #21437](https://github.com/vllm-project/vllm-ascend/pull/21437) 已合并
  - 中文：[BugFix][KV Transfer] Trim stale Mooncake 预填充 hashes without rehashing the 前缀
  - 原文：[BugFix][KV Transfer] Trim stale Mooncake prefill hashes without rehashing the prefix
  - 说明：Addresses the Hybrid connector portion of 21166. When the 预填充 producer drops the last prompt token, any block hash covering that token becomes stale. The Hybrid connector could retain that hash. Mooncake V1 rebuilt the entire 前缀. Af

#### 2026-11-21

- [PR #22752](https://github.com/vllm-project/vllm-ascend/pull/22752) 已合并
  - 中文：[BugFix] isolate draft 注意力 配置 from target
  - 原文：[BugFix]: isolate draft attention config from target
  - 说明：In vLLM 0.33.0, attn vllm 配置 can return the target model’s VllmConfig directly. When draft 注意力 initializes, assigning the draft’s parallel 配置 to that 共享 object can overwrite the target’s pipeline and 专家并行 settin
- [PR #22429](https://github.com/vllm-project/vllm-ascend/pull/22429) 已合并
  - 中文：[BugFix][v0.30.0] Recognize native packed MXFP4 检查点
  - 原文：[BugFix][v0.30.0] Recognize native packed MXFP4 checkpoints
  - 说明：Backport the native 权重-only recipe 支持 from 22426 to releases/v0.30.0 . Native compressed-tensors 检查点 can contain static, symmetric FP4 权重 in mxfp4-pack-quantized format, with group size 32 and omitted/null activation q
- [PR #22181](https://github.com/vllm-project/vllm-ascend/pull/22181) 已合并
  - 中文：[Feature][Kimi] Compose PCP 预填充 and DCP with DSpark
  - 原文：[Feature][Kimi] Compose PCP prefill and DCP with DSpark
  - 说明：Compose Kimi SFA PCP 预填充 with DCP-sharded caches on the current main implementation, and allow Kimi MLA DSpark to use the same physical DCP group. For a target such as TP1/PP4/PCP8/DCP8, the upstream draft constructor currently revalida

#### 2026-11-20

- [PR #22686](https://github.com/vllm-project/vllm-ascend/pull/22686) 已合并
  - 中文：[BugFix] Match KDA RecoverSSM L2 normalization to native RecurrentKDA on A5
  - 说明：The pinned A5 FLA RecurrentKDA operator normalizes nonzero query and key vectors by their L2 norm. RecoverSSM 新增 1e-6 to the squared norm, which shrank small vectors and 导致 投机 verification outputs and committed states to div
- [PR #20332](https://github.com/vllm-project/vllm-ascend/pull/20332) 已合并
  - 中文：[Feature][Model] 启用 GLM-5.3-Flash NoPE MLA Prolog V3
  - 原文：[Feature][Model] Enable GLM-5.3-Flash NoPE MLA Prolog V3
  - 说明：Automatically select torch npu.npu mla prolog v3 for eligible GLM-5.3-Flash NoPE layers on A2/A3 with dynamic W8A8 projections and INT8 KV 缓存. Preserve the original BF16 索引器 query and existing RoPE behavior; incompatible configuratio
- [PR #22159](https://github.com/vllm-project/vllm-ascend/pull/22159) 已合并
  - 中文：[BugFix][Attention] 修复 GLM DFlash2 FA3 HND caches and target graph warmup
  - 原文：[BugFix][Attention] Fix GLM DFlash2 FA3 HND caches and target graph warmup
  - 说明：Current scope ( 555017b3c ): GLM DFlash2 automatic FA3 selection requires an eager draft ( 投机 配置.enforce eager=true ); the target may still use graph execution. Early FA3 initialization and 已解析-layout binding are retained.
- [PR #21256](https://github.com/vllm-project/vllm-ascend/pull/21256) 已合并
  - 中文：[Feature][KV Pool] 启用 预填充 KV 卸载 for GLM-5.3-Flash
  - 原文：[Feature][KV Pool] Enable prefill KV offload for GLM-5.3-Flash
  - 说明：启用 预填充 KV 卸载 for GLM-5.3-Flash PD producers. AscendStore uses Memcache to save and 恢复 KV while layers rotate through a 共享 NPU backing. Reuse waits for Store saves and outstanding PD reads before overwriting a slot. The
- [PR #22633](https://github.com/vllm-project/vllm-ascend/pull/22633) 已合并
  - 中文：[BugFix] 使用当前的 ABI 主版本恢复合并前的 QSA 准备
  - 原文：[BugFix] Restore pre-fusion QSA preparation with current main ABI
  - 说明：Roll back 22086's QSA preparation fusions on current vLLM Ascend main, using the parent of its first commit 151915c775f9eed9a060c87ceb7291d0b0034157 ( 03f69b977b088680686af6198cc52ab2a5bae542 ) as the preparation baseline. This is the compa
- [PR #22523](https://github.com/vllm-project/vllm-ascend/pull/22523) 已合并
  - 中文：[BugFix] 修复 KDA RecoverSSM 小范数精度
  - 原文：[BugFix] Fix KDA RecoverSSM small-norm accuracy
  - 说明：Fixes 22413. After the A3 fla npu 更新 in 22141, AscendC RecurrentKDA 新增 1e-6 to the squared Q/K norm. RecoverSSM still normalized small nonzero vectors to unit length, which 导致 four A3 夜间 verify-output failures. The same mism
- [PR #22167](https://github.com/vllm-project/vllm-ascend/pull/22167) 已合并
  - 中文：[Performance][KV 传输] 对 Mooncake V2 重复使用上游哈希截断
  - 原文：[Performance][KV Transfer] Reuse upstream hash truncation for Mooncake V2
  - 说明：In Mooncake V2 P/D disaggregation, the producer removes the final prompt token after block hashes have already been computed. The original implementation clears all existing block hashes and rebuilds them for the entire prompt before 前缀
- [PR #21345](https://github.com/vllm-project/vllm-ascend/pull/21345) 已合并
  - 中文：[核心][Misc] 将 Ascend KV 缓存规划移出 kv_cache_utils 补丁
  - 原文：[Core][Misc] Move Ascend KV cache planning out of the kv_cache_utils patch
  - 说明：Summary vLLM's pluggable KVCacheConfigBuilder ( 53558) is available on both supported lanes now that the release lane tracks v0.33.0, so the monkey patch no longer needs to carry Ascend's KV-缓存 planning decisions. - AscendKVCacheConfigBu
- [PR #21498](https://github.com/vllm-project/vllm-ascend/pull/21498) 已合并
  - 中文：[Feature] 为 SP 启用层级 BF16 MM ReduceScatter
  - 原文：[Feature] Opt-in layer-level BF16 MM ReduceScatter for SP
  - 说明：Under 序列 parallelism (SP), every 注意力 O-projection on MiniMax M3 is a TP-sharded GEMM immediately followed by a ReduceScatter. This PR installs a layer-level SequenceParallelMMReduceScatterOp on those projections so the GEMM and
- [Issue #22653](https://github.com/vllm-project/vllm-ascend/issues/22653) 进行中
  - 中文：[Bug]：【KV 传输】非分层 Mooncake KV 池 + DCP>1 在长提示下失败：DlHcclBatchPut hccl_result=1 → -800 (A3, v0.30.0)
  - 原文：[Bug]: [KV Transfer] Non-layerwise Mooncake KV pool + DCP>1 fails on long prompts: DlHcclBatchPut hccl_result=1 → -800 (A3, v0.30.0)
- [PR #21860](https://github.com/vllm-project/vllm-ascend/pull/21860) 已合并
  - 中文：[Feature][模型] 添加 MiniMax-M3 Union attention，并提供原生回退
  - 原文：[Feature][Model] Add MiniMax-M3 Union attention with native fallback
  - 说明：新增 Union 稀疏 预填充 注意力 for MiniMax-M3/M3.1 on Ascend A2, A3 and A5. Union 合并 up to eight adjacent queries within each request while preserving each query's selected KV blocks and causal mask. The matching optional operators
- [PR #21329](https://github.com/vllm-project/vllm-ascend/pull/21329) 已合并
  - 中文：[Refactor][MRV2][注意] Refactor MLA 解码，带 UpdatableGraph
  - 原文：[Refactor][MRV2][Attention] Refactor MLA Decode with UpdatableGraph
  - 说明：Refactors MLA 解码 graph capture and replay in vllm ascend/注意力/mla v1.py to use UpdatableGraph . The previous AscendMLAImpl.更新 graph params() path rebuilt captured FIA calls from parallel parameter, handle, and event lists, so u
- [PR #22206](https://github.com/vllm-project/vllm-ascend/pull/22206) 已合并
  - 中文：[BugFix][Scheduler] 将已复制的调度器与上游编码器输入处理同步
  - 原文：[BugFix][Scheduler] Sync copied schedulers with upstream encoder input handling
  - 说明：The Balance ( patch balance schedule.py ), DyntraLB and Recompute schedulers each keep a local copy of upstream 调度器.schedule() , so upstream fixes inside that method do not reach them. This PR syncs three upstream changes into the cop
- [PR #22510](https://github.com/vllm-project/vllm-ascend/pull/22510) 已合并
  - 中文：[BugFix][v0.32.0rc] 在 MRV2 PCP 排名为空时跳过多模态查找
  - 原文：[BugFix][v0.32.0rc] Skip multimodal lookup on empty MRV2 PCP ranks
  - 说明：A short multimodal 预填充 can leave a PCP rank with no local tokens. In MRV2 that rank may still carry a placeholder request. Looking up its empty window inside an image span trips the image-slice assertion before the rank can join the tok
- [PR #22426](https://github.com/vllm-project/vllm-ascend/pull/22426) 已合并
  - 中文：[BugFix][Quantization]识别原生打包的MXFP4检查点
  - 原文：[BugFix][Quantization] Recognize native packed MXFP4 checkpoints
  - 说明：Native compressed-tensors 检查点 can contain static, symmetric FP4 权重 in mxfp4-pack-quantized format, with group size 32 and omitted/null activation 量化. Ascend rejects this recipe with No compressed-tensors compatible qu
- [PR #22499](https://github.com/vllm-project/vllm-ascend/pull/22499) 已合并
  - 中文：[BugFix][v0.32.0rc] 回溯移植回收 KV 准入修复（#21107）
  - 原文：[BugFix][v0.32.0rc] Backport recycling KV admission fix (#21107)
  - 说明：Backport ( 466cecf943b68a736dfca463cc01a209d7cfb5f9 ) to releases/v0.32.0rc . Async 预填充 can admit too many requests after long 前缀-缓存 hits because sliding-window and chunked-local KV tables contain NULL 前缀 entries and 共享 b
- [PR #22350](https://github.com/vllm-project/vllm-ascend/pull/22350) 已合并
  - 中文：[BugFix] 处理 DSpark SWA 指数中的填充图表行
  - 原文：[BugFix] Handle padded graph rows in DSpark SWA indices
  - 说明：修复 DSpark SWA indices when a captured graph keeps a 修复 output row count while the number of active token rows decreases. - PyTorch fallback: for either caller-provided buffer or indices output , clone and pad the repeat counts to the fi
- [PR #19841](https://github.com/vllm-project/vllm-ascend/pull/19841) 已合并
  - 中文：[Performance] 使用标准张量并行性构建精细嵌入和语言模型头TP
  - 原文：[Performance] Compose fine-grained embedding & LM head TP with standard tensor parallelism
  - 说明：Fine-grained TP shards vocabulary 权重 along the data-parallel axis . When stacked on standard 张量并行 size 1 , the embedding and LM head knobs used to replace the standard TP sharding with an equal-size fine-grained shard, so ev
- [PR #22157](https://github.com/vllm-project/vllm-ascend/pull/22157) 已合并
  - 中文：[Feature][KV 传输] 在 MooncakeConnectorV2 中支持 KV 共享图层
  - 原文：[Feature][KV Transfer] Support KV-sharing layers in MooncakeConnectorV2
  - 说明：A layer that reads another layer's KV 缓存 declares kv sharing target layer name . It owns no blocks, so it has no KV 缓存 tensors entry, but the model runner still registers it with the connector, bound to its owner's 缓存. MooncakeConn
- [Issue #22610](https://github.com/vllm-project/vllm-ascend/issues/22610) 进行中
  - 中文：[Bug]：AscendStoreConnector 异步 KV 加载完成筛选可以保留 KV 块并阻止接收
  - 原文：[Bug]: AscendStoreConnector async KV load completion filtering can retain KV blocks and stall admission

#### 2026-11-19

- [PR #22191](https://github.com/vllm-project/vllm-ascend/pull/22191) 已合并
  - 中文：[Feature] 添加具有托管规模的INT8 GLM5.3-Flash KPool索引器
  - 原文：[Feature] Add INT8 GLM5.3-Flash KPool indexer with managed scales
  - 说明：新增 an opt-in INT8 PoolKeyIndexer path for GLM-5.3-Flash on A3. --注意力-配置.索引器 kv dtype int8 quantizes compressed keys and queries with FP16 per-vector scales, then calls torch.ops.cann ops transformer.pool key 索引器 with quan
- [PR #22156](https://github.com/vllm-project/vllm-ascend/pull/22156) 已合并
  - 中文：[Bugfix][SpecDecode] 修复 FULL-graph DSpark 和 DFlash 解码中的注意力元数据不匹配问题
  - 原文：[Bugfix][SpecDecode] Fix attention metadata mismatch in FULL-graph DSpark and DFlash decoding
  - 说明：Fixes 注意力 request-元数据 mismatches during FULL-graph 投机解码 with padded batches. The service can start successfully, then fail during inference when the active request count no longer fills the selected draft graph. T
- [PR #22164](https://github.com/vllm-project/vllm-ascend/pull/22164) 已合并
  - 中文：[Attention][Feature] 支持 Step5 flash-注意力-npu (FA3) on A5 (950) NPU
  - 原文：[Attention][Feature] Support Step5 flash-attention-npu (FA3) on A5 (950) NPU
  - 说明：启用 ecosystem flash-注意力-npu (FA3) for compatible Step5 注意力 on A5. - 启用 the Step5 FA3 path only when both the A5 hardware and Step5 model requirements are met, preserving existing 路由 for other models and hardware. - I
- [PR #21921](https://github.com/vllm-project/vllm-ascend/pull/21921) 已合并
  - 中文：[Ops][Feature] 在分段 CUDAGraph 模式下启用静态和超级内核
  - 原文：[Ops][Feature] Enable static & super kernel under PIECEWISE cudagraph mode
  - 说明：cudagraph mode=PIECEWISE is the default cudagraph mode, but the static / super 内核 flags were force-disabled for it, and the static 内核 sym range only covered 解码 batch sizes — so 预填充-shaped pieces never got compiled. Two coupl
- [PR #22235](https://github.com/vllm-project/vllm-ascend/pull/22235) 已合并
  - 中文：[Feature][模型] 在 A5 上采用带强制分块支持的融合 MsaIndexScore TopK
  - 原文：[Feature][Model] Adopt fused MsaIndexScore TopK with forced-block support on A5
  - 说明：The CANN MsaIndexScore operator gained a block-TopK fusion ( return choice=1 ) in cann/ops-transformer 15456. When return choice=1 is set, the operator performs the TopK inside its score pass, after the ApplyLocalMaskUb epilogue that applie
- [PR #22187](https://github.com/vllm-project/vllm-ascend/pull/22187) 已合并
  - 中文：[Performance] 优化 A3 HC 前后内核
  - 原文：[Performance] Optimize A3 HC pre and post kernels
  - 说明：优化 the 显存-based HC pre/post operators used by DeepSeek hyper-connections on A3. - Route external pre mix and the returned pre through the existing small-batch and MPMD HC pre paths, with aligned UB rows and explicit copy synchroni
- [PR #22200](https://github.com/vllm-project/vllm-ascend/pull/22200) 已合并
  - 中文：[BugFix] 修复细粒度嵌入 TP 在空闲 DP 排名时挂起的问题
  - 原文：[BugFix] Fix fine-grained embedding TP hangs with idle DP ranks
  - 说明：With fine-grained embedding TP 启用, MRV2 can 挂起 when some DP ranks have real requests while others execute dummy batches. For multimodal models or prompt embeddings, real ranks perform the embedding lookup during input preparation, bu
- [PR #22216](https://github.com/vllm-project/vllm-ascend/pull/22216) 已合并
  - 中文：[BugFix][KV 池] 修复分层池化中的不正确 PP 排名（与 vLLM v0.33 兼容，未合并 #65539），并添加 DFlash 支持
  - 原文：[BugFix][KV Pool] Fix incorrect PP ranks in layerwise pooling (compatible with vLLM v0.33 without #65539 merged) and add DFlash support
  - 说明：Follow-up to 22183, with @bowgneo credited as co-author. This PR fixes two issues: 1. Incorrect layer ranges in layerwise 池化 when PP and PCP are both 启用. In vLLM v0.33 without the upstream 修复 from vllm-project/vllm 65539, the PP
- [PR #20927](https://github.com/vllm-project/vllm-ascend/pull/20927) 已合并
  - 中文：[Performance][Attention] 优化 fused_sparse_attention_overlap 内核 on A3
  - 原文：[Performance][Attention] Optimize fused_sparse_attention_overlap kernel on A3
  - 说明：The 融合 稀疏 注意力 重叠 operator (poolingSFA) uses KV 卸载, but the current 内核 is not fully optimized: the H2D 通信 takes a long time, 通信 and computation are not well overlapped, and the hardware resour
- [PR #22273](https://github.com/vllm-project/vllm-ascend/pull/22273) 已合并
  - 中文：[BugFix][v0.32.0rc] 修复MRV2区块验证残余质量发射网格
  - 原文：[BugFix][v0.32.0rc] Fix MRV2 block verification residual-mass launch grid
  - 说明：修复 an uninitialized residual-mass read when Model Runner V2 uses block verification with draft logits on releases/v0.32.0rc . In vLLM v0.32.0, compute local residual mass 内核 skips the final bonus row with logit idx + 1 = tl.num program
- [PR #22204](https://github.com/vllm-project/vllm-ascend/pull/22204) 已合并
  - 中文：[Refactor][Quantization] 删除过时的 is_layer_skipped match_mode 填充程序
  - 原文：[Refactor][Quantization] Drop obsolete is_layer_skipped match_mode shim
  - 说明：AscendFp8Config. is layer skipped() gates the match mode= keyword behind the module-level IS LAYER SKIPPED SUPPORTS MATCH MODE , computed once at import time from inspect.signature(is layer skipped) . That shim came in with the GLM-5.3-Flas
- [PR #22062](https://github.com/vllm-project/vllm-ascend/pull/22062) 已合并
  - 中文：[Feature] 为 Ascend A2/A3 添加 HiSparse KV 卸载支持
  - 原文：[Feature] Add HiSparse KV Offloading Support for Ascend A2/A3 
  - 说明：Extends the existing HiSparse KV offloading implementation to Ascend A2/A3 through a 共享 arch22 内核 path and native INT8 KV 缓存 支持. Long-context inference can remain constrained by KV 缓存 显存 even when 注意力 accesses o
- [PR #22108](https://github.com/vllm-project/vllm-ascend/pull/22108) 已合并
  - 中文：[BugFix] 在 DFlash 草稿加载后保留目标 MegaMoE 状态
  - 原文：[BugFix] Preserve target MegaMoE state after DFlash draft loading
  - 说明：On GLM-5.3 预填充 with DFlash2, PCP=8, and 启用 融合 mc2=2 , the draft is validated with PCP=1 and drops 融合 MC2. Publishing that draft 配置 over the worker's target state made target profiling fall back from CANN MegaMoE. The fallb
- [Issue #22437](https://github.com/vllm-project/vllm-ascend/issues/22437) 进行中
  - 中文：[RFC]：用于推理预填充的 MoonEP 冗余专家负载均衡
  - 原文：[RFC]:  MoonEP redundant-expert load balancing for inference prefill
  - 说明：Expert-parallel MoE places each expert on exactly one rank. Every token is routed to its top-K experts, so a rank's work is set by how many routed rows land on the experts it owns. Real traffic is not uniform: in the workloads below the per
- [PR #19828](https://github.com/vllm-project/vllm-ascend/pull/19828) 已合并
  - 中文：[BugFix][RLHF] 修复 GLM-5.3-Flash 重新加载缓存，并添加双卡 IPC 覆盖
  - 原文：[BugFix][RLHF] Fix GLM-5.3-Flash reload caches and add two-card IPC coverage
  - 说明：新增 GLM-5.3-Flash to the existing TP=2 unpacked IPC 权重-transfer test and 修复 the startup/reload failures it exposed: - Skip construction of a zero-width 索引器 RoPE while retaining the 索引器. The 索引器 condition uses its rotary dim
- [Issue #22413](https://github.com/vllm-project/vllm-ascend/issues/22413) 进行中
  - 中文：[Bug]：修复 KDA RecoverSSM 小范式准确性回归，并恢复跳过的 tests
  - 原文：[Bug]: Fix KDA RecoverSSM small-norm accuracy regression and restore skipped tests
- [PR #21691](https://github.com/vllm-project/vllm-ascend/pull/21691) 已合并
  - 中文：[BugFix] 修复 incompatibility of Dspark's static 内核 compliation allow list
  - 原文：[BugFix] Fix incompatibility of Dspark's static kernel compliation allow list
  - 说明：This PR fixes StaticKernel compilation for DSpark 投机解码 in vLLM Ascend. DSpark uses different query lengths for CUDA Graph capture: Draft model: num spec tokens tokens per request. Target model: num spec tokens + 1 tokens per
- [PR #22194](https://github.com/vllm-project/vllm-ascend/pull/22194) 已合并
  - 中文：[BugFix][v0.32.0rc] Order V4.1 replay 元数据 and reuse visibility
  - 原文：[BugFix][v0.32.0rc] Order V4.1 replay metadata and reuse visibility
  - 说明：Extract the independent bounded-replay stream ordering and visibility reuse from 20508 onto releases/v0.32.0rc (base 2dd5b2b2d ). - At PCP=1, defer compact replay 元数据 tasks to the existing target 元数据 producer stream. The producer
- [PR #21346](https://github.com/vllm-project/vllm-ascend/pull/21346) 已合并
  - 中文：[BugFix][Observability] Soft-purge detect IO on 禁用; keep prompts
  - 原文：[BugFix][Observability] Soft-purge detect IO on disable; keep prompts
  - 说明：Summary - on disabled : ConfigBackedDetector calls AnomalyDetector.on disabled() on 启用 True→False. Stateful detectors ( token repeat / spec acceptance / logits finite ) clear private windows; 共享 Store IO stays untouched on partial
- [Issue #22390](https://github.com/vllm-project/vllm-ascend/issues/22390) 进行中
  - 中文：[RFC]：支持原生FP8每块（128x128）权重
  - 原文：[RFC]: Support native FP8 per-block (128x128) weights
  - 说明：[128, 128] Motivation. More and more models are now published directly in FP8: 配置.json carries quant method: "fp8" together with 权重 block size: , e.g. Qwen/Qwen3.8-27B-FP8, zai-org/GLM-5.3-Flash, and the multimodal/MoE variants of t

#### 2026-11-18

- [PR #22229](https://github.com/vllm-project/vllm-ascend/pull/22229) 已合并
  - 中文：[BugFix][v0.30.0] Make KV transfer QoS opt-in and allow priorities 0–7
  - 说明：This is the v0.30.0 release-branch counterpart of the mainline change in 22334. Both PRs implement the same temporary workaround: omit the default QoS override when the service leaves QoS unspecified, and allow explicit priorities 0–7 with
- [PR #22048](https://github.com/vllm-project/vllm-ascend/pull/22048) 已合并
  - 中文：[Performance] 启用 in-内核 Q/K L2 normalization for GLM chunk KDA
  - 原文：[Performance] Enable in-kernel Q/K L2 normalization for GLM chunk KDA
  - 说明：Follow up on 20873 by enabling use qk l2norm in 内核=True for GLM chunk KDA, so Q/K L2 normalization runs inside the 内核. 合并 prerequisite: upgrade the project's FLA-NPU dependency stack from 26.9.1 to 26.10.0 before merging. (satisf
- [PR #22074](https://github.com/vllm-project/vllm-ascend/pull/22074) 已合并
  - 中文：[BugFix] Preserve draft LM-head TP for DFlash2 and DSpark
  - 说明：DFlash2 fails at construction when finegrained tp 配置.lmhead 张量并行 size 1 . Its candidate selector bypasses the ordinary draft-logits hook, so enabling the flag alone does not 对齐 the different requests owned by DP ranks. Qwe
- [PR #21371](https://github.com/vllm-project/vllm-ascend/pull/21371) 已合并
  - 中文：[Ops][Feature] 新增 KV Pool pre-deployment environment dependencies checker
  - 原文：[Ops][Feature] Add KV Pool pre-deployment environment dependencies checker
  - 说明：Refs 21332 This PR introduces an offline, rule-driven pre-deployment environment dependencies checker for the KV 缓存 Pool. The tool validates hardware, 运行时, network, storage, and software dependencies, then produces actionable TEXT an
- [Issue #22323](https://github.com/vllm-project/vllm-ascend/issues/22323) 进行中
  - 中文：[Feature] 对齐 Ascend V2 init_speculator dispatch with upstream vLLM
  - 原文：[Feature]: Align Ascend V2 init_speculator dispatch with upstream vLLM
  - 说明：Refactor Model Runner V2's init speculator() in vLLM Ascend so the main branch follows upstream vLLM's speculator selection. Upstream reads 投机 配置.speculator 配置.speculator class , which already identifies the implementation
- [PR #22305](https://github.com/vllm-project/vllm-ascend/pull/22305) 已合并
  - 中文：[BugFix] 修复 合并 conflict labeler concurrency group so PRs do not cancel each other
  - 原文：[BugFix] Fix merge conflict labeler concurrency group so PRs do not cancel each other
  - 说明：The PR-side debounce 新增 to the 合并 conflict labeler in 22264 keyed the concurrency group on github.event.pull request.head ref . For pull request target runs that expression evaluated empty, so every run fell back to the 共享 refs/he
- [PR #21634](https://github.com/vllm-project/vllm-ascend/pull/21634) 已合并
  - 中文：[Performance] Prepare Qwen4Exp QSA inputs once in MRV2
  - 说明：Summary Move Qwen4Exp 解码-time input preparation out of the model hot path and into the model-specific MRV2 input adapter: - prepare GBSA 元数据 before the GBSA operator; - prepare LightningIndexerV2 元数据 before the 索引器 operato
- [PR #21314](https://github.com/vllm-project/vllm-ascend/pull/21314) 已合并
  - 中文：[Refactor][KV Pool] Refactor layerwise KV 池化 into data-plane strategies
  - 原文：[Refactor][KV Pool] Refactor layerwise KV pooling into data-plane strategies
  - 说明：Isolate the plane-specific logic of the layerwise AscendStore KV pool behind an explicit data-plane interface, deduplicate the idioms both backend protocols had re-implemented, and delete two generations of unreachable legacy transfer paths
- [Issue #7088](https://github.com/vllm-project/vllm-ascend/issues/7088) 已关闭
  - 中文：[Bug] MoE 权重 加载 error with Ascend W4A8 量化
  - 原文：[Bug]: MoE weight loading error with Ascend W4A8 quantization
- [PR #22289](https://github.com/vllm-project/vllm-ascend/pull/22289) 已合并
  - 中文：[Community] nominate AuroraEmiya as committer
  - 说明：✅ Review Quality: He has reviewed 113 PRs, with a strong focus on Triton operators. His reviews help maintain consistent standards for operator correctness, performance, testing, and documentation, demonstrating a deep understanding of Tr
- [Issue #2297](https://github.com/vllm-project/vllm-ascend/issues/2297) 已关闭
  - 中文：[Bug] torchair报错
  - 原文：[Bug]: torchair报错
- [PR #21375](https://github.com/vllm-project/vllm-ascend/pull/21375) 已合并
  - 中文：[Refactor][Observability] Merged due bus for dump + CPU/Gloo only
  - 说明：Summary - Reuse the last-PP TP merged due bus for dump delivery even when hot-reload is off ( 配置 due stays false); replace TP dump claim with local stash for tp<=1 ; delete dead sync due bits / sync task bus . - Pin remaining due-bit co
- [PR #22279](https://github.com/vllm-project/vllm-ascend/pull/22279) 已合并
  - 中文：[Community] nominate zhangxinyuehfad as committer
  - 说明：He is nominated primarily for his professional expertise in CI/CD infrastructure and release engineering, his key contributions to the 精度 evaluation and reporting system, 夜间 and 每周 回退 pipelines, multi-hardware deliver
- [PR #22272](https://github.com/vllm-project/vllm-ascend/pull/22272) 已合并
  - 中文：[Community] nominate winson-00178005 as committer
  - 说明：✅Review Quality: 31 PR reviewed and 48 PR commented in the main repository: Three of them are worth calling out. Each is a silent correctness risk rather than a style comment: 1. PR 10802, PD disaggregation. pd tp ratio is computed as pre
- [PR #22269](https://github.com/vllm-project/vllm-ascend/pull/22269) 已合并
  - 中文：[Community] nominate lcfenglinwan as committer
  - 说明：I would like to nominate @lcfenglinwan as a vLLM Ascend maintainer for the 量化 and DeepSeek 稀疏 注意力 / MoE domains. He has been a sustained, high-signal contributor since early 2026 and has become one of the busiest reviewe
- [PR #22264](https://github.com/vllm-project/vllm-ascend/pull/22264) 已合并
  - 中文：[Community] nominate zhenwenqi2024 as committer
  - 说明：Zhen Wenqi is a candidate for vLLM Ascend Maintainer. Since June 2025, he has contributed to NPU ModelRunner, context parallelism, and MoE execution. His work has focused on reusing upstream interfaces for 共享 logic and keeping Ascend-sp
- [PR #22242](https://github.com/vllm-project/vllm-ascend/pull/22242) 已合并
  - 中文：[Community] nominate drslark as committer
  - 说明：He has made sustained contributions to vLLM-Ascend, particularly in 投机解码. Beyond feature development, he has actively participated in code reviews, upstream alignment, and issue discussions. - ✅ Review Quality: He has submit
- [Issue #22241](https://github.com/vllm-project/vllm-ascend/issues/22241) 进行中
  - 中文：[Bug] serve LiquidAI/d1-3B curl /v1/systemone raise 500 Internal Server Error
  - 原文：[Bug]: serve LiquidAI/d1-3B  curl /v1/systemone raise 500 Internal Server Error
- [PR #22237](https://github.com/vllm-project/vllm-ascend/pull/22237) 已合并
  - 中文：[Community] nominate pisceskkk as committer
  - 说明：He has made sustained contributions to vLLM-Ascend, particularly in 投机解码. Beyond feature development, he has actively participated in code reviews, upstream alignment, and issue discussions. - ✅ Review Quality: He has submit
- [PR #22223](https://github.com/vllm-project/vllm-ascend/pull/22223) 已合并
  - 中文：[Community] nominate Ronald1995 as committer
  - 说明：He has demonstrated exceptional technical leadership, particularly in driving RLHF (Reinforcement Learning from Human Feedback) and post-training infrastructure on Ascend NPUs, alongside sustained core engine development and rigorous code r

#### 2026-11-17

- [PR #21893](https://github.com/vllm-project/vllm-ascend/pull/21893) 已合并
  - 中文：[BugFix][Quantization] Fail fast on MXFP 检查点 for devices without an MX matmul
  - 原文：[BugFix][Quantization] Fail fast on MXFP checkpoints for devices without an MX matmul
  - 说明：Refs 21604 MXFP-quantized ModelSlim 权重 检查点 ( W8A8 MXFP8 , W4A8 MXFP , W4A4 MXFP4 , W4A16 MXFP4 ) always quantize with the A5 MX 内核, so they can only execute on Ascend 950. On A2/A3 the failure used to surface deep inside wei
- [PR #21370](https://github.com/vllm-project/vllm-ascend/pull/21370) 已合并
  - 中文：[Refactor][KV Cache] Let MLA and 索引器 owners publish final MRV2 缓存 specs
  - 原文：[Refactor][KV Cache] Let MLA and indexer owners publish final MRV2 cache specs
  - 说明：MRV2 currently derives MLA and 索引器 缓存 storage formats in the collector, duplicating information owned by the 注意力 layer and its backend. This PR moves spec construction to those owners so the collector receives the final storage
- [PR #21101](https://github.com/vllm-project/vllm-ascend/pull/21101) 已合并
  - 中文：[Performance] Pin 共享 KV mmap and parallelize startup population
  - 原文：[Performance] Pin shared KV mmap and parallelize startup population
  - 说明：Native KV tiering uses pageable 共享 显存 and repeats full-region pre-faulting on replicated MLA workers. 支持 opt-in pinning of the existing mapping for direct batched transfers, and distribute worker pre-faulting across the 共享
- [PR #21925](https://github.com/vllm-project/vllm-ascend/pull/21925) 已合并
  - 中文：[Refactor] Adopt vLLM pluggable kv-缓存-dtype mechanism for KV 缓存
  - 原文：[Refactor]Adopt vLLM pluggable kv-cache-dtype mechanism for KV cache
  - 说明：This PR adopts the pluggable KV 缓存 dtype mechanism introduced in vLLM ( = releases/v0.33.0). It registers Ascend-specific KV-缓存 dtype handlers via register KV 缓存 dtype . This allows the Ascend backend to self-manage 内核 dispatch
- [PR #21805](https://github.com/vllm-project/vllm-ascend/pull/21805) 已合并
  - 中文：[Feature] 支持 预填充 KVPP in Mooncake Push
  - 原文：[Feature] Support prefill KVPP in Mooncake Push
  - 说明：启用 预填充-side KVPP with MooncakePushConnector for supported non-hybrid MLA/SFA models, including GLM-5.3 W8A8C8. Push previously chose a producer replica by destination rank. With KVPP, that rank can lack the layer's persistent 缓存,
- [PR #21783](https://github.com/vllm-project/vllm-ascend/pull/21783) 已合并
  - 中文：[Refactor][SpecDecode] Extract 共享 draft QuaRot helpers into quarot_utils.py
  - 原文：[Refactor][SpecDecode] Extract shared draft QuaRot helpers into quarot_utils.py
  - 说明：Implements RFC 21571 as a mechanical extraction (no behavior change). Qwen3 DFlash2 and the Qwen3, GLM-5, and Kimi K3 DSpark drafts share the same QuaRot 权重-alignment code. Today that code lives in qwen3 dspark.py , so DFlash2 must impo
- [Issue #22171](https://github.com/vllm-project/vllm-ascend/issues/22171) 进行中
  - 中文：[Bug] Batch-sharded sampling is broken when combined with adaptive verification on MRV2
  - 原文：[Bug]: Batch-sharded sampling is broken when combined with adaptive verification on MRV2
- [PR #21878](https://github.com/vllm-project/vllm-ascend/pull/21878) 已合并
  - 中文：[Feature][Observability] Report runtime_guard anomaly counts by incident type
  - 说明：Summary - Depends on / based on 19776 (metric level gating). - 新增 Ascend-owned counter 运行时 guard:anomaly:count with label incident type (e.g. token repeat , logits finite , rare chars ). - Level: basic (default on) — cheap post-alert i
- [PR #21527](https://github.com/vllm-project/vllm-ascend/pull/21527) 已合并
  - 中文：[Bugfix] Adapt batch-invariant initialization to torch-npu 2.10.0.post7 and CANN 9.2.0
  - 说明：更新 batch-invariant initialization for the torch-npu 2.10.0.post7 and CANN 9.2.0 stack. Replace torch.use deterministic algorithms(True, warn only=True) with torch npu.npu.set deterministic level(3) to explicitly request batch consistenc
- [PR #22139](https://github.com/vllm-project/vllm-ascend/pull/22139) 已合并
  - 中文：[v0.30.0][Doc] Translated Doc files 2026-11-17
  - 说明：Auto-Translation Summary Translated 7 file(s): - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/developer guide/contribution/doc writing.po</code - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs
- [PR #21846](https://github.com/vllm-project/vllm-ascend/pull/21846) 已合并
  - 中文：[Refactor][PCP] Reuse upstream 解码 ownership and slot mapping
  - 原文：[Refactor][PCP] Reuse upstream decode ownership and slot mapping
  - 说明：Reuse PCP behavior already provided by both supported vLLM baselines instead of maintaining duplicate Ascend overrides. - Use the upstream 解码-sharding policy and rank partitioning, retaining Ascend's replicated-解码 exception for KPoo
- [PR #20167](https://github.com/vllm-project/vllm-ascend/pull/20167) 已合并
  - 中文：[Feature][Model] 支持 MiniMax M3.1 Flash DSpark on A2/A3/A5
  - 原文：[Feature][Model] Support MiniMax M3.1 Flash DSpark on A2/A3/A5
  - 说明：Native MiniMax M3.1 Flash DSpark 检查点 use a five-layer draft with Gemma norms, SwiGLUOAI, native tensor names and optional MXFP8 packing. This PR integrates that draft into the standard Ascend plugin and provides separate 注意力 p
- [Issue #22116](https://github.com/vllm-project/vllm-ascend/issues/22116) 进行中
  - 中文：[Feature] Compose fine-grained embedding/LM head TP with standard TP — 移除 the TP-fold 权重 redundancy in stacked deployments
  - 原文：[Feature]: Compose fine-grained embedding/LM head TP with standard TP — remove the TP-fold weight redundancy in stacked deployments
  - 说明：finegrained tp 配置 allows the embedding and LM head knobs to be stacked on standard 张量并行 size 1 (no tp == 1 restriction; the feature guide's Scenario 1 is exactly such a stacked example). However, in stacked deployments these
- [PR #21952](https://github.com/vllm-project/vllm-ascend/pull/21952) 已合并
  - 中文：[BugFix][Kernel] 修复 A5 SWA indices during bounded replay
  - 原文：[BugFix][Kernel] Fix A5 SWA indices during bounded replay
  - 说明：After a 前缀-缓存 hit, bounded replay limits each causal SWA row to KV positions at or after its replay floor. The A5 path built explicit indices for the full window and then reduced only the 可见 length. QSMLA consumes the first N in
- [PR #21550](https://github.com/vllm-project/vllm-ascend/pull/21550) 已合并
  - 中文：[Ops][Feature] 支持 SWIGLUSTEP activation in W8A8 MXFP8 dynamic 融合 MoE
  - 原文：[Ops][Feature] Support SWIGLUSTEP activation in W8A8 MXFP8 dynamic fused MoE
  - 说明：启用 ecosystem flash-注意力-npu (FA3) for compatible Step5 注意力 on A5. - 启用 the Step5 FA3 path only when both the A5 hardware and Step5 model requirements are met, preserving existing 路由 for other models and hardware. - I
- [PR #22065](https://github.com/vllm-project/vllm-ascend/pull/22065) 已合并
  - 中文：[BugFix][HiSparse] Skip unsupported tests on vLLM 0.33.0
  - 说明：The Ascend HiSparse tests require vLLM main interfaces that are unavailable in vLLM 0.33.0. Skip the five affected PR and 夜间 test modules on that release, and guard Ascend HiSparse backend imports and native resolver initialization so
- [PR #22061](https://github.com/vllm-project/vllm-ascend/pull/22061) 已合并
  - 中文：[Community] 更新 agent guide for release note write
  - 原文：[Community]Update agent guide for release note write
  - 说明：This PR 更新 the developer guidelines ( AGENTS.md ) and the release notes documentation ( release notes/README.md , release notes/TEMPLATE.yaml ) to provide clearer, more actionable instructions on how to write release note fragments. Sp

#### 2026-11-16

- [PR #21568](https://github.com/vllm-project/vllm-ascend/pull/21568) 已合并
  - 中文：[Feature][1/N] 新增 Qwen GDN RecoverSSM Triton operators
  - 原文：[Feature][1/N] Add Qwen GDN RecoverSSM Triton operators
  - 说明：新增 GDN verification and accepted-前缀 state commit 内核 and their operator tests. Commit planning and convolution compaction of GDN will be 共享 with KDA, But the KDA changed is not involved in current PR. KDA changement is on frame
- [PR #21622](https://github.com/vllm-project/vllm-ascend/pull/21622) 已合并
  - 中文：[Feature] 支持 bilateral DCP in MooncakePushConnector
  - 原文：[Feature] Support bilateral DCP in MooncakePushConnector
  - 说明：MooncakePushConnector currently rejects DCP greater than one. 启用 independent P/D DCP sizes for MLA KV transfer, including different DCP sizes on the two peers (for example, P TP8/DCP4 to D TP8/DCP2). For each layer, intersect the curren
- [PR #22000](https://github.com/vllm-project/vllm-ascend/pull/22000) 已合并
  - 中文：[BugFix] Defer GLM KDA RecoverSSM import until device selection
  - 说明：PR 21549 新增 a module-level import of the upstream Kimi KDARecoverSSMRecords to GLM KDA. Importing the Kimi package can transitively import FLA before the worker selects its NPU, violating the lazy-import contract exercised by test fla im
- [PR #20135](https://github.com/vllm-project/vllm-ascend/pull/20135) 已合并
  - 中文：[Performance][Patch] Skip no-op staged-write flushes in Sampler and BlockTables
  - 说明：The model-runner-v2 staged-write architecture flushes 运行时 元数据 on every execute model step. Two of these flushes run unconditionally even when nothing was staged: 1. Sampler.apply staged writes() is called on every step, but every s
- [PR #21938](https://github.com/vllm-project/vllm-ascend/pull/21938) 已合并
  - 中文：[BugFix] Keep HiSparse 夜间 tests focused on Triton operators
  - 原文：[BugFix] Keep HiSparse nightly tests focused on Triton operators
  - 说明：Keep test hisparse.py focused on Triton operators by removing 运行时 invalidator 路由/sort, 索引器 backend/layout, and recycled-block worker integration tests. Call gather resident rows directly instead of constructing AscendHiSparseBa
- [PR #19776](https://github.com/vllm-project/vllm-ascend/pull/19776) 已合并
  - 中文：[Feature][Observability] Gate Ascend MS metrics by level
  - 说明：1. Metric level gating + hot reload ( feat: gate Ascend MS metrics from 运行时 配置 ) - Introduces a two-value metric level, basic / detail (also accepted as 0 / 1 , where 0 is basic ; default basic ), as an in-process gate ( metric enab
- [PR #21959](https://github.com/vllm-project/vllm-ascend/pull/21959) 已合并
  - 中文：[v0.30.0][Doc] Translated Doc files 2026-11-16
  - 说明：Auto-Translation Summary Translated 6 file(s): - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tutorials/models/DeepSeek-V4-Flash.po</code - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/sourc
- [PR #21960](https://github.com/vllm-project/vllm-ascend/pull/21960) 已合并
  - 中文：[v0.32.0rc][Doc] Translated Doc files 2026-11-16
  - 说明：Auto-Translation Summary Translated 10 file(s): - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/developer guide/contribution/doc writing.po</code - <code /home/runner/ work/vllm-ascend/vllm-ascend/doc
- [PR #21928](https://github.com/vllm-project/vllm-ascend/pull/21928) 已合并
  - 中文：[Ops][Feature] Install CANN 950 ops package in A5 UBX images
  - 说明：This PR installs the CANN 950 ops package ( 9.2.0.P006 ) into the A5 UBX Dockerfiles: - Dockerfile.a5.ubx - Dockerfile.a5.ubx.openEuler The package is downloaded from the CANN OBS repository and the correct artifact is selected by TARGETPLA
- [Issue #5983](https://github.com/vllm-project/vllm-ascend/issues/5983) 已关闭
  - 中文：[Bug] bisheng-ub overflow
  - 原文：[Bug]: bisheng-ub overflow
- [PR #21989](https://github.com/vllm-project/vllm-ascend/pull/21989) 已合并
  - 中文：[Community] nominate wsxIcey as committer
  - 说明：She has made sustained contributions to vLLM-Ascend, particularly in 投机解码, graph compilation and fusion. Beyond feature development, she has actively participated in code reviews, upstream alignment, issue triage, CI mainten
- [Issue #21992](https://github.com/vllm-project/vllm-ascend/issues/21992) 进行中
  - 中文：[Bug] Previous-save wait can return normally after transfer-thread fatal failure
  - 原文：[Bug]: Previous-save wait can return normally after transfer-thread fatal failure
- [PR #20914](https://github.com/vllm-project/vllm-ascend/pull/20914) 已合并
  - 中文：[Attention][BugFix] Use request incarnation IDs for 稀疏 KV 卸载
  - 原文：[Attention][BugFix] Use request incarnation IDs for sparse KV offload
  - 说明：Adler32 collisions can make a new 稀疏-卸载 request match a previous resident-缓存 owner. Assign each local request incarnation a positive int64 owner without reuse within an allocation cycle. The V2 model state owns the registry; tar
- [PR #21690](https://github.com/vllm-project/vllm-ascend/pull/21690) 已合并
  - 中文：[BugFix][Feature] 启用 Mooncake V2 layerwise push and preserve allocation blocks
  - 原文：[BugFix][Feature] Enable Mooncake V2 layerwise push and preserve allocation blocks
  - 说明：Allow MooncakeConnectorV2 to select MooncakePushConnector with kv connector extra 配置.use layerwise=true . Omitting the option or setting it to false keeps the existing pull behavior. The V2 entry point constructs the concrete push/pull
- [Issue #4267](https://github.com/vllm-project/vllm-ascend/issues/4267) 已关闭
  - 中文：[RFC] 新增 W8A16 支持
  - 原文：[RFC]: add W8A16 support
  - 说明：中文在线文档 Motivation. Currently, vllm-ascend already supports various 量化 precisions, such as W8A8, W4A8, and W4A4. Compared to these, the W8A16 (8-bit 权重, 16-bit activations) 配置 offers the following advantages: - High
- [Issue #21976](https://github.com/vllm-project/vllm-ascend/issues/21976) 进行中
  - 中文：[Observability] 运行时 Guard: feature compatibility gaps, known dump/attribution bugs, and untested topologies
  - 原文：[Observability] Runtime Guard: feature compatibility gaps, known dump/attribution bugs, and untested topologies
  - 说明：Summary Runtime Guard（detect / report / dump kv ）在 Model Runner v2 上已接线，默认关闭。当前产品文档没有写清：哪些并行 / KV 特性会影响 Guard，白盒结论如何，验证到什么程度，以及已确认的诊断正确性问题。 白盒 = 读代码推路径/假设是否成立。 验证 = UT / live NPU / 端到端跑通并核对结果。 下文新确认的三条，是 白盒 + CPU 隔离 ；相关 NPU 端到端尚未系统验证 。 白盒列：
- [PR #20574](https://github.com/vllm-project/vllm-ascend/pull/20574) 已合并
  - 中文：[Feature] 新增 fine-grained QKV IProj TP
  - 原文：[Feature] Add fine-grained QKV IProj TP
  - 说明：Adds fine-grained QKV input projection TP for GLM-5.3-Flash KDA on PD 解码 nodes. It shards Q/K/V and beta projection 权重 by head across DP ranks and overlaps their AllToAll with the request owner's gate up-projections. The DP owner r
- [PR #21107](https://github.com/vllm-project/vllm-ascend/pull/21107) 已合并
  - 中文：[BugFix][Scheduler] 修复 async 预填充 admission after long 缓存 hits
  - 原文：[BugFix][Scheduler] Fix async prefill admission after long cache hits
  - 说明：修复 async 预填充 admission for recycling KV-缓存 groups after a long local or remote 缓存 hit. Requests can exhaust the 共享 physical block pool while every request waits for enough capacity to resume its next 预填充 chunk. The observ
- [PR #21699](https://github.com/vllm-project/vllm-ascend/pull/21699) 已合并
  - 中文：[Feat][Misc] 新增 A5 UBX Dockerfiles for v0.32.0rc
  - 原文：[Feat][Misc] Add A5 UBX Dockerfiles for v0.32.0rc
  - 说明：This PR adds the UBX variant of the A5 Dockerfiles for the releases/v0.32.0rc branch: - Dockerfile.a5.ubx - Dockerfile.a5.ubx.openEuler The UBX machine uses the same A5 SoC ( ascend950dt 9582 ), so the model stack, vllm-ascend (vLLM v0.32.0
- [PR #21006](https://github.com/vllm-project/vllm-ascend/pull/21006) 已合并
  - 中文：[Performance][310P][MRV2] Move temperature sampling RNG to NPU
  - 说明：Move temperature sampling RNG to the NPU for Ascend 310P Model Runner V2. Regular sampling and MTP recovered and bonus token selection reuse the 共享 exponential-noise random sampler. With te

#### 2026-11-15

- [PR #21310](https://github.com/vllm-project/vllm-ascend/pull/21310) 已合并
  - 中文：[Refactor][Core] 移除 dynamic chunk size CPP feature, 配置, and documentation
  - 原文：[Refactor][Core] Remove dynamic chunk size CPP feature, configuration, and documentation
  - 说明：What does this PR do? Following the sunset announcement in 21304, this PR completely removes the dynamic chunk size Chunked Pipeline Parallelism (CPP) feature from vllm-ascend main branch. Background & Motivation The dynamic chunk size CPP
- [PR #20926](https://github.com/vllm-project/vllm-ascend/pull/20926) 已合并
  - 中文：[Feature][HiSparse] 新增 Ascend backend foundation
  - 原文：[Feature][HiSparse] Add Ascend backend foundation
  - 说明：新增 experimental HiSparse 支持 for Ascend, enabling dynamic KV 卸载 while reusing vLLM Core's HMA allocation, Coordinator, request lifecycle and 运行时. - 新增 an AscendC SIMT/ACLNN residency resolver with MTP query-union handling and

#### 2026-11-14

- [PR #21584](https://github.com/vllm-project/vllm-ascend/pull/21584) 已合并
  - 中文：[Performance][Kernel] Share exact radix sorting across BF16 and FP32 candidate packing
  - 说明：Replace the FP32 compare/exchange sort in 融合 candidate packing with the stable radix implementation 共享 by BF16 and FP32. The 共享 operator is called by the context-parallel sharded 索引器 through pack local candidates ; this chang
- [PR #20360](https://github.com/vllm-project/vllm-ascend/pull/20360) 已合并
  - 中文：[Feature][MRV2][310P] 支持 structured outputs for Model Runner V2
  - 原文：[Feature][MRV2][310P] Support structured outputs for Model Runner V2
  - 说明：This PR enables structured outputs for the Ascend 310P Model Runner V2. Previously, the 310P MRV2 path raised NotImplementedError when grammar output was provided. The implementation: - Reorders the 调度器-provided grammar bitmask rows t

#### 2026-11-13

- [PR #21653](https://github.com/vllm-project/vllm-ascend/pull/21653) 已合并
  - 中文：[Feat][Misc] 新增 A5 UBX Dockerfiles for v0.30.0
  - 原文：[Feat][Misc] Add A5 UBX Dockerfiles for v0.30.0
  - 说明：This PR adds the UBX variant of the A5 Dockerfiles for the releases/v0.30.0 branch: - Dockerfile.a5.ubx - Dockerfile.a5.ubx.openEuler The UBX machine uses the same A5 SoC ( ascend950dt 9582 ), so the model stack, vllm-ascend , cannbot , mem
- [PR #21842](https://github.com/vllm-project/vllm-ascend/pull/21842) 已合并
  - 中文：[BugFix][v0.30.0] Allow hierarchical MC2 通信 on Ascend A5
  - 原文：[BugFix][v0.30.0] Allow hierarchical MC2 communication on Ascend A5
  - 说明：Register the existing MC2 HIERARCHY COMM capability in the Ascend A5 hardware profile so an explicit mc2 comm alg="hierarchy" 配置 passes hardware validation and can reach the existing MoE dispatch/combine path. Backport of 21841.
- [PR #21604](https://github.com/vllm-project/vllm-ascend/pull/21604) 已合并
  - 中文：[BugFix][Quantization] Reject native FP8 检查点 on non-950 devices
  - 原文：[BugFix][Quantization] Reject native FP8 checkpoints on non-950 devices
  - 说明：A native block-wise FP8 检查点 ( "quant method": "fp8" with a 权重 block size ) can only be executed on hardware that has an FP8 matmul. On Ascend A2/A3 the block-wise FP8 scheme therefore used to rewrite the 检查点 into the model
- [PR #21808](https://github.com/vllm-project/vllm-ascend/pull/21808) 已合并
  - 中文：[BugFix][Recipes] 修复 Ascend recipe TP/DP 配置
  - 原文：[BugFix][Recipes] Fix Ascend recipe TP/DP configuration
  - 说明：Generated Ascend commands can lose tensor-parallel settings when selecting Data + 专家并行, or inherit single-node data-parallel settings in a multi-node TP deployment. These mismatches can cause incorrect device allocation and OOM d
- [PR #20242](https://github.com/vllm-project/vllm-ascend/pull/20242) 已合并
  - 中文：[BugFix][MoE] Mask graph padding rows in Ascend MC2 dispatch
  - 说明：In FULL 解码 graphs every step is padded up to a captured size. The padding rows all carry the same input, so they route to the same experts, and in MC2 those experts sit on one rank. That rank becomes the straggler of every MoE layer: in
- [PR #21733](https://github.com/vllm-project/vllm-ascend/pull/21733) 已合并
  - 中文：[Refactor] 移除 unused legacy DCP 元数据 and 合并 helpers
  - 原文：[Refactor] Remove unused legacy DCP metadata and merge helpers
  - 说明：移除 legacy DCP 元数据 paths left behind after Ascend moved to Model Runner V2: - 移除 unused DCPManager batch reconstruction, dummy-run, MTP slot expansion and async rebuild methods, together with their exclusive buffers. Keep the CP
- [PR #21630](https://github.com/vllm-project/vllm-ascend/pull/21630) 已合并
  - 中文：[BugFix][SpecDecode][without EPLB] 支持 replicated DFlash/DFlash2 execution with PCP on MRV2
  - 原文：[BugFix][SpecDecode] Support replicated DFlash/DFlash2 execution with PCP on MRV2[without EPLB]
  - 说明：Starting Model Runner V2 with PCP and a DFlash draft fails the 投机-method validation. This change enables replicated DFlash/DFlash2 drafts and handles their 恢复 global batch and 共享 vocabulary shards: - Negotiate draft batch
- [PR #21707](https://github.com/vllm-project/vllm-ascend/pull/21707) 已合并
  - 中文：[Refactor][RFork] Drop Model Runner V1 EPLB bypass paths
  - 说明：Model Runner V1 was 移除 in 20097 and Model Runner V2 is now the only runner, so the RFork loader's Model Runner V1 EPLB hooks can never match: - eplb 配置.expert map path is dropped from additional 配置 together with the other legac
- [Issue #21816](https://github.com/vllm-project/vllm-ascend/issues/21816) 进行中
  - 中文：[Bug]: 昇腾650E单机内PD分离部署后推理失败，log日志显示UB_TCP建联失败，KV cache传输不成功
- [PR #21734](https://github.com/vllm-project/vllm-ascend/pull/21734) 已合并
  - 中文：[Refactor] 移除 obsolete KV 缓存 compatibility patches
  - 原文：[Refactor] Remove obsolete KV cache compatibility patches
  - 说明：移除 KV 缓存 compatibility patches superseded by both supported vLLM baselines (v0.33.0 and the verified main revision): - Rely on native UniformTypeKVCacheSpecs block-table sizing, wrapped Mamba detection and CP-normalized manager const
- [PR #18776](https://github.com/vllm-project/vllm-ascend/pull/18776) 已合并
  - 中文：[BugFix][KV Cache] 恢复 已解析 前缀 保留 配置 propagation
  - 原文：[BugFix][KV Cache] Restore resolved prefix retention config propagation
  - 说明：Ascend-owned 缓存 paths still read the 移除 VLLM 前缀缓存 保留 INTERVAL environment attribute. The fallback silently selects None , so configured semantic-only ( 0 ) and periodic 保留 values are ignored. The GLM-Next custo
- [PR #21735](https://github.com/vllm-project/vllm-ascend/pull/21735) 已合并
  - 中文：[Refactor] 移除 legacy 投机解码 compatibility paths
  - 原文：[Refactor] Remove legacy speculative decoding compatibility paths
  - 说明：移除 two obsolete 投机解码 compatibility paths: - DeepSeek always uses the existing MRV2 EagleModelMixin AUX slot relay. Ascend already requires MRV2, so 移除 the unreachable V1 AUX payload branches while retaining residual-
- [Issue #21807](https://github.com/vllm-project/vllm-ascend/issues/21807) 进行中
  - 中文：[Bug] v0.30.0 DFlash low draft 吞吐 with single request input
  - 原文：[Bug]: v0.30.0 DFlash low draft throughput with single request input
- [PR #21791](https://github.com/vllm-project/vllm-ascend/pull/21791) 进行中
  - 中文：[BugFix][KV Transfer] Release retained 预填充 KV when a hybrid 解码 request finishes before receive dispatch
  - 原文：[BugFix][KV Transfer] Release retained prefill KV when a hybrid decode request finishes before receive dispatch
  - 说明：In PD disaggregation with MooncakeHybridConnector , when a 解码-side request finishes in the D 调度器 (abort, pre-admission rejection, preemption) before its KV receive is dispatched to the worker, the connector sends no completion not
- [Issue #21766](https://github.com/vllm-project/vllm-ascend/issues/21766) 进行中
  - 中文：[RFC] 支持 Mamba2 ReplaySSM 投机解码 with Triton on Ascend
  - 原文：[RFC]: Support Mamba2 ReplaySSM speculative decoding with Triton on Ascend
  - 说明：Motivation Mamba2 投机解码 can write a full recurrent state for each candidate position. ReplaySSM keeps a 检查点 and a ring of recent inputs ( x , dt , and B ) so verify can reconstruct the state without those per-candidate
- [Issue #21765](https://github.com/vllm-project/vllm-ascend/issues/21765) 进行中
  - 中文：[RFC] Evaluate deferred KDA RecoverSSM for GLM-5.3-Flash on Ascend
  - 原文：[RFC]: Evaluate deferred KDA RecoverSSM for GLM-5.3-Flash on Ascend
  - 说明：Motivation Ascend's GLM KDA RecoverSSM path verifies a 投机 window, then compacts the convolution history and commits the accepted SSM state after sampling. The verify and commit stages each read the recurrent 检查点. Deferring t
- [PR #21475](https://github.com/vllm-project/vllm-ascend/pull/21475) 已合并
  - 中文：[BugFix][MRV2] Refresh the padding mask on every real batch
  - 说明：Currently, a view of the persistent is padding buffer is passed to ForwardContext without being refreshed for real batches, which affects downstream consumers such as EPLB load accounting and bounded decoder replay. Because graph capture in

#### 2026-11-12

- [PR #20853](https://github.com/vllm-project/vllm-ascend/pull/20853) 已合并
  - 中文：[BugFix] Sync SWA block IDs before KV Pool 预填充 saves
  - 原文：[BugFix] Sync SWA block IDs before KV Pool prefill saves
  - 说明：During chunked 预填充, vLLM replaces released SWA request blocks with null blocks. KV Pool's request tracker previously only appended new block IDs, so a later save could associate an old key with a recycled physical slot when that key was
- [PR #21556](https://github.com/vllm-project/vllm-ascend/pull/21556) 已合并
  - 中文：[BugFix][v0.30.0] Sync SWA block IDs before KV Pool 预填充 saves
  - 原文：[BugFix][v0.30.0] Sync SWA block IDs before KV Pool prefill saves
  - 说明：Backport the final net changes of 20853 (head b1a0e9b664bd3d2b17a0413949010c4e1d6eee29 ) to releases/v0.30.0 . During chunked 预填充, vLLM retires old SWA blocks and replaces their request-table entries with null blocks. KV Pool's tracker
- [PR #21557](https://github.com/vllm-project/vllm-ascend/pull/21557) 已合并
  - 中文：[BugFix][v0.32.0rc] Sync SWA block IDs before KV Pool 预填充 saves
  - 原文：[BugFix][v0.32.0rc] Sync SWA block IDs before KV Pool prefill saves
  - 说明：Backport the final net changes of 20853 (head b1a0e9b664bd3d2b17a0413949010c4e1d6eee29 ) to releases/v0.32.0rc . During chunked 预填充, vLLM retires old SWA blocks and replaces their request-table entries with null blocks. KV Pool's tracke
- [PR #20374](https://github.com/vllm-project/vllm-ascend/pull/20374) 已合并
  - 中文：[Performance][V4.1] Compress PCP 预填充 缓存 rows locally
  - 原文：[Performance][V4.1] Compress PCP prefill cache rows locally
  - 说明：Project SWA KV and compress C1/C2 locally for PCP batches, then gather KV and BF16 latent rows for replicated 缓存 writes. Preserve C2 cross-chunk pairing, persistent ring state, token alignment and empty-rank collectives. Does this PR int
- [PR #19528](https://github.com/vllm-project/vllm-ascend/pull/19528) 已合并
  - 中文：[Feature][Engram] Share host tables across P/D instances in A3
  - 说明：Follow-up to 16689. Independent P/D instances can now: share one owner-backed Engram table while retaining their own request/KV state and TP row layouts. The current implementation uses MemFabric BM GVA instead of a custom CANN VMM binding.
- [PR #21464](https://github.com/vllm-project/vllm-ascend/pull/21464) 已合并
  - 中文：[v0.32.0rc][Doc][BugFix] 修复中文版中被截断的模型支持表格 docs
  - 原文：[v0.32.0rc][Doc][BugFix] Fix truncated model support tables in Chinese docs
  - 说明：The translations in 21440 contain truncated HTML model 支持 tables, causing rows to disappear from the Chinese documentation. Large HTML table blocks were extracted as single translation entries. This PR: - Adds pymdown-multimd-table and
- [Issue #21719](https://github.com/vllm-project/vllm-ascend/issues/21719) 进行中
  - 中文：[RFC] Reuse vLLM vocab-parallel TopK for DFlash2 on Ascend
  - 说明：Motivation Upstream DFlash2 delegates candidate selection to LogitsProcessor.get top k tokens() . Ascend has a separate implementation because a replicated draft can share a target LM head whose vocabulary 权重 are sharded across 预填充
- [PR #20821](https://github.com/vllm-project/vllm-ascend/pull/20821) 已合并
  - 中文：[BugFix] Set MRV2 PP broadcast HCCL options at creation
  - 说明：The independent MRV2 PP sampled-token broadcast group inherits the global HCCL BUFFSIZE . Recreate it through the public distributed API with Ascend’s group-level HCCL options, then retire the unused group created by the parent runner. Does
- [PR #21057](https://github.com/vllm-project/vllm-ascend/pull/21057) 已合并
  - 中文：[BugFix][NPU] 恢复 AscendRMSNorm residual gate after A5 custom-op enablement
  - 原文：[BugFix][NPU] Restore AscendRMSNorm residual gate after A5 custom-op enablement
  - 说明：The 融合 npu 新增 rms norm bias 自定义算子 does not 支持 batch invariance — 16139 explicitly disclaims this. 16139 nevertheless made AscendRMSNorm.forward oot call it unconditionally, dropping the 启用 自定义算子() gate and the native to
- [PR #21701](https://github.com/vllm-project/vllm-ascend/pull/21701) 进行中
  - 中文：[临时/勿合入] 验证 karc 专用 4 卡档：a3-800i-fed-karc-4 两用例
  - 说明：目的（临时验证 PR， 勿合入 ） 把 4 卡 A3 作业固定到新的线下专用 scale set linux-aarch64-a3-800i-fed-karc-4，只跑两个 a3-4 用例，用于在「作业全部落单一线下成员集群」的条件下复现/定位 ARC hook 在 Post Checkout 阶段工作区同步变慢、连接被重置的问题。 改动 - 仅替换 .github/workflows/pr test.yaml ：保留 select-tests / prepare-csrc
- [PR #21316](https://github.com/vllm-project/vllm-ascend/pull/21316) 已合并
  - 中文：[BugFix][EPLB] Rebuild Gloo NZ receives with the destination's cast parameters
  - 说明：Roadmap 20602 item 5. FRACTAL NZ is not a single physical layout: npu format cast derives the C0 tiling from customize dtype / input dtype , so a 权重 cast with them reports a C0 variant. A W4A8MXFP expert 权重 is cast with customize dt
- [Issue #21696](https://github.com/vllm-project/vllm-ascend/issues/21696) 进行中
  - 中文：DeepSeek 4.1 flash w4a8 四机3p1d权重加载慢导致超时
- [PR #21656](https://github.com/vllm-project/vllm-ascend/pull/21656) 已合并
  - 中文：[BugFix][Test] 对齐 A3/A5 smoke tests with native operator contracts
  - 原文：[BugFix][Test] Align A3/A5 smoke tests with native operator contracts
  - 说明：修复 the 69 additional A3 smoke failures in job 130859285206, plus the 18 empty-稀疏-row QSFA assertion failures observed when retesting with merged 21602. Only four test files change: - Keep INT8 quantizer inputs contiguous, matching the
- [PR #19129](https://github.com/vllm-project/vllm-ascend/pull/19129) 已合并
  - 中文：[BugFix] 减少 ViT mRoPE setup block size to 16 on Ascend
  - 原文：[BugFix] Reduce ViT mRoPE setup block size to 16 on Ascend
  - 说明：修复 MiniMax-M3 ViT mRoPE setup compilation failures on Ascend A5 by changing the token tile from upstream's 32 to a 修复 BLOCK N=16 . For MiniMax-M3's BLOCK D=64 , 16 x 64 compiles while 32 x 64 reports Ub overflow in the tested A5 environ
- [PR #21191](https://github.com/vllm-project/vllm-ascend/pull/21191) 已合并
  - 中文：[Performance][Attention] Reuse device query boundaries to 避免 redundant H2D
  - 原文：[Performance][Attention] Reuse device query boundaries to avoid redundant H2D
  - 说明：Fixes 21181. AscendAttentionMetadataBuilder.build() 拷贝 query start loc cpu to a new device tensor although common 元数据 already contains the device boundaries. In merged MTP draft 解码 graphs, this duplicate H2D can be captured and
- [PR #21606](https://github.com/vllm-project/vllm-ascend/pull/21606) 已合并
  - 中文：[v0.32.0rc][Doc] Translated Doc files 2026-11-11
  - 说明：Auto-Translation Summary Translated 3 file(s): - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tutorials/models/MiniMax-M3.1-Flash.po</code - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/sour
- [Issue #21665](https://github.com/vllm-project/vllm-ascend/issues/21665) 进行中
  - 中文：[RFC] 优化 Muse Spark DSpark drafting on Ascend MRV2
  - 原文：[RFC]: Optimize Muse Spark DSpark drafting on Ascend MRV2
  - 说明：Motivation. Upstream vLLM 66764 optimizes the regular Muse Spark DSpark draft path by fusing draft and context normalization, eligible context KV writes, and the Markov sampling tail. Track the corresponding MRV2 work on Ascend once the Mus
- [PR #21650](https://github.com/vllm-project/vllm-ascend/pull/21650) 已合并
  - 中文：[v0.32.0rc][Doc][BugFix] 对齐 A3 pooled and A5 eager DSpark settings
  - 原文：[v0.32.0rc][Doc][BugFix] Align A3 pooled and A5 eager DSpark settings
  - 说明：21499 启用 DSpark draft graphs in both A3 and 950DT (A5) MiniMax M3.1 single-node and PD 解码 examples. On the existing v0.32 运行时, native A5 drafts select CANN FlashAttn only in eager 模式; enabling draft graphs 切换 to FIA and
- [PR #21547](https://github.com/vllm-project/vllm-ascend/pull/21547) 已合并
  - 中文：[BugFix] Guard dp_shared_memory auto-启用 with cpu_offload check
  - 原文：[BugFix] Guard dp_shared_memory auto-enable with cpu_offload check
  - 说明：When cpu 卸载=False (e.g. ETP path with embedding across dp=True ) and DP 1 on Model Runner V2, AscendConfig.derive and validate auto-set dp 共享 显存=True . This conflicts with the upstream constraint validate 共享 显存 which re
- [Issue #21640](https://github.com/vllm-project/vllm-ascend/issues/21640) 进行中
  - 中文：[RFC] 支持 DSpine 投机解码 on Ascend Model Runner V2
  - 原文：[RFC]: Support DSpine speculative decoding on Ascend Model Runner V2
  - 说明：Motivation. DSpine is a parallel drafter for 投机解码. It extends DFlash with adjacent causal injection through a per-layer code bridge and refines transition scores for candidate pairs before sampling. This RFC tracks bringing

#### 2026-11-11

- [PR #19368](https://github.com/vllm-project/vllm-ascend/pull/19368) 已合并
  - 中文：[Performance] drop redundant contiguous copy and zero-fill in engram lookup
  - 说明：AscendParallelEngramEmbedding.embed gathered no longer forces a .contiguous() copy of the per-layer hash slice and no longer primes the gather output with torch.zeros (a full-buffer fill). Output storage is allocated with torch.empty . The
- [PR #20740](https://github.com/vllm-project/vllm-ascend/pull/20740) 已合并
  - 中文：[BugFix][WeightTransfer] Import each packed NPU IPC export once
  - 说明：Packed NPU IPC transfers currently rebuild and then release the producer's 共享 mapping once per chunk. The producer, however, exports its reusable staging buffer only once and sends the same rebuild arguments with every chunk. Since torc
- [Issue #21590](https://github.com/vllm-project/vllm-ascend/issues/21590) 进行中
  - 中文：[Bug] Native OffloadingConnector crashes on hybrid 注意力 models (GDN + full 注意力) due to non-coalescible 交错 layout
  - 原文：[Bug]: Native OffloadingConnector crashes on hybrid attention models (GDN + full attention) due to non-coalescible interleaved layout
- [PR #20835](https://github.com/vllm-project/vllm-ascend/pull/20835) 已合并
  - 中文：[Feature][KV Pool] 支持 GLM RecoverSSM 前缀 reuse with PCP
  - 原文：[Feature][KV Pool] Support GLM RecoverSSM prefix reuse with PCP
  - 说明：启用 GLM-5.3-Flash RecoverSSM to reuse aligned 预填充 检查点 through AscendStore bulk and layerwise transfers, including KDA head shards owned by different PCP ranks. RecoverSSM 支持 - 启用 GLM-5.3-Flash RecoverSSM to reuse ali
- [Issue #21571](https://github.com/vllm-project/vllm-ascend/issues/21571) 进行中
  - 中文：[RFC] Extract 共享 draft QuaRot helpers into quarot_utils.py
  - 原文：[RFC]: Extract shared draft QuaRot helpers into quarot_utils.py
  - 说明：Motivation Qwen3 DFlash2 and the Qwen3, GLM-5, and Kimi K3 DSpark drafts use the same QuaRot 权重-alignment code. The 共享 code lives in qwen3 dspark.py , so DFlash2 imports a DSpark model module to access a 权重-加载 helper. The G
- [PR #20940](https://github.com/vllm-project/vllm-ascend/pull/20940) 已合并
  - 中文：[Feature] 新增 Mooncake V2 layerwise push connector
  - 原文：[Feature] Add Mooncake V2 layerwise push connector
  - 说明：新增 an experimental Ascend Mooncake V2 layerwise push path alongside the existing pull connector. D allocates destination KV blocks and publishes request 路由 through the Ascend layerwise proxy's metaserver. P discovers D 缓存 layouts f
- [PR #21446](https://github.com/vllm-project/vllm-ascend/pull/21446) 已合并
  - 中文：[Refactor] 移除 obsolete adaptive verification DP sync workaround
  - 原文：[Refactor] Remove obsolete adaptive verification DP sync workaround
  - 说明：移除 the adaptive verification DP sync workaround introduced by 18249. Previously, the drafter could inherit the target graph's padded request capacity, inflating draft request and token counts under DP. This behavior is tracked in vLLM 6
- [PR #21522](https://github.com/vllm-project/vllm-ascend/pull/21522) 已合并
  - 中文：[BugFix] Adapt DFlash sampler tests to DraftLogitsCache
  - 说明：The vLLM refactor in vllm-project/vllm 64356 changed the draft-logits argument to CandidateSampler.sample . The DFlash sampler tests still pass a tensor and seven cases fail when the sampler reads row mapping . Construct a replicated DraftL
- [PR #21249](https://github.com/vllm-project/vllm-ascend/pull/21249) 已合并
  - 中文：[BugFix][PD] Validate 预填充 budgets and surface remote KV load failures
  - 原文：[BugFix][PD] Validate prefill budgets and surface remote KV load failures
  - 说明：This PR makes P/D disaggregated deployments fail explicitly and early instead of silently, in two areas. 1. Validate the client generation budget before 预填充 ( 23b8c319f ) - The PD proxy now forwards the original client generation budget
- [PR #20454](https://github.com/vllm-project/vllm-ascend/pull/20454) 已合并
  - 中文：[Performance] 重叠 PCP 预填充 通信 and 减少 KDA output collectives
  - 原文：[Performance] Overlap PCP prefill communication and reduce KDA output collectives
  - 说明：PCP 预填充 needs to exchange main-KV and KPool inputs across ranks. Waiting for these AllGathers before running independent query projections leaves 通信 on the critical path. KDA also reduces the full output on every PCP rank bef
- [Issue #21537](https://github.com/vllm-project/vllm-ascend/issues/21537) 进行中
  - 中文：[RFC] Provision 共享 draft embeddings on the target's last PP stage
  - 原文：[RFC]: Provision shared draft embeddings on the target's last PP stage
  - 说明：Motivation With pipeline parallelism (PP), the target normally loads its input embedding on the first stage, while the draft runs on the last stage. A draft that reuses the target embedding needs that 权重 to be available locally before d
- [PR #21499](https://github.com/vllm-project/vllm-ascend/pull/21499) 已合并
  - 中文：[v0.32.0rc][Doc][Misc] 补充文档 MiniMax-M3.1 DSpark graphs and A5 1M PD deployment
  - 原文：[v0.32.0rc][Doc][Misc] Document MiniMax-M3.1 DSpark graphs and A5 1M PD deployment
  - 说明：启用 DSpark draft graph execution in the MiniMax-M3.1-Flash single-node and 1P1D 解码 examples. Set draft enforce eager=false and, on 950DT products, ascend compilation 配置.融合 qknorm rope=false . Keep 预填充 eager, seven draft tok
- [PR #21509](https://github.com/vllm-project/vllm-ascend/pull/21509) 已合并
  - 中文：[v0.32.0rc][Doc] Translated Doc files 2026-11-11
  - 说明：Auto-Translation Summary Translated 5 file(s): - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/community/versioning policy.po</code - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/local
- [PR #18500](https://github.com/vllm-project/vllm-ascend/pull/18500) 已合并
  - 中文：[Feature][Worker] 支持 权重 Checker on Ascend NPU
  - 原文：[Feature][Worker] Support Weight Checker on Ascend NPU
  - 说明：Purpose This PR adds Ascend NPU 支持 for the 权重 Checker introduced in vLLM PR 51350 (RFC 52689). During RL training, 权重 更新 must reach every rollout worker correctly. Missing or partially applied 更新 can cause inconsisten
- [PR #21209](https://github.com/vllm-project/vllm-ascend/pull/21209) 已合并
  - 中文：[Feature][MRV2] 支持 LM head TP with probabilistic draft sampling
  - 原文：[Feature][MRV2] Support LM head TP with probabilistic draft sampling
  - 说明：<img width="1805" height="944" alt="image" src=" / 启用 LM head TP together with draft sample method="probabilistic" in Model Runner V2. Previously, the 共享 draft wrapper padded hidden states before calling upstream sample draft and on
- [Issue #21507](https://github.com/vllm-project/vllm-ascend/issues/21507) 进行中
  - 中文：[RFC] Step 5 Preview Roadmap
  - 原文：[RFC]: Step 5 Preview Roadmap
  - 说明：[] Motivation. Step 5 Preview has been 支持 in vllm by but this model is not 支持 by vllm-ascend main branch. Proposed Change. - Step 5 Preview 支持 Feedback Period. No response CC List. @earthmanylf Any Other Things. No response
- [PR #21454](https://github.com/vllm-project/vllm-ascend/pull/21454) 已合并
  - 中文：[v0.30.0][Scheduler][BugFix] 恢复 has_sync_kv_loads bookkeeping in the copied schedulers
  - 原文：[v0.30.0][Scheduler][BugFix] Restore has_sync_kv_loads bookkeeping in the copied schedulers
  - 说明：Backport of 20810 to the releases/v0.30.0 release line. Restores the has sync kv loads bookkeeping that upstream vLLM's 调度器.schedule() performs, in the two vLLM-Ascend 拷贝 of that method that had dropped it: - vllm ascend/patch/pla

#### 2026-11-10

- [PR #20656](https://github.com/vllm-project/vllm-ascend/pull/20656) 已合并
  - 中文：[v0.32.0][Doc][Misc] Prepare v0.32.0rc1 release
  - 说明：Prepares the vLLM Ascend v0.32.0rc1 release documentation, aligned with upstream vLLM v0.32.0, and adds the release branch and tag options for the image and wheel workflows. The PR branch is based on the current releases/v0.32.0rc tip. The
- [Issue #18337](https://github.com/vllm-project/vllm-ascend/issues/18337) 已关闭
  - 中文：[New Model] EmbeddingGemma2 on Atlas 300I Duo (310P) - validated with benchmarks
  - 原文：[New Model]: EmbeddingGemma2 on Atlas 300I Duo (310P) - validated with benchmarks
  - 说明：Proposal 新增 支持 for Google's EmbeddingGemma2 omni-modal embedding model on Atlas 300I Duo (310P3) . EmbeddingGemma2 (740M: 270M text backbone + 170M vision encoder + 300M audio encoder) maps text, image, video and audio into a unified
- [PR #18053](https://github.com/vllm-project/vllm-ascend/pull/18053) 已合并
  - 中文：[Feature][MoE] 融合 the 共享专家 into the A5 MegaMoe operator for W4A4 MXFP4 (enable_fused_mc2=3)
  - 原文：[Feature][MoE] Fuse the shared expert into the A5 MegaMoe operator for W4A4 MXFP4 (enable_fused_mc2=3)
  - 说明：What 融合 the 共享专家 into the A5 CANN MegaMoe operator ( 启用 融合 mc2=3 ), extending 17654 with W4A4 MXFP4 支持 and fixing activation-enum handling. Why With 启用 融合 mc2=2 , the 共享专家 runs as a separate GMM1+activ
- [PR #21484](https://github.com/vllm-project/vllm-ascend/pull/21484) 已合并
  - 中文：[releases/v0.32.0rc][CI] Skip CANN 9.2.x custom-op .so validation in A5 wheel build
  - 说明：Upgrade the wheel build base images for 310P / A2 / A3 / A5 from manylinux 9.1.0 to 9.2.1, so release wheels are built against the current CANN toolchain. - 修复 the pip index flag: --extra-index is not a valid pip option, so the PyTorch CPU
- [Issue #21487](https://github.com/vllm-project/vllm-ascend/issues/21487) 进行中
  - 中文：[0.32.0RC vLLM-Ascend] Known 夜间 issue: Qwen2-Audio Conv2D operator unsupported (carried in RC)
  - 原文：[0.32.0RC vLLM-Ascend] Known nightly issue: Qwen2-Audio Conv2D operator unsupported (carried in RC)
  - 说明：Description A known issue affecting Qwen2-Audio only was observed in the vLLM-Ascend 0.32.0RC 夜间 test. This issue is being carried as a known limitation and will not block the 0.32.0RC release. Failed job: Affected model: Qwen2-Audio-7
- [Issue #21474](https://github.com/vllm-project/vllm-ascend/issues/21474) 进行中
  - 中文：[Bug][v0.26.0rc] Layerwise MTP expands MemCache reads beyond the confirmed external 缓存 hit
  - 原文：[Bug]: [v0.26.0rc] Layerwise MTP expands MemCache reads beyond the confirmed external cache hit
- [PR #20938](https://github.com/vllm-project/vllm-ascend/pull/20938) 已合并
  - 中文：[Feature][Performance][xlite] 更新 to xlite 注意力 元数据 V2 and 移除 padded tokens/requests from forward
  - 原文：[Feature][Performance][xlite] Update to xlite attention metadata V2 and remove padded tokens/requests from forward
  - 说明：This PR migrates the xlite backend from 注意力 元数据 V1 (the built backend 元数据) to 注意力 元数据 V2, built directly from the runner-retained AscendCommonAttentionMetadata , and removes padded tokens/requests from the xlite f
- [PR #21458](https://github.com/vllm-project/vllm-ascend/pull/21458) 已合并
  - 中文：[v0.32.0rc][Doc] Translated Doc files 2026-11-10
  - 说明：Auto-Translation Summary Translated 4 file(s): - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/tutorials/models/DeepSeek-V4-Flash.po</code - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/sourc
- [Issue #20725](https://github.com/vllm-project/vllm-ascend/issues/20725) 已关闭
  - 中文：[Bug] BalanceScheduler omits has_sync_kv_loads, deferring synchronous KV loads until after forward
  - 原文：[Bug]: BalanceScheduler omits has_sync_kv_loads, deferring synchronous KV loads until after forward
- [PR #20810](https://github.com/vllm-project/vllm-ascend/pull/20810) 已合并
  - 中文：[BugFix] 恢复 has_sync_kv_loads bookkeeping in the copied schedulers
  - 原文：[BugFix] Restore has_sync_kv_loads bookkeeping in the copied schedulers
  - 说明：Restores the has sync kv loads bookkeeping that upstream vLLM's 调度器.schedule() performs, in the two vLLM-Ascend 拷贝 of that method that had dropped it: - vllm ascend/patch/platform/patch balance schedule.py ( BalanceScheduler ) - v
- [PR #20566](https://github.com/vllm-project/vllm-ascend/pull/20566) 已合并
  - 中文：[Feature] 启用 FlashComm1 for GLM-5.3-Flash MTP 注意力
  - 原文：[Feature] Enable FlashComm1 for GLM-5.3-Flash MTP attention
  - 说明：修复 GLM-5.3-Flash MTP 注意力 using AllReduce with FlashComm1 启用. Keep all layout transitions in model.py : shard and normalize, AllGather before 注意力, ReduceScatter afterward, then gather hidden/residual outputs for the existin
- [PR #21382](https://github.com/vllm-project/vllm-ascend/pull/21382) 已合并
  - 中文：[Refactor] 移除 obsolete A5 index_fill workaround
  - 原文：[Refactor] Remove obsolete A5 index_fill workaround
  - 说明：移除 the temporary A5 index fill workaround introduced in 16992. The current dependency stack (CANN 9.2.1 and torch-npu 2.10.0.post7) supports native device indices without per-index host scalar extraction or synchronization. - 移除 the
- [PR #21440](https://github.com/vllm-project/vllm-ascend/pull/21440) 已合并
  - 中文：[v0.32.0rc][Doc] Translated Doc files 2026-11-10
  - 说明：Auto-Translation Summary Translated 67 file(s): - <code /home/runner/ work/vllm-ascend/vllm-ascend/docs/source/locale/zh CN/LC MESSAGES/developer guide/Design Documents/上下文并行.po</code - <code /home/runner/ work/vllm-ascend/vllm-a
- [PR #21387](https://github.com/vllm-project/vllm-ascend/pull/21387) 已合并
  - 中文：[BugFix] Preserve mixed-精度 Kimi MLA output gates
  - 原文：[BugFix] Preserve mixed-precision Kimi MLA output gates
  - 说明：修复 a mixed-精度 权重-加载 回退 exposed by the vLLM 0.33 Kimi MLA gate fusion. Upstream AMD Kimi now packs q a proj , kv a proj with mqa and g proj into KimiK3MergedQKVGateLinear . Ascend's ModelSlim mapping still describes
- [Issue #21451](https://github.com/vllm-project/vllm-ascend/issues/21451) 进行中
  - 中文：[RFC] 新增 AI review mechanism
  - 原文：[RFC]: Add AI review mechanism
- [PR #19000](https://github.com/vllm-project/vllm-ascend/pull/19000) 已合并
  - 中文：[Feature] 新增 int8 quantized all-减少 for large bf16 TP collectives on Atlas A2
  - 原文：[Feature] Add int8 quantized all-reduce for large bf16 TP collectives on Atlas A2
  - 说明：What does this PR do? Adds an opt-in int8 quantized all-减少 for large bf16 TP collectives on Atlas A2 (910B series, A3-ready), halving the 通信 volume of the bandwidth-bound 预填充 all-reduces (注意力 output projection / MoE
- [Issue #16396](https://github.com/vllm-project/vllm-ascend/issues/16396) 已关闭
  - 中文：[Bug] enable_reduce_sample returns incorrect vocabulary IDs for greedy requests in mixed batches
  - 原文：[Bug]: enable_reduce_sample returns incorrect vocabulary IDs for greedy requests in mixed batches
- [PR #21410](https://github.com/vllm-project/vllm-ascend/pull/21410) 已合并
  - 中文：[BugFix][Test] 修复 D3 CPU reference 加载 without accelerate
  - 原文：[BugFix][Test] Fix D3 CPU reference loading without accelerate
  - 说明：修复 the D3 CPU reference test when ModelScope wraps Transformers model 加载. Normalize the CPU device map at Transformers' validation boundary so the reference model loads without an accelerate dependency. Related to 21407 (D3 test failu
- [PR #21413](https://github.com/vllm-project/vllm-ascend/pull/21413) 进行中
  - 中文：[BugFix][Kernel] 修复 W4A8 combine token accounting
  - 原文：[BugFix][Kernel] Fix W4A8 combine token accounting
  - 说明：CombineV2 in dispatch ffn combine w4 a8 compares maxOutputSize , a logical-token capacity, with preSrcExpertSum , an offset accumulated after doubling W4A8 rows. This can truncate valid expert tokens even when their total fits the configure
- [PR #21229](https://github.com/vllm-project/vllm-ascend/pull/21229) 已合并
  - 中文：[BugFix][KV Cache] 遵循 upstream 前缀缓存 保留 配置
  - 原文：[BugFix][KV Cache] Honor upstream prefix cache retention configuration
  - 说明：The Ascend hybrid HBM coordinator and AscendStore 调度器/worker still read getattr(vllm.envs, "VLLM 前缀缓存 保留 INTERVAL", None) . Upstream vLLM 移除 that environment variable in vllm 55353, so these paths silently select N

#### 2026-11-09

- [Issue #21383](https://github.com/vllm-project/vllm-ascend/issues/21383) 进行中
  - 中文：[Bug][310P] **Title: Clarification on KV 缓存 Transfer Limitation and PD Disaggregation 支持**
  - 原文：[Bug]: **Title: [310P] Clarification on KV Cache Transfer Limitation and PD Disaggregation Support**
- [PR #21380](https://github.com/vllm-project/vllm-ascend/pull/21380) 已合并
  - 中文：[BugFix] 恢复 PCP 预填充 classification only for SFA 注意力
  - 原文：[BugFix] Restore PCP prefill classification only for SFA attention
  - 说明：With PCP8, one remaining prompt token plus five 投机 lookahead positions can produce shards starting beyond the prompt boundary. These shards are locally classified as 解码 although their request is globally prefilling. For SFA att
- [PR #19826](https://github.com/vllm-project/vllm-ascend/pull/19826) 已合并
  - 中文：[Feature] 遵循 device IDs in KV transfer and native tiering 卸载
  - 原文：[Feature] Honor device IDs in KV transfer and native tiering offload
  - 说明：With --device-ids 1,3 , SFA Remote D2H sender threads could bind to devices 0,1 using local ranks. Capture the worker's selected NPU with torch.npu.current device() and bind the sender thread to that device. In non-replicated native tiering
- [PR #21293](https://github.com/vllm-project/vllm-ascend/pull/21293) 已合并
  - 中文：[BugFix][0.32.0rc][xlite] 修复 解码-only token-budget underestimation for 投机解码
  - 原文：[BugFix][0.32.0rc][xlite] Fix decode-only token-budget underestimation for speculative decoding
  - 说明：Cherry-picked from PR 20937. This PR fixes xlite 's underestimation of the tensor pool size in 解码-only mode when 投机解码 is 启用, and reworks the token-budget 配置 to follow the actual forward scheduling constra
- [PR #20937](https://github.com/vllm-project/vllm-ascend/pull/20937) 已合并
  - 中文：[BugFix][xlite] 修复 解码-only token-budget underestimation for 投机解码
  - 原文：[BugFix][xlite] Fix decode-only token-budget underestimation for speculative decoding
  - 说明：This PR fixes xlite 's underestimation of the tensor pool size in 解码-only mode when 投机解码 is 启用, and reworks the token-budget 配置 to follow the actual forward scheduling constraints. In 解码-only mode, xl
- [PR #20964](https://github.com/vllm-project/vllm-ascend/pull/20964) 已合并
  - 中文：[BugFix] Size DSA SAS 元数据 buffers for SparseFlashMla
  - 原文：[BugFix] Size DSA SAS metadata buffers for SparseFlashMla
  - 说明：BF16 SparseFlashMla and FP8/TurboQuant MixedQuant 元数据 operators produce 2048 int32 entries. Select the SAS buffer length from the active 元数据 operator so ordinary and 投机 buffers retain all 2048 entries; keep QLI and legacy
- [PR #21114](https://github.com/vllm-project/vllm-ascend/pull/21114) 已合并
  - 中文：[BugFix][SpecDecode] Provision target embeddings before DFlash2 PP sharing
  - 说明：DFlash2 initialization fails on a later pipeline stage when the target input embedding is a PPMissingLayer : upstream embedding sharing runs before Ascend draft post-processing and raises needs the target input embedding, but it is unavaila
- [PR #20109](https://github.com/vllm-project/vllm-ascend/pull/20109) 已合并
  - 中文：[BugFix][Sample] Count the selected-token rank at or above its logit
  - 说明：Refs vllm-project/vllm 42259. The Ascend rank 内核 counts strictly greater logits ( ), while upstream uses = . This PR aligns that comparison: a unique maximum ranks 1, and both members of a two-way top tie rank 2. Following review, this
- [PR #21317](https://github.com/vllm-project/vllm-ascend/pull/21317) 已合并
  - 中文：[Platform][Doc] 新增 sunset deprecation warnings and documentation for dynamic chunk CPP and GQA DCP
  - 原文：[Platform][Doc] Add sunset deprecation warnings and documentation for dynamic chunk CPP and GQA DCP
  - 说明：This PR introduces sunset deprecation warnings and documentation 更新 for two features that are entering the sunset process: 1. Dynamic chunk size Chunked Pipeline Parallelism (CPP) : - Deprecation rationale: Dense models with long seque
- [PR #21306](https://github.com/vllm-project/vllm-ascend/pull/21306) 已合并
  - 中文：[Platform][Doc] 新增 sunset deprecation warnings and documentation for dynamic chunk CPP and GQA DCP (v0.32)
  - 原文：[Platform][Doc] Add sunset deprecation warnings and documentation for dynamic chunk CPP and GQA DCP (v0.32)
  - 说明：This PR introduces sunset deprecation warnings and documentation 更新 for two features that are entering the sunset process in v0.32.0: 1. Dynamic chunk size Chunked Pipeline Parallelism (CPP) : - Deprecation rationale: Dense models with
- [PR #18236](https://github.com/vllm-project/vllm-ascend/pull/18236) 已合并
  - 中文：[Feature][perf] 减少 LMHead padding using synchronized DP token counts
  - 原文：[Feature][perf]: reduce LMHead padding using synchronized DP token counts
  - 说明：减少 unnecessary LMHead padding for the target model and MTP drafter by deriving padding sizes from synchronized DP token buckets instead of always using the configured maximum. Keep real and dummy runs consistent so graph capture and rep
- [PR #20097](https://github.com/vllm-project/vllm-ascend/pull/20097) 已合并
  - 中文：[Refactor][Worker] 移除 Model Runner V1
  - 原文：[Refactor][Worker] Remove Model Runner V1
  - 说明：Model Runner V1 was isolated into vllm ascend/worker/v1/ and the 共享 code stopped depending on it. This PR removes the runner itself, the 切换 that selected it, and every reference that kept it reachable. - Delete vllm ascend/worker/v1
- [Issue #21064](https://github.com/vllm-project/vllm-ascend/issues/21064) 已关闭
  - 中文：[Bug] Boolean env vars COMPILE_CUSTOM_KERNELS / VERBOSE raise unclear ValueError for true/false or empty values
  - 原文：[Bug]: Boolean env vars COMPILE_CUSTOM_KERNELS / VERBOSE raise unclear ValueError for true/false or empty values
- [PR #21067](https://github.com/vllm-project/vllm-ascend/pull/21067) 已合并
  - 中文：[BugFix][Build] Parse boolean env vars robustly and report invalid values
  - 说明：COMPILE CUSTOM 内核 and VERBOSE were parsed with bool(int(os.getenv(...))) , which has three problems: 1. export COMPILE CUSTOM 内核=true raises ValueError: invalid literal for int() with base 10: 'true' — the message never names the
- [PR #20905](https://github.com/vllm-project/vllm-ascend/pull/20905) 已合并
  - 中文：[BugFix][Build] Reuse operator 缓存 across source checkouts
  - 原文：[BugFix][Build] Reuse operator cache across source checkouts
  - 说明：Two identical source checkouts should be able to share the persistent build 缓存 when their prepared inputs, compiler commands and toolchain match. Build checkout A, move its entire csrc/build 缓存 to a clean checkout B, and install from
- [PR #19919](https://github.com/vllm-project/vllm-ascend/pull/19919) 已合并
  - 中文：[Attention][BugFix] Ensure ENCODER_ONLY layers in 池化 models bypass causal path
  - 原文：[Attention][BugFix] Ensure ENCODER_ONLY layers in pooling models bypass causal path
  - 说明：AscendAttentionBackendImpl.forward chose the bidirectional 池化 path from attn 元数据.causal alone. ENCODER ONLY layers of hybrid models (Gated DeltaNet + full 注意力, e.g. the Qwen3.5-based Decision 3.0 / D3 检查点) reach the
- [PR #20830](https://github.com/vllm-project/vllm-ascend/pull/20830) 已合并
  - 中文：[BugFix] Fail fast when a declared QuaRot rotation file is missing
  - 说明：load engram rotation block() serves two purposes at once: it loads the saved QuaRot basis when a 检查点 declares one, and it probes for <model /optional/quarot.safetensors when nothing was declared. Both branches currently end in torch.
- [Issue #21332](https://github.com/vllm-project/vllm-ascend/issues/21332) 进行中
  - 中文：[RFC] 新增 KV Pool environment validation and 修复-SLO capacity search tools
  - 原文：[RFC]: Add KV Pool environment validation and fixed-SLO capacity search tools
  - 说明：Motivation. KV Pool deployment involves multiple hardware, 运行时, network, storage, and software dependencies. Users often discover environment problems only when the service starts or when KV Pool initialization fails. A standardized pre
- [PR #21326](https://github.com/vllm-project/vllm-ascend/pull/21326) 进行中
  - 中文：[BugFix][MoE] Allocate EPLB load counters directly on NPU
  - 说明：Allocate the EPLB expert-load counter directly on NPU. During encoder-only model initialization, the skipped language model can be constructed under a meta default device. Creating the counter on that default device and then calling .npu()
- [PR #20381](https://github.com/vllm-project/vllm-ascend/pull/20381) 已合并
  - 中文：[Ops][BugFix] Derive rotary_mode from is_neox_style in AscendMRotaryEmbedding
  - 原文：[Ops][BugFix]Derive rotary_mode from is_neox_style in AscendMRotaryEmbedding
  - 说明：Fixes silently-wrong output for GPT-J style mRoPE models (e.g. GLM-OCR) on Ascend. AscendMRotaryEmbedding.forward oot hardcodes rotary mode="half". npu mrope interprets rotary mode as the Q/K pairing scheme: - "half" → GPT-NeoX chunk-half p
