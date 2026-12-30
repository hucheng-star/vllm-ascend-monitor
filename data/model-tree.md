# vLLM-Ascend 模型版本树

更新时间：2026-12-30T23:00:23.758Z

版本按日期由近到远排列。同一条说明若点名多个模型，会同时出现在这些模型下。

- 英文原文：https://raw.githubusercontent.com/vllm-project/vllm-ascend/main/docs/source/user_guide/release_notes.md
- 中文文档：https://docs.vllm.ai/projects/ascend/zh-cn/latest/user_guide/release_notes.html 、 https://docs.vllm.ai/projects/ascend/zh-cn/v0.23.0/user_guide/release_notes.html

## DeepSeek

### DeepSeek V4 Flash

#### v0.35.0rc1 · 2026.12.22（中文）

##### 功能特性

- 在 Model Runner V2 上增加了后缀投机解码（suffix speculative decoding），通过 --speculative-config 中的 "method": "suffix" 启用，无需额外的 draft 模型；它支持可选的自适应验证（ enableadaptiveverification ），并已在 DeepSeek-V4-Flash 上完成端到端验证。参见 投机解码 指南。 [#20854](https://github.com/vllm-project/vllm-ascend/issues/20854)

#### v0.30.0.post2 · 2026.12.08（中文）

##### 文档

- 更新模型部署指南：GLM-5.3 950DT 池化以及 GLM-5.3-Flash A2 分离式预填充、SSD 卸载和拓扑字段；DeepSeek-V4.1-Flash A2 部署；DeepSeek-V4-Flash A2 DSpark 256K/1M 上下文和 shell 示例；DeepSeek-V4-Pro PD 会合地址；Kimi-K3 Model Runner V2 要求、混合/PD 配置和 1M 池化 PD；Kimi-K2.6 部署；Qwen3-Dense 部署锚点；Qwen3.5-397B-A17B；Qwen3.6-35B-A3B w8a8 dtype；移除过时的 DeepSeek-V4-Flash MTP 示例和 jemalloc 指导；以及 A5 容器设备列表更正。 [#23596](https://github.com/vllm-project/vllm-ascend/issues/23596) [#21279](https://github.com/vllm-project/vllm-ascend/issues/21279) [#20753](https://github.com/vllm-project/vllm-ascend/issues/20753) [#20284](https://github.com/vllm-project/vllm-ascend/issues/20284) [#20295](https://github.com/vllm-project/vllm-ascend/issues/20295) [#20293](https://github.com/vllm-project/vllm-ascend/issues/20293) [#20901](https://github.com/vllm-project/vllm-ascend/issues/20901) [#21222](https://github.com/vllm-project/vllm-ascend/issues/21222) [#20588](https://github.com/vllm-project/vllm-ascend/issues/20588) [#23301](https://github.com/vllm-project/vllm-ascend/issues/23301) [#20380](https://github.com/vllm-project/vllm-ascend/issues/20380) [#21422](https://github.com/vllm-project/vllm-ascend/issues/21422) [#20649](https://github.com/vllm-project/vllm-ascend/issues/20649) [#20306](https://github.com/vllm-project/vllm-ascend/issues/20306) [#21560](https://github.com/vllm-project/vllm-ascend/issues/21560) [#20267](https://github.com/vllm-project/vllm-ascend/issues/20267) [#20708](https://github.com/vllm-project/vllm-ascend/issues/20708) [#22080](https://github.com/vllm-project/vllm-ascend/issues/22080) [#20460](https://github.com/vllm-project/vllm-ascend/issues/20460)

#### v0.32.0rc1 · 2026.11.10（中文）

##### 文档

- 更新 DeepSeek V4.1-Flash 在 A2 上的部署指引，并从 DeepSeek V4-Flash 教程中移除过时的 MTP 部署示例，同时保留受支持的 DSpark 服务配置。 [#20292](https://github.com/vllm-project/vllm-ascend/issues/20292) [#20323](https://github.com/vllm-project/vllm-ascend/issues/20323)

#### v0.30.0 · 2026.10.29（中文）

这是 vLLM Ascend v0.30.0 的稳定版本，基于 v0.29 发布线构建，并通过 main2main 流水线与上游 vLLM v0.30.0 对齐。在 v0.30.0rc1 的基础上，本版本集成了 FlashMLA decode 与 DCP 和 DSpark 的配合，扩展了 KV Pool 分层池化和 PCP 投机解码，针对新的量化格式增强了 EPLB 的健壮性，并修复了 RC 周期内报告的 attention、MoE、KV transfer 和 Model Runner V2 执行方面的稳定性问题。本版本仍聚焦于旗舰模型： DeepSeek V4.1 、 GLM-5.3 、 GLM-5.3-Flash 、 Qwen3.8-27B 、 DeepSeek V4-Flash/Pro 、 Kimi K3 。超出 v0.30.0 声明范围的模型或硬件组合不属于本版本的发布承诺。请参阅 官方文档 开始使用。

##### 亮点

- DeepSeek V4.1 ：在 Model Runner V2 上新增 DeepSeek V4.1 支持，启用 torch.compile，并通过原地旋转位置编码、复用过滤后的 RoPE 查找以及移除冗余的 DSV4.1 indexer/SP 拷贝来加速启动；为 DSA 稀疏模型（DeepSeek V4 Flash；仅 A2/A3）新增 TurboQuant 4-bit 潜在 KV cache，包括 V1 runner 中的打包 KV cache；修复 ModelSlim 量化的 DSV4 权重布局，并为 V4.1 新增 AscendStore 准备，同时使用 DSL 打包注意力算子（QLI/QSLI/MQSMLA）。 [#17927](https://github.com/vllm-project/vllm-ascend/issues/17927) [#16899](https://github.com/vllm-project/vllm-ascend/issues/16899) [#17726](https://github.com/vllm-project/vllm-ascend/issues/17726) [#17676](https://github.com/vllm-project/vllm-ascend/issues/17676) [#18026](https://github.com/vllm-project/vllm-ascend/issues/18026) [#18081](https://github.com/vllm-project/vllm-ascend/issues/18081) [#16548](https://github.com/vllm-project/vllm-ascend/issues/16548) [#16978](https://github.com/vllm-project/vllm-ascend/issues/16978) [#17067](https://github.com/vllm-project/vllm-ascend/issues/17067) [#17165](https://github.com/vllm-project/vllm-ascend/issues/17165) [#17483](https://github.com/vllm-project/vllm-ascend/issues/17483) [#16973](https://github.com/vllm-project/vllm-ascend/issues/16973) †
- GLM-5.2 / DeepSeek V4 Flash 0731 / DeepSeek V4 Pro 0813 精度与性能 ：解决 GLM-5.2 DSpark 接受率回退问题以及 DeepSeek V4 Flash-0731 / Pro-0813 精度问题（推理强度对齐、routed SwiGLU 限制和前端行为），并跨层复用 DSV4 compressor 元数据以提升性能。 [#12262](https://github.com/vllm-project/vllm-ascend/issues/12262) [#13531](https://github.com/vllm-project/vllm-ascend/issues/13531) [#13993](https://github.com/vllm-project/vllm-ascend/issues/13993) [#14074](https://github.com/vllm-project/vllm-ascend/issues/14074) [#14397](https://github.com/vllm-project/vllm-ascend/issues/14397) [#14624](https://github.com/vllm-project/vllm-ascend/issues/14624) [#14994](https://github.com/vllm-project/vllm-ascend/issues/14994) †

#### v0.30.0rc1 · 2026.10.11（中文）

##### 功能特性

- 在 A2/A3 上使用 Model Runner V2，为 DeepSeek V4 Flash 新增 TurboQuant 4-bit latent KV cache 支持。 [#17676](https://github.com/vllm-project/vllm-ascend/issues/17676)

##### 文档

- 新增 DeepSeek V4.1 Flash A3 PD 部署指南，并记录了 DSV4-Flash/Pro 和 GLM-5.2 的 W4A4C8 量化方案。 [#17099](https://github.com/vllm-project/vllm-ascend/issues/17099) [#17226](https://github.com/vllm-project/vllm-ascend/issues/17226)

#### v0.26.0rc1 · 2026.09.03（中文）

这是 vLLM Ascend v0.26.0 的首个候选发布版本，与上游 vLLM v0.26.0 对齐。该版本为模型受限版本，已完整验证的模型包括 Kimi K3、GLM-5.2、DeepSeek V4 Flash 0731、DeepSeek V4 Pro 0813。其他模型的可用性不作保证。完整测试报告请参见： v0.26.0rc1 测试结论 。请参考 官方文档 开始使用。

##### 亮点

- GLM-5.2 / DeepSeek V4 Flash 0731 / DeepSeek V4 Pro 0813精度和性能 ：解决了GLM-5.2 DSpark接受率回退和DeepSeek V4 Flash-0731 / Pro-0813精度问题（推理努力对齐、路由SwiGLU限制和前端行为），并跨层重用DSV4压缩器元数据以提升性能。 [#12262](https://github.com/vllm-project/vllm-ascend/issues/12262) [#13531](https://github.com/vllm-project/vllm-ascend/issues/13531) [#13993](https://github.com/vllm-project/vllm-ascend/issues/13993) [#14074](https://github.com/vllm-project/vllm-ascend/issues/14074) [#14397](https://github.com/vllm-project/vllm-ascend/issues/14397) [#14624](https://github.com/vllm-project/vllm-ascend/issues/14624) [#14994](https://github.com/vllm-project/vllm-ascend/issues/14994)

##### 已知问题

- 开启 pooling 后，DeepSeek-V4-Flash 在 128k 输入/1k 输出负载下可能出现性能回退，单前缀请求尤为明显。 [#15649](https://github.com/vllm-project/vllm-ascend/issues/15649)
- KV pooling 在某些长上下文负载中可能造成轻微的单前缀性能回退，包括 DeepSeek-V4-Flash 128k-1k 和 Qwen3-32B A2 PD 混合场景。目前仍在排查中。 [#15649](https://github.com/vllm-project/vllm-ascend/issues/15649) [#15295](https://github.com/vllm-project/vllm-ascend/issues/15295) [#12234](https://github.com/vllm-project/vllm-ascend/issues/12234)

#### v0.23.0 · 2026.08.16（中文）

##### 已知问题

- 由于评测过程中存在间歇性失败（包括容器崩溃、超时、依赖下载失败以及 agent 的不确定性），DeepSeek V4 Flash 和 GLM-5.1 的 SWE 基准测试结果可能有所波动。 [#14326](https://github.com/vllm-project/vllm-ascend/issues/14326)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 通过保留路由权重精度，修复了DeepSeek V4 Flash W4A8-MXFP4在Ascend 950上的all-gather EP推理问题。 [#11498](https://github.com/vllm-project/vllm-ascend/issues/11498) [#11663](https://github.com/vllm-project/vllm-ascend/issues/11663) [#11718](https://github.com/vllm-project/vllm-ascend/issues/11718)

##### 已知问题

- 在报告的DeepSeek V4 Flash W8A8 MTP P/D分离部署中，第二轮aisbench可能导致来自另一卡的worker进程出现在NPU设备上。 [#12338](https://github.com/vllm-project/vllm-ascend/issues/12338)
- 多级池化仍是实验性功能，仍存在已知问题，包括使用 Layerwise 掩码时 DeepSeek-V4-Flash 启动失败，以及某些 Mooncake SSD 场景下的服务挂起。 [#10964](https://github.com/vllm-project/vllm-ascend/issues/10964)

#### v0.22.1rc1 · 2026.06.30（中文）

##### 已知问题

- 多级池化仍是一个实验性功能，并且仍然存在已知问题，包括 DeepSeek-V4-Flash 使用 Layerwise 掩码时启动失败，以及在某些 Mooncake SSD 场景下服务挂起。 [#10964](https://github.com/vllm-project/vllm-ascend/issues/10964)

### DeepSeek V4 Pro

#### v0.30.0.post2 · 2026.12.08（中文）

##### 文档

- 更新模型部署指南：GLM-5.3 950DT 池化以及 GLM-5.3-Flash A2 分离式预填充、SSD 卸载和拓扑字段；DeepSeek-V4.1-Flash A2 部署；DeepSeek-V4-Flash A2 DSpark 256K/1M 上下文和 shell 示例；DeepSeek-V4-Pro PD 会合地址；Kimi-K3 Model Runner V2 要求、混合/PD 配置和 1M 池化 PD；Kimi-K2.6 部署；Qwen3-Dense 部署锚点；Qwen3.5-397B-A17B；Qwen3.6-35B-A3B w8a8 dtype；移除过时的 DeepSeek-V4-Flash MTP 示例和 jemalloc 指导；以及 A5 容器设备列表更正。 [#23596](https://github.com/vllm-project/vllm-ascend/issues/23596) [#21279](https://github.com/vllm-project/vllm-ascend/issues/21279) [#20753](https://github.com/vllm-project/vllm-ascend/issues/20753) [#20284](https://github.com/vllm-project/vllm-ascend/issues/20284) [#20295](https://github.com/vllm-project/vllm-ascend/issues/20295) [#20293](https://github.com/vllm-project/vllm-ascend/issues/20293) [#20901](https://github.com/vllm-project/vllm-ascend/issues/20901) [#21222](https://github.com/vllm-project/vllm-ascend/issues/21222) [#20588](https://github.com/vllm-project/vllm-ascend/issues/20588) [#23301](https://github.com/vllm-project/vllm-ascend/issues/23301) [#20380](https://github.com/vllm-project/vllm-ascend/issues/20380) [#21422](https://github.com/vllm-project/vllm-ascend/issues/21422) [#20649](https://github.com/vllm-project/vllm-ascend/issues/20649) [#20306](https://github.com/vllm-project/vllm-ascend/issues/20306) [#21560](https://github.com/vllm-project/vllm-ascend/issues/21560) [#20267](https://github.com/vllm-project/vllm-ascend/issues/20267) [#20708](https://github.com/vllm-project/vllm-ascend/issues/20708) [#22080](https://github.com/vllm-project/vllm-ascend/issues/22080) [#20460](https://github.com/vllm-project/vllm-ascend/issues/20460)

#### v0.30.0 · 2026.10.29（中文）

##### 亮点

- GLM-5.2 / DeepSeek V4 Flash 0731 / DeepSeek V4 Pro 0813 精度与性能 ：解决 GLM-5.2 DSpark 接受率回退问题以及 DeepSeek V4 Flash-0731 / Pro-0813 精度问题（推理强度对齐、routed SwiGLU 限制和前端行为），并跨层复用 DSV4 compressor 元数据以提升性能。 [#12262](https://github.com/vllm-project/vllm-ascend/issues/12262) [#13531](https://github.com/vllm-project/vllm-ascend/issues/13531) [#13993](https://github.com/vllm-project/vllm-ascend/issues/13993) [#14074](https://github.com/vllm-project/vllm-ascend/issues/14074) [#14397](https://github.com/vllm-project/vllm-ascend/issues/14397) [#14624](https://github.com/vllm-project/vllm-ascend/issues/14624) [#14994](https://github.com/vllm-project/vllm-ascend/issues/14994) †

#### v0.26.0rc1 · 2026.09.03（中文）

这是 vLLM Ascend v0.26.0 的首个候选发布版本，与上游 vLLM v0.26.0 对齐。该版本为模型受限版本，已完整验证的模型包括 Kimi K3、GLM-5.2、DeepSeek V4 Flash 0731、DeepSeek V4 Pro 0813。其他模型的可用性不作保证。完整测试报告请参见： v0.26.0rc1 测试结论 。请参考 官方文档 开始使用。

##### 亮点

- GLM-5.2 / DeepSeek V4 Flash 0731 / DeepSeek V4 Pro 0813精度和性能 ：解决了GLM-5.2 DSpark接受率回退和DeepSeek V4 Flash-0731 / Pro-0813精度问题（推理努力对齐、路由SwiGLU限制和前端行为），并跨层重用DSV4压缩器元数据以提升性能。 [#12262](https://github.com/vllm-project/vllm-ascend/issues/12262) [#13531](https://github.com/vllm-project/vllm-ascend/issues/13531) [#13993](https://github.com/vllm-project/vllm-ascend/issues/13993) [#14074](https://github.com/vllm-project/vllm-ascend/issues/14074) [#14397](https://github.com/vllm-project/vllm-ascend/issues/14397) [#14624](https://github.com/vllm-project/vllm-ascend/issues/14624) [#14994](https://github.com/vllm-project/vllm-ascend/issues/14994)

#### v0.23.0 · 2026.08.16（中文）

##### 已知问题

- DeepSeek V4 Pro 存在一个尚未解决的长时间运行稳定性报告，涉及内存使用持续增长。 [#12345](https://github.com/vllm-project/vllm-ascend/issues/12345)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 已知问题

- A3和Ascend 950产品上的DeepSeek V4 Pro在P/D分离和共置部署中均可能显示持续增加的内存使用，最终导致OOM或服务不稳定。 [#12345](https://github.com/vllm-project/vllm-ascend/issues/12345)

### DeepSeek V4.1

#### v0.35.0rc2 · 2026.12.30（中文）

##### 稳定性与错误修复

- DeepSeek-V4.1-Flash first-request failure: Preserved grouped woa weight storage during NZ conversion with weightnzmode=2 , fixing HTTP 500 errors on the first request. [#28575](https://github.com/vllm-project/vllm-ascend/issues/28575)

#### v0.35.0rc1 · 2026.12.22（中文）

这是 vLLM Ascend v0.35.0 的首个候选发布版本，与上游 vLLM v0.35.0 对齐。经验证的软件栈升级至 PyTorch 2.13.0 / torchnpu 2.13.0.post1+dev20261216 和 CANN 9.3.020261203200000。本次发布围绕 Ascend 950DT系列产品，以模型为核心： DeepSeek-V4.1-Flash 获得了最大规模的推理优化，新增支持模型 Hy4-Flash 和 Qwen4-35B-A3B ， Qwen3.8-Flash-Next 和 MiniMax-M3.1-Flash 则新增了 KV 缓存和稀疏注意力能力。请按照 官方文档 开始使用。

##### 亮点

- DeepSeek-V4.1-Flash： 提升了昇腾 950DT 的服务吞吐量和长上下文服务能力（请参阅 DeepSeek-V4.1-Flash 指南 ）：新增昇腾 950 上的原生 FlashMLA 注意力，可通过 --attention-backend FLASHMLAMEGAATTNDSV41 选择，并使用打包的 SWA 与 C1/C2 KV 缓存以加快预填充；扩展了 Engram 支持，在昇腾 950 上支持跨 DP 的 HBM Engram 表（ engramconfig.embeddingacrossdp ）、 engramconfig 中的 MemFabric 卸载池（ embeddedpool 或 standalonepool ）、共享主机表的静态多所有者放置，以及在昇腾 950 上为 MXFP8 表自动使用 DeepEP 共享主机存储；扩展了昇腾 950 上的 MRV2 P/D 生产者，支持跨 DCP rank 分片长上下文缓存和索引缓存，并结合逐层 KV 池化、预填充上下文并行和整块交错，提升了生产者 KV 缓存容量。有关实测收益，请参阅性能。 [#24599](https://github.com/vllm-project/vllm-ascend/issues/24599) [#25405](https://github.com/vllm-project/vllm-ascend/issues/25405) [#24606](https://github.com/vllm-project/vllm-ascend/issues/24606) [#23117](https://github.com/vllm-project/vllm-ascend/issues/23117) [#21246](https://github.com/vllm-project/vllm-ascend/issues/21246) [#26025](https://github.com/vllm-project/vllm-ascend/issues/26025) [#25265](https://github.com/vllm-project/vllm-ascend/issues/25265)

##### 性能

- DeepSeek-V4.1-Flash：

##### 文档

- 新增了适用于 A2、A3 和 950DT 的 DeepSeek-V4.1-Flash 部署与调优指南，包括 DSpark 自适应校验和 draft ACL Graph、A3 的 Docker 挂载与 Memcache 容量配置、A2 的 weightnzmode 与启动器参数、移除 A2 的 enablefusedmc2 覆盖项、950DT 的 1P1D 与 Memcache 配置，以及修正后的代理示例。 [#24178](https://github.com/vllm-project/vllm-ascend/issues/24178) [#25633](https://github.com/vllm-project/vllm-ascend/issues/25633) [#25450](https://github.com/vllm-project/vllm-ascend/issues/25450) [#26035](https://github.com/vllm-project/vllm-ascend/issues/26035) [#26037](https://github.com/vllm-project/vllm-ascend/issues/26037) [#26050](https://github.com/vllm-project/vllm-ascend/issues/26050) [#26341](https://github.com/vllm-project/vllm-ascend/issues/26341) [#26372](https://github.com/vllm-project/vllm-ascend/issues/26372)

#### v0.30.0.post2 · 2026.12.08（中文）

##### 文档

- 更新模型部署指南：GLM-5.3 950DT 池化以及 GLM-5.3-Flash A2 分离式预填充、SSD 卸载和拓扑字段；DeepSeek-V4.1-Flash A2 部署；DeepSeek-V4-Flash A2 DSpark 256K/1M 上下文和 shell 示例；DeepSeek-V4-Pro PD 会合地址；Kimi-K3 Model Runner V2 要求、混合/PD 配置和 1M 池化 PD；Kimi-K2.6 部署；Qwen3-Dense 部署锚点；Qwen3.5-397B-A17B；Qwen3.6-35B-A3B w8a8 dtype；移除过时的 DeepSeek-V4-Flash MTP 示例和 jemalloc 指导；以及 A5 容器设备列表更正。 [#23596](https://github.com/vllm-project/vllm-ascend/issues/23596) [#21279](https://github.com/vllm-project/vllm-ascend/issues/21279) [#20753](https://github.com/vllm-project/vllm-ascend/issues/20753) [#20284](https://github.com/vllm-project/vllm-ascend/issues/20284) [#20295](https://github.com/vllm-project/vllm-ascend/issues/20295) [#20293](https://github.com/vllm-project/vllm-ascend/issues/20293) [#20901](https://github.com/vllm-project/vllm-ascend/issues/20901) [#21222](https://github.com/vllm-project/vllm-ascend/issues/21222) [#20588](https://github.com/vllm-project/vllm-ascend/issues/20588) [#23301](https://github.com/vllm-project/vllm-ascend/issues/23301) [#20380](https://github.com/vllm-project/vllm-ascend/issues/20380) [#21422](https://github.com/vllm-project/vllm-ascend/issues/21422) [#20649](https://github.com/vllm-project/vllm-ascend/issues/20649) [#20306](https://github.com/vllm-project/vllm-ascend/issues/20306) [#21560](https://github.com/vllm-project/vllm-ascend/issues/21560) [#20267](https://github.com/vllm-project/vllm-ascend/issues/20267) [#20708](https://github.com/vllm-project/vllm-ascend/issues/20708) [#22080](https://github.com/vllm-project/vllm-ascend/issues/22080) [#20460](https://github.com/vllm-project/vllm-ascend/issues/20460)
- 新增故障排除和参考内容：主机固定内存 207001 / EL0018 FAQ 和 DeepSeek-V4.1-Flash 警告、FAQ 26 渲染修复、DeepSeek-V4 模型的 ModelScope 下载链接、评估指南索引、部署配置详情和硬件信息。 [#23028](https://github.com/vllm-project/vllm-ascend/issues/23028) [#23141](https://github.com/vllm-project/vllm-ascend/issues/23141) [#21950](https://github.com/vllm-project/vllm-ascend/issues/21950) [#21074](https://github.com/vllm-project/vllm-ascend/issues/21074) [#20316](https://github.com/vllm-project/vllm-ascend/issues/20316) [#21086](https://github.com/vllm-project/vllm-ascend/issues/21086)

##### 稳定性与错误修复

- 修复了启用 KV Pool 时 Atlas 800I A3 上 DeepSeek-V4.1-Flash 的精度回退问题：在分块预填充期间，KV Pool 可能会以历史键发布已释放的滑动窗口槽位。现在会在构建运行中请求元数据之前从当前请求表刷新 SWA 组 ID，并跳过非正块 ID。 [#21556](https://github.com/vllm-project/vllm-ascend/issues/21556)

#### v0.34.0rc1 · 2026.12.03（中文）

这是 vLLM Ascend v0.34.0 的首个候选版本，与上游 vLLM v0.34.0 保持一致。这个以模型为核心的版本为 A2、A3 和 Ascend 950DT系列产品上的 DeepSeek-V4.1-Flash 带来了性能和推理服务改进，并新增了对 A3 和 Ascend 950DT系列产品上 Kimi-K3.1-Pro 的支持。它还改进了上下文并行、投机解码、量化通信以及 KV Cache Pool 的可靠性。请按照 官方文档 开始使用。

##### 亮点

- DeepSeek-V4.1-Flash： 提升了 A2、A3 和 950DT 上的服务吞吐与内存效率（参见 DeepSeek-V4.1-Flash 指南 ）：共享主机 Engram 表（ --additional-config 中的 sharedengram ，参见 A3 和 A2/950DT 指南）在 4 节点 A3 3P1D 部署中使各 P/D 实例的主机 Engram 内存最多减少约 75%；MegaMoE 共享专家融合（ enablefusedmc2=3 ）配合 INT8 NZ 权重复用，使 A3 W4A8 稳态解码吞吐最多提升约 13%，并降低 TPOT；DSpark 自适应验证（ --speculative-config 中的 "enableadaptiveverification": true ，参见 投机解码 ）可按请求动态调整草稿深度且不损失精度；Prefill 分层 KV 卸载（ kvconnectorextraconfig 中的 uselayerwise 和 layerwisenumsharedbuffers ，参见 分层 KV 卸载 ）降低了每个 block 的 Prefill HBM 占用。 [#21137](https://github.com/vllm-project/vllm-ascend/issues/21137) [#19528](https://github.com/vllm-project/vllm-ascend/issues/19528) [#20612](https://github.com/vllm-project/vllm-ascend/issues/20612) [#22024](https://github.com/vllm-project/vllm-ascend/issues/22024) [#22128](https://github.com/vllm-project/vllm-ascend/issues/22128) [#23642](https://github.com/vllm-project/vllm-ascend/issues/23642)
- 模型配方： 随本次发布在 vLLM Recipes 上发布了 DeepSeek-V4.1-Flash 和 Kimi-K3.1-Pro 的官方部署配方，提供经过验证的启动命令和调优后的硬件配置，以便更快速地开箱部署。

##### 功能特性

- 新增可选择性启用的跨服务实例 DeepSeek-V4.1 主机侧 Engram 表共享（通过 --additional-config 中的 sharedengram 开启，参见 A3 与 A2/950DT 指南），以减少重复的主机内存占用；新增视觉编码器 ACL 图；并新增采用自定义层划分的实验性流水线并行。 [#19528](https://github.com/vllm-project/vllm-ascend/issues/19528) [#20612](https://github.com/vllm-project/vllm-ascend/issues/20612) [#21519](https://github.com/vllm-project/vllm-ascend/issues/21519) [#19284](https://github.com/vllm-project/vllm-ascend/issues/19284)
- 扩展 KV Cache Pool，支持更细粒度的前缀复用、Mooncake 分层池化的 DCP 与 PCP+KVPP 支持，以及跨 PP 和 PCP 的 Memcache KVPP。为 Qwen3.8-Flash-Next 新增分层 Prefill KV 卸载，并通过 Memcache 和 Mooncake 为 DeepSeek-V4.1 新增分层 KV 卸载与池化。 [#21167](https://github.com/vllm-project/vllm-ascend/issues/21167) [#20949](https://github.com/vllm-project/vllm-ascend/issues/20949) [#21949](https://github.com/vllm-project/vllm-ascend/issues/21949) [#22988](https://github.com/vllm-project/vllm-ascend/issues/22988) [#22024](https://github.com/vllm-project/vllm-ascend/issues/22024) [#21254](https://github.com/vllm-project/vllm-ascend/issues/21254) [#23638](https://github.com/vllm-project/vllm-ascend/issues/23638) [#24185](https://github.com/vllm-project/vllm-ascend/issues/24185)

##### 性能

- DeepSeek-V4.1-Flash: 通过 MegaMoE 共享专家融合（ enablefusedmc2=3 ）和 INT8 NZ 权重复用，加速了 A3 与 950DT 的 prefill 和 decode；实现了 A2/A3 SparseFlashMLA KV 地址缓存、A3 woa NZ 权重布局（ weightnzmode=2 ）与超连接 kernel 优化；并更新了 A3/950DT 的 P/D 并行、 lmhead TP 和 EPLB 调优配置（参见 DeepSeek-V4.1-Flash 指南 ）。通过减少冗余的 KV 压缩、重复的 MXFP8 indexer 量化以及 950DT 上 eager-prefill 的 NPU 内存峰值占用，提升了 PCP 与长上下文 prefill 效率；加速了 A3 的 Engram 门控与哈希路由；并降低了 DSpark decode 的元数据开销和未使用的设备内存预留。 [#22207](https://github.com/vllm-project/vllm-ascend/issues/22207) [#22128](https://github.com/vllm-project/vllm-ascend/issues/22128) [#23642](https://github.com/vllm-project/vllm-ascend/issues/23642) [#22161](https://github.com/vllm-project/vllm-ascend/issues/22161) [#22165](https://github.com/vllm-project/vllm-ascend/issues/22165) [#22673](https://github.com/vllm-project/vllm-ascend/issues/22673) [#24209](https://github.com/vllm-project/vllm-ascend/issues/24209) [#23365](https://github.com/vllm-project/vllm-ascend/issues/23365) [#20374](https://github.com/vllm-project/vllm-ascend/issues/20374) [#20508](https://github.com/vllm-project/vllm-ascend/issues/20508) [#21830](https://github.com/vllm-project/vllm-ascend/issues/21830) [#22592](https://github.com/vllm-project/vllm-ascend/issues/22592) [#21442](https://github.com/vllm-project/vllm-ascend/issues/21442) [#21452](https://github.com/vllm-project/vllm-ascend/issues/21452) [#22485](https://github.com/vllm-project/vllm-ascend/issues/22485) [#23110](https://github.com/vllm-project/vllm-ascend/issues/23110) [#23389](https://github.com/vllm-project/vllm-ascend/issues/23389)
- MoE 与 EPLB: 默认在 MC2/FusedMC2 MoE dispatch 中跳过图填充（graph-padding）行（ VLLMMOESKIPPADDING ，设为 0 可禁用）；在 A3 和 950DT 上将 gating 与 EPLB 专家映射融合（使 A3 上 DeepSeek-V4.1-Flash W4A8 吞吐提升约 1.2%–2.8%）；在 PCP AllGather 之前对 W8A8 激活进行量化；并优化了异步 EPLB 专家映射与负载记录（使 DeepSeek-V4.1-Flash W8A8 在 A3 上的输出吞吐提升 +7.36%；参见 EPLB 指南 ）。 [#20242](https://github.com/vllm-project/vllm-ascend/issues/20242) [#21587](https://github.com/vllm-project/vllm-ascend/issues/21587) [#22911](https://github.com/vllm-project/vllm-ascend/issues/22911) [#22230](https://github.com/vllm-project/vllm-ascend/issues/22230) [#23316](https://github.com/vllm-project/vllm-ascend/issues/23316)

##### 文档

- 新增适用于 A2 和 950DT 的 DeepSeek-V4.1-Flash 部署配方，更新 A3/950DT P/D、代理及 Memcache KV Cache Pool 示例，并新增共享主机 Engram 部署指南。 [#21852](https://github.com/vllm-project/vllm-ascend/issues/21852) [#22575](https://github.com/vllm-project/vllm-ascend/issues/22575) [#22727](https://github.com/vllm-project/vllm-ascend/issues/22727) [#23365](https://github.com/vllm-project/vllm-ascend/issues/23365) [#23625](https://github.com/vllm-project/vllm-ascend/issues/23625) [#23670](https://github.com/vllm-project/vllm-ascend/issues/23670) [#24209](https://github.com/vllm-project/vllm-ascend/issues/24209) [#19528](https://github.com/vllm-project/vllm-ascend/issues/19528) [#20612](https://github.com/vllm-project/vllm-ascend/issues/20612)

##### 稳定性与错误修复

- 修复了 DeepSeek-V4.1-Flash 在涉及 A2 sparse-indexer 构建、Engram、PP 和 MXFP8 DSpark 时的启动失败与 draft 加载失败问题。修正了在使用 SWA 有界重放、前缀缓存复用、逐层 KV 池化以及 DSpark 投机解码时出现的生成错误、MegaMoE 容量错误和提前停止问题。 [#23800](https://github.com/vllm-project/vllm-ascend/issues/23800) [#22521](https://github.com/vllm-project/vllm-ascend/issues/22521) [#22823](https://github.com/vllm-project/vllm-ascend/issues/22823) [#21953](https://github.com/vllm-project/vllm-ascend/issues/21953) [#21623](https://github.com/vllm-project/vllm-ascend/issues/21623) [#23017](https://github.com/vllm-project/vllm-ascend/issues/23017) [#21952](https://github.com/vllm-project/vllm-ascend/issues/21952) [#22453](https://github.com/vllm-project/vllm-ascend/issues/22453) [#23776](https://github.com/vllm-project/vllm-ascend/issues/23776) [#22420](https://github.com/vllm-project/vllm-ascend/issues/22420) [#23643](https://github.com/vllm-project/vllm-ascend/issues/23643) [#23193](https://github.com/vllm-project/vllm-ascend/issues/23193) [#23540](https://github.com/vllm-project/vllm-ascend/issues/23540) [#22122](https://github.com/vllm-project/vllm-ascend/issues/22122)

#### v0.32.0rc1 · 2026.11.10（中文）

这是 vLLM Ascend v0.32.0 的首个候选发布版本（RC），与上游 vLLM v0.32.0 对齐。本版本新增对 MiniMax-M3.1-Flash 和 Qwen3.8-Flash-Next 的支持，并针对 DeepSeek-V4.1-Flash 与 GLM-5.3-Flash 增加了优化。同时还改进了上下文并行、投机解码和 KV Cache 管理。下文的硬件与部署范围总结了各模型指南中所记录的配置，并不代表已验证其他模型与硬件组合。请参考 官方文档 开始使用。

##### 亮点

- DeepSeek-V4.1-Flash： 新增了昇腾 950DT 模型执行支持，增强了编码器/解码器 SWA 有界重放，并为模型主干启用了 torch.compile 。在 A3 上，优化了 QuantLightningIndexer (QLI) Top-K 合并和向量操作，以减少排序、数据移动和工作区开销。 [#17927](https://github.com/vllm-project/vllm-ascend/issues/17927) [#18081](https://github.com/vllm-project/vllm-ascend/issues/18081) [#17496](https://github.com/vllm-project/vllm-ascend/issues/17496) [#17742](https://github.com/vllm-project/vllm-ascend/issues/17742) [#18936](https://github.com/vllm-project/vllm-ascend/issues/18936) [#20441](https://github.com/vllm-project/vllm-ascend/issues/20441)

##### 功能特性

- 扩展了 DeepSeek-V4.1-Flash 上下文并行能力，在 PCP 和 DP 配置下支持 SWA 有界重放，减少了长上下文预填充期间冗余的解码器重放计算。 [#19321](https://github.com/vllm-project/vllm-ascend/issues/19321) [#20210](https://github.com/vllm-project/vllm-ascend/issues/20210)

##### 性能

- 通过减少冗余的 Top-K 排序、合并和数据搬移，优化 A2/A3 上 DeepSeek-V4.1-Flash QuantLightningIndexer（QLI）的实现，提升稀疏注意力索引效率。 [#20441](https://github.com/vllm-project/vllm-ascend/issues/20441)

##### 文档

- 更新 DeepSeek V4.1-Flash 在 A2 上的部署指引，并从 DeepSeek V4-Flash 教程中移除过时的 MTP 部署示例，同时保留受支持的 DSpark 服务配置。 [#20292](https://github.com/vllm-project/vllm-ascend/issues/20292) [#20323](https://github.com/vllm-project/vllm-ascend/issues/20323)

##### 稳定性与错误修复

- 修复了 DeepSeek-V4.1-Flash 的 MLA 元数据准备与量化投影权重加载问题，提升了与异步注意力执行以及 MXFP8/INT8 配置的兼容性。 [#20518](https://github.com/vllm-project/vllm-ascend/issues/20518) [#20689](https://github.com/vllm-project/vllm-ascend/issues/20689)

#### v0.30.0 · 2026.10.29（中文）

这是 vLLM Ascend v0.30.0 的稳定版本，基于 v0.29 发布线构建，并通过 main2main 流水线与上游 vLLM v0.30.0 对齐。在 v0.30.0rc1 的基础上，本版本集成了 FlashMLA decode 与 DCP 和 DSpark 的配合，扩展了 KV Pool 分层池化和 PCP 投机解码，针对新的量化格式增强了 EPLB 的健壮性，并修复了 RC 周期内报告的 attention、MoE、KV transfer 和 Model Runner V2 执行方面的稳定性问题。本版本仍聚焦于旗舰模型： DeepSeek V4.1 、 GLM-5.3 、 GLM-5.3-Flash 、 Qwen3.8-27B 、 DeepSeek V4-Flash/Pro 、 Kimi K3 。超出 v0.30.0 声明范围的模型或硬件组合不属于本版本的发布承诺。请参阅 官方文档 开始使用。

##### 亮点

- DeepSeek V4.1 ：在 Model Runner V2 上新增 DeepSeek V4.1 支持，启用 torch.compile，并通过原地旋转位置编码、复用过滤后的 RoPE 查找以及移除冗余的 DSV4.1 indexer/SP 拷贝来加速启动；为 DSA 稀疏模型（DeepSeek V4 Flash；仅 A2/A3）新增 TurboQuant 4-bit 潜在 KV cache，包括 V1 runner 中的打包 KV cache；修复 ModelSlim 量化的 DSV4 权重布局，并为 V4.1 新增 AscendStore 准备，同时使用 DSL 打包注意力算子（QLI/QSLI/MQSMLA）。 [#17927](https://github.com/vllm-project/vllm-ascend/issues/17927) [#16899](https://github.com/vllm-project/vllm-ascend/issues/16899) [#17726](https://github.com/vllm-project/vllm-ascend/issues/17726) [#17676](https://github.com/vllm-project/vllm-ascend/issues/17676) [#18026](https://github.com/vllm-project/vllm-ascend/issues/18026) [#18081](https://github.com/vllm-project/vllm-ascend/issues/18081) [#16548](https://github.com/vllm-project/vllm-ascend/issues/16548) [#16978](https://github.com/vllm-project/vllm-ascend/issues/16978) [#17067](https://github.com/vllm-project/vllm-ascend/issues/17067) [#17165](https://github.com/vllm-project/vllm-ascend/issues/17165) [#17483](https://github.com/vllm-project/vllm-ascend/issues/17483) [#16973](https://github.com/vllm-project/vllm-ascend/issues/16973) †

##### 文档

- 更新模型部署指南：GLM-5.3 与 GLM-5.3-Flash 部署/评估及 A2 PD 配置、DeepSeek-V4.1-Flash A2 PD 与 KV Cache Pool、DeepSeek V4 TurboQuant 服务选项与 KV cache 选项、MiniMax-M3 部署、调优及 1M PD 部署、Kimi-K3 指南迁移、Gemma4 量化部署，以及 SigLIP2 教程路径。 [#18275](https://github.com/vllm-project/vllm-ascend/issues/18275) [#18358](https://github.com/vllm-project/vllm-ascend/issues/18358) [#18829](https://github.com/vllm-project/vllm-ascend/issues/18829) [#18880](https://github.com/vllm-project/vllm-ascend/issues/18880) [#18588](https://github.com/vllm-project/vllm-ascend/issues/18588) [#18530](https://github.com/vllm-project/vllm-ascend/issues/18530) [#18430](https://github.com/vllm-project/vllm-ascend/issues/18430) [#18661](https://github.com/vllm-project/vllm-ascend/issues/18661) [#18574](https://github.com/vllm-project/vllm-ascend/issues/18574) [#18581](https://github.com/vllm-project/vllm-ascend/issues/18581) [#18453](https://github.com/vllm-project/vllm-ascend/issues/18453) [#19121](https://github.com/vllm-project/vllm-ascend/issues/19121) [#18463](https://github.com/vllm-project/vllm-ascend/issues/18463) [#18835](https://github.com/vllm-project/vllm-ascend/issues/18835) [#18690](https://github.com/vllm-project/vllm-ascend/issues/18690) [#18480](https://github.com/vllm-project/vllm-ascend/issues/18480)
- 记录平台特性：PCP 执行与 DCP 集成、KVPP 支持的组合、细粒度 TP 指南、MooncakeConnectorV2 特性与部署、Mooncake 超时调优、Ascend 950PR&950DT系列产品 PD 配置、Qwen3.5 批处理不变性、TurboQuant 上下文并行限制、硬件与冗余专家约束、稀疏 KV offload，以及 DeepSeek V4.1 Memcache 池化。 [#18856](https://github.com/vllm-project/vllm-ascend/issues/18856) [#18737](https://github.com/vllm-project/vllm-ascend/issues/18737) [#18702](https://github.com/vllm-project/vllm-ascend/issues/18702) [#18778](https://github.com/vllm-project/vllm-ascend/issues/18778) [#18409](https://github.com/vllm-project/vllm-ascend/issues/18409) [#18562](https://github.com/vllm-project/vllm-ascend/issues/18562) [#18455](https://github.com/vllm-project/vllm-ascend/issues/18455) [#18177](https://github.com/vllm-project/vllm-ascend/issues/18177) [#18570](https://github.com/vllm-project/vllm-ascend/issues/18570) [#18937](https://github.com/vllm-project/vllm-ascend/issues/18937) [#18888](https://github.com/vllm-project/vllm-ascend/issues/18888) [#19014](https://github.com/vllm-project/vllm-ascend/issues/19014) [#18342](https://github.com/vllm-project/vllm-ascend/issues/18342)

##### 稳定性与错误修复

- 修复 PCP 与并行执行：在空 rank 上清除 DeepSeek V4.1 查询元数据，在缓存地址计算之前钳制无效 slot，在 PCP 中支持 DeepSeek V4.1 的多模态输入，修复带 PCP 的 CPP profiling 虚拟 prefill 路由，并修复带不规则 DP 解码的 GLM-5.3-Flash OProj TP。 [#18877](https://github.com/vllm-project/vllm-ascend/issues/18877) [#18398](https://github.com/vllm-project/vllm-ascend/issues/18398) [#18282](https://github.com/vllm-project/vllm-ascend/issues/18282) [#18669](https://github.com/vllm-project/vllm-ascend/issues/18669) [#18889](https://github.com/vllm-project/vllm-ascend/issues/18889)

#### v0.30.0rc1 · 2026.10.11（中文）

这是 vLLM Ascend v0.30.0rc1，一个以模型为核心的版本，基于 v0.29 发布线构建，并通过 main2main 流水线与上游 vLLM v0.30.0 对齐。本版本聚焦四个旗舰模型： DeepSeek V4.1 、 GLM-5.3 、 GLM-5.3-Flash 和 Qwen3.8-27B ，并加固了它们所依赖的共享执行栈（Model Runner V2、PCP/DCP 并行、KV Cache Pool 以及投机解码）。下文声明范围之外的模型或硬件组合不属于本版本的发布声明范围。请参阅 官方文档 开始使用。

##### 亮点

- DeepSeek V4.1 ：在 Model Runner V2 上新增 DeepSeek V4.1 支持，启用 torch.compile，并通过原地旋转嵌入、复用过滤后的 RoPE 查找以及移除冗余的 DSV4.1 indexer/SP 拷贝来加快启动速度；修复 ModelSlim 量化的 DSV4 权重布局，为 V4.1 添加 AscendStore 准备，并使用 DSL 打包注意力算子（QLI/QSLI/MQSMLA）。 [#17927](https://github.com/vllm-project/vllm-ascend/issues/17927) [#16899](https://github.com/vllm-project/vllm-ascend/issues/16899) [#18081](https://github.com/vllm-project/vllm-ascend/issues/18081) [#16548](https://github.com/vllm-project/vllm-ascend/issues/16548) [#16978](https://github.com/vllm-project/vllm-ascend/issues/16978) [#17067](https://github.com/vllm-project/vllm-ascend/issues/17067) [#17165](https://github.com/vllm-project/vllm-ascend/issues/17165) [#17483](https://github.com/vllm-project/vllm-ascend/issues/17483) [#16973](https://github.com/vllm-project/vllm-ascend/issues/16973)

##### 功能特性

- 在 Model Runner V2 上新增对 DeepSeek V4.1 的支持。 [#16899](https://github.com/vllm-project/vllm-ascend/issues/16899)
- 新增 DeepSeek V4.1 PCP 支持。 [#17992](https://github.com/vllm-project/vllm-ascend/issues/17992)

##### 性能

- 为 DeepSeek V4.1 启用 torch.compile。 [#18081](https://github.com/vllm-project/vllm-ascend/issues/18081)

##### 文档

- 新增 DeepSeek V4.1 Flash A3 PD 部署指南，并记录了 DSV4-Flash/Pro 和 GLM-5.2 的 W4A4C8 量化方案。 [#17099](https://github.com/vllm-project/vllm-ascend/issues/17099) [#17226](https://github.com/vllm-project/vllm-ascend/issues/17226)

### DeepSeek V4

#### v0.35.0rc1 · 2026.12.22（中文）

##### 稳定性与错误修复

- 修复了 DeepSeek V4 LoRA 适配器在压缩器 wkv / wgate 和分组 woa 投影中被静默忽略的问题，以及 --max-lora-rank 为 128 或更高时 LoRA 预填充图捕获失败的问题。 [#22505](https://github.com/vllm-project/vllm-ascend/issues/22505)

#### v0.30.0.post2 · 2026.12.08（中文）

##### 文档

- 新增故障排除和参考内容：主机固定内存 207001 / EL0018 FAQ 和 DeepSeek-V4.1-Flash 警告、FAQ 26 渲染修复、DeepSeek-V4 模型的 ModelScope 下载链接、评估指南索引、部署配置详情和硬件信息。 [#23028](https://github.com/vllm-project/vllm-ascend/issues/23028) [#23141](https://github.com/vllm-project/vllm-ascend/issues/23141) [#21950](https://github.com/vllm-project/vllm-ascend/issues/21950) [#21074](https://github.com/vllm-project/vllm-ascend/issues/21074) [#20316](https://github.com/vllm-project/vllm-ascend/issues/20316) [#21086](https://github.com/vllm-project/vllm-ascend/issues/21086)

##### 稳定性与错误修复

- 将 DeepSeek-V4 Attention Sink 更新通过参数权重加载器进行路由，因此实时和逐层权重重载会应用新的 Sink 值，而不会写入元参数。 [#18642](https://github.com/vllm-project/vllm-ascend/issues/18642)

#### v0.30.0 · 2026.10.29（中文）

##### 亮点

- DeepSeek V4.1 ：在 Model Runner V2 上新增 DeepSeek V4.1 支持，启用 torch.compile，并通过原地旋转位置编码、复用过滤后的 RoPE 查找以及移除冗余的 DSV4.1 indexer/SP 拷贝来加速启动；为 DSA 稀疏模型（DeepSeek V4 Flash；仅 A2/A3）新增 TurboQuant 4-bit 潜在 KV cache，包括 V1 runner 中的打包 KV cache；修复 ModelSlim 量化的 DSV4 权重布局，并为 V4.1 新增 AscendStore 准备，同时使用 DSL 打包注意力算子（QLI/QSLI/MQSMLA）。 [#17927](https://github.com/vllm-project/vllm-ascend/issues/17927) [#16899](https://github.com/vllm-project/vllm-ascend/issues/16899) [#17726](https://github.com/vllm-project/vllm-ascend/issues/17726) [#17676](https://github.com/vllm-project/vllm-ascend/issues/17676) [#18026](https://github.com/vllm-project/vllm-ascend/issues/18026) [#18081](https://github.com/vllm-project/vllm-ascend/issues/18081) [#16548](https://github.com/vllm-project/vllm-ascend/issues/16548) [#16978](https://github.com/vllm-project/vllm-ascend/issues/16978) [#17067](https://github.com/vllm-project/vllm-ascend/issues/17067) [#17165](https://github.com/vllm-project/vllm-ascend/issues/17165) [#17483](https://github.com/vllm-project/vllm-ascend/issues/17483) [#16973](https://github.com/vllm-project/vllm-ascend/issues/16973) †
- GLM-5.2 / DeepSeek V4 Flash 0731 / DeepSeek V4 Pro 0813 精度与性能 ：解决 GLM-5.2 DSpark 接受率回退问题以及 DeepSeek V4 Flash-0731 / Pro-0813 精度问题（推理强度对齐、routed SwiGLU 限制和前端行为），并跨层复用 DSV4 compressor 元数据以提升性能。 [#12262](https://github.com/vllm-project/vllm-ascend/issues/12262) [#13531](https://github.com/vllm-project/vllm-ascend/issues/13531) [#13993](https://github.com/vllm-project/vllm-ascend/issues/13993) [#14074](https://github.com/vllm-project/vllm-ascend/issues/14074) [#14397](https://github.com/vllm-project/vllm-ascend/issues/14397) [#14624](https://github.com/vllm-project/vllm-ascend/issues/14624) [#14994](https://github.com/vllm-project/vllm-ascend/issues/14994) †
- MoE ：回合移植 Kimi K3 MegaMoE 路由维度，为 DeepSeek-V4 FP8 KV 路径集成 mixedquantsparseflashmla 算子，融合共享 W8A8 MXFP 激活量化，并使用带 FP32 累加的 BF16 router GEMM。 [#18976](https://github.com/vllm-project/vllm-ascend/issues/18976) [#18808](https://github.com/vllm-project/vllm-ascend/issues/18808) [#18678](https://github.com/vllm-project/vllm-ascend/issues/18678) [#18820](https://github.com/vllm-project/vllm-ascend/issues/18820)

##### 功能特性

- 为 token-fused FlashMLA 启用 no-RoPE MLAPO，并为 DeepSeek-V4 FP8 KV 路径集成 mixedquantsparseflashmla 算子。 [#19155](https://github.com/vllm-project/vllm-ascend/issues/19155) [#18808](https://github.com/vllm-project/vllm-ascend/issues/18808)

##### 硬件与算子支持

- 在 V2 worker 中支持 C8 MXFP8 KV cache，并为 DeepSeek-V4 FP8 KV 路径支持 mixedquantsparseflashmla 算子。 [#18707](https://github.com/vllm-project/vllm-ascend/issues/18707) [#18808](https://github.com/vllm-project/vllm-ascend/issues/18808)

##### 文档

- 更新模型部署指南：GLM-5.3 与 GLM-5.3-Flash 部署/评估及 A2 PD 配置、DeepSeek-V4.1-Flash A2 PD 与 KV Cache Pool、DeepSeek V4 TurboQuant 服务选项与 KV cache 选项、MiniMax-M3 部署、调优及 1M PD 部署、Kimi-K3 指南迁移、Gemma4 量化部署，以及 SigLIP2 教程路径。 [#18275](https://github.com/vllm-project/vllm-ascend/issues/18275) [#18358](https://github.com/vllm-project/vllm-ascend/issues/18358) [#18829](https://github.com/vllm-project/vllm-ascend/issues/18829) [#18880](https://github.com/vllm-project/vllm-ascend/issues/18880) [#18588](https://github.com/vllm-project/vllm-ascend/issues/18588) [#18530](https://github.com/vllm-project/vllm-ascend/issues/18530) [#18430](https://github.com/vllm-project/vllm-ascend/issues/18430) [#18661](https://github.com/vllm-project/vllm-ascend/issues/18661) [#18574](https://github.com/vllm-project/vllm-ascend/issues/18574) [#18581](https://github.com/vllm-project/vllm-ascend/issues/18581) [#18453](https://github.com/vllm-project/vllm-ascend/issues/18453) [#19121](https://github.com/vllm-project/vllm-ascend/issues/19121) [#18463](https://github.com/vllm-project/vllm-ascend/issues/18463) [#18835](https://github.com/vllm-project/vllm-ascend/issues/18835) [#18690](https://github.com/vllm-project/vllm-ascend/issues/18690) [#18480](https://github.com/vllm-project/vllm-ascend/issues/18480)

##### 稳定性与错误修复

- 修复 MoE 与量化：修复 DeepSeek V4 W4A8 MXFP 的 CANN MegaMoE 权重准备，保留量化共享专家输出门，恢复非 EPLB W8A8 MXFP8 NZ 张量，移除 W8A8 MXFP8 本地专家数量断言，并保留 MiniMax-M3 预量化共享 Down 输入。 [#19199](https://github.com/vllm-project/vllm-ascend/issues/19199) [#18895](https://github.com/vllm-project/vllm-ascend/issues/18895) [#18788](https://github.com/vllm-project/vllm-ascend/issues/18788) [#18718](https://github.com/vllm-project/vllm-ascend/issues/18718) [#18397](https://github.com/vllm-project/vllm-ascend/issues/18397)
- 加固基础设施：修复带失败诊断的共享内存广播缓冲区竞争，修复自定义 AICPU 聚合，串行化 csrc 发布目录创建，修复 310P Qwen3.5-2B-w8a8 性能问题，并验证 DeepSeek V4 张量并行限制。 [#18134](https://github.com/vllm-project/vllm-ascend/issues/18134) [#18393](https://github.com/vllm-project/vllm-ascend/issues/18393) [#18924](https://github.com/vllm-project/vllm-ascend/issues/18924) [#18400](https://github.com/vllm-project/vllm-ascend/issues/18400) [#19203](https://github.com/vllm-project/vllm-ascend/issues/19203)

#### v0.30.0rc1 · 2026.10.11（中文）

##### 亮点

- DeepSeek V4.1 ：在 Model Runner V2 上新增 DeepSeek V4.1 支持，启用 torch.compile，并通过原地旋转嵌入、复用过滤后的 RoPE 查找以及移除冗余的 DSV4.1 indexer/SP 拷贝来加快启动速度；修复 ModelSlim 量化的 DSV4 权重布局，为 V4.1 添加 AscendStore 准备，并使用 DSL 打包注意力算子（QLI/QSLI/MQSMLA）。 [#17927](https://github.com/vllm-project/vllm-ascend/issues/17927) [#16899](https://github.com/vllm-project/vllm-ascend/issues/16899) [#18081](https://github.com/vllm-project/vllm-ascend/issues/18081) [#16548](https://github.com/vllm-project/vllm-ascend/issues/16548) [#16978](https://github.com/vllm-project/vllm-ascend/issues/16978) [#17067](https://github.com/vllm-project/vllm-ascend/issues/17067) [#17165](https://github.com/vllm-project/vllm-ascend/issues/17165) [#17483](https://github.com/vllm-project/vllm-ascend/issues/17483) [#16973](https://github.com/vllm-project/vllm-ascend/issues/16973)

##### 性能

- 优化 DeepSeek-V4 VL 的 embedinputids，消除每步拷贝。 [#16671](https://github.com/vllm-project/vllm-ascend/issues/16671)
- 通过共享变换张量、缓存 KV 计划以及融合 scale 校正与 cache 打包，优化 DeepSeek V4 TurboQuant 框架路径。 [#18037](https://github.com/vllm-project/vllm-ascend/issues/18037)
- 优化 DeepSeek V4 TurboQuant 框架路径。 [#18127](https://github.com/vllm-project/vllm-ascend/issues/18127)

##### 文档

- 新增 DeepSeek V4.1 Flash A3 PD 部署指南，并记录了 DSV4-Flash/Pro 和 GLM-5.2 的 W4A4C8 量化方案。 [#17099](https://github.com/vllm-project/vllm-ascend/issues/17099) [#17226](https://github.com/vllm-project/vllm-ascend/issues/17226)

##### 稳定性与错误修复

- 为 DeepSeek V4 恢复平台默认的 indexer KV dtype，并在每个 PP 阶段的第一个 C4 初始化 V4 IndexCache。 [#17635](https://github.com/vllm-project/vllm-ascend/issues/17635) [#17921](https://github.com/vllm-project/vllm-ascend/issues/17921)
- 通过权重加载器应用 DeepSeek-V4 attention sinks。 [#16958](https://github.com/vllm-project/vllm-ascend/issues/16958)

##### 已知问题

- 关于 DSV4.1 + DSA-CP（ [#17729](https://github.com/vllm-project/vllm-ascend/issues/17729) ）和 GLM-5.3 P/D（ [#17541](https://github.com/vllm-project/vllm-ascend/issues/17541) ）尚未解决的精度问题调查，请参阅 issue tracker。

#### v0.26.0rc1 · 2026.09.03（中文）

##### 亮点

- GLM-5.2 / DeepSeek V4 Flash 0731 / DeepSeek V4 Pro 0813精度和性能 ：解决了GLM-5.2 DSpark接受率回退和DeepSeek V4 Flash-0731 / Pro-0813精度问题（推理努力对齐、路由SwiGLU限制和前端行为），并跨层重用DSV4压缩器元数据以提升性能。 [#12262](https://github.com/vllm-project/vllm-ascend/issues/12262) [#13531](https://github.com/vllm-project/vllm-ascend/issues/13531) [#13993](https://github.com/vllm-project/vllm-ascend/issues/13993) [#14074](https://github.com/vllm-project/vllm-ascend/issues/14074) [#14397](https://github.com/vllm-project/vllm-ascend/issues/14397) [#14624](https://github.com/vllm-project/vllm-ascend/issues/14624) [#14994](https://github.com/vllm-project/vllm-ascend/issues/14994)
- DeepSeek V4 DSpark ：重构了DSv4 DSpark投机解码，支持对齐的SP处理和Qwen3 DSpark的QuaRot权重支持。 [#11431](https://github.com/vllm-project/vllm-ascend/issues/11431) [#12662](https://github.com/vllm-project/vllm-ascend/issues/12662)

##### 性能

- 将DeepSeek V4 DSpark主投影分片到TP ranks上，以获得更好的并行性。 [#15144](https://github.com/vllm-project/vllm-ascend/issues/15144)
- 跨层重用DeepSeek V4压缩器元数据，以避免冗余计算。 [#14994](https://github.com/vllm-project/vllm-ascend/issues/14994)

##### 文档

- 更新了DeepSeek-V4、GLM-5.2、Kimi-K2.x和Gemma4模型部署指南。 [#11525](https://github.com/vllm-project/vllm-ascend/issues/11525) [#11534](https://github.com/vllm-project/vllm-ascend/issues/11534) [#11055](https://github.com/vllm-project/vllm-ascend/issues/11055)

##### 稳定性与错误修复

- 修复了DeepSeek V4 MXFP路由精度和W4A16MXFP通信精度问题。 [#11663](https://github.com/vllm-project/vllm-ascend/issues/11663) [#12585](https://github.com/vllm-project/vllm-ascend/issues/12585)
- 根据检查点配置选择DeepSeek V4的effort映射。 [#14952](https://github.com/vllm-project/vllm-ascend/issues/14952)

##### 已知问题

- DeepSeek-V4 的 sleep 模式在配合 sleepmodeextracleanup 使用时，可能在唤醒后无法恢复。sleep 模式主要面向训练场景。 [#15648](https://github.com/vllm-project/vllm-ascend/issues/15648)

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 昇腾950 与 DeepSeek V4 ：新增昇腾950 上 DeepSeek V4 的端到端支持，包括 DSA 注意力、MTP、分段图执行、分布式推理、稀疏注意力、CPU 绑核以及 MXFP 量化与通信路径。 [#9757](https://github.com/vllm-project/vllm-ascend/issues/9757) [#9935](https://github.com/vllm-project/vllm-ascend/issues/9935) [#10236](https://github.com/vllm-project/vllm-ascend/issues/10236) [#11014](https://github.com/vllm-project/vllm-ascend/issues/11014)

##### 性能

- 为DeepSeek V4 DSA压缩器、索引器选择、CV并行和纯预填充路径添加了多流计算-通信重叠。启用FlashComm1和适用的DSA-CP/重叠配置；优化的子路径将自动选择。 [#9433](https://github.com/vllm-project/vllm-ascend/issues/9433) [#9441](https://github.com/vllm-project/vllm-ascend/issues/9441) [#9450](https://github.com/vllm-project/vllm-ascend/issues/9450) [#9504](https://github.com/vllm-project/vllm-ascend/issues/9504) [#9530](https://github.com/vllm-project/vllm-ascend/issues/9530) [#10518](https://github.com/vllm-project/vllm-ascend/issues/10518)
- 通过IndexCache在解码步骤间重用DeepSeek V4 DSA的 topkindices 。自动应用于符合条件的DSA解码工作负载。 [#9390](https://github.com/vllm-project/vllm-ascend/issues/9390)
- 在启用MTP时提高了DeepSeek V4前缀缓存命中率。vLLM V1中默认启用前缀缓存；除非之前已禁用，否则无需标志。 [#11107](https://github.com/vllm-project/vllm-ascend/issues/11107)

##### 稳定性与错误修复

- 修复了 DeepSeek V4 MXFP 路由精度、W4A16MXFP 通信精度以及 eager draft 编译配置隔离问题。 [#11663](https://github.com/vllm-project/vllm-ascend/issues/11663) [#11718](https://github.com/vllm-project/vllm-ascend/issues/11718) [#12587](https://github.com/vllm-project/vllm-ascend/issues/12587) † [#12722](https://github.com/vllm-project/vllm-ascend/issues/12722) †

##### 已知问题

- 在高并发场景下，当变化的输入形状触发 Triton kernel 重新编译时，A2 或 A3 上的 DeepSeek V4 可能出现 1-2 秒的 TPOT 尖峰。 [#14324](https://github.com/vllm-project/vllm-ascend/issues/14324)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 功能特性

- 增加了 DeepSeek V4 MTP 图支持。 [#11062](https://github.com/vllm-project/vllm-ascend/issues/11062)
- 新增昇腾950上 DeepSeek-V4 的端到端支持，包括分段图模式、DSA 注意力后端、KV 缓存管理、分布式推理（含 PP 修复）以及 MTP。 [#9757](https://github.com/vllm-project/vllm-ascend/issues/9757) [#9473](https://github.com/vllm-project/vllm-ascend/issues/9473) [#9935](https://github.com/vllm-project/vllm-ascend/issues/9935)
- 新增 DeepSeek-V4 压缩器 block size [32,64,128] 支持，以提升自动前缀缓存命中率。 [#10354](https://github.com/vllm-project/vllm-ascend/issues/10354)

##### 实验性功能或优化

- 改进了 DeepSeek V4 前缀缓存命中率。 [#11107](https://github.com/vllm-project/vllm-ascend/issues/11107)

##### 稳定性与错误修复

- 修复了DeepSeek-R1-0528 W8A8共享专家无钳位精度路径，同时未回归钳位的DeepSeek V4路径。 [#11775](https://github.com/vllm-project/vllm-ascend/issues/11775)
- 修复了多个DeepSeek V4 PP问题。 [#9473](https://github.com/vllm-project/vllm-ascend/issues/9473)
- 修复了DeepSeek-V4压缩注意力组前缀缓存命中问题。 [#9903](https://github.com/vllm-project/vllm-ascend/issues/9903)
- 修复了DSv4分段图场景。 [#10003](https://github.com/vllm-project/vllm-ascend/issues/10003)
- 修复了前缀缓存中DeepSeek-V4压缩前缀查找的问题。 [#10297](https://github.com/vllm-project/vllm-ascend/issues/10297)
- 将DeepSeek V4缓存钩子移入模型，移除了遗留的补丁环境变量。 [#10327](https://github.com/vllm-project/vllm-ascend/issues/10327) [#10333](https://github.com/vllm-project/vllm-ascend/issues/10333)

##### 亮点

- DeepSeek V4 / 混合 KV 缓存的 Mooncake 连接器 ：Mooncake 连接器现在支持 DeepSeek V4 和混合 KV 缓存分离式预填充场景，具备正确的块步长处理、压缩 KV 传输计算以及混合 Mamba Token 对齐功能。 [#10342](https://github.com/vllm-project/vllm-ascend/issues/10342)
- 面向Ascend 950的DeepSeek-V4 ：在Ascend 950上提供对DeepSeek-V4的完整端到端支持，包括分段图模式、DSA注意力、KV缓存管理和MTP。 [#9757](https://github.com/vllm-project/vllm-ascend/issues/9757) [#9935](https://github.com/vllm-project/vllm-ascend/issues/9935)

##### 性能

- 启用了多流 DSV4 DSA 重叠，并移除了冗余的 DSA v1 代码路径。 [#10518](https://github.com/vllm-project/vllm-ascend/issues/10518)

##### 硬件与算子支持

- 新增对 AscendStore 分组键的 Rehash 支持，以支持 DeepSeek V4 和压缩布局。 [#9789](https://github.com/vllm-project/vllm-ascend/issues/9789)

##### 已知问题

- DeepSeek-V4 KV Pool ：为 DeepSeek-V4 启用 KV Pool 时，必须添加 --no-disable-hybrid-kv-cache-manager 标志，否则服务将在启动时 OOM。此外，DSv4 的 KV Pool 会存储所有压缩比族的所有状态——存储 1M token 的序列大约需要 300GB，这与上游 vLLM 的行为相同。 [#9975](https://github.com/vllm-project/vllm-ascend/issues/9975)

#### v0.22.1rc1 · 2026.06.30（中文）

##### 亮点

- 用于 DeepSeek V4 / 混合 KV Cache 的 Mooncake 连接器 ：Mooncake 连接器现在支持 DeepSeek V4 和混合 KV cache 分离预填充场景，具有正确的块步长处理、压缩 KV 传输计算和混合 Mamba token 对齐。 [#10342](https://github.com/vllm-project/vllm-ascend/issues/10342)

##### 性能

- 启用了多流 DSV4 DSA 重叠，并移除了冗余的 DSA v1 代码路径。 [#10518](https://github.com/vllm-project/vllm-ascend/issues/10518)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 亮点

- Ascend 950 上的 DeepSeek-V4 ：在 Ascend 950 上对 DeepSeek-V4 提供完整的端到端支持，包括分段图模式、DSA 注意力机制、KV 缓存管理和 MTP。 [#9757](https://github.com/vllm-project/vllm-ascend/issues/9757) [#9935](https://github.com/vllm-project/vllm-ascend/issues/9935)

##### 功能特性

- 增加了对 Ascend 950 上 DeepSeek-V4 的端到端支持，包括分段图模式、DSA 注意力后端、KV 缓存管理、分布式推理（含 PP 修复）和 MTP。 [#9757](https://github.com/vllm-project/vllm-ascend/issues/9757) [#9473](https://github.com/vllm-project/vllm-ascend/issues/9473) [#9935](https://github.com/vllm-project/vllm-ascend/issues/9935)
- 新增DeepSeek-V4压缩器块大小[32,64,128]支持，以提升自动前缀缓存命中率。 [#10354](https://github.com/vllm-project/vllm-ascend/issues/10354)

##### 硬件和算子支持

- 新增AscendStore分组键的Rehash功能以支持DeepSeek V4及压缩布局。 [#9789](https://github.com/vllm-project/vllm-ascend/issues/9789)

##### 稳定性与错误修复

- 修复多个DeepSeek V4 PP问题。 [#9473](https://github.com/vllm-project/vllm-ascend/issues/9473)
- 修复了DeepSeek-V4压缩注意力组前缀缓存命中问题。 [#9903](https://github.com/vllm-project/vllm-ascend/issues/9903)
- 修复了DSv4分段图场景。 [#10003](https://github.com/vllm-project/vllm-ascend/issues/10003)
- 修复了DeepSeek-V4在前缀缓存中的压缩前缀查找问题。 [#10297](https://github.com/vllm-project/vllm-ascend/issues/10297)
- 将DeepSeek V4缓存钩子移入模型，移除了旧版补丁环境变量。 [#10327](https://github.com/vllm-project/vllm-ascend/issues/10327) [#10333](https://github.com/vllm-project/vllm-ascend/issues/10333)

##### 已知问题

- DeepSeek-V4 KV池 ：为DeepSeek-V4启用KV池时，必须添加 --no-disable-hybrid-kv-cache-manager 标志，否则服务启动时会因内存不足（OOM）而失败。此外，DSv4的KV池会存储所有压缩比族的所有状态——存储100万个token的序列大约需要300GB，这与上游vLLM的行为一致。 [#9975](https://github.com/vllm-project/vllm-ascend/issues/9975)

#### v0.20.2rc1 · 2026.06.03（中文）

##### 亮点

- DeepSeek V4 支持 ：添加了对 DeepSeek V4 的端到端支持，包括模型架构、DSA 注意力后端、KV 缓存管理、分布式推理、工具调用解析器、MTP 支持、KV Pool 适配以及自定义算子启用。 [#9270](https://github.com/vllm-project/vllm-ascend/issues/9270) [#9385](https://github.com/vllm-project/vllm-ascend/issues/9385) [#9228](https://github.com/vllm-project/vllm-ascend/issues/9228)

##### 功能特性

- 新增DeepSeek V4的KV池适配，并为DeepSeek V4推测解码分离了MTP层KV缓存分片。 [#9385](https://github.com/vllm-project/vllm-ascend/issues/9385) [#9367](https://github.com/vllm-project/vllm-ascend/issues/9367)

##### 硬件与算子支持

- 新增DeepSeek V4新模型路径所需的自定义算子，为Ascend 910B注册了算子，并将DeepSeek V4的 hcpre 路径切换为融合算子。 [#9228](https://github.com/vllm-project/vllm-ascend/issues/9228) [#9339](https://github.com/vllm-project/vllm-ascend/issues/9339) [#9396](https://github.com/vllm-project/vllm-ascend/issues/9396)

##### 性能

- 新增DeepSeek V4 DSA多流重叠优化，涵盖压缩器、索引器选择、CV并行以及纯预填充计算通信重叠路径。 [#9450](https://github.com/vllm-project/vllm-ascend/issues/9450) [#9441](https://github.com/vllm-project/vllm-ascend/issues/9441) [#9433](https://github.com/vllm-project/vllm-ascend/issues/9433) [#9504](https://github.com/vllm-project/vllm-ascend/issues/9504)
- 通过IndexCache在解码步骤间复用DSA topkindices ，减少DeepSeek V4重复索引计算。 [#9390](https://github.com/vllm-project/vllm-ascend/issues/9390)

##### 稳定性与错误修复

- 修复了DeepSeek V4 MTP、串行推理、FlashComm、A2张量输出全规约以及P/D分离式KV缓存的边界情况。 [#9456](https://github.com/vllm-project/vllm-ascend/issues/9456) [#9487](https://github.com/vllm-project/vllm-ascend/issues/9487) [#9488](https://github.com/vllm-project/vllm-ascend/issues/9488) [#9389](https://github.com/vllm-project/vllm-ascend/issues/9389) [#9500](https://github.com/vllm-project/vllm-ascend/issues/9500)
- 修复了DeepSeek V4 hcpre 的行为，并新增了4卡端到端回归测试。 [#9452](https://github.com/vllm-project/vllm-ascend/issues/9452)

##### 已知问题

- DeepSeek V4 的 KV Pool 功能目前面临多个已知问题，影响易用性和性能，包括特殊的启动参数要求、特殊的 key 存储行为等。详情请参阅 issue [#9975](https://github.com/vllm-project/vllm-ascend/issues/9975) 。

### DeepSeek V3.2

#### v0.26.0rc1 · 2026.09.03（中文）

##### 已知问题

- DeepSeek-V3.2-W8A8 在 A3 单机混合部署中可能出现部分性能回退。 [#15651](https://github.com/vllm-project/vllm-ascend/issues/15651)

#### v0.23.0 · 2026.08.16（中文）

##### 已知问题

- 对于使用稀疏 Flash Attention（SFA）的模型（包括 DeepSeek-V3.2、GLM-5.1 和 GLM-5.2）的 P/D 分离部署，必须在 prefiller 和 decoder 节点上同时启用 DCP，或同时禁用。DCP 配置不对称可能导致精度问题。 [#14322](https://github.com/vllm-project/vllm-ascend/issues/14322) †

#### v0.23.0rc1 · 2026.07.20（中文）

##### 文档

- 为 DeepSeek V3.2 和 GLM5 添加了 DSA-CP 配置文档。 [#9910](https://github.com/vllm-project/vllm-ascend/issues/9910)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 文档

- 新增了 DeepSeek V3.2 和 GLM5 的 DSA-CP 配置文档。 [#9910](https://github.com/vllm-project/vllm-ascend/issues/9910)

#### v0.20.2rc1 · 2026.06.03（中文）

##### 文档

- 新增了DeepSeek V3.2和GLM5的 enabledsacp 附加配置选项文档。 [#9910](https://github.com/vllm-project/vllm-ascend/issues/9910)

#### v0.18.0 · 2026.04.30（中文）

##### 性能

- DeepSeek-V3.2/GLM5性能 : 性能优化，支持W8A8C8量化，并优化KV缓存使用。@yydyzr @ZYang6263 @rjg-lyh @Nagisa125 [#7029](https://github.com/vllm-project/vllm-ascend/issues/7029) [#6610](https://github.com/vllm-project/vllm-ascend/issues/6610)

##### 文档

- 更新了 DeepSeek-V3.2 的文档配置。 [#7970](https://github.com/vllm-project/vllm-ascend/issues/7970)
- 刷新了 Kimi-K2.5、GLM-4.7、DeepSeek-V3.2、MiniMax-M2.5 的部署和模型文档以及 PD 分离指南。 [#7371](https://github.com/vllm-project/vllm-ascend/issues/7371) [#7403](https://github.com/vllm-project/vllm-ascend/issues/7403) [#7292](https://github.com/vllm-project/vllm-ascend/issues/7292) [#7296](https://github.com/vllm-project/vllm-ascend/issues/7296) [#7300](https://github.com/vllm-project/vllm-ascend/issues/7300)

##### 已知问题

- 当通过 PD 架构分别部署 GLM-5 和 DeepSeek V3.2 时，存在概率性输出为空或乱码的问题。 [#8853](https://github.com/vllm-project/vllm-ascend/issues/8853)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 其他

- 修复deepseek v3.2的DSA-CP PD角色门控（ [#8290](https://github.com/vllm-project/vllm-ascend/issues/8290) ）

#### v0.18.0rc1 · 2026.04.01（中文）

##### 文档

- 刷新了Kimi-K2.5、GLM-4.7、DeepSeek-V3.2、MiniMax-M2.5的部署和模型文档，以及PD分离指南。 [#7371](https://github.com/vllm-project/vllm-ascend/issues/7371) [#7403](https://github.com/vllm-project/vllm-ascend/issues/7403) [#7292](https://github.com/vllm-project/vllm-ascend/issues/7292) [#7296](https://github.com/vllm-project/vllm-ascend/issues/7296) [#7300](https://github.com/vllm-project/vllm-ascend/issues/7300)

#### v0.17.0rc1 · 2026.03.15（中文）

##### 功能特性

- DeepSeek-V3.2现已在PD混合场景下支持W8A8C8量化。 [#7029](https://github.com/vllm-project/vllm-ascend/issues/7029)

#### v0.16.0rc1 · 2026.03.09（中文）

##### 已知问题

- 目前，对于 DeepSeek v3.2，PCP 和 DCP 尚不能与 FlashComm1 功能一起使用，可能导致服务错误或其他未知错误。
- 在 DeepSeek V3.2 的 4 节点 A3 PD 分离部署中，在高并发场景（例如 2k/2k token 搭配 512 个并发请求）下进行基准测试时，P 节点可能挂起。

#### v0.15.0rc1 · 2026.02.27（中文）

##### 性能

- DeepSeek V3.2 KVCache 优化 ：优化了 DeepSeek V3.2 的 KV 缓存使用。 [#6610](https://github.com/vllm-project/vllm-ascend/issues/6610)

#### v0.13.0 · 2026.02.06（中文）

##### 亮点

- DeepSeek-R1 & DeepSeek-V3.2 ：[实验性]性能优化和异步调度增强。 [#3631](https://github.com/vllm-project/vllm-ascend/issues/3631) [#3900](https://github.com/vllm-project/vllm-ascend/issues/3900) [#3908](https://github.com/vllm-project/vllm-ascend/issues/3908) [#4191](https://github.com/vllm-project/vllm-ascend/issues/4191) [#4805](https://github.com/vllm-project/vllm-ascend/issues/4805)

##### 性能

- DeepSeek 性能 ：[实验性]通过消除异步调度中的 HD 同步并优化 MTP 的内存使用，提升了 DeepSeek V3.2 的性能。 [#4805](https://github.com/vllm-project/vllm-ascend/issues/4805) [#2713](https://github.com/vllm-project/vllm-ascend/issues/2713)

##### 文档

- 新增了多个模型的教程，包括 DeepSeek-V3.2-Exp、Qwen3-Next 以及各种多模态模型

#### v0.13.0rc1 · 2025.12.27（中文）

##### 亮点

- 提升了 DeepSeek V3.2 的性能，请参考 教程

##### 已知问题

- DeepSeek-V3.2 中 curl 在超短序列上存在精度问题。我们将在下一个版本中修复。 [#5370](https://github.com/vllm-project/vllm-ascend/issues/5370)

#### v0.11.0rc0 · 2025.09.30（中文）

##### 亮点

- 现在支持DeepSeek V3.2。 [#3270](https://github.com/vllm-project/vllm-ascend/issues/3270)

### DeepSeek V3.1

#### v0.26.0rc1 · 2026.09.03（中文）

##### 即将弃用

- DeepSeek-V3、DeepSeek-V3.1 和 DeepSeek-R1 模型支持将在 v0.28.0 中移除。

##### 已知问题

- DeepSeek-V3.1 在 PD 分离服务及高并发 PD 混合推理时可能挂起或失败。这些场景不在支持的 export-model 范围内。 [#14911](https://github.com/vllm-project/vllm-ascend/issues/14911)

#### v0.23.0 · 2026.08.16（中文）

##### 文档

- 更新了 Ascend 950 DeepSeek-V3.1/V3.2 和 GLM-5.2 的部署指南。 [#12937](https://github.com/vllm-project/vllm-ascend/issues/12937) † [#13043](https://github.com/vllm-project/vllm-ascend/issues/13043) †

##### 已知问题

- 据报告，DeepSeek-V3.1 大 EP 部署的性能与目标性能存在 3%-5% 的差距。 [#14327](https://github.com/vllm-project/vllm-ascend/issues/14327)
- 据报告，在高吞吐部署中，DeepSeek-V3.1 2P1D 的吞吐相比 v0.18.0 回退约 15%。 [#12349](https://github.com/vllm-project/vllm-ascend/issues/12349)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 已知问题

- DeepSeek-V3.1-Terminus在高吞吐P/D分离部署中，与报告的v0.18.0基线相比，可能显示约15%的输出吞吐回退；该回退在A3四节点2P1D设置和A2大型EP设置中报告。 [#12349](https://github.com/vllm-project/vllm-ascend/issues/12349)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 亮点

- GQA的C8 INT8 KV缓存 ：为GQA注意力模型新增C8（INT8 KV缓存）支持，包括采用PD分离的DeepSeek-V3.1（ [#7474](https://github.com/vllm-project/vllm-ascend/issues/7474) 、 [#7222](https://github.com/vllm-project/vllm-ascend/issues/7222) ）

##### 其他

- DSV3.1服务启动 ：修复DeepSeek-V3.1服务启动失败的问题 ( [#8208](https://github.com/vllm-project/vllm-ascend/issues/8208) )

#### v0.18.0rc1 · 2026.04.01（中文）

##### 亮点

- C8（INT8 KV缓存）现已在GQA注意力模型上得到支持，并在PD分离场景下的DeepSeek-V3.1上同样支持。 [#7474](https://github.com/vllm-project/vllm-ascend/issues/7474) ， [#7222](https://github.com/vllm-project/vllm-ascend/issues/7222)

##### 其他

- 修复了DeepSeek v3.1 C8在全解码和全图模式下叠加MTP时的问题。 [#7571](https://github.com/vllm-project/vllm-ascend/issues/7571)

#### v0.15.0rc1 · 2026.02.27（中文）

##### 其他

- DeepSeekV3.1 精度 ：修复了 DeepSeekV3.1 的精度问题。 [#6805](https://github.com/vllm-project/vllm-ascend/issues/6805)

### DeepSeek V3

#### v0.26.0rc1 · 2026.09.03（中文）

##### 即将弃用

- DeepSeek-V3、DeepSeek-V3.1 和 DeepSeek-R1 模型支持将在 v0.28.0 中移除。

#### v0.13.0 · 2026.02.06（中文）

##### 亮点

- 纯解码模式 ：在fulldecodeonly模式下增加了对Qwen3-Next和DeepSeekv32的支持，并修复了相关bug。 [#3949](https://github.com/vllm-project/vllm-ascend/issues/3949) [#3986](https://github.com/vllm-project/vllm-ascend/issues/3986) [#3763](https://github.com/vllm-project/vllm-ascend/issues/3763)

#### v0.11.0rc2 · 2025.11.21（中文）

##### 其他

- 修复 DeepSeek V3 系列模型的一个 allgather 算子缺陷。 [#3711](https://github.com/vllm-project/vllm-ascend/issues/3711)

#### v0.11.0rc1 · 2025.11.10（中文）

##### 核心

- Qwen3和Deepseek V3系列模型的性能得到提升。

#### v0.9.1 · 2025.09.03（中文）

##### 亮点

- DeepSeek V3/R1现已获得高质量和高性能支持。MTP也可与DeepSeek配合使用。请参考 多节点教程 和 大规模专家并行 。

#### v0.9.1rc2 · 2025.08.04（中文）

##### 图模式改进

- 修复 deepseek V3/R1 模型在 torchair 图模式下长序列预测的精度问题 [#1332](https://github.com/vllm-project/vllm-ascend/issues/1332)

#### v0.9.2rc1 · 2025.07.11（中文）

##### 其他

- 修复了 Deepseek V3/R1 模型在使用 torchair 图进行长序列预测时的精度问题。 [#1331](https://github.com/vllm-project/vllm-ascend/issues/1331)
- 新增环境变量 VLLMENABLEFUSEDEXPERTSALLGATHEREP 。它为 Deepseek V3/R1 模型启用了融合的 allgather-experts 内核。默认值为 0 。 [#1335](https://github.com/vllm-project/vllm-ascend/issues/1335)

#### v0.7.3 · 2025.05.08（中文）

##### 亮点

- 将MindIE Turbo集成到vLLM Ascend中，以提升DeepSeek V3/R1、Qwen 2系列的性能。 [#708](https://github.com/vllm-project/vllm-ascend/issues/708)

#### v0.8.5rc1 · 2025.05.06（中文）

##### 亮点

- 提升 Deepseek V3 eager 模式和 graph 模式的性能，现在你可以使用 --additional-config={'enablegraphmode': True} 来启用 graph 模式。 [#598](https://github.com/vllm-project/vllm-ascend/issues/598) [#719](https://github.com/vllm-project/vllm-ascend/issues/719)

#### v0.8.4rc2 · 2025.04.29（中文）

##### 亮点

- DeepSeek V3/R1 现已支持 DP、TP 和 MTP。请注意，它仍处于实验阶段。如果您遇到任何问题，请告知我们。 [#429](https://github.com/vllm-project/vllm-ascend/issues/429) [#585](https://github.com/vllm-project/vllm-ascend/issues/585) [#626](https://github.com/vllm-project/vllm-ascend/issues/626) [#636](https://github.com/vllm-project/vllm-ascend/issues/636) [#671](https://github.com/vllm-project/vllm-ascend/issues/671)

#### v0.7.3rc1 · 2025.03.14（中文）

##### 亮点

- DeepSeek V3/R1 现在运行良好。阅读 官方指南 开始使用！ [#242](https://github.com/vllm-project/vllm-ascend/issues/242)

##### 其他

- 支持 DeepSeek V3/R1 的 MTP（多 Token 预测） [#236](https://github.com/vllm-project/vllm-ascend/issues/236)

### DeepSeek R1

#### v0.26.0rc1 · 2026.09.03（中文）

##### 即将弃用

- DeepSeek-V3、DeepSeek-V3.1 和 DeepSeek-R1 模型支持将在 v0.28.0 中移除。

#### v0.23.0 · 2026.08.16（中文）

##### 稳定性与错误修复

- 修复了 DeepSeek-R1-0528 W8A8 共享专家无 clamp 精度路径问题，以及 MiniMax-M2/M2.5 流式工具调用格式错误或 TP8+EP 启动问题。 [#11775](https://github.com/vllm-project/vllm-ascend/issues/11775) [#11505](https://github.com/vllm-project/vllm-ascend/issues/11505)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修复了DeepSeek-R1-0528 W8A8共享专家无钳位精度路径，同时未回归钳位的DeepSeek V4路径。 [#11775](https://github.com/vllm-project/vllm-ascend/issues/11775)

#### v0.18.0rc1 · 2026.04.01（中文）

##### 已知问题

- 在高并发下运行启用了MTP和KV Pool的DeepSeek-R1 W8A8时，可能会出现 ValueError: Counters can only be incremented by non-negative amounts 错误。 [#7489](https://github.com/vllm-project/vllm-ascend/issues/7489)

#### v0.13.0 · 2026.02.06（中文）

##### 亮点

- DeepSeek-R1 & DeepSeek-V3.2 ：[实验性]性能优化和异步调度增强。 [#3631](https://github.com/vllm-project/vllm-ascend/issues/3631) [#3900](https://github.com/vllm-project/vllm-ascend/issues/3900) [#3908](https://github.com/vllm-project/vllm-ascend/issues/3908) [#4191](https://github.com/vllm-project/vllm-ascend/issues/4191) [#4805](https://github.com/vllm-project/vllm-ascend/issues/4805)

#### v0.8.5rc1 · 2025.05.06（中文）

##### 核心

- 优化 NPU 内存使用，使 DeepSeek R1 W8A8 32k 模型长度正常工作 [#728](https://github.com/vllm-project/vllm-ascend/issues/728)

### DeepSeek OCR2

#### v0.19.1rc1 · 2026.04.30（中文）

##### 文档

- DeepSeekOCR2文档 ( [#8573](https://github.com/vllm-project/vllm-ascend/issues/8573) )

### DeepSeek OCR

#### v0.18.0 · 2026.04.30（中文）

##### 亮点

- DeepseekOCR支持 ：[实验性]添加了对DeepseekOCR模型的支持，并优化了 RelPosAttention 和 CustomQwen2Decoder 。@Wangbei25 [#7737](https://github.com/vllm-project/vllm-ascend/issues/7737)

#### v0.11.0 · 2025.12.16（中文）

##### 亮点

- 现在支持更多新模型，例如 Qwen3-omni、DeepSeek OCR、PaddleOCR、OpenCUA。

#### v0.12.0rc1 · 2025.12.13（中文）

##### 亮点

- 现已支持更多新模型，例如 Qwen3-omni、DeepSeek OCR、PaddleOCR、OpenCUA。

## Qwen

### Qwen3.8

#### v0.35.0rc1 · 2026.12.22（中文）

这是 vLLM Ascend v0.35.0 的首个候选发布版本，与上游 vLLM v0.35.0 对齐。经验证的软件栈升级至 PyTorch 2.13.0 / torchnpu 2.13.0.post1+dev20261216 和 CANN 9.3.020261203200000。本次发布围绕 Ascend 950DT系列产品，以模型为核心： DeepSeek-V4.1-Flash 获得了最大规模的推理优化，新增支持模型 Hy4-Flash 和 Qwen4-35B-A3B ， Qwen3.8-Flash-Next 和 MiniMax-M3.1-Flash 则新增了 KV 缓存和稀疏注意力能力。请按照 官方文档 开始使用。

##### 亮点

- Qwen3.8-Flash-Next： 为 Qwen3.8-Flash-Next 扩展了长上下文 KV 缓存、上下文并行和流水线并行支持；有关新的缓存与并行配置，请参阅特性。QSA、GDN 前缀缓存和 W8A8 投机解码优化提升了长预填充与解码效率；有关测量结果，请参阅性能。 [#25441](https://github.com/vllm-project/vllm-ascend/issues/25441) [#24381](https://github.com/vllm-project/vllm-ascend/issues/24381) [#25593](https://github.com/vllm-project/vllm-ascend/issues/25593) [#24687](https://github.com/vllm-project/vllm-ascend/issues/24687) [#25316](https://github.com/vllm-project/vllm-ascend/issues/25316) [#22538](https://github.com/vllm-project/vllm-ascend/issues/22538) [#25406](https://github.com/vllm-project/vllm-ascend/issues/25406) [#25839](https://github.com/vllm-project/vllm-ascend/issues/25839)

##### 功能特性

- 扩展了 Qwen3.8-Flash-Next ：在 A2/A3 上支持 INT8 C8 KV cache 与分离式 P/D 传输（适用于 ModelSlim INT8 C8 检查点， --kv-cache-dtype auto ）；在昇腾 950 上支持 D256 MXFP8 KV cache（ --kv-cache-dtype mxfp8 ），用于 P/D 服务，且两个角色需配置一致的 cache 设置。无论使用 INT8 C8 还是 MXFP8，在 48 层配置上设置 --kv-cache-dtype-skip-layers 48 可将 MTP draft KV 保持为 BF16；使用 INT8 时，目标 QSA 层及其压缩 indexer 以 INT8 运行。昇腾 950 还支持 MXFP4 QSA KV cache，在 P 和 D 角色上均设置 --kv-cache-dtype mxfp4 ，适用于包含每个启用层的已校准 fav.scale 的兼容 ModelSlim 检查点。 [#25441](https://github.com/vllm-project/vllm-ascend/issues/25441) [#24381](https://github.com/vllm-project/vllm-ascend/issues/24381) [#25593](https://github.com/vllm-project/vllm-ascend/issues/25593)
- 扩展了 Qwen3.8-Flash-Next ：面向长上下文 prefill 的 PCP cache 分片，prefill worker 可通过匹配 prefill 与 decode 的上下文并行大小，将未量化的 QSA cache 分片到各 PCP rank 上。逐层 KV cache 池化现已支持大于 1 的流水线并行度；首次启用 PP 逐层池化时请从空池开始，因为 PP 命名空间会使旧版 PP 逐层部署的条目失效。 [#24687](https://github.com/vllm-project/vllm-ascend/issues/24687) [#25316](https://github.com/vllm-project/vllm-ascend/issues/25316)
- 在昇腾 Model Runner V2 上为 Qwen/Qwen3.8-27B 目标模型增加了 DSpine 投机解码，需搭配对应的 DSpineDraftModel 检查点（例如 tencent/Qwen3.8-27B-DSpine-b16 ），使用现有的 DFlash 服务路径（ --speculative-config 中的 "method": "dflash" ）。将 numspeculativetokens 设为检查点 block size 减一；支持 Tencent 和 Speculators 检查点布局以及自适应验证。精确的转移打分要求使用未量化的 LM head 以及 ND 格式的未量化 refinement projection；关于 draft 采样与并行度限制，请参见 投机解码 指南。 [#21738](https://github.com/vllm-project/vllm-ascend/issues/21738)

##### 性能

- Qwen3.8-Flash-Next： 在 A2 和 A3 上，对于 512 行或更多的批次，长预填充 HyperConnections 快 1.117 倍到 1.131 倍（平均输出吞吐量提升 1.26%）；GDN 的前缀缓存写时复制仅访问所属缓存组（在 50% PMU128 命中率下提前 25.8% 到 33.4%）；在四块 Atlas A5 NPU 上，以每步三个草稿 token 的推测解码进行 W8A8 服务，在 GSM8K 上实现了 13.7% 到 31.5% 的输出吞吐量提升。参见 Qwen3.8-Flash-Next 指南 。 [#22538](https://github.com/vllm-project/vllm-ascend/issues/22538) [#25406](https://github.com/vllm-project/vllm-ascend/issues/25406) [#25839](https://github.com/vllm-project/vllm-ascend/issues/25839)

##### 文档

- 修正了 Qwen3.8-Flash-Next 的推理字段、prefill 模式、JSON 示例与上下文长度指南，明确了 PLE host-offload 配置，并更新了 950DT 的 P/D 示例，使其使用已安装的 vLLM 版本。 [#25672](https://github.com/vllm-project/vllm-ascend/issues/25672) [#22266](https://github.com/vllm-project/vllm-ascend/issues/22266) [#24974](https://github.com/vllm-project/vllm-ascend/issues/24974) [#26516](https://github.com/vllm-project/vllm-ascend/issues/26516)

##### 已知问题

- 对于 Qwen4-35B-A3B 和 Qwen3.8-Flash-Next，解码侧 KV 缓存池化与禁用前缀缓存不兼容。 [#27316](https://github.com/vllm-project/vllm-ascend/issues/27316)

#### v0.34.0rc1 · 2026.12.03（中文）

##### 功能特性

- 为 Qwen3.8-Flash-Next 新增实验性的预填充上下文并行（PCP），以跨多个 NPU 处理长提示词。 [#21693](https://github.com/vllm-project/vllm-ascend/issues/21693)
- 扩展 KV Cache Pool，支持更细粒度的前缀复用、Mooncake 分层池化的 DCP 与 PCP+KVPP 支持，以及跨 PP 和 PCP 的 Memcache KVPP。为 Qwen3.8-Flash-Next 新增分层 Prefill KV 卸载，并通过 Memcache 和 Mooncake 为 DeepSeek-V4.1 新增分层 KV 卸载与池化。 [#21167](https://github.com/vllm-project/vllm-ascend/issues/21167) [#20949](https://github.com/vllm-project/vllm-ascend/issues/20949) [#21949](https://github.com/vllm-project/vllm-ascend/issues/21949) [#22988](https://github.com/vllm-project/vllm-ascend/issues/22988) [#22024](https://github.com/vllm-project/vllm-ascend/issues/22024) [#21254](https://github.com/vllm-project/vllm-ascend/issues/21254) [#23638](https://github.com/vllm-project/vllm-ascend/issues/23638) [#24185](https://github.com/vllm-project/vllm-ascend/issues/24185)

##### 文档

- 扩充 Qwen3.8-Flash-Next 在 A3 和 950DT 上的图像输入、长上下文服务及 KV Cache Pool 指南。新增 A2/A3/950DT 部署配方，并更新 P/D 示例、运行时要求及分层 KV 卸载指南。 [#21692](https://github.com/vllm-project/vllm-ascend/issues/21692) [#21774](https://github.com/vllm-project/vllm-ascend/issues/21774) [#21856](https://github.com/vllm-project/vllm-ascend/issues/21856) [#22454](https://github.com/vllm-project/vllm-ascend/issues/22454) [#23392](https://github.com/vllm-project/vllm-ascend/issues/23392) [#21367](https://github.com/vllm-project/vllm-ascend/issues/21367) [#20949](https://github.com/vllm-project/vllm-ascend/issues/20949)

##### 稳定性与错误修复

- 修复了 Qwen3.8-Flash-Next 在循环状态更新和 decode 图重放期间的生成错误，以及长上下文设置下的 MTP 崩溃问题。 [#22201](https://github.com/vllm-project/vllm-ascend/issues/22201) [#23192](https://github.com/vllm-project/vllm-ascend/issues/23192) [#21362](https://github.com/vllm-project/vllm-ascend/issues/21362)

#### v0.32.0rc1 · 2026.11.10（中文）

这是 vLLM Ascend v0.32.0 的首个候选发布版本（RC），与上游 vLLM v0.32.0 对齐。本版本新增对 MiniMax-M3.1-Flash 和 Qwen3.8-Flash-Next 的支持，并针对 DeepSeek-V4.1-Flash 与 GLM-5.3-Flash 增加了优化。同时还改进了上下文并行、投机解码和 KV Cache 管理。下文的硬件与部署范围总结了各模型指南中所记录的配置，并不代表已验证其他模型与硬件组合。请参考 官方文档 开始使用。

##### 亮点

- Qwen3.8-Flash-Next： 启用了流水线与序列并行，并具备正确的阶段本地 QSA/GDN/PLE 缓存管理；优化了长上下文预填充注意力并降低了 CPU 同步开销；新增 PLE 嵌入分片和 INT8 量化支持；并修复了 MTP 草稿执行和 MegaMoE 通信问题。 [#20443](https://github.com/vllm-project/vllm-ascend/issues/20443) [#20467](https://github.com/vllm-project/vllm-ascend/issues/20467) [#20444](https://github.com/vllm-project/vllm-ascend/issues/20444) [#20516](https://github.com/vllm-project/vllm-ascend/issues/20516) [#20548](https://github.com/vllm-project/vllm-ascend/issues/20548) [#20597](https://github.com/vllm-project/vllm-ascend/issues/20597) [#20502](https://github.com/vllm-project/vllm-ascend/issues/20502)
- 量化与 MoE： 新增了 ModelSlim W4A8 动态 Linear 支持，使用 INT4 权重和逐 token INT8 激活量化。通过修复 MXFP 打包存储尾部掩码，提升了量化推理正确性。将 MegaMoE 支持扩展到 950DT 上具有 2560 维隐藏状态的 Qwen3.8-Flash-Next，修正了未量化 MTP 草稿的通信路由，并统一了 A3 和 950DT 上的 MegaMoE 配置验证。 [#20507](https://github.com/vllm-project/vllm-ascend/issues/20507) [#20540](https://github.com/vllm-project/vllm-ascend/issues/20540) [#20502](https://github.com/vllm-project/vllm-ascend/issues/20502) [#20506](https://github.com/vllm-project/vllm-ascend/issues/20506)

##### 功能特性

- 扩展了 Qwen3.8-Flash-Next，支持流水线并行和序列并行、PLE 嵌入分片、INT8 量化以及可选的 CPU 卸载，以提升分布式推理和内存效率。 [#20443](https://github.com/vllm-project/vllm-ascend/issues/20443) [#20516](https://github.com/vllm-project/vllm-ascend/issues/20516) [#20548](https://github.com/vllm-project/vllm-ascend/issues/20548) [#20560](https://github.com/vllm-project/vllm-ascend/issues/20560)
- 为 Qwen3.8-Flash-Next 的预填充、解码和投机执行新增了昇腾优化的 Triton PLE 卷积路径，并优化了 QSA 索引和注意力预处理。 [#20344](https://github.com/vllm-project/vllm-ascend/issues/20344) [#20642](https://github.com/vllm-project/vllm-ascend/issues/20642) [#21104](https://github.com/vllm-project/vllm-ascend/issues/21104) [#20499](https://github.com/vllm-project/vllm-ascend/issues/20499) [#20699](https://github.com/vllm-project/vllm-ascend/issues/20699)
- 扩展了 AscendStore KV Cache Pool，支持 Qwen3.8 混合缓存池化、GLM RecoverSSM 前缀复用以及可选的 Mooncake SSD 到 DRAM 预取。 [#20261](https://github.com/vllm-project/vllm-ascend/issues/20261) [#21059](https://github.com/vllm-project/vllm-ascend/issues/21059) [#19472](https://github.com/vllm-project/vllm-ascend/issues/19472)

##### 性能

- 通过根据上下文长度自动选择合适的注意力内核、减少不必要的计算，提升 Qwen3.8-Flash-Next 的长上下文 prefill 性能。 [#20467](https://github.com/vllm-project/vllm-ascend/issues/20467)
- 在支持的 Model Runner V2 配置下，通过消除不必要的 token 数量传输和 CPU 侧更新，降低 Qwen3.8-Flash-Next 的 CPU-NPU 同步开销。 [#20444](https://github.com/vllm-project/vllm-ascend/issues/20444)

##### 弃用与配置变更

- 通过 --engram-config 为 Qwen3.8-Flash-Next PLE 嵌入表新增可选的 CPU 卸载能力，以降低 NPU 内存占用。该功能默认关闭，当跨节点共享不可用时会自动回退到私有主机内存。 [#20560](https://github.com/vllm-project/vllm-ascend/issues/20560)

#### v0.30.0 · 2026.10.29（中文）

这是 vLLM Ascend v0.30.0 的稳定版本，基于 v0.29 发布线构建，并通过 main2main 流水线与上游 vLLM v0.30.0 对齐。在 v0.30.0rc1 的基础上，本版本集成了 FlashMLA decode 与 DCP 和 DSpark 的配合，扩展了 KV Pool 分层池化和 PCP 投机解码，针对新的量化格式增强了 EPLB 的健壮性，并修复了 RC 周期内报告的 attention、MoE、KV transfer 和 Model Runner V2 执行方面的稳定性问题。本版本仍聚焦于旗舰模型： DeepSeek V4.1 、 GLM-5.3 、 GLM-5.3-Flash 、 Qwen3.8-27B 、 DeepSeek V4-Flash/Pro 、 Kimi K3 。超出 v0.30.0 声明范围的模型或硬件组合不属于本版本的发布承诺。请参阅 官方文档 开始使用。

##### 亮点

- Qwen3.8-27B ：在混合线性注意力模型中支持非连续 KV cache，遵循逐层 KV cache dtype 并保持分页注意力的 KV cache 连续，在混合 cache 页重新分配时恢复 C8 V scales，在延迟 PP 后处理前恢复 Mamba block tables，为 GDN prefill 新增 FLA NPU 后端，并修复 310P 在量化部署下的性能和内核兼容性问题。 [#14340](https://github.com/vllm-project/vllm-ascend/issues/14340) [#17924](https://github.com/vllm-project/vllm-ascend/issues/17924) [#18003](https://github.com/vllm-project/vllm-ascend/issues/18003) [#17956](https://github.com/vllm-project/vllm-ascend/issues/17956) [#17954](https://github.com/vllm-project/vllm-ascend/issues/17954) [#17565](https://github.com/vllm-project/vllm-ascend/issues/17565) [#17534](https://github.com/vllm-project/vllm-ascend/issues/17534) [#16420](https://github.com/vllm-project/vllm-ascend/issues/16420) [#17964](https://github.com/vllm-project/vllm-ascend/issues/17964) [#17278](https://github.com/vllm-project/vllm-ascend/issues/17278) †

#### v0.30.0rc1 · 2026.10.11（中文）

这是 vLLM Ascend v0.30.0rc1，一个以模型为核心的版本，基于 v0.29 发布线构建，并通过 main2main 流水线与上游 vLLM v0.30.0 对齐。本版本聚焦四个旗舰模型： DeepSeek V4.1 、 GLM-5.3 、 GLM-5.3-Flash 和 Qwen3.8-27B ，并加固了它们所依赖的共享执行栈（Model Runner V2、PCP/DCP 并行、KV Cache Pool 以及投机解码）。下文声明范围之外的模型或硬件组合不属于本版本的发布声明范围。请参阅 官方文档 开始使用。

##### 亮点

- Qwen3.8-27B ：支持混合线性注意力模型中的非连续 KV cache，遵循逐层 KV cache dtype 并为分页注意力保持 KV cache 连续，在混合 cache 页面重新分配时恢复 C8 V scales，在延迟 PP 后处理前恢复 Mamba 块表，为 GDN prefill 添加 FLA NPU 后端，并修复 310P 量化部署的性能与内核兼容性。 [#14340](https://github.com/vllm-project/vllm-ascend/issues/14340) [#17924](https://github.com/vllm-project/vllm-ascend/issues/17924) [#18003](https://github.com/vllm-project/vllm-ascend/issues/18003) [#17956](https://github.com/vllm-project/vllm-ascend/issues/17956) [#17954](https://github.com/vllm-project/vllm-ascend/issues/17954) [#17565](https://github.com/vllm-project/vllm-ascend/issues/17565) [#17534](https://github.com/vllm-project/vllm-ascend/issues/17534) [#16420](https://github.com/vllm-project/vllm-ascend/issues/16420) [#17964](https://github.com/vllm-project/vllm-ascend/issues/17964) [#17278](https://github.com/vllm-project/vllm-ascend/issues/17278)

### Qwen3.6

#### v0.35.0rc1 · 2026.12.22（中文）

##### 已知问题

- Qwen3.6-27B W8A8C8 在 A5 上启动失败，原因是 ops-transformer 与 tiling sinking 不兼容。 [#27318](https://github.com/vllm-project/vllm-ascend/issues/27318)

#### v0.30.0.post2 · 2026.12.08（中文）

##### 文档

- 更新模型部署指南：GLM-5.3 950DT 池化以及 GLM-5.3-Flash A2 分离式预填充、SSD 卸载和拓扑字段；DeepSeek-V4.1-Flash A2 部署；DeepSeek-V4-Flash A2 DSpark 256K/1M 上下文和 shell 示例；DeepSeek-V4-Pro PD 会合地址；Kimi-K3 Model Runner V2 要求、混合/PD 配置和 1M 池化 PD；Kimi-K2.6 部署；Qwen3-Dense 部署锚点；Qwen3.5-397B-A17B；Qwen3.6-35B-A3B w8a8 dtype；移除过时的 DeepSeek-V4-Flash MTP 示例和 jemalloc 指导；以及 A5 容器设备列表更正。 [#23596](https://github.com/vllm-project/vllm-ascend/issues/23596) [#21279](https://github.com/vllm-project/vllm-ascend/issues/21279) [#20753](https://github.com/vllm-project/vllm-ascend/issues/20753) [#20284](https://github.com/vllm-project/vllm-ascend/issues/20284) [#20295](https://github.com/vllm-project/vllm-ascend/issues/20295) [#20293](https://github.com/vllm-project/vllm-ascend/issues/20293) [#20901](https://github.com/vllm-project/vllm-ascend/issues/20901) [#21222](https://github.com/vllm-project/vllm-ascend/issues/21222) [#20588](https://github.com/vllm-project/vllm-ascend/issues/20588) [#23301](https://github.com/vllm-project/vllm-ascend/issues/23301) [#20380](https://github.com/vllm-project/vllm-ascend/issues/20380) [#21422](https://github.com/vllm-project/vllm-ascend/issues/21422) [#20649](https://github.com/vllm-project/vllm-ascend/issues/20649) [#20306](https://github.com/vllm-project/vllm-ascend/issues/20306) [#21560](https://github.com/vllm-project/vllm-ascend/issues/21560) [#20267](https://github.com/vllm-project/vllm-ascend/issues/20267) [#20708](https://github.com/vllm-project/vllm-ascend/issues/20708) [#22080](https://github.com/vllm-project/vllm-ascend/issues/22080) [#20460](https://github.com/vllm-project/vllm-ascend/issues/20460)

#### v0.32.0rc1 · 2026.11.10（中文）

##### 文档

- 完善 Qwen3.5-397B-A17B 部署指引，修正了 MTP checkpoint 名称、Docker 共享内存设置和评测说明。改进了面向 Qwen3.5-27B 和 Qwen3.6-27B 的 AISBench 精度评测文档。 [#20283](https://github.com/vllm-project/vllm-ascend/issues/20283) [#20170](https://github.com/vllm-project/vllm-ascend/issues/20170)

#### v0.30.0 · 2026.10.29（中文）

##### 已知问题

- 部分 w4 量化权重（由 Eco-Tech 发布，如 GLM-5.3-w4a4c8-mxfp4 、 Qwen3.6-35B-A3B-w4a8-mxfp ）在部分数据集上的精度略低于论文中报告的精度。如需使用这些权重，请进行精度验证并确保精度可接受。

#### v0.26.0rc1 · 2026.09.03（中文）

##### 已知问题

- Qwen3.6-27B DFlash 采用滑动窗口与全注意力混合时需要使用 V2 model runner。 [#15650](https://github.com/vllm-project/vllm-ascend/issues/15650)

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 模型与硬件覆盖 ：扩展了 GLM-5.2、GLM-4.7-Flash、Qwen3.5/Qwen3.6、Qwen3-ASR、Qwen3-Omni、Bailing MoE、Gemma4、Step3 和 MiniMax 2.x 模型在 A2、A3、昇腾950 与 Atlas 300I Duo 上的支持及部署指导。GLM-5.2 在 Atlas 800 A3 上支持最长 100 万 token 的长序列推理。 [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560) [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697) [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

##### 硬件与算子支持

- 扩展了 Atlas 300I Duo 对 Qwen3.5、Qwen3.6、Qwen3-ASR、Qwen3-VL、量化 MoE 路径、MTP 以及图执行的支持。 [#7674](https://github.com/vllm-project/vllm-ascend/issues/7674) [#7725](https://github.com/vllm-project/vllm-ascend/issues/7725) [#10309](https://github.com/vllm-project/vllm-ascend/issues/10309) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115) [#13262](https://github.com/vllm-project/vllm-ascend/issues/13262) †

##### 稳定性与错误修复

- 修复了 Qwen3.5/Qwen3.6 投机解码精度、Mamba 前缀缓存损坏、block table 溢出以及 Atlas 300I Duo 图执行失败等问题。 [#11337](https://github.com/vllm-project/vllm-ascend/issues/11337) [#11408](https://github.com/vllm-project/vllm-ascend/issues/11408) [#11353](https://github.com/vllm-project/vllm-ascend/issues/11353) [#11659](https://github.com/vllm-project/vllm-ascend/issues/11659) [#11920](https://github.com/vllm-project/vllm-ascend/issues/11920) [#12038](https://github.com/vllm-project/vllm-ascend/issues/12038)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 亮点

- 扩展模型支持 ：在 A2 和 A3 上增加了 GLM-5.2 支持，并为 Qwen3-ASR-1.7B、Qwen3.5 和 Qwen3.6 增加了 Ascend 310P 支持。 [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#10257](https://github.com/vllm-project/vllm-ascend/issues/10257) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

##### 已知问题

- 启用 MTP/投机解码时，Qwen3.6-35B-A3B 可能关闭，并在 shape/dtype 处理期间报告 numAcceptedTokens[0]=4 exceeds varlen segment length=3 。 [#9956](https://github.com/vllm-project/vllm-ascend/issues/9956)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 已知问题

- Qwen3.6-35B-A3B 在启用 MTP/推测解码时可能关闭，在形状/数据类型处理期间报告 numAcceptedTokens[0]=4 exceeds varlen segment length=3 。 [#9956](https://github.com/vllm-project/vllm-ascend/issues/9956)

#### v0.20.2rc1 · 2026.06.03（中文）

##### 已知问题

- Qwen3.6-35B-A3B 在启用 MTP/推测解码时可能关闭，在 shape/dtype 处理期间报告 numAcceptedTokens[0]=4 exceeds varlen segment length=3 。 [#9956](https://github.com/vllm-project/vllm-ascend/issues/9956)

### Qwen3.5

#### v0.30.0.post2 · 2026.12.08（中文）

##### 文档

- 更新模型部署指南：GLM-5.3 950DT 池化以及 GLM-5.3-Flash A2 分离式预填充、SSD 卸载和拓扑字段；DeepSeek-V4.1-Flash A2 部署；DeepSeek-V4-Flash A2 DSpark 256K/1M 上下文和 shell 示例；DeepSeek-V4-Pro PD 会合地址；Kimi-K3 Model Runner V2 要求、混合/PD 配置和 1M 池化 PD；Kimi-K2.6 部署；Qwen3-Dense 部署锚点；Qwen3.5-397B-A17B；Qwen3.6-35B-A3B w8a8 dtype；移除过时的 DeepSeek-V4-Flash MTP 示例和 jemalloc 指导；以及 A5 容器设备列表更正。 [#23596](https://github.com/vllm-project/vllm-ascend/issues/23596) [#21279](https://github.com/vllm-project/vllm-ascend/issues/21279) [#20753](https://github.com/vllm-project/vllm-ascend/issues/20753) [#20284](https://github.com/vllm-project/vllm-ascend/issues/20284) [#20295](https://github.com/vllm-project/vllm-ascend/issues/20295) [#20293](https://github.com/vllm-project/vllm-ascend/issues/20293) [#20901](https://github.com/vllm-project/vllm-ascend/issues/20901) [#21222](https://github.com/vllm-project/vllm-ascend/issues/21222) [#20588](https://github.com/vllm-project/vllm-ascend/issues/20588) [#23301](https://github.com/vllm-project/vllm-ascend/issues/23301) [#20380](https://github.com/vllm-project/vllm-ascend/issues/20380) [#21422](https://github.com/vllm-project/vllm-ascend/issues/21422) [#20649](https://github.com/vllm-project/vllm-ascend/issues/20649) [#20306](https://github.com/vllm-project/vllm-ascend/issues/20306) [#21560](https://github.com/vllm-project/vllm-ascend/issues/21560) [#20267](https://github.com/vllm-project/vllm-ascend/issues/20267) [#20708](https://github.com/vllm-project/vllm-ascend/issues/20708) [#22080](https://github.com/vllm-project/vllm-ascend/issues/22080) [#20460](https://github.com/vllm-project/vllm-ascend/issues/20460)

#### v0.34.0rc1 · 2026.12.03（中文）

##### 弃用与配置变更

- Qwen3.5-27B
- Qwen3.5-122B-A10B

#### v0.32.0rc1 · 2026.11.10（中文）

##### 文档

- 完善 Qwen3.5-397B-A17B 部署指引，修正了 MTP checkpoint 名称、Docker 共享内存设置和评测说明。改进了面向 Qwen3.5-27B 和 Qwen3.6-27B 的 AISBench 精度评测文档。 [#20283](https://github.com/vllm-project/vllm-ascend/issues/20283) [#20170](https://github.com/vllm-project/vllm-ascend/issues/20170)

#### v0.30.0 · 2026.10.29（中文）

##### 性能

- 减少 FLA attention 的 QKV 布局拷贝，并将 Qwen3.5-VL 图像预处理卸载到 NPU。 [#18727](https://github.com/vllm-project/vllm-ascend/issues/18727) [#18443](https://github.com/vllm-project/vllm-ascend/issues/18443)

##### 文档

- 记录平台特性：PCP 执行与 DCP 集成、KVPP 支持的组合、细粒度 TP 指南、MooncakeConnectorV2 特性与部署、Mooncake 超时调优、Ascend 950PR&950DT系列产品 PD 配置、Qwen3.5 批处理不变性、TurboQuant 上下文并行限制、硬件与冗余专家约束、稀疏 KV offload，以及 DeepSeek V4.1 Memcache 池化。 [#18856](https://github.com/vllm-project/vllm-ascend/issues/18856) [#18737](https://github.com/vllm-project/vllm-ascend/issues/18737) [#18702](https://github.com/vllm-project/vllm-ascend/issues/18702) [#18778](https://github.com/vllm-project/vllm-ascend/issues/18778) [#18409](https://github.com/vllm-project/vllm-ascend/issues/18409) [#18562](https://github.com/vllm-project/vllm-ascend/issues/18562) [#18455](https://github.com/vllm-project/vllm-ascend/issues/18455) [#18177](https://github.com/vllm-project/vllm-ascend/issues/18177) [#18570](https://github.com/vllm-project/vllm-ascend/issues/18570) [#18937](https://github.com/vllm-project/vllm-ascend/issues/18937) [#18888](https://github.com/vllm-project/vllm-ascend/issues/18888) [#19014](https://github.com/vllm-project/vllm-ascend/issues/19014) [#18342](https://github.com/vllm-project/vllm-ascend/issues/18342)

##### 稳定性与错误修复

- 修复 attention 与 MLA：根据解码容量确定 oproj 静态交换缓冲区大小，修复非 128 KV 页的 MLA PROLOGV3 tile 大小，使用 16 路分阶段合并限制 MLA prefill npuattentionupdate 输入，修复 PD 传输期间的 MXFP8 KV-scale 损坏，修复 DCP FIA workspace 所有权，为 DCP MLA 解码回移植 FIA v2，使 mlapreprocess tile 遍历与 tiling swizzle 同步，对不需要 LSE 的模型避免使用 KvQuantSFA 算子，并支持 Qwen3.5 系列的稠密序列并行。 [#19263](https://github.com/vllm-project/vllm-ascend/issues/19263) [#19214](https://github.com/vllm-project/vllm-ascend/issues/19214) [#19013](https://github.com/vllm-project/vllm-ascend/issues/19013) [#19017](https://github.com/vllm-project/vllm-ascend/issues/19017) [#18768](https://github.com/vllm-project/vllm-ascend/issues/18768) [#18752](https://github.com/vllm-project/vllm-ascend/issues/18752) [#18687](https://github.com/vllm-project/vllm-ascend/issues/18687) [#18550](https://github.com/vllm-project/vllm-ascend/issues/18550) [#19001](https://github.com/vllm-project/vllm-ascend/issues/19001)
- 加固基础设施：修复带失败诊断的共享内存广播缓冲区竞争，修复自定义 AICPU 聚合，串行化 csrc 发布目录创建，修复 310P Qwen3.5-2B-w8a8 性能问题，并验证 DeepSeek V4 张量并行限制。 [#18134](https://github.com/vllm-project/vllm-ascend/issues/18134) [#18393](https://github.com/vllm-project/vllm-ascend/issues/18393) [#18924](https://github.com/vllm-project/vllm-ascend/issues/18924) [#18400](https://github.com/vllm-project/vllm-ascend/issues/18400) [#19203](https://github.com/vllm-project/vllm-ascend/issues/19203)

#### v0.30.0rc1 · 2026.10.11（中文）

##### 功能特性

- 在 Qwen3.5 等混合模型中支持非连续 KV 缓存。 [#14340](https://github.com/vllm-project/vllm-ascend/issues/14340) [#17924](https://github.com/vllm-project/vllm-ascend/issues/17924)

##### 性能

- 修复 Qwen3.5-2B 在 310P 上的性能问题。 [#17278](https://github.com/vllm-project/vllm-ascend/issues/17278)

#### v0.26.0rc1 · 2026.09.03（中文）

##### 硬件与算子支持

- 扩展 Atlas 300I Duo 支持：默认禁用 npugraphex，新增 Qwen3.5-Dense 文档，并修复 310P 投机解码精度问题。 [#10874](https://github.com/vllm-project/vllm-ascend/issues/10874) [#12077](https://github.com/vllm-project/vllm-ascend/issues/12077) [#11918](https://github.com/vllm-project/vllm-ascend/issues/11918)

##### 稳定性与错误修复

- 修复了Qwen3.5 PCP + 分块预填充的精度和小块问题。 [#11508](https://github.com/vllm-project/vllm-ascend/issues/11508) [#11807](https://github.com/vllm-project/vllm-ascend/issues/11807)

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 模型与硬件覆盖 ：扩展了 GLM-5.2、GLM-4.7-Flash、Qwen3.5/Qwen3.6、Qwen3-ASR、Qwen3-Omni、Bailing MoE、Gemma4、Step3 和 MiniMax 2.x 模型在 A2、A3、昇腾950 与 Atlas 300I Duo 上的支持及部署指导。GLM-5.2 在 Atlas 800 A3 上支持最长 100 万 token 的长序列推理。 [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560) [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697) [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

##### 硬件与算子支持

- 扩展了 Atlas 300I Duo 对 Qwen3.5、Qwen3.6、Qwen3-ASR、Qwen3-VL、量化 MoE 路径、MTP 以及图执行的支持。 [#7674](https://github.com/vllm-project/vllm-ascend/issues/7674) [#7725](https://github.com/vllm-project/vllm-ascend/issues/7725) [#10309](https://github.com/vllm-project/vllm-ascend/issues/10309) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115) [#13262](https://github.com/vllm-project/vllm-ascend/issues/13262) †

##### 性能

- 移除了Qwen3-Next和Qwen3.5路径中的预填充主机-设备同步。该优化自动应用于这些模型。 [#7967](https://github.com/vllm-project/vllm-ascend/issues/7967)
- 重用预构建的块主机元数据以减少Qwen3.5和MiniMax-M2.5工作负载的同步开销。自动应用于受影响的模型路径。 [#9310](https://github.com/vllm-project/vllm-ascend/issues/9310)

##### 稳定性与错误修复

- 修复了 Qwen3.5/Qwen3.6 投机解码精度、Mamba 前缀缓存损坏、block table 溢出以及 Atlas 300I Duo 图执行失败等问题。 [#11337](https://github.com/vllm-project/vllm-ascend/issues/11337) [#11408](https://github.com/vllm-project/vllm-ascend/issues/11408) [#11353](https://github.com/vllm-project/vllm-ascend/issues/11353) [#11659](https://github.com/vllm-project/vllm-ascend/issues/11659) [#11920](https://github.com/vllm-project/vllm-ascend/issues/11920) [#12038](https://github.com/vllm-project/vllm-ascend/issues/12038)

##### 已知问题

- 在 Atlas 300I Duo 或 Atlas 200I Pro（310P）上，Qwen3.5-2B-W8A8 的 GSM8K 精度相比浮点模型可能出现超过 1% 的波动。 [#14335](https://github.com/vllm-project/vllm-ascend/issues/14335)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 亮点

- 扩展模型支持 ：在 A2 和 A3 上增加了 GLM-5.2 支持，并为 Qwen3-ASR-1.7B、Qwen3.5 和 Qwen3.6 增加了 Ascend 310P 支持。 [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#10257](https://github.com/vllm-project/vllm-ascend/issues/10257) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

##### 稳定性与错误修复

- 修复了Qwen3.5在PCP、MTP和DCP图重放中的GDN精度回退，包括混合长度PCP越界崩溃，同时恢复了之前的模型运行器分发行为。 [#11195](https://github.com/vllm-project/vllm-ascend/issues/11195) [#11893](https://github.com/vllm-project/vllm-ascend/issues/11893) [#12027](https://github.com/vllm-project/vllm-ascend/issues/12027) [#12283](https://github.com/vllm-project/vllm-ascend/issues/12283)
- 修复了Qwen3.5在Ascend 310P上使用MTP/EAGLE和全图执行时的推测解码精度、乱码输出和越界失败问题。 [#11337](https://github.com/vllm-project/vllm-ascend/issues/11337) [#11408](https://github.com/vllm-project/vllm-ascend/issues/11408) [#11920](https://github.com/vllm-project/vllm-ascend/issues/11920)
- 修复了使用MTP/EAGLE的Qwen3-Next、Qwen3.5及其他混合Mamba模型的静默前缀缓存输出损坏和块表溢出问题，以及310P上Mamba对齐后处理挂起问题。 [#11353](https://github.com/vllm-project/vllm-ascend/issues/11353) [#11659](https://github.com/vllm-project/vllm-ascend/issues/11659) [#12038](https://github.com/vllm-project/vllm-ascend/issues/12038)
- 修复了310P Qwen3.5 ACLGraph精度。 [#9727](https://github.com/vllm-project/vllm-ascend/issues/9727)
- 修复了Qwen3.5在Ascend 950上 fusedgdngating 不可用的问题。 [#10083](https://github.com/vllm-project/vllm-ascend/issues/10083)

##### 已知问题

- 在Ascend 950上，无MTP的P/D分离部署中的Qwen3.5-397B-W8A8-MXFP8-FULLQUANT可能在正确和错误输出之间交替。 [#12339](https://github.com/vllm-project/vllm-ascend/issues/12339)

##### 性能

- 为 Ascend 分块操作复用了预构建的分块主机元数据，以减少 Qwen3.5 工作负载上的主机-设备同步开销。 [#9310](https://github.com/vllm-project/vllm-ascend/issues/9310)

##### 功能特性

- 新增 Mooncake Connector 对 Qwen3.5 的 hybrid PCP/DCP 支持。 [#9809](https://github.com/vllm-project/vllm-ascend/issues/9809)
- [310P] 新增 Qwen3.5 的 MTP 与图模式支持。 [#10309](https://github.com/vllm-project/vllm-ascend/issues/10309)

#### v0.22.1rc1 · 2026.06.30（中文）

##### 性能

- 为 Ascend 分块操作重用预构建的块主机元数据，以减少 Qwen3.5 工作负载上的主机-设备同步开销。 [#9310](https://github.com/vllm-project/vllm-ascend/issues/9310)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 功能特性

- 增加了对 QWen3.5 的 Mooncake Connector 混合 PCP/DCP 支持。 [#9809](https://github.com/vllm-project/vllm-ascend/issues/9809)
- [310P] 新增Qwen3.5 MTP与图模式支持。 [#10309](https://github.com/vllm-project/vllm-ascend/issues/10309)

##### 稳定性与错误修复

- 修复310P Qwen3.5 ACLGraph精度。 [#9727](https://github.com/vllm-project/vllm-ascend/issues/9727)
- 修复了Qwen3.5在Ascend 950上 fusedgdngating 不可用的问题。 [#10083](https://github.com/vllm-project/vllm-ascend/issues/10083)

#### v0.20.2rc1 · 2026.06.03（中文）

##### 功能特性

- 新增Qwen3.5稠密模型的LoRA支持。 [#9023](https://github.com/vllm-project/vllm-ascend/issues/9023)

##### 硬件与算子支持

- 通过优化Qwen3.5 Dense ACLGraph的融合算子并简化310P的RMSNormGated路径，改进了310P支持。 [#9104](https://github.com/vllm-project/vllm-ascend/issues/9104) [#9489](https://github.com/vllm-project/vllm-ascend/issues/9489)

#### v0.18.0 · 2026.04.30（中文）

##### 文档

- 更新了 Qwen3.5 用户指南。 [#7934](https://github.com/vllm-project/vllm-ascend/issues/7934)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 功能特性

- Qwen3.5 MoE Flash Comm ：支持Qwen3.5 MoE模型的Flash Comm（ [#7486](https://github.com/vllm-project/vllm-ascend/issues/7486) ）

##### 硬件和算子支持

- Qwen3.5模型适配与主线同步( [#8009](https://github.com/vllm-project/vllm-ascend/issues/8009) )
- 支持Qwen3.5融合MoE中的共享专家路径( [#7674](https://github.com/vllm-project/vllm-ascend/issues/7674) )

##### 性能

- 优化Qwen3Next/Qwen3.5预填充阶段的主机-设备同步问题( [#7967](https://github.com/vllm-project/vllm-ascend/issues/7967) )

##### 文档

- Qwen3.5用户指南更新 ( [#7866](https://github.com/vllm-project/vllm-ascend/issues/7866) )

##### 其他

- Qwen3.5 MoE高并发 ：修复dp>1时高并发下Qwen3.5 MoE FC1错误 ( [#8396](https://github.com/vllm-project/vllm-ascend/issues/8396) )
- Qwen3.5 MoE Flash通信 ：修复A2上Qwen3.5 MoE flash comm v1中mtp层共享专家形状错误 ( [#7683](https://github.com/vllm-project/vllm-ascend/issues/7683) )

#### v0.18.0rc1 · 2026.04.01（中文）

##### 性能

- 通过预构建块元数据，优化了Qwen3.5和Qwen3-Next GDN预填充路径，减少了主机-设备同步开销。 [#7487](https://github.com/vllm-project/vllm-ascend/issues/7487)

#### v0.17.0rc1 · 2026.03.15（中文）

##### 功能特性

- 从此版本开始支持Qwen3.5。

##### 其他

- 修复了由Qwen3.5上错误的KV缓存reshape引起的精度问题。 [#7209](https://github.com/vllm-project/vllm-ascend/issues/7209)
- 通过将torchnpu.npurecurrentgateddeltarule替换为fusedrecurrentgateddeltarule修复了Qwen3.5模型。 [#7109](https://github.com/vllm-project/vllm-ascend/issues/7109)

### Qwen3-Omni

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 模型与硬件覆盖 ：扩展了 GLM-5.2、GLM-4.7-Flash、Qwen3.5/Qwen3.6、Qwen3-ASR、Qwen3-Omni、Bailing MoE、Gemma4、Step3 和 MiniMax 2.x 模型在 A2、A3、昇腾950 与 Atlas 300I Duo 上的支持及部署指导。GLM-5.2 在 Atlas 800 A3 上支持最长 100 万 token 的长序列推理。 [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560) [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697) [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

##### 稳定性与错误修复

- 修复了 Qwen MoE 路由溢出与共享专家门控失败、Qwen3-Omni ModelSlim W8A8 权重加载问题，以及 Atlas 300I Duo 上 Qwen3-VL 旋转位置编码拷贝竞争问题。 [#11391](https://github.com/vllm-project/vllm-ascend/issues/11391) [#11730](https://github.com/vllm-project/vllm-ascend/issues/11730) [#12321](https://github.com/vllm-project/vllm-ascend/issues/12321) [#11679](https://github.com/vllm-project/vllm-ascend/issues/11679) [#12132](https://github.com/vllm-project/vllm-ascend/issues/12132)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修复了由权重名称不匹配和未量化嵌入元数据导致的Qwen3-Omni ModelSlim W8A8检查点加载失败问题。 [#12321](https://github.com/vllm-project/vllm-ascend/issues/12321)

#### v0.18.0 · 2026.04.30（中文）

##### 性能

- Qwen3-Omni性能 : Qwen3-Omni量化适配与优化现已可用。 [#6828](https://github.com/vllm-project/vllm-ascend/issues/6828)

##### 依赖项

- CANN ：升级到8.5.1。 注意： 使用FabricMem模式的AscendStoreConnector、310P设备支持和Qwen3-Omni模型需要将CANN版本升级到9.0.0，如果您需要这些功能，请手动升级。

#### v0.19.1rc1 · 2026.04.30（中文）

##### 文档

- Qwen3-Omni-30B-A3B-Thinking文档 ( [#8628](https://github.com/vllm-project/vllm-ascend/issues/8628) )

#### v0.16.0rc1 · 2026.03.09（中文）

##### 亮点

- Qwen3-Omni量化适配与优化现已可用。 [#6828](https://github.com/vllm-project/vllm-ascend/issues/6828)

#### v0.11.0 · 2025.12.16（中文）

##### 亮点

- 现在支持更多新模型，例如 Qwen3-omni、DeepSeek OCR、PaddleOCR、OpenCUA。

#### v0.12.0rc1 · 2025.12.13（中文）

##### 亮点

- 现已支持更多新模型，例如 Qwen3-omni、DeepSeek OCR、PaddleOCR、OpenCUA。

### Qwen3-ASR

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 模型与硬件覆盖 ：扩展了 GLM-5.2、GLM-4.7-Flash、Qwen3.5/Qwen3.6、Qwen3-ASR、Qwen3-Omni、Bailing MoE、Gemma4、Step3 和 MiniMax 2.x 模型在 A2、A3、昇腾950 与 Atlas 300I Duo 上的支持及部署指导。GLM-5.2 在 Atlas 800 A3 上支持最长 100 万 token 的长序列推理。 [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560) [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697) [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

##### 硬件与算子支持

- 扩展了 Atlas 300I Duo 对 Qwen3.5、Qwen3.6、Qwen3-ASR、Qwen3-VL、量化 MoE 路径、MTP 以及图执行的支持。 [#7674](https://github.com/vllm-project/vllm-ascend/issues/7674) [#7725](https://github.com/vllm-project/vllm-ascend/issues/7725) [#10309](https://github.com/vllm-project/vllm-ascend/issues/10309) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115) [#13262](https://github.com/vllm-project/vllm-ascend/issues/13262) †

#### v0.23.0rc1 · 2026.07.20（中文）

##### 亮点

- 扩展模型支持 ：在 A2 和 A3 上增加了 GLM-5.2 支持，并为 Qwen3-ASR-1.7B、Qwen3.5 和 Qwen3.6 增加了 Ascend 310P 支持。 [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#10257](https://github.com/vllm-project/vllm-ascend/issues/10257) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

### Qwen3-VL

#### v0.23.0 · 2026.08.16（中文）

##### 硬件与算子支持

- 扩展了 Atlas 300I Duo 对 Qwen3.5、Qwen3.6、Qwen3-ASR、Qwen3-VL、量化 MoE 路径、MTP 以及图执行的支持。 [#7674](https://github.com/vllm-project/vllm-ascend/issues/7674) [#7725](https://github.com/vllm-project/vllm-ascend/issues/7725) [#10309](https://github.com/vllm-project/vllm-ascend/issues/10309) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115) [#13262](https://github.com/vllm-project/vllm-ascend/issues/13262) †

##### 稳定性与错误修复

- 修复了 Qwen MoE 路由溢出与共享专家门控失败、Qwen3-Omni ModelSlim W8A8 权重加载问题，以及 Atlas 300I Duo 上 Qwen3-VL 旋转位置编码拷贝竞争问题。 [#11391](https://github.com/vllm-project/vllm-ascend/issues/11391) [#11730](https://github.com/vllm-project/vllm-ascend/issues/11730) [#12321](https://github.com/vllm-project/vllm-ascend/issues/12321) [#11679](https://github.com/vllm-project/vllm-ascend/issues/11679) [#12132](https://github.com/vllm-project/vllm-ascend/issues/12132)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修复了Qwen3-VL在Ascend 310P上的旋转嵌入复制竞争问题，并恢复了特定设备的VisionTransformer补丁。 [#11679](https://github.com/vllm-project/vllm-ascend/issues/11679) [#12132](https://github.com/vllm-project/vllm-ascend/issues/12132)
- 修复了310P Qwen3-Embedding和Qwen3-VL-Embedding运行失败的问题。 [#9854](https://github.com/vllm-project/vllm-ascend/issues/9854)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 稳定性与错误修复

- 修复了310P上Qwen3-Embedding和Qwen3-VL-Embedding运行失败问题。 [#9854](https://github.com/vllm-project/vllm-ascend/issues/9854)

#### v0.18.0 · 2026.04.30（中文）

##### 性能

- Qwen3-VL性能 : Qwen3-VL通过Flash Comm V1和 qkvrmsnormmrope 支持获得更强的多模态算子能力，并通过aclnn BatchMatMulV2使卷积计算速度提升2.7倍，支持EAGLE推测解码。 [#7893](https://github.com/vllm-project/vllm-ascend/issues/7893) [#7852](https://github.com/vllm-project/vllm-ascend/issues/7852) [#7017](https://github.com/vllm-project/vllm-ascend/issues/7017) [#6327](https://github.com/vllm-project/vllm-ascend/issues/6327)

##### 其他

- 修复了 Qwen3-VL 的权重映射器错误。 [#7868](https://github.com/vllm-project/vllm-ascend/issues/7868)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 功能特性

- Qwen3-VL的Flash Comm V1 ：支持Qwen3-VL多模态模型的Flash Comm V1（ [#7897](https://github.com/vllm-project/vllm-ascend/issues/7897) ）
- 在xlite后端支持Qwen3VLMoeForConditionalGeneration（ [#8046](https://github.com/vllm-project/vllm-ascend/issues/8046) ）
- Qwen3-VL支持 ：支持Qwen3-VL的kvrmsnormmrope( [#7762](https://github.com/vllm-project/vllm-ascend/issues/7762) )

##### 其他

- 修复qwen3-vl的weightsmapper错误 ( [#7869](https://github.com/vllm-project/vllm-ascend/issues/7869) )

#### v0.16.0rc1 · 2026.03.09（中文）

##### 性能

- 更快的卷积计算使Qwen3-VL模型的TTFT提升0.95%，吞吐量提升0.59%。 [#7017](https://github.com/vllm-project/vllm-ascend/issues/7017)

#### v0.15.0rc1 · 2026.02.27（中文）

##### 亮点

- Qwen3-VL-MoE EAGLE 支持 ：为 Qwen3-VL-MoE 模型添加了 EAGLE 推测解码支持。 [#6327](https://github.com/vllm-project/vllm-ascend/issues/6327)

#### v0.14.0rc1 · 2026.01.26（中文）

##### 亮点

- 支持 Qwen3vl 的 Eagle3 推测解码。 [#4848](https://github.com/vllm-project/vllm-ascend/issues/4848)

#### v0.13.0rc2 · 2026.01.24（中文）

##### 其他

- Flashcomm1功能现在可与qwen3-vl配合使用 [#5848](https://github.com/vllm-project/vllm-ascend/issues/5848)

#### v0.11.0 · 2025.12.16（中文）

##### 亮点

- 修复了 qwen3-vl 的精度错误。 [#4811](https://github.com/vllm-project/vllm-ascend/issues/4811)

##### 其他

- 修复了 qwen3-vl-moe 在高并发下的 bug。 [#4658](https://github.com/vllm-project/vllm-ascend/issues/4658)

#### v0.11.0rc0 · 2025.09.30（中文）

##### 亮点

- 现在支持Qwen3-vl。 [#3103](https://github.com/vllm-project/vllm-ascend/issues/3103)

### Qwen3-Next

#### v0.23.0 · 2026.08.16（中文）

##### 性能

- 移除了Qwen3-Next和Qwen3.5路径中的预填充主机-设备同步。该优化自动应用于这些模型。 [#7967](https://github.com/vllm-project/vllm-ascend/issues/7967)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修复了使用MTP/EAGLE的Qwen3-Next、Qwen3.5及其他混合Mamba模型的静默前缀缓存输出损坏和块表溢出问题，以及310P上Mamba对齐后处理挂起问题。 [#11353](https://github.com/vllm-project/vllm-ascend/issues/11353) [#11659](https://github.com/vllm-project/vllm-ascend/issues/11659) [#12038](https://github.com/vllm-project/vllm-ascend/issues/12038)

#### v0.18.0 · 2026.04.30（中文）

##### 硬件与算子支持

- 为 Qwen3-Next 新增 AscendC causalconv1dfn 算子。 [#6661](https://github.com/vllm-project/vllm-ascend/issues/6661)

##### 性能

- Qwen3.x性能 : [实验性]通过支持全图模式、PD分离、mamba预填充前缀缓存和flashcomm1、预构建chunk元数据以减少主机-设备同步开销，以及多项算子性能优化（包括 chunkgateddeltarule 、 chunkfwdkernelo 、 solvetril 、 recomputewufwdkernel 、 splitqkvrmsnormmrope 等），优化了Qwen3.x和Qwen3-Next的性能。@LoganJane @shaopeng-666 @ppppeng @SunnyLee151064 @hust17yixuan @Toneymiller @linfeng-yuan [#7487](https://github.com/vllm-project/vllm-ascend/issues/7487) [#6830](https://github.com/vllm-project/vllm-ascend/issues/6830) [#7506](https://github.com/vllm-project/vllm-ascend/issues/7506) [#7796](https://github.com/vllm-project/vllm-ascend/issues/7796) [#7527](https://github.com/vllm-project/vllm-ascend/issues/7527) [#7529](https://github.com/vllm-project/vllm-ascend/issues/7529) [#7495](https://github.com/vllm-project/vllm-ascend/issues/7495) [#7368](https://github.com/vllm-project/vllm-ascend/issues/7368)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 功能特性

- Qwen3-Next混合注意力 ：支持piecewise和fulldecodeonly模式下的Qwen3-next混合注意力( [#7422](https://github.com/vllm-project/vllm-ascend/issues/7422) )

##### 性能

- 优化Qwen3Next/Qwen3.5预填充阶段的主机-设备同步问题( [#7967](https://github.com/vllm-project/vllm-ascend/issues/7967) )

##### 其他

- 修复qwen3-next编译错误 ( [#7936](https://github.com/vllm-project/vllm-ascend/issues/7936) )

#### v0.18.0rc1 · 2026.04.01（中文）

##### 性能

- 通过预构建块元数据，优化了Qwen3.5和Qwen3-Next GDN预填充路径，减少了主机-设备同步开销。 [#7487](https://github.com/vllm-project/vllm-ascend/issues/7487)

#### v0.17.0rc1 · 2026.03.15（中文）

##### 已知问题

- 由于tp权重切分方式变更，Qwen3-Next存在精度问题。将在下一个版本中修复。

#### v0.16.0rc1 · 2026.03.09（中文）

##### 功能特性

- Qwen3-Next现在支持FlashComm1。 [#6830](https://github.com/vllm-project/vllm-ascend/issues/6830)

##### 硬件与算子支持

- 为 Qwen3-Next 新增 AscendC causalconv1dfn 算子。 [#6661](https://github.com/vllm-project/vllm-ascend/issues/6661)

#### v0.13.0 · 2026.02.06（中文）

##### 亮点

- Qwen3-Next ：[实验性]完全支持 Qwen3-Next 系列，包括 80B-A3B-Instruct，支持全图模式、MTP、量化 (W8A8)、NZ 优化和分块预填充。修复了多个精度和稳定性问题。 [#3450](https://github.com/vllm-project/vllm-ascend/issues/3450) [#3572](https://github.com/vllm-project/vllm-ascend/issues/3572) [#3428](https://github.com/vllm-project/vllm-ascend/issues/3428) [#3918](https://github.com/vllm-project/vllm-ascend/issues/3918) [#4058](https://github.com/vllm-project/vllm-ascend/issues/4058) [#4245](https://github.com/vllm-project/vllm-ascend/issues/4245) [#4070](https://github.com/vllm-project/vllm-ascend/issues/4070) [#4477](https://github.com/vllm-project/vllm-ascend/issues/4477) [#4770](https://github.com/vllm-project/vllm-ascend/issues/4770)
- 纯解码模式 ：在fulldecodeonly模式下增加了对Qwen3-Next和DeepSeekv32的支持，并修复了相关bug。 [#3949](https://github.com/vllm-project/vllm-ascend/issues/3949) [#3986](https://github.com/vllm-project/vllm-ascend/issues/3986) [#3763](https://github.com/vllm-project/vllm-ascend/issues/3763)

##### 硬件和算子支持

- 用于Qwen3-Next的Triton chunkgateddeltarule算子 [#4070](https://github.com/vllm-project/vllm-ascend/issues/4070)

##### 性能

- Qwen3-Next 性能 ：[实验性]通过 Triton 算子和优化提升了性能。 [#5664](https://github.com/vllm-project/vllm-ascend/issues/5664) [#5984](https://github.com/vllm-project/vllm-ascend/issues/5984) [#5765](https://github.com/vllm-project/vllm-ascend/issues/5765)

##### 文档

- 新增了多个模型的教程，包括 DeepSeek-V3.2-Exp、Qwen3-Next 以及各种多模态模型

##### 其他

- Qwen3-Next-MTP 精度 ：修复了 Qwen3-Next-MTP 在批量推理时的精度错误。 [#4932](https://github.com/vllm-project/vllm-ascend/issues/4932)

#### v0.14.0rc1 · 2026.01.26（中文）

##### 性能

- 提升了 Qwen3-next 的性能。 [#5664](https://github.com/vllm-project/vllm-ascend/issues/5664) [#5984](https://github.com/vllm-project/vllm-ascend/issues/5984) [#5765](https://github.com/vllm-project/vllm-ascend/issues/5765)

#### v0.13.0rc2 · 2026.01.24（中文）

##### 其他

- 支持在Qwen3-Next-MTP中使用全图 [#5477](https://github.com/vllm-project/vllm-ascend/issues/5477)

#### v0.13.0rc1 · 2025.12.27（中文）

##### 亮点

- 现在支持 Qwen3-Next MTP 与 chunked prefill [#4770](https://github.com/vllm-project/vllm-ascend/issues/4770) ，请参考 教程

##### 其他

- 修复了 Qwen3-Next-MTP 在批量推理时的精度错误。 [#4932](https://github.com/vllm-project/vllm-ascend/issues/4932)

##### 已知问题

- Qwen3-Next 不支持长序列场景，我们需要根据文档限制 gpu-memory-utilization 来运行 Qwen3-Next。我们将在下一个版本中改进。
- 当输入/输出约为 3.5k/1.5k 时，Qwen3-Next 的功能中断问题已修复，但这引入了性能回退。我们将在下一个版本中修复。 [#5357](https://github.com/vllm-project/vllm-ascend/issues/5357)

#### v0.11.0 · 2025.12.16（中文）

##### 已知问题

- 本版本中 Qwen3-Next 不支持专家并行和 MTP 特性。并且如果输入过长会导致 OOM。我们将在下个版本中改进

##### 核心

- 新增了许多 Triton 内核。vLLM Ascend 的性能得到提升，尤其是 Qwen3-Next 和 DeepSeek 3.2。请注意，Triton 默认未安装且未启用，但大多数情况下建议启用。你可以从 软件包 URL 手动下载并安装。如果你在 X86 上运行 vLLM Ascend，需要从 源码 自行构建 triton ascend。

#### v0.12.0rc1 · 2025.12.13（中文）

##### 核心

- 新增了大量 triton 内核。vLLM Ascend 的性能，尤其是 Qwen3-Next 和 DeepSeek 3.2 的性能得到了提升。请注意，triton 默认未安装和启用，但我们建议在大多数情况下启用它。您可以从 包地址 手动下载安装。如果您在 X86 上运行 vLLM Ascend，则需要从 源码 自行构建 triton ascend。

#### v0.11.0rc2 · 2025.11.21（中文）

##### 核心

- 修复了 qwen3-next 的一个错误。现在它更加稳定。 [#4025](https://github.com/vllm-project/vllm-ascend/issues/4025)

#### v0.11.0rc1 · 2025.11.10（中文）

##### 已知问题

- 在启用专家并行运行 Qwen3-Next 时，请将 HCCLBUFFSIZE 环境变量设置为合适的值，例如 1024。

#### v0.11.0rc0 · 2025.09.30（中文）

##### 其他

- Qwen3-next 现已稳定。 [#3007](https://github.com/vllm-project/vllm-ascend/issues/3007)
- 修复了 v0.10.2 中 Qwen3-next 引入的大量错误。 [#2964](https://github.com/vllm-project/vllm-ascend/issues/2964) [#2781](https://github.com/vllm-project/vllm-ascend/issues/2781) [#3070](https://github.com/vllm-project/vllm-ascend/issues/3070) [#3113](https://github.com/vllm-project/vllm-ascend/issues/3113)

#### v0.10.2rc1 · 2025.09.16（中文）

##### 亮点

- 新增对 Qwen3-Next 的支持。请注意，本版本中专家并行和 MTP 特性不可用。我们很快将添加对它们的支持。请参阅 官方指南 开始使用。 [#2917](https://github.com/vllm-project/vllm-ascend/issues/2917)

##### 已知问题

- Qwen3-Next 的 HBM 使用量高于预期。这是一个 已知问题 ，我们正在处理中。您可以根据并行配置设置合适的 maxmodellen 和 gpumemoryutilization 值以避免 OOM 错误。

### Qwen3 MoE

#### v0.34.0rc1 · 2026.12.03（中文）

##### 弃用与配置变更

- Qwen3-30B-A3B
- Qwen3-235B-A22B

#### v0.32.0rc1 · 2026.11.10（中文）

##### 文档

- 修正 Qwen3-30B-A3B 教程中的服务命令，改用有效的 --served-model-name 选项。 [#20874](https://github.com/vllm-project/vllm-ascend/issues/20874)

#### v0.26.0rc1 · 2026.09.03（中文）

##### 已知问题

- 在某些 A3 PD 混合 aclgraph 场景下，Qwen3-235B-A22B W8A8 和 Qwen3-235B W4A8 的性能可能低于基线。 [#15296](https://github.com/vllm-project/vllm-ascend/issues/15296)

#### v0.23.0 · 2026.08.16（中文）

##### 已知问题

- 据报告，Qwen3-30B-A3B 的浮点部署存在单批性能回退。 [#12337](https://github.com/vllm-project/vllm-ascend/issues/12337)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 已知问题

- 在报告的TP4全图配置中，Qwen3-30B-A3B浮点服务在批大小为1时可能出现1-2毫秒的TPOT回退。 [#12337](https://github.com/vllm-project/vllm-ascend/issues/12337)

#### v0.16.0rc1 · 2026.03.09（中文）

##### 功能特性

- Xlite Qwen3 MoE现在支持数据并行。 [#6715](https://github.com/vllm-project/vllm-ascend/issues/6715)

#### v0.13.0 · 2026.02.06（中文）

##### 已知问题

- Qwen3-235B 、 Qwen3-480B 在 prefill-decode 场景和 EP=32 场景下的性能未达到预期。我们将在下一个补丁版本中进行改进。

#### v0.14.0rc1 · 2026.01.26（中文）

##### 功能特性

- Xlite 后端现在支持 Qwen3 MoE。 [#5951](https://github.com/vllm-project/vllm-ascend/issues/5951)

#### v0.10.2rc1 · 2025.09.16（中文）

##### 其他

- 通过优化 rope 算子提升了 Qwen3 MoE 模型的性能。 [#2571](https://github.com/vllm-project/vllm-ascend/issues/2571)

#### v0.10.1rc1 · 2025.09.04（中文）

##### 核心

- Qwen3 MoE/Qwen2.5 现已支持 torchair 图。 [#2403](https://github.com/vllm-project/vllm-ascend/issues/2403)

#### v0.9.1 · 2025.09.03（中文）

##### 变更

- 为 Qwen3-moe 模型添加 EPLB 支持。 [#2000](https://github.com/vllm-project/vllm-ascend/issues/2000)

#### v0.9.1rc3 · 2025.08.22（中文）

##### 核心

- 修复 qwen3 moe 与 aclgraph 不兼容的问题 [#2478](https://github.com/vllm-project/vllm-ascend/issues/2478)

#### v0.10.0rc1 · 2025.08.07（中文）

##### 核心

- vLLM Ascend现已支持w8a8量化的Kimi-K2、Qwen3-Coder和GLM-4.5，请按照此 教程 尝试。 [#2162](https://github.com/vllm-project/vllm-ascend/issues/2162)

##### 其他

- 序列并行适用于 Qwen3 MoE。 [#2209](https://github.com/vllm-project/vllm-ascend/issues/2209)

##### 已知问题

- 在 Qwen3 MoE 中，SP 无法集成到 Aclgraph 中。 [#2246](https://github.com/vllm-project/vllm-ascend/issues/2246)

#### v0.9.1rc2 · 2025.08.04（中文）

##### 模型改进

- Qwen3 MoE 在图模式和 DP 方面的支持改进与问题修复： [#1940](https://github.com/vllm-project/vllm-ascend/issues/1940) [#2006](https://github.com/vllm-project/vllm-ascend/issues/2006) [#1832](https://github.com/vllm-project/vllm-ascend/issues/1832)

##### 已知问题

- 启用 ep 后，Qwen3 MoE 的 tp aclgraph 模式因 bincount 错误而失败 [#2226](https://github.com/vllm-project/vllm-ascend/issues/2226)

#### v0.9.2rc1 · 2025.07.11（中文）

##### 亮点

- aclgraph 模式现已支持 MoE 模型。目前仅对 Qwen3 MoE 进行了充分测试。 [#1381](https://github.com/vllm-project/vllm-ascend/issues/1381)

#### v0.7.3.post1 · 2025.05.29（中文）

##### 亮点

- 现已支持 Qwen3 和 Qwen3MOE。Qwen3 的性能和精度已得到充分验证。您现在即可尝试使用。推荐使用 MindIE Turbo 来提升 Qwen3 的性能。 [#903](https://github.com/vllm-project/vllm-ascend/issues/903) [#915](https://github.com/vllm-project/vllm-ascend/issues/915)

#### v0.8.4rc2 · 2025.04.29（中文）

##### 亮点

- 现已支持 Qwen3 和 Qwen3MOE。请参阅 官方文档 运行快速演示。 [#709](https://github.com/vllm-project/vllm-ascend/issues/709)

### Qwen3

#### v0.30.0.post2 · 2026.12.08（中文）

##### 文档

- 更新模型部署指南：GLM-5.3 950DT 池化以及 GLM-5.3-Flash A2 分离式预填充、SSD 卸载和拓扑字段；DeepSeek-V4.1-Flash A2 部署；DeepSeek-V4-Flash A2 DSpark 256K/1M 上下文和 shell 示例；DeepSeek-V4-Pro PD 会合地址；Kimi-K3 Model Runner V2 要求、混合/PD 配置和 1M 池化 PD；Kimi-K2.6 部署；Qwen3-Dense 部署锚点；Qwen3.5-397B-A17B；Qwen3.6-35B-A3B w8a8 dtype；移除过时的 DeepSeek-V4-Flash MTP 示例和 jemalloc 指导；以及 A5 容器设备列表更正。 [#23596](https://github.com/vllm-project/vllm-ascend/issues/23596) [#21279](https://github.com/vllm-project/vllm-ascend/issues/21279) [#20753](https://github.com/vllm-project/vllm-ascend/issues/20753) [#20284](https://github.com/vllm-project/vllm-ascend/issues/20284) [#20295](https://github.com/vllm-project/vllm-ascend/issues/20295) [#20293](https://github.com/vllm-project/vllm-ascend/issues/20293) [#20901](https://github.com/vllm-project/vllm-ascend/issues/20901) [#21222](https://github.com/vllm-project/vllm-ascend/issues/21222) [#20588](https://github.com/vllm-project/vllm-ascend/issues/20588) [#23301](https://github.com/vllm-project/vllm-ascend/issues/23301) [#20380](https://github.com/vllm-project/vllm-ascend/issues/20380) [#21422](https://github.com/vllm-project/vllm-ascend/issues/21422) [#20649](https://github.com/vllm-project/vllm-ascend/issues/20649) [#20306](https://github.com/vllm-project/vllm-ascend/issues/20306) [#21560](https://github.com/vllm-project/vllm-ascend/issues/21560) [#20267](https://github.com/vllm-project/vllm-ascend/issues/20267) [#20708](https://github.com/vllm-project/vllm-ascend/issues/20708) [#22080](https://github.com/vllm-project/vllm-ascend/issues/22080) [#20460](https://github.com/vllm-project/vllm-ascend/issues/20460)

#### v0.26.0rc1 · 2026.09.03（中文）

##### 亮点

- DeepSeek V4 DSpark ：重构了DSv4 DSpark投机解码，支持对齐的SP处理和Qwen3 DSpark的QuaRot权重支持。 [#11431](https://github.com/vllm-project/vllm-ascend/issues/11431) [#12662](https://github.com/vllm-project/vllm-ascend/issues/12662)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修复了310P Qwen3-Embedding和Qwen3-VL-Embedding运行失败的问题。 [#9854](https://github.com/vllm-project/vllm-ascend/issues/9854)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 稳定性与错误修复

- 修复了310P上Qwen3-Embedding和Qwen3-VL-Embedding运行失败问题。 [#9854](https://github.com/vllm-project/vllm-ascend/issues/9854)

#### v0.17.0rc1 · 2026.03.15（中文）

##### 其他

- 修复了使用LoRA运行Qwen3-Reranker-0.6B时的错误。 [#7156](https://github.com/vllm-project/vllm-ascend/issues/7156)

#### v0.11.0 · 2025.12.16（中文）

##### 已知问题

- DeepSeek 3/3.1 和 Qwen3 在 FULLDECODEONLY 图模式下无法正常工作。我们将在下个版本中修复。 [#4990](https://github.com/vllm-project/vllm-ascend/issues/4990)

#### v0.12.0rc1 · 2025.12.13（中文）

##### 已知问题

- DeepSeek 3/3.1 和 Qwen3 在 FULLDECODEONLY 图模式下无法正常工作。我们将在下一个版本中修复。 [#4990](https://github.com/vllm-project/vllm-ascend/issues/4990)

#### v0.11.0rc1 · 2025.11.10（中文）

##### 亮点

- 现已支持 W4A4 量化。 [#3427](https://github.com/vllm-project/vllm-ascend/issues/3427) 官方教程可在 singlenpuqwen3w4a4 查看。

##### 核心

- Qwen3和Deepseek V3系列模型的性能得到提升。

#### v0.10.2rc1 · 2025.09.16（中文）

##### 其他

- 新增了 Qwen3 Prefill-Decode 分离部署的官方文档。 [#2751](https://github.com/vllm-project/vllm-ascend/issues/2751)
- 通过 flashcommv1 提升了 Qwen3 dense 模型的性能。设置 VLLMASCENDENABLEDENSEOPTIMIZE=1 和 VLLMASCENDENABLEFLASHCOMM=1 即可启用。 [#2779](https://github.com/vllm-project/vllm-ascend/issues/2779)
- 通过预取特性提升了 Qwen3 dense 模型的性能。设置 VLLMASCENDENABLEPREFETCHMLP=1 即可启用。 [#2816](https://github.com/vllm-project/vllm-ascend/issues/2816)

#### v0.10.0rc1 · 2025.08.07（中文）

##### 其他

- 在自定义模型中使用 AddRmsNormQuant 算子优化 Qwen3 性能。 [#1806](https://github.com/vllm-project/vllm-ascend/issues/1806)

#### v0.9.1rc2 · 2025.08.04（中文）

##### 模型改进

- Qwen3 在 rmsnorm/rope/mlp 算子方面的性能优化： [#1545](https://github.com/vllm-project/vllm-ascend/issues/1545) [#1719](https://github.com/vllm-project/vllm-ascend/issues/1719) [#1726](https://github.com/vllm-project/vllm-ascend/issues/1726) [#1782](https://github.com/vllm-project/vllm-ascend/issues/1782) [#1745](https://github.com/vllm-project/vllm-ascend/issues/1745)

#### v0.9.2rc1 · 2025.07.11（中文）

##### 亮点

- Pooling 模型现已支持 V1 引擎。你可以使用 Qwen3 embedding 模型试一试 [#1359](https://github.com/vllm-project/vllm-ascend/issues/1359) 。

#### v0.7.3.post1 · 2025.05.29（中文）

##### 亮点

- 现已支持 Qwen3 和 Qwen3MOE。Qwen3 的性能和精度已得到充分验证。您现在即可尝试使用。推荐使用 MindIE Turbo 来提升 Qwen3 的性能。 [#903](https://github.com/vllm-project/vllm-ascend/issues/903) [#915](https://github.com/vllm-project/vllm-ascend/issues/915)

#### v0.8.4rc2 · 2025.04.29（中文）

##### 亮点

- 现已支持 Qwen3 和 Qwen3MOE。请参阅 官方文档 运行快速演示。 [#709](https://github.com/vllm-project/vllm-ascend/issues/709)

### Qwen2.5

#### v0.16.0rc1 · 2026.03.09（中文）

##### 其他

- 修复 Qwen2.5VL 精度问题。 [#6975](https://github.com/vllm-project/vllm-ascend/issues/6975)

#### v0.13.0 · 2026.02.06（中文）

##### 已知问题

- 由于 transformers 包的升级，某些模型的量化权重（例如 qwen2.5vl 、 gemma3 、 minimax ）可能无法正常工作。我们将在下一个补丁版本中修复。 [#6302](https://github.com/vllm-project/vllm-ascend/issues/6302)

#### v0.11.0rc3 · 2025.12.03（中文）

##### 其他

- 修复了 qwen2.5 vl 在高并发下运行时的功能错误。 [#4553](https://github.com/vllm-project/vllm-ascend/issues/4553)

#### v0.11.0rc1 · 2025.11.10（中文）

##### 已知问题

- qwen2.5 VL 的精度不太好。这是 CANN 导致的 bug，我们将尽快修复。

#### v0.10.2rc1 · 2025.09.16（中文）

##### 核心

- Qwen2.5 VL 现在支持量化。 [#2778](https://github.com/vllm-project/vllm-ascend/issues/2778)

#### v0.10.1rc1 · 2025.09.04（中文）

##### 核心

- Qwen3 MoE/Qwen2.5 现已支持 torchair 图。 [#2403](https://github.com/vllm-project/vllm-ascend/issues/2403)

#### v0.9.1rc2 · 2025.08.04（中文）

##### 模型改进

- 通过改进 mrope/padding 机制优化 Qwen2.5 VL： [#1261](https://github.com/vllm-project/vllm-ascend/issues/1261) [#1705](https://github.com/vllm-project/vllm-ascend/issues/1705) [#1929](https://github.com/vllm-project/vllm-ascend/issues/1929) [#2007](https://github.com/vllm-project/vllm-ascend/issues/2007)

#### v0.9.1rc1 · 2025.06.22（中文）

##### 实验性

- 此版本实验性支持 Atlas 300I 系列（功能测试已通过 Qwen2.5-7b-instruct/Qwen2.5-0.5b/Qwen3-0.6B/Qwen3-4B/Qwen3-8B）。 [#1333](https://github.com/vllm-project/vllm-ascend/issues/1333)

#### v0.9.0rc1 · 2025.06.09（中文）

##### 模型

- Qwen2.5 VL 现在支持 V1 引擎。 [#736](https://github.com/vllm-project/vllm-ascend/issues/736)

#### v0.7.3.post1 · 2025.05.29（中文）

##### 错误修复

- Qwen2.5-VL 现已支持 RLHF 场景。 [#928](https://github.com/vllm-project/vllm-ascend/issues/928)

##### 文档

- 更新了Qwen2.5和Qwen2.5-VL的基准测试文档。 [#792](https://github.com/vllm-project/vllm-ascend/issues/792)

#### v0.7.3 · 2025.05.08（中文）

##### 模型

- 提升了Qwen2 vl和Qwen2.5 vl的性能。 [#702](https://github.com/vllm-project/vllm-ascend/issues/702)

### Qwen2-VL

#### v0.7.3 · 2025.05.08（中文）

##### 模型

- 提升了Qwen2 vl和Qwen2.5 vl的性能。 [#702](https://github.com/vllm-project/vllm-ascend/issues/702)

#### v0.8.5rc1 · 2025.05.06（中文）

##### 亮点

- 优化 Qwen2 VL 和 Qwen 2.5 VL [#701](https://github.com/vllm-project/vllm-ascend/issues/701)

#### v0.7.3rc2 · 2025.03.29（中文）

##### 模型

- 通过优化patch嵌入（Conv3D）提升了Qwen2-vl的性能。 [#398](https://github.com/vllm-project/vllm-ascend/issues/398)

#### v0.7.3rc1 · 2025.03.14（中文）

##### 模型

- 提升了Qwen2-VL的性能。 [#241](https://github.com/vllm-project/vllm-ascend/issues/241)

## GLM

### GLM-5.2

#### v0.30.0 · 2026.10.29（中文）

##### 亮点

- GLM-5.3 ：为 GLM-5.3-Flash 启用稀疏 SFA C8（INT8 打包 KV cache），为 GLM-5.2 启用 indexer MXFP4，为 GLM-5.2/5.3 SFA 新增 TurboQuant 4-bit 潜在 KV cache（仅 A2/A3），修复 GLM MRV2 问题以及 GLM-5.2 DSpark 序列长度/每请求 FIA 边界，修复 GLM-5.3-Flash 小 slot 页膨胀问题，并为 GLM-5.3 回合移植始终开启的推理功能。 [#17115](https://github.com/vllm-project/vllm-ascend/issues/17115) [#17949](https://github.com/vllm-project/vllm-ascend/issues/17949) [#18060](https://github.com/vllm-project/vllm-ascend/issues/18060) [#17613](https://github.com/vllm-project/vllm-ascend/issues/17613) [#17571](https://github.com/vllm-project/vllm-ascend/issues/17571) [#17545](https://github.com/vllm-project/vllm-ascend/issues/17545) [#17876](https://github.com/vllm-project/vllm-ascend/issues/17876) †
- GLM-5.2 / DeepSeek V4 Flash 0731 / DeepSeek V4 Pro 0813 精度与性能 ：解决 GLM-5.2 DSpark 接受率回退问题以及 DeepSeek V4 Flash-0731 / Pro-0813 精度问题（推理强度对齐、routed SwiGLU 限制和前端行为），并跨层复用 DSV4 compressor 元数据以提升性能。 [#12262](https://github.com/vllm-project/vllm-ascend/issues/12262) [#13531](https://github.com/vllm-project/vllm-ascend/issues/13531) [#13993](https://github.com/vllm-project/vllm-ascend/issues/13993) [#14074](https://github.com/vllm-project/vllm-ascend/issues/14074) [#14397](https://github.com/vllm-project/vllm-ascend/issues/14397) [#14624](https://github.com/vllm-project/vllm-ascend/issues/14624) [#14994](https://github.com/vllm-project/vllm-ascend/issues/14994) †

#### v0.30.0rc1 · 2026.10.11（中文）

##### 亮点

- GLM-5.3 ：为 GLM-5.3-Flash 启用稀疏 SFA C8（INT8 打包 KV cache），为 GLM-5.2 启用 indexer MXFP4；修复 GLM MRV2 问题以及 GLM-5.2 DSpark 序列长度/每请求 FIA 边界问题；修复 GLM-5.3-Flash 小 slot 页面膨胀问题；回移植 GLM-5.3 的常开推理支持。 [#17115](https://github.com/vllm-project/vllm-ascend/issues/17115) [#17949](https://github.com/vllm-project/vllm-ascend/issues/17949) [#18060](https://github.com/vllm-project/vllm-ascend/issues/18060) [#17613](https://github.com/vllm-project/vllm-ascend/issues/17613) [#17571](https://github.com/vllm-project/vllm-ascend/issues/17571) [#17545](https://github.com/vllm-project/vllm-ascend/issues/17545) [#17876](https://github.com/vllm-project/vllm-ascend/issues/17876)

##### 功能特性

- 为 GLM-5.2 V2 新增支持 PP 和 DSpark 的稀疏 KV 卸载，并新增用于稀疏 KV 缓存卸载的融合量化 lightning indexer 管理算子。 [#17900](https://github.com/vllm-project/vllm-ascend/issues/17900) [#17444](https://github.com/vllm-project/vllm-ascend/issues/17444)

##### 文档

- 新增 DeepSeek V4.1 Flash A3 PD 部署指南，并记录了 DSV4-Flash/Pro 和 GLM-5.2 的 W4A4C8 量化方案。 [#17099](https://github.com/vllm-project/vllm-ascend/issues/17099) [#17226](https://github.com/vllm-project/vllm-ascend/issues/17226)

##### 稳定性与错误修复

- 修复 GLM MRV2 相关问题、GLM-5.2 DSpark 序列长度/每请求 FIA 边界，以及 GLM-5.3-Flash 小 slot 页膨胀问题。 [#17613](https://github.com/vllm-project/vllm-ascend/issues/17613) [#17571](https://github.com/vllm-project/vllm-ascend/issues/17571) [#17545](https://github.com/vllm-project/vllm-ascend/issues/17545)

#### v0.26.0rc1 · 2026.09.03（中文）

这是 vLLM Ascend v0.26.0 的首个候选发布版本，与上游 vLLM v0.26.0 对齐。该版本为模型受限版本，已完整验证的模型包括 Kimi K3、GLM-5.2、DeepSeek V4 Flash 0731、DeepSeek V4 Pro 0813。其他模型的可用性不作保证。完整测试报告请参见： v0.26.0rc1 测试结论 。请参考 官方文档 开始使用。

##### 亮点

- GLM-5.2 / DeepSeek V4 Flash 0731 / DeepSeek V4 Pro 0813精度和性能 ：解决了GLM-5.2 DSpark接受率回退和DeepSeek V4 Flash-0731 / Pro-0813精度问题（推理努力对齐、路由SwiGLU限制和前端行为），并跨层重用DSV4压缩器元数据以提升性能。 [#12262](https://github.com/vllm-project/vllm-ascend/issues/12262) [#13531](https://github.com/vllm-project/vllm-ascend/issues/13531) [#13993](https://github.com/vllm-project/vllm-ascend/issues/13993) [#14074](https://github.com/vllm-project/vllm-ascend/issues/14074) [#14397](https://github.com/vllm-project/vllm-ascend/issues/14397) [#14624](https://github.com/vllm-project/vllm-ascend/issues/14624) [#14994](https://github.com/vllm-project/vllm-ascend/issues/14994)

##### 文档

- 更新了DeepSeek-V4、GLM-5.2、Kimi-K2.x和Gemma4模型部署指南。 [#11525](https://github.com/vllm-project/vllm-ascend/issues/11525) [#11534](https://github.com/vllm-project/vllm-ascend/issues/11534) [#11055](https://github.com/vllm-project/vllm-ascend/issues/11055)

##### 稳定性与错误修复

- 修复了GLM-5.2 DSpark W8A8 eager模式接受问题。 [#12262](https://github.com/vllm-project/vllm-ascend/issues/12262)

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 模型与硬件覆盖 ：扩展了 GLM-5.2、GLM-4.7-Flash、Qwen3.5/Qwen3.6、Qwen3-ASR、Qwen3-Omni、Bailing MoE、Gemma4、Step3 和 MiniMax 2.x 模型在 A2、A3、昇腾950 与 Atlas 300I Duo 上的支持及部署指导。GLM-5.2 在 Atlas 800 A3 上支持最长 100 万 token 的长序列推理。 [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560) [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697) [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

##### 文档

- 更新了 Ascend 950 DeepSeek-V3.1/V3.2 和 GLM-5.2 的部署指南。 [#12937](https://github.com/vllm-project/vllm-ascend/issues/12937) † [#13043](https://github.com/vllm-project/vllm-ascend/issues/13043) †

##### 已知问题

- GLM-5.2 的 1M 上下文部署仅在 Atlas 800 A3 上完成验证；A2 系列未针对 1M 上下文进行验证。
- 对于使用稀疏 Flash Attention（SFA）的模型（包括 DeepSeek-V3.2、GLM-5.1 和 GLM-5.2）的 P/D 分离部署，必须在 prefiller 和 decoder 节点上同时启用 DCP，或同时禁用。DCP 配置不对称可能导致精度问题。 [#14322](https://github.com/vllm-project/vllm-ascend/issues/14322) †
- 在 v0.23.0 中，将 GLM-5.2 DCP 与稀疏 Flash Attention C8（ enablesparsesfac8 ）组合使用存在已知问题，包括性能下降，因此不建议使用。 [#14011](https://github.com/vllm-project/vllm-ascend/issues/14011) †
- 启用 enablesparsesfac8 的 GLM-5.2-W4A8C8 P/D 分离部署在多次重复运行中，GPQA 精度可能出现约 2-3 个百分点的波动。 [#14378](https://github.com/vllm-project/vllm-ascend/issues/14378)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 亮点

- 扩展模型支持 ：在 A2 和 A3 上增加了 GLM-5.2 支持，并为 Qwen3-ASR-1.7B、Qwen3.5 和 Qwen3.6 增加了 Ascend 310P 支持。 [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#10257](https://github.com/vllm-project/vllm-ascend/issues/10257) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

##### 文档

- 添加了 Kimi 2.6 和 GLM5.2 的文档。 [#9969](https://github.com/vllm-project/vllm-ascend/issues/9969) [#10544](https://github.com/vllm-project/vllm-ascend/issues/10544)

#### v0.22.1rc1 · 2026.06.30（中文）

##### 文档

- 添加了 Kimi 2.6 和 GLM5.2 的文档。 [#9969](https://github.com/vllm-project/vllm-ascend/issues/9969) [#10544](https://github.com/vllm-project/vllm-ascend/issues/10544)

### GLM-5.1

#### v0.34.0rc1 · 2026.12.03（中文）

##### 弃用与配置变更

- GLM-5.1

#### v0.30.0 · 2026.10.29（中文）

##### 文档

- 澄清 GLM-5 停止支持及 GLM-5.1 部署示例，修正昇腾 HDK 与镜像版本，移除 jemalloc 使用指导，并更新文档版本与翻译。 [#18553](https://github.com/vllm-project/vllm-ascend/issues/18553) [#18467](https://github.com/vllm-project/vllm-ascend/issues/18467) [#18380](https://github.com/vllm-project/vllm-ascend/issues/18380) [#18414](https://github.com/vllm-project/vllm-ascend/issues/18414) [#18681](https://github.com/vllm-project/vllm-ascend/issues/18681) [#18925](https://github.com/vllm-project/vllm-ascend/issues/18925) [#18563](https://github.com/vllm-project/vllm-ascend/issues/18563) [#18482](https://github.com/vllm-project/vllm-ascend/issues/18482) [#19018](https://github.com/vllm-project/vllm-ascend/issues/19018)

#### v0.26.0rc1 · 2026.09.03（中文）

##### 已知问题

- 受 CPU 绑核与负载均衡影响，GLM5.1-W4A4C8-mxfp4 在昇腾 950 上可能出现性能回退。 [#15268](https://github.com/vllm-project/vllm-ascend/issues/15268)

#### v0.23.0 · 2026.08.16（中文）

##### 稳定性与错误修复

- 修复了 GLM-5.1 IndexCache 权重加载问题，以及 GLM-4.7-Flash 在 MTP 与分层 Memcache 下首次请求出现的 IndexError 。 [#11363](https://github.com/vllm-project/vllm-ascend/issues/11363) [#11829](https://github.com/vllm-project/vllm-ascend/issues/11829)

##### 已知问题

- 对于使用稀疏 Flash Attention（SFA）的模型（包括 DeepSeek-V3.2、GLM-5.1 和 GLM-5.2）的 P/D 分离部署，必须在 prefiller 和 decoder 节点上同时启用 DCP，或同时禁用。DCP 配置不对称可能导致精度问题。 [#14322](https://github.com/vllm-project/vllm-ascend/issues/14322) †
- 由于评测过程中存在间歇性失败（包括容器崩溃、超时、依赖下载失败以及 agent 的不确定性），DeepSeek V4 Flash 和 GLM-5.1 的 SWE 基准测试结果可能有所波动。 [#14326](https://github.com/vllm-project/vllm-ascend/issues/14326)
- 在昇腾 950 单节点混合 P/D 部署中，对于未命中前缀缓存的 64k 输入/1k 输出负载，GLM-5.1 可能产生过高的 P/D 传输开销。 [#14328](https://github.com/vllm-project/vllm-ascend/issues/14328)
- 据报告，同时启用 sfac8 和 lic8 的 GLM-5.1 P/D 分离部署在 64k 输入/1k 输出负载上存在性能回退。 [#14329](https://github.com/vllm-project/vllm-ascend/issues/14329)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修复了GLM-5.1 IndexCache权重加载以及GLM-4.7-Flash在首次请求时使用MTP和逐层MemCache时出现的 IndexError 。 [#11363](https://github.com/vllm-project/vllm-ascend/issues/11363) [#11829](https://github.com/vllm-project/vllm-ascend/issues/11829)
- 修复了vLLM v0.21.0下GLM5.1-W8A8 MTP加载权重错误。 [#10317](https://github.com/vllm-project/vllm-ascend/issues/10317)

##### 已知问题

- 使用 CANN 9.0.0 时，GLM5.1 1P1D 四机部署在 140k 上下文性能测试期间可能挂起，启用 MC2 的 Kimi-K2.5 在单节点 A3 上可能遇到 OOM。 [#10963](https://github.com/vllm-project/vllm-ascend/issues/10963)
- GLM5/GLM5.1 W4A8 部署在某些高级配置下存在已知问题。CANN 9.0 配合 MC2 可能返回不准确的输出，FlashComm 可能在模型启动时失败，MTP 权重加载在 1P1D A3 部署中可能失败。 [#9395](https://github.com/vllm-project/vllm-ascend/issues/9395) [#9658](https://github.com/vllm-project/vllm-ascend/issues/9658) [#9655](https://github.com/vllm-project/vllm-ascend/issues/9655)
- 当专家并行与 FULL 图模式一起使用时，GLM-5.1 部署可能遇到 MoeDistributeDispatchV2 /NPU 图失败。已报告的规避方法是：在 FULL 图模式下禁用专家并行，或使用 PIECEWISE/eager 模式。 [#9503](https://github.com/vllm-project/vllm-ascend/issues/9503)
- 在长时间运行服务后，GLM-5.1 在 200k 长序列 1P1D agent 工作负载中可能挂起在 P 节点上， MoeDistributeDispatchV2 / aclnnMoeDistributeDispatchV4 报告 AICore 超时。 [#9958](https://github.com/vllm-project/vllm-ascend/issues/9958)

#### v0.22.1rc1 · 2026.06.30（中文）

##### 已知问题

- 使用 CANN 9.0.0 时，GLM5.1 1P1D 四机部署在 140K 上下文性能测试期间可能挂起，而启用 MC2 的 Kimi-K2.5 在单节点 A3 上可能遇到 OOM。 [#10963](https://github.com/vllm-project/vllm-ascend/issues/10963)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 稳定性与错误修复

- 修复了vLLM v0.21.0中GLM5.1-W8A8 MTP加载权重错误。 [#10317](https://github.com/vllm-project/vllm-ascend/issues/10317)

##### 已知问题

- GLM5/GLM5.1 W4A8 部署在某些高级配置中存在已知问题。CANN 9.0 搭配 MC2 可能返回不准确的输出，FlashComm 可能在模型启动时失败，MTP 权重加载在 1P1D A3 部署中可能失败。 [#9395](https://github.com/vllm-project/vllm-ascend/issues/9395) [#9658](https://github.com/vllm-project/vllm-ascend/issues/9658) [#9655](https://github.com/vllm-project/vllm-ascend/issues/9655)
- GLM-5.1 部署在同时使用专家并行和 FULL 图模式时，可能遇到 MoeDistributeDispatchV2 /NPU 图失败。已报告的解决方法是针对 FULL 图模式禁用专家并行，或使用 PIECEWISE/eager 模式。 [#9503](https://github.com/vllm-project/vllm-ascend/issues/9503)
- GLM-5.1 在长时间运行服务后，可能在 200K 长序列 1P1D agent 工作负载的 P 节点上挂起， MoeDistributeDispatchV2 / aclnnMoeDistributeDispatchV4 报告 AICore 超时。 [#9958](https://github.com/vllm-project/vllm-ascend/issues/9958)

#### v0.20.2rc1 · 2026.06.03（中文）

##### 已知问题

- GLM5/GLM5.1 W4A8 部署在某些高级配置下存在已知问题。 [#9395](https://github.com/vllm-project/vllm-ascend/issues/9395)
- GLM-5.1 在长时间运行服务后，在 200k 长序列 1P1D agent 工作负载的 P 节点上可能挂起， MoeDistributeDispatchV2 / aclnnMoeDistributeDispatchV4 报告 AICore 超时。 [#9958](https://github.com/vllm-project/vllm-ascend/issues/9958)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 文档

- GLM-5.1模型教程 ( [#8054](https://github.com/vllm-project/vllm-ascend/issues/8054) )

##### 已知问题

- 在单节点（非PD分离）场景下运行GLM-5/GLM-5.1模型时，可能出现错误结果或运行时错误。详情及解决方法请参见 [#8843](https://github.com/vllm-project/vllm-ascend/issues/8843) 。

### GLM-5

#### v0.30.0 · 2026.10.29（中文）

##### 文档

- 澄清 GLM-5 停止支持及 GLM-5.1 部署示例，修正昇腾 HDK 与镜像版本，移除 jemalloc 使用指导，并更新文档版本与翻译。 [#18553](https://github.com/vllm-project/vllm-ascend/issues/18553) [#18467](https://github.com/vllm-project/vllm-ascend/issues/18467) [#18380](https://github.com/vllm-project/vllm-ascend/issues/18380) [#18414](https://github.com/vllm-project/vllm-ascend/issues/18414) [#18681](https://github.com/vllm-project/vllm-ascend/issues/18681) [#18925](https://github.com/vllm-project/vllm-ascend/issues/18925) [#18563](https://github.com/vllm-project/vllm-ascend/issues/18563) [#18482](https://github.com/vllm-project/vllm-ascend/issues/18482) [#19018](https://github.com/vllm-project/vllm-ascend/issues/19018)

#### v0.23.0.post1 · 2026.09.21（中文）

##### 其他

- 整合了安装指南、GLM-5/5.2 部署说明、PD 和 310P 注意事项、发布元数据、导航标题、英文注释和中文翻译。 [#15449](https://github.com/vllm-project/vllm-ascend/issues/15449) [#14242](https://github.com/vllm-project/vllm-ascend/issues/14242) [#14338](https://github.com/vllm-project/vllm-ascend/issues/14338) [#14634](https://github.com/vllm-project/vllm-ascend/issues/14634) [#14698](https://github.com/vllm-project/vllm-ascend/issues/14698) [#14713](https://github.com/vllm-project/vllm-ascend/issues/14713) [#14906](https://github.com/vllm-project/vllm-ascend/issues/14906) [#15998](https://github.com/vllm-project/vllm-ascend/issues/15998) [#16106](https://github.com/vllm-project/vllm-ascend/issues/16106) [#14382](https://github.com/vllm-project/vllm-ascend/issues/14382) [#14387](https://github.com/vllm-project/vllm-ascend/issues/14387) [#14436](https://github.com/vllm-project/vllm-ascend/issues/14436) [#14579](https://github.com/vllm-project/vllm-ascend/issues/14579) [#14684](https://github.com/vllm-project/vllm-ascend/issues/14684) [#15534](https://github.com/vllm-project/vllm-ascend/issues/15534) [#16202](https://github.com/vllm-project/vllm-ascend/issues/16202)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 文档

- 为 DeepSeek V3.2 和 GLM5 添加了 DSA-CP 配置文档。 [#9910](https://github.com/vllm-project/vllm-ascend/issues/9910)

##### 已知问题

- GLM5/GLM5.1 W4A8 部署在某些高级配置下存在已知问题。CANN 9.0 配合 MC2 可能返回不准确的输出，FlashComm 可能在模型启动时失败，MTP 权重加载在 1P1D A3 部署中可能失败。 [#9395](https://github.com/vllm-project/vllm-ascend/issues/9395) [#9658](https://github.com/vllm-project/vllm-ascend/issues/9658) [#9655](https://github.com/vllm-project/vllm-ascend/issues/9655)
- 当 MTP3 与 FlashComm 一起使用时，GLM5 W4A8 部署的投机解码接受率可能显著降低。 [#9803](https://github.com/vllm-project/vllm-ascend/issues/9803)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 文档

- 新增了 DeepSeek V3.2 和 GLM5 的 DSA-CP 配置文档。 [#9910](https://github.com/vllm-project/vllm-ascend/issues/9910)

##### 已知问题

- GLM5/GLM5.1 W4A8 部署在某些高级配置中存在已知问题。CANN 9.0 搭配 MC2 可能返回不准确的输出，FlashComm 可能在模型启动时失败，MTP 权重加载在 1P1D A3 部署中可能失败。 [#9395](https://github.com/vllm-project/vllm-ascend/issues/9395) [#9658](https://github.com/vllm-project/vllm-ascend/issues/9658) [#9655](https://github.com/vllm-project/vllm-ascend/issues/9655)
- GLM5 W4A8 部署在同时使用 MTP3 和 FlashComm 时，推测解码接受率可能显著降低。 [#9803](https://github.com/vllm-project/vllm-ascend/issues/9803)

#### v0.20.2rc1 · 2026.06.03（中文）

##### 文档

- 新增了DeepSeek V3.2和GLM5的 enabledsacp 附加配置选项文档。 [#9910](https://github.com/vllm-project/vllm-ascend/issues/9910)

##### 已知问题

- GLM5/GLM5.1 W4A8 部署在某些高级配置下存在已知问题。 [#9395](https://github.com/vllm-project/vllm-ascend/issues/9395)
- GLM5 W4A8 部署在将 MTP3 与 FlashComm 一起使用时，推测解码接受率可能显著降低。 [#9803](https://github.com/vllm-project/vllm-ascend/issues/9803)

#### v0.18.0 · 2026.04.30（中文）

##### 亮点

- GLM5支持 ：[实验性]无需任何代码修改即可支持GLM5模型！

##### 性能

- DeepSeek-V3.2/GLM5性能 : 性能优化，支持W8A8C8量化，并优化KV缓存使用。@yydyzr @ZYang6263 @rjg-lyh @Nagisa125 [#7029](https://github.com/vllm-project/vllm-ascend/issues/7029) [#6610](https://github.com/vllm-project/vllm-ascend/issues/6610)

##### 文档

- 更新了 GLM5 的部署和支持文档，包括参数说明、最佳实践和常见问题解答。 [#7963](https://github.com/vllm-project/vllm-ascend/issues/7963) [#7909](https://github.com/vllm-project/vllm-ascend/issues/7909)

##### 已知问题

- 当通过 PD 架构分别部署 GLM-5 和 DeepSeek V3.2 时，存在概率性输出为空或乱码的问题。 [#8853](https://github.com/vllm-project/vllm-ascend/issues/8853)
- 对于 PD 分离下的 GLM 5/5.1，当 D 节点采用 TP16 DP2 并行配置时，GPQA 精度未达到标准。 [#8844](https://github.com/vllm-project/vllm-ascend/issues/8844)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 文档

- 包含参数和常见问题的GLM5文档 ( [#7958](https://github.com/vllm-project/vllm-ascend/issues/7958) , [#7850](https://github.com/vllm-project/vllm-ascend/issues/7850) )

##### 其他

- 修复GLM-5使用flashcomm1时w8a8static中quantbias缺失的问题（ [#8220](https://github.com/vllm-project/vllm-ascend/issues/8220) ）

##### 已知问题

- 在单节点（非PD分离）场景下运行GLM-5/GLM-5.1模型时，可能出现错误结果或运行时错误。详情及解决方法请参见 [#8843](https://github.com/vllm-project/vllm-ascend/issues/8843) 。

#### v0.17.0rc1 · 2026.03.15（中文）

##### 其他

- 修复了由旋转量化MTP权重引起的GLM5-W8A8精度问题。 [#7139](https://github.com/vllm-project/vllm-ascend/issues/7139)

##### 已知问题

- GLM5需要transformers==5.2.0，此问题将由 vllm-project/vllm[#30566](https://github.com/vllm-project/vllm-ascend/issues/30566) 解决，不会包含在v0.17.0中。
- GLM5在2节点PD混合部署场景中存在一个问题，当并发数超过8时，推理可能会挂起（已在PR [#7235](https://github.com/vllm-project/vllm-ascend/issues/7235) [#7290](https://github.com/vllm-project/vllm-ascend/issues/7290) 中修复）。

#### v0.16.0rc1 · 2026.03.09（中文）

##### 亮点

- 通过参数化硬编码的MLA维度，现已支持GLM5-W8A8量化。 [#6902](https://github.com/vllm-project/vllm-ascend/issues/6902)

##### 其他

- 修复 GLM5 模型的 mulsadd 融合。 [#6928](https://github.com/vllm-project/vllm-ascend/issues/6928)

#### v0.15.0rc1 · 2026.02.27（中文）

##### 文档

- 增加了 GLM5 教程文档。 [#6709](https://github.com/vllm-project/vllm-ascend/issues/6709) [#6717](https://github.com/vllm-project/vllm-ascend/issues/6717)

### GLM-4.7

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 模型与硬件覆盖 ：扩展了 GLM-5.2、GLM-4.7-Flash、Qwen3.5/Qwen3.6、Qwen3-ASR、Qwen3-Omni、Bailing MoE、Gemma4、Step3 和 MiniMax 2.x 模型在 A2、A3、昇腾950 与 Atlas 300I Duo 上的支持及部署指导。GLM-5.2 在 Atlas 800 A3 上支持最长 100 万 token 的长序列推理。 [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560) [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697) [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

##### 稳定性与错误修复

- 修复了 GLM-5.1 IndexCache 权重加载问题，以及 GLM-4.7-Flash 在 MTP 与分层 Memcache 下首次请求出现的 IndexError 。 [#11363](https://github.com/vllm-project/vllm-ascend/issues/11363) [#11829](https://github.com/vllm-project/vllm-ascend/issues/11829)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修复了GLM-5.1 IndexCache权重加载以及GLM-4.7-Flash在首次请求时使用MTP和逐层MemCache时出现的 IndexError 。 [#11363](https://github.com/vllm-project/vllm-ascend/issues/11363) [#11829](https://github.com/vllm-project/vllm-ascend/issues/11829)

##### 功能特性

- 新增 GLM4.7-Flash 模型支持，并适配 Flash Attention 后端。 [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 功能特性

- 增加了对 GLM4.7-Flash 模型的支持，使用 Flash Attention 后端。 [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560)

#### v0.20.2rc1 · 2026.06.03（中文）

##### 亮点

- Ascend 950 产品与 XLite 量化扩展 ：为 Ascend 950 产品添加了带行并行的 MXFP4 flatquant，并将 XLite 支持扩展到 GLM-4.7 W8A8 量化。 [#9391](https://github.com/vllm-project/vllm-ascend/issues/9391) [#9415](https://github.com/vllm-project/vllm-ascend/issues/9415)

#### v0.18.0 · 2026.04.30（中文）

##### 性能

- GLM4.7-Flash性能 : 为GLM4.7-Flash添加W8A8量化支持。@aipaes [#6492](https://github.com/vllm-project/vllm-ascend/issues/6492)

##### 文档

- 刷新了 Kimi-K2.5、GLM-4.7、DeepSeek-V3.2、MiniMax-M2.5 的部署和模型文档以及 PD 分离指南。 [#7371](https://github.com/vllm-project/vllm-ascend/issues/7371) [#7403](https://github.com/vllm-project/vllm-ascend/issues/7403) [#7292](https://github.com/vllm-project/vllm-ascend/issues/7292) [#7296](https://github.com/vllm-project/vllm-ascend/issues/7296) [#7300](https://github.com/vllm-project/vllm-ascend/issues/7300)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 功能特性

- GLM4.7 C8支持 ：支持GLM4.7的C8（INT8 KV缓存）场景（ [#8174](https://github.com/vllm-project/vllm-ascend/issues/8174) ）
- XLite GLM-4.7支持（ [#7935](https://github.com/vllm-project/vllm-ascend/issues/7935) ）

##### 文档

- GLM4.7文档更新 ( [#8450](https://github.com/vllm-project/vllm-ascend/issues/8450) )

#### v0.18.0rc1 · 2026.04.01（中文）

##### 文档

- 刷新了Kimi-K2.5、GLM-4.7、DeepSeek-V3.2、MiniMax-M2.5的部署和模型文档，以及PD分离指南。 [#7371](https://github.com/vllm-project/vllm-ascend/issues/7371) [#7403](https://github.com/vllm-project/vllm-ascend/issues/7403) [#7292](https://github.com/vllm-project/vllm-ascend/issues/7292) [#7296](https://github.com/vllm-project/vllm-ascend/issues/7296) [#7300](https://github.com/vllm-project/vllm-ascend/issues/7300)

#### v0.15.0rc1 · 2026.02.27（中文）

##### 功能特性

- GLM4.7-Flash W8A8 量化 ：为 GLM4.7-Flash 添加了 W8A8 量化支持。 [#6492](https://github.com/vllm-project/vllm-ascend/issues/6492)

### GLM-4

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修补了GLM47内联零参数流式工具调用。 [#9901](https://github.com/vllm-project/vllm-ascend/issues/9901)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 稳定性与错误修复

- 修补GLM47内联零参数流式工具调用。 [#9901](https://github.com/vllm-project/vllm-ascend/issues/9901)

#### v0.16.0rc1 · 2026.03.09（中文）

##### 文档

- 新增了 GLM4.x 多节点部署教程。 [#6872](https://github.com/vllm-project/vllm-ascend/issues/6872)

##### 其他

- 修复 GLM4.6V 中的量化配置支持。 [#7062](https://github.com/vllm-project/vllm-ascend/issues/7062)

#### v0.13.0 · 2026.02.06（中文）

##### 其他

- GLM4.6 MTP ：GLM4.6 现在支持全图 MTP。 [#5460](https://github.com/vllm-project/vllm-ascend/issues/5460)

#### v0.13.0rc2 · 2026.01.24（中文）

##### 其他

- GLM4.6支持带全图的mtp [#5460](https://github.com/vllm-project/vllm-ascend/issues/5460)

#### v0.10.1rc1 · 2025.09.04（中文）

##### 其他

- 修复了 rope dim 与 head dim 不相等（例如 GLM4.5）的模型上的精度问题。 [#2601](https://github.com/vllm-project/vllm-ascend/issues/2601)

#### v0.10.0rc1 · 2025.08.07（中文）

##### 核心

- vLLM Ascend现已支持w8a8量化的Kimi-K2、Qwen3-Coder和GLM-4.5，请按照此 教程 尝试。 [#2162](https://github.com/vllm-project/vllm-ascend/issues/2162)

## Kimi

### Kimi K3

#### v0.30.0.post2 · 2026.12.08（中文）

##### 功能特性

- 在昇腾上支持原生打包的 MXFP4 权重，无需量化覆盖：仅权重的 mxfp4-pack-quantized 检查点（group size 为 32，无激活量化方案）现在使用现有的 W4A8 MXFP 后端，并采用动态 MXFP8 激活，其中包含原生的 Kimi-K3 检查点。 [#22429](https://github.com/vllm-project/vllm-ascend/issues/22429) [#22780](https://github.com/vllm-project/vllm-ascend/issues/22780)

##### 文档

- 更新模型部署指南：GLM-5.3 950DT 池化以及 GLM-5.3-Flash A2 分离式预填充、SSD 卸载和拓扑字段；DeepSeek-V4.1-Flash A2 部署；DeepSeek-V4-Flash A2 DSpark 256K/1M 上下文和 shell 示例；DeepSeek-V4-Pro PD 会合地址；Kimi-K3 Model Runner V2 要求、混合/PD 配置和 1M 池化 PD；Kimi-K2.6 部署；Qwen3-Dense 部署锚点；Qwen3.5-397B-A17B；Qwen3.6-35B-A3B w8a8 dtype；移除过时的 DeepSeek-V4-Flash MTP 示例和 jemalloc 指导；以及 A5 容器设备列表更正。 [#23596](https://github.com/vllm-project/vllm-ascend/issues/23596) [#21279](https://github.com/vllm-project/vllm-ascend/issues/21279) [#20753](https://github.com/vllm-project/vllm-ascend/issues/20753) [#20284](https://github.com/vllm-project/vllm-ascend/issues/20284) [#20295](https://github.com/vllm-project/vllm-ascend/issues/20295) [#20293](https://github.com/vllm-project/vllm-ascend/issues/20293) [#20901](https://github.com/vllm-project/vllm-ascend/issues/20901) [#21222](https://github.com/vllm-project/vllm-ascend/issues/21222) [#20588](https://github.com/vllm-project/vllm-ascend/issues/20588) [#23301](https://github.com/vllm-project/vllm-ascend/issues/23301) [#20380](https://github.com/vllm-project/vllm-ascend/issues/20380) [#21422](https://github.com/vllm-project/vllm-ascend/issues/21422) [#20649](https://github.com/vllm-project/vllm-ascend/issues/20649) [#20306](https://github.com/vllm-project/vllm-ascend/issues/20306) [#21560](https://github.com/vllm-project/vllm-ascend/issues/21560) [#20267](https://github.com/vllm-project/vllm-ascend/issues/20267) [#20708](https://github.com/vllm-project/vllm-ascend/issues/20708) [#22080](https://github.com/vllm-project/vllm-ascend/issues/22080) [#20460](https://github.com/vllm-project/vllm-ascend/issues/20460)

#### v0.34.0rc1 · 2026.12.03（中文）

这是 vLLM Ascend v0.34.0 的首个候选版本，与上游 vLLM v0.34.0 保持一致。这个以模型为核心的版本为 A2、A3 和 Ascend 950DT系列产品上的 DeepSeek-V4.1-Flash 带来了性能和推理服务改进，并新增了对 A3 和 Ascend 950DT系列产品上 Kimi-K3.1-Pro 的支持。它还改进了上下文并行、投机解码、量化通信以及 KV Cache Pool 的可靠性。请按照 官方文档 开始使用。

##### 亮点

- Kimi-K3.1-Pro： 新增对 Kimi-K3.1-Pro 的支持，在 A3 上支持 W4A8、在 950DT 上支持 W4A8-MXFP，可实现 DSpark 投机解码、最高 100 万 token 的 P/D 服务以及 KV Cache Pool。细粒度投影与共享专家 TP（ --additional-config 中的 finegrainedtpconfig ，参见 细粒度 TP ）在 TP=1 的解码节点上跨 DP rank 对选定权重进行分片，大幅降低单 NPU 权重内存，并提升 950DT EP64 高并发解码吞吐（+18.9%）、降低 TPOT（512 并发下相比 DCP8 降低 21.0%）。PCP 短 Prefill 与 MegaMoE 缓冲区优化在 950DT PCP8/DCP8 负载下每个 NPU 节省约 7.68 GiB，从而扩大 batch 容量并改善 TTFT，同时还支持 PCP/DCP 组合、950DT C8 QuantFlashMLA 以及面向 DSpark 的 DFlash2 MLA draft。 [#20878](https://github.com/vllm-project/vllm-ascend/issues/20878) [#22181](https://github.com/vllm-project/vllm-ascend/issues/22181) [#22115](https://github.com/vllm-project/vllm-ascend/issues/22115) [#21675](https://github.com/vllm-project/vllm-ascend/issues/21675) [#22983](https://github.com/vllm-project/vllm-ascend/issues/22983) [#21624](https://github.com/vllm-project/vllm-ascend/issues/21624)
- 模型配方： 随本次发布在 vLLM Recipes 上发布了 DeepSeek-V4.1-Flash 和 Kimi-K3.1-Pro 的官方部署配方，提供经过验证的启动命令和调优后的硬件配置，以便更快速地开箱部署。

##### 功能特性

- 扩展 Kimi MLA DSpark 投机解码，支持 PCP 与 DCP 组合执行、A3 设备侧 MLA tiling 以及 DFlash2 MLA draft 权重。将细粒度张量并行扩展至 Kimi-K3.1 的投影权重与共享专家权重（ finegrainedtpconfig 下的 qkviprojtensorparallelsize 、 gprojtensorparallelsize 和 sharedexperttensorparallelsize ；参见 细粒度 TP ），以降低单设备权重内存占用；并为 950DT 上的 C8 DSpark draft 新增 QuantFlashMLA 解码。 [#22181](https://github.com/vllm-project/vllm-ascend/issues/22181) [#23221](https://github.com/vllm-project/vllm-ascend/issues/23221) [#21675](https://github.com/vllm-project/vllm-ascend/issues/21675) [#21624](https://github.com/vllm-project/vllm-ascend/issues/21624) [#22115](https://github.com/vllm-project/vllm-ascend/issues/22115)

##### 性能

- Kimi-K3.1-Pro: 减少了 PCP 短 prefill 的副本复制和 MegaMoE 缓冲区预留，从而提升 950DT PCP8/DCP8 负载下的 prefill 内存效率、TTFT 与吞吐量，并将图像 patch 归一化迁移到 NPU 上执行，加快多模态预处理速度。借助细粒度 TP（ finegrainedtpconfig ，参见 细粒度 TP ）提升了高并发 decode 的吞吐与延迟表现；在 950DT 上启用了异步 FlashMLA decode，并在 A3 上为兼容的 DSpark draft 启用了设备侧 MLA tiling；融合了 C8 QuantFlashMLA draft 预处理与 A3 W4A8 MoE SiTU 量化；移除了冗余的 decode 算子计算；并加速了 950DT KDA RecoverSSM（ --use-replayssm ）的状态提交。 [#22983](https://github.com/vllm-project/vllm-ascend/issues/22983) [#21601](https://github.com/vllm-project/vllm-ascend/issues/21601) [#21624](https://github.com/vllm-project/vllm-ascend/issues/21624) [#21542](https://github.com/vllm-project/vllm-ascend/issues/21542) [#23221](https://github.com/vllm-project/vllm-ascend/issues/23221) [#23015](https://github.com/vllm-project/vllm-ascend/issues/23015) [#21885](https://github.com/vllm-project/vllm-ascend/issues/21885) [#22346](https://github.com/vllm-project/vllm-ascend/issues/22346) [#22516](https://github.com/vllm-project/vllm-ascend/issues/22516)

##### 文档

- 新增 Kimi-K3.1-Pro 部署指南，并修正 Kimi-K3.1-Pro 图像输入配置、DSpark 术语及 KV Cache Pool 容量描述。 [#20988](https://github.com/vllm-project/vllm-ascend/issues/20988) [#20878](https://github.com/vllm-project/vllm-ascend/issues/20878) [#22733](https://github.com/vllm-project/vllm-ascend/issues/22733)

##### 稳定性与错误修复

- 修复了 Kimi-K3.1-Pro 在使用 DSpark 和逐层 AscendStore 池化时的外部前缀缓存未命中问题、收缩 batch 下 QuantFlashMLA 图重放的失败问题、共享 embedding 的 draft 缺失最后阶段输入 embedding 的问题，以及混合精度 MLA 输出门控加载的问题。 [#22855](https://github.com/vllm-project/vllm-ascend/issues/22855) [#23015](https://github.com/vllm-project/vllm-ascend/issues/23015) [#21675](https://github.com/vllm-project/vllm-ascend/issues/21675) [#21387](https://github.com/vllm-project/vllm-ascend/issues/21387)

#### v0.32.0rc1 · 2026.11.10（中文）

##### 文档

- 修正 Kimi K3 混合部署与 P/D 部署配置，包括显式选择 Model Runner V2 以及 Ascend 950DT 显存利用率设置。 [#20379](https://github.com/vllm-project/vllm-ascend/issues/20379)

#### v0.30.0 · 2026.10.29（中文）

这是 vLLM Ascend v0.30.0 的稳定版本，基于 v0.29 发布线构建，并通过 main2main 流水线与上游 vLLM v0.30.0 对齐。在 v0.30.0rc1 的基础上，本版本集成了 FlashMLA decode 与 DCP 和 DSpark 的配合，扩展了 KV Pool 分层池化和 PCP 投机解码，针对新的量化格式增强了 EPLB 的健壮性，并修复了 RC 周期内报告的 attention、MoE、KV transfer 和 Model Runner V2 执行方面的稳定性问题。本版本仍聚焦于旗舰模型： DeepSeek V4.1 、 GLM-5.3 、 GLM-5.3-Flash 、 Qwen3.8-27B 、 DeepSeek V4-Flash/Pro 、 Kimi K3 。超出 v0.30.0 声明范围的模型或硬件组合不属于本版本的发布承诺。请参阅 官方文档 开始使用。

##### 亮点

- 昇腾上的 Kimi K3 ：新增端到端 Kimi K3 支持，包括 MLA DSpark 投机解码、昇腾 950 上的 no-RoPE MLAPO、融合 QKV 投影、融合 norm gate 和注意力残差、EPLB、MegaMoE 以及 projector rotation。 [#12950](https://github.com/vllm-project/vllm-ascend/issues/12950) [#13277](https://github.com/vllm-project/vllm-ascend/issues/13277) [#13507](https://github.com/vllm-project/vllm-ascend/issues/13507) [#13989](https://github.com/vllm-project/vllm-ascend/issues/13989) [#13509](https://github.com/vllm-project/vllm-ascend/issues/13509) [#14231](https://github.com/vllm-project/vllm-ascend/issues/14231) †
- MoE ：回合移植 Kimi K3 MegaMoE 路由维度，为 DeepSeek-V4 FP8 KV 路径集成 mixedquantsparseflashmla 算子，融合共享 W8A8 MXFP 激活量化，并使用带 FP32 累加的 BF16 router GEMM。 [#18976](https://github.com/vllm-project/vllm-ascend/issues/18976) [#18808](https://github.com/vllm-project/vllm-ascend/issues/18808) [#18678](https://github.com/vllm-project/vllm-ascend/issues/18678) [#18820](https://github.com/vllm-project/vllm-ascend/issues/18820)
- EPLB ：在 A5 上支持 Kimi K3 及其 MTP draft 模型和 w8a8mxfp8，并加固 staging-buffer fencing、HIXL 注册范围和专家权重更新。 [#18261](https://github.com/vllm-project/vllm-ascend/issues/18261) [#18436](https://github.com/vllm-project/vllm-ascend/issues/18436) [#19098](https://github.com/vllm-project/vllm-ascend/issues/19098) [#18415](https://github.com/vllm-project/vllm-ascend/issues/18415) [#18458](https://github.com/vllm-project/vllm-ascend/issues/18458) [#18564](https://github.com/vllm-project/vllm-ascend/issues/18564)

##### 功能特性

- 为 GLM-5.3-Flash 回合移植 Kimi K3 MegaMoE 路由维度和 CANN pooled indexing。 [#18976](https://github.com/vllm-project/vllm-ascend/issues/18976) [#18289](https://github.com/vllm-project/vllm-ascend/issues/18289)
- 支持 Kimi K3 及其 MTP draft 模型的 EPLB，并在 A5 上支持 w8a8mxfp8 EPLB。 [#18261](https://github.com/vllm-project/vllm-ascend/issues/18261) [#18436](https://github.com/vllm-project/vllm-ascend/issues/18436)

##### 文档

- 更新模型部署指南：GLM-5.3 与 GLM-5.3-Flash 部署/评估及 A2 PD 配置、DeepSeek-V4.1-Flash A2 PD 与 KV Cache Pool、DeepSeek V4 TurboQuant 服务选项与 KV cache 选项、MiniMax-M3 部署、调优及 1M PD 部署、Kimi-K3 指南迁移、Gemma4 量化部署，以及 SigLIP2 教程路径。 [#18275](https://github.com/vllm-project/vllm-ascend/issues/18275) [#18358](https://github.com/vllm-project/vllm-ascend/issues/18358) [#18829](https://github.com/vllm-project/vllm-ascend/issues/18829) [#18880](https://github.com/vllm-project/vllm-ascend/issues/18880) [#18588](https://github.com/vllm-project/vllm-ascend/issues/18588) [#18530](https://github.com/vllm-project/vllm-ascend/issues/18530) [#18430](https://github.com/vllm-project/vllm-ascend/issues/18430) [#18661](https://github.com/vllm-project/vllm-ascend/issues/18661) [#18574](https://github.com/vllm-project/vllm-ascend/issues/18574) [#18581](https://github.com/vllm-project/vllm-ascend/issues/18581) [#18453](https://github.com/vllm-project/vllm-ascend/issues/18453) [#19121](https://github.com/vllm-project/vllm-ascend/issues/19121) [#18463](https://github.com/vllm-project/vllm-ascend/issues/18463) [#18835](https://github.com/vllm-project/vllm-ascend/issues/18835) [#18690](https://github.com/vllm-project/vllm-ascend/issues/18690) [#18480](https://github.com/vllm-project/vllm-ascend/issues/18480)

##### 稳定性与错误修复

- 修复投机解码与模型：恢复残差重采样的独立 RNG，修复 PP MTP token 校验 API 兼容性，重新同步 DP 以避免自适应验证中不合理的填充，回移植 Kimi A5 draft KV 缓存与 FP8 MLA 输出修复，在 Kimi 中对 eager MXFP8 投影使用分组 matmul，保留 Kimi K3 draft checkpoint LM head，为 MiniMax-M3 跳过 Eagle3 PP aux patch，在 vLLM 的真实模块上修补 MiniMax-M3 融合 all-reduce norm，将 MiniMax-M3 稀疏 attention 保持在分段图之外，使 GLM-5.3-Flash 视频占位符时间戳与像素路径帧采样对齐，使 KDA 回退编译启动与 Triton 签名匹配，并防护 DeepSeek 缓冲区变更。 [#18658](https://github.com/vllm-project/vllm-ascend/issues/18658) [#18629](https://github.com/vllm-project/vllm-ascend/issues/18629) [#18250](https://github.com/vllm-project/vllm-ascend/issues/18250) [#18897](https://github.com/vllm-project/vllm-ascend/issues/18897) [#18756](https://github.com/vllm-project/vllm-ascend/issues/18756) [#19066](https://github.com/vllm-project/vllm-ascend/issues/19066) [#18370](https://github.com/vllm-project/vllm-ascend/issues/18370) [#18548](https://github.com/vllm-project/vllm-ascend/issues/18548) [#18979](https://github.com/vllm-project/vllm-ascend/issues/18979) [#18866](https://github.com/vllm-project/vllm-ascend/issues/18866) [#18840](https://github.com/vllm-project/vllm-ascend/issues/18840) [#18429](https://github.com/vllm-project/vllm-ascend/issues/18429)

#### v0.26.0rc1 · 2026.09.03（中文）

这是 vLLM Ascend v0.26.0 的首个候选发布版本，与上游 vLLM v0.26.0 对齐。该版本为模型受限版本，已完整验证的模型包括 Kimi K3、GLM-5.2、DeepSeek V4 Flash 0731、DeepSeek V4 Pro 0813。其他模型的可用性不作保证。完整测试报告请参见： v0.26.0rc1 测试结论 。请参考 官方文档 开始使用。

##### 亮点

- Ascend上的Kimi K3 ：新增端到端Kimi K3支持，包括MLA DSpark投机解码、Ascend 950上的无RoPE MLAPO、融合QKV投影、融合归一化门控和注意力残差，以及投影器旋转。 [#12950](https://github.com/vllm-project/vllm-ascend/issues/12950) [#13277](https://github.com/vllm-project/vllm-ascend/issues/13277) [#13507](https://github.com/vllm-project/vllm-ascend/issues/13507) [#13989](https://github.com/vllm-project/vllm-ascend/issues/13989) [#13509](https://github.com/vllm-project/vllm-ascend/issues/13509) [#14231](https://github.com/vllm-project/vllm-ascend/issues/14231)

##### 文档

- 添加了Ascend上的Kimi-K3部署指南。 [#14125](https://github.com/vllm-project/vllm-ascend/issues/14125)

##### 已知问题

- Kimi K3 DSpark 投机解码在长输入序列下的草稿接受率较低，导致预期的性能收益下降。 [#15237](https://github.com/vllm-project/vllm-ascend/issues/15237)

### Kimi K2

#### v0.30.0.post2 · 2026.12.08（中文）

##### 文档

- 更新模型部署指南：GLM-5.3 950DT 池化以及 GLM-5.3-Flash A2 分离式预填充、SSD 卸载和拓扑字段；DeepSeek-V4.1-Flash A2 部署；DeepSeek-V4-Flash A2 DSpark 256K/1M 上下文和 shell 示例；DeepSeek-V4-Pro PD 会合地址；Kimi-K3 Model Runner V2 要求、混合/PD 配置和 1M 池化 PD；Kimi-K2.6 部署；Qwen3-Dense 部署锚点；Qwen3.5-397B-A17B；Qwen3.6-35B-A3B w8a8 dtype；移除过时的 DeepSeek-V4-Flash MTP 示例和 jemalloc 指导；以及 A5 容器设备列表更正。 [#23596](https://github.com/vllm-project/vllm-ascend/issues/23596) [#21279](https://github.com/vllm-project/vllm-ascend/issues/21279) [#20753](https://github.com/vllm-project/vllm-ascend/issues/20753) [#20284](https://github.com/vllm-project/vllm-ascend/issues/20284) [#20295](https://github.com/vllm-project/vllm-ascend/issues/20295) [#20293](https://github.com/vllm-project/vllm-ascend/issues/20293) [#20901](https://github.com/vllm-project/vllm-ascend/issues/20901) [#21222](https://github.com/vllm-project/vllm-ascend/issues/21222) [#20588](https://github.com/vllm-project/vllm-ascend/issues/20588) [#23301](https://github.com/vllm-project/vllm-ascend/issues/23301) [#20380](https://github.com/vllm-project/vllm-ascend/issues/20380) [#21422](https://github.com/vllm-project/vllm-ascend/issues/21422) [#20649](https://github.com/vllm-project/vllm-ascend/issues/20649) [#20306](https://github.com/vllm-project/vllm-ascend/issues/20306) [#21560](https://github.com/vllm-project/vllm-ascend/issues/21560) [#20267](https://github.com/vllm-project/vllm-ascend/issues/20267) [#20708](https://github.com/vllm-project/vllm-ascend/issues/20708) [#22080](https://github.com/vllm-project/vllm-ascend/issues/22080) [#20460](https://github.com/vllm-project/vllm-ascend/issues/20460)

#### v0.34.0rc1 · 2026.12.03（中文）

##### 弃用与配置变更

- Kimi-K2.6
- Kimi-K2.7-Code

#### v0.26.0rc1 · 2026.09.03（中文）

##### 文档

- 更新了DeepSeek-V4、GLM-5.2、Kimi-K2.x和Gemma4模型部署指南。 [#11525](https://github.com/vllm-project/vllm-ascend/issues/11525) [#11534](https://github.com/vllm-project/vllm-ascend/issues/11534) [#11055](https://github.com/vllm-project/vllm-ascend/issues/11055)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修复了当P/D节点使用不等的TP大小且目标/草稿模型具有不同的全局KV头数量时，Kimi-K2.7 Code与Kimi-K2.5-DFlash的Mooncake KV传输分组问题。 [#11887](https://github.com/vllm-project/vllm-ascend/issues/11887)

##### 已知问题

- 在 A3 四机 2P1D 部署中，并发 terminal-bench2 测试下，Kimi-K2.6 可能在 D 节点上触发 Error in KVCacheTransferThread. error=unhashable type: 'list' 。 [#10962](https://github.com/vllm-project/vllm-ascend/issues/10962)
- 使用 CANN 9.0.0 时，GLM5.1 1P1D 四机部署在 140k 上下文性能测试期间可能挂起，启用 MC2 的 Kimi-K2.5 在单节点 A3 上可能遇到 OOM。 [#10963](https://github.com/vllm-project/vllm-ascend/issues/10963)

#### v0.22.1rc1 · 2026.06.30（中文）

##### 已知问题

- 在 A3 四机 2P1D 部署中，Kimi-K2.6 在并发 terminal-bench2 测试下可能触发 D 节点上的 Error in KVCacheTransferThread. error=unhashable type: 'list' 错误。 [#10962](https://github.com/vllm-project/vllm-ascend/issues/10962)
- 使用 CANN 9.0.0 时，GLM5.1 1P1D 四机部署在 140K 上下文性能测试期间可能挂起，而启用 MC2 的 Kimi-K2.5 在单节点 A3 上可能遇到 OOM。 [#10963](https://github.com/vllm-project/vllm-ascend/issues/10963)

#### v0.18.0 · 2026.04.30（中文）

##### 亮点

- Kimi-K2.x模型支持 ：[实验性]添加了对Kimi-K2.x模型的支持。@aipaes @dragondream-chen @SparrowMu @LoganJane [#6755](https://github.com/vllm-project/vllm-ascend/issues/6755)

##### 性能

- Kimi-K2.x性能 : [实验性]通过支持eagle3和flashcomm1，并减少d2h开销，优化了Kimi-K2.x的性能。@aipaes @dragondream-chen @SparrowMu @LoganJane @GDzhu01 @Yaphets24 @hust17yixuan [#7342](https://github.com/vllm-project/vllm-ascend/issues/7342) [#7390](https://github.com/vllm-project/vllm-ascend/issues/7390) [#7521](https://github.com/vllm-project/vllm-ascend/issues/7521)

##### 文档

- 刷新了 Kimi-K2.5、GLM-4.7、DeepSeek-V3.2、MiniMax-M2.5 的部署和模型文档以及 PD 分离指南。 [#7371](https://github.com/vllm-project/vllm-ascend/issues/7371) [#7403](https://github.com/vllm-project/vllm-ascend/issues/7403) [#7292](https://github.com/vllm-project/vllm-ascend/issues/7292) [#7296](https://github.com/vllm-project/vllm-ascend/issues/7296) [#7300](https://github.com/vllm-project/vllm-ascend/issues/7300)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 文档

- Kimi-K2.5文档更新 ( [#7901](https://github.com/vllm-project/vllm-ascend/issues/7901) )

#### v0.18.0rc1 · 2026.04.01（中文）

##### 文档

- 刷新了Kimi-K2.5、GLM-4.7、DeepSeek-V3.2、MiniMax-M2.5的部署和模型文档，以及PD分离指南。 [#7371](https://github.com/vllm-project/vllm-ascend/issues/7371) [#7403](https://github.com/vllm-project/vllm-ascend/issues/7403) [#7292](https://github.com/vllm-project/vllm-ascend/issues/7292) [#7296](https://github.com/vllm-project/vllm-ascend/issues/7296) [#7300](https://github.com/vllm-project/vllm-ascend/issues/7300)

#### v0.15.0rc1 · 2026.02.27（中文）

##### 亮点

- Kimi-K2.5 模型支持 ：添加了对 Kimi-K2.5 模型的支持。 请注意 ，vLLM 0.15.0 存在一个已知的 Kimi-K2.5 问题。要修复此问题，请应用上游 vllm-project/vllm 仓库的更改，具体来自拉取请求 [#33320](https://github.com/vllm-project/vllm-ascend/issues/33320) 和 [#34501](https://github.com/vllm-project/vllm-ascend/issues/34501) 。 [#6755](https://github.com/vllm-project/vllm-ascend/issues/6755)

#### v0.11.0 · 2025.12.16（中文）

##### 其他

- 提升了 kimi-k2 的性能。 [#4555](https://github.com/vllm-project/vllm-ascend/issues/4555)

#### v0.11.0rc2 · 2025.11.21（中文）

##### 核心

- Kimi k2 量化版本现已可用。 [#4190](https://github.com/vllm-project/vllm-ascend/issues/4190)

#### v0.10.0rc1 · 2025.08.07（中文）

##### 核心

- vLLM Ascend现已支持w8a8量化的Kimi-K2、Qwen3-Coder和GLM-4.5，请按照此 教程 尝试。 [#2162](https://github.com/vllm-project/vllm-ascend/issues/2162)

## MiniMax

### MiniMax-M2.7

#### v0.26.0rc1 · 2026.09.03（中文）

##### 已知问题

- MiniMax-M2.7 W8A8 在 A3 单机场景下出现性能回退。128k 输入/1k 输出的双机结果也低于基线阈值，但还需要更多样本才能判断这是持续性回退还是正常的性能波动。 [#15658](https://github.com/vllm-project/vllm-ascend/issues/15658)

#### v0.20.2rc1 · 2026.06.03（中文）

##### 已知问题

- MiniMax-M2.7 W8A8/QuaRot 在长序列部署中，当 PCP/DCP 与 Eagle3 推测解码结合使用时，GPQA 准确率可能低于预期。 [#9959](https://github.com/vllm-project/vllm-ascend/issues/9959)

#### v0.18.0 · 2026.04.30（中文）

##### 文档

- 为 MiniMax-M2.5 和 MiniMax-M2.7 添加了新的介绍。 [#8169](https://github.com/vllm-project/vllm-ascend/issues/8169)

### MiniMax-M2.5

#### v0.23.0 · 2026.08.16（中文）

##### 性能

- 重用预构建的块主机元数据以减少Qwen3.5和MiniMax-M2.5工作负载的同步开销。自动应用于受影响的模型路径。 [#9310](https://github.com/vllm-project/vllm-ascend/issues/9310)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修复了MiniMax-M2和MiniMax-M2.5的流式工具调用参数格式错误以及TP8+EP启动兼容性问题。 [#11505](https://github.com/vllm-project/vllm-ascend/issues/11505)

##### 性能

- 优化了 splitqkvtprmsnormrope ，采用网格步长加载和主机端倒数预计算；该 PR 报告在测试的 MiniMax-M2.5 W8A8 QuaRot 预填充工作负载上实现了约 5 倍的内核加速。 [#9830](https://github.com/vllm-project/vllm-ascend/issues/9830)

#### v0.22.1rc1 · 2026.06.30（中文）

##### 性能

- 优化了 splitqkvtprmsnormrope ，采用网格步长加载和主机端倒数预计算；该 PR 报告在测试的 MiniMax-M2.5 W8A8 QuaRot 预填充工作负载上实现了约 5 倍的内核加速。 [#9830](https://github.com/vllm-project/vllm-ascend/issues/9830)

#### v0.18.0 · 2026.04.30（中文）

##### 文档

- 为 MiniMax-M2.5 和 MiniMax-M2.7 添加了新的介绍。 [#8169](https://github.com/vllm-project/vllm-ascend/issues/8169)
- 刷新了 Kimi-K2.5、GLM-4.7、DeepSeek-V3.2、MiniMax-M2.5 的部署和模型文档以及 PD 分离指南。 [#7371](https://github.com/vllm-project/vllm-ascend/issues/7371) [#7403](https://github.com/vllm-project/vllm-ascend/issues/7403) [#7292](https://github.com/vllm-project/vllm-ascend/issues/7292) [#7296](https://github.com/vllm-project/vllm-ascend/issues/7296) [#7300](https://github.com/vllm-project/vllm-ascend/issues/7300)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 亮点

- Eagle3 + MiniMax-M2.5支持 ：将Eagle3推测解码应用于MiniMax-M2.5模型，实现更快的推理（ [#7619](https://github.com/vllm-project/vllm-ascend/issues/7619) ）

#### v0.18.0rc1 · 2026.04.01（中文）

##### 文档

- 刷新了Kimi-K2.5、GLM-4.7、DeepSeek-V3.2、MiniMax-M2.5的部署和模型文档，以及PD分离指南。 [#7371](https://github.com/vllm-project/vllm-ascend/issues/7371) [#7403](https://github.com/vllm-project/vllm-ascend/issues/7403) [#7292](https://github.com/vllm-project/vllm-ascend/issues/7292) [#7296](https://github.com/vllm-project/vllm-ascend/issues/7296) [#7300](https://github.com/vllm-project/vllm-ascend/issues/7300)

#### v0.17.0rc1 · 2026.03.15（中文）

##### 功能特性

- [实验性] Ascend NPU现支持Minimax-m2.5模型。 [#7105](https://github.com/vllm-project/vllm-ascend/issues/7105)

### MiniMax-M2

#### v0.34.0rc1 · 2026.12.03（中文）

##### 弃用与配置变更

- MiniMax-M2 不再自动设置 HCCLOPEXPANSIONMODE=AIV 。在使用 ACL 图捕获时请显式设置。 [#22056](https://github.com/vllm-project/vllm-ascend/issues/22056)

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 模型与硬件覆盖 ：扩展了 GLM-5.2、GLM-4.7-Flash、Qwen3.5/Qwen3.6、Qwen3-ASR、Qwen3-Omni、Bailing MoE、Gemma4、Step3 和 MiniMax 2.x 模型在 A2、A3、昇腾950 与 Atlas 300I Duo 上的支持及部署指导。GLM-5.2 在 Atlas 800 A3 上支持最长 100 万 token 的长序列推理。 [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560) [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697) [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

##### 稳定性与错误修复

- 修复了 DeepSeek-R1-0528 W8A8 共享专家无 clamp 精度路径问题，以及 MiniMax-M2/M2.5 流式工具调用格式错误或 TP8+EP 启动问题。 [#11775](https://github.com/vllm-project/vllm-ascend/issues/11775) [#11505](https://github.com/vllm-project/vllm-ascend/issues/11505)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 稳定性与错误修复

- 修复了MiniMax-M2和MiniMax-M2.5的流式工具调用参数格式错误以及TP8+EP启动兼容性问题。 [#11505](https://github.com/vllm-project/vllm-ascend/issues/11505)
- 向后移植了MiniMax M2工具调用流式支持。 [#9742](https://github.com/vllm-project/vllm-ascend/issues/9742)

##### 功能特性

- 在 GQA loadweights 中添加了 MiniMax M2 C8 缓存规模支持。 [#10461](https://github.com/vllm-project/vllm-ascend/issues/10461)

#### v0.22.1rc1 · 2026.06.30（中文）

##### 功能特性

- 在 GQA loadweights 中添加了 MiniMax M2 C8 缓存缩放支持。 [#10461](https://github.com/vllm-project/vllm-ascend/issues/10461)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 稳定性与错误修复

- 反向移植MiniMax M2工具调用流式支持。 [#9742](https://github.com/vllm-project/vllm-ascend/issues/9742)

#### v0.18.0 · 2026.04.30（中文）

##### 亮点

- Minimax-m2.x模型支持 ：[实验性]添加了对带有eagle3的Minimax-m2.x模型的支持。@SparrowMu @GDzhu01 [#7105](https://github.com/vllm-project/vllm-ascend/issues/7105) [#7714](https://github.com/vllm-project/vllm-ascend/issues/7714)

##### 已知问题

- 当前，EPLB 不支持 minimaxm2 模型和 W4A8 量化。 [#8341](https://github.com/vllm-project/vllm-ascend/issues/8341)

#### v0.13.0 · 2026.02.06（中文）

##### 亮点

- minimaxm2 ：[实验性]增加了对 minimaxm2 模型的支持。 [#5624](https://github.com/vllm-project/vllm-ascend/issues/5624)

#### v0.13.0rc2 · 2026.01.24（中文）

##### 模型支持

- minimaxm2现已支持。 [#5624](https://github.com/vllm-project/vllm-ascend/issues/5624)

## Gemma

### Gemma4

#### v0.34.0rc1 · 2026.12.03（中文）

##### 功能特性

- 扩展 LM-head 张量并行的兼容性，覆盖概率性 draft 采样（MTP、EAGLE、Gemma4 MTP、DFlash 和 DSpark）以及 DSpark 自适应校验。 [#21209](https://github.com/vllm-project/vllm-ascend/issues/21209) [#21585](https://github.com/vllm-project/vllm-ascend/issues/21585)

#### v0.32.0rc1 · 2026.11.10（中文）

##### 功能特性

- 扩展了 Model Runner V2 投机解码，支持草稿模型执行、块验证、N-gram NPU 加速、MultiModuleMTPSpeculator 支持以及 Gemma4 MTP 兼容性。 [#19364](https://github.com/vllm-project/vllm-ascend/issues/19364) [#19138](https://github.com/vllm-project/vllm-ascend/issues/19138) [#18061](https://github.com/vllm-project/vllm-ascend/issues/18061) [#19296](https://github.com/vllm-project/vllm-ascend/issues/19296) [#17492](https://github.com/vllm-project/vllm-ascend/issues/17492)

##### 稳定性与错误修复

- 修复了 Model Runner V2 投机解码中涉及 GLM-5.3-Flash、Gemma4、混合 KV Cache 和 PCP 图执行的问题，提升了兼容性与执行可靠性。 [#18931](https://github.com/vllm-project/vllm-ascend/issues/18931) [#19264](https://github.com/vllm-project/vllm-ascend/issues/19264) [#19165](https://github.com/vllm-project/vllm-ascend/issues/19165) [#19192](https://github.com/vllm-project/vllm-ascend/issues/19192)

#### v0.30.0 · 2026.10.29（中文）

##### 文档

- 更新模型部署指南：GLM-5.3 与 GLM-5.3-Flash 部署/评估及 A2 PD 配置、DeepSeek-V4.1-Flash A2 PD 与 KV Cache Pool、DeepSeek V4 TurboQuant 服务选项与 KV cache 选项、MiniMax-M3 部署、调优及 1M PD 部署、Kimi-K3 指南迁移、Gemma4 量化部署，以及 SigLIP2 教程路径。 [#18275](https://github.com/vllm-project/vllm-ascend/issues/18275) [#18358](https://github.com/vllm-project/vllm-ascend/issues/18358) [#18829](https://github.com/vllm-project/vllm-ascend/issues/18829) [#18880](https://github.com/vllm-project/vllm-ascend/issues/18880) [#18588](https://github.com/vllm-project/vllm-ascend/issues/18588) [#18530](https://github.com/vllm-project/vllm-ascend/issues/18530) [#18430](https://github.com/vllm-project/vllm-ascend/issues/18430) [#18661](https://github.com/vllm-project/vllm-ascend/issues/18661) [#18574](https://github.com/vllm-project/vllm-ascend/issues/18574) [#18581](https://github.com/vllm-project/vllm-ascend/issues/18581) [#18453](https://github.com/vllm-project/vllm-ascend/issues/18453) [#19121](https://github.com/vllm-project/vllm-ascend/issues/19121) [#18463](https://github.com/vllm-project/vllm-ascend/issues/18463) [#18835](https://github.com/vllm-project/vllm-ascend/issues/18835) [#18690](https://github.com/vllm-project/vllm-ascend/issues/18690) [#18480](https://github.com/vllm-project/vllm-ascend/issues/18480)

#### v0.30.0rc1 · 2026.10.11（中文）

##### 功能特性

- 为 Gemma4 扩展 splitqkvrmsnormrope ，支持值归一化。 [#15332](https://github.com/vllm-project/vllm-ascend/issues/15332)

#### v0.26.0rc1 · 2026.09.03（中文）

##### 功能特性

- 新增 Gemma4 E2B 和 E4B 模型支持，可在 A2/A3 上进行图执行，并支持 ModelSlim 量化。 [#11536](https://github.com/vllm-project/vllm-ascend/issues/11536) [#11575](https://github.com/vllm-project/vllm-ascend/issues/11575) [#11791](https://github.com/vllm-project/vllm-ascend/issues/11791)

##### 文档

- 更新了DeepSeek-V4、GLM-5.2、Kimi-K2.x和Gemma4模型部署指南。 [#11525](https://github.com/vllm-project/vllm-ascend/issues/11525) [#11534](https://github.com/vllm-project/vllm-ascend/issues/11534) [#11055](https://github.com/vllm-project/vllm-ascend/issues/11055)

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 模型与硬件覆盖 ：扩展了 GLM-5.2、GLM-4.7-Flash、Qwen3.5/Qwen3.6、Qwen3-ASR、Qwen3-Omni、Bailing MoE、Gemma4、Step3 和 MiniMax 2.x 模型在 A2、A3、昇腾950 与 Atlas 300I Duo 上的支持及部署指导。GLM-5.2 在 Atlas 800 A3 上支持最长 100 万 token 的长序列推理。 [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560) [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697) [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 实验性功能或优化

- 在 A2 和 Ascend 950 上增加了实验性的 Gemma4 支持。 [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#10643](https://github.com/vllm-project/vllm-ascend/issues/10643)

## Step

### Step3

#### v0.35.0rc1 · 2026.12.22（中文）

##### 已知问题

- Step3.7 Flash W8A8 在单个 A5 节点上挂起；原因疑似为 ops-transformer/HCCL 的 tiling 版本不匹配。 [#27319](https://github.com/vllm-project/vllm-ascend/issues/27319)

#### v0.26.0rc1 · 2026.09.03（中文）

##### 功能特性

- 新增 Ascend 950 的 Step3.5/3.7 Flash 支持。 [#10556](https://github.com/vllm-project/vllm-ascend/issues/10556)

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 模型与硬件覆盖 ：扩展了 GLM-5.2、GLM-4.7-Flash、Qwen3.5/Qwen3.6、Qwen3-ASR、Qwen3-Omni、Bailing MoE、Gemma4、Step3 和 MiniMax 2.x 模型在 A2、A3、昇腾950 与 Atlas 300I Duo 上的支持及部署指导。GLM-5.2 在 Atlas 800 A3 上支持最长 100 万 token 的长序列推理。 [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560) [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697) [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 实验性功能或优化

- 增加了实验性的 Step3P7 和 Step3P5 支持，包括 Step3P5 MTP。 [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697)

## Bailing

### Bailing

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 模型与硬件覆盖 ：扩展了 GLM-5.2、GLM-4.7-Flash、Qwen3.5/Qwen3.6、Qwen3-ASR、Qwen3-Omni、Bailing MoE、Gemma4、Step3 和 MiniMax 2.x 模型在 A2、A3、昇腾950 与 Atlas 300I Duo 上的支持及部署指导。GLM-5.2 在 Atlas 800 A3 上支持最长 100 万 token 的长序列推理。 [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) [#9560](https://github.com/vllm-project/vllm-ascend/issues/9560) [#10441](https://github.com/vllm-project/vllm-ascend/issues/10441) [#10697](https://github.com/vllm-project/vllm-ascend/issues/10697) [#11091](https://github.com/vllm-project/vllm-ascend/issues/11091) [#11264](https://github.com/vllm-project/vllm-ascend/issues/11264) [#12115](https://github.com/vllm-project/vllm-ascend/issues/12115)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 亮点

- Bailing模型支持 ：全面支持Bailing MoE模型，包括线性适配和ModelSlim量化（ [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) 、 [#8709](https://github.com/vllm-project/vllm-ascend/issues/8709) ）

##### 功能特性

- Bailing模型支持 ：全面支持Bailing MoE模型，包含线性适配和ModelSlim量化配置（ [#8657](https://github.com/vllm-project/vllm-ascend/issues/8657) 、 [#8709](https://github.com/vllm-project/vllm-ascend/issues/8709) ）

## 其他

### Llama

#### v0.23.0rc1 · 2026.07.20（中文）

##### 已知问题

- Llama LoRA 在 Ascend 上仍可能遇到 einsum 张量维度不匹配的问题。 [#10577](https://github.com/vllm-project/vllm-ascend/issues/10577)

#### v0.22.1rc1 · 2026.06.30（中文）

##### 已知问题

- Llama LoRA 在 Ascend 上仍可能遇到 einsum 张量维度不匹配的问题。 [#10577](https://github.com/vllm-project/vllm-ascend/issues/10577)

#### v0.9.1rc1 · 2025.06.22（中文）

##### 其他改进

- 新增初始用户故事页面（包含 LLaMA-Factory/TRL/verl/MindIE Turbo/GPUStack）。 [#1224](https://github.com/vllm-project/vllm-ascend/issues/1224)

#### v0.9.0rc1 · 2025.06.09（中文）

##### 模型

- Llama4 现已可用。 [#740](https://github.com/vllm-project/vllm-ascend/issues/740)

#### v0.7.1rc1 · 2025.02.19（中文）

##### 亮点

- 还支持Qwen、Llama系列及其他流行模型，更多详情请参见 supportedmodels 。

### InternVL

#### v0.13.0 · 2026.02.06（中文）

##### 亮点

- InternVL ：增加了对 InternVL 模型的支持，并提供了全面的端到端测试和精度评估。 [#3796](https://github.com/vllm-project/vllm-ascend/issues/3796) [#3964](https://github.com/vllm-project/vllm-ascend/issues/3964)

### Pangu

#### v0.13.0 · 2026.02.06（中文）

##### 亮点

- PanguUltraMoE ：[实验性]增加了对 PanguUltraMoE 模型的支持。 [#4615](https://github.com/vllm-project/vllm-ascend/issues/4615)

#### v0.13.0rc1 · 2025.12.27（中文）

##### 功能特性

- 支持 openPangu Ultra MoE [#4615](https://github.com/vllm-project/vllm-ascend/issues/4615)

## 平台与通用

### 平台与通用

#### v0.35.0rc2 · 2026.12.30（中文）

##### 稳定性与错误修复

- Qwen4 memory growth and OOM: Reused MRoPE buffers to prevent variable-length prefill batches from retaining separate buffers for each step length and exhausting NPU memory during long-running workloads. [#28269](https://github.com/vllm-project/vllm-ascend/issues/28269)
- A2/A3 MegaMoE empty outputs and performance regression: Restored required data-parallel synchronization to address empty-text outputs and degraded decode performance in affected configurations. [#28061](https://github.com/vllm-project/vllm-ascend/issues/28061)
- EPLB connection timeouts and migration stalls: Fixed HIXL cross-device connection timeouts on affected Ascend 950 systems, and replaced full-stream waits with event synchronization to prevent expert migration from stalling during continuous inference. [#27618](https://github.com/vllm-project/vllm-ascend/issues/27618) , [#28490](https://github.com/vllm-project/vllm-ascend/issues/28490)
- HiSparse startup failure: Added tuple-aware Triton launches to fix the warmup error launch expects 16 arguments, got 47 . [#27762](https://github.com/vllm-project/vllm-ascend/issues/27762)
- FlashComm1 with pipeline parallelism: Fixed intermediate tensor size mismatches at pipeline-stage handoff for GLM-5.3 and other models using the DeepSeek V2 decoder. [#27773](https://github.com/vllm-project/vllm-ascend/issues/27773)
- SparseFlashMLA warmup failure: Fixed CANN DSL tensor-type errors when attention sinks are supplied as a Parameter . [#27757](https://github.com/vllm-project/vllm-ascend/issues/27757)
- FlashMLA on 36-core Ascend 950DT: Updated A5 prebuilt operators to remove a hardcoded 32-core assumption that caused prefill failures, and expanded the precompiled JIT cache. [#27824](https://github.com/vllm-project/vllm-ascend/issues/27824)

#### v0.35.0rc1 · 2026.12.22（中文）

##### 亮点

- Qwen4-35B-A3B： 新增对 Qwen4-35B-A3B 的支持：在 A2/A3 上支持 W4A8，在 950DT 上支持 W4A8-MXFP，并提供原生对话渲染、推理与工具解析、1M token 上下文、MTP，以及共置和 P/D 部署。 [#24922](https://github.com/vllm-project/vllm-ascend/issues/24922)
- MiniMax-M3.1-Flash： 为 MiniMax-M3.1-Flash 扩展了稀疏注意力和 KV 缓存支持；有关新配置，请参阅特性。融合 INT8 缓存量化与索引 TopK 提升了生成吞吐量并减少了每步设备时间；在 950DT 上，FP8 MegaMoe 权重以 FRACTALNZ 加载，在输出逐位一致的同时缩短了 MiniMax-M3.1-Flash 每个解码步的 kernel 时间，且 MX 量化的 MoE 调用可跳过单独的 AICPU 填充操作；Union 预填充与共享专家 SwiGLU 融合减少了其余开销。 [#24194](https://github.com/vllm-project/vllm-ascend/issues/24194) [#24090](https://github.com/vllm-project/vllm-ascend/issues/24090) [#22283](https://github.com/vllm-project/vllm-ascend/issues/22283) [#25420](https://github.com/vllm-project/vllm-ascend/issues/25420) [#25124](https://github.com/vllm-project/vllm-ascend/issues/25124) [#24990](https://github.com/vllm-project/vllm-ascend/issues/24990) [#24871](https://github.com/vllm-project/vllm-ascend/issues/24871) [#24799](https://github.com/vllm-project/vllm-ascend/issues/24799)
- Hy4-Flash： 新增 Hy4-Flash 在 950DT 上的文本执行支持，支持 block-FP8 或 ModelSlim W4A8/W4A4 权重、BF16 KV 缓存和 Model Runner V2、使用 FULLDECODEONLY 目标 ACLGraph 的 eager 预填充以及解码用 FP8 KV、五 token 的 DFly 投机解码和拉取模式 P/D 服务；请禁用图像和视频输入，并为 ModelSlim 权重选择 --quantization ascend 。BF16、FP8 和分组 INT8 Engram 表支持 CPU 卸载，同一节点上的数据并行副本可通过 --engram-config '{"cpuoffload":true,"dpsharedmemory":true}' 共享主机表。 [#25711](https://github.com/vllm-project/vllm-ascend/issues/25711)
- 容错： 通过 --enable-fault-tolerance 为上游容错框架新增 NPU 支持，包括 additionalconfig.npuoptimeoutseconds 、协同重试、缩容恢复以及受支持的 KV 缓存 HBM UCE 故障；当启用带冗余专家的 EPLB 时，缩容也可在 enablefusedmc2=2 下工作。 [#16145](https://github.com/vllm-project/vllm-ascend/issues/16145) [#22274](https://github.com/vllm-project/vllm-ascend/issues/22274) [#24393](https://github.com/vllm-project/vllm-ascend/issues/24393)

##### 功能特性

- 当模型启用 indexerdecodecp 时，支持 MiniMax-M3.1-Flash indexer 页在 TP rank 间分片，要求使用 TP2 或 TP4 并配合 --block-size 128 和 --cp-kv-cache-interleave-size 128 ；此时每个 rank 仅存储该页中属于自己的那部分。昇腾 950DT 通过现有的 indexerkvdtype=mxfp4 设置和 CANN msaindexscore API 支持 MXFP4 indexer。参见 MiniMax-M3.1-Flash 指南 。 [#24194](https://github.com/vllm-project/vllm-ascend/issues/24194) [#22283](https://github.com/vllm-project/vllm-ascend/issues/22283)
- 为 A2/A3 上的 MiniMax-M3.1-Flash 增加了 INT8 C8 稀疏 KV 与 indexer cache 支持（在 310P 和 A5 上禁用），其中包括 P/D 传输；稀疏 KV cache 在每个物理页中打包 INT8 K、INT8 V 以及 FP32 的逐 token K scale，DSpark draft 则保持 BF16 cache。使用 C8 检查点时，在两个角色上均设置 --kv-cache-dtype int8 ；如需禁用 C8，可使用 --kv-cache-dtype bfloat16 ，对于没有 C8 V 校准的 W4A8 检查点也是如此。参见 MiniMax-M3.1-Flash 指南 。 [#24090](https://github.com/vllm-project/vllm-ascend/issues/24090)
- 为 A2 和 A3 上的 GQA attention 增加了 INT8 KV cache（ --kv-cache-dtype int8 ），包括 P/D 分离，适用于声明 QKINT8DYNAMICVINT8 quanttype 的检查点。 [#21570](https://github.com/vllm-project/vllm-ascend/issues/21570)
- 扩展了 KV Cache Pool 与 P/D 工具：当部署了支持会话亲和性的 memcachehybrid 客户端时，Memcache KV 池可以将某个请求的所有 block 放置在同一存储节点上（会话亲和性）； LayerwisePoolConnector 将 storetpsize 默认设为本地 TP，并按请求选择生产者布局，因此一个 TP2 decode 实例可以在同一批次中同时接收 TP2 和 TP4 的 prefill 移交；此外，在专用消费端设置 kvconnectorextraconfig.localdecodebenchmark=true 可在跳过 prompt KV 传输的情况下，以虚拟 prefill 运行 decode 基准测试。参见 KV Cache Pool 和 逐层 KV 卸载 指南。 [#22143](https://github.com/vllm-project/vllm-ascend/issues/22143) [#25343](https://github.com/vllm-project/vllm-ascend/issues/25343) [#26085](https://github.com/vllm-project/vllm-ascend/issues/26085)

##### 性能

- FlashMLA 预填充。 在昇腾 950DT 上，原生 FlashMLA 预填充使页描述符主机到设备事件从 268 个减少到 0 个，并在 131,072 token 工作负载、并发 64、约 90% 前缀缓存命中的情况下，将未开启性能分析的 TTFT P95 从 7.294 s 降至 5.601 s。 [#25405](https://github.com/vllm-project/vllm-ascend/issues/25405) 在预填充索引块之间复用请求和 KV 缓冲区偏移量，还将索引合并 kernel 时间从 2,051.76 µs 降至 62.72 µs（32,768 个查询行、9 个请求），并在所报告的 8 × 昇腾 950DT 长前缀运行中，于并发 512 时使整轮预填充吞吐量提升 1.68%。 [#26090](https://github.com/vllm-project/vllm-ascend/issues/26090)
- 有界 SWA 重放。 使用 --swa-bounded-replay 时，非最终预填充块会跳过解码器层，并在 128K 输入、2K 到 32K token 预算下使预填充吞吐量提升 1.75% 到 5.25%。 [#26129](https://github.com/vllm-project/vllm-ascend/issues/26129)
- DeepSelect 索引器。 DeepSelect 后端（ --sparse-indexer-topk-backend deepselect ）覆盖解码以及 eager、因果预填充，在批大小 64 时将 128K 解码索引 P50 从 471.87 µs 降至 143.79 µs，并在 2K 到 32K token 预算下使未命中缓存的预填充吞吐量提升 2.17% 到 9.37%。 [#24482](https://github.com/vllm-project/vllm-ascend/issues/24482) [#25663](https://github.com/vllm-project/vllm-ascend/issues/25663)
- POD W4A4 解码。 使用可选启用的 POD W4A4 DeepGEMM MegaMoE 后端（ --kernel-config '{"moebackend":"deepgemmmegamoeopt"}' ）时，使用虚拟预填充（ localdecodebenchmark: true ）的八节点 DP64/EP64 解码基准测试，将吞吐量从每 rank 批大小 8 时的每设备 2,507.60 tok/s 提升到批大小 256 时的每设备 11,163.37 tok/s（64 台昇腾 950DT 设备合计 714,456 tok/s）。131K token 提示使用 DSpark 合成接受长度 3.25，扫描结果显示 0 个 NaN 和 0 个错误。A5 镜像现已包含对应的预构建 deepgemmpod wheel。 [#25709](https://github.com/vllm-project/vllm-ascend/issues/25709) [#26085](https://github.com/vllm-project/vllm-ascend/issues/26085) [#26146](https://github.com/vllm-project/vllm-ascend/issues/26146)
- DSpark 草稿。 DSpark 草稿模型复用目标模型的打包 QKV 投影以及融合的 norm/RoPE/KV 写入路径，将每个草稿层的 kernel 数量从 7 个减少到 3 个。 [#25746](https://github.com/vllm-project/vllm-ascend/issues/25746)
- 解码元数据。 FULL 解码会缓存持久化的元数据视图，而不是在每个步骤重新创建约 125 个主机侧张量视图并发出冗余的主机到设备拷贝。 [#25588](https://github.com/vllm-project/vllm-ascend/issues/25588)
- 打包缓存槽映射。 在兼容的 KV 组之间批量化打包缓存槽映射，将每个重放步骤的启动次数从 13 次减少到 2 次，并将映射器设备时间降低 78% 到 80%（批大小 128 时从 122.6 µs 降至 26.4 µs）。经性能分析的端到端吞吐量变化小于 0.4%。 [#25662](https://github.com/vllm-project/vllm-ascend/issues/25662)
- 融合计算路径。 在昇腾 950DT 上，通过专家并行和 deepgemmmegamoe 后端启用融合的 MegaMHC/MegaGate/MegaMoE 路径。复制的 BF16 词表投影可以使用 DeepGEMM（ --linear-backend deepgemm ）。 [#24148](https://github.com/vllm-project/vllm-ascend/issues/24148) [#24151](https://github.com/vllm-project/vllm-ascend/issues/24151) [#24480](https://github.com/vllm-project/vllm-ascend/issues/24480)
- Qwen4-35B-A3B： QSA 运行时和元数据复用使并发 32 时的输出吞吐量提升 4.34%（并发 64 时基本持平），并且原地 Triton sigmoid 门控在 4096 行时最高快 1.83 倍；结合缓存存储的打包位置/键收集将传输/重排序/存储子链缩短 14% 到 18%；带有联合 QKV/Indexer 准备的分段缓存写入，在 16K 输入/并发 110 时使 P/D 输出吞吐量提升 3.30%，在 128K 输入/并发 128 时提升 9.02%，同时 TTFT 分别下降 33.14% 和 5.05%。参见 Qwen4-35B-A3B 指南 。 [#24887](https://github.com/vllm-project/vllm-ascend/issues/24887) [#24538](https://github.com/vllm-project/vllm-ascend/issues/24538) [#25152](https://github.com/vllm-project/vllm-ascend/issues/25152)
- MiniMax-M3.1-Flash： 融合 INT8 缓存量化和索引 TopK 将生成吞吐量从 953 tokens/s 提升到 1209 tokens/s（+26.9%），并将每步设备时间从 69.77 ms 降低到 56.27 ms（-19.3%）。在 950DT 上，以 FRACTALNZ 格式加载 FP8 MegaMoe 专家权重可将每解码步 kernel 时间减少 5.5% 到 6.0%，且输出逐位一致；符合条件的 MX 量化 MoE 模型会跳过单独的 AICPU 填充初始化步骤。Union 预填充在受支持的 CANN 融合 TopK 批次上避免了重复的逐层计数和排序，并且 MXFP8 共享专家以及前三个稠密 MLP 层使用单次 SwigluMxQuant 调用。在启用序列并行的 A3 (910C) 上，可复用的 AllGather-Matmul 路径对每个序列并行分片仅量化一次，并将 INT8 AllGather 与打包的 Q/K/V/index-Q/index-K 投影重叠执行，从而将不包括缩放因子的聚合激活负载减半，并在所报告的 TP4/DP1 测量中降低了中位预填充延迟（TP2/TP4/TP8，每 rank 至少 512 行）。参见 MiniMax-M3.1-Flash 指南 。 [#25420](https://github.com/vllm-project/vllm-ascend/issues/25420) [#25124](https://github.com/vllm-project/vllm-ascend/issues/25124) [#24990](https://github.com/vllm-project/vllm-ascend/issues/24990) [#24871](https://github.com/vllm-project/vllm-ascend/issues/24871) [#24799](https://github.com/vllm-project/vllm-ascend/issues/24799) [#25481](https://github.com/vllm-project/vllm-ascend/issues/25481)

##### 依赖项

- 上游 vLLM ：v0.35.0。
- CANN ：9.3.020261203200000（已预装于 v0.35.0rc1 发布镜像和 CANN 基础镜像 swr.cn-north-12.myhuaweicloud.com/atlasinference/cann:9.3.020261203200000- 中）。
- PyTorch / TorchNPU ：2.13.0 / 2.13.0.post1+dev20261216，并搭配 TorchVision 0.28.0 和 TorchAudio 2.11.0。重新构建昇腾扩展前，请先重新安装固定版本的运行时。 [#23961](https://github.com/vllm-project/vllm-ascend/issues/23961)
- Triton Ascend ：3.6.0+dev20261215（从昇腾 nightly PyPI 源 https://repo.huaweicloud.com/ascend/repos/pypi/nightly 安装 triton-ascend==3.6.0+dev20261215 ）。 [#26397](https://github.com/vllm-project/vllm-ascend/issues/26397)
- mooncake-transfer-engine-npu ：0.3.14.post1。
- flash-linear-attention-npu ：26.11.0.dev20261210（从昇腾 nightly PyPI 源 https://repo.huaweicloud.com/ascend/repos/pypi/nightly 安装 flash-linear-attention-npu-{a2,a3,a5}==26.11.0.dev20261210 ）。 [#25682](https://github.com/vllm-project/vllm-ascend/issues/25682)
- flash-attn-npu ：0.6.0.post2。 [#25325](https://github.com/vllm-project/vllm-ascend/issues/25325)
- memfabric-hybrid / memcache-hybrid ：1.3.1 / 1.3.1。 [#26837](https://github.com/vllm-project/vllm-ascend/issues/26837)
- ray ：>= 2.47.1, <= 2.48.0。
- Python ：3.12（发布镜像基础版本）。

##### 弃用与配置变更

- 将 rejectionsample 算子的第二个参数名从 draftlogits 重命名为 draftlogitscache ；以关键字方式传递 draftlogits= 的调用必须改为 draftlogitscache= ，否则会抛出 TypeError 。 [#19153](https://github.com/vllm-project/vllm-ascend/issues/19153)
- 内置的 Sparse Flash MLA 算子已重命名为 sparseflashmlavllm 和 sparseflashmlametadatavllm ，以避免其 ACLNN 符号与 CANN 冲突。 torch.ops.Cascend 接口保持不变，但直接调用 ACLNN 的用户必须引入新的头文件并重新构建自定义算子。 [#23836](https://github.com/vllm-project/vllm-ascend/issues/23836) [#25050](https://github.com/vllm-project/vllm-ascend/issues/25050)
- 已移除遗留的 mlapreprocess 自定义算子；使用 Sparse Flash Attention 的静态 W8A8 模型会自动切换到原生预处理。 [#24219](https://github.com/vllm-project/vllm-ascend/issues/24219)
- 逐层 KV 保存现在默认将最后一次等待推迟到 KV 缓冲区复用之前；请从部署配置中移除 VLLMASCENDLWDEFERLASTSAVE 。请参阅 逐层 KV 卸载 指南。 [#24768](https://github.com/vllm-project/vllm-ascend/issues/24768)
- 两个 P/D 示例代理现在默认使用端口 9000 ；如需保留已有的端点，请显式设置 --port 。触发重计算的请求会返回 HTTP 503 （非流式），或返回 SSE 错误后跟 [DONE] （流式）。请参阅 P/D 分离 指南。 [#24940](https://github.com/vllm-project/vllm-ascend/issues/24940)
- 在昇腾 A3 上，通过 AscendStoreConnector 配置的 MemCache KV 池不再接受来自各 worker 内嵌 LocalService 的容量；升级前请启动独立的 LocalService，并将 worker 本地的 DRAM、HBM 和存储设置置为零。请参阅 KV Cache 池 指南。 [#25068](https://github.com/vllm-project/vllm-ascend/issues/25068)
- 昇腾模型级 torch.compile 路径现在会在启动时输出弃用警告，并计划在下一个版本中移除；对于受支持的工作负载，可设置 VLLMUSEBREAKABLECUDAGRAPH=1 以尝试 Breakable ACLGraph。请参阅 图模式 指南。 [#25342](https://github.com/vllm-project/vllm-ascend/issues/25342)
- detector.tokenrepeat.consecutivehits 选项现在统计超过阈值的步数，而非超过阈值的 token 数，因此将 consecutivehits > 1 作为防抖动余量的部署应在升级后重新调优。请参阅 运行时防护 指南。 [#24706](https://github.com/vllm-project/vllm-ascend/issues/24706)
- 已弃用 MooncakeLayerwiseConnector 和 MooncakeHybridConnector ；两者现在都会在启动时记录警告，并在 v0.35.0 中仍然可用。请将 Prefill 和 Decode 均迁移到 MooncakeConnectorV2 ，对 MooncakeLayerwiseConnector 将 kvconnectorextraconfig.uselayerwise 设置为 true ，对 MooncakeHybridConnector 则设置为 false （默认值）。计划在至少一个弃用发布周期之后移除。请参阅 RFC [#24829](https://github.com/vllm-project/vllm-ascend/issues/24829) 和 [#26801](https://github.com/vllm-project/vllm-ascend/issues/26801) 。
- 已弃用用于共享专家放置的 additionalconfig.mixplacement ；计划在过渡版本之后移除。请迁移到 enablesharedexpertdp 、 multistreamoverlapsharedexpert 、 finegrainedtpconfig.sharedexperttensorparallelsize 或 enablefusedmc2=3 。根据该 RFC 的两阶段计划，过渡版本将拒绝 mixplacement=true ，并在其被显式设置为 false 时发出警告，之后该字段将被移除。请参阅 RFC [#26639](https://github.com/vllm-project/vllm-ascend/issues/26639) 。

##### 文档

- 新增了 Hy4-Flash 指南 和 Qwen4-35B-A3B 教程 ，并更新了 Qwen4 A3 的 P/D 拓扑、按角色区分的序列长度限制、A2 共享专家重叠与术语；修正了 Hy4-Flash 部署与调度指南。 [#25711](https://github.com/vllm-project/vllm-ascend/issues/25711) [#24680](https://github.com/vllm-project/vllm-ascend/issues/24680) [#24962](https://github.com/vllm-project/vllm-ascend/issues/24962) [#25589](https://github.com/vllm-project/vllm-ascend/issues/25589) [#25999](https://github.com/vllm-project/vllm-ascend/issues/25999) [#26040](https://github.com/vllm-project/vllm-ascend/issues/26040) [#26564](https://github.com/vllm-project/vllm-ascend/issues/26564)
- 更新了 MiniMax-M3.1-Flash 的配置、DP 端口与验证示例、A3 和 950DT 的 KV cache 设置、DSpark 部署示例、图文混合 token 预算，以及 950DT 的池化解码 FlashComm1。 [#24928](https://github.com/vllm-project/vllm-ascend/issues/24928) [#25251](https://github.com/vllm-project/vllm-ascend/issues/25251) [#26134](https://github.com/vllm-project/vllm-ascend/issues/26134) [#26136](https://github.com/vllm-project/vllm-ascend/issues/26136) [#26508](https://github.com/vllm-project/vllm-ascend/issues/26508)
- 扩充了 KV Cache Pool 与分层卸载文档，新增故障排查指南、 FULLDECODEONLY 图模式常见问题、 MCSTOREUSEHUGEPAGE 使用说明、P/D 要求、分层池化配置，以及昇腾 Store 部署与客户端版本设置。 [#23716](https://github.com/vllm-project/vllm-ascend/issues/23716) [#24973](https://github.com/vllm-project/vllm-ascend/issues/24973) [#25350](https://github.com/vllm-project/vllm-ascend/issues/25350) [#25356](https://github.com/vllm-project/vllm-ascend/issues/25356) [#25933](https://github.com/vllm-project/vllm-ascend/issues/25933) [#26119](https://github.com/vllm-project/vllm-ascend/issues/26119) [#26347](https://github.com/vllm-project/vllm-ascend/issues/26347)
- 扩充了特性与故障排查指导，涵盖 Runtime Guard 漏检与误报场景、上下文并行路径与交错、LMCache 多进程部署、性能分析开销与 msprof attach 回退、Triton warmup wrapper 注册，以及 TileLang JIT 预热。 [#24488](https://github.com/vllm-project/vllm-ascend/issues/24488) [#25275](https://github.com/vllm-project/vllm-ascend/issues/25275) [#24983](https://github.com/vllm-project/vllm-ascend/issues/24983) [#25809](https://github.com/vllm-project/vllm-ascend/issues/25809) [#25288](https://github.com/vllm-project/vllm-ascend/issues/25288) [#25310](https://github.com/vllm-project/vllm-ascend/issues/25310)
- 更新了兼容性矩阵、安装指南与支持矩阵：在已验证的技术栈中列出昇腾 Docker Runtime，记录了 GLIBC 的变通方案，刷新了过时的张量并行与特性支持说明，更新了已停止支持的模型文档，并重构了贡献指南。 [#25964](https://github.com/vllm-project/vllm-ascend/issues/25964) [#24985](https://github.com/vllm-project/vllm-ascend/issues/24985) [#25013](https://github.com/vllm-project/vllm-ascend/issues/25013) [#25016](https://github.com/vllm-project/vllm-ascend/issues/25016) [#25520](https://github.com/vllm-project/vllm-ascend/issues/25520) [#25335](https://github.com/vllm-project/vllm-ascend/issues/25335)

##### 稳定性与错误修复

- 修复了概率性 DSpark 采样在 topp 之后分布较陡时可能输出 token 0（ <bos> ）的问题；同时启用预填充与解码上下文并行时稀疏 flash attention 的推理挂起问题；MTP 投机解码在数据并行度大于 1 且一个 DP rank 没有请求时服务器崩溃的问题；以及 DyntraLB 负载均衡器暂停请求时出现的槽位泄漏问题。 [#24719](https://github.com/vllm-project/vllm-ascend/issues/24719) [#25389](https://github.com/vllm-project/vllm-ascend/issues/25389) [#23968](https://github.com/vllm-project/vllm-ascend/issues/23968) [#23675](https://github.com/vllm-project/vllm-ascend/issues/23675)
- 修复了 KV 缓存边缘情况：分层 KV 池化与 --kv-cache-dtype int8 结合时的挂起（"Layerwise N load not done" 和 HCCL 超时）；过期的前缀缓存对齐导致 MTP 和 GDN 检查点元数据使用与调度器不同的缓存边界（MTP 接受率从 47.77% 提升至 82.66%，吞吐量从 223.74 提升至 282.88 tokens/s）；以及在堆叠 PCP+DCP 布局中 KV Pool 前缀命中在结构上为零的问题，现在每个池键恰好只有一个写入者，使外部池查找命中率从零提升到完全命中，并将约 28.8K token 提示词的 TTFT 从 1.123 s 降至 0.627 s。 [#25614](https://github.com/vllm-project/vllm-ascend/issues/25614) [#24560](https://github.com/vllm-project/vllm-ascend/issues/24560) [#24102](https://github.com/vllm-project/vllm-ascend/issues/24102)
- 修复了 EPLB 在存在冗余专家时运行导致的 MiniMax-M3 输出乱码问题，以及融合 QK-norm/RoPE-cache 内核中位置参数错位导致的 MiniMax-M3 在 warmupkernels 期间启动崩溃的问题。 [#24500](https://github.com/vllm-project/vllm-ascend/issues/24500) [#25914](https://github.com/vllm-project/vllm-ascend/issues/25914)
- 修复了内存和启动问题：昇腾 950 InplacePartialRotaryMul 分块路径中的主机堆内存泄漏，该泄漏使 worker RSS 每 1000 个动态形状请求增长约 29 MiB（60000 次请求后的稳态增长现已降低约 92%）； --cpu-distributed-timeout-seconds 对 CPU 进程组超时无效的问题；启用 LoRA 时 V2 Triton 预热导致引擎启动中止的问题；以及 V2 Triton JIT 预热在 token 预算不均衡时多 rank 启动挂起的问题。 [#25776](https://github.com/vllm-project/vllm-ascend/issues/25776) [#25938](https://github.com/vllm-project/vllm-ascend/issues/25938) [#26104](https://github.com/vllm-project/vllm-ascend/issues/26104) [#25904](https://github.com/vllm-project/vllm-ascend/issues/25904)

##### 已知问题

- HY4-Flash 尚未支持 KV 缓存池化。 [#27317](https://github.com/vllm-project/vllm-ascend/issues/27317)
- GLM-5.3 W4A4C8 搭配 MTP 在单个 A5 节点上挂起，原因为已知的 CANN 问题。 [#27321](https://github.com/vllm-project/vllm-ascend/issues/27321)

#### v0.30.0.post2 · 2026.12.08（中文）

##### 亮点

- 滑动窗口模型的 KV Pool 正确性 ：在分块预填充（chunked prefill）期间，KV Pool 不再以历史 key 发布已释放的滑动窗口槽位，并且会保持批量保存的源块存活，直到所有 worker 都读取完毕。 [#21556](https://github.com/vllm-project/vllm-ascend/issues/21556) [#23180](https://github.com/vllm-project/vllm-ascend/issues/23180)
- 配合负载均衡调度器的外部 KV 加载 ：balance 和 dyntra 负载均衡调度器现在会传递 hassynckvloads ，因此在使用逐层加载时，同步的外部 KV 加载不会再被推迟到前向计算之后。 [#21454](https://github.com/vllm-project/vllm-ascend/issues/21454)
- A5 镜像覆盖 ：新增了 A5 UBX 和 A5 PCIe 卡 Dockerfile，其中 UBX 镜像包含 CANN 950 算子包，并刷新了它们的 CANN 基础镜像。 [#21653](https://github.com/vllm-project/vllm-ascend/issues/21653) [#21928](https://github.com/vllm-project/vllm-ascend/issues/21928) [#23688](https://github.com/vllm-project/vllm-ascend/issues/23688)

##### 功能特性

- 新增了 A5 UBX Dockerfile 和 A5 PCIe 卡 Dockerfile，其中包括新的 a5-pcie 镜像构建目标。 [#21653](https://github.com/vllm-project/vllm-ascend/issues/21653) [#23688](https://github.com/vllm-project/vllm-ascend/issues/23688)

##### 硬件与算子支持

- 昇腾 A5 现在可以通过 enablemc2hierarchycomm=true 和 mc2commalg="hierarchy" 两种方式启用分层 MC2 通信；两种形式都需要配合 enablefusedmc2=0 使用。 [#21842](https://github.com/vllm-project/vllm-ascend/issues/21842)
- A5 UBX 镜像现在随附为目标平台选定的 CANN 950 算子包。 [#21928](https://github.com/vllm-project/vllm-ascend/issues/21928)
- 发布镜像中安装的算子库现在可被非 root 推理进程读取，避免了服务以非 root 用户运行时出现的算子缺失错误。 [#21888](https://github.com/vllm-project/vllm-ascend/issues/21888)

##### 依赖项

- CANN 基础镜像 ：A2、A3、310P 和 A5 镜像使用 CANN 9.2.1 ；A5 UBX 镜像基于 CANN 9.2.020261128092700 构建，A5 PCIe 镜像基于 CANN 9.2.320261201091500 构建。 [#21653](https://github.com/vllm-project/vllm-ascend/issues/21653) [#23688](https://github.com/vllm-project/vllm-ascend/issues/23688)
- 将 memfabric-hybrid 和 memcache-hybrid 升级到 1.3.1。 [#22132](https://github.com/vllm-project/vllm-ascend/issues/22132)
- 声明 mldtypes>=0.5.4,<0.7 ，以便安装依赖时选择受支持的版本。 [#22620](https://github.com/vllm-project/vllm-ascend/issues/22620)

##### 弃用与配置变更

- KV 传输 QoS 现在改为按需启用：省略 qospriority 会保持传输 QoS 配置不变，而不再强制使用优先级 1。显式指定的 0–7 整数优先级会被接受，其中 5–7 会透传并给出告警；超出 0–7 的值以及非整数的 connector 配置仍会校验失败。 [#22229](https://github.com/vllm-project/vllm-ascend/issues/22229)
- 内置的 SFA CANN 实现使用 SparseFlashAttentionVllm 命名空间（ aclnnSparseFlashAttentionVllm 和 aclnnsparseflashattentionvllm.h ），以避免与其他 CANN 实现的 ACLNN 入口点冲突。 torch.ops.Cascend.npusparseflashattention 保持不变，但直接调用 ACLNN 的使用方必须更新其调用并重新构建自定义算子。 [#22113](https://github.com/vllm-project/vllm-ascend/issues/22113)

##### 文档

- 修订安装和发布元数据：使用 VLLMTARGETDEVICE=empty 从源码发行版构建 vLLM；针对 A2、A3 和 950DT 的 FLA NPU 依赖安装；按硬件组拆分的 HDK 版本；以及更新 v0.30.0 的 README 和文档横幅。 [#20471](https://github.com/vllm-project/vllm-ascend/issues/20471) [#22123](https://github.com/vllm-project/vllm-ascend/issues/22123) [#21007](https://github.com/vllm-project/vllm-ascend/issues/21007) [#20337](https://github.com/vllm-project/vllm-ascend/issues/20337)
- 更新了中文翻译，并在社区页面上使用了 "Huawei Ascend" 命名。 [#23567](https://github.com/vllm-project/vllm-ascend/issues/23567) [#22139](https://github.com/vllm-project/vllm-ascend/issues/22139) [#21959](https://github.com/vllm-project/vllm-ascend/issues/21959) [#21125](https://github.com/vllm-project/vllm-ascend/issues/21125) [#20745](https://github.com/vllm-project/vllm-ascend/issues/20745) [#20418](https://github.com/vllm-project/vllm-ascend/issues/20418) [#20318](https://github.com/vllm-project/vllm-ascend/issues/20318) [#21150](https://github.com/vllm-project/vllm-ascend/issues/21150)

##### 稳定性与错误修复

- 在 KV Pool 批量保存路径中保留可缓存的滑动窗口块，直到所有 worker 确认保存完成，从而避免后续分块复用仍被未完成的 PUT 引用的槽位。 [#23180](https://github.com/vllm-project/vllm-ascend/issues/23180)
- 通过使用上游修复更新 memfabric-hybrid 和 memcache ，修复了在使用池化 MemCache 并结合逐层、DRAM 和 SSD 卸载来服务 GLM-5.3-W8A8C8 时的长时间运行稳定性问题。 memfabrichybrid[#1578](https://github.com/vllm-project/vllm-ascend/issues/1578) memcache[#713](https://github.com/vllm-project/vllm-ascend/issues/713)
- 通过回退已释放请求的保存栅栏，恢复了 KV Pool 的整批 KV 保存栅栏。这在正确性上较为保守，但可能会降低 KV 池化吞吐量。 [#20665](https://github.com/vllm-project/vllm-ascend/issues/20665)
- 在 balance 和 dyntra 负载均衡调度器中恢复了 hassynckvloads 记录，此前这些调度器会将同步外部 KV 加载推迟到前向传递之后，并且在逐层外部加载时可能导致输出损坏。 [#21454](https://github.com/vllm-project/vllm-ascend/issues/21454)

#### v0.34.0rc1 · 2026.12.03（中文）

##### 亮点

- 投机解码： 新增实验性的 RecoverSSM，用于 Qwen GDN 和 Kimi KDA 的投机解码（ --use-replayssm ，使用 Mamba cache 模式 align 并启用前缀缓存；参见 投机解码 ），可在各投机步之间准确验证循环状态并回滚，而无需复制完整状态快照。 [#22045](https://github.com/vllm-project/vllm-ascend/issues/22045) [#21549](https://github.com/vllm-project/vllm-ascend/issues/21549) [#21941](https://github.com/vllm-project/vllm-ascend/issues/21941)
- KV Cache 与传输： 默认启用 Mooncake V2 Pull 传输的按请求完成机制（ kvconnectorextraconfig 中的 pulltransfermode="request" ，参见 P/D 分离 ），消除 batch 的队头阻塞，使每个请求在其自身 KV cache 到达后立即开始解码（设置 "batch" 可恢复原有行为）。 [#20903](https://github.com/vllm-project/vllm-ascend/issues/20903)
- 量化与 MoE： 将 MegaMoE（ --additional-config 中的 enablefusedmc2=2/3 ）扩展到 Atlas A2，并在 A3 上启用 W8A8/W4A8 共享专家融合（ enablefusedmc2=3 ），配合单次分配的 INT8 NZ 权重复用，在 A3 W8A8 P/D 基准测试中实现最高 1.6x–1.8x 的端到端吞吐，同时释放 NPU 内存用于 KV cache。将量化 all-reduce（ --additional-config 中的 quantizedallreduceconfig.enable=true ，参见 附加配置 ）扩展到 950DT，支持 MXFP8（默认）和 INT8，以减少大 BF16 数据量下的集合通信量。 [#22902](https://github.com/vllm-project/vllm-ascend/issues/22902) [#22207](https://github.com/vllm-project/vllm-ascend/issues/22207) [#22128](https://github.com/vllm-project/vllm-ascend/issues/22128) [#23642](https://github.com/vllm-project/vllm-ascend/issues/23642) [#21508](https://github.com/vllm-project/vllm-ascend/issues/21508)
- 内存卸载： 新增实验性的 HiSparse 主机侧 KV 卸载，用于 950DT 和 A2/A3 上的稀疏 MLA/SFA（在 --attention-config 中通过 HiSparseConnector 配置 hisparseconfig ，参见 HiSparse 指南 ），以将长上下文容量扩展至 HBM 之外。在单台 950PR/950DT 设备上新增无损精确的 MoE 专家卸载（ --additional-config 中的 expertoffloadconfig.enabled=true 和 numdeviceexperts ，参见 附加配置 ），使完整专家权重超出 NPU 内存的 MoE 模型也能以单卡提供服务。 [#20926](https://github.com/vllm-project/vllm-ascend/issues/20926) [#22062](https://github.com/vllm-project/vllm-ascend/issues/22062) [#18604](https://github.com/vllm-project/vllm-ascend/issues/18604)
- 模型加载： 新增 BigTensorLoader 快照快速恢复（ --load-format bigtensorloader 配合 --model-loader-extra-config '{"fastrestore": true, "checkpointpath": "<dir>"}' ），缓存各 rank 后处理后的设备权重，并在重启时通过 mmap 和批量 H2D 恢复它们，从而跳过 safetensors 解析、量化重排和 NZ 转换（在昇腾910上 loadmodel 快 2x–7.7x，且输出完全一致）。 [#16734](https://github.com/vllm-project/vllm-ascend/issues/16734)

##### 功能特性

- 扩展 EPLB，支持静态专家放置（ eplbconfig.mode="static" ）、自动导出最优放置方案（ --additional-config 中的 eplbconfig.expertplacementpath ）以及 Model Runner V2 监控指标（参见 EPLB 指南 ）。 [#22895](https://github.com/vllm-project/vllm-ascend/issues/22895) [#21260](https://github.com/vllm-project/vllm-ascend/issues/21260) [#22248](https://github.com/vllm-project/vllm-ascend/issues/22248)
- 扩展 MooncakeConnectorV2，在 P/D 分离部署中支持分层 Push 传输、跨层 KV 共享以及基于心跳的 KV 保留（ kvconnectorextraconfig 中的 kvleaseduration ，参见 P/D 分离 ）。 [#21690](https://github.com/vllm-project/vllm-ascend/issues/21690) [#21425](https://github.com/vllm-project/vllm-ascend/issues/21425) [#22157](https://github.com/vllm-project/vllm-ascend/issues/22157)
- 扩展 MooncakePushConnector，支持 MLA KV 传输的 DCP 以及 Prefill 侧 KVPP。 [#21622](https://github.com/vllm-project/vllm-ascend/issues/21622) [#21805](https://github.com/vllm-project/vllm-ascend/issues/21805)
- 新增实验性 HiSparse KV 卸载（通过 --attention-config 中的 hisparseconfig 配合 HiSparseConnector 开启，参见 HiSparse 指南 ），支持 PCP、AscendStore KV Cache Pool 集成，以及通过 Mooncake MemFabric Pull 和分层 Push 实现 P/D 分离。 [#20926](https://github.com/vllm-project/vllm-ascend/issues/20926) [#22062](https://github.com/vllm-project/vllm-ascend/issues/22062) [#21892](https://github.com/vllm-project/vllm-ascend/issues/21892) [#21924](https://github.com/vllm-project/vllm-ascend/issues/21924) [#23422](https://github.com/vllm-project/vllm-ascend/issues/23422) [#22109](https://github.com/vllm-project/vllm-ascend/issues/22109) [#24282](https://github.com/vllm-project/vllm-ascend/issues/24282)
- 扩展静态算子与 SuperKernel 的图执行能力：在默认的 PIECEWISE cudagraph 模式下启用静态算子编译与 SuperKernel 编译（在 DeepSeek 系列 MoE 模型上使短输入冷 Prefill 的 TTFT 提升 5%–10%），并为 Breakable ACLGraph 新增预热期静态算子编译（参见 图模式指南 ）。 [#21921](https://github.com/vllm-project/vllm-ascend/issues/21921) [#21373](https://github.com/vllm-project/vllm-ascend/issues/21373)

##### 性能

- KV Cache Pool: 在某一层的加载完成后更早地启动下一层预取，并降低了长上下文 Mooncake P/D 请求的调度器 CPU 开销（自动生效，无需修改配置）。 [#23107](https://github.com/vllm-project/vllm-ascend/issues/23107) [#22167](https://github.com/vllm-project/vllm-ascend/issues/22167)
- Sparse attention: 通过将 KV cache 扫描范围限制在候选块内，降低了稀疏注意力的索引开销，并加速了稀疏候选的排序、裁剪和地址准备。 [#21394](https://github.com/vllm-project/vllm-ascend/issues/21394) [#21584](https://github.com/vllm-project/vllm-ascend/issues/21584) [#22316](https://github.com/vllm-project/vllm-ascend/issues/22316)

##### 依赖项

- 上游 vLLM ：v0.34.0。
- CANN ：9.3.020261128161700（已预装于 v0.34.0rc1 发布镜像和 CANN 基础镜像 swr.cn-north-12.myhuaweicloud.com/atlasinference/cann:9.3.020261128161700- 中）。
- PyTorch / TorchNPU ：2.10.0 / 2.10.0.post7。
- Triton Ascend ：3.6.0.post2。
- mooncake-transfer-engine-npu ：0.3.14.post1。
- flash-linear-attention-npu ：26.11.0.dev20261126（从昇腾 nightly PyPI 源 https://repo.huaweicloud.com/ascend/repos/pypi/nightly 安装 flash-linear-attention-npu-{a2,a3,a5}==26.11.0.dev20261126 ）。
- flash-attn-npu ：0.6.0。
- memfabric-hybrid / memcache-hybrid ：1.3.1 / 1.3.1。
- ray ：>= 2.47.1, <= 2.48.0。
- Python ：3.12（发布镜像基础版本）。

##### 弃用与配置变更

- 即将废弃的模型 ：以下模型将在 v0.34.0 中从积极维护的模型集合中移除。其 CI 和夜间测试覆盖将不再维护，最新的 main 分支也不再接收针对这些模型的兼容性修复或特性维护。包含这些模型的早期版本和候选发布版本仍可用于部署和自定义开发：
- Qwen3-32B
- Model Runner V1 已被移除；Model Runner V2 现在是唯一的 runner。现在设置 VLLMUSEV2MODELRUNNER=0 、 rejectionsamplerconfig.enableblockverify （请改用 enableentropyverify ）、 additionalconfig.draftwindowsize ，或使用仅 V1 支持的投机方法（ suffix 、 customclass 、EAGLE paralleldrafting ），都会在启动时失败（参见 附加配置 和 投机解码 ）。 [#20097](https://github.com/vllm-project/vllm-ascend/issues/20097) [#22307](https://github.com/vllm-project/vllm-ascend/issues/22307)
- 动态 chunk size CPP 及其 --additional-config 中的 schedulerconfig.profilingchunkconfig （以及旧版顶层 profilingchunkconfig ）选项已被移除，遵循 v0.32.0 中的弃用说明（参见 附加配置 ）。 [#21310](https://github.com/vllm-project/vllm-ascend/issues/21310)
- 已移除对 GQA/MQA 目标模型的 DCP 支持，遵循 v0.32.0 中的弃用说明。对于 GQA/MQA 目标，请设置 decodecontextparallelsize=1 ；MLA/SFA DCP 仍受支持（参见 上下文并行指南 ）。 [#21737](https://github.com/vllm-project/vllm-ascend/issues/21737)
- 旧版 SimpleCPUOffloadConnector 已被移除。CPU KV 卸载请使用 OffloadingConnector ；如果已启用 VLLMUSESIMPLEKVOFFLOAD ，请取消设置（参见 KV Cache CPU 卸载指南 ）。 [#21276](https://github.com/vllm-project/vllm-ascend/issues/21276)
- AscendStore 在 kvconnectorextraconfig 中用 enablelookup （在 Decode 上默认禁用）替换 consumeristoload ，用 savedecodecache 替换 consumeristoput ；旧版键现在会报错（参见 KV Cache Pool（Ascend Store） ）。 [#22713](https://github.com/vllm-project/vllm-ascend/issues/22713)
- --additional-config 中的 quantizedallreduceconfig.minnumel 现在默认值为 null ，而非 16777216 ，从而按 TP 选择 A2 INT8 阈值（TP=2 时为 16 MiB，TP=4 时为 32 MiB，TP=8 时为 60 MiB；在超过 60 MiB 门限时可将 A2 TP=8 的 TTFT 降低 1.9%–4.7%），而 mxfp8 保持其 32 MiB 默认值。显式指定 minnumel 会覆盖默认值，在 950DT 上强制使用 int8 时必须指定（参见 附加配置 ）。 [#22085](https://github.com/vllm-project/vllm-ascend/issues/22085)
- disablepaddeddrafterbatch 投机解码选项已被移除。请从现有的 --speculative-config 配置中删除该项（参见 投机解码 ）。 [#22198](https://github.com/vllm-project/vllm-ascend/issues/22198)
- 昇腾混合缓存和 AscendStore 现在会应用 --prefix-cache-retention-interval 。将其设置为 None 可保留原有的稠密缓存保留行为；如果省略，则应用上游默认值 0 （参见 KV Cache Pool（Ascend Store） ）。 [#21229](https://github.com/vllm-project/vllm-ascend/issues/21229) [#18776](https://github.com/vllm-project/vllm-ascend/issues/18776)
- MooncakeConnectorV1 现在会在启动时拒绝 kvrole="kvboth" 。请在 Prefill 上使用 kvproducer ，在 Decode 上使用 kvconsumer （参见 P/D 分离 ）。 [#21138](https://github.com/vllm-project/vllm-ascend/issues/21138)
- Mooncake V2 Pull 现在使用心跳续约来保留 KV cache，而不再使用固定的 480 秒超时。 kvconnectorextraconfig 中新增的 kvleaseduration 选项默认值为 120 秒，且 Prefill 与 Decode 上的取值必须一致。请使用该选项而非 VLLMMOONCAKEABORTREQUESTTIMEOUT 来实现 Pull 的 KV 保留，并先升级 Prefill 再升级 Decode（参见 P/D 分离 ）。 [#21425](https://github.com/vllm-project/vllm-ascend/issues/21425)
- Mooncake V2 Pull 现在在 kvconnectorextraconfig 中默认使用 pulltransfermode="request" ，允许每个请求在自身的 KV 传输完成后立即继续。设置 pulltransfermode="batch" 可恢复先前等待同一批次中所有传输完成的行为（参见 P/D 分离 ）。 [#20903](https://github.com/vllm-project/vllm-ascend/issues/20903)
- 当省略 kvconnectorextraconfig.qospriority 时，P/D 分离和 KV 池化现在会保留环境 QoS 设置；将其设置为 1 可保留先前的隐式 P/D 优先级（接受 0 – 7 的取值；参见 P/D 分离 和 KV Cache Pool（Ascend Store） ）。 [#22334](https://github.com/vllm-project/vllm-ascend/issues/22334)
- --additional-config 中的 megamoemaxtokens 现在默认值为 0 ，允许 MegaMoE 自动计算其缓冲区容量。显式的正值仍会覆盖默认值；普通 MC2 保留其 65536 回退值（参见 附加配置 ）。 [#18053](https://github.com/vllm-project/vllm-ascend/issues/18053)
- 在 --additional-config 中新增 sparsekvoffloadconfig.storeportbase ，以避免稀疏 KV 卸载服务之间的端口冲突（DP 组 i 绑定 storeportbase + i ；默认值仍为 8500 ；参见 附加配置 ）。 [#21769](https://github.com/vllm-project/vllm-ascend/issues/21769)
- 在升级使用 PP、PCP 或共享 DCP 的受影响 KV Cache Pool 部署时，请一并更新所有缓存读取方和写入方，并使用空的缓存池或全新的缓存命名空间（参见 KV Cache Pool（Ascend Store） ）。 [#22216](https://github.com/vllm-project/vllm-ascend/issues/22216) [#20856](https://github.com/vllm-project/vllm-ascend/issues/20856)

##### 文档

- 新增适用于 A3 和 950DT 的 MiniMax-M3.1-Flash 部署配方。更新 A3 P/D 与 KV Cache Pool 服务配置，并修正多节点网络设置说明。 [#22617](https://github.com/vllm-project/vllm-ascend/issues/22617) [#22701](https://github.com/vllm-project/vllm-ascend/issues/22701) [#22739](https://github.com/vllm-project/vllm-ascend/issues/22739)
- 扩充 950DT 的 Step-5-Preview 部署指南，新增 P/D 服务、KV Cache Pool、文本与图像请求示例，以及精度与性能评估说明。 [#22975](https://github.com/vllm-project/vllm-ascend/issues/22975)
- 新增 Qwen GDN 与 Kimi KDA RecoverSSM 使用文档，涵盖投机解码、前缀缓存及 Mooncake P/D 部署要求。 [#23006](https://github.com/vllm-project/vllm-ascend/issues/23006) [#21549](https://github.com/vllm-project/vllm-ascend/issues/21549)
- 新增 HiSparse KV 卸载使用文档，涵盖部署配置、PCP 支持及 KV Cache Pool 集成。扩充 CPU KV 卸载指南，补充共享内存锁定说明。 [#20926](https://github.com/vllm-project/vllm-ascend/issues/20926) [#22062](https://github.com/vllm-project/vllm-ascend/issues/22062) [#21892](https://github.com/vllm-project/vllm-ascend/issues/21892) [#21924](https://github.com/vllm-project/vllm-ascend/issues/21924) [#21101](https://github.com/vllm-project/vllm-ascend/issues/21101)
- 扩充图模式指南，涵盖图预热及 PIECEWISE 执行期间的静态内核编译。 [#21373](https://github.com/vllm-project/vllm-ascend/issues/21373) [#21921](https://github.com/vllm-project/vllm-ascend/issues/21921)
- 新增 NPU 设备选择与 Ascend Docker Runtime 设置指南。扩充 Mooncake P/D 说明，涵盖网络接口选择、950DT 通信配置、KV 保留与传输设置及 Decode 健康检查。 [#21723](https://github.com/vllm-project/vllm-ascend/issues/21723) [#21712](https://github.com/vllm-project/vllm-ascend/issues/21712) [#23136](https://github.com/vllm-project/vllm-ascend/issues/23136) [#22936](https://github.com/vllm-project/vllm-ascend/issues/22936) [#23021](https://github.com/vllm-project/vllm-ascend/issues/23021) [#21425](https://github.com/vllm-project/vllm-ascend/issues/21425) [#20903](https://github.com/vllm-project/vllm-ascend/issues/20903) [#22557](https://github.com/vllm-project/vllm-ascend/issues/22557)
- 新增 Triton 算子贡献、昇腾 JIT 预热及依赖版本维护指南。 [#21201](https://github.com/vllm-project/vllm-ascend/issues/21201) [#21136](https://github.com/vllm-project/vllm-ascend/issues/21136)

##### 稳定性与错误修复

- 修复了涉及 draft 权重加载、QuaRot 对齐被静默跳过、块拒绝采样偏差、细粒度 LM-head TP、图填充（graph padding）和 DP rank 空闲的投机解码失败问题，以及使用 PP 和 EP 时 EAGLE3 prefill 停滞的问题。 [#17095](https://github.com/vllm-project/vllm-ascend/issues/17095) [#21333](https://github.com/vllm-project/vllm-ascend/issues/21333) [#23439](https://github.com/vllm-project/vllm-ascend/issues/23439) [#23102](https://github.com/vllm-project/vllm-ascend/issues/23102) [#22074](https://github.com/vllm-project/vllm-ascend/issues/22074) [#22156](https://github.com/vllm-project/vllm-ascend/issues/22156) [#22350](https://github.com/vllm-project/vllm-ascend/issues/22350) [#22231](https://github.com/vllm-project/vllm-ascend/issues/22231) [#22752](https://github.com/vllm-project/vllm-ascend/issues/22752)
- 修复了 Mooncake/Memcache 前缀恢复后输出不正确、PCP/DCP 混合前缀恢复、过期滑动窗口缓存保存、大型共享缓存视图中的 FP8 indexer 写入，以及稀疏 KV 卸载中的跨请求缓存复用和 PCP 填充等问题。 [#22488](https://github.com/vllm-project/vllm-ascend/issues/22488) [#23195](https://github.com/vllm-project/vllm-ascend/issues/23195) [#23873](https://github.com/vllm-project/vllm-ascend/issues/23873) [#20810](https://github.com/vllm-project/vllm-ascend/issues/20810) [#20853](https://github.com/vllm-project/vllm-ascend/issues/20853) [#23179](https://github.com/vllm-project/vllm-ascend/issues/23179) [#23774](https://github.com/vllm-project/vllm-ascend/issues/23774) [#20914](https://github.com/vllm-project/vllm-ascend/issues/20914) [#23442](https://github.com/vllm-project/vllm-ascend/issues/23442) [#24187](https://github.com/vllm-project/vllm-ascend/issues/24187)
- 修复了 KV Cache Pool 启动挂起、C8-MXFP/Mamba 初始化失败、逐层前缀丢失或不可读，以及跨阶段缓存传输和缓存可用性通知不完整等问题。 [#22216](https://github.com/vllm-project/vllm-ascend/issues/22216) [#22394](https://github.com/vllm-project/vllm-ascend/issues/22394) [#21575](https://github.com/vllm-project/vllm-ascend/issues/21575) [#22514](https://github.com/vllm-project/vllm-ascend/issues/22514) [#20538](https://github.com/vllm-project/vllm-ascend/issues/20538) [#23067](https://github.com/vllm-project/vllm-ascend/issues/23067) [#21683](https://github.com/vllm-project/vllm-ascend/issues/21683) [#22834](https://github.com/vllm-project/vllm-ascend/issues/22834)
- 修复了在 DCP/PP 和 MultiConnector 下的 Mooncake KV 路由与缓存转换、滑动窗口续接不正确，以及 P/D 代理中流式响应被丢弃的问题。 [#22599](https://github.com/vllm-project/vllm-ascend/issues/22599) [#18476](https://github.com/vllm-project/vllm-ascend/issues/18476) [#21690](https://github.com/vllm-project/vllm-ascend/issues/21690) [#22270](https://github.com/vllm-project/vllm-ascend/issues/22270) [#22787](https://github.com/vllm-project/vllm-ascend/issues/22787)
- 修复了长前缀缓存命中后异步 prefill 停滞、多模态启动与请求失败，以及 DP rank 空闲时细粒度 embedding TP 挂起的问题。 [#21107](https://github.com/vllm-project/vllm-ascend/issues/21107) [#22530](https://github.com/vllm-project/vllm-ascend/issues/22530) [#22206](https://github.com/vllm-project/vllm-ascend/issues/22206) [#22542](https://github.com/vllm-project/vllm-ascend/issues/22542) [#22200](https://github.com/vllm-project/vllm-ascend/issues/22200)
- 修复了 MiniMax-M3 视觉编码器编译失败和 SparseFlashMLA 元数据失败的问题。修正了 batch 不变初始化、ACL 图捕获和 RMSNorm 执行的问题。 [#19129](https://github.com/vllm-project/vllm-ascend/issues/19129) [#21588](https://github.com/vllm-project/vllm-ascend/issues/21588) [#22383](https://github.com/vllm-project/vllm-ascend/issues/22383) [#21527](https://github.com/vllm-project/vllm-ascend/issues/21527) [#21176](https://github.com/vllm-project/vllm-ascend/issues/21176) [#21057](https://github.com/vllm-project/vllm-ascend/issues/21057)
- 修复了 TP 下的 W4A8-MXFP 加载、量化 MoE router-gate 启动失败，以及 NZ 格式量化权重的 EPLB 传输问题。 [#21399](https://github.com/vllm-project/vllm-ascend/issues/21399) [#23230](https://github.com/vllm-project/vllm-ascend/issues/23230) [#21316](https://github.com/vllm-project/vllm-ascend/issues/21316)
- 修复了 PCP/DP 设备分配、 --device-ids 之外发生非预期的 NPU 初始化、worker 健康检查的 NPU 卡映射、非 root 用户的算子加载，以及 API 服务器日志目录处理等问题。 [#23428](https://github.com/vllm-project/vllm-ascend/issues/23428) [#22495](https://github.com/vllm-project/vllm-ascend/issues/22495) [#23272](https://github.com/vllm-project/vllm-ascend/issues/23272) [#21887](https://github.com/vllm-project/vllm-ascend/issues/21887) [#22482](https://github.com/vllm-project/vllm-ascend/issues/22482)

#### v0.32.0rc1 · 2026.11.10（中文）

##### 亮点

- MiniMax-M3.1-Flash： 在 A3 和 950DT 上新增对 MiniMax-M3.1-Flash 的支持，包括 W8A8/MXFP8 部署配置、单节点与 P/D 分离推理、原生 DSpark 推测解码，以及在 A3 上可选的 FlashAttention-3 执行。改进了 MXFP8 MoE 量化正确性、推理行为和多模态执行稳定性。 [#19723](https://github.com/vllm-project/vllm-ascend/issues/19723) [#20067](https://github.com/vllm-project/vllm-ascend/issues/20067) [#20691](https://github.com/vllm-project/vllm-ascend/issues/20691) [#20120](https://github.com/vllm-project/vllm-ascend/issues/20120) [#20468](https://github.com/vllm-project/vllm-ascend/issues/20468) [#20445](https://github.com/vllm-project/vllm-ascend/issues/20445) [#20935](https://github.com/vllm-project/vllm-ascend/issues/20935)
- GLM-5.3-Flash： 提升了 PCP 正确性和与 torch.compile 的兼容性，包括修复 KPool 查询对齐、解码复制和打包 KV-cache 布局。启用了静态内核编译，优化了 KDA RecoverSSM 状态更新，并新增可选的 FP8 KeyPool Lightning Indexer 缓存支持。 [#20473](https://github.com/vllm-project/vllm-ascend/issues/20473) [#20513](https://github.com/vllm-project/vllm-ascend/issues/20513) [#20503](https://github.com/vllm-project/vllm-ascend/issues/20503) [#20524](https://github.com/vllm-project/vllm-ascend/issues/20524) [#20447](https://github.com/vllm-project/vllm-ascend/issues/20447)
- Attention 内核： 通过消除冗余的无 RoPE 计算、改进稀疏 KV 收集和地址缓存，并减少数据移动开销，优化了 A2/A3 上的 INT8 量化稀疏 Flash Attention (QSFA)。通过在核内直接初始化填充的 TND 输出行并移除冗余的逐层输出掩码，提升了 A2/A3 和 950DT 上 SFA 的正确性和性能。 [#20584](https://github.com/vllm-project/vllm-ascend/issues/20584) [#20578](https://github.com/vllm-project/vllm-ascend/issues/20578)
- KV Cache 与传输： 通过将外部 KV 加载与注意力执行同步并启用后续层预取，提升了逐层 MLA KV-cache 传输的正确性和可靠性。在 950DT 上为 GLM-5.3-Flash CANN KeyPool 新增可选的 FP8 Lightning Indexer 键缓存支持，以降低缓存内存消耗。 [#20477](https://github.com/vllm-project/vllm-ascend/issues/20477) [#20447](https://github.com/vllm-project/vllm-ascend/issues/20447)

##### 功能特性

- 将 Model Runner V2 设为支持的昇腾配置的默认执行路径，并扩展了对仅编码器、编码器-解码器、池化和混合编码器模型的兼容性。 [#17681](https://github.com/vllm-project/vllm-ascend/issues/17681) [#19159](https://github.com/vllm-project/vllm-ascend/issues/19159) [#18995](https://github.com/vllm-project/vllm-ascend/issues/18995) [#20710](https://github.com/vllm-project/vllm-ascend/issues/20710)
- 新增了对 GLM-5.3-Flash KDA RecoverSSM 的支持，具备循环状态验证与恢复能力，并扩展了与前缀缓存、PCP 和 AscendStore 缓存复用的兼容性。 [#20128](https://github.com/vllm-project/vllm-ascend/issues/20128) [#20131](https://github.com/vllm-project/vllm-ascend/issues/20131) [#20369](https://github.com/vllm-project/vllm-ascend/issues/20369) [#21059](https://github.com/vllm-project/vllm-ascend/issues/21059)
- 为 GLM-5.3-Flash 主干网络和 MTP 草稿模型启用了 torch.compile，提升了与编译执行和基于图的推理执行的兼容性。 [#19076](https://github.com/vllm-project/vllm-ascend/issues/19076)
- 扩展了 Mooncake 逐层 KV 缓存传输，支持组件感知的缓存处理，提升了与混合注意力、循环状态和分布式预填充-解码配置的兼容性。 [#20625](https://github.com/vllm-project/vllm-ascend/issues/20625)
- 新增可选的 Prefill 会话亲和性，以提升分布式部署中多轮请求的前缀缓存复用。 [#19708](https://github.com/vllm-project/vllm-ascend/issues/19708)
- 扩展了量化和专家负载均衡支持，为 W4A8-MXFP 和 W8A8-MXFP8 MoE 模型提供 ModelSlim W4A8 Dynamic Linear 和 EPLB 兼容性。 [#20507](https://github.com/vllm-project/vllm-ascend/issues/20507) [#20713](https://github.com/vllm-project/vllm-ascend/issues/20713) [#20847](https://github.com/vllm-project/vllm-ascend/issues/20847)
- 扩展了 MiniMax 投机解码，为 MiniMax-M3.1-Flash 提供原生 DSpark 草稿支持，并在昇腾 950DT 上为兼容的 MiniMax-M3 草稿配置提供 FlashAttention 执行。 [#20691](https://github.com/vllm-project/vllm-ascend/issues/20691) [#19537](https://github.com/vllm-project/vllm-ascend/issues/19537)

##### 性能

- 优化 Model Runner V2 的 UVA 缓冲区管理，降低 CPU 跟踪开销并改善异步内存传输，加速长提示词的请求准备过程。 [#20542](https://github.com/vllm-project/vllm-ascend/issues/20542)
- 通过消除不必要的 no-RoPE 计算，并优化稀疏 KV-cache 访问与数据准备，提升 A2/A3 上 INT8 量化稀疏 Flash Attention（QSFA）的性能。 [#20584](https://github.com/vllm-project/vllm-ascend/issues/20584)
- 通过在内核中直接初始化填充输出、消除冗余的输出掩码，提升 A2/A3 和 950DT 上 GLM-5.3-Flash 注意力的正确性和性能。 [#20578](https://github.com/vllm-project/vllm-ascend/issues/20578)
- 通过降低内存写入开销、提升循环状态处理效率，优化 950DT 上 GLM-5.3-Flash KDA RecoverSSM 的状态更新。 [#20524](https://github.com/vllm-project/vllm-ascend/issues/20524)

##### 依赖项

- 上游 vLLM ：v0.32.0。
- CANN ：9.2.1。
- PyTorch / TorchNPU ：2.10.0 / 2.10.0.post7。
- Triton Ascend ：3.6.0.post2，适用于 A2、A3 和昇腾 950；Atlas 300I DUO 不支持 Triton Ascend。
- mooncake-transfer-engine-npu ：0.3.14.rc1。
- flash-linear-attention-npu ：v26.9.1-release。
- memfabric-hybrid / memcache-hybrid ：1.3.0 / 1.3.0。
- ray ：>= 2.47.1，<= 2.48.0。
- Python ：3.12（发布镜像基础版本）。

##### 弃用与配置变更

- 当未设置 VLLMUSEV2MODELRUNNER 时，Model Runner V2 现已成为默认选项，对于不支持的配置会自动回退到 Model Runner V1。用户可通过分别设置 VLLMUSEV2MODELRUNNER=0 或 VLLMUSEV2MODELRUNNER=1 来显式选择 Model Runner V1 或 V2。 [#17681](https://github.com/vllm-project/vllm-ascend/issues/17681)
- 通过 attentionconfig.indexerkvdtype 为 GLM-5.3-Flash 新增可选的 FP8 和 INT8 pooled-indexer KV-cache 配置，同时保留 BF16 作为默认值。FP8 在 950DT 上受支持，INT8 则仅限 A3 使用。 [#20447](https://github.com/vllm-project/vllm-ascend/issues/20447) [#20601](https://github.com/vllm-project/vllm-ascend/issues/20601)
- 动态分块大小的分块流水线并行（Chunked Pipeline Parallelism，CPP）自 v0.32.0 起已废弃，并已进入退场流程。在现代稀疏注意力和线性注意力模型中，动态分块带来的收益微乎其微，却会引入大量调度与性能分析方面的维护开销。详情与迁移指引请参见 RFC [#21304](https://github.com/vllm-project/vllm-ascend/issues/21304) 。
- 面向 GQA 模型的解码上下文并行（Decode Context Parallelism，DCP）自 v0.32.0 起已废弃，并已进入退场流程。GQA 模型天然会在各 TP rank 间切分 KV head，很少需要多节点 KV 切分；在投机解码中，GQA 草稿模型保持原生 TP 切分，无需 DCP。详情请参见 RFC [#21305](https://github.com/vllm-project/vllm-ascend/issues/21305) 。

##### 文档

- 新增 MiniMax-M3.1-Flash 针对 A3 和 Ascend 950DT系列产品的部署指南与支持矩阵，涵盖 W8A8/MXFP8 权重、DSpark 投机解码、单节点服务以及 P/D 部署。 [#19723](https://github.com/vllm-project/vllm-ascend/issues/19723)
- 新增 GLM KDA RecoverSSM 使用文档，包括 A3/950DT 配置、执行模式限制以及 Mooncake P/D 要求，并更新了前缀缓存指引。修正了 GLM 在专家并行、代理配置和 P/D 服务方面的部署示例。 [#20134](https://github.com/vllm-project/vllm-ascend/issues/20134) [#20369](https://github.com/vllm-project/vllm-ascend/issues/20369) [#20183](https://github.com/vllm-project/vllm-ascend/issues/20183)

##### 稳定性与错误修复

- 修复了 Model Runner V2 在处理包含非 Tensor 组件的混合缓存结构时 KV Cache 初始化失败的问题。 [#19598](https://github.com/vllm-project/vllm-ascend/issues/19598)
- 修复了 GLM-5.3-Flash 的 PCP 执行与编译 prefill 问题，提升了分布式注意力以及混合 prefill/decode 负载下的正确性。 [#20513](https://github.com/vllm-project/vllm-ascend/issues/20513) [#20473](https://github.com/vllm-project/vllm-ascend/issues/20473)
- 修复了 GLM-5.3-Flash 的 RecoverSSM 状态同步与 EPLB 初始化问题，提升了分布式推理与量化 MoE 执行的可靠性。 [#20735](https://github.com/vllm-project/vllm-ascend/issues/20735) [#20720](https://github.com/vllm-project/vllm-ascend/issues/20720)
- 通过修复加载同步、传输计划过期、物理块跟踪和分段数据传输等问题，提升了 Mooncake 与 KVPP 逐层 KV-cache 传输的可靠性。 [#19484](https://github.com/vllm-project/vllm-ascend/issues/19484) [#19785](https://github.com/vllm-project/vllm-ascend/issues/19785) [#19070](https://github.com/vllm-project/vllm-ascend/issues/19070) [#19273](https://github.com/vllm-project/vllm-ascend/issues/19273) [#20477](https://github.com/vllm-project/vllm-ascend/issues/20477)
- 通过修复请求抢占处理、传输引擎初始化失败、调度器挂起和请求清理不完整等问题，提升了 KV Cache Pool 与 Mooncake 的恢复能力。 [#19693](https://github.com/vllm-project/vllm-ascend/issues/19693) [#19086](https://github.com/vllm-project/vllm-ascend/issues/19086) [#18017](https://github.com/vllm-project/vllm-ascend/issues/18017) [#20605](https://github.com/vllm-project/vllm-ascend/issues/20605)
- 修复了涉及 RoPE padding 和 KV-cache 读取的 MLA prefill 正确性问题，并防止了 KV-cache 传输过程中 C8 量化 scale 被破坏。 [#18798](https://github.com/vllm-project/vllm-ascend/issues/18798) [#19064](https://github.com/vllm-project/vllm-ascend/issues/19064)
- 修复了涉及 BF16 SwiGLU、GBSA 静态 kernel 选择以及缓存图加载的编译与图初始化问题，提升了与 Triton Ascend 3.6.0 的兼容性。 [#19519](https://github.com/vllm-project/vllm-ascend/issues/19519) [#19317](https://github.com/vllm-project/vllm-ascend/issues/19317) [#19177](https://github.com/vllm-project/vllm-ascend/issues/19177)
- 修复了在受支持的昇腾硬件上涉及 QSFA 静态 kernel、非 Triton RoPE 兼容性以及 Qwen PLE prefill 编译的注意力 kernel 执行问题。 [#20662](https://github.com/vllm-project/vllm-ascend/issues/20662) [#20770](https://github.com/vllm-project/vllm-ascend/issues/20770) [#20680](https://github.com/vllm-project/vllm-ascend/issues/20680)
- 修复了 Step-3.5/3.7、GLM-Next 以及混合循环注意力模型中的共享 KV Cache 内存分配与 Mamba 前缀缓存一致性问题。 [#19558](https://github.com/vllm-project/vllm-ascend/issues/19558) [#19457](https://github.com/vllm-project/vllm-ascend/issues/19457) [#20942](https://github.com/vllm-project/vllm-ascend/issues/20942)
- 通过修复专家权重传输、路由一致性、worker 初始化以及流水线并行下的通信选择等问题，提升了 MoE 与 EPLB 的稳定性。 [#18425](https://github.com/vllm-project/vllm-ascend/issues/18425) [#18502](https://github.com/vllm-project/vllm-ascend/issues/18502) [#18878](https://github.com/vllm-project/vllm-ascend/issues/18878) [#19073](https://github.com/vllm-project/vllm-ascend/issues/19073) [#20711](https://github.com/vllm-project/vllm-ascend/issues/20711) [#20490](https://github.com/vllm-project/vllm-ascend/issues/20490)
- 修复了 MegaMoE 配置校验与 MiniMax FlashAttention-3 初始化问题，提升了在受支持的昇腾配置下的兼容性与启动可靠性。 [#20506](https://github.com/vllm-project/vllm-ascend/issues/20506) [#20935](https://github.com/vllm-project/vllm-ascend/issues/20935)

##### 已知问题

- 在 v0.32.0rc1 中，Qwen2-Audio-7B-Instruct 无法初始化，因为 CANN/OPP 没有为其音频处理路径提供受支持的 Conv2D kernel。 [#21487](https://github.com/vllm-project/vllm-ascend/issues/21487)
- 在使用 GLM-5.3-Flash W8A8 的 A3 池化 P/D 部署中，长时间压力测试可能触发 RecoverSSM 投机元数据暂存（staging）错误，导致 D 节点 EngineCore 终止并使服务停滞；根本原因尚未确认。 [#21486](https://github.com/vllm-project/vllm-ascend/issues/21486)
- 在 950DT 上，多前缀的 GLM-5.3-Flash 池化 P/D 工作负载的 D 节点吞吐量可能比 v0.30.0 低约 50%；根本原因正在排查中。 [#21485](https://github.com/vllm-project/vllm-ascend/issues/21485)

#### v0.30.0 · 2026.10.29（中文）

##### 亮点

- GLM-5.3-Flash ：新增 KV Pool 对非逐层池化和 Mooncake 逐层 Mamba 的支持，新增逐层 memcache DRAM/SSD 池化，优化 Triton KPool 和门控 norm，支持 GQA decode 上下文并行和仅 SFA 的 DSA CP，并提供 P/D 和 KV cache 池部署指南。 [#16945](https://github.com/vllm-project/vllm-ascend/issues/16945) [#17287](https://github.com/vllm-project/vllm-ascend/issues/17287) [#17698](https://github.com/vllm-project/vllm-ascend/issues/17698) [#17542](https://github.com/vllm-project/vllm-ascend/issues/17542) [#16478](https://github.com/vllm-project/vllm-ascend/issues/16478) [#17990](https://github.com/vllm-project/vllm-ascend/issues/17990) [#17987](https://github.com/vllm-project/vllm-ascend/issues/17987) [#17773](https://github.com/vllm-project/vllm-ascend/issues/17773) [#17946](https://github.com/vllm-project/vllm-ascend/issues/17946) †
- 废弃清理 ：移除 layer sharding、FlashComm2、多流重叠门控、动态批处理 SLO、权重预取、matmul all-reduce 融合以及 KV Pool 中的 kv offload，以精简代码库。 [#11953](https://github.com/vllm-project/vllm-ascend/issues/11953) [#12117](https://github.com/vllm-project/vllm-ascend/issues/12117) [#11956](https://github.com/vllm-project/vllm-ascend/issues/11956) [#11933](https://github.com/vllm-project/vllm-ascend/issues/11933) [#11949](https://github.com/vllm-project/vllm-ascend/issues/11949) [#12119](https://github.com/vllm-project/vllm-ascend/issues/12119) [#11904](https://github.com/vllm-project/vllm-ascend/issues/11904) †
- FlashMLA decode ：将 FlashMLA decode 与 DCP 和 DSpark 集成，通过 PROLOGV3 路由跨步 MLA cache 写入，使用原生 GatherPa 进行跨步 MLA cache 读取，为 token 融合的 FlashMLA 启用 no-RoPE MLAPO，并在 DCP 下跳过 FlashMLA CPU 长度同步。 [#18758](https://github.com/vllm-project/vllm-ascend/issues/18758) [#18682](https://github.com/vllm-project/vllm-ascend/issues/18682) [#19151](https://github.com/vllm-project/vllm-ascend/issues/19151) [#19155](https://github.com/vllm-project/vllm-ascend/issues/19155) [#19115](https://github.com/vllm-project/vllm-ascend/issues/19115) [#19038](https://github.com/vllm-project/vllm-ascend/issues/19038)
- KV Pool ：为逐层加载新增全局 layer-window 预取、GLM-5.3-Flash Mooncake 逐层支持和 Triton KeyPool cache 适配器；支持打包 SFA C8 逐层传输，并降低查找/可达掩码和页表开销。 [#18975](https://github.com/vllm-project/vllm-ascend/issues/18975) [#18749](https://github.com/vllm-project/vllm-ascend/issues/18749) [#18296](https://github.com/vllm-project/vllm-ascend/issues/18296) [#18716](https://github.com/vllm-project/vllm-ascend/issues/18716) [#18837](https://github.com/vllm-project/vllm-ascend/issues/18837) [#18576](https://github.com/vllm-project/vllm-ascend/issues/18576) [#18245](https://github.com/vllm-project/vllm-ascend/issues/18245)
- PCP 与投机解码 ：支持 PCP 与 PIECEWISE 和 FULLANDPIECEWISE 图，修复 PCP 中的固定 K 投机解码请求分片，并在 KVPP 中支持投机解码。 [#18365](https://github.com/vllm-project/vllm-ascend/issues/18365) [#18312](https://github.com/vllm-project/vllm-ascend/issues/18312) [#18334](https://github.com/vllm-project/vllm-ascend/issues/18334)

##### 功能特性

- 集成 FlashMLA decode 与 DCP 和 DSpark，并通过 PROLOGV3 路由 strided MLA cache 写入。 [#18758](https://github.com/vllm-project/vllm-ascend/issues/18758) [#18682](https://github.com/vllm-project/vllm-ascend/issues/18682)
- 在 V2 worker 中支持 C8 MXFP8 KV cache，并支持 A5 SFA C8 decode 上下文并行。 [#18707](https://github.com/vllm-project/vllm-ascend/issues/18707) [#18321](https://github.com/vllm-project/vllm-ascend/issues/18321)
- 为分层加载新增 KV Pool 全局层窗口预取，并新增 Triton KeyPool cache 适配器。 [#18975](https://github.com/vllm-project/vllm-ascend/issues/18975) [#18296](https://github.com/vllm-project/vllm-ascend/issues/18296)
- 回合移植 GLM-5.3-Flash Mooncake 分层支持，并打包 SFA C8 分层传输。 [#18749](https://github.com/vllm-project/vllm-ascend/issues/18749) [#18716](https://github.com/vllm-project/vllm-ascend/issues/18716)
- 支持 PIECEWISE 和 FULLANDPIECEWISE 图下的 PCP，并修复 PCP 中 fixed-K 投机解码请求分片。 [#18365](https://github.com/vllm-project/vllm-ascend/issues/18365) [#18312](https://github.com/vllm-project/vllm-ascend/issues/18312)
- 在 KVPP 中支持投机解码和 MultiConnector。 [#18334](https://github.com/vllm-project/vllm-ascend/issues/18334) [#18633](https://github.com/vllm-project/vllm-ascend/issues/18633)
- 为 Model Runner V2 新增直接 msprobe dump 支持，并为基准测试新增大于等于（ge）精度校验模式。 [#18557](https://github.com/vllm-project/vllm-ascend/issues/18557) [#18412](https://github.com/vllm-project/vllm-ascend/issues/18412)

##### 硬件与算子支持

- 为 GLM-5.3-Flash 回合移植 CANN pooled indexing。 [#18289](https://github.com/vllm-project/vllm-ascend/issues/18289)
- 在 A5 自定义 kernel 构建中包含 SparseFlashAttention，并打包共享头文件以支持独立 kernel 编译。 [#18310](https://github.com/vllm-project/vllm-ascend/issues/18310) [#18693](https://github.com/vllm-project/vllm-ascend/issues/18693)
- 在 EPLB 中，昇腾 950 上的专家权重更新改用内存拷贝。 [#19043](https://github.com/vllm-project/vllm-ascend/issues/19043)

##### 性能

- 在跨步 MLA 缓存读取中使用原生 GatherPa，并在 DCP 以及经过审计的投机解码中跳过 FlashMLA CPU 长度同步。 [#19151](https://github.com/vllm-project/vllm-ascend/issues/19151) [#19115](https://github.com/vllm-project/vllm-ascend/issues/19115) [#19038](https://github.com/vllm-project/vllm-ascend/issues/19038)
- 在 PP 与 DSA-CP 中保持 GLM V1 SP token 布局不变。 [#18929](https://github.com/vllm-project/vllm-ascend/issues/18929) [#18671](https://github.com/vllm-project/vllm-ascend/issues/18671)
- 降低 KV Pool 查找与 reachable-mask 开销，跨层缓存层无关的掩码 block run，并跳过不可见的 KPool 页表加载。 [#18837](https://github.com/vllm-project/vllm-ascend/issues/18837) [#18245](https://github.com/vllm-project/vllm-ascend/issues/18245) [#18576](https://github.com/vllm-project/vllm-ascend/issues/18576)
- 在 MoE 中使用带 FP32 累加的 BF16 router GEMM，并融合共享的 W8A8 MXFP 激活量化。 [#18820](https://github.com/vllm-project/vllm-ascend/issues/18820) [#18678](https://github.com/vllm-project/vllm-ascend/issues/18678)
- 支持最长 256k token 的融合 MiniMax 稀疏 prepare，并融合 MiniMax-M3 A3 index TopK 辅助函数。 [#18660](https://github.com/vllm-project/vllm-ascend/issues/18660) [#18323](https://github.com/vllm-project/vllm-ascend/issues/18323)
- 在 DSA 中对 PCP decode O 投影使用激活交换，并优化了 hcpre 内核。 [#18537](https://github.com/vllm-project/vllm-ascend/issues/18537) [#18347](https://github.com/vllm-project/vllm-ascend/issues/18347)

##### 依赖项

- 上游 vLLM ：v0.30.0。
- CANN ：9.2.1。
- PyTorch / TorchNPU ：2.10.0 / 2.10.0.post7。
- Triton Ascend ：3.6.0.post2，适用于 A2、A3 和昇腾 950；Atlas 300I Duo 不支持 Triton Ascend。
- mooncake-transfer-engine-npu ：0.3.14-rc1。
- flash-linear-attention-npu ：v26.9.1-release。
- memfabric-hybrid / memcache-hybrid ：1.3.0 / 1.3.0。
- ray ：>= 2.47.1，<= 2.48.0。
- Python ：3.12（发布镜像基础版本）。

##### 弃用与配置变更

- MRV1 将跟随上游，并在下个版本中移除。同时，一些仅兼容 MRV1 的外部接口也将被废弃。具体细节请参考 附加配置文档 。
- 回退了 A3 GMM 反量化 SiTU 量化融合。 [#18927](https://github.com/vllm-project/vllm-ascend/issues/18927)
- 移除了 StoreKVBlock 优化和 c8enablereshapeoptim 开关，并移除了冗余的稀疏 KV offload 配置。 [#18301](https://github.com/vllm-project/vllm-ascend/issues/18301) [#18271](https://github.com/vllm-project/vllm-ascend/issues/18271)
- 在投机解码中禁用了针对 eager draft 模型的 torch.compile。 [#18487](https://github.com/vllm-project/vllm-ascend/issues/18487)
- 由于部分旧模型的使用量逐渐下降，并考虑到维护成本，我们将逐步停止支持这些旧模型。具体信息请参考 支持模型文档 。

##### 稳定性与错误修复

- 修复 MRV2 与编译：在加载缓存图之前从编译器配置初始化静态内核运行时，为静态内核跳过不兼容的内核，为外部 DP 静态内核推断本地 worker，在 P/D 解码节点上保留图资格，并缩小 310P 拒绝采样器主机缓冲区。 [#19246](https://github.com/vllm-project/vllm-ascend/issues/19246) [#19178](https://github.com/vllm-project/vllm-ascend/issues/19178) [#18885](https://github.com/vllm-project/vllm-ascend/issues/18885) [#18725](https://github.com/vllm-project/vllm-ascend/issues/18725) [#18309](https://github.com/vllm-project/vllm-ascend/issues/18309) [#18995](https://github.com/vllm-project/vllm-ascend/issues/18995)
- 修复 EPLB：在 HIXL READ 之前对暂存缓冲区复用加以防护，修复 HIXL 注册范围与资源清理，回移植 NZ Gloo 接收暂存，使用 W8A8 MXFP 逐专家列表权重，修复 W4A8 MXFP EPLB 运行时，修复无头 worker 中的动态 EPLB 启动，并在休眠与唤醒时同步 NPU。 [#19098](https://github.com/vllm-project/vllm-ascend/issues/19098) [#18415](https://github.com/vllm-project/vllm-ascend/issues/18415) [#18458](https://github.com/vllm-project/vllm-ascend/issues/18458) [#18686](https://github.com/vllm-project/vllm-ascend/issues/18686) [#18444](https://github.com/vllm-project/vllm-ascend/issues/18444) [#18564](https://github.com/vllm-project/vllm-ascend/issues/18564) [#18338](https://github.com/vllm-project/vllm-ascend/issues/18338)
- 修复 KV Pool 与 KV 传输：在批量与逐层缓存传输中保留物理块，隔离 Memcache 传输失败并恢复普通逐层传输失败，回移植同步 Mamba 状态复制顺序，在启用 prefill 逐层卸载时确保全范围加载，在幂等 batchalloc 时丢弃保存侧 GVA 缓存，处理 MemCache 分配哨兵值，在 Engram 主机注册之前请求大页，要求 Mooncake 合并时完整页覆盖，修复 Mooncake V2 调度器资源清理，保持 AscendStore 接收注册直到完成，并支持 prefill 卸载中逐层复用的混合 C8 与 BF16 层。 [#19069](https://github.com/vllm-project/vllm-ascend/issues/19069) [#19090](https://github.com/vllm-project/vllm-ascend/issues/19090) [#18813](https://github.com/vllm-project/vllm-ascend/issues/18813) [#19060](https://github.com/vllm-project/vllm-ascend/issues/19060) [#18905](https://github.com/vllm-project/vllm-ascend/issues/18905) [#18379](https://github.com/vllm-project/vllm-ascend/issues/18379) [#18544](https://github.com/vllm-project/vllm-ascend/issues/18544) [#18637](https://github.com/vllm-project/vllm-ascend/issues/18637) [#18748](https://github.com/vllm-project/vllm-ascend/issues/18748) [#18957](https://github.com/vllm-project/vllm-ascend/issues/18957) [#18424](https://github.com/vllm-project/vllm-ascend/issues/18424) [#18298](https://github.com/vllm-project/vllm-ascend/issues/18298)

##### 已知问题

- 本版本默认仍使用 MRV1，部分模型需要切换到 MRV2 才能获得支持。具体信息请参考 模型教程 。主分支已默认切换为使用 MRV2。
- Gemma-4-E4B-it 模型因 attention 算子问题而失败。 [#19559](https://github.com/vllm-project/vllm-ascend/issues/19559)
- 在 RoCE 网络下，使用 mooncake 后端的 KV pooling 不支持 SSD offload 场景，因为 kvcache-ai/Mooncake[#4756](https://github.com/vllm-project/vllm-ascend/issues/4756) 未合入当前 Mooncake 版本。 [#19707](https://github.com/vllm-project/vllm-ascend/issues/19707)
- 当使用 mooncake 后端进行分层 KV pooling 并启用 SSD offload + 流水线并行时，由于 kvcache-ai/Mooncake[#3658](https://github.com/vllm-project/vllm-ascend/issues/3658) ，我们无法命中 SSD 上的 kvcache，且修复该问题的 PR kvcache-ai/Mooncake[#3916](https://github.com/vllm-project/vllm-ascend/issues/3916) 未合入当前 Mooncake 版本。 [#20151](https://github.com/vllm-project/vllm-ascend/issues/20151)
- 启用结构化输出时，GLM5.3 模型的输出无法与 vLLM v0.30.0 对齐，因为 vllm-project/vllm[#56994](https://github.com/vllm-project/vllm-ascend/issues/56994) 未合入 vLLM v0.30.0，将在下个版本与 vLLM 对齐。 [#20173](https://github.com/vllm-project/vllm-ascend/issues/20173)

#### v0.30.0rc1 · 2026.10.11（中文）

##### 亮点

- GLM-5.3-Flash ：为非逐层池化及 Mooncake 逐层中的 Mamba 添加 KV Pool 支持，添加逐层 memcache DRAM/SSD 池化，优化 Triton KPool 与门控 norm，支持 GQA 解码上下文并行及仅 SFA 的 DSA CP，并提供 P/D 与 KV cache 池部署指南。 [#16945](https://github.com/vllm-project/vllm-ascend/issues/16945) [#17287](https://github.com/vllm-project/vllm-ascend/issues/17287) [#17698](https://github.com/vllm-project/vllm-ascend/issues/17698) [#17542](https://github.com/vllm-project/vllm-ascend/issues/17542) [#16478](https://github.com/vllm-project/vllm-ascend/issues/16478) [#17990](https://github.com/vllm-project/vllm-ascend/issues/17990) [#17987](https://github.com/vllm-project/vllm-ascend/issues/17987) [#17773](https://github.com/vllm-project/vllm-ascend/issues/17773) [#17946](https://github.com/vllm-project/vllm-ascend/issues/17946)
- 平台与执行 ：通过 main2main 流水线将插件与上游 vLLM v0.30.0 对齐，为 Model Runner V2 扩展细粒度 TP（图模式下的 MLP、embedding、oproj）和异步 CPP 调度（默认开启方案经评估后已回滚，待进一步加固），合入 EPLB STAIR 放置策略，增强 PCP（分片 embedding/LM head 与 O 投影权重、PCP+DCP 叠加、图执行解码分片）。 [#16527](https://github.com/vllm-project/vllm-ascend/issues/16527) [#17361](https://github.com/vllm-project/vllm-ascend/issues/17361) [#16967](https://github.com/vllm-project/vllm-ascend/issues/16967) [#17380](https://github.com/vllm-project/vllm-ascend/issues/17380) [#17661](https://github.com/vllm-project/vllm-ascend/issues/17661) [#17514](https://github.com/vllm-project/vllm-ascend/issues/17514) [#17512](https://github.com/vllm-project/vllm-ascend/issues/17512) [#17511](https://github.com/vllm-project/vllm-ascend/issues/17511) [#17509](https://github.com/vllm-project/vllm-ascend/issues/17509) [#17510](https://github.com/vllm-project/vllm-ascend/issues/17510) [#17508](https://github.com/vllm-project/vllm-ascend/issues/17508) [#17159](https://github.com/vllm-project/vllm-ascend/issues/17159) [#17502](https://github.com/vllm-project/vllm-ascend/issues/17502) [#17598](https://github.com/vllm-project/vllm-ascend/issues/17598) [#17456](https://github.com/vllm-project/vllm-ascend/issues/17456) [#17958](https://github.com/vllm-project/vllm-ascend/issues/17958) [#17940](https://github.com/vllm-project/vllm-ascend/issues/17940) [#18065](https://github.com/vllm-project/vllm-ascend/issues/18065) [#17112](https://github.com/vllm-project/vllm-ascend/issues/17112) [#17150](https://github.com/vllm-project/vllm-ascend/issues/17150) [#17157](https://github.com/vllm-project/vllm-ascend/issues/17157)

##### 功能特性

- 将细粒度 TP 支持（MLP、embedding）扩展至 MRV2，并在图模式范围内新增 oproj TP。 [#17361](https://github.com/vllm-project/vllm-ascend/issues/17361) [#16967](https://github.com/vllm-project/vllm-ascend/issues/16967)
- 为 CPP 在 MRV2 上新增异步调度。 [#17380](https://github.com/vllm-project/vllm-ascend/issues/17380)
- 为 GLM-Next MTP draft 模型启用 ACL 图模式。 [#17178](https://github.com/vllm-project/vllm-ascend/issues/17178)
- 新增支持 PIECEWISE 执行的 KVPP PCP pooling，并为 DSpark 复用 MTP 缓存排除机制。 [#17112](https://github.com/vllm-project/vllm-ascend/issues/17112) [#17119](https://github.com/vllm-project/vllm-ascend/issues/17119)
- 在 P/D 分离架构中新增 MooncakeConnector V2 PCP 支持。 [#17355](https://github.com/vllm-project/vllm-ascend/issues/17355)
- 为 P/D 分离架构新增 MooncakeConnectorV2，支持与 AscendStoreConnector 及 MemCache KV 池化组合使用 MultiConnector。 [#14068](https://github.com/vllm-project/vllm-ascend/issues/14068)
- 为 GLM-5.3-Flash 非逐层池化及 Mooncake 逐层中的 Mamba 新增 KV Pool 支持。 [#16945](https://github.com/vllm-project/vllm-ascend/issues/16945) [#17287](https://github.com/vllm-project/vllm-ascend/issues/17287)
- 为 V4.1 和投机缓存复用新增 AscendStore 准备支持。 [#16973](https://github.com/vllm-project/vllm-ascend/issues/16973)
- 新增融合 lightning indexer 管理与融合 scatter copy 稀疏 flash attention 算子，用于稀疏 KV 缓存卸载，并新增用于逐层稀疏卸载的融合算子。 [#16640](https://github.com/vllm-project/vllm-ascend/issues/16640) [#17392](https://github.com/vllm-project/vllm-ascend/issues/17392)
- 为 EC Transfer 新增基于 MemCache 的 L1 编码器缓存。 [#16953](https://github.com/vllm-project/vllm-ascend/issues/16953)
- 在 Docker 镜像中新增 flash-linear-attention-npu（用于 GDN prefill 的 FLA NPU 后端）。 [#17534](https://github.com/vllm-project/vllm-ascend/issues/17534) [#16420](https://github.com/vllm-project/vllm-ascend/issues/16420)
- 在 worker 中支持非均匀 KV 缓存页大小。 [#16966](https://github.com/vllm-project/vllm-ascend/issues/16966)
- 将 MiniMax-M3 prefill 的 KV-gather-Q 设为可选。 [#17241](https://github.com/vllm-project/vllm-ascend/issues/17241)
- 为 GLM-5.3 Flash 支持 GQA decode 上下文并行和仅 SFA 的 DSA CP。 [#17990](https://github.com/vllm-project/vllm-ascend/issues/17990) [#17987](https://github.com/vllm-project/vllm-ascend/issues/17987)
- 支持跨 PP 阶段的 Top-K 传输。 [#15614](https://github.com/vllm-project/vllm-ascend/issues/15614)
- 在 KV Pool 中为 GLM-5.3-Flash 新增逐层 memcache DRAM/SSD 池化。 [#17698](https://github.com/vllm-project/vllm-ascend/issues/17698)
- 在 A2/A3 上支持 C8-MXFP（带 E8M0 缩放的 FP8 KV 缓存）和 INT8 C8 RoPE0。 [#17180](https://github.com/vllm-project/vllm-ascend/issues/17180) [#16706](https://github.com/vllm-project/vllm-ascend/issues/16706)
- 为 EPLB 新增 HIXL 专家权重传输。 [#17578](https://github.com/vllm-project/vllm-ascend/issues/17578)
- 支持批分片采样，并移除 reduce sample。 [#15011](https://github.com/vllm-project/vllm-ascend/issues/15011)
- 在 P/D 部署中，当 DCP > 1 且 numkvheads > 1 时使用 FullAttn TP 并行。 [#17524](https://github.com/vllm-project/vllm-ascend/issues/17524)
- 为 MRV2 UVA 缓冲区新增映射的 pinned CPU 视图，并使 spec-decode draft LM head 与 lmhead TP 对齐。 [#17680](https://github.com/vllm-project/vllm-ascend/issues/17680) [#15079](https://github.com/vllm-project/vllm-ascend/issues/15079)
- 为 DFlash DCP 槽位使用物理 KV 块大小。 [#17717](https://github.com/vllm-project/vllm-ascend/issues/17717)
- 在 P/D 分离架构中新增 Mooncake V2 KV 接收失败处理。 [#18146](https://github.com/vllm-project/vllm-ascend/issues/18146)
- 允许在 MRV2 PCP 中进行概率性 draft 采样。 [#18086](https://github.com/vllm-project/vllm-ascend/issues/18086)
- 统一 MLA prolog 并连接 DCP 当前 KV。 [#17615](https://github.com/vllm-project/vllm-ascend/issues/17615)
- 在 Model Runner V2 和 V1 中为稀疏 flash attention（SFA）新增 TurboQuant packed KV cache 支持。 [#17726](https://github.com/vllm-project/vllm-ascend/issues/17726) [#18026](https://github.com/vllm-project/vllm-ascend/issues/18026) [#18048](https://github.com/vllm-project/vllm-ascend/issues/18048)
- 支持 GQA PCP 与 DCP 叠加。 [#18066](https://github.com/vllm-project/vllm-ascend/issues/18066)

##### 性能

- 新增用于 GDN prefill 的 FLA NPU 后端，并避免 GDN 布尔 token 排序回退到 AI CPU。 [#16420](https://github.com/vllm-project/vllm-ascend/issues/16420) [#17219](https://github.com/vllm-project/vllm-ascend/issues/17219)
- 在 GDN chunk 前向 kernel 之间复用转置后的 gate。 [#17339](https://github.com/vllm-project/vllm-ascend/issues/17339)
- 融合 GLM-5.3-Flash KDA decode 输出回写，并优化卷积状态拷贝。 [#17011](https://github.com/vllm-project/vllm-ascend/issues/17011) [#17010](https://github.com/vllm-project/vllm-ascend/issues/17010)
- 泛化 DCP 输出 pack 与 combine。 [#17387](https://github.com/vllm-project/vllm-ascend/issues/17387)
- 将 PCP embedding 交换限制在本地 token 范围内。 [#17561](https://github.com/vllm-project/vllm-ascend/issues/17561)
- 对每步 memcache RPC 去重，并在 KV Pool 中缓存逐层命中检查。 [#16947](https://github.com/vllm-project/vllm-ascend/issues/16947)
- 修复并优化昇腾上的采样 mask 打包（MRV2 kernel）。 [#17193](https://github.com/vllm-project/vllm-ascend/issues/17193)
- 提升 dflashprepareinputs 性能（MRV2 op）。 [#15314](https://github.com/vllm-project/vllm-ascend/issues/15314)
- 避免 Triton 中冗余的 resample JIT 变体。 [#17575](https://github.com/vllm-project/vllm-ascend/issues/17575)
- 为 SFA C8 复用 device cache-store 分发。 [#17135](https://github.com/vllm-project/vllm-ascend/issues/17135)
- 融合 SFA K-path 算子，并为非 PD 服务启用 PROLOGV3 融合 decode，同时复用 indexer 权重投影和已缓存的 slot mapping 转换。 [#16328](https://github.com/vllm-project/vllm-ascend/issues/16328)
- 将 SFA Q 上投影布局变换与 nputransposebatchmatmul 融合。 [#16198](https://github.com/vllm-project/vllm-ascend/issues/16198)
- 恢复带图安全保障的选择性 eager DP padding。 [#16823](https://github.com/vllm-project/vllm-ascend/issues/16823)
- 对 MiniMax-M3 跳过重复的 MRV2 idle-DP indexer 工作。 [#17538](https://github.com/vllm-project/vllm-ascend/issues/17538)
- 在 MRV1 中仅提交脏的 block-table 范围（后续因正确性问题回退；见已知问题）。 [#17066](https://github.com/vllm-project/vllm-ascend/issues/17066) [#17470](https://github.com/vllm-project/vllm-ascend/issues/17470)
- 在 MoE 中对 bf16 原始权重使用带 fp32 累加的 bf16 router GEMM。 [#17068](https://github.com/vllm-project/vllm-ascend/issues/17068)
- 优化 GLM-5.3-Flash Triton KPool 和 gated norm，并调整 tritonqrms 中的 ROWBLOCKSIZE 以提升 RMSNorm 性能。 [#17542](https://github.com/vllm-project/vllm-ascend/issues/17542) [#16478](https://github.com/vllm-project/vllm-ascend/issues/16478)
- 将 KV save fence 收窄至已释放 block 的请求。 [#17555](https://github.com/vllm-project/vllm-ascend/issues/17555)
- 避免 DSA-CP 元数据中按请求数量特化，并融合 slot mapping 以减少重编译。 [#17346](https://github.com/vllm-project/vllm-ascend/issues/17346) [#17353](https://github.com/vllm-project/vllm-ascend/issues/17353)
- 在 310P 上对 MoE 路由使用 FP16 gate 投影。 [#17669](https://github.com/vllm-project/vllm-ascend/issues/17669)
- 跳过 GDN 融合 prefill 中无用的 device 元数据拷贝。 [#16887](https://github.com/vllm-project/vllm-ascend/issues/16887)
- 在 MegaMoE 下释放废弃的 W8A8 fp32 MoE scale。 [#17105](https://github.com/vllm-project/vllm-ascend/issues/17105)
- 为 KDA 准备 Triton prefill 状态拷贝计划，并扩展 Mamba 时序后处理状态拷贝。 [#17614](https://github.com/vllm-project/vllm-ascend/issues/17614) [#17260](https://github.com/vllm-project/vllm-ascend/issues/17260)
- 对共享专家 token padding 和 MoE prepare 采用零块 cat padding，替代逐层 F.pad 。 [#17577](https://github.com/vllm-project/vllm-ascend/issues/17577) [#16343](https://github.com/vllm-project/vllm-ascend/issues/16343)
- 将 KV save fence 缩小到已释放 block 的请求。 [#18094](https://github.com/vllm-project/vllm-ascend/issues/18094)
- 借助 AscendStore 减少 PP save 同步和 SchedulerOutput deepcopy 开销。 [#15636](https://github.com/vllm-project/vllm-ascend/issues/15636)
- 在 Docker 镜像中加入 fastokens，以降低 prefill 分词 CPU 开销（通过 VLLMUSEFASTOKENS=1 启用）。 [#15351](https://github.com/vllm-project/vllm-ascend/issues/15351)
- 移除 SFA 中的 NoPE 输出掩码。 [#16896](https://github.com/vllm-project/vllm-ascend/issues/16896)

##### 依赖项

- vLLM: v0.30.0
- CANN: 9.2.0（已验证的参考版本；官方 v0.30.0rc1 镜像默认搭载 9.1.0，v0.30.0rc2 镜像升级至 9.2.0）
- 昇腾 HDK: 26.0.RC1
- PyTorch / torchnpu: 2.10.0 / 2.10.0.post4
- Triton Ascend: 3.2.2
- mooncake-transfer-engine-npu: 0.3.11.post1
- flash-linear-attention-npu: v26.9.1-beta2
- ray: >= 2.47.1, <= 2.48.0
- Python: 3.12（发布镜像基础版本）

##### 弃用与配置变更

- 内置的 KDA 算子（causal conv、GDN state、gate cumsum）已替换为外部 flash-linear-attention-npu（flanpu）包。 [#17664](https://github.com/vllm-project/vllm-ascend/issues/17664) [#17727](https://github.com/vllm-project/vllm-ascend/issues/17727)
- 与 CANN 官方算子名称冲突的自定义算子已重命名并添加 vllm 后缀（KDA gate cumsum、GDN FwdH、sparse attention、quant lightning indexer），以避免运行时名称冲突；相关环境应安装对应的算子包。 [#17998](https://github.com/vllm-project/vllm-ascend/issues/17998) [#17997](https://github.com/vllm-project/vllm-ascend/issues/17997) [#17937](https://github.com/vllm-project/vllm-ascend/issues/17937) [#17209](https://github.com/vllm-project/vllm-ascend/issues/17209)
- MLA 预处理迁移至面向 NPU Graph 的 ACLNN 两阶段接口。 [#15182](https://github.com/vllm-project/vllm-ascend/issues/15182)
- 移除了 storekvblock 优化和 c8enablereshapeoptim 开关。 [#18128](https://github.com/vllm-project/vllm-ascend/issues/18128)
- 通过 --kv-quant-dtype 参数统一了 KV cache 量化 dtype 配置。 [#15514](https://github.com/vllm-project/vllm-ascend/issues/15514)

##### 文档

- 新增 GLM-5.3-Flash PD / KV cache pool 部署指南和 GLM-5.3-Flash A2 PD 部署指南。 [#17773](https://github.com/vllm-project/vllm-ascend/issues/17773) [#17946](https://github.com/vllm-project/vllm-ascend/issues/17946)
- 新增 GLM-5.3 PP PD 和 MemCache pooling 部署指南。 [#18169](https://github.com/vllm-project/vllm-ascend/issues/18169)
- 记录了流水线并行支持的 MRV2 特性栈，并基于统一特性文档模板重写了 KV pool 指南。 [#17449](https://github.com/vllm-project/vllm-ascend/issues/17449) [#16856](https://github.com/vllm-project/vllm-ascend/issues/16856)
- 更新了 PCP 特性兼容性表，并记录了 serving 和 runtime LoRA 的更新。 [#18050](https://github.com/vllm-project/vllm-ascend/issues/18050) [#17802](https://github.com/vllm-project/vllm-ascend/issues/17802) [#18104](https://github.com/vllm-project/vllm-ascend/issues/18104)
- 更新了 KV pool 格式文档。 [#17473](https://github.com/vllm-project/vllm-ascend/issues/17473)

##### 稳定性与错误修复

- 支持非均匀的 KV cache 页大小。 [#16966](https://github.com/vllm-project/vllm-ascend/issues/16966)
- 在禁用前缀缓存的情况下保留私有缓存组。 [#17569](https://github.com/vllm-project/vllm-ascend/issues/17569)
- 在各设备适配器中保留 SFA 与 indexer 缓存写入，并使 DP 填充的 SFA 输入与 attention 元数据对齐。 [#17594](https://github.com/vllm-project/vllm-ascend/issues/17594) [#16768](https://github.com/vllm-project/vllm-ascend/issues/16768)
- 基于传入的索引为 MTP draft 重建稀疏 MLA 计划。 [#17535](https://github.com/vllm-project/vllm-ascend/issues/17535)
- 重载时原地刷新 MLA/SFA 运行时权重。 [#16717](https://github.com/vllm-project/vllm-ascend/issues/16717)
- 修复仅 decode 的 DCP 下 Mooncake 空接收问题，并修复前缀缓存查找前被截断的 Mooncake 混合 prefill。 [#17497](https://github.com/vllm-project/vllm-ascend/issues/17497) [#17407](https://github.com/vllm-project/vllm-ascend/issues/17407)
- 修复 MRV2 P/D 问题： registerkvcaches 仅处理首个张量的 bug、重计算调度器跳过 prepareprefillinputs ，以及抢占卸载 multi-D2H 时的 mamba 对齐恢复索引。 [#17522](https://github.com/vllm-project/vllm-ascend/issues/17522) [#17445](https://github.com/vllm-project/vllm-ascend/issues/17445) [#16729](https://github.com/vllm-project/vllm-ascend/issues/16729)
- 在 MoE 中于 GMM1 之前释放重定量化后的 W4A4 MXFP4 激活值。 [#16968](https://github.com/vllm-project/vllm-ascend/issues/16968)
- 通过共享 Mamba 组 slot 恢复 310P 上的混合 KV cache 容量；修复 310P 图模式下的 LoRA，并开放 MRV2 LoRA。 [#17416](https://github.com/vllm-project/vllm-ascend/issues/17416) [#16457](https://github.com/vllm-project/vllm-ascend/issues/16457)
- 修正 MRV1 中被拒绝 token 的 seqlens，并在跳过 draft 时保留张量状态。 [#14883](https://github.com/vllm-project/vllm-ascend/issues/14883) [#17274](https://github.com/vllm-project/vllm-ascend/issues/17274)
- 修复 PP 下 KV Pool 的分层缓存组索引，以及分层状态准备/分配的取整问题。 [#17246](https://github.com/vllm-project/vllm-ascend/issues/17246) [#17487](https://github.com/vllm-project/vllm-ascend/issues/17487)
- 在 sleep 模式下保留专用的 1 MiB HCCL 生命周期锚点；在权重传输关闭时销毁原生 HCCL 通信器。 [#15340](https://github.com/vllm-project/vllm-ascend/issues/15340) [#17154](https://github.com/vllm-project/vllm-ascend/issues/17154)
- 根据绑定的 NPU 选择本地通信端点。 [#16249](https://github.com/vllm-project/vllm-ascend/issues/16249)
- 修复无隐式量化的 Engram BF16 checkpoint、CPU 绑定期间的 HOSTUVA 页迁移，以及同节点外部 DP 启动问题。 [#17513](https://github.com/vllm-project/vllm-ascend/issues/17513) [#17348](https://github.com/vllm-project/vllm-ascend/issues/17348) [#17248](https://github.com/vllm-project/vllm-ascend/issues/17248)
- 遵循逐层 KV cache dtype，并为分页 attention 保持 KV cache 连续。 [#18003](https://github.com/vllm-project/vllm-ascend/issues/18003) [#17924](https://github.com/vllm-project/vllm-ascend/issues/17924)
- 修复 scatterndupdatesk 在非连续输入下静默丢失行的问题，并在 transpose 算子中支持块跨步 KV cache。 [#17647](https://github.com/vllm-project/vllm-ascend/issues/17647) [#17868](https://github.com/vllm-project/vllm-ascend/issues/17868)
- 修复自定义推测模型下的 GLM C8，保留 packed C8 KPool 混合块对齐，并保留首个 packed 因果卷积状态。 [#17919](https://github.com/vllm-project/vllm-ascend/issues/17919) [#17922](https://github.com/vllm-project/vllm-ascend/issues/17922) [#17828](https://github.com/vllm-project/vllm-ascend/issues/17828)
- 修复 DSA CP FULL 图重放元数据，并使 DSpark SAS 元数据与共享可见 KV 对齐。 [#17750](https://github.com/vllm-project/vllm-ascend/issues/17750) [#17911](https://github.com/vllm-project/vllm-ascend/issues/17911)
- 修复 MXFP8 O-proj TP 与 MRV2 DSACP serving，并在 AscendApplyRotaryEmb 中支持交错 RoPE。 [#17961](https://github.com/vllm-project/vllm-ascend/issues/17961) [#17825](https://github.com/vllm-project/vllm-ascend/issues/17825)
- 修复 MooncakeConnectorV1 组合 attention 缓存归一化，并在稀疏 KV 卸载中重置请求级状态。 [#17867](https://github.com/vllm-project/vllm-ascend/issues/17867) [#17708](https://github.com/vllm-project/vllm-ascend/issues/17708)
- 修复 310P 内核块大小，使其与物理 KV cache 块保持兼容。 [#17964](https://github.com/vllm-project/vllm-ascend/issues/17964)
- 修复 MLA 空 PCP prefill rank 以及短 prefill 的 SFA O 投影 gather。 [#17972](https://github.com/vllm-project/vllm-ascend/issues/17972) [#17947](https://github.com/vllm-project/vllm-ascend/issues/17947)
- 修复 Model Runner V2 中 Engram 历史与查找时序，并修复多节点 DP 节点本地 head 分片。 [#17794](https://github.com/vllm-project/vllm-ascend/issues/17794) [#17427](https://github.com/vllm-project/vllm-ascend/issues/17427)
- 在混合缓存页重新分配时恢复 C8 V scales。 [#17956](https://github.com/vllm-project/vllm-ascend/issues/17956)
- 基于 MoE 配置解析 MoE 通信方法，移除 needexpertscale 设置，并在 MegaMoe 中支持 SiTU 与 MRV2。 [#17916](https://github.com/vllm-project/vllm-ascend/issues/17916) [#18024](https://github.com/vllm-project/vllm-ascend/issues/18024) [#17587](https://github.com/vllm-project/vllm-ascend/issues/17587)
- 在延迟 PP 后处理前恢复 Mamba 块表，并在昇腾上避免完整循环状态拷贝。 [#17954](https://github.com/vllm-project/vllm-ascend/issues/17954) [#17565](https://github.com/vllm-project/vllm-ascend/issues/17565)
- 向 dispatchffncombine 算子显式传入 worldSize ，并向 KDA 编译启动器传入 constexpr 参数。 [#17914](https://github.com/vllm-project/vllm-ascend/issues/17914) [#17913](https://github.com/vllm-project/vllm-ascend/issues/17913)
- 避免 torch.compile 下 vocab 并行 embedding 中的 ConstraintViolationError，并使非 PA 的 FIA key 和 value 连续。 [#17903](https://github.com/vllm-project/vllm-ascend/issues/17903) [#17925](https://github.com/vllm-project/vllm-ascend/issues/17925)
- 修复 DFlash2 eager 元数据与 QuaRot 权重对齐，并对齐混合 DFlash K/V 页。 [#17772](https://github.com/vllm-project/vllm-ascend/issues/17772) [#17683](https://github.com/vllm-project/vllm-ascend/issues/17683)
- 限制昇腾 V2 并行 draft 虚拟请求数量，修复 FIA 的推测 PP CPU token 计数，并在图捕获期间保留复制的 draft 虚拟元数据。 [#17746](https://github.com/vllm-project/vllm-ascend/issues/17746) [#17675](https://github.com/vllm-project/vllm-ascend/issues/17675) [#17747](https://github.com/vllm-project/vllm-ascend/issues/17747)
- 对仅 PCP 的复制 draft 禁用 EPLB，并通过 istensornz 检查修正 xlite 中 MoE gate 权重的 NZ 标志。 [#17959](https://github.com/vllm-project/vllm-ascend/issues/17959) [#17627](https://github.com/vllm-project/vllm-ascend/issues/17627)
- 在 KV Pool 中同步 MemCache 初始化。 [#17289](https://github.com/vllm-project/vllm-ascend/issues/17289)
- 在 cudagraph 捕获后将静态 KV 缓冲区清零。 [#17659](https://github.com/vllm-project/vllm-ascend/issues/17659)
- 在 Model Runner V2 中拒绝使用遗留 DSA-CP。 [#18206](https://github.com/vllm-project/vllm-ascend/issues/18206)
- 修复 CANN MegaMoE 的 E8M0 scale dtype 以及缺失的激活 kwargs。 [#18157](https://github.com/vllm-project/vllm-ascend/issues/18157) [#18137](https://github.com/vllm-project/vllm-ascend/issues/18137)
- 在抢占卸载中处理混合缓存视图。 [#18140](https://github.com/vllm-project/vllm-ascend/issues/18140)
- 为全词表 DSpark 模型定义 draft token 映射，并处理不支持 TurboQuant 的 DSpark 后端。 [#18182](https://github.com/vllm-project/vllm-ascend/issues/18182) [#18183](https://github.com/vllm-project/vllm-ascend/issues/18183)
- 为 MiniMax-M3 FP8 KV 使用 64 token 的内核最小值。 [#18125](https://github.com/vllm-project/vllm-ascend/issues/18125)
- 按 ACL 图填充大小设置 DFlash 查询缓冲区。 [#17379](https://github.com/vllm-project/vllm-ascend/issues/17379)
- 移除 QSFA tiling 中遗留的调试日志。 [#18110](https://github.com/vllm-project/vllm-ascend/issues/18110)
- 当超出 oproj 容量时，向用户提示 recipe 修复方案。 [#18126](https://github.com/vllm-project/vllm-ascend/issues/18126)
- 将 DSA 块大小设为 Triton constexpr 对象。 [#18079](https://github.com/vllm-project/vllm-ascend/issues/18079)
- 在 DP 和 MTP 下保留 PIECEWISE 虚拟查询宽度。 [#18038](https://github.com/vllm-project/vllm-ascend/issues/18038)
- 在 MRV2 上支持编码器-解码器模型状态。 [#17979](https://github.com/vllm-project/vllm-ascend/issues/17979)
- 在 MiniMax-M3 MRV2 前向中避免查找当前配置。 [#17994](https://github.com/vllm-project/vllm-ascend/issues/17994)
- 归一化 GQA 元组，并在 KV cache 中注册跨步缓存区间。 [#17934](https://github.com/vllm-project/vllm-ascend/issues/17934)
- 对齐 MLA DCP DSpark draft 元数据。 [#17580](https://github.com/vllm-project/vllm-ascend/issues/17580)
- 移除 MRV1 的 routed-experts 捕获并保持 MRV2 可启动。 [#17315](https://github.com/vllm-project/vllm-ascend/issues/17315)
- 在 CompressorMetadataKernel 中将 tilingData 标记为 const。 [#17463](https://github.com/vllm-project/vllm-ascend/issues/17463)
- 在 EPLB 中保留了专家缓冲区的 NPU 格式。 [#18015](https://github.com/vllm-project/vllm-ascend/issues/18015)
- 更新了 CPP 中在线校准模型的线性项。 [#18303](https://github.com/vllm-project/vllm-ascend/issues/18303)
- 在 TP>1 时将 EC 缓存加载设备固定到正确的 NPU 索引。 [#18291](https://github.com/vllm-project/vllm-ascend/issues/18291)
- 根据实际稀疏索引推导 GLM-5.3-Flash SMLA 方案。 [#18283](https://github.com/vllm-project/vllm-ascend/issues/18283)
- 在 SFA 中保留了 PCP decode 所有权和 KV-copy kernel 复用。 [#18266](https://github.com/vllm-project/vllm-ascend/issues/18266)
- 当 oproj 容量超出时，引导用户查看 recipe 修复方案。 [#18272](https://github.com/vllm-project/vllm-ascend/issues/18272)
- 在 cudagraph 捕获后将静态 KV 缓冲区清零。 [#18263](https://github.com/vllm-project/vllm-ascend/issues/18263)
- 为混合 PD 重计算尾部保留了 decode 图。 [#18152](https://github.com/vllm-project/vllm-ascend/issues/18152)
- 在 Model Runner V2 中拒绝了旧版 DSA-CP。 [#18210](https://github.com/vllm-project/vllm-ascend/issues/18210)
- 处理了空的 MLA PCP prefill rank。 [#18195](https://github.com/vllm-project/vllm-ascend/issues/18195)
- 对仅 PCP 的复制 draft 禁用了 EPLB。 [#18194](https://github.com/vllm-project/vllm-ascend/issues/18194)
- 在 P/D 中处理了 preempt offload 的混合缓存视图。 [#18141](https://github.com/vllm-project/vllm-ascend/issues/18141)
- 为全词表 DSpark 模型定义了 draft token 映射。 [#18184](https://github.com/vllm-project/vllm-ascend/issues/18184)
- 为 M3 FP8 KV 使用了 64-token kernel 最小值。 [#18132](https://github.com/vllm-project/vllm-ascend/issues/18132)
- 处理了不带 TurboQuant 的 DSpark 后端。 [#18185](https://github.com/vllm-project/vllm-ascend/issues/18185)
- 在 MRV2 上支持了 encoder-decoder 模型状态。 [#18044](https://github.com/vllm-project/vllm-ascend/issues/18044)
- 将 DSA block size 设为 Triton constexpr 对象。 [#18080](https://github.com/vllm-project/vllm-ascend/issues/18080)
- 在 DP 和 MTP 下保留了 PIECEWISE dummy query 宽度。 [#18108](https://github.com/vllm-project/vllm-ascend/issues/18108)
- 遵循了逐层 KV cache dtype。 [#18062](https://github.com/vllm-project/vllm-ascend/issues/18062)
- 修复了 Model Runner V2 中的 Engram 历史和查找时序。 [#18052](https://github.com/vllm-project/vllm-ascend/issues/18052)
- 复用了上游 PCP 推测和 dummy batch 处理。 [#17632](https://github.com/vllm-project/vllm-ascend/issues/17632)
- 将 P/D 重计算调度器与 0.30.0 的 main2main 对齐。 [#17672](https://github.com/vllm-project/vllm-ascend/issues/17672)

##### 已知问题

- 已回退所有配置下默认使用 Model Runner V2 的改动；MRV2 仍按配置选择性启用。 [#17661](https://github.com/vllm-project/vllm-ascend/issues/17661)
- 已在发布分支上回退 MRV1 dirty block-table 优化。 [#17470](https://github.com/vllm-project/vllm-ascend/issues/17470)
- 已回退已解决的 prefix retention 配置传播。 [#18029](https://github.com/vllm-project/vllm-ascend/issues/18029)

#### v0.23.0.post1 · 2026.09.21（中文）

##### 错误修复

- 修复了 DP 对齐的 dummy 运行期间出现的 KV-cache 脏写问题：在构建 attention metadata 之前，使各 KV 组的 slot 映射失效。 [#15362](https://github.com/vllm-project/vllm-ascend/issues/15362)
- 修复了 Atlas 300I Duo 上 MTP overlay 的 prefix-cache 精度问题，并确保在 ACL Graph 模式下 RL 权重重载过程中 W8A8 MXFP8 转换后的 buffer 保持稳定。 [#14336](https://github.com/vllm-project/vllm-ascend/issues/14336) [#13905](https://github.com/vllm-project/vllm-ascend/issues/13905)

##### 其他

- 将 KV Pool 依赖固定为 memfabrichybrid==1.2.0 和 memcachehybrid==1.2.0 。 [#14352](https://github.com/vllm-project/vllm-ascend/issues/14352)
- 添加了发布分支的 nightly 和 weekly 模型配置，并在发布镜像中安装了 concurrent-log-handler 。 [#14559](https://github.com/vllm-project/vllm-ascend/issues/14559) [#14645](https://github.com/vllm-project/vllm-ascend/issues/14645) [#14739](https://github.com/vllm-project/vllm-ascend/issues/14739) [#16191](https://github.com/vllm-project/vllm-ascend/issues/16191)

#### v0.26.0rc1 · 2026.09.03（中文）

##### 亮点

- 稀疏注意力上下文并行 ：新增SFA DCP，支持复制索引器、紧凑KV收集和C8支持。为具有复制索引器的DCP启用了P/D分离。 [#11443](https://github.com/vllm-project/vllm-ascend/issues/11443) [#11870](https://github.com/vllm-project/vllm-ascend/issues/11870) [#11980](https://github.com/vllm-project/vllm-ascend/issues/11980) [#11696](https://github.com/vllm-project/vllm-ascend/issues/11696)
- 弃用清理 ：移除了层分片、FlashComm2、多流重叠门控、动态批处理SLO、权重预取、矩阵乘法全归约融合以及KV Pool中的KV卸载，以精简代码库。 [#11953](https://github.com/vllm-project/vllm-ascend/issues/11953) [#12117](https://github.com/vllm-project/vllm-ascend/issues/12117) [#11956](https://github.com/vllm-project/vllm-ascend/issues/11956) [#11933](https://github.com/vllm-project/vllm-ascend/issues/11933) [#11949](https://github.com/vllm-project/vllm-ascend/issues/11949) [#12119](https://github.com/vllm-project/vllm-ascend/issues/12119) [#11904](https://github.com/vllm-project/vllm-ascend/issues/11904)

##### 功能特性

- 新增对非量化 MoE 模型使用 LoRA 的支持，以及 AlltoAll + EP + LoRA 支持。 [#10977](https://github.com/vllm-project/vllm-ascend/issues/10977) [#12451](https://github.com/vllm-project/vllm-ascend/issues/12451)
- 新增 Eagle3 和 DFlash 的 KV 滑动窗口支持。 [#10023](https://github.com/vllm-project/vllm-ascend/issues/10023)
- 新增 ShortRequestFirst 调度和批作业感知调度器。 [#11576](https://github.com/vllm-project/vllm-ascend/issues/11576) [#12240](https://github.com/vllm-project/vllm-ascend/issues/12240) [#12719](https://github.com/vllm-project/vllm-ascend/issues/12719)
- 新增用于预取卸载（prefetch offload）的 NZ 静态 buffer。 [#11945](https://github.com/vllm-project/vllm-ascend/issues/11945)
- 为 NPU Worker 新增更新配置（update config）和重载权重（reload weights）功能。 [#10126](https://github.com/vllm-project/vllm-ascend/issues/10126)
- 新增 SFA C8 支持：在 A3 上统一 packed KV cache 布局，并为稀疏注意力路径提供 DCP 复制的 indexer。 [#11228](https://github.com/vllm-project/vllm-ascend/issues/11228) [#11870](https://github.com/vllm-project/vllm-ascend/issues/11870)

##### 硬件与算子支持

- 扩展 Ascend 950 支持：token dispatch 的 MXFP 量化，以及基于拓扑集群的 CPU 绑定。 [#11614](https://github.com/vllm-project/vllm-ascend/issues/11614) [#11717](https://github.com/vllm-project/vllm-ascend/issues/11717)
- 新增算子支持：KV 量化稀疏 flash attention，以及 Triton SwiGLuStep kernel（替代基于 AscendC 的 fusedgdngating）。 [#11626](https://github.com/vllm-project/vllm-ascend/issues/11626) [#11467](https://github.com/vllm-project/vllm-ascend/issues/11467) [#12035](https://github.com/vllm-project/vllm-ascend/issues/12035)

##### 性能

- 优化了PCP FA恢复和输出合并，以减少开销。 [#11586](https://github.com/vllm-project/vllm-ascend/issues/11586)
- 在SFA元数据中向量化本地序列长度计算，以消除每次请求的NPU到CPU同步。 [#11762](https://github.com/vllm-project/vllm-ascend/issues/11762)
- 在上下文并行推测提议者元数据中避免了H2D同步。 [#11496](https://github.com/vllm-project/vllm-ascend/issues/11496)
- 使用融合的Triton内核和缓存优化了DSA-CP本地令牌元数据。 [#12193](https://github.com/vllm-project/vllm-ascend/issues/12193)
- 将混合的ChunkedPrefill拆分为独立的解码和预填充注意力调用。 [#11948](https://github.com/vllm-project/vllm-ascend/issues/11948)
- 优化了AscendStore键构建和未命中路径处理。 [#12814](https://github.com/vllm-project/vllm-ascend/issues/12814)
- 移除了DSA-CP的QLIMetadata构建器中的D2H同步。 [#12536](https://github.com/vllm-project/vllm-ascend/issues/12536)
- 将Mooncake接收线程绑定到KV缓存设备。 [#12126](https://github.com/vllm-project/vllm-ascend/issues/12126)

##### 依赖项

- 上游 vLLM ：v0.26.0。
- Python ：>= 3.10，< 3.13。
- CANN ：9.1.0。
- PyTorch / torchnpu ：2.10.0 / 2.10.0.post4。
- Triton Ascend ：A2、A3 和 Ascend 950 使用 3.2.2；Atlas 300I Duo 不支持 Triton Ascend。
- Mooncake ：发布镜像中为 0.3.11.post1。

##### 弃用和破坏性变更

- 移除了层分片。 [#11953](https://github.com/vllm-project/vllm-ascend/issues/11953)
- 移除了FlashComm2优化技术。 [#12117](https://github.com/vllm-project/vllm-ascend/issues/12117)
- 移除了多流重叠门控。 [#11956](https://github.com/vllm-project/vllm-ascend/issues/11956)
- 移除了动态批处理SLO。 [#11933](https://github.com/vllm-project/vllm-ascend/issues/11933)
- 移除了权重预取配置。 [#11949](https://github.com/vllm-project/vllm-ascend/issues/11949)
- 移除了matmul all-reduce和matmul all-reduce RMSNorm融合。 [#12119](https://github.com/vllm-project/vllm-ascend/issues/12119)
- 移除了KV Pool中的KV卸载。 [#11904](https://github.com/vllm-project/vllm-ascend/issues/11904)
- 移除了 dpallreduceonnpu 附加配置选项。 [#12496](https://github.com/vllm-project/vllm-ascend/issues/12496)
- 从MRV1中移除了PCP；使用MRV2进行预填充上下文并行。 [#12592](https://github.com/vllm-project/vllm-ascend/issues/12592)
- 移除了自定义top-k top-p AscendC实现，转而使用CANN算子。 [#12232](https://github.com/vllm-project/vllm-ascend/issues/12232)
- 重构了hamming操作并移除了稀疏操作。 [#12049](https://github.com/vllm-project/vllm-ascend/issues/12049)
- 弃用了 ASCENDBUFFERPOOL 环境变量；请使用 ASCENDENABLEUSEFABRICMEM=1 或 HCCLINTRAROCEENABLE=1 。 [#13856](https://github.com/vllm-project/vllm-ascend/issues/13856)

##### 即将弃用

- 为 W4A8 linear、W4A8 MoE per-group 和 W8A8 PDMix MoE 量化添加了弃用警告。这些量化路径将在未来的版本中移除。 [#13850](https://github.com/vllm-project/vllm-ascend/issues/13850)
- additionalconfig 中的 megamoemaxtokens 和 enablefusedmc2 配置将在下一个版本中移入全新的专用字典，以便集中维护。
- reduce sampling 功能为实验性功能，将在未来的版本中弃用。我们将跟随上游 vLLM 社区推进 batch-sharded sampling 功能。

##### 文档

- 添加了KV Pool和Memcache SSD缓存配置指南。 [#12600](https://github.com/vllm-project/vllm-ascend/issues/12600) [#12670](https://github.com/vllm-project/vllm-ascend/issues/12670)
- 添加了RLHF LoRA HTTP API示例和端到端RLHF异步暂停/恢复示例。 [#14672](https://github.com/vllm-project/vllm-ascend/issues/14672) [#12300](https://github.com/vllm-project/vllm-ascend/issues/12300)

##### 稳定性与错误修复

- 修复了P/D、PCP、MTP和DCP中GDN状态和图调度精度回归问题。 [#11195](https://github.com/vllm-project/vllm-ascend/issues/11195) [#11893](https://github.com/vllm-project/vllm-ascend/issues/11893) [#12027](https://github.com/vllm-project/vllm-ascend/issues/12027)
- 修复了KV传输顺序、Mooncake分组以及AscendStore哈希/租约处理问题。 [#11887](https://github.com/vllm-project/vllm-ascend/issues/11887) [#12252](https://github.com/vllm-project/vllm-ascend/issues/12252) [#12012](https://github.com/vllm-project/vllm-ascend/issues/12012)
- 修复了DCP/DP服务挂起问题，并将重计算调度器限制为仅解码节点。 [#12036](https://github.com/vllm-project/vllm-ascend/issues/12036) [#11265](https://github.com/vllm-project/vllm-ascend/issues/11265) [#11537](https://github.com/vllm-project/vllm-ascend/issues/11537)
- 修复了310P投机解码精度、SDMA错误和内存计算问题。 [#11918](https://github.com/vllm-project/vllm-ascend/issues/11918) [#11678](https://github.com/vllm-project/vllm-ascend/issues/11678) [#11959](https://github.com/vllm-project/vllm-ascend/issues/11959)
- 修复了DSpark多DP错误和SP处理问题。 [#12612](https://github.com/vllm-project/vllm-ascend/issues/12612) [#12777](https://github.com/vllm-project/vllm-ascend/issues/12777)
- 修复了MLA-CP和GQA路径中fusedinferattention的连续内存错误。 [#11986](https://github.com/vllm-project/vllm-ascend/issues/11986) [#12025](https://github.com/vllm-project/vllm-ascend/issues/12025)
- 修复了DSA-CP中图填充的无效本地序列长度问题。 [#12840](https://github.com/vllm-project/vllm-ascend/issues/12840)
- 修复了逐层KV池中无效GVA处理问题。 [#12705](https://github.com/vllm-project/vllm-ascend/issues/12705)
- 修复了DP和PCP下AllGather MoE最终化顺序问题。 [#11921](https://github.com/vllm-project/vllm-ascend/issues/11921)
- 修复了批处理不变性未生效的问题。 [#11818](https://github.com/vllm-project/vllm-ascend/issues/11818)
- 修复了Qwen3.x多层KV缓存绑定问题。 [#11470](https://github.com/vllm-project/vllm-ascend/issues/11470)
- 修复了Triton中投机解码拒绝采样长度-1的bug。 [#11458](https://github.com/vllm-project/vllm-ascend/issues/11458)
- 修复了CPU绑定设备映射问题。 [#15518](https://github.com/vllm-project/vllm-ascend/issues/15518)
- 为vLLM 0.26移植了结构化输出修复。 [#15433](https://github.com/vllm-project/vllm-ascend/issues/15433)
- 在注意力元数据构建前使虚拟槽位失效。 [#15409](https://github.com/vllm-project/vllm-ascend/issues/15409)
- 在稀疏注意力下跳过generatemtpattentionmaskfordecode以避免hostbound。 [#15130](https://github.com/vllm-project/vllm-ascend/issues/15130)

##### 已知问题

- 在 v0.26.0rc 上，Qwen3-32B W8A8/QuaRot 在 PD 分离或开启 pooling 的场景下可能出现小幅性能回退。 [#15295](https://github.com/vllm-project/vllm-ascend/issues/15295)

#### v0.23.0 · 2026.08.16（中文）

##### 亮点

- 上下文并行与稀疏注意力 ：新增带副本化 indexer 的 SFA DCP、紧凑 KV gather、C8 支持，以及面向长上下文和 P/D 分离部署的设备侧元数据路径。 [#9638](https://github.com/vllm-project/vllm-ascend/issues/9638) [#9809](https://github.com/vllm-project/vllm-ascend/issues/9809) [#11819](https://github.com/vllm-project/vllm-ascend/issues/11819) [#11871](https://github.com/vllm-project/vllm-ascend/issues/11871) [#11981](https://github.com/vllm-project/vllm-ascend/issues/11981)
- KV-cache 生命周期与卸载 ：新增混合/Mamba 注意力前缀缓存；AscendStore 中的 CPU 与 SSD 卸载已覆盖全部后端。 [#8743](https://github.com/vllm-project/vllm-ascend/issues/8743) [#9533](https://github.com/vllm-project/vllm-ascend/issues/9533) [#9731](https://github.com/vllm-project/vllm-ascend/issues/9731) [#10393](https://github.com/vllm-project/vllm-ascend/issues/10393)
- 图模式与投机执行 ：新增 FULLANDPIECEWISE 图模式，默认开启且无需手动配置；新增 DFlash FULLDECODEONLY ；零气泡异步调度；P-Eagle 与 PARD；并扩展了 MTP/Eagle3 支持。 [#7640](https://github.com/vllm-project/vllm-ascend/issues/7640) [#8118](https://github.com/vllm-project/vllm-ascend/issues/8118) [#9572](https://github.com/vllm-project/vllm-ascend/issues/9572) [#10042](https://github.com/vllm-project/vllm-ascend/issues/10042) [#10566](https://github.com/vllm-project/vllm-ascend/issues/10566)

##### 功能特性

- 新增了多模态DFlash、面向Qwen VL/MoE模型的FlashComm支持，以及支持PCP感知的多模态推理。 [#7486](https://github.com/vllm-project/vllm-ascend/issues/7486) [#7897](https://github.com/vllm-project/vllm-ascend/issues/7897) [#8038](https://github.com/vllm-project/vllm-ascend/issues/8038) [#9340](https://github.com/vllm-project/vllm-ascend/issues/9340)
- 新增了面向强化学习工作负载的HCCL权重传输，以及面向投机草稿模型的D2D NetLoader支持。 [#9152](https://github.com/vllm-project/vllm-ascend/issues/9152) [#9893](https://github.com/vllm-project/vllm-ascend/issues/9893)
- 扩展了Model Runner V2，增加了初步的MoE和Eagle支持。 [#7885](https://github.com/vllm-project/vllm-ascend/issues/7885) [#7922](https://github.com/vllm-project/vllm-ascend/issues/7922)
- 扩展了EPLB，增加了额外的可观测性和动态负载均衡器示例。 [#9536](https://github.com/vllm-project/vllm-ascend/issues/9536) [#10627](https://github.com/vllm-project/vllm-ascend/issues/10627)
- 将C8 INT8 KV缓存扩展到具有打包布局和DCP复制索引器的稀疏注意力路径，并为Ascend 950新增了W8A8FP8和W4A16 MXFP量化路径。 [#10236](https://github.com/vllm-project/vllm-ascend/issues/10236) [#11014](https://github.com/vllm-project/vllm-ascend/issues/11014) [#11846](https://github.com/vllm-project/vllm-ascend/issues/11846) [#11871](https://github.com/vllm-project/vllm-ascend/issues/11871)

##### 硬件与算子支持

- 新增并优化了循环 GDN、因果 Conv1D、稀疏注意力、LightningIndexer、compressor 以及融合量化算子。 [#7798](https://github.com/vllm-project/vllm-ascend/issues/7798) [#7926](https://github.com/vllm-project/vllm-ascend/issues/7926) [#9382](https://github.com/vllm-project/vllm-ascend/issues/9382) [#9491](https://github.com/vllm-project/vllm-ascend/issues/9491) [#9825](https://github.com/vllm-project/vllm-ascend/issues/9825) [#10730](https://github.com/vllm-project/vllm-ascend/issues/10730)
- 新增 Python 3.12 支持，并将发布镜像迁移至 Python 3.12。 [#9558](https://github.com/vllm-project/vllm-ascend/issues/9558)

##### 性能

- 将受支持的A2/A3注意力工作负载中的 npufusionattention 替换为 npuflashattentionunpad 。该选择是自动的，无需手动设置。 [#8671](https://github.com/vllm-project/vllm-ascend/issues/8671)
- 在使用PCP进行MLA预填充时，避免投影未使用的尾部KV令牌。通过 --prefill-context-parallel-size 启用PCP，优化将自动生效。 [#8787](https://github.com/vllm-project/vllm-ascend/issues/8787)
- 减少了使用异步调度的工作负载中的调度器发放气泡。通过 --async-scheduling 启用。 [#8766](https://github.com/vllm-project/vllm-ascend/issues/8766)
- 为异步推测解码添加了零气泡调度。通过 --async-scheduling 结合推测解码配置启用。 [#7640](https://github.com/vllm-project/vllm-ascend/issues/7640)
- 使用 aclrtMemcpyBatchAsync 对CPU卸载工作负载的KV缓存卸载副本进行批处理。按文档配置KV缓存CPU卸载；该路径中的批处理是自动的。 [#7819](https://github.com/vllm-project/vllm-ascend/issues/7819)
- 通过在通信前选择所需块，减少了PCP/DCP KV缓存全收集流量。通过 --prefill-context-parallel-size 或 --decode-context-parallel-size 启用PCP或DCP；无需单独的优化开关。 [#8050](https://github.com/vllm-project/vllm-ascend/issues/8050)
- 优化了受支持的量化模型路径中的 splitqkvtprmsnormrope 内核。内核选择是自动的，无需手动设置。 [#8059](https://github.com/vllm-project/vllm-ascend/issues/8059) [#9830](https://github.com/vllm-project/vllm-ascend/issues/9830)
- 减少了PCP/DCP的SFA预填充KV全收集通信。启用相应的上下文并行模式；优化的通信路径是自动的。 [#8043](https://github.com/vllm-project/vllm-ascend/issues/8043)
- 为使用重复、频率或存在惩罚的请求添加了Triton惩罚内核。当请求惩罚时自动选择。 [#7569](https://github.com/vllm-project/vllm-ascend/issues/7569)
- 优化了Model Runner V2的温度和top-k log-softmax内核。在Model Runner V2上为采样工作负载自动选择。 [#8083](https://github.com/vllm-project/vllm-ascend/issues/8083)
- 优化了Model Runner V2的min-p内核。当请求min-p采样时自动应用。 [#8243](https://github.com/vllm-project/vllm-ascend/issues/8243) [#7767](https://github.com/vllm-project/vllm-ascend/issues/7767)
- 为坏词过滤添加了Model Runner V2 Triton内核。当提供 badwords 时自动应用。 [#8030](https://github.com/vllm-project/vllm-ascend/issues/8030)
- 优化了Model Runner V2的bincount内核。为需要令牌计数的采样路径自动选择。 [#7757](https://github.com/vllm-project/vllm-ascend/issues/7757)
- 优化了Model Runner V2的ranks内核。为相应的采样路径自动选择。 [#7767](https://github.com/vllm-project/vllm-ascend/issues/7767)
- 减少了由运行时函数参数引起的可避免的Triton重新编译。缓存友好的路径是自动的，无需手动设置。 [#7481](https://github.com/vllm-project/vllm-ascend/issues/7481) [#7483](https://github.com/vllm-project/vllm-ascend/issues/7483)
- 重用等效的HCCL进程组以减少分布式初始化开销。匹配组的重用是自动的。 [#7654](https://github.com/vllm-project/vllm-ascend/issues/7654)
- 将CPU绑定延迟到工作器预热完成后，以避免干扰初始化。在受支持的ARM服务器上默认启用CPU绑定；除非显式禁用，否则无需手动设置。 [#7829](https://github.com/vllm-project/vllm-ascend/issues/7829)
- 当内核大小等于步长时，将符合条件的Conv3D操作转换为线性操作。匹配模型的转换是自动的。 [#8318](https://github.com/vllm-project/vllm-ascend/issues/8318)
- 优化了Ascend 310P上的MoE路由。自动应用于受支持的310P MoE工作负载。 [#9105](https://github.com/vllm-project/vllm-ascend/issues/9105)
- 为受支持的量化模型添加了NZ格式的W4A8 MoE压缩张量。使用Ascend量化加载兼容的W4A8检查点；格式选择是自动的。 [#9625](https://github.com/vllm-project/vllm-ascend/issues/9625)
- 优化了带推测解码的PCP/DCP的不规则掩码构建。启用上下文并行和推测解码；无需单独的优化开关。 [#9678](https://github.com/vllm-project/vllm-ascend/issues/9678)
- 重新设计了DFlash和MTP的reduce采样。这仍然是实验性的，默认禁用；通过 additionalconfig.enablereducesample=true 为分布式贪婪、top-k/top-p或拒绝采样启用。 [#8308](https://github.com/vllm-project/vllm-ascend/issues/8308) [#9735](https://github.com/vllm-project/vllm-ascend/issues/9735)
- 移除了PIECEWISE图执行中的主机-设备同步点。 FULLANDPIECEWISE 是默认图模式，因此无需手动配置。 [#9025](https://github.com/vllm-project/vllm-ascend/issues/9025)
- 优化了FusedMoE中的共享专家重叠时序。启用受支持的共享专家重叠配置；该路径中的时序优化是自动的。 [#9413](https://github.com/vllm-project/vllm-ascend/issues/9413)
- 跳过了混合缓存模型中Mamba组的不必要槽映射计算。当模型使用Mamba缓存组时自动应用。 [#10492](https://github.com/vllm-project/vllm-ascend/issues/10492)
- 在设备上构建单秩DSA压缩器元数据，以消除CPU构建和同步。自动应用于符合条件的非CP DSA压缩KV路径。 [#10741](https://github.com/vllm-project/vllm-ascend/issues/10741)
- 向量化了SFA本地序列长度计算，以消除每个请求的NPU到CPU同步。自动应用于SFA工作负载。 [#11816](https://github.com/vllm-project/vllm-ascend/issues/11816)
- 将SFA DSA-CP输出合并的完全全收集替换为令牌分片的全对全，以减少通信和峰值接收缓冲区使用。启用FlashComm1和 additionalconfig.enabledsacp=true ；无需单独的优化开关。 [#12137](https://github.com/vllm-project/vllm-ascend/issues/12137)
- 减少了PCP FlashAttention路径中的恢复和输出合并开销。通过 --prefill-context-parallel-size 启用PCP；优化的恢复路径是自动的。 [#11842](https://github.com/vllm-project/vllm-ascend/issues/11842)
- 在构建上下文并行推测提议者元数据时避免主机到设备同步。启用上下文并行和推测解码；优化的元数据路径是自动的。 [#11862](https://github.com/vllm-project/vllm-ascend/issues/11862)
- 在异步主机到设备复制之前快照查询起始位置，以保留非阻塞元数据传输。自动应用于异步复制路径。 [#12071](https://github.com/vllm-project/vllm-ascend/issues/12071)
- 添加了融合的W4A8 MoE调度、FFN和合并，以重叠通信与计算。使用Ascend量化加载受支持的W4A8 MoE检查点；融合内核选择是自动的。 [#7779](https://github.com/vllm-project/vllm-ascend/issues/7779)
- 为DSA-CP输出投影TP权重添加了异步全收集。启用FlashComm1和 additionalconfig.enabledsacp=true ；异步路径是自动的。 [#10694](https://github.com/vllm-project/vllm-ascend/issues/10694)
- 为P/D分离部署并行化了Mooncake KV接收处理。配置Mooncake KV传输连接器；接收并行是自动的。 [#10548](https://github.com/vllm-project/vllm-ascend/issues/10548)
- 优化了AscendStore键构建和KV池未命中处理以减少主机开销。配置 AscendStoreConnector ；优化的路径将自动选择。 [#12783](https://github.com/vllm-project/vllm-ascend/issues/12783) †
- 在AscendStore查询、保存和加载操作中重用分组块哈希，以减少重复的主机端哈希计算。配置 AscendStoreConnector ；重用是自动的。 [#13169](https://github.com/vllm-project/vllm-ascend/issues/13169) †

##### 稳定性与错误修复

- 修复了跨 P/D、PCP、MTP 和 DCP 的 GDN 状态与图调度精度回归问题，包括单 token 有状态 prefill 的处理。 [#11195](https://github.com/vllm-project/vllm-ascend/issues/11195) [#11893](https://github.com/vllm-project/vllm-ascend/issues/11893) [#12027](https://github.com/vllm-project/vllm-ascend/issues/12027) [#12255](https://github.com/vllm-project/vllm-ascend/issues/12255) †
- 修复了 KV 传输顺序与 TP 分片一致性问题、Mooncake 分组问题、AscendStore 哈希/租约/查找处理问题，以及分层 KV Pool 失败问题。 [#11887](https://github.com/vllm-project/vllm-ascend/issues/11887) [#12252](https://github.com/vllm-project/vllm-ascend/issues/12252) [#12371](https://github.com/vllm-project/vllm-ascend/issues/12371) † [#12797](https://github.com/vllm-project/vllm-ascend/issues/12797) † [#12819](https://github.com/vllm-project/vllm-ascend/issues/12819) †
- 修复了 DCP/DP 服务挂起问题，将重计算调度器限制在 decode 节点，并将 AscendStore 初始化延迟到首个真实 decode 请求时进行。 [#12034](https://github.com/vllm-project/vllm-ascend/issues/12034) [#11490](https://github.com/vllm-project/vllm-ascend/issues/11490) [#11673](https://github.com/vllm-project/vllm-ascend/issues/11673)
- 在融合 MC2 下禁用了不支持的共享专家多流重叠，并修复了 SFA 在 DSA-CP 与多投机 token 场景下 MTP 接受率偏低的问题。 [#12245](https://github.com/vllm-project/vllm-ascend/issues/12245) [#10878](https://github.com/vllm-project/vllm-ascend/issues/10878)
- 修复了 AscendStore 与流水线并行的兼容性问题，并显式上报后端故障。 [#12762](https://github.com/vllm-project/vllm-ascend/issues/12762) †
- 修复了分层 KV Pool 传输中无效 GVA 的处理问题。 [#12643](https://github.com/vllm-project/vllm-ascend/issues/12643) †
- 修复了 A5 BF16 mmreducescatter 通信模式选择问题，并将 FP8 量化检测限定在 A5 设备上。 [#12826](https://github.com/vllm-project/vllm-ascend/issues/12826) † [#12895](https://github.com/vllm-project/vllm-ascend/issues/12895) †
- 将 SFA DSA-CP KV 张量打包为一次 all-gather，以修正并精简通信路径。 [#12867](https://github.com/vllm-project/vllm-ascend/issues/12867) †
- 在 Atlas 300I Duo 上自动禁用不支持的 npugraphex 编译，并修复了底层旋转位置编码与稀疏注意力的 tiling/元数据问题。 [#12366](https://github.com/vllm-project/vllm-ascend/issues/12366) † [#12446](https://github.com/vllm-project/vllm-ascend/issues/12446) † [#12841](https://github.com/vllm-project/vllm-ascend/issues/12841) †
- 修复了 npudequantswigluquant 在小 token shape 下的精度问题，并将 returnlse 传递到 QuantSFA 算子。 [#12913](https://github.com/vllm-project/vllm-ascend/issues/12913) † [#13197](https://github.com/vllm-project/vllm-ascend/issues/13197) †
- 移除了不必要的 Memcache 惰性初始化，并通过恢复同步保存、将异步加载失败上报给调度器以及在传输线程中使用分组 block size，增强了 AscendStore 传输的健壮性。 [#13028](https://github.com/vllm-project/vllm-ascend/issues/13028) † [#13024](https://github.com/vllm-project/vllm-ascend/issues/13024) † [#13099](https://github.com/vllm-project/vllm-ascend/issues/13099) † [#13110](https://github.com/vllm-project/vllm-ascend/issues/13110) †
- 从自定义算子 CMake 构建中移除了 -Werror ，以免编译器告警导致发布构建失败。 [#13095](https://github.com/vllm-project/vllm-ascend/issues/13095) †

##### 依赖项

- 上游 vLLM ：v0.23.0。
- Python ：>= 3.10，< 3.13。
- CANN ：A2、A3 和昇腾 950 使用 9.1.0；Atlas 300I Duo 的平台专用 CANN 包请参考其安装指南。 [#13421](https://github.com/vllm-project/vllm-ascend/issues/13421) †
- PyTorch / torchnpu ：2.10.0 / 2.10.0.post4。
- Triton Ascend ：A2、A3 和昇腾 950 使用 3.2.2；Atlas 300I Duo 不支持 Triton Ascend。
- Mooncake ：发布镜像中为 0.3.11.post1。

##### 弃用与配置变更

- 原先的 enablesparsec8 选项被拆分为 enablesparsesfac8 和 enablesparselic8 ；请根据所使用的稀疏注意力组件更新 --additional-config 。 [#12351](https://github.com/vllm-project/vllm-ascend/issues/12351)
- 将 FlashComm1 部署迁移到 additionalconfig.enableflashcomm1 。 [#9064](https://github.com/vllm-project/vllm-ascend/issues/9064)
- 在 AscendConfig 迁移过程中移除了 VLLMASCENDENABLECONTEXTPARALLEL 。DSA-CP 现在由 additionalconfig.enabledsacp 控制；先前依赖 FlashComm1 隐式启用 DSA-CP 的部署必须显式启用这两个选项。 [#9668](https://github.com/vllm-project/vllm-ascend/issues/9668) [#9697](https://github.com/vllm-project/vllm-ascend/issues/9697) [#9910](https://github.com/vllm-project/vllm-ascend/issues/9910)
- 在 v0.23.0 支持矩阵中，序列并行（Sequence Parallelism）对所有当前模型类别标记为不可用；在 v0.18.0 中使用过该功能的部署应尽可能迁移到 FlashComm1。 [#12860](https://github.com/vllm-project/vllm-ascend/issues/12860) †
- 已移除 ASCENDBUFFERPOOL 。请根据硬件和部署路径使用 ASCENDENABLEUSEFABRICMEM=1 或 HCCLINTRAROCEENABLE=1 。 [#13834](https://github.com/vllm-project/vllm-ascend/issues/13834) †

##### 即将弃用

- 层分片（Layer sharding）。
- FlashComm2。
- FlashComm3 多流重叠门控。
- 汉明稀疏（Hamming sparse）。
- 异步指数重叠。
- Matmul 全归约和 Matmul 全归约 RMSNorm 融合。
- 权重预取。
- 动态批次 SLO。
- KV Pool 中的 KV 卸载。
- 融合 MC2 模式 2（ enablefusedmc2=2 ）。
- 分页注意力（Paged attention）和 pashapelist 。

##### 已知问题

- v0.23.0 不支持流水线并行（PP）与预填充上下文并行（PCP）组合使用。
- Reduce sampling（ additionalconfig.enablereducesample=true ）属于实验性特性。它与 P/D 分离部署和 lmhead 张量并行不兼容，在这些场景下会被自动禁用。请求采样 logprobs 时请勿启用该特性，因为 logprob 值和 top-k 排序将在切分后的 logits 上计算，可能不正确。 [#13469](https://github.com/vllm-project/vllm-ascend/issues/13469) † [#13632](https://github.com/vllm-project/vllm-ascend/issues/13632) †
- 在昇腾 950 上，SFA 不支持上下文并行；上下文并行的 MLA 和 GQA 路径属于实验性特性。 [#13303](https://github.com/vllm-project/vllm-ascend/issues/13303) †
- 在图模式下， torch.ops.Cascend.mlapreprocess 和 torch.ops.Cascend.batchmatmultranspose 可能在 plog 中输出 rtMemcpy 107030 错误；该报错不影响推理。 [#14347](https://github.com/vllm-project/vllm-ascend/issues/14347)
- AscendStore KV Pool 在后端层面存在特定约束，涉及分层 Memcache、SSD 卸载、混合注意力加载失败以及图回退行为。 [#12390](https://github.com/vllm-project/vllm-ascend/issues/12390)
- 由于 HDK 不兼容，昇腾 950 的图捕获暂时被限制在较少的阶段，这样可以避免崩溃，但可能降低性能。 [#12998](https://github.com/vllm-project/vllm-ascend/issues/12998)

#### v0.23.0rc1 · 2026.07.20（中文）

##### 亮点

- 稀疏注意力和上下文并行 ：增加了带有复制索引器、紧凑 KV 收集和 C8 支持的 SFA DCP。 [#11819](https://github.com/vllm-project/vllm-ascend/issues/11819) [#11981](https://github.com/vllm-project/vllm-ascend/issues/11981) [#11846](https://github.com/vllm-project/vllm-ascend/issues/11846) [#11871](https://github.com/vllm-project/vllm-ascend/issues/11871)
- KV-cache 生命周期和卸载 ：为 P/D 解码器节点增加了重计算 KV-cache 卸载、AscendStore 协调以及带有 Memcache 后端的逐层 KV 池化。 [#10742](https://github.com/vllm-project/vllm-ascend/issues/10742) [#10393](https://github.com/vllm-project/vllm-ascend/issues/10393) [#11585](https://github.com/vllm-project/vllm-ascend/issues/11585)
- Ascend 950 量化和通信 ：增加了 W4A16 MXFP4、all-gather EP MXFP4 和低精度 token 分发路径。 [#11014](https://github.com/vllm-project/vllm-ascend/issues/11014) [#11287](https://github.com/vllm-project/vllm-ascend/issues/11287) [#11718](https://github.com/vllm-project/vllm-ascend/issues/11718) [#11766](https://github.com/vllm-project/vllm-ascend/issues/11766)

##### 功能特性

- 增加了虚拟宽度网络 Eagle3 和 Eagle3 支持，并带有分块流水线并行。 [#10042](https://github.com/vllm-project/vllm-ascend/issues/10042) [#10566](https://github.com/vllm-project/vllm-ascend/issues/10566)

##### 性能

- 优化了 SFA DSA-CP 输出合并，使用 All-to-All 通信和 PCP FlashAttention 恢复/输出合并。 [#12137](https://github.com/vllm-project/vllm-ascend/issues/12137) [#11842](https://github.com/vllm-project/vllm-ascend/issues/11842)
- 避免了上下文并行推测解码元数据中的 H2D 同步，并在异步 H2D 复制前快照查询位置。 [#11862](https://github.com/vllm-project/vllm-ascend/issues/11862) [#12071](https://github.com/vllm-project/vllm-ascend/issues/12071)
- 使用线程池并行化 KV-cache 接收，并为 DSA-CP 输出投影 TP 权重启用了异步 all-gather。 [#10548](https://github.com/vllm-project/vllm-ascend/issues/10548) [#10694](https://github.com/vllm-project/vllm-ascend/issues/10694)
- 在 SFA 元数据中向量化了本地序列长度计算。 [#11816](https://github.com/vllm-project/vllm-ascend/issues/11816)

##### 稳定性与错误修复

- 修复了Qwen MoE在Ascend 310P上的路由溢出和共享专家门控矩阵乘法失败问题。 [#11391](https://github.com/vllm-project/vllm-ascend/issues/11391) [#11730](https://github.com/vllm-project/vllm-ascend/issues/11730)
- 修复了当KV块组仅部分缺失时，AscendStore父块哈希链的问题。 [#12252](https://github.com/vllm-project/vllm-ascend/issues/12252)
- 禁用了在启用融合MC2时的共享专家多流重叠，以避免不支持的配置。 [#12245](https://github.com/vllm-project/vllm-ascend/issues/12245)
- 修复了DCP/DP服务挂起问题，并将重计算调度器限制为仅解码节点。 [#12034](https://github.com/vllm-project/vllm-ascend/issues/12034) [#11490](https://github.com/vllm-project/vllm-ascend/issues/11490)
- 将AscendStore初始化延迟到第一个真实解码请求。 [#11673](https://github.com/vllm-project/vllm-ascend/issues/11673)
- 修复了SFA与DSA-CP及多个推测令牌时的低MTP接受率问题。 [#10878](https://github.com/vllm-project/vllm-ascend/issues/10878)

##### 依赖项

- 上游vLLM : v0.23.0。
- Python : >= 3.10, < 3.13。
- CANN : A2、A3和Ascend 950使用9.0.1；310P的特定平台CANN包请参考其安装指南。
- PyTorch / torchnpu : 2.10.0 / 2.10.0.post2。
- Triton Ascend : 3.2.1。
- Mooncake : 发布镜像中为0.3.11.post1。

##### 即将弃用

- 层分片。
- FlashComm2。
- FlashComm3多流重叠门控。
- 汉明稀疏。
- 异步指数重叠。
- Matmul all-reduce和matmul all-reduce RMSNorm融合。
- 权重预取。
- 动态批处理SLO。
- KV池中的KV卸载。
- 融合MC2模式2 ( enablefusedmc2=2 )。
- 分页注意力和 pashapelist 。
- 选定的插件环境变量；其配置将迁移到等效的 --additional-config 选项。

##### 已知问题

- 在v0.23.0中，不支持流水线并行（PP）与预填充上下文并行（PCP）的组合。该组合的支持将推迟到后续版本。
- 原先的 enablesparsec8 选项已拆分为 enablesparsesfac8 和 enablesparselic8 。现有的 --additional-config 设置必须根据是否需要Sparse Flash Attention C8、LightningIndexer C8或两者，使用其中一个或两个新选项。 [#12351](https://github.com/vllm-project/vllm-ascend/issues/12351)
- 负载均衡代理可能吞掉解码错误并返回空的HTTP 200响应。 [#12166](https://github.com/vllm-project/vllm-ascend/issues/12166)
- 当请求的所有拉取任务完成前发生重新格式化时，KV缓存传输可能产生精度问题和TP分片不一致。 [#12359](https://github.com/vllm-project/vllm-ascend/issues/12359)

##### 亮点

- 用于 RL 工作负载的 HCCL 权重传输 ：为 Ascend NPU 添加了基于 HCCL 的权重传输后端，使训练器和推理工作节点能够在 RL 流水线中同步权重，而无需依赖 CUDA/NCCL。 [#9152](https://github.com/vllm-project/vllm-ascend/issues/9152)
- Ascend 950 扩展 ：扩展了 Ascend 950 的支持，包括 W8A8/W4A8 动态量化和平台特定的 CPU 绑定支持。 [#10236](https://github.com/vllm-project/vllm-ascend/issues/10236) [#10483](https://github.com/vllm-project/vllm-ascend/issues/10483)

##### 功能特性

- 为 DFlash 工作负载添加了多模态输入支持。 [#9340](https://github.com/vllm-project/vllm-ascend/issues/9340)
- P-Eagle 和 PARD 现已成为稳定的并行推测解码方法，并已通过验证测试。
- 为混合 Mamba 模型添加了 KV 消费者部分组缓存。 [#10009](https://github.com/vllm-project/vllm-ascend/issues/10009)
- [实验性] 为同一台机器上的多个 DP 等级添加了 SSD 支持，以避免 Mooncake 卸载目录中的本地等级路径冲突。 [#10477](https://github.com/vllm-project/vllm-ascend/issues/10477)

##### 硬件与算子支持

- 为 Ascend 950 添加了 W8A8/W4A8 动态量化支持。 [#10236](https://github.com/vllm-project/vllm-ascend/issues/10236)
- 为 Ascend 950 服务器拓扑和进程布局添加了 Ascend 950 CPU 绑定支持。 [#10483](https://github.com/vllm-project/vllm-ascend/issues/10483)

##### 性能

- 跳过了 Mamba 组的 computeslotmapping ，以减少混合缓存路径中的不必要工作。 [#10492](https://github.com/vllm-project/vllm-ascend/issues/10492)

##### 文档

- 更新了上下文并行、EPLB 和推测解码的文档。 [#10332](https://github.com/vllm-project/vllm-ascend/issues/10332)

##### 已知问题

- MiniMax 2.7 双节点 16 卡部署在负载下运行 10-20 分钟后可能挂起或崩溃。 [#10591](https://github.com/vllm-project/vllm-ascend/issues/10591)
- 使用 PD 分离加 MTP 的 Qwen3.x 仍可能出现精度问题，因为之前的 KVCache 块可能保持脏状态。 [#10961](https://github.com/vllm-project/vllm-ascend/issues/10961)

##### 亮点

- Hybrid与Mamba对齐前缀缓存 ：为Hybrid和Mamba架构新增基于对齐的前缀缓存机制，提升相关序列间的缓存命中率。 [#9533](https://github.com/vllm-project/vllm-ascend/issues/9533)
- FULLANDPIECEWISE图模式 ：引入结合全图与分段策略的混合图编译模式。需要HDK 25.5.1+ / CANN 8.5.0+以移除旧的流预算限制，从而在A3上支持约32k个图，在Ascend 950上支持约64k个图。 [#9572](https://github.com/vllm-project/vllm-ascend/issues/9572) [#9962](https://github.com/vllm-project/vllm-ascend/issues/9962)
- Python 3.12支持 ：Dockerfiles和setup.py现已正式支持Python 3.12，所有基础镜像已从 py3.11 升级至 py3.12 。 [#9558](https://github.com/vllm-project/vllm-ascend/issues/9558)

##### 功能特性

- 新增 Hybrid & Mamba Align Prefix Cache，提升 Hybrid 与 Mamba 架构下的前缀缓存复用率。 [#9533](https://github.com/vllm-project/vllm-ascend/issues/9533)
- 新增分层 KV 缓存事件回调，实现更精细的逐层可观测性与控制能力。 [#9468](https://github.com/vllm-project/vllm-ascend/issues/9468)
- 新增 FULLANDPIECEWISE 图模式，这是一种融合全图与分段两种方式的混合编译策略。 需要 HDK 25.5.1+ / CANN 8.5.0+ 以移除旧的 stream 预算限制，从而支持显著更多的图捕获——A3 上约 32k，昇腾950 上约 64k。相应地，旧的捕获尺寸裁剪逻辑已被清理。 [#9572](https://github.com/vllm-project/vllm-ascend/issues/9572) [#9962](https://github.com/vllm-project/vllm-ascend/issues/9962)
- 新增昇腾950上的 W4A8 MXFP4 量化支持。 [#8265](https://github.com/vllm-project/vllm-ascend/issues/8265)
- 新增昇腾950上的 MXFP8 FlashCommV3 支持。 [#9671](https://github.com/vllm-project/vllm-ascend/issues/9671)
- 为 W4A8 MoE 压缩张量和 C8 量化（GQA）新增 NZ 布局支持。 [#9625](https://github.com/vllm-project/vllm-ascend/issues/9625) [#9721](https://github.com/vllm-project/vllm-ascend/issues/9721)
- 新增投机解码中草稿模型的 D2D NetLoader 权重加载支持。 [#9893](https://github.com/vllm-project/vllm-ascend/issues/9893)
- 新增 Mooncake Connector 的 hybrid attention 支持。 [#8850](https://github.com/vllm-project/vllm-ascend/issues/8850)
- 新增 Mooncake KV 池使用优化。 [#7820](https://github.com/vllm-project/vllm-ascend/issues/7820)
- 新增 KV Pool 支持，可在不进行 hybrid 重算的情况下加载失败的 block ID。 [#9701](https://github.com/vllm-project/vllm-ascend/issues/9701)
- 新增 NPU 存储元数据调试辅助工具，提升问题定位能力。 [#9189](https://github.com/vllm-project/vllm-ascend/issues/9189)
- 在 executemodel() 中新增 torch reserved/allocated 内存 profiling。 [#9765](https://github.com/vllm-project/vllm-ascend/issues/9765)
- 新增 EPLB 专家热度指标以及 EPLB 耗时数据的对外暴露。 [#9536](https://github.com/vllm-project/vllm-ascend/issues/9536)
- 创建 HCCL 配置时新增 groupname 参数，以便更好地管理通信组。 [#9667](https://github.com/vllm-project/vllm-ascend/issues/9667)
- 在 PCP/DCP 下启用前缀缓存，使分离式部署中的 prefill 与 decode 阶段可复用 KV 缓存。 [#9638](https://github.com/vllm-project/vllm-ascend/issues/9638)
- 新增简单且通用的 CPU KV Cache 卸载支持。 [#8743](https://github.com/vllm-project/vllm-ascend/issues/8743)
- 新增带内嵌客户端的 Mooncake SSD 卸载，用于大规模 KV 缓存存储。 [#9731](https://github.com/vllm-project/vllm-ascend/issues/9731)
- 重新加入 npugraphex 的代码启动编译缓存（此前曾被回退），缩短预热时间。 [#9914](https://github.com/vllm-project/vllm-ascend/issues/9914)
- 在 KV 缓存分配前新增 ACL 图内存估算，防止图捕获过程中出现 OOM。 [#9865](https://github.com/vllm-project/vllm-ascend/issues/9865)
- 新增面向强化学习场景的 batchinvariantops 配置。 [#10034](https://github.com/vllm-project/vllm-ascend/issues/10034)
- 使负载均衡代理示例适配共享调度器 worker。 [#9645](https://github.com/vllm-project/vllm-ascend/issues/9645)

##### 硬件与算子支持

- 新增对 Ascend 950 的自定义 GDN 算子支持，包含一个新的融合 GDN 门控 AscendC 算子（ fusedgdngating ）。 [#9382](https://github.com/vllm-project/vllm-ascend/issues/9382) [#9601](https://github.com/vllm-project/vllm-ascend/issues/9601)
- 新增 A2/A3 和 Ascend 950 压缩器算子路径。 [#9350](https://github.com/vllm-project/vllm-ascend/issues/9350)
- 适配 GDN 和 Conv1D 算子以支持 Ascend 950 平台。 [#9224](https://github.com/vllm-project/vllm-ascend/issues/9224)
- 新增 Ascend 950 Dockerfile 和分离式 PD 端点配置文档。 [#9723](https://github.com/vllm-project/vllm-ascend/issues/9723) [#9690](https://github.com/vllm-project/vllm-ascend/issues/9690)
- 移除未使用的 MC2 预填充自定义算子，以精简算子表面。 [#9919](https://github.com/vllm-project/vllm-ascend/issues/9919)
- 新增在 Ascend 950 设备上的稀疏 Flash Attention 支持。 [#9825](https://github.com/vllm-project/vllm-ascend/issues/9825)
- 新增 LightningIndexer 和 SparseFlashAttention ACLNN 算子，以改善稀疏注意力性能。 [#9491](https://github.com/vllm-project/vllm-ascend/issues/9491)

##### 性能

- 优化了310P MoE路由路径以提升吞吐量。 [#9105](https://github.com/vllm-project/vllm-ascend/issues/9105)
- 为W4A8 MoE压缩张量增加了NZ格式支持，提供更好的内存访问模式。 [#9625](https://github.com/vllm-project/vllm-ascend/issues/9625)
- 为带有推测解码的PCP/DCP增加了不规则掩码构建优化，提升了效率。 [#9678](https://github.com/vllm-project/vllm-ascend/issues/9678)
- 重构了reduce采样以消除补丁行为，并同时支持DFlash和MTP。 [#9735](https://github.com/vllm-project/vllm-ascend/issues/9735)

##### 稳定性与错误修复

- 修复了与Eagle3的推测解码MLA形状不匹配问题，并增加了DeepSeek V2 Eagle3支持。 [#9703](https://github.com/vllm-project/vllm-ascend/issues/9703)
- 修复了在词汇表缩减（草稿到目标）情况下DFlash的草稿 lmhead 保留问题。 [#9795](https://github.com/vllm-project/vllm-ascend/issues/9795)
- 修复了Ascend 950上由 tokenindicestosample 引起的草稿模型索引越界错误。 [#9867](https://github.com/vllm-project/vllm-ascend/issues/9867)
- 增加了对草稿模型的DCP验证，以便及早发现配置不匹配。 [#9717](https://github.com/vllm-project/vllm-ascend/issues/9717)
- 修复了DSA压缩空闲虚拟图的越界问题。 [#9818](https://github.com/vllm-project/vllm-ascend/issues/9818)
- 修复了AscendMultiConnector中的HMA支持。 [#9782](https://github.com/vllm-project/vllm-ascend/issues/9782)
- 修补了GLM工具调用最终块以实现正确的流式终止。 [#9787](https://github.com/vllm-project/vllm-ascend/issues/9787)
- 修复了OpenAI格式聊天响应中发出空 toolcalls 的问题。 [#9791](https://github.com/vllm-project/vllm-ascend/issues/9791)
- 修复了310P上 causalconv1dv310 算子的精度。 [#9720](https://github.com/vllm-project/vllm-ascend/issues/9720)
- 修复了ACL dtype映射表以实现正确的dtype转换。 [#9826](https://github.com/vllm-project/vllm-ascend/issues/9826)
- 对 wqb 矩阵乘法进行分块以规避NPU 65536维度限制。 [#9780](https://github.com/vllm-project/vllm-ascend/issues/9780)
- 优化了eager模式下的路由器专家并修复了通信处理。 [#9728](https://github.com/vllm-project/vllm-ascend/issues/9728)
- 在 put 时对KV存储进行延迟初始化以避免过早分配资源。 [#9771](https://github.com/vllm-project/vllm-ascend/issues/9771)
- 修复了P/D部署中MTP占位符超过最大模型长度的问题。 [#9749](https://github.com/vllm-project/vllm-ascend/issues/9749)
- 为Mooncake混合连接器增加了压缩比和块ID裁剪。 [#9808](https://github.com/vllm-project/vllm-ascend/issues/9808)
- 修复了测试资源中 qwen.png 的FileNotFoundError。 [#9907](https://github.com/vllm-project/vllm-ascend/issues/9907)
- 修复了后端单元测试回归。 [#9805](https://github.com/vllm-project/vllm-ascend/issues/9805)
- 修复了Mooncake逐层KV传输连接器中的PCP握手端口冲突。 [#10019](https://github.com/vllm-project/vllm-ascend/issues/10019)
- 减少了稀疏C8的Mooncake KV缓存注册区域以避免资源耗尽。 [#10102](https://github.com/vllm-project/vllm-ascend/issues/10102)
- 修复了共享专家中的W4A8 MXFP量化。 [#10153](https://github.com/vllm-project/vllm-ascend/issues/10153)
- 修复了多DP场景下MoE挂起的问题。 [#10117](https://github.com/vllm-project/vllm-ascend/issues/10117)
- 修复了 topk 和 topp 可能为None时的reduce sampling问题。 [#10004](https://github.com/vllm-project/vllm-ascend/issues/10004)
- 增加了用于控制DP元数据allreduce通信的环境变量。 [#10046](https://github.com/vllm-project/vllm-ascend/issues/10046)
- 修复了 tokenindicestosample 的索引越界错误。 [#10080](https://github.com/vllm-project/vllm-ascend/issues/10080)
- 修复了 chunkscaleddotkktfwdkernel 的精度问题。 [#10033](https://github.com/vllm-project/vllm-ascend/issues/10033)
- 修复了Ascend 950上 splitqkvrmsnormrope Triton内核的精度。 [#9849](https://github.com/vllm-project/vllm-ascend/issues/9849)
- 修复了lmhead并行特性断言和夜间测试失败。 [#10100](https://github.com/vllm-project/vllm-ascend/issues/10100)
- 修复了NPU MoE量化方法以正确支持仅TP配置。 [#9908](https://github.com/vllm-project/vllm-ascend/issues/9908)
- 通过更新 discardrequestmask 修复了分块流水线并行卡住的问题。 [#9843](https://github.com/vllm-project/vllm-ascend/issues/9843)
- 修复了 cudagraphconfig 模式 FULL 的边界情况。 [#9863](https://github.com/vllm-project/vllm-ascend/issues/9863)
- 移除了 updateaclgraphsizes 中遗留的捕获大小剪枝。 [#9962](https://github.com/vllm-project/vllm-ascend/issues/9962)
- 修复了注意力中DSA v1 W8A8动态冲突。 [#9476](https://github.com/vllm-project/vllm-ascend/issues/9476)
- 修复了GLM流式工具调用名称保留问题。 [#10361](https://github.com/vllm-project/vllm-ascend/issues/10361)
- 修复了FP32 MM编码器注意力支持。 [#10200](https://github.com/vllm-project/vllm-ascend/issues/10200)
- 使vllm-ascend与上游vLLM单元测试预期保持一致。 [#10146](https://github.com/vllm-project/vllm-ascend/issues/10146)

##### 依赖项

- Python : Python 3.12 现已正式支持，并作为所有 Docker 镜像的默认版本。Python 3.10 和 3.11 仍受支持。 [#9558](https://github.com/vllm-project/vllm-ascend/issues/9558)
- 上游 vLLM : 从 v0.20.2 升级至 v0.21.0。 [#9835](https://github.com/vllm-project/vllm-ascend/issues/9835)
- xlite : 从 0.1.0rc9.dev210 升级至 0.1.0rc10.dev210 。
- CANN : A2/A3/Ascend 950 使用 9.0.0（与 v0.20.2rc1 相同）； 310P 使用 CANN 9.1.0 beta 。 注意 ： FULLANDPIECEWISE 需要 HDK 25.5.1+ / CANN 8.5.0+ 以修复流预算问题；旧版本仍受限于旧版流预算，可能回退至 PIECEWISE 。
- PyTorch / torchnpu : 2.10.0（与 v0.20.2rc1 相同）。
- triton-ascend : 3.2.1（与 v0.20.2rc1 相同）。
- Mooncake : 从 v0.3.8.post1 升级至 v0.3.9。 [#10339](https://github.com/vllm-project/vllm-ascend/issues/10339)

##### 重大变更与迁移说明

- VLLMASCENDENABLECONTEXTPARALLEL 已移除 ：环境变量 VLLMASCENDENABLECONTEXTPARALLEL 已在迁移至 AscendConfig 的过程中移除。用户应将剩余使用迁移至等效的 AscendConfig 选项。 [#9668](https://github.com/vllm-project/vllm-ascend/issues/9668)
- DSA-CP 配置解耦 ：DSA-CP 现在通过 additionalconfig.enabledsacp 控制，与 FlashComm1 开关解耦。之前依赖 FC1 隐式启用 DSA-CP 的用户现在必须显式设置 enableflashcomm1 和 enabledsacp 。 [#9697](https://github.com/vllm-project/vllm-ascend/issues/9697) [#9910](https://github.com/vllm-project/vllm-ascend/issues/9910)
- Docker 镜像中的 Python 3.12 ：所有 Docker 基础镜像现在使用 Python 3.12（ py3.12 ）。如果您的部署或自定义镜像依赖 py3.11 ，请相应更新镜像标签。 [#9558](https://github.com/vllm-project/vllm-ascend/issues/9558)

##### 文档

- 刷新并优化了当前开发分支的文档。 [#9606](https://github.com/vllm-project/vllm-ascend/issues/9606)
- 更新了模型代码转换器编写指南。 [#9881](https://github.com/vllm-project/vllm-ascend/issues/9881)
- 添加了 Ascend 950 分离式 PD 端点配置文档。 [#9690](https://github.com/vllm-project/vllm-ascend/issues/9690)

##### 已知问题

- 在较旧 HDK/CANN 上的 FULLANDPIECEWISE ：HDK < 25.5.1 / CANN < 8.5.0 的软件栈仍存在旧的 stream-budget 限制，可能导致图捕获失败或回退到 PIECEWISE 模式。建议升级到 HDK 25.5.1+ / CANN 8.5.0+ 以获得完整的 FULLANDPIECEWISE 支持。

#### v0.22.1rc1 · 2026.06.30（中文）

##### 亮点

- 用于 RL 工作负载的 HCCL 权重传输 ：为 Ascend NPU 添加了基于 HCCL 的权重传输后端，使得训练器和推理工作器无需 CUDA/NCCL 依赖即可在 RL 流水线中同步权重。 [#9152](https://github.com/vllm-project/vllm-ascend/issues/9152)
- Ascend 950 扩展 ：扩展了 Ascend 950 支持，包括 W8A8/W4A8 动态量化和平台特定的 CPU 绑定支持。 [#10236](https://github.com/vllm-project/vllm-ascend/issues/10236) [#10483](https://github.com/vllm-project/vllm-ascend/issues/10483)

##### 功能特性

- 为 DFlash 工作负载添加了多模态输入支持。 [#9340](https://github.com/vllm-project/vllm-ascend/issues/9340)
- P-Eagle 和 PARD 现在是稳定的并行推测解码方法，并已通过验证测试。
- 为混合 Mamba 模型添加了 KV 消费者部分组缓存。 [#10009](https://github.com/vllm-project/vllm-ascend/issues/10009)
- [实验性] 为同一台机器上的多个 DP rank 添加了 SSD 支持，以避免 Mooncake 卸载目录中的本地 rank 路径冲突。 [#10477](https://github.com/vllm-project/vllm-ascend/issues/10477)

##### 硬件和算子支持

- 为 Ascend 950 添加了 W8A8/W4A8 动态量化支持。 [#10236](https://github.com/vllm-project/vllm-ascend/issues/10236)
- 为 Ascend 950 服务器拓扑和进程布局添加了 Ascend 950 CPU 绑定支持。 [#10483](https://github.com/vllm-project/vllm-ascend/issues/10483)

##### 性能

- 跳过了 Mamba 组的 computeslotmapping ，以减少混合缓存路径中的不必要工作。 [#10492](https://github.com/vllm-project/vllm-ascend/issues/10492)

##### 文档

- 刷新了上下文并行、EPLB 和推测解码的文档。 [#10332](https://github.com/vllm-project/vllm-ascend/issues/10332)

##### 已知问题

- MiniMax 2.7 双节点 16 卡部署在负载下运行 10-20 分钟后可能会挂起或崩溃。 [#10591](https://github.com/vllm-project/vllm-ascend/issues/10591)
- Qwen3.x 配合 PD 分离和 MTP 仍可能出现精度问题，因为之前的 KVCache 块可能保持脏状态。 [#10961](https://github.com/vllm-project/vllm-ascend/issues/10961)

#### v0.21.0rc1 · 2026.06.16（中文）

##### 亮点

- Hybrid 和 Mamba 对齐前缀缓存 ：针对 Hybrid 和 Mamba 架构的基于对齐的新前缀缓存机制，提高了相关序列间的缓存命中率。 [#9533](https://github.com/vllm-project/vllm-ascend/issues/9533)
- FULLANDPIECEWISE 图模式 ：引入了一种结合全图与分段策略的混合图编译模式。 需要 HDK 25.5.1+ / CANN 8.5.0+ 以移除旧的流预算限制，从而在 A3 上支持约 32K 个图，在 Ascend 950 上支持约 64K 个图。 [#9572](https://github.com/vllm-project/vllm-ascend/issues/9572) [#9962](https://github.com/vllm-project/vllm-ascend/issues/9962)
- Python 3.12 支持 ：Dockerfiles 和 setup.py 现已正式支持 Python 3.12，所有基础镜像已从 py3.11 升级到 py3.12 。 [#9558](https://github.com/vllm-project/vllm-ascend/issues/9558)

##### 功能特性

- 增加了 Hybrid 和 Mamba 对齐前缀缓存，以改善 Hybrid 和 Mamba 架构中的前缀缓存复用。 [#9533](https://github.com/vllm-project/vllm-ascend/issues/9533)
- 增加了逐层 KV 缓存事件回调，以实现更精细的每层可观测性和控制。 [#9468](https://github.com/vllm-project/vllm-ascend/issues/9468)
- 增加了 FULLANDPIECEWISE 图模式，这是一种混合全图与分段方法的编译策略。 需要 HDK 25.5.1+ / CANN 8.5.0+ 以移除旧的流预算限制，从而支持显著更多的图捕获——在 A3 上约 32K 个，在 Ascend 950 上约 64K 个。相应地清理了旧的捕获大小修剪逻辑。 [#9572](https://github.com/vllm-project/vllm-ascend/issues/9572) [#9962](https://github.com/vllm-project/vllm-ascend/issues/9962)
- 增加了对 Ascend 950 的 W4A8 MXFP4 量化支持。 [#8265](https://github.com/vllm-project/vllm-ascend/issues/8265)
- 增加了 Ascend 950 上的 MXFP8 FlashCommV3 支持。 [#9671](https://github.com/vllm-project/vllm-ascend/issues/9671)
- 增加了对 W4A8 MoE 压缩张量和 C8 量化（GQA）的 NZ 布局支持。 [#9625](https://github.com/vllm-project/vllm-ascend/issues/9625) [#9721](https://github.com/vllm-project/vllm-ascend/issues/9721)
- 增加了推测解码中草稿模型的 D2D NetLoader 权重加载。 [#9893](https://github.com/vllm-project/vllm-ascend/issues/9893)
- 增加了 Mooncake Connector 混合注意力支持。 [#8850](https://github.com/vllm-project/vllm-ascend/issues/8850)
- 增加了 Mooncake KV 池使用优化。 [#7820](https://github.com/vllm-project/vllm-ascend/issues/7820)
- 增加了 KV 池对加载失败块 ID 的支持，无需混合重计算。 [#9701](https://github.com/vllm-project/vllm-ascend/issues/9701)
- 增加了 NPU 存储元数据调试助手，以改进故障排除。 [#9189](https://github.com/vllm-project/vllm-ascend/issues/9189)
- 在 executemodel() 中增加了 torch 保留/分配内存的性能分析。 [#9765](https://github.com/vllm-project/vllm-ascend/issues/9765)
- 增加了 EPLB 专家热度指标和 EPLB 耗时数据暴露。 [#9536](https://github.com/vllm-project/vllm-ascend/issues/9536)
- 在创建 HCCL 配置时增加了 groupname 参数，以实现更好的组管理。 [#9667](https://github.com/vllm-project/vllm-ascend/issues/9667)
- 启用了 PCP/DCP 的前缀缓存，允许在分离部署中跨预填充和解码阶段复用 KV 缓存。 [#9638](https://github.com/vllm-project/vllm-ascend/issues/9638)
- 增加了简单而通用的 CPU KV 缓存卸载支持。 [#8743](https://github.com/vllm-project/vllm-ascend/issues/8743)
- 增加了带有嵌入式客户端的 Mooncake SSD 卸载，用于大规模 KV 缓存存储。 [#9731](https://github.com/vllm-project/vllm-ascend/issues/9731)
- 重新添加了 npugraphex 的代码开始编译缓存（之前被回退），改善了预热时间。 [#9914](https://github.com/vllm-project/vllm-ascend/issues/9914)
- 在 KV 缓存分配前增加了 ACL 图内存估算，以防止图捕获期间的内存不足（OOM）。 [#9865](https://github.com/vllm-project/vllm-ascend/issues/9865)
- 新增强化学习场景下的batchinvariantops配置。 [#10034](https://github.com/vllm-project/vllm-ascend/issues/10034)
- 调整负载均衡代理示例以适配共享调度器工作节点。 [#9645](https://github.com/vllm-project/vllm-ascend/issues/9645)

##### 硬件和算子支持

- 新增Ascend 950自定义GDN算子支持，包含融合GDN门控AscendC算子（ fusedgdngating ）。 [#9382](https://github.com/vllm-project/vllm-ascend/issues/9382) [#9601](https://github.com/vllm-project/vllm-ascend/issues/9601)
- 新增A2/A3及Ascend 950压缩器算子路径。 [#9350](https://github.com/vllm-project/vllm-ascend/issues/9350)
- 适配GDN与Conv1D算子至Ascend 950平台。 [#9224](https://github.com/vllm-project/vllm-ascend/issues/9224)
- 新增Ascend 950 Dockerfile及解耦PD端点配置文档。 [#9723](https://github.com/vllm-project/vllm-ascend/issues/9723) [#9690](https://github.com/vllm-project/vllm-ascend/issues/9690)
- 移除未使用的MC2预填充自定义算子以精简算子表面。 [#9919](https://github.com/vllm-project/vllm-ascend/issues/9919)
- 新增Ascend 950设备上的稀疏Flash Attention支持。 [#9825](https://github.com/vllm-project/vllm-ascend/issues/9825)
- 新增LightningIndexer与SparseFlashAttention ACLNN算子以提升稀疏注意力性能。 [#9491](https://github.com/vllm-project/vllm-ascend/issues/9491)

##### 性能

- 优化310P MoE路由路径以提升吞吐量。 [#9105](https://github.com/vllm-project/vllm-ascend/issues/9105)
- 新增W4A8 MoE压缩张量的NZ格式支持，提供更优的内存访问模式。 [#9625](https://github.com/vllm-project/vllm-ascend/issues/9625)
- 新增PCP/DCP推测解码的不规则掩码构建优化，提升效率。 [#9678](https://github.com/vllm-project/vllm-ascend/issues/9678)
- 重构reduce采样以消除补丁行为并同时支持DFlash与MTP。 [#9735](https://github.com/vllm-project/vllm-ascend/issues/9735)

##### 稳定性与错误修复

- 修复推测解码MLA与Eagle3的形状不匹配问题，并新增DeepSeek V2 Eagle3支持。 [#9703](https://github.com/vllm-project/vllm-ascend/issues/9703)
- 修复DFlash在缩减（草稿到目标）词汇量时草稿 lmhead 的保留问题。 [#9795](https://github.com/vllm-project/vllm-ascend/issues/9795)
- 修复Ascend 950上由 tokenindicestosample 导致的草稿模型索引越界错误。 [#9867](https://github.com/vllm-project/vllm-ascend/issues/9867)
- 新增草稿模型的DCP验证功能以提前捕获配置不匹配问题。 [#9717](https://github.com/vllm-project/vllm-ascend/issues/9717)
- 修复DSA压缩空闲虚拟图越界问题。 [#9818](https://github.com/vllm-project/vllm-ascend/issues/9818)
- 修复AscendMultiConnector中的HMA支持。 [#9782](https://github.com/vllm-project/vllm-ascend/issues/9782)
- 修补GLM工具调用最终分块以实现正确的流式终止。 [#9787](https://github.com/vllm-project/vllm-ascend/issues/9787)
- 修复OpenAI格式聊天响应中发出空 toolcalls 的问题。 [#9791](https://github.com/vllm-project/vllm-ascend/issues/9791)
- 修复310P上 causalconv1dv310 算子的精度。 [#9720](https://github.com/vllm-project/vllm-ascend/issues/9720)
- 修复ACL数据类型映射表以实现正确的数据类型转换。 [#9826](https://github.com/vllm-project/vllm-ascend/issues/9826)
- 分块处理 wqb 矩阵乘法以规避NPU 65536维度限制。 [#9780](https://github.com/vllm-project/vllm-ascend/issues/9780)
- 优化即时模式下的路由专家并修复通信处理。 [#9728](https://github.com/vllm-project/vllm-ascend/issues/9728)
- 在 put 操作时延迟初始化KV存储以避免过早资源分配。 [#9771](https://github.com/vllm-project/vllm-ascend/issues/9771)
- 修复P/D部署中MTP占位符超过最大模型长度的问题。 [#9749](https://github.com/vllm-project/vllm-ascend/issues/9749)
- 新增Mooncake混合连接器的压缩比与块ID裁剪功能。 [#9808](https://github.com/vllm-project/vllm-ascend/issues/9808)
- 修复测试资源中 qwen.png 的FileNotFoundError错误。 [#9907](https://github.com/vllm-project/vllm-ascend/issues/9907)
- 修复了后端单元测试回归问题。 [#9805](https://github.com/vllm-project/vllm-ascend/issues/9805)
- 修复了Mooncake逐层KV传输连接器中的PCP握手端口冲突。 [#10019](https://github.com/vllm-project/vllm-ascend/issues/10019)
- 为稀疏C8减少了Mooncake KV缓存注册区域，以避免资源耗尽。 [#10102](https://github.com/vllm-project/vllm-ascend/issues/10102)
- 修复了共享专家中的W4A8 MXFP量化问题。 [#10153](https://github.com/vllm-project/vllm-ascend/issues/10153)
- 修复了多DP场景中MoE挂起的问题。 [#10117](https://github.com/vllm-project/vllm-ascend/issues/10117)
- 修复了 topk 和 topp 可能为None时的reduce采样问题。 [#10004](https://github.com/vllm-project/vllm-ascend/issues/10004)
- 新增了用于控制DP元数据allreduce通信的环境变量。 [#10046](https://github.com/vllm-project/vllm-ascend/issues/10046)
- 修复了 tokenindicestosample 索引越界错误。 [#10080](https://github.com/vllm-project/vllm-ascend/issues/10080)
- 修复了 chunkscaleddotkktfwdkernel 精度问题。 [#10033](https://github.com/vllm-project/vllm-ascend/issues/10033)
- 修复了Ascend 950上 splitqkvrmsnormrope Triton内核的精度问题。 [#9849](https://github.com/vllm-project/vllm-ascend/issues/9849)
- 修复了lmhead并行特性断言和夜间测试失败问题。 [#10100](https://github.com/vllm-project/vllm-ascend/issues/10100)
- 修复了NPU MoE量化方法以正确支持仅TP配置。 [#9908](https://github.com/vllm-project/vllm-ascend/issues/9908)
- 通过更新 discardrequestmask 修复了分块流水线并行卡住问题。 [#9843](https://github.com/vllm-project/vllm-ascend/issues/9843)
- 修复了 cudagraphconfig 模式 FULL 的边界情况。 [#9863](https://github.com/vllm-project/vllm-ascend/issues/9863)
- 移除了 updateaclgraphsizes 中的旧版捕获大小剪枝。 [#9962](https://github.com/vllm-project/vllm-ascend/issues/9962)
- 修复了注意力中DSA v1 W8A8动态冲突问题。 [#9476](https://github.com/vllm-project/vllm-ascend/issues/9476)
- 修复了GLM流式工具调用名称保留问题。 [#10361](https://github.com/vllm-project/vllm-ascend/issues/10361)
- 修复了FP32 MM编码器注意力支持。 [#10200](https://github.com/vllm-project/vllm-ascend/issues/10200)
- 使vllm-ascend与上游vLLM单元测试预期对齐。 [#10146](https://github.com/vllm-project/vllm-ascend/issues/10146)

##### 依赖项

- Python ：Python 3.12现已正式支持，并作为所有Docker镜像的默认版本。Python 3.10和3.11仍受支持。 [#9558](https://github.com/vllm-project/vllm-ascend/issues/9558)
- 上游vLLM ：从v0.20.2升级至v0.21.0。 [#9835](https://github.com/vllm-project/vllm-ascend/issues/9835)
- xlite ：从 0.1.0rc9.dev210 升级至 0.1.0rc10.dev210 。
- CANN ：A2/A3/Ascend 950使用9.0.0（与v0.20.2rc1相同）； 310P使用CANN 9.1.0 beta 。 注意 ： FULLANDPIECEWISE 需要HDK 25.5.1+ / CANN 8.5.0+以修复流预算问题；旧版本仍受旧版流预算限制，可能回退至 PIECEWISE 。
- PyTorch / torchnpu ：2.10.0（与v0.20.2rc1相同）。
- triton-ascend ：3.2.1（与v0.20.2rc1相同）。
- Mooncake ：从v0.3.8.post1升级至v0.3.9。 [#10339](https://github.com/vllm-project/vllm-ascend/issues/10339)

##### 重大变更与迁移说明

- VLLMASCENDENABLECONTEXTPARALLEL 已移除 ：环境变量 VLLMASCENDENABLECONTEXTPARALLEL 已随迁移至 AscendConfig 而移除。用户应将所有剩余使用迁移至等效的AscendConfig选项。 [#9668](https://github.com/vllm-project/vllm-ascend/issues/9668)
- DSA-CP配置解耦 ：DSA-CP现通过 additionalconfig.enabledsacp 控制，与FlashComm1开关解耦。之前依赖FC1隐式启用DSA-CP的用户，现在必须显式设置 enableflashcomm1 和 enabledsacp 。 [#9697](https://github.com/vllm-project/vllm-ascend/issues/9697) [#9910](https://github.com/vllm-project/vllm-ascend/issues/9910)
- Docker 镜像中的 Python 3.12 ：所有 Docker 基础镜像现已使用 Python 3.12（ py3.12 ）。如果您的部署或自定义镜像依赖于 py3.11 ，请相应更新镜像标签。 [#9558](https://github.com/vllm-project/vllm-ascend/issues/9558)

##### 文档

- 刷新并优化了当前开发分支的文档。 [#9606](https://github.com/vllm-project/vllm-ascend/issues/9606)
- 更新了模型代码转换器编写指南。 [#9881](https://github.com/vllm-project/vllm-ascend/issues/9881)
- 新增了 Ascend 950 解耦式 PD 端点配置文档。 [#9690](https://github.com/vllm-project/vllm-ascend/issues/9690)

##### 已知问题

- 旧版 HDK/CANN 上的 FULLANDPIECEWISE ：HDK < 25.5.1 / CANN < 8.5.0 栈仍存在旧的流预算限制，可能导致图捕获失败或回退到 PIECEWISE 模式。建议升级至 HDK 25.5.1+ / CANN 8.5.0+ 以获得完整的 FULLANDPIECEWISE 支持。

#### v0.20.2rc1 · 2026.06.03（中文）

##### 功能特性

- 新增Flash Attention 3支持，实现训练推理一致性。后端已在vLLM Ascend中就绪，待FA3包公开发布后即可直接使用。 [#9060](https://github.com/vllm-project/vllm-ascend/issues/9060)
- 新增DeepSeek PCP/DCP适配，提升对分离式部署的支持。 [#9058](https://github.com/vllm-project/vllm-ascend/issues/9058)
- 新增专用开关 additionalconfig.enabledsacp ，将DSA-CP与FC1解耦。DSA-CP现在需要同时显式启用FC1和DSA-CP，允许在需要时保持FC1启用而禁用DSA-CP。 [#9878](https://github.com/vllm-project/vllm-ascend/issues/9878)
- 新增DFlash工作负载的合并图支持。 [#9074](https://github.com/vllm-project/vllm-ascend/issues/9074)

##### 硬件与算子支持

- 在Ascend 950系列产品上启用了MXFP4 flatquant和行并行支持。 [#9391](https://github.com/vllm-project/vllm-ascend/issues/9391)
- 在Ascend 950系列产品上启用了MXFP4/MXFP8量化的MC2分发与合并支持。 [#9365](https://github.com/vllm-project/vllm-ascend/issues/9365) [#9328](https://github.com/vllm-project/vllm-ascend/issues/9328)

##### 性能

- 修复了新重叠路径中 cvindexerqkvprepare 多流并行未启用的问题。 [#9530](https://github.com/vllm-project/vllm-ascend/issues/9530)
- 通过移除PIECEWISE模式下的同步点，降低了主机设备同步开销。 [#9025](https://github.com/vllm-project/vllm-ascend/issues/9025)
- 优化了FusedMoE中共享专家的重叠时序。 [#9413](https://github.com/vllm-project/vllm-ascend/issues/9413)
- [实验性] 新增 enablereducesample 缩减采样，降低分布式贪婪、top-k/top-p和拒绝采样路径中的张量并行通信开销。 [#8308](https://github.com/vllm-project/vllm-ascend/issues/8308)

##### 依赖项

- 将匹配的上游vLLM基线升级到v0.20.2。 [#9270](https://github.com/vllm-project/vllm-ascend/issues/9270)
- 将CANN升级到9.0.0，并将triton-ascend升级到3.2.1。 [#9085](https://github.com/vllm-project/vllm-ascend/issues/9085)
- 将PyTorch和TorchNPU升级到2.10.0。 [#9128](https://github.com/vllm-project/vllm-ascend/issues/9128)

##### 重大变更与迁移说明

- 将一组运行时选项从环境变量迁移至 AscendConfig ，包括将FC1/FlashComm1开关迁移至 additionalconfig.enableflashcomm1 。升级时请检查配置代码和部署清单。 [#9064](https://github.com/vllm-project/vllm-ascend/issues/9064)
- 默认禁用了SwiGLU clamp，这可能会略微改变之前依赖旧默认值的工作负载行为。 [#9438](https://github.com/vllm-project/vllm-ascend/issues/9438)

##### 文档

- 刷新了当前主分支发布线的部署和功能文档。 [#9309](https://github.com/vllm-project/vllm-ascend/issues/9309) [#8968](https://github.com/vllm-project/vllm-ascend/issues/8968)

#### v0.18.0 · 2026.04.30（中文）

##### 亮点

- Qwen3.x支持 ：[实验性]无需任何代码修改即可支持Qwen3.x模型！
- EPLB（专家并行负载均衡） ：EPLB经过大量错误修复后更加稳定，性能也更好。EPLB现在在大多数情况下都能正常工作，推荐使用。 [#6528](https://github.com/vllm-project/vllm-ascend/issues/6528) [#7344](https://github.com/vllm-project/vllm-ascend/issues/7344) [#7890](https://github.com/vllm-project/vllm-ascend/issues/7890) [#6477](https://github.com/vllm-project/vllm-ascend/issues/6477)
- ACLGraph增强 ：ACLGraph现在支持为多步草稿捕获单个合并图，大大减少了多步推测解码场景中的主机瓶颈！ [#5553](https://github.com/vllm-project/vllm-ascend/issues/5553) [#5940](https://github.com/vllm-project/vllm-ascend/issues/5940)
- KV池化 ：增强的KV池与Mooncake连接器现在支持稀疏注意力，并且添加了LMCacheAscendConnector作为Ascend的新KV缓存池化解决方案，支持HIXL互连的FabricMem模式，支持yuanrong作为AscendStoreConnector的后端，现在MooncakeLayerwiseConnector可以与KV池化一起激活。与之前的版本相比，KV池化在TTFT上有巨大的性能优化！ [#6339](https://github.com/vllm-project/vllm-ascend/issues/6339) [#6882](https://github.com/vllm-project/vllm-ascend/issues/6882) [#6806](https://github.com/vllm-project/vllm-ascend/issues/6806) [#6869](https://github.com/vllm-project/vllm-ascend/issues/6869) [#7032](https://github.com/vllm-project/vllm-ascend/issues/7032)
- PD分离 ：Mooncake逐层连接器现在支持混合注意力管理器和PCP功能。 [#7022](https://github.com/vllm-project/vllm-ascend/issues/7022) [#6627](https://github.com/vllm-project/vllm-ascend/issues/6627)
- NPU Graph EX (npugraphex) 默认启用 ：npugraphex功能现在默认启用，通过集成的inductor pass和MatmulAllReduceAddRMSNorm融合提供更好的图优化。 [#6354](https://github.com/vllm-project/vllm-ascend/issues/6354) [#6664](https://github.com/vllm-project/vllm-ascend/issues/6664) [#6006](https://github.com/vllm-project/vllm-ascend/issues/6006)
- RL（强化学习） ：[实验性]RL通过使用AscendC和triton op实现的批量不变特性得到增强，并添加了路由重放功能。 [#6590](https://github.com/vllm-project/vllm-ascend/issues/6590) [#6696](https://github.com/vllm-project/vllm-ascend/issues/6696)
- CPU绑定默认启用 ：启用了仅限ARM的CPU绑定，采用全局切片A3策略，提高了主机绑定场景中的推理吞吐量。 [#6686](https://github.com/vllm-project/vllm-ascend/issues/6686)

##### 功能特性

- 混合模型现在支持前缀缓存。 [#7103](https://github.com/vllm-project/vllm-ascend/issues/7103)
- Flash Comm V1现在支持带有MLA的VL模型，消除了多模态服务的一个先前限制。 [#7390](https://github.com/vllm-project/vllm-ascend/issues/7390)
- VL MoE模型现在支持SP，并且移除了 spthreshold ，转而使用vLLM的 spmintokennum 。 [#7044](https://github.com/vllm-project/vllm-ascend/issues/7044)
- [实验性]流水线并行现在支持异步调度，提高了PP部署的吞吐量。 [#7136](https://github.com/vllm-project/vllm-ascend/issues/7136)
- Eagle3现在支持不带嵌入的QuaRot量化。 [#7038](https://github.com/vllm-project/vllm-ascend/issues/7038)
- 重构eagle3/mtp，eagle3和mtp现在使用相同的提议器。 [#6349](https://github.com/vllm-project/vllm-ascend/issues/6349) [#7033](https://github.com/vllm-project/vllm-ascend/issues/7033)

##### 硬件与算子支持

- 首次支持 310P，并带来大幅性能优化！ ：
- 支持 W8A8 量化。 [#6641](https://github.com/vllm-project/vllm-ascend/issues/6641) [#6454](https://github.com/vllm-project/vllm-ascend/issues/6454)
- 支持量化和非量化场景下的 weightNZ。 [#6705](https://github.com/vllm-project/vllm-ascend/issues/6705)
- 支持 W8A8SC 量化。 [#7075](https://github.com/vllm-project/vllm-ascend/issues/7075)
- 修复图模式下 post-sampling 不生效的问题。 [#8077](https://github.com/vllm-project/vllm-ascend/issues/8077)
- 为 300I DUO 增加 addrmsnorm 支持。 [#6704](https://github.com/vllm-project/vllm-ascend/issues/6704)
- 修复 310P 上 ngram 图重放的精度错误。 [#7134](https://github.com/vllm-project/vllm-ascend/issues/7134)
- 自定义算子 ：新增多个自定义算子，包括：
- 新增 Ascend Ops recurrentgateddeltarule 算子。 [#6725](https://github.com/vllm-project/vllm-ascend/issues/6725)
- 为 MoE 模型新增 GMM 自定义算子。 [#7010](https://github.com/vllm-project/vllm-ascend/issues/7010)
- 优化 splitqkvrmsnormrope 算子。 [#6827](https://github.com/vllm-project/vllm-ascend/issues/6827)
- Triton rope 现支持从 cossincache 进行 indexselecting。 [#5450](https://github.com/vllm-project/vllm-ascend/issues/5450)
- 新增 AscendC 融合算子 transposekvcachebyblock，以加速 GQA 传输。 [#6366](https://github.com/vllm-project/vllm-ascend/issues/6366)
- 优化 DispatchFFNCombine kernel 性能，并解决因 UB 访问未对齐导致的 vector 错误。 [#6468](https://github.com/vllm-project/vllm-ascend/issues/6468) [#6707](https://github.com/vllm-project/vllm-ascend/issues/6707)
- 重构并优化 CausalConv1d。 [#7495](https://github.com/vllm-project/vllm-ascend/issues/7495)

##### 性能

- 初始化性能 : 优化Triton算子重编译，减少因函数参数优化触发的冗余重建和不必要重编译。 [#7647](https://github.com/vllm-project/vllm-ascend/issues/7647) [#7645](https://github.com/vllm-project/vllm-ascend/issues/7645)

##### 依赖项

- vLLM ：升级到0.18.0，并放弃对0.17.0的支持。
- TorchNPU ：由于一些已知问题，升级到2.9.0.post1+git4c901a4。此版本无法默认安装，请手动升级。我们可以从此链接获取安装包： https://vllm-ascend.obs.cn-north-4.myhuaweicloud.com/vllm-ascend/torchnpu-2.9.0.post1%2Bgit4c901a4- \({PYTHONTAG}-\) .whl}-manylinux228${ARCH 。 注意： 如果CANN已升级到9.0.0版本，请同步将TorchNPU版本升级到2.9.0.post2。
- triton-ascend ：由于一些已知问题，升级到3.2.0.dev20260322。此版本无法默认安装，请手动升级。我们可以从此链接获取安装包： https://vllm-ascend.obs.cn-north-4.myhuaweicloud.com/vllm-ascend/tritonascend-3.2.0.dev20260322- \({PYTHONTAG}-\) -manylinux227 \({ARCH}.manylinux228\) .whl 。 注意： 如果CANN已升级到9.0.0版本，请同步将triton-ascend版本升级到3.2.1。
- Transformers ：升级到>= 4.57.4。
- Mooncake ：升级到3.9.0。

##### 弃用与重大变更

- 清理并弃用了 ProfileExecuteDuration 功能。 [#6461](https://github.com/vllm-project/vllm-ascend/issues/6461)
- 移除了自定义的 rotaryembedding 算子。 [#6523](https://github.com/vllm-project/vllm-ascend/issues/6523)
- 清理了未使用的环境变量 USEOPTIMIZEDMODEL 。 [#6618](https://github.com/vllm-project/vllm-ascend/issues/6618)
- 配置选项 enableflashcommv1 已重命名为 enablesp 。 [#6883](https://github.com/vllm-project/vllm-ascend/issues/6883)

##### 文档

- 在常见问题解答中添加了抢占指导。 [#8136](https://github.com/vllm-project/vllm-ascend/issues/8136)
- 清理了文档措辞和语法。 [#8073](https://github.com/vllm-project/vllm-ascend/issues/8073)
- 添加了 CPU 绑定的用户/开发者指南。 [#7045](https://github.com/vllm-project/vllm-ascend/issues/7045)
- 添加了 Memcache 使用指南。 [#6476](https://github.com/vllm-project/vllm-ascend/issues/6476)
- 添加了后缀推测解码的基准测试教程。 [#6323](https://github.com/vllm-project/vllm-ascend/issues/6323)
- 添加了 npugraphex 介绍文档。 [#6306](https://github.com/vllm-project/vllm-ascend/issues/6306)

##### 其他

- 为捕获模式添加异步通信检查。 [#8149](https://github.com/vllm-project/vllm-ascend/issues/8149)
- 修复了池化场景间的 KV Pool 冲突，并修复了 vLLM v0.18.0 上缺失的 KV 缓存放置问题。 [#8101](https://github.com/vllm-project/vllm-ascend/issues/8101) [#7874](https://github.com/vllm-project/vllm-ascend/issues/7874)
- 通过修正注意力状态处理修复了短提示转发问题。 [#8088](https://github.com/vllm-project/vllm-ascend/issues/8088)
- 恢复 globalbs=0 和 mc2mask 以支持统一令牌分发，并支持节点间 RoCE 分层 MC2 通信。 [#8040](https://github.com/vllm-project/vllm-ascend/issues/8040)
- 通过从反向映射切换为正向映射，修复了 AscendModelSlimConfig 中的量化配置键映射。 [#7716](https://github.com/vllm-project/vllm-ascend/issues/7716)
- 修复了在 PD 部署中运行 MTP 时全图中所有 D-Nodes 的支持问题。 [#5472](https://github.com/vllm-project/vllm-ascend/issues/5472)
- Layerwise connector 现在支持重计算调度器。 [#5900](https://github.com/vllm-project/vllm-ascend/issues/5900)
- 修复了池化代码问题并更新了使用指南。 [#6126](https://github.com/vllm-project/vllm-ascend/issues/6126)
- NPUWorker Profiler 现在支持 profileprefix 以获得更好的性能分析体验。 [#6968](https://github.com/vllm-project/vllm-ascend/issues/6968)

##### 已知问题

- 当前，在多 DP 且 token 数量较大的场景（ kvproducer 或 kvboth ）下，不建议使用 VLLMASCENDENABLEFUSEDMC2 ；该场景可能会跨 DP 产生大量填充 token，这些 token 会被路由到某些专家，导致某些 rank 接收的 token 过多，从而引发精度和性能问题。 [#8320](https://github.com/vllm-project/vllm-ascend/issues/8320)
- 当 prefill 请求的调度 token 数小于 1 + numspeculativetokens 时，PCP 与 eagle3 叠加可能会产生错误，这会使该 prefill 请求被视为 decode 请求，从而导致错误。 [#8402](https://github.com/vllm-project/vllm-ascend/issues/8402)
- 不支持 NPU 软分区 + CUDAGraphMode.PIECEWISE 。 [#8585](https://github.com/vllm-project/vllm-ascend/issues/8585)
- Qwen3.x 目前在 PD 分离场景下存在精度问题。 [#8421](https://github.com/vllm-project/vllm-ascend/issues/8421)
- 当前 x86 架构上存在一个已知问题，该问题已在 CANN 9.0.0 中解决；如果要在 x86 上部署 vllm-ascend，请手动升级 CANN 版本。 [#7993](https://github.com/vllm-project/vllm-ascend/issues/7993)
- P/D 代理在重算重试时可能会泄漏资源，并在此后掩盖 metaserver 错误。 [#8852](https://github.com/vllm-project/vllm-ascend/issues/8852)

#### v0.19.1rc1 · 2026.04.30（中文）

##### 亮点

- DFlash Attention后端 ：新增支持FULLDECODEONLY的DFlash注意力后端，以提升推理性能（ [#8118](https://github.com/vllm-project/vllm-ascend/issues/8118) 、 [#8516](https://github.com/vllm-project/vllm-ascend/issues/8516) 、 [#8627](https://github.com/vllm-project/vllm-ascend/issues/8627) ）
- 零气泡异步调度 ：对异步调度和推测解码实现了零气泡优化，显著降低了调度开销（ [#7640](https://github.com/vllm-project/vllm-ascend/issues/7640) ）
- A2/A3注意力算子升级 ：将npufusionattention替换为npuflashattentionunpad算子，以在A2和A3硬件上获得更优性能（ [#8671](https://github.com/vllm-project/vllm-ascend/issues/8671) ）

##### 功能特性

- Eagle + PCP + 全图模式 ：支持Eagle结合PCP和全图模式（ [#7924](https://github.com/vllm-project/vllm-ascend/issues/7924) ）
- PCP多模态推理 ：支持启用预填充上下文并行特性时的多模态推理（ [#8038](https://github.com/vllm-project/vllm-ascend/issues/8038) ）
- PP的动态分块 ：支持分块流水线并行的动态分块（ [#7896](https://github.com/vllm-project/vllm-ascend/issues/7896) ）
- 基于汉明距离的稀疏注意力 ：新增基于汉明距离的稀疏注意力推理框架和算子（ [#8564](https://github.com/vllm-project/vllm-ascend/issues/8564) 、 [#8346](https://github.com/vllm-project/vllm-ascend/issues/8346) ）
- 优化的因果Conv1d算子 ：新增优化的因果conv1d算子（ [#8215](https://github.com/vllm-project/vllm-ascend/issues/8215) ）
- 循环AscendC算子 ：为特定模型架构新增循环AscendC算子（ [#8055](https://github.com/vllm-project/vllm-ascend/issues/8055) ）
- Minitron-8B-Base支持 ：验证并支持nvidia/Minitron-8B-Base模型（ [#8157](https://github.com/vllm-project/vllm-ascend/issues/8157) ）
- MRv2的初始MoE支持 ：为Model Runner V2添加初始MoE模型支持（ [#7922](https://github.com/vllm-project/vllm-ascend/issues/7922) ）
- Xlite后端扩展 ：
- EPLB增强 ：
- Swift均衡器策略支持混合放置（ [#8035](https://github.com/vllm-project/vllm-ascend/issues/8035) ）
- EPLB对多模态模型的适配（ [#7743](https://github.com/vllm-project/vllm-ascend/issues/7743) ）
- modelrunnerv2的Eagle改进 ：
- 修复了图模式下Eagle的接受率问题（ [#8365](https://github.com/vllm-project/vllm-ascend/issues/8365) ）
- 修复了Eagle的精度问题（ [#8230](https://github.com/vllm-project/vllm-ascend/issues/8230) 、 [#8033](https://github.com/vllm-project/vllm-ascend/issues/8033) ）
- 适配Eagle以支持modelrunnerv2（ [#7885](https://github.com/vllm-project/vllm-ascend/issues/7885) ）
- MTP合并图 ：支持MTP（多Token预测）的合并图( [#6860](https://github.com/vllm-project/vllm-ascend/issues/6860) )
- 统一MoE专家放置 ：支持共享专家和路由专家的统一放置( [#7188](https://github.com/vllm-project/vllm-ascend/issues/7188) )
- Dispatch V2层级通信 ：支持dispatchv2/combinev2层级通信以提升MoE性能( [#7583](https://github.com/vllm-project/vllm-ascend/issues/7583) )
- Dispatch FFN Combine的Xmask ：为dispatchffncombine算子添加xmask功能（w8a8分支）( [#8560](https://github.com/vllm-project/vllm-ascend/issues/8560) )
- 融合W4A8内核 ：将W4A8 dispatch + FFN + combine融合为单个融合内核( [#7779](https://github.com/vllm-project/vllm-ascend/issues/7779) )
- KV缓存内存核算 ：在KV缓存规划中考虑图捕获内存( [#8289](https://github.com/vllm-project/vllm-ascend/issues/8289) )
- GDN优化 ：优化GDN非推测预填充回退元数据( [#7756](https://github.com/vllm-project/vllm-ascend/issues/7756) )
- Mamba前缀缓存 ：逐层连接器支持Mamba预填充前缀缓存( [#7814](https://github.com/vllm-project/vllm-ascend/issues/7814) )
- Yuanrong KV池后端 ：为KV池添加Yuanrong后端支持( [#6869](https://github.com/vllm-project/vllm-ascend/issues/6869) )

##### 硬件和算子支持

- 310P增强 ：
- 支持W8A8动态线性方法( [#7725](https://github.com/vllm-project/vllm-ascend/issues/7725) )
- 添加npucausalconv1d310 AscendC自定义算子( [#7798](https://github.com/vllm-project/vllm-ascend/issues/7798) )
- 添加recurrentgateddeltarule310 AscendC自定义算子( [#7926](https://github.com/vllm-project/vllm-ascend/issues/7926) )

##### 性能

- A2/A3注意力 ：用npuflashattentionunpad算子替换npufusionattention以提升性能( [#8671](https://github.com/vllm-project/vllm-ascend/issues/8671) )
- MLA PCP预填充优化 ：通过避免投影不必要的尾部KV Token来优化MLA PCP预填充注意力( [#8787](https://github.com/vllm-project/vllm-ascend/issues/8787) )
- 异步调度优化 ：
- 异步调度下发气泡优化( [#8766](https://github.com/vllm-project/vllm-ascend/issues/8766) )
- 零气泡异步调度与推测解码( [#7640](https://github.com/vllm-project/vllm-ascend/issues/7640) )
- KV缓存优化 ：
- 通过aclrtMemcpyBatchAsync实现批量KV缓存卸载( [#7819](https://github.com/vllm-project/vllm-ascend/issues/7819) )
- 通过在全收集前选择块来优化KV缓存收集( [#8050](https://github.com/vllm-project/vllm-ascend/issues/8050) )
- 算子优化 ：
- 优化splitqkvtprmsnormrope算子( [#8059](https://github.com/vllm-project/vllm-ascend/issues/8059) )
- 减少PCP/DCP（SFA）的预填充KV全收集通信( [#8043](https://github.com/vllm-project/vllm-ascend/issues/8043) )
- 添加惩罚相关的Triton内核以提升惩罚性能( [#7569](https://github.com/vllm-project/vllm-ascend/issues/7569) )
- Triton内核优化（modelrunnerv2） ：
- 优化temperaturekernel和topklogsoftmaxkernel( [#8083](https://github.com/vllm-project/vllm-ascend/issues/8083) )
- 优化minpkernel性能( [#8243](https://github.com/vllm-project/vllm-ascend/issues/8243) , [#7767](https://github.com/vllm-project/vllm-ascend/issues/7767) )
- 添加bad-words-kernel triton内核( [#8030](https://github.com/vllm-project/vllm-ascend/issues/8030) )
- 优化bincountkernel性能( [#7757](https://github.com/vllm-project/vllm-ascend/issues/7757) )
- 优化rankskernel性能( [#7767](https://github.com/vllm-project/vllm-ascend/issues/7767) )
- 优化由函数参数触发的triton重编译( [#7480](https://github.com/vllm-project/vllm-ascend/issues/7480) , [#7481](https://github.com/vllm-project/vllm-ascend/issues/7481) , [#7483](https://github.com/vllm-project/vllm-ascend/issues/7483) )
- HCCL进程组复用 ：在Ascend上复用等效的HCCL进程组( [#7654](https://github.com/vllm-project/vllm-ascend/issues/7654) )
- CPU绑定延迟 ：将CPU绑定延迟至工作线程预热完成( [#7829](https://github.com/vllm-project/vllm-ascend/issues/7829) )
- Conv3d转Linear转换 ：当卷积核大小等于步长时，将conv3d转换为linear ( [#8318](https://github.com/vllm-project/vllm-ascend/issues/8318) )

##### 依赖项

- vLLM ：升级至vLLM v0.19.1 ( [#8448](https://github.com/vllm-project/vllm-ascend/issues/8448) )
- Transformers ：从4.57.4升级至transformers 5.5.3，这是一个主版本升级，包含重大改进和API变更 ( [#8448](https://github.com/vllm-project/vllm-ascend/issues/8448) )
- lm-eval ：升级至lm-eval 0.4.11以兼容transformers 5.5.3 ( [#8448](https://github.com/vllm-project/vllm-ascend/issues/8448) )
- 新增依赖 ：在requirements中添加了memcache和memfabric ( [#8747](https://github.com/vllm-project/vllm-ascend/issues/8747) )

##### 文档

- PD分离指南 ：
- 使用UCM和Mooncake的PD分离 ( [#8338](https://github.com/vllm-project/vllm-ascend/issues/8338) )
- 动态分块流水线并行指南 ( [#8728](https://github.com/vllm-project/vllm-ascend/issues/8728) )
- 模型文档 ：
- Hunyuan-A13B-Instruct验证与文档 ( [#7381](https://github.com/vllm-project/vllm-ascend/issues/7381) )
- LLaVA-OneVision-Qwen2-0.5B-OV教程 ( [#7912](https://github.com/vllm-project/vllm-ascend/issues/7912) )
- 文档改进 ：
- 启用MathJax渲染Markdown公式 ( [#8793](https://github.com/vllm-project/vllm-ascend/issues/8793) )
- 更新版本策略 ( [#8656](https://github.com/vllm-project/vllm-ascend/issues/8656) )
- 在常见问题中添加抢占描述 ( [#8131](https://github.com/vllm-project/vllm-ascend/issues/8131) )
- 更新支持的vLLM版本 ( [#7923](https://github.com/vllm-project/vllm-ascend/issues/7923) )
- 参数化版本策略兼容性矩阵 ( [#8002](https://github.com/vllm-project/vllm-ascend/issues/8002) )
- 避免隐藏NPU导致的A2 CPU绑定重叠及文档更新 ( [#8792](https://github.com/vllm-project/vllm-ascend/issues/8792) )

##### 其他

- GQA C8全图模式 ：修复了GQA C8全图模式中的一个Bug ( [#8779](https://github.com/vllm-project/vllm-ascend/issues/8779) )
- DSV3.1 W4A8 TTFT ：回退 balanceflag 的变更以修复DSV3.1 W4A8 TTFT性能下降 ( [#8675](https://github.com/vllm-project/vllm-ascend/issues/8675) )
- 图捕获OOM ：修复modelrunnerv2中的图捕获内存溢出 ( [#8111](https://github.com/vllm-project/vllm-ascend/issues/8111) )
- DeepSeek 3.2 C8精度 ：通过回退量化层修复DeepSeek 3.2 C8精度 ( [#7628](https://github.com/vllm-project/vllm-ascend/issues/7628) )
- DeepSeek 3.2 DCP MTP ：修复ds3.2 dcp mtp问题 ( [#7617](https://github.com/vllm-project/vllm-ascend/issues/7617) )
- MTP1并发崩溃 ：修复MTP1在多个并发场景下的崩溃问题 ( [#7459](https://github.com/vllm-project/vllm-ascend/issues/7459) )
- 推测解码+异步 ：修复推测解码和异步Bug ( [#8461](https://github.com/vllm-project/vllm-ascend/issues/8461) )
- 推测解码+Logprobs ：修复禁用异步调度时推测解码+logprobs崩溃的问题 ( [#7861](https://github.com/vllm-project/vllm-ascend/issues/7861) )
- 重复惩罚 ：修复异步调度中repetitionpenalty不生效的问题 ( [#7789](https://github.com/vllm-project/vllm-ascend/issues/7789) )
- P/D KV缓存 ：修复P/D场景下TP不相等时MTP层的KV缓存问题 ( [#8540](https://github.com/vllm-project/vllm-ascend/issues/8540) )
- P/D短序列 ：修复P/D模式下短序列无响应的问题 ( [#8104](https://github.com/vllm-project/vllm-ascend/issues/8104) )
- P/D重试机制 ：添加重试机制以防止P/D中的丢包 ( [#8166](https://github.com/vllm-project/vllm-ascend/issues/8166) )
- 逐层连接器OOM ：修复大缓冲区传输过程中逐层连接器的OOM问题（ [#7834](https://github.com/vllm-project/vllm-ascend/issues/7834) ）
- KV池Put逻辑 ：修复KV池未放置KV缓存的问题，并修复KV传输的Put逻辑（ [#7875](https://github.com/vllm-project/vllm-ascend/issues/7875) ， [#7717](https://github.com/vllm-project/vllm-ascend/issues/7717) ）
- KV池PCP/DCP ：修复KV池的PCP和DCP错误（ [#8099](https://github.com/vllm-project/vllm-ascend/issues/8099) ）
- Mooncake后端 ：MooncakeBackend处理除Ascend之外的协议（ [#8514](https://github.com/vllm-project/vllm-ascend/issues/8514) ）
- FlashComm服务器初始化 ：修复当maxnumseqs不是tp的倍数时使用FLASHCOMM的服务器初始化错误（ [#7801](https://github.com/vllm-project/vllm-ascend/issues/7801) ）
- Triton重装 ：在vllm-ascend安装后重新安装triton-ascend（ [#7790](https://github.com/vllm-project/vllm-ascend/issues/7790) ）
- DBO兼容性 ：为Ascend NPU上的--enable-dbo添加兼容性保护（ [#8507](https://github.com/vllm-project/vllm-ascend/issues/8507) ）
- NPU上的GPU参数 ：在Ascend NPU上保护GPU特定的并行配置参数（ [#8703](https://github.com/vllm-project/vllm-ascend/issues/8703) ）
- A2 CPU绑定 ：避免隐藏NPU导致的A2 CPU绑定重叠（ [#8792](https://github.com/vllm-project/vllm-ascend/issues/8792) ）
- FIA填充错误 ：修复EAGLE在最大并发下的FIA填充错误（ [#7740](https://github.com/vllm-project/vllm-ascend/issues/7740) ）
- MoE加载精度 ：修复allgather中moeload的精度问题（ [#7887](https://github.com/vllm-project/vllm-ascend/issues/7887) ）
- Qwen的FlashComm1 + DCP ：支持Qwen模型的FlashComm1和DCP（ [#7673](https://github.com/vllm-project/vllm-ascend/issues/7673) ）
- 块验证 ：禁用块验证以避免NPU上的错误验证（ [#7603](https://github.com/vllm-project/vllm-ascend/issues/7603) ）
- 模型运行器V2全图 ：修复全图模式下的modelrunnerv2（ [#7945](https://github.com/vllm-project/vllm-ascend/issues/7945) ）
- MRv2推测解码 ：修复mrv2在推测解码时的运行时错误（ [#8209](https://github.com/vllm-project/vllm-ascend/issues/8209) ）
- GLM工具调用流式处理 ：修复GLM工具调用流式处理问题（ [#8832](https://github.com/vllm-project/vllm-ascend/issues/8832) ）
- 强制工具选择 ：修复强制工具选择中无内容处理的问题（ [#8833](https://github.com/vllm-project/vllm-ascend/issues/8833) ）
- MiniMax推理用量 ：修复MiniMax推理用量统计问题（ [#8831](https://github.com/vllm-project/vllm-ascend/issues/8831) ）
- lmhead TP logits截断后的MTP循环批次大小（ [#8718](https://github.com/vllm-project/vllm-ascend/issues/8718) ）
- 修复DSV32混合部署中layersharding导致的错误（ [#8717](https://github.com/vllm-project/vllm-ascend/issues/8717) ）
- EPLB topkids使用逻辑专家计数（ [#8501](https://github.com/vllm-project/vllm-ascend/issues/8501) ）
- EPLB验证逻辑优化及MTP支持冗余专家（ [#8710](https://github.com/vllm-project/vllm-ascend/issues/8710) ）
- SP在MoE序列并行中保留图字符串化（ [#8780](https://github.com/vllm-project/vllm-ascend/issues/8780) ）
- SpecDecode修复草稿quarot模型加载超时（ [#8736](https://github.com/vllm-project/vllm-ascend/issues/8736) ）
- 修复dummyrun预热与--language-model-only不匹配的问题（ [#8556](https://github.com/vllm-project/vllm-ascend/issues/8556) ）
- 修复AscendYaRNRotaryEmbedding中的AttributeError（ [#8734](https://github.com/vllm-project/vllm-ascend/issues/8734) ）
- Eagle3添加全图案例并检查模拟函数（ [#8668](https://github.com/vllm-project/vllm-ascend/issues/8668) ）
- 修复npufusedinferattentionscorev2中的attenmask（ [#8387](https://github.com/vllm-project/vllm-ascend/issues/8387) ）
- 修复eagle与dflash之间关于pcp的冲突（ [#8598](https://github.com/vllm-project/vllm-ascend/issues/8598) ）
- 修复DeepSeek 3.2 PCP+MTP的插槽映射错误（ [#8547](https://github.com/vllm-project/vllm-ascend/issues/8547) ）
- dispatchffncombine内核回滚（ [#8539](https://github.com/vllm-project/vllm-ascend/issues/8539) ）
- 要求层分片使用KV生产者（ [#8562](https://github.com/vllm-project/vllm-ascend/issues/8562) ）
- 310P使用CPU生成器缓存进行采样（ [#8495](https://github.com/vllm-project/vllm-ascend/issues/8495) ）
- 修复pcp+eagle3的computeslotmapping triton（ [#8435](https://github.com/vllm-project/vllm-ascend/issues/8435) ）
- 在fusemoe中处理基于枚举的MoE激活（ [#8465](https://github.com/vllm-project/vllm-ascend/issues/8465) ）
- 根据PD模式门控重计算/平衡/fusedmc2（ [#8373](https://github.com/vllm-project/vllm-ascend/issues/8373) ）
- w8a8 dispatch ffn combine偏置参数适配（ [#8342](https://github.com/vllm-project/vllm-ascend/issues/8342) ）
- 要求逐层AscendStorConnector使用分段cudagraph ( [#8283](https://github.com/vllm-project/vllm-ascend/issues/8283) )
- 修复patch balance调度器中远程KV等待提升的问题 ( [#8279](https://github.com/vllm-project/vllm-ascend/issues/8279) )
- 对CPU绑定子进程解析强制使用C语言环境 ( [#8251](https://github.com/vllm-project/vllm-ascend/issues/8251) )
- 在mlapo分支SFA中添加waitforkvlayerfromconnector ( [#8195](https://github.com/vllm-project/vllm-ascend/issues/8195) )
- 修复SP填充时维度不匹配的问题 ( [#7858](https://github.com/vllm-project/vllm-ascend/issues/7858) )
- 310P 修复Triton内核blocktable崩溃问题 ( [#8144](https://github.com/vllm-project/vllm-ascend/issues/8144) )
- 修复短提示的注意力状态问题 ( [#8029](https://github.com/vllm-project/vllm-ascend/issues/8029) )
- 310P 修复图模式下后采样不工作的问题 ( [#8017](https://github.com/vllm-project/vllm-ascend/issues/8017) )
- 310P 使GDN状态语义与vLLM对齐 ( [#7902](https://github.com/vllm-project/vllm-ascend/issues/7902) )
- 310P 处理ShardedStateLoader310中的空量化配置 ( [#7546](https://github.com/vllm-project/vllm-ascend/issues/7546) )
- 在eager模式下启用sp和eagle3时取消填充块表 ( [#7986](https://github.com/vllm-project/vllm-ascend/issues/7986) )
- 修复量化配置属性错误 ( [#7736](https://github.com/vllm-project/vllm-ascend/issues/7736) )
- 移除eplb不必要的weightscale包装行为 ( [#7733](https://github.com/vllm-project/vllm-ascend/issues/7733) )
- 适配model runnerv2的main2main并在休眠模式添加垃圾回收 ( [#7709](https://github.com/vllm-project/vllm-ascend/issues/7709) )
- 修复嵌入模型的前缀缓存支持 ( [#7452](https://github.com/vllm-project/vllm-ascend/issues/7452) )
- 在图+强化学习场景中复用权重地址 ( [#7473](https://github.com/vllm-project/vllm-ascend/issues/7473) )

##### 已知问题

- triton-ascend可能因g++内部编译器错误（段错误）而编译失败。解决方法：更新至 triton-ascend==3.2.0.dev20260322 并清除Triton缓存（ rm -rf ~/.triton/cache/ ）。 [#7782](https://github.com/vllm-project/vllm-ascend/issues/7782)
- TorchNPU ：由于某些已知问题，请升级到 2.9.0.post1+git4c901a4。此版本无法默认安装，请手动升级。我们可以从此链接获取安装包： https://vllm-ascend.obs.cn-north-4.myhuaweicloud.com/vllm-ascend/torchnpu-2.9.0.post1%2Bgit4c901a4-${PYTHONTAG}-${PYTHONTAG}-manylinux228${ARCH}.whl 。 注意： 如果 CANN 已升级到 9.0.0 版本，请同步将 TorchNPU 版本升级到 2.9.0.post2。

#### v0.18.0rc1 · 2026.04.01（中文）

##### 亮点

- DeepSeek模型现通过新的MLA算子可在Ascend 950产品上支持。 [#7232](https://github.com/vllm-project/vllm-ascend/issues/7232)

##### 功能特性

- Flash Comm V1 现支持带有MLA的VL模型，消除了之前多模态服务的限制。 [#7390](https://github.com/vllm-project/vllm-ascend/issues/7390)
- 支持在推测解码中为目标模型和草稿模型分别设置注意力后端，允许对每个模型进行更精细的后端调优。 [#7342](https://github.com/vllm-project/vllm-ascend/issues/7342)
- VL MoE模型现支持SP，并且移除了 spthreshold ，转而使用vLLM中的 spmintokennum 。 [#7044](https://github.com/vllm-project/vllm-ascend/issues/7044)
- Qwen VL模型现支持 w8a8mxfp8 量化。 [#7417](https://github.com/vllm-project/vllm-ascend/issues/7417)

##### 性能

- 优化了Triton算子的重新编译，减少了因函数参数优化触发的冗余重建和不必要的重新编译。 [#7647](https://github.com/vllm-project/vllm-ascend/issues/7647) [#7645](https://github.com/vllm-project/vllm-ascend/issues/7645)
- 简化了FIA预填充上下文合并路径，以提高运行时效率。 [#7293](https://github.com/vllm-project/vllm-ascend/issues/7293)

##### 其他

- 修复了PD分离中因DP节点间形状未对齐导致解码节点卡住的问题。 [#7534](https://github.com/vllm-project/vllm-ascend/issues/7534)
- 修复了v0.18.0升级后，Ascend上混合注意力加mamba模型可能以错误块大小启动的回归问题。 [#7528](https://github.com/vllm-project/vllm-ascend/issues/7528)
- 修复了单卡部署场景下多实例服务的OOM计算问题。 [#7427](https://github.com/vllm-project/vllm-ascend/issues/7427)
- 通过从反向映射切换到正向映射，修复了 AscendModelSlimConfig 中的量化配置键映射问题。 [#7716](https://github.com/vllm-project/vllm-ascend/issues/7716)

##### 已知问题

- triton-ascend可能因g++内部编译器错误（段错误）而编译失败。解决方法：更新至 triton-ascend==3.2.0.dev20260322 并清除Triton缓存（ rm -rf ~/.triton/cache/ ）。 [#7782](https://github.com/vllm-project/vllm-ascend/issues/7782)
- 在Ascend上使用tp-size >= 16时，FIA不支持所有MHA头维度。受影响的模型会因不支持的头维度而报错失败。此问题将在未来版本中FIA支持更多头维度时解决。 [#7729](https://github.com/vllm-project/vllm-ascend/issues/7729)
- 虽然Minimax-2.5现在支持PD分离，但内部测试发现启用此功能后GPQA基准测试性能下降13%。我们目前不建议为此模型启用PD分离，并正在努力进行优化修复。

#### v0.17.0rc1 · 2026.03.15（中文）

##### 亮点

- 现支持Ascend950芯片。 [#7151](https://github.com/vllm-project/vllm-ascend/issues/7151)
- Model Runner V2现支持ACLGraph（图模式）。 [#7110](https://github.com/vllm-project/vllm-ascend/issues/7110)
- 支持统一并行化推测解码，可同时启用并行草稿推理方案。 [#6766](https://github.com/vllm-project/vllm-ascend/issues/6766)

##### 功能特性

- 自动从模型文件中检测量化格式，并且也支持远程模型ID（例如 org/model-name ）。现在不需要 --quantization ascend 参数。 [#7111](https://github.com/vllm-project/vllm-ascend/issues/7111)
- 用于EPLB的FlashLB算法：支持每步热量收集和多阶段负载均衡，以提高专家并行效率。 [#6477](https://github.com/vllm-project/vllm-ascend/issues/6477)
- 带有张量并行和 --fully-sharded-loras 的LoRA现已修复并正常工作。 [#6650](https://github.com/vllm-project/vllm-ascend/issues/6650)
- 新增LMCacheAscendConnector作为Ascend的KV缓存池化解决方案。 [#6882](https://github.com/vllm-project/vllm-ascend/issues/6882)
- [实验性] Mooncake Layerwise Connector现支持具有多个KV缓存组的混合注意力管理器。 [#7022](https://github.com/vllm-project/vllm-ascend/issues/7022)
- [实验性] 混合模型中现支持前缀缓存。 [#7103](https://github.com/vllm-project/vllm-ascend/issues/7103)

##### 性能

- 流水线并行现在支持异步调度，提升了PP部署的吞吐量。 [#7136](https://github.com/vllm-project/vllm-ascend/issues/7136)
- 通过减少日志开销，改进了使用Mooncake连接器时的TTFT。 [#6125](https://github.com/vllm-project/vllm-ascend/issues/6125)
- 针对短序列（token长度 < blocksize）优化了KV池查找。 [#7146](https://github.com/vllm-project/vllm-ascend/issues/7146)
- 修复了Model Runner V2中的惩罚操作，实现了约10%的性能提升。 [#7013](https://github.com/vllm-project/vllm-ascend/issues/7013)

##### 文档

- 新增了EPD（编码-预填充-解码）文档和负载均衡代理示例。 [#6221](https://github.com/vllm-project/vllm-ascend/issues/6221)
- 新增了Ascend PyTorch Profiler使用指南。 [#7117](https://github.com/vllm-project/vllm-ascend/issues/7117)
- 修复了DSV3.1 PD配置文档。 [#7187](https://github.com/vllm-project/vllm-ascend/issues/7187)

##### 其他

- 修复了推测解码在全图模式下drafter崩溃的问题。 [#7158](https://github.com/vllm-project/vllm-ascend/issues/7158) [#7148](https://github.com/vllm-project/vllm-ascend/issues/7148)
- 修复了310P上ngram图回放的精度错误。 [#7134](https://github.com/vllm-project/vllm-ascend/issues/7134)
- 修复了上游vLLM变更后图模式下的FIA填充逻辑。 [#7144](https://github.com/vllm-project/vllm-ascend/issues/7144)
- 修复了rank0设备上衍生出额外进程的问题。 [#7107](https://github.com/vllm-project/vllm-ascend/issues/7107)
- 图捕获失败现在会正确抛出异常，便于调试。 [#5644](https://github.com/vllm-project/vllm-ascend/issues/5644)

##### 已知问题

- 在混合模型中，前缀缓存命中所需的最小token数目前较大。具体数值与tp大小相关，例如，当tp为2时，blocksize调整为2048，这意味着任何短于2048的前缀都不会被缓存。

#### v0.16.0rc1 · 2026.03.09（中文）

##### 功能特性

- [实验性] 支持ADXL/HIXL互联的FabricMem模式。 [#6806](https://github.com/vllm-project/vllm-ascend/issues/6806)
- NPUWorker Profiler现在支持profileprefix，以获得更好的性能分析体验。 [#6968](https://github.com/vllm-project/vllm-ascend/issues/6968)
- EPLB性能分析现在显示专家热度比较和eplb调整所需时间。 [#6877](https://github.com/vllm-project/vllm-ascend/issues/6877) [#7001](https://github.com/vllm-project/vllm-ascend/issues/7001)
- Mooncake Layerwise Connector现在支持kvpool。 [#7032](https://github.com/vllm-project/vllm-ascend/issues/7032)
- Eagle3现在支持不带嵌入的QuaRot量化。 [#7038](https://github.com/vllm-project/vllm-ascend/issues/7038)

##### 硬件与算子支持

- 310P 现已支持 w8a8sc 量化方法。 [#7075](https://github.com/vllm-project/vllm-ascend/issues/7075)
- 新增昇腾 Ops recurrentgateddeltarule 算子。 [#6725](https://github.com/vllm-project/vllm-ascend/issues/6725)
- 为 MoE 模型新增 GMM 自定义算子。 [#7010](https://github.com/vllm-project/vllm-ascend/issues/7010)

##### 性能

- 优化了splitqkvrmsnormrope算子。 [#6827](https://github.com/vllm-project/vllm-ascend/issues/6827)
- 实现了全局CPU分区并改进了Ascend NPU的IRQ绑定，确保CPU分区不重叠并实现更好的资源管理。 [#6945](https://github.com/vllm-project/vllm-ascend/issues/6945)
- 通过重排状态更新操作优化了MTP执行。 [#6844](https://github.com/vllm-project/vllm-ascend/issues/6844)
- 通过使用全张量拷贝避免了mropepositions拷贝中的CPU同步。 [#7014](https://github.com/vllm-project/vllm-ascend/issues/7014)
- 移除了MoE模型中expertmap的H2D同步。 [#7000](https://github.com/vllm-project/vllm-ascend/issues/7000)

##### 依赖项

- CANN已升级至8.5.1，如果您未使用官方镜像，请记得手动升级。 [#6897](https://github.com/vllm-project/vllm-ascend/issues/6897)

##### 弃用与重大变更

- enableflashcommv1 配置选项已重命名为 enablesp 。 [#6883](https://github.com/vllm-project/vllm-ascend/issues/6883)
- 从模型文件自动检测量化格式的功能已回退，在 v0.16.0rc1 中，我们仍需添加 --quantization ascend 来服务由 modelslim 量化的模型。在远程模型 ID 的 bug 修复后，该功能将在下一版本中重新添加。 [#6873](https://github.com/vllm-project/vllm-ascend/issues/6873)

##### 文档

- 新增了 CPU 绑定的用户/开发者指南。 [#7045](https://github.com/vllm-project/vllm-ascend/issues/7045)
- 新增了指标使用文档和示例。 [#6962](https://github.com/vllm-project/vllm-ascend/issues/6962)
- 新增了用于 LLM 发现的 llms.txt。 [#6886](https://github.com/vllm-project/vllm-ascend/issues/6886)
- 新增了 310p 特殊参数 max-model-len 的说明。 [#7065](https://github.com/vllm-project/vllm-ascend/issues/7065)

##### 其他

- 修复 openEuler Dockerfile 错误。 [#6871](https://github.com/vllm-project/vllm-ascend/issues/6871)
- 大量 Bug 修复，包括：
- 修复启用 Context Parallel 时的 Eagle 推测解码。 [#6981](https://github.com/vllm-project/vllm-ascend/issues/6981) [#7079](https://github.com/vllm-project/vllm-ascend/issues/7079)
- 修复由上游 vLLM 变更引入的 LoRA 精度问题。 [#6958](https://github.com/vllm-project/vllm-ascend/issues/6958)
- 修复负载均衡代理服务器中的流式 content-type 问题。 [#6985](https://github.com/vllm-project/vllm-ascend/issues/6985)
- 修复元数据执行错误：整数模零。 [#6521](https://github.com/vllm-project/vllm-ascend/issues/6521)
- 修复 triton ropesiso 实现 Bug。 [#7082](https://github.com/vllm-project/vllm-ascend/issues/7082)
- 修复 updateaclgraphsizes 中 MTP 模型的错误层数。 [#7064](https://github.com/vllm-project/vllm-ascend/issues/7064)
- 修复 b020 之后 CANN 版本的编译错误。 [#7059](https://github.com/vllm-project/vllm-ascend/issues/7059)
- 修复 mergemultimodalembeddings 中的参数顺序 Bug。 [#7068](https://github.com/vllm-project/vllm-ascend/issues/7068)
- 修复 EPLB 中的 fused mc2 Bug。 [#6794](https://github.com/vllm-project/vllm-ascend/issues/6794)
- 修复用于计算 slot mapping 的内核块大小。 [#7019](https://github.com/vllm-project/vllm-ascend/issues/7019)
- 修复 P/D 分离中的逐层堆叠 MTP 错误。 [#7036](https://github.com/vllm-project/vllm-ascend/issues/7036)
- 修复 npurotaryembedding 的 RoPE 维度。 [#6880](https://github.com/vllm-project/vllm-ascend/issues/6880)
- 修复 Qwen-Omni 量化 Bug。 [#7042](https://github.com/vllm-project/vllm-ascend/issues/7042) [#7007](https://github.com/vllm-project/vllm-ascend/issues/7007)
- 修复图模式下 GDN 层的精度。 [#6822](https://github.com/vllm-project/vllm-ascend/issues/6822)
- 修复 PD 分离中 PCP/DCP 的精度 Bug。 [#6876](https://github.com/vllm-project/vllm-ascend/issues/6876)
- 修复 PD 分离中 MTP 的全图支持（所有 D-Node）。 [#6948](https://github.com/vllm-project/vllm-ascend/issues/6948)
- 修复同时启用 DP 和 DCP 时的 GQA 模型错误。 [#7012](https://github.com/vllm-project/vllm-ascend/issues/7012)
- 修复 MTP prefill 被错误分类为 decode 的边界情况。 [#6835](https://github.com/vllm-project/vllm-ascend/issues/6835)
- 修复 QuaRot 量化模型的 Eagle3 接受率。 [#6914](https://github.com/vllm-project/vllm-ascend/issues/6914)
- 修复启用 FlashComm V1 时 MTP 模型的 RoPE 形状不匹配。 [#6939](https://github.com/vllm-project/vllm-ascend/issues/6939)
- 修复启用静态内核时的 MoE 前向错误。 [#6964](https://github.com/vllm-project/vllm-ascend/issues/6964)
- 修复多模态模型的 GDN 层检测。 [#6941](https://github.com/vllm-project/vllm-ascend/issues/6941)
- 修复 300I 非量化模型权重 nd2nz 错误。 [#6851](https://github.com/vllm-project/vllm-ascend/issues/6851)
- 修复 CPU 绑定逻辑。 [#6889](https://github.com/vllm-project/vllm-ascend/issues/6889)
- 修复 Eagle 全图形状捕获。 [#6846](https://github.com/vllm-project/vllm-ascend/issues/6846)

##### 已知问题

- MTP 搭配大型 EP 配置可能导致图捕获缓冲区溢出。这是需要在 vLLM 中修复的 bug，目前有一个规避方法：显式设置 --compilation-config '{"maxcudagraphcapturesize": N}' ，其中 N = maxconcurrency (1 + numspeculativetokens) 。

#### v0.15.0rc1 · 2026.02.27（中文）

##### 亮点

- NPU Graph EX (npugraphex) 默认启用 ：npugraphex 功能现已默认启用，通过集成的 inductor pass 和 MatmulAllReduceAddRMSNorm 融合提供更好的图优化。 [#6354](https://github.com/vllm-project/vllm-ascend/issues/6354) [#6664](https://github.com/vllm-project/vllm-ascend/issues/6664) [#6006](https://github.com/vllm-project/vllm-ascend/issues/6006)
- 310P MoE 和 W8A8 支持 [实验性]：310P 现已支持 MoE 模型、W8A8 量化和 weightNZ 特性，显著扩展了硬件能力。 [#6530](https://github.com/vllm-project/vllm-ascend/issues/6530) [#6641](https://github.com/vllm-project/vllm-ascend/issues/6641) [#6454](https://github.com/vllm-project/vllm-ascend/issues/6454) [#6705](https://github.com/vllm-project/vllm-ascend/issues/6705)

##### 功能特性

- 自动检测量化格式 ：现在可以从模型文件自动检测量化格式。 [#6645](https://github.com/vllm-project/vllm-ascend/issues/6645)
- GPT-OSS 注意力支持 ：添加了 GPT-OSS 注意力实现。 [#5901](https://github.com/vllm-project/vllm-ascend/issues/5901)
- SFA 的 DCP 支持 ：为 SFA 架构添加了解码上下文并行 (DCP) 支持。 [#6563](https://github.com/vllm-project/vllm-ascend/issues/6563)
- Mooncake 逐层 PCP 支持 ：Mooncake 逐层连接器现在支持 PCP 功能。 [#6627](https://github.com/vllm-project/vllm-ascend/issues/6627)
- Mooncake 连接器远程 PTP 大小 ：Mooncake 连接器现在可以获取远程 PTP 大小。 [#5822](https://github.com/vllm-project/vllm-ascend/issues/5822)
- KV 池稀疏注意力 ：KV 池现在支持稀疏注意力。 [#6339](https://github.com/vllm-project/vllm-ascend/issues/6339)
- 使用 AscendC 的批量不变性 ：使用 AscendC 实现了批量不变性特性。 [#6590](https://github.com/vllm-project/vllm-ascend/issues/6590)
- 路由重放 ：添加了路由重放特性。 [#6696](https://github.com/vllm-project/vllm-ascend/issues/6696)
- 压缩张量 MoE W4A8 动态权重 ：添加了对压缩张量 moe w4a8 动态权重量化的支持。 [#5889](https://github.com/vllm-project/vllm-ascend/issues/5889)
- DispatchGmmCombineDecode 增强 ：DispatchGmmCombineDecode 现在支持 bf16/float16 gmm1/gmm2 权重和 ND 格式权重。 [#6393](https://github.com/vllm-project/vllm-ascend/issues/6393)
- RMSNorm 动态量化融合 ：添加了 rmsnorm 动态量化融合 pass。 [#6274](https://github.com/vllm-project/vllm-ascend/issues/6274)
- Worker 健康检查接口 ：为 worker 添加了 checkhealth 接口。 [#6681](https://github.com/vllm-project/vllm-ascend/issues/6681)

##### 硬件与算子支持

- 310P 支持扩展 ：对 310P 硬件的多项改进：
- 修复了 310P 上的注意力精度问题。 [#6803](https://github.com/vllm-project/vllm-ascend/issues/6803)
- 为 310P 添加了 weightNZ 特性，支持量化或非量化。 [#6705](https://github.com/vllm-project/vllm-ascend/issues/6705)
- 为 300I DUO 添加了 addrmsnorm 支持。 [#6704](https://github.com/vllm-project/vllm-ascend/issues/6704)
- 310P 现在支持 PrefillCacheHit 状态。 [#6756](https://github.com/vllm-project/vllm-ascend/issues/6756)
- 仅 ARM CPU 绑定 ：启用了仅 ARM CPU 绑定，并采用 NUMA 平衡的 A3 策略。 [#6686](https://github.com/vllm-project/vllm-ascend/issues/6686)
- Triton Rope 增强 ：Triton rope 现在支持从 cossincache 进行 indexselecting。 [#5450](https://github.com/vllm-project/vllm-ascend/issues/5450)
- AscendC 融合算子 ：添加了 AscendC 融合算子 transposekvcachebyblock 以加速 GQA 传输。 [#6366](https://github.com/vllm-project/vllm-ascend/issues/6366)
- Rotarydim 参数 ：在 rotaryembedding 中使用部分 rope 时，添加了对 rotarydim 参数的支持。 [#6581](https://github.com/vllm-project/vllm-ascend/issues/6581)

##### 性能

- 多模态 seqlens CPU 缓存 ：使用 seqlens CPU 缓存以避免频繁的 D2H 拷贝，提升多模态性能。 [#6448](https://github.com/vllm-project/vllm-ascend/issues/6448)
- DispatchFFNCombine 优化 ：优化了 DispatchFFNCombine 内核性能，并解决了因未对齐的 UB 访问导致的向量错误。 [#6468](https://github.com/vllm-project/vllm-ascend/issues/6468) [#6707](https://github.com/vllm-project/vllm-ascend/issues/6707)
- MLA/SFA 权重预取 ：重构了 MLA/SFA 权重预取，使其与 MoE 权重预取保持一致。 [#6629](https://github.com/vllm-project/vllm-ascend/issues/6629)
- MLP 权重预取 ：重构了 MLP 权重预取，使其与 MoE 模型的预取保持一致。 [#6442](https://github.com/vllm-project/vllm-ascend/issues/6442)
- 自适应块大小选择 ：在 linearpersistent 内核中增加了自适应块大小选择功能。 [#6537](https://github.com/vllm-project/vllm-ascend/issues/6537)
- EPLB 内存优化 ：减少了 EPLB 中用于热度聚合的内存。 [#6729](https://github.com/vllm-project/vllm-ascend/issues/6729)
- 内存迁移与中断核绑定 ：改进了绑定逻辑，增加了内存迁移和中断核绑定功能。 [#6785](https://github.com/vllm-project/vllm-ascend/issues/6785)
- Triton 稳定性 ：提升了 Ascend 上 Triton 在大网格下的稳定性。 [#6301](https://github.com/vllm-project/vllm-ascend/issues/6301)

##### 依赖项

- Mooncake ：升级至 v0.3.8.post1。 [#6428](https://github.com/vllm-project/vllm-ascend/issues/6428)

##### 弃用与重大变更

- ProfileExecuteDuration ：清理并弃用了 ProfileExecuteDuration 特性。 [#6461](https://github.com/vllm-project/vllm-ascend/issues/6461)
- 自定义 rotaryembedding 算子 ：移除了自定义的 rotaryembedding 算子。 [#6523](https://github.com/vllm-project/vllm-ascend/issues/6523)
- USEOPTIMIZEDMODEL ：清理了未使用的环境变量 USEOPTIMIZEDMODEL 。 [#6618](https://github.com/vllm-project/vllm-ascend/issues/6618)

##### 文档

- 为 vllm-ascend 增加了 AI 辅助模型适配工作流文档。 [#6731](https://github.com/vllm-project/vllm-ascend/issues/6731)
- 增加了 vLLM Ascend 开发指南 (AGENTS.md)。 [#6797](https://github.com/vllm-project/vllm-ascend/issues/6797)
- 增加了 Memcache 使用指南。 [#6476](https://github.com/vllm-project/vllm-ascend/issues/6476)
- 增加了请求转发文档。 [#6780](https://github.com/vllm-project/vllm-ascend/issues/6780)
- 增加了后缀推测解码的基准测试教程。 [#6323](https://github.com/vllm-project/vllm-ascend/issues/6323)
- 重构了教程文档结构。 [#6501](https://github.com/vllm-project/vllm-ascend/issues/6501)
- 增加了 npugraphex 介绍文档。 [#6306](https://github.com/vllm-project/vllm-ascend/issues/6306)

##### 其他

- PD 全图中的 MTP ：修复了在 PD 部署中运行 MTP 时全图对所有 D-Nodes 的支持问题。 [#5472](https://github.com/vllm-project/vllm-ascend/issues/5472)
- EAGLE 重构 ：将 MTP 路由至 EAGLE，但 PCP/DCP+MTP 情况除外。 [#6349](https://github.com/vllm-project/vllm-ascend/issues/6349)
- 推测解码精度 ：修复了 vLLM 0.15.0 中的推测接受率问题。 [#6606](https://github.com/vllm-project/vllm-ascend/issues/6606)
- PCP/DCP 精度 ：修复了 PCP/DCP 在推测解码中的精度问题。 [#6491](https://github.com/vllm-project/vllm-ascend/issues/6491)
- 动态 EPLB ：修复了动态 EPLB 无效的 bug，且 EPLB 不再依赖于指定模型。 [#6653](https://github.com/vllm-project/vllm-ascend/issues/6653) [#6528](https://github.com/vllm-project/vllm-ascend/issues/6528)
- KV Pool Mooncake 后端 ：正确初始化了 mooncake 后端的 headortprank。 [#6498](https://github.com/vllm-project/vllm-ascend/issues/6498)
- Layerwise Connector 重计算调度器 ：Layerwise connector 现在支持重计算调度器。 [#5900](https://github.com/vllm-project/vllm-ascend/issues/5900)
- Memcache 池 ：修复了启用 memcache 池时服务启动失败的问题。 [#6229](https://github.com/vllm-project/vllm-ascend/issues/6229)
- AddRMSNormQuant ：修复了 AddRMSNormQuant 不生效的问题。 [#6620](https://github.com/vllm-project/vllm-ascend/issues/6620)
- Pooling 代码 ：修复了 pooling 代码问题并更新了使用指南。 [#6126](https://github.com/vllm-project/vllm-ascend/issues/6126)
- 上下文并行 ：修复并统一了 PD 请求的判别逻辑。 [#5939](https://github.com/vllm-project/vllm-ascend/issues/5939)
- npugraphex ：修复了重复模式问题，并为 allreduce rmsnorm 融合 pass 增加了额外检查。 [#6513](https://github.com/vllm-project/vllm-ascend/issues/6513) [#6430](https://github.com/vllm-project/vllm-ascend/issues/6430)
- RecomputeScheduler ：修复了 RecomputeScheduler 与 vLLM v0.14.1 不兼容的问题。 [#6286](https://github.com/vllm-project/vllm-ascend/issues/6286)

#### v0.13.0 · 2026.02.06（中文）

##### 亮点

- LongCat-Flash ：[实验性]增加了对 LongCat-Flash 模型的支持。 [#3833](https://github.com/vllm-project/vllm-ascend/issues/3833)
- Whisper 和交叉注意力 ：[实验性]增加了对交叉注意力和 Whisper 模型的支持。 [#5592](https://github.com/vllm-project/vllm-ascend/issues/5592)
- 池化模型 ：[实验性]增加了对池化模型的支持，进行了 PCP 适配，并修复了多个与池化相关的 bug。 [#3122](https://github.com/vllm-project/vllm-ascend/issues/3122) [#4143](https://github.com/vllm-project/vllm-ascend/issues/4143) [#6056](https://github.com/vllm-project/vllm-ascend/issues/6056) [#6057](https://github.com/vllm-project/vllm-ascend/issues/6057) [#6146](https://github.com/vllm-project/vllm-ascend/issues/6146)
- 上下文并行 (PCP/DCP) ：[实验性]增加了对预填充上下文并行 (PCP) 和解码上下文并行 (DCP) 的全面支持，集成了 ACLGraph、MTP、分块预填充、MLAPO 和 Mooncake 连接器。这是一个实验性功能，欢迎反馈。 [#3260](https://github.com/vllm-project/vllm-ascend/issues/3260) [#3731](https://github.com/vllm-project/vllm-ascend/issues/3731) [#3801](https://github.com/vllm-project/vllm-ascend/issues/3801) [#3980](https://github.com/vllm-project/vllm-ascend/issues/3980) [#4066](https://github.com/vllm-project/vllm-ascend/issues/4066) [#4098](https://github.com/vllm-project/vllm-ascend/issues/4098) [#4183](https://github.com/vllm-project/vllm-ascend/issues/4183) [#5672](https://github.com/vllm-project/vllm-ascend/issues/5672)
- 全图模式 (ACLGraph) ：[实验性]增强的全图模式，支持GQA、内存优化、ACLGraph与Torchair统一逻辑，以及稳定性提升。 [#3560](https://github.com/vllm-project/vllm-ascend/issues/3560) [#3970](https://github.com/vllm-project/vllm-ascend/issues/3970) [#3812](https://github.com/vllm-project/vllm-ascend/issues/3812) [#3879](https://github.com/vllm-project/vllm-ascend/issues/3879) [#3888](https://github.com/vllm-project/vllm-ascend/issues/3888) [#3894](https://github.com/vllm-project/vllm-ascend/issues/3894) [#5118](https://github.com/vllm-project/vllm-ascend/issues/5118)
- 多Token预测 (MTP) ：显著改进的MTP支持，包括DeepSeek的分块预填充、量化支持、全图模式、PCP/DCP集成以及异步调度。MTP现在在大多数情况下可用，推荐使用。 [#2711](https://github.com/vllm-project/vllm-ascend/issues/2711) [#2713](https://github.com/vllm-project/vllm-ascend/issues/2713) [#3620](https://github.com/vllm-project/vllm-ascend/issues/3620) [#3845](https://github.com/vllm-project/vllm-ascend/issues/3845) [#3910](https://github.com/vllm-project/vllm-ascend/issues/3910) [#3915](https://github.com/vllm-project/vllm-ascend/issues/3915) [#4102](https://github.com/vllm-project/vllm-ascend/issues/4102) [#4111](https://github.com/vllm-project/vllm-ascend/issues/4111) [#4770](https://github.com/vllm-project/vllm-ascend/issues/4770) [#5477](https://github.com/vllm-project/vllm-ascend/issues/5477)
- Eagle推测解码 ：Eagle推测解码现在支持全图模式，且更加稳定。 [#5118](https://github.com/vllm-project/vllm-ascend/issues/5118) [#4893](https://github.com/vllm-project/vllm-ascend/issues/4893) [#5804](https://github.com/vllm-project/vllm-ascend/issues/5804)
- PD分离 ：将ADXL引擎设置为分离式预填充的默认后端，提升了性能和稳定性。为DeepSeek解码节点增加了KV NZ特性支持。 [#3761](https://github.com/vllm-project/vllm-ascend/issues/3761) [#3950](https://github.com/vllm-project/vllm-ascend/issues/3950) [#5008](https://github.com/vllm-project/vllm-ascend/issues/5008) [#3072](https://github.com/vllm-project/vllm-ascend/issues/3072)
- KV池与Mooncake ：增强的KV池，支持Mooncake连接器用于PCP/DCP、多种输入后缀，并提升了Layerwise连接器的性能。 [#3690](https://github.com/vllm-project/vllm-ascend/issues/3690) [#3752](https://github.com/vllm-project/vllm-ascend/issues/3752) [#3849](https://github.com/vllm-project/vllm-ascend/issues/3849) [#4183](https://github.com/vllm-project/vllm-ascend/issues/4183) [#5303](https://github.com/vllm-project/vllm-ascend/issues/5303)
- EPLB（弹性预填充负载均衡） ：[实验性]EPLB现在更加稳定，修复了许多bug。混合放置功能现已可用。 [#6086](https://github.com/vllm-project/vllm-ascend/issues/6086)
- Model Runner V2 ：[实验性]增加了对下一代vLLM——Model Runner V2的基本支持。未来版本将默认使用。 [#5210](https://github.com/vllm-project/vllm-ascend/issues/5210)

##### 功能特性

- W8A16量化 ：[实验性]增加了新的W8A16量化方法支持。 [#4541](https://github.com/vllm-project/vllm-ascend/issues/4541)
- UCM连接器 ：[实验性]增加了用于KV缓存卸载的UCMConnector。 [#4411](https://github.com/vllm-project/vllm-ascend/issues/4411)
- 批次不变性 ：[实验性]实现了批次不变性特性的基本框架。 [#5517](https://github.com/vllm-project/vllm-ascend/issues/5517)
- 采样 ：增强了Eagle中的采样功能，支持asyncscheduler和disablepaddeddrafterbatch。 [#4893](https://github.com/vllm-project/vllm-ascend/issues/4893)

##### 硬件和算子支持

- 自定义算子 ：新增了多个自定义算子，包括：
- 融合的matmul/reduce-scatter内核 [#3693](https://github.com/vllm-project/vllm-ascend/issues/3693)
- mrope融合算子 [#3708](https://github.com/vllm-project/vllm-ascend/issues/3708)
- l2norm triton内核 [#4595](https://github.com/vllm-project/vllm-ascend/issues/4595)
- RejectSampler、MoeInitRoutingCustom、DispatchFFNCombine自定义算子
- 算子融合 ：增加了支持SP的AddRmsnormQuant融合模式以及用于量化的inductor融合。 [#5077](https://github.com/vllm-project/vllm-ascend/issues/5077) [#4168](https://github.com/vllm-project/vllm-ascend/issues/4168)
- MLA/SFA ：将SFA重构为MLA架构，以提高可维护性。 [#3769](https://github.com/vllm-project/vllm-ascend/issues/3769)
- FIA算子 ：适配了带有flash解码功能的npufusedinferattentionscore。为优化小批量场景下的性能，现提供此注意力算子。请参考 常见问题解答 中的第22项以启用它。 [#4025](https://github.com/vllm-project/vllm-ascend/issues/4025)
- CANN 8.5支持 ：在FIA算子启用后，移除了CANN 8.5的CP冗余变量。 [#6039](https://github.com/vllm-project/vllm-ascend/issues/6039)

##### 性能

- FlashComm ：通过 oshared linear 和通信域修复，增强了 FlashComm v2 优化。 [#3232](https://github.com/vllm-project/vllm-ascend/issues/3232) [#4188](https://github.com/vllm-project/vllm-ascend/issues/4188) [#4458](https://github.com/vllm-project/vllm-ascend/issues/4458) [#5848](https://github.com/vllm-project/vllm-ascend/issues/5848)
- MoE 优化 ：优化了 MoE 模型的 all2allv，并增强了 all-reduce 跳过逻辑。 [#3738](https://github.com/vllm-project/vllm-ascend/issues/3738) [#5329](https://github.com/vllm-project/vllm-ascend/issues/5329)
- 注意力优化 ：将注意力更新流移出循环，将 BSND 转换为 TND 格式以优化长序列，并在注意力切换到 transposebatchmatmul 后移除转置步骤。 [#3848](https://github.com/vllm-project/vllm-ascend/issues/3848) [#3778](https://github.com/vllm-project/vllm-ascend/issues/3778) [#5390](https://github.com/vllm-project/vllm-ascend/issues/5390)
- 量化性能 ：在 Allgather EP 中将量化移到 allgather 之前。 [#3420](https://github.com/vllm-project/vllm-ascend/issues/3420)
- 逐层连接器 ：[实验性]提升了逐层连接器的性能。 [#5303](https://github.com/vllm-project/vllm-ascend/issues/5303)
- 前缀缓存 ：提升了前缀缓存功能的性能。 [#4022](https://github.com/vllm-project/vllm-ascend/issues/4022)
- 异步调度 ：修复了异步复制并消除了异步调度中的挂起问题。 [#4113](https://github.com/vllm-project/vllm-ascend/issues/4113) [#4233](https://github.com/vllm-project/vllm-ascend/issues/4233)
- 内存操作 ：移除了冗余的 D2H 操作，并删除了 modelrunner 中的冗余操作。 [#4063](https://github.com/vllm-project/vllm-ascend/issues/4063) [#3677](https://github.com/vllm-project/vllm-ascend/issues/3677)
- Rope 嵌入 ：通过 Triton 内核优化了 rope 嵌入，获得了巨大的性能提升。 [#5918](https://github.com/vllm-project/vllm-ascend/issues/5918)
- 采样 ：增加了对无 topk 约束的高级 applytopktopp 的支持。 [#6098](https://github.com/vllm-project/vllm-ascend/issues/6098)
- 多模态 ：在 AscendMMEncoderAttention 中并行化 Q/K/V 填充以获得更好的性能。 [#6204](https://github.com/vllm-project/vllm-ascend/issues/6204)

##### 依赖项

- CANN ：升级至 8.5.0 [#6112](https://github.com/vllm-project/vllm-ascend/issues/6112)
- TorchNPU ：已升级到 2.8.0.post2。该版本默认安装在 docker 容器中。
- triton-ascend ：升级至 3.2.0 [#6105](https://github.com/vllm-project/vllm-ascend/issues/6105)
- vLLM ：升级至 0.13.0，并放弃了对 0.12.0 的支持。 [#5146](https://github.com/vllm-project/vllm-ascend/issues/5146)
- Transformers ：升级至 >= 4.57.4 [#5250](https://github.com/vllm-project/vllm-ascend/issues/5250)

##### 弃用与重大变更

- CPUOffloadingConnector 已弃用。我们将在下一个版本中移除它。未来将被 vLLM 的 CPUOffload 功能取代。
- ProfileExecuteDuration 功能 已弃用。
- Ascend Scheduler 已被移除。 [#4623](https://github.com/vllm-project/vllm-ascend/issues/4623)
- Torchair 已被移除。 [#4814](https://github.com/vllm-project/vllm-ascend/issues/4814)
- VLLMASCENDENABLEDENSEOPTIMIZE 已被移除，建议使用 VLLMASCENDENABLEPREFETCHMLP 替代，因为它们总是同时启用。 [#5272](https://github.com/vllm-project/vllm-ascend/issues/5272)
- VLLMENABLEFUSEDEXPERTSALLGATHEREP 现已移除。 [#5270](https://github.com/vllm-project/vllm-ascend/issues/5270)
- VLLMASCENDENABLENZ 在 float 权重情况下被禁用，因为我们注意到在某些 float 情况下性能不佳。如果你确认它适用于你的场景，可以将其设置为 2。 [#4878](https://github.com/vllm-project/vllm-ascend/issues/4878)
- additionalconfig 中的 chunkedprefillformla 现已移除。 [#5296](https://github.com/vllm-project/vllm-ascend/issues/5296)
- additionalconfig 中的 dumpconfig 已重命名为 dumpconfigpath ，类型从 dict 改为 string 。 [#5296](https://github.com/vllm-project/vllm-ascend/issues/5296)
- 嵌入模型的 --task 参数 已弃用。 [#5257](https://github.com/vllm-project/vllm-ascend/issues/5257)
- 环境变量 VLLMASCENDENABLEMLAPO 的值将在下一个版本中默认设置为 True。该功能将在解码节点中默认启用。请注意，此功能会消耗更多内存。如果您对内存敏感，请将其设置为 False。

##### 文档

- 新增了针对 ACLGraph、MTP、KV Pool、EPLB 和 PD 分离功能的全面开发者指南
- 更新了 FAQ 和配置文档

##### 其他

- OOM 修复 ：VL 模型上的 OOM 错误现已修复。我们将持续观察。如果您再次遇到 OOM 问题，请提交 issue。 [#5136](https://github.com/vllm-project/vllm-ascend/issues/5136)
- ZMQ 错误修复 ：修复了 zmq 发送/接收失败的错误。 [#5503](https://github.com/vllm-project/vllm-ascend/issues/5503)
- 权重转置 ：修复了 RL 场景中的权重转置问题。 [#5567](https://github.com/vllm-project/vllm-ascend/issues/5567)
- Eagle3 SP ：使 SP 适配 eagle3。 [#5562](https://github.com/vllm-project/vllm-ascend/issues/5562)
- Flashcomm2 Oshard ：Flashcomm2 现在可与 oshard 通用特性配合使用。 [#4723](https://github.com/vllm-project/vllm-ascend/issues/4723)
- 细粒度共享专家重叠 ：支持细粒度共享专家重叠。 [#5962](https://github.com/vllm-project/vllm-ascend/issues/5962)

##### 已知问题

- Qwen3-32B 在 128K 输入场景下的性能不佳，建议在此场景下启用 pcp&dcp 特性。这将在下一个 CANN 版本中得到改进。
- 在 prefill-decode 场景下部署 deepseek3.1 时，请确保解码节点的 tp 大小大于 1。 TP=1 无法工作。这将在下一个 CANN 版本中修复。

#### v0.14.0rc1 · 2026.01.26（中文）

##### 亮点

- 310P 支持现已恢复。在此版本中，仅支持使用 eager 模式的基本 dense 和 vl 模型。我们将持续改进和维护对 310P 的支持。 [#5776](https://github.com/vllm-project/vllm-ascend/issues/5776)
- 支持压缩张量 moe w8a8-int8 量化。 [#5718](https://github.com/vllm-project/vllm-ascend/issues/5718)
- 支持 Medusa 推测解码。 [#5668](https://github.com/vllm-project/vllm-ascend/issues/5668)

##### 功能特性

- 支持 PD-mix 部署场景的 DSA-CP。 [#5702](https://github.com/vllm-project/vllm-ascend/issues/5702)
- 新增对新的 W4A4LAOSDYNAMIC 量化方法的支持。 [#5143](https://github.com/vllm-project/vllm-ascend/issues/5143)

##### 性能

- 改进了 CPU 绑核逻辑及其性能。 [#5555](https://github.com/vllm-project/vllm-ascend/issues/5555)
- 合并 Q/K split 以简化 AscendApplyRotaryEmb，从而获得更好的性能。 [#5799](https://github.com/vllm-project/vllm-ascend/issues/5799)
- 新增 Matmul Allreduce Rmsnorm 融合 Pass，默认关闭。在 --additional-config 中设置 fuseallreducerms=True 即可启用。 [#5034](https://github.com/vllm-project/vllm-ascend/issues/5034)
- 使用 triton 内核优化 rope embedding，带来大幅性能提升。 [#5918](https://github.com/vllm-project/vllm-ascend/issues/5918)
- 支持不带 topk 约束的高级 applytopktopp。 [#6098](https://github.com/vllm-project/vllm-ascend/issues/6098)
- 在 AscendMMEncoderAttention 中并行化 Q/K/V padding，以获得更好的性能。 [#6204](https://github.com/vllm-project/vllm-ascend/issues/6204)

##### 其他

- model runner v2支持triton的penalty。 [#5854](https://github.com/vllm-project/vllm-ascend/issues/5854)
- model runner v2支持eagle spec解码。 [#5840](https://github.com/vllm-project/vllm-ascend/issues/5840)
- 通过默认设置 expandablesegments:True 修复多模态推理OOM问题。 [#5855](https://github.com/vllm-project/vllm-ascend/issues/5855)
- VLLMASCENDENABLEMLAPO 默认设置为 True 。在PD部署场景下，它会在解码节点上自动启用。请注意，此功能会消耗更多内存。如果您对内存敏感，请将其设置为False。 [#5952](https://github.com/vllm-project/vllm-ascend/issues/5952)
- SSL配置可设置为kvextraconfig，用于使用mooncake逐层连接器的PD部署。 [#5875](https://github.com/vllm-project/vllm-ascend/issues/5875)
- 支持 --max-model-len auto 。 [#6193](https://github.com/vllm-project/vllm-ascend/issues/6193)

##### 依赖项

- TorchNPU升级到2.9.0 [#6112](https://github.com/vllm-project/vllm-ascend/issues/6112)

##### 弃用与重大变更

- EPLB配置选项已移至 附加配置 中的 eplbconfig 。旧选项在此版本中已移除。
- 分析器环境变量，如 VLLMTORCHPROFILERDIR 和 VLLMTORCHPROFILERWITHPROFILEMEMORY ，现在不适用于vLLM Ascend。请改用vLLM的 --profiler-config 参数。 [#5928](https://github.com/vllm-project/vllm-ascend/issues/5928)

##### 已知问题

- 如果您偶尔遇到来自 EngineCore 进程的pickle错误，请将 此PR cherry-pick到您的本地vLLM代码中。此已知问题将在下一个vLLM版本中修复。

#### v0.13.0rc2 · 2026.01.24（中文）

##### 功能特性

- 实现批处理不变性的基本框架 [#5517](https://github.com/vllm-project/vllm-ascend/issues/5517)
- Eagle推测解码功能现在可与全图模式配合使用。 [#5118](https://github.com/vllm-project/vllm-ascend/issues/5118)
- 上下文并行(PCP&DCP)功能现在更加稳定，适用于大多数场景。请尝试使用。
- MTP和Eagle推测解码功能现在在大多数情况下都能正常工作。建议在大多数情况下使用它们。
- EPLB功能现在更加稳定。修复了许多错误。混合放置现在可以正常工作 [#6086](https://github.com/vllm-project/vllm-ascend/issues/6086)
- 支持在分离预填充场景中为DeepSeek解码节点启用kv nz功能 [#3072](https://github.com/vllm-project/vllm-ascend/issues/3072)

##### 模型支持

- LongCat-Flash现已支持。 [#3833](https://github.com/vllm-project/vllm-ascend/issues/3833)
- 支持交叉注意力和whisper模型 [#5592](https://github.com/vllm-project/vllm-ascend/issues/5592)

##### 性能

- 本版本新增了许多自定义算子和triton内核以加速模型性能。例如 RejectSampler 、 MoeInitRoutingCustom 、 DispatchFFNCombine 等。
- 改进了逐层连接器的性能 [#5303](https://github.com/vllm-project/vllm-ascend/issues/5303)

##### 其他

- 基础支持Model Runner v2。Model Runner V2是vLLM的下一代版本，将在未来版本中默认使用。 [#5210](https://github.com/vllm-project/vllm-ascend/issues/5210)
- 修复了zmq发送/接收可能失败的错误 [#5503](https://github.com/vllm-project/vllm-ascend/issues/5503)
- 修复RL场景中的权重转置问题 [#5567](https://github.com/vllm-project/vllm-ascend/issues/5567)
- 使SP适配eagle3 [#5562](https://github.com/vllm-project/vllm-ascend/issues/5562)
- 上下文并行(PCP&DCP)支持mlapo [#5672](https://github.com/vllm-project/vllm-ascend/issues/5672)
- Flashcomm2现在可与oshard通用功能配合使用 [#4723](https://github.com/vllm-project/vllm-ascend/issues/4723)
- 支持为Eagle草稿模型设置tp=1 [#5804](https://github.com/vllm-project/vllm-ascend/issues/5804)
- 支持细粒度共享专家重叠 [#5962](https://github.com/vllm-project/vllm-ascend/issues/5962)

##### 依赖项

- CANN 升级至 8.5.0
- TorchNPU 已升级到 2.8.0.post1。请注意，post 版本不会默认安装。请从 pypi 镜像 手动安装。
- triton-ascend 升级至 3.2.0

##### 弃用与重大变更

- CPUOffloadingConnector 已弃用，我们将在下一个版本中移除它。未来将由vLLM的CPUOffload功能替代。
- eplb配置选项已移至 附加配置 中的 eplbconfig 。旧选项将在下个版本中移除。
- ProfileExecuteDuration 功能 已弃用，由vLLM的 ObservabilityConfig 替代。
- VLLMASCENDENABLEMLAPO 环境变量的值将在下个版本中默认设为True，并默认在解码节点启用。请注意该功能会消耗更多内存，若对内存敏感请将其设为False。

#### v0.13.0rc1 · 2025.12.27（中文）

##### 亮点

- [实验性] 支持 Prefill Context Parallel 和 Decode Context Parallel，但请注意这是一个实验性功能，欢迎反馈。请参考 context parallel 特性指南

##### 功能特性

- 现已支持新的量化方法 W8A16。 [#4541](https://github.com/vllm-project/vllm-ascend/issues/4541)
- 现已支持跨机分离式预填充（Cross-machine Disaggregated Prefill）。 [#5008](https://github.com/vllm-project/vllm-ascend/issues/5008)
- 新增 UCMConnector，用于 KV Cache 卸载。 [#4411](https://github.com/vllm-project/vllm-ascend/issues/4411)
- 在 eagle 中支持 asyncscheduler 和 disablepaddeddrafterbatch。 [#4893](https://github.com/vllm-project/vllm-ascend/issues/4893)
- 在全图模式下支持 pcp + mtp。 [#4572](https://github.com/vllm-project/vllm-ascend/issues/4572)
- 增强 NPUModelRunner 中 MoE 模型的 all-reduce 跳过逻辑 [#5329](https://github.com/vllm-project/vllm-ascend/issues/5329)

##### 性能

- 添加l2norm triton内核 [#4595](https://github.com/vllm-project/vllm-ascend/issues/4595)
- 为AddRmsnormQuant添加SP新模式，该模式仅在图模式下生效。 [#5077](https://github.com/vllm-project/vllm-ascend/issues/5077)
- 在模型执行期间添加异步指数。 [#4501](https://github.com/vllm-project/vllm-ascend/issues/4501)
- 移除注意力后的转置步骤，改用transposebatchmatmul [#5390](https://github.com/vllm-project/vllm-ascend/issues/5390)
- 为优化小批量场景下的性能，提供了带flash解码功能的注意力算子，请参阅 公共FAQ 中的第22项以启用该功能。

##### 其他

- VL 模型的 OOM 错误现已修复。我们将持续观察，如果您再次遇到 OOM 问题，请提交 issue。 [#5136](https://github.com/vllm-project/vllm-ascend/issues/5136)
- 修复 npu-cpu offloading 接口变更错误。 [#5290](https://github.com/vllm-project/vllm-ascend/issues/5290)
- 修复 MHA 模型在 aclgraph 模式下的运行时错误 [#5397](https://github.com/vllm-project/vllm-ascend/issues/5397)
- 修复 ep=1 场景下不合适的 moecommtype [#5388](https://github.com/vllm-project/vllm-ascend/issues/5388)

##### 弃用与重大变更

- VLLMASCENDENABLEDENSEOPTIMIZE 已被移除。建议使用 VLLMASCENDENABLEPREFETCHMLP 作为替代，因为它们总是同时启用。 [#5272](https://github.com/vllm-project/vllm-ascend/issues/5272)
- VLLMENABLEFUSEDEXPERTSALLGATHEREP 现已移除。 [#5270](https://github.com/vllm-project/vllm-ascend/issues/5270)
- VLLMASCENDENABLENZ 在 float 权重情况下被禁用，因为我们注意到在某些 float 情况下性能不佳。如果您确认它适用于您的情况，可以将其设置为 2。 [#4878](https://github.com/vllm-project/vllm-ascend/issues/4878)
- additionalconfig 中的 chunkedprefillformla 现已移除。 [#5296](https://github.com/vllm-project/vllm-ascend/issues/5296)
- additionalconfig 中的 dumpconfig 已重命名为 dumpconfigpath ，类型从 dict 更改为 string 。 [#5296](https://github.com/vllm-project/vllm-ascend/issues/5296)

##### 依赖项

- vLLM 版本已升级至 0.13.0，并放弃对 0.12.0 的支持。 [#5146](https://github.com/vllm-project/vllm-ascend/issues/5146)
- Transformer 版本已升级至 >= 4.57.3 [#5250](https://github.com/vllm-project/vllm-ascend/issues/5250)

#### v0.11.0 · 2025.12.16（中文）

##### 亮点

- 提升了 deepseek 3/3.1 的性能。 [#3995](https://github.com/vllm-project/vllm-ascend/issues/3995)
- 提升了 sample 的性能。 [#4153](https://github.com/vllm-project/vllm-ascend/issues/4153)
- Eagle3 现已回归。 [#4721](https://github.com/vllm-project/vllm-ascend/issues/4721)

##### 其他

- 修复了 deepseek3.2-exp 的量化 bug。 [#4797](https://github.com/vllm-project/vllm-ascend/issues/4797)
- 修复了 Prefill Decode 分离场景下的精度 bug。 [#4437](https://github.com/vllm-project/vllm-ascend/issues/4437)
- 修复了 EPLB 的若干 bug [#4576](https://github.com/vllm-project/vllm-ascend/issues/4576) [#4777](https://github.com/vllm-project/vllm-ascend/issues/4777)
- 修复了 openEuler docker 镜像的版本不兼容问题。 [#4745](https://github.com/vllm-project/vllm-ascend/issues/4745)

##### 弃用公告

- LLMdatadist 连接器已弃用，将在 v0.12.0rc1 中移除
- Torchair 图模式已弃用，将在 v0.12.0rc1 中移除
- Ascend 调度器已弃用，将在 v0.12.0rc1 中移除

##### 已知问题

- 本版本中 Deepseek 3.2 仅支持 torchair 图模式。我们将在下个版本中使其支持 aclgraph 模式。
- Qwen2-audio 默认无法工作。临时解决方案是将 --gpu-memory-utilization 设置为合适的值，例如 0.8。
- 如果同一节点上运行多个 vLLM 实例，CPU 绑核特性将无法工作。

##### 亮点

- DeepSeek 3.2 已稳定且性能得到提升。在此版本中，您无需再安装任何其他包。请按照 官方教程 开始使用。

##### 核心

- [实验性] 目前支持仅全解码图模式。虽然默认未启用，但大多数情况下建议通过 --compilation-config '{"cudagraphmode":"FULLDECODEONLY"}' 启用。如果遇到任何错误，请告知我们。我们将持续改进，并在接下来几个版本中默认启用。
- 新增了许多昇腾算子以提升性能。这意味着从本版本开始，vLLM Ascend 仅能在构建了自定义算子的情况下运行。因此我们移除了环境变量 COMPILECUSTOMKERNELS 。现在不能将其设置为 0。
- 推测解码方法 MTP 现在更加稳定。可在大多数场景下启用，解码 token 数可为 1、2、3。
- 现在支持推测解码方法 suffix 。感谢某企业客户的贡献。
- 带有 W8A8 的 llm-compressor 量化工具现在可用。你现在可以直接部署该工具生成的 W8A8 量化模型。
- W4A4 量化现在可用。
- 支持论文 flashcomm 中的 flashcomm1 和 flashcomm2 特性 [#3004](https://github.com/vllm-project/vllm-ascend/issues/3004) [#3334](https://github.com/vllm-project/vllm-ascend/issues/3334)
- 现在支持 Pooling 模型，例如 bge、reranker 等
- 官方文档已改进。我们重构了教程，使其更清晰。用户指南和开发者指南现在更完整。我们将持续改进。

##### 其他

- [实验性] 现已支持 Mooncake 逐层连接器。
- [实验性] 新增 KV 缓存池 功能。
- [实验性] 引入新的图模式 xlite 。该模式在某些模型上表现良好。请按照 官方教程 开始使用。
- 移除了 LLMdatadist kv 连接器。请改用 mooncake 连接器。
- 移除了 Ascend 调度器。 --additional-config {"ascendscheduler": {"enabled": true}} 不再生效。
- 移除了 Torchair 图模式。 --additional-config {"torchairgraphconfig": {"enabled": true}} 不再生效。请改用 aclgraph。
- 移除了 VLLMASCENDENABLETOPKTOPPOPTIMIZATION 环境变量。该功能已足够稳定，现已默认启用。
- 推测解码方法 Ngram 现已回归。
- 新增 msprobe 工具，帮助用户检查模型精度。请按照 官方文档 开始使用。
- 新增 msserviceprofiler 工具，帮助用户分析模型性能。请按照 官方文档 开始使用。

##### 已知问题

- Hunyuan OCR 无法正常工作。我们将在下个版本中修复。 [#4989](https://github.com/vllm-project/vllm-ascend/issues/4989) [#4992](https://github.com/vllm-project/vllm-ascend/issues/4992)
- DeepSeek 3.2 无法使用 chat template。这是因为 vLLM v0.12.0 不支持它。我们将在下一个 v0.13.0rc1 版本中提供支持。
- 在某些情况下，DeepSeek 3.2 在高并发下无法正常工作。我们将在下个版本中修复。 [#4996](https://github.com/vllm-project/vllm-ascend/issues/4996)
- 我们注意到 bf16/fp16 模型表现不佳。这主要是因为 VLLMASCENDENABLENZ 默认处于开启状态。请设置 VLLMASCENDENABLENZ=0 将其关闭。我们将在下个版本中加入自动检测机制。

#### v0.12.0rc1 · 2025.12.13（中文）

##### 亮点

- DeepSeek 3.2 已稳定且性能得到提升。在本版本中，您无需再安装其他包。请按照 官方教程 开始使用。

##### 核心

- [实验性] 现已支持纯解码图模式。虽然默认未启用，但我们建议在大多数情况下通过 --compilation-config '{"cudagraphmode":"FULLDECODEONLY"}' 启用。如果遇到任何错误，请告知我们。我们将持续改进，并在后续几个版本中默认启用。
- 新增了大量 Ascend 算子以提升性能。这意味着从本版本开始，vLLM Ascend 仅在构建了自定义算子后才能工作。因此我们移除了环境变量 COMPILECUSTOMKERNELS ，您现在无法将其设置为 0。
- 推测解码方法 MTP 现在更加稳定，在大多数情况下均可启用，解码 token 数量可为 1、2、3。
- 推测解码方法 suffix 现已支持。感谢招商银行的贡献。
- llm-compressor 量化工具现已支持 W8A8。您现在可以直接通过此工具部署经过 W8A8 量化的模型。
- W4A4 量化现已支持。
- 支持论文 flashcomm 中的 flashcomm1 和 flashcomm2 特性 [#3004](https://github.com/vllm-project/vllm-ascend/issues/3004) [#3334](https://github.com/vllm-project/vllm-ascend/issues/3334)
- 现已支持池化模型，例如 bge、reranker 等
- 官方文档已得到改进。我们重构了教程，使其更加清晰。用户指南和开发者指南现在更加完整。我们将持续改进。

##### 其他

- [实验性] 现已支持 Mooncake 逐层连接器。
- [实验性] 新增 KV cache pool 特性
- [实验性] 引入了一种新的图模式 xlite 。它在某些模型上表现良好。请按照 官方教程 开始使用。
- LLMdatadist kv 连接器已被移除。请改用 mooncake 连接器。
- Ascend 调度器已被移除。 --additional-config {"ascendscheduler": {"enabled": true}} 不再生效。
- Torchair 图模式已被移除。 --additional-config {"torchairgraphconfig": {"enabled": true}} 不再生效。请改用 aclgraph。
- 环境变量 VLLMASCENDENABLETOPKTOPPOPTIMIZATION 已被移除。此特性已足够稳定，我们现在默认启用它。
- 推测解码方法 Ngram 现已回归。
- 新增 msprobe 工具，帮助用户检查模型精度。请按照 官方文档 开始使用。
- 新增 msserviceprofiler 工具，帮助用户分析模型性能。请按照 官方文档 开始使用。

##### 已知问题

- Hunyuan OCR 无法正常工作。我们将在下一个版本中修复。 [#4989](https://github.com/vllm-project/vllm-ascend/issues/4989) [#4992](https://github.com/vllm-project/vllm-ascend/issues/4992)
- DeepSeek 3.2 无法与聊天模板一起使用。这是因为 vLLM v0.12.0 不支持它。我们将在下一个 v0.13.0rc1 版本中支持。
- DeepSeek 3.2 在某些情况下无法在高并发下正常工作。我们将在下一个版本中修复。 [#4996](https://github.com/vllm-project/vllm-ascend/issues/4996)
- 我们注意到 bf16/fp16 模型性能不佳。这主要是因为 VLLMASCENDENABLENZ 默认启用。请设置 VLLMASCENDENABLENZ=0 以禁用它。我们将在下一个版本中添加自动检测机制。
- 推测解码方法 suffix 无法正常工作。我们将在下一个版本中修复。您可以选择此提交来修复该问题： [#5010](https://github.com/vllm-project/vllm-ascend/issues/5010)

#### v0.11.0rc3 · 2025.12.03（中文）

##### 亮点

- TorchNPU 升级到 2.7.1.post1。请注意，该软件包已推送到 pypi 镜像 ，因此很难将其加入自动依赖，请自行安装。
- 禁用 NZ 权重加载器以加速稠密模型。请注意，这是临时方案。如果您发现性能变差，请告知我们，我们会持续改进。 [#4495](https://github.com/vllm-project/vllm-ascend/issues/4495)
- 官方 docker 镜像中现已安装 mooncake，您可以直接在容器中使用。 [#4506](https://github.com/vllm-project/vllm-ascend/issues/4506)

##### 其他

- 修复了 MoE 模型的 OOM 问题。 [#4367](https://github.com/vllm-project/vllm-ascend/issues/4367)
- 修复了多模态模型在 DP>1 时运行挂起的问题。 [#4393](https://github.com/vllm-project/vllm-ascend/issues/4393)
- 修复了 EPLB 的一些错误。 [#4416](https://github.com/vllm-project/vllm-ascend/issues/4416)
- 修复了 mtp>1 + lmheadtp>1 情况下的错误。 [#4360](https://github.com/vllm-project/vllm-ascend/issues/4360)
- 修复了长时间运行 vLLM serve 时的精度问题。 [#4117](https://github.com/vllm-project/vllm-ascend/issues/4117)

#### v0.11.0rc2 · 2025.11.21（中文）

##### 亮点

- CANN 已升级至 8.3.RC2。 [#4332](https://github.com/vllm-project/vllm-ascend/issues/4332)
- Ngram 推测解码方法现已回归。 [#4092](https://github.com/vllm-project/vllm-ascend/issues/4092)
- 通过更新默认捕获大小，提升了 aclgraph 的性能。 [#4205](https://github.com/vllm-project/vllm-ascend/issues/4205)

##### 核心

- 加速了 vLLM 的启动时间。 [#4099](https://github.com/vllm-project/vllm-ascend/issues/4099)

##### 其他

- 修复仅全解码模式的一个问题。全图模式现在更加稳定。 [#4106](https://github.com/vllm-project/vllm-ascend/issues/4106) [#4282](https://github.com/vllm-project/vllm-ascend/issues/4282)
- 修复 EPLB 特性的一些缺陷。 [#4150](https://github.com/vllm-project/vllm-ascend/issues/4150) [#4334](https://github.com/vllm-project/vllm-ascend/issues/4334)
- 修复 vl 模型在 x86 机器上无法工作的问题。 [#4285](https://github.com/vllm-project/vllm-ascend/issues/4285)
- prefill 分离代理支持 IPv6。请注意，mooncake connector 不支持 IPv6。我们正在处理。 [#4242](https://github.com/vllm-project/vllm-ascend/issues/4242)
- 增加一项检查，确保在量化场景下 EPLB 仅支持 w8a8 方法。 [#4315](https://github.com/vllm-project/vllm-ascend/issues/4315)
- 增加一项检查，确保 FLASHCOMM 特性不能与 vl 模型一起使用。该特性将在 2025 Q4 支持 [#4222](https://github.com/vllm-project/vllm-ascend/issues/4222)
- 容器中已安装音频所需的库。 [#4324](https://github.com/vllm-project/vllm-ascend/issues/4324)

##### 已知问题

- Ray + EP 不可用，如果使用 ray 运行 vLLM Ascend，请禁用专家并行。
- 暂不支持 responseformat 参数，我们将在近期支持。 [#4175](https://github.com/vllm-project/vllm-ascend/issues/4175)
- cpu bind 特性在多实例场景下（例如单节点多 DP）不可用，我们将在下个版本修复。

#### v0.11.0rc1 · 2025.11.10（中文）

##### 亮点

- CANN 已升级至 8.3.RC1，TorchNPU 已升级至 2.7.1。 [#3945](https://github.com/vllm-project/vllm-ascend/issues/3945) [#3896](https://github.com/vllm-project/vllm-ascend/issues/3896)
- PrefixCache 和 Chunked Prefill 现已默认启用。 [#3967](https://github.com/vllm-project/vllm-ascend/issues/3967)

##### 核心

- 现在支持Mooncake逐层连接器 [#2602](https://github.com/vllm-project/vllm-ascend/issues/2602) 。教程请参见 pddisaggregationmooncakemultinode 。
- 现在支持MTP > 1。 [#2708](https://github.com/vllm-project/vllm-ascend/issues/2708)
- [实验性] 现在支持图模式 FULLDECODEONLY ！ FULL 模式将在未来几周内推出。 [#2128](https://github.com/vllm-project/vllm-ascend/issues/2128)
- 现在支持池化模型，例如bge-m3。 [#3171](https://github.com/vllm-project/vllm-ascend/issues/3171)

##### 其他

- 重构MOE模块，使其更清晰易懂，并在量化和非量化场景下均提升了性能。
- 重构模型注册模块，使其更易于维护。我们将在2025年第四季度移除该模块。 [#3004](https://github.com/vllm-project/vllm-ascend/issues/3004)
- Torchair已弃用。一旦ACL Graph性能足够好，我们将移除它。截止日期为2026年第一季度。
- LLMDatadist KV连接器已弃用。我们将在2026年第一季度移除它。
- 重构线性模块以支持论文 flashcomm 中的flashcomm1和flashcomm2特性。 [#3004](https://github.com/vllm-project/vllm-ascend/issues/3004) [#3334](https://github.com/vllm-project/vllm-ascend/issues/3334)

##### 已知问题

- 长时间服务后可能出现内存泄漏以及服务卡住。这是 TorchNPU 的 bug，我们将尽快升级并修复。
- 对于长序列输入场景，有时会出现无响应且 kv cache 使用率升高的情况。这是调度器的 bug。我们正在处理中。
- Qwen2-audio 默认无法工作，我们正在修复。临时解决方案是将 --gpu-memory-utilization 设置为合适的值，例如 0.8。
- DeepSeek3.2 配合 aclgraph 的精度不正确。临时解决方案是根据输入的 batch size 将 cudagraphcapturesizes 设置为合适的值。

#### v0.11.0rc0 · 2025.09.30（中文）

##### 核心

- DeepSeek现在可以与aclgraph一起工作。 [#2707](https://github.com/vllm-project/vllm-ascend/issues/2707)
- MTP现在可以与aclgraph一起工作。 [#2932](https://github.com/vllm-project/vllm-ascend/issues/2932)
- 现在支持EPLB。 [#2956](https://github.com/vllm-project/vllm-ascend/issues/2956)
- 现在支持Mooncake store kvcache连接器。 [#2913](https://github.com/vllm-project/vllm-ascend/issues/2913)
- 现在支持CPU offload连接器。 [#1659](https://github.com/vllm-project/vllm-ascend/issues/1659)

##### 其他

- LoRA 功能现已恢复。 [#3044](https://github.com/vllm-project/vllm-ascend/issues/3044)
- Eagle3 推测解码方法现已恢复。 [#2949](https://github.com/vllm-project/vllm-ascend/issues/2949)

#### v0.10.2rc1 · 2025.09.16（中文）

##### 亮点

- 新增 aclgraph 的量化支持 [#2841](https://github.com/vllm-project/vllm-ascend/issues/2841)

##### 核心

- ACLGraph 现在可与 Ray 后端配合使用。 [#2589](https://github.com/vllm-project/vllm-ascend/issues/2589)
- MTP 现在支持 token > 1 的场景。 [#2708](https://github.com/vllm-project/vllm-ascend/issues/2708)
- 提升了启用异步调度器时的性能。 [#2783](https://github.com/vllm-project/vllm-ascend/issues/2783)
- 修复了使用默认调度器时非 MLA 模型的性能回退问题。 [#2894](https://github.com/vllm-project/vllm-ascend/issues/2894)

##### 其他

- 提升了 W8A8 量化的性能。 [#2275](https://github.com/vllm-project/vllm-ascend/issues/2275)
- 提升了 MoE 模型的性能。 [#2689](https://github.com/vllm-project/vllm-ascend/issues/2689) [#2842](https://github.com/vllm-project/vllm-ascend/issues/2842)
- 修复了同时使用投机解码与 aclgraph 时的资源限制错误。 [#2472](https://github.com/vllm-project/vllm-ascend/issues/2472)
- 修复了 Docker 镜像中的 git config 错误。 [#2746](https://github.com/vllm-project/vllm-ascend/issues/2746)
- 修复了 prefill 阶段滑动窗口注意力的缺陷。 [#2758](https://github.com/vllm-project/vllm-ascend/issues/2758)
- VLLMENABLEFUSEDEXPERTSALLGATHEREP 环境变量恢复可用。 [#2740](https://github.com/vllm-project/vllm-ascend/issues/2740)
- 新增了针对 deepseek 中 oproj 的优化。设置 oprojtensorparallelsize 即可启用该特性。 [#2167](https://github.com/vllm-project/vllm-ascend/issues/2167)
- 修复了设置 graphbatchsizes 时 deepseek 配合 torchair 无法按预期工作的问题。 [#2760](https://github.com/vllm-project/vllm-ascend/issues/2760)
- 避免在 kvseqlen > 4k 时 rope 中重复生成 sincoscache。 [#2744](https://github.com/vllm-project/vllm-ascend/issues/2744)
- 修复了 RLHF 场景下的权重加载错误。 [#2756](https://github.com/vllm-project/vllm-ascend/issues/2756)
- 新增 warmupatb 步骤以加速推理。 [#2823](https://github.com/vllm-project/vllm-ascend/issues/2823)
- 修复了 MoE 模型的 aclgraph 流错误。 [#2827](https://github.com/vllm-project/vllm-ascend/issues/2827)

##### 已知问题

- 当 P 和 D 使用不同的 TP 大小运行 Prefill Decode 分离时，服务器会挂起。此问题已通过 vLLM 提交 修复，但该提交未包含在 v0.10.2 中。您可以选取此提交来修复该问题。
- 我们注意到由于 KV 缓存的重构，LoRA 在此版本中无法使用。我们将尽快修复。 2941
- 使用 Ascend 调度器时，请勿启用带有前缀缓存的 chunked prefill。其性能和准确性不佳/不正确。 [#2943](https://github.com/vllm-project/vllm-ascend/issues/2943)

#### v0.10.1rc1 · 2025.09.04（中文）

##### 亮点

- 通过某企业客户添加自定义内核，LoRA 性能大幅提升。 [#2325](https://github.com/vllm-project/vllm-ascend/issues/2325)
- 支持使用 Mooncake TransferEngine 进行 kv cache 注册，以及 pullblocks 风格的分离式 prefill 实现。 [#1568](https://github.com/vllm-project/vllm-ascend/issues/1568)
- 现在支持将自定义算子捕获到 aclgraph 中。 [#2113](https://github.com/vllm-project/vllm-ascend/issues/2113)

##### 核心

- 新增 MLP 张量并行以提升性能，但请注意这会增加内存占用。 [#2120](https://github.com/vllm-project/vllm-ascend/issues/2120)
- openEuler 升级至 24.03。 [#2631](https://github.com/vllm-project/vllm-ascend/issues/2631)
- 新增自定义 lmhead 张量并行，以降低内存消耗并提升 TPOT 性能。 [#2309](https://github.com/vllm-project/vllm-ascend/issues/2309)
- AscendScheduler 支持滑动窗口注意力，从而修复 Gemma3 精度问题。 [#2528](https://github.com/vllm-project/vllm-ascend/issues/2528)

##### 其他

- 问题修复：
- 更新了图捕获大小计算，在一定程度上缓解了某些场景下 NPU stream 不足的问题。 [#2511](https://github.com/vllm-project/vllm-ascend/issues/2511)
- 修复了若干问题，并重构了缓存 mask 生成逻辑。 [#2442](https://github.com/vllm-project/vllm-ascend/issues/2442)
- 修复了量化场景下 nz 格式不生效的问题。 [#2549](https://github.com/vllm-project/vllm-ascend/issues/2549)
- 修复了因默认启用 enablesharedexpertdp 而导致 Qwen 系列模型精度异常的问题。 [#2457](https://github.com/vllm-project/vllm-ascend/issues/2457)
- 通过大量 PR 提升了性能：
- 移除了 torch.cat，并将其替换为 List[0]。 [#2153](https://github.com/vllm-project/vllm-ascend/issues/2153)
- 将 gmm 的格式转换为 nz。 [#2474](https://github.com/vllm-project/vllm-ascend/issues/2474)
- 优化了并行策略，以减少通信开销。 [#2198](https://github.com/vllm-project/vllm-ascend/issues/2198)
- 优化了 greedy 场景下的 reject sampler。 [#2137](https://github.com/vllm-project/vllm-ascend/issues/2137)
- 一批用于增强代码架构的重构 PR：
- 重构 MLA。 [#2465](https://github.com/vllm-project/vllm-ascend/issues/2465)
- 重构 torchair fusedmoe。 [#2438](https://github.com/vllm-project/vllm-ascend/issues/2438)
- 重构 allgather/mc2 相关的 fusedexperts。 [#2369](https://github.com/vllm-project/vllm-ascend/issues/2369)
- 重构 torchair model runner。 [#2208](https://github.com/vllm-project/vllm-ascend/issues/2208)
- 重构 CI。 [#2276](https://github.com/vllm-project/vllm-ascend/issues/2276)
- 参数变更：
- 在 additionalconfig 中新增 lmheadtensorparallelsize ，设置该参数以启用 lmhead 张量并行。 [#2309](https://github.com/vllm-project/vllm-ascend/issues/2309)
- 移除了一些未使用的环境变量： HCCNPATH 、 PROMPTDEVICEID 、 DECODEDEVICEID 、 LLMDATADISTCOMMPORT 和 LLMDATADISTSYNCCACHEWAITTIME 。 [#2448](https://github.com/vllm-project/vllm-ascend/issues/2448)
- 环境变量 VLLMLLMDDRPCPORT 现已重命名为 VLLMASCENDLLMDDRPCPORT 。 [#2450](https://github.com/vllm-project/vllm-ascend/issues/2450)
- 在环境变量中新增 VLLMASCENDENABLEMLPOPTIMIZE ，用于控制启用张量并行时是否开启 mlp 优化。该特性在 eager 模式下可提供更好的性能。 [#2120](https://github.com/vllm-project/vllm-ascend/issues/2120)
- 在环境变量中移除了 MOEALL2ALLBUFFER 和 VLLMASCENDENABLEMOEALL2ALLSEQ 。 [#2612](https://github.com/vllm-project/vllm-ascend/issues/2612)
- 在 additionalconfig 中新增 enableprefetch ，用于控制是否启用权重预取。 [#2465](https://github.com/vllm-project/vllm-ascend/issues/2465)
- 在 additionalconfig.torchairgraphconfig 中新增 mode ；当 torchair 使用 reduce-overhead 模式时，需要设置该参数。 [#2461](https://github.com/vllm-project/vllm-ascend/issues/2461)
- additionalconfig 中的 enablesharedexpertdp 现在默认关闭；建议在使用 DeepSeek 进行推理时启用。 [#2457](https://github.com/vllm-project/vllm-ascend/issues/2457)

##### 已知问题

- 滑动窗口注意力当前不支持分块预填充，因此我们只能启用AscendScheduler来运行。 [#2729](https://github.com/vllm-project/vllm-ascend/issues/2729)
- 启用MultiStream时创建mc2mask存在一个bug，将在下一个版本中修复。 [#2681](https://github.com/vllm-project/vllm-ascend/issues/2681)

#### v0.9.1 · 2025.09.03（中文）

##### 亮点

- Qwen系列模型现在支持图模式。使用V1引擎时默认生效。请参考 Qwen教程 。
- V1引擎支持分离式预填充。请参考 大规模专家并行 教程。
- 支持自动前缀缓存和分块预填充功能。
- 推测解码功能支持Ngram和MTP方法。
- 现在支持MOE和密集w4a8量化。请参考 量化指南 。
- V1引擎支持休眠模式功能。请参考 休眠模式教程 。
- 新增动态和静态EPLB支持。此功能仍处于实验阶段。

##### 注意

- 本版本不再支持 V0 引擎。请始终设置 VLLMUSEV1=1 ，以便在 vLLM Ascend 中使用 V1 引擎。
- 本版本不需要 MindIE Turbo。并且旧版本的 MindIE Turbo 不兼容。请不要安装它。目前所有功能和增强特性都已包含在 vLLM Ascend 中。如有需要，我们未来会考虑将其重新加入。
- TorchNPU 已升级到 2.5.1.post1。CANN 已升级到 8.2.RC1。不要忘记升级它们。

##### 核心

- 为 V1 引擎新增了 Ascend 调度器。该调度器与 Ascend 硬件更亲和。
- 结构化输出功能现已在 V1 引擎上生效。
- 新增了一批自定义算子以提升性能。

##### 变更

- 修复 MTP 在 Prefill Decode 分离场景下工作不正常的问题。 [#2610](https://github.com/vllm-project/vllm-ascend/issues/2610) [#2554](https://github.com/vllm-project/vllm-ascend/issues/2554) [#2531](https://github.com/vllm-project/vllm-ascend/issues/2531)
- 修复若干 bug 以确保 Prefill Decode 分离功能正常工作。 [#2538](https://github.com/vllm-project/vllm-ascend/issues/2538) [#2509](https://github.com/vllm-project/vllm-ascend/issues/2509) [#2502](https://github.com/vllm-project/vllm-ascend/issues/2502)
- 修复 torchair 模式下 shutil.rmtree 报文件未找到的错误。 [#2506](https://github.com/vllm-project/vllm-ascend/issues/2506)

##### 已知问题

- 运行 MoE 模型时，Aclgraph 模式仅支持张量并行。本版本中 DP/EP 不工作。
- 本版本中 V1 引擎不支持流水线并行。
- 如果在 eager 模式下使用 w4a8 量化，请设置 VLLMASCENDMLAPARALLEL=1 以避免 OOM 错误。
- 使用某些工具进行精度测试可能不正确。这不影响真实用户场景。我们将在下一个补丁版本中修复。 [#2654](https://github.com/vllm-project/vllm-ascend/issues/2654)
- 我们注意到在 Prefill Decode 分离场景下运行 vLLM Ascend 仍存在一些问题。例如，可能出现内存泄漏和服务卡死。这是由 vLLM 和 vLLM Ascend 的已知问题引起的。我们将在下一个补丁版本中修复。 [#2650](https://github.com/vllm-project/vllm-ascend/issues/2650) [#2604](https://github.com/vllm-project/vllm-ascend/issues/2604) vLLM[#22736](https://github.com/vllm-project/vllm-ascend/issues/22736) vLLM[#23554](https://github.com/vllm-project/vllm-ascend/issues/23554) vLLM[#23981](https://github.com/vllm-project/vllm-ascend/issues/23981)

#### v0.9.1rc3 · 2025.08.22（中文）

##### 核心

- MTP 支持 V1 调度器 [#2371](https://github.com/vllm-project/vllm-ascend/issues/2371)
- 添加 LMhead TP 通信组 [#1956](https://github.com/vllm-project/vllm-ascend/issues/1956)
- 修复由过时的 applygrammarbitmask 方法导致的 grammarbitmask IndexError [#2314](https://github.com/vllm-project/vllm-ascend/issues/2314)
- 移除 chunkedprefillformla [#2177](https://github.com/vllm-project/vllm-ascend/issues/2177)
- 修复 bug 并重构缓存掩码生成逻辑 [#2326](https://github.com/vllm-project/vllm-ascend/issues/2326)
- 修复关于 ascend 调度器的配置检查逻辑 [#2327](https://github.com/vllm-project/vllm-ascend/issues/2327)
- 取消在分离式预填充部署中 deepseek-mtp 与非 ascend 调度器之间的验证 [#2368](https://github.com/vllm-project/vllm-ascend/issues/2368)
- 修复使用 ray 分布式后端失败的问题 [#2306](https://github.com/vllm-project/vllm-ascend/issues/2306)
- 修复 ascend 调度器中请求块长度不正确的问题 [#2394](https://github.com/vllm-project/vllm-ascend/issues/2394)
- 修复 rope 中的头文件包含问题 [#2398](https://github.com/vllm-project/vllm-ascend/issues/2398)
- 修复 mtp 配置 bug [#2412](https://github.com/vllm-project/vllm-ascend/issues/2412)
- 修复错误信息并适配 attnmetadata 重构 [#2402](https://github.com/vllm-project/vllm-ascend/issues/2402)
- 修复由配置不匹配和 .kvcachebytes 文件缺失导致的 torchair 运行时错误 [#2312](https://github.com/vllm-project/vllm-ascend/issues/2312)
- 将 withprefill allreduce 从 cpu 移至 npu [#2230](https://github.com/vllm-project/vllm-ascend/issues/2230)

##### 文档

- 为 deepseek large EP 添加文档 [#2339](https://github.com/vllm-project/vllm-ascend/issues/2339)

##### 已知问题

- testaclgraph.py 在 A2 (910B1) 上使用 "fullcudagraph": True 时失败 [#2182](https://github.com/vllm-project/vllm-ascend/issues/2182)

#### v0.10.0rc1 · 2025.08.07（中文）

##### 亮点

- Disaggregate prefill现已支持V1引擎。您可以尝试使用DeepSeek模型 [#950](https://github.com/vllm-project/vllm-ascend/issues/950) ，并按照此 教程 操作。
- W4A8量化方法现已支持dense和MoE模型。 [#2060](https://github.com/vllm-project/vllm-ascend/issues/2060) [#2172](https://github.com/vllm-project/vllm-ascend/issues/2172)

##### 核心

- Ascend PyTorch适配器(torchnpu)已升级至 2.7.1.dev20250724 。 [#1562](https://github.com/vllm-project/vllm-ascend/issues/1562) 同时CANN已升级至 8.2.RC1 。 [#1653](https://github.com/vllm-project/vllm-ascend/issues/1653) 请记得在您的环境中更新它们，或使用最新镜像。
- vLLM Ascend现已支持Atlas 800I A3，从本版本开始将发布A3的镜像。 [#1582](https://github.com/vllm-project/vllm-ascend/issues/1582)
- V1 现已支持流水线并行。 [#1800](https://github.com/vllm-project/vllm-ascend/issues/1800)
- 前缀缓存功能现已与 Ascend 调度器配合使用。 [#1446](https://github.com/vllm-project/vllm-ascend/issues/1446)
- Torchair 图模式现已支持 tp > 4。 [#1508](https://github.com/vllm-project/vllm-ascend/issues/1508)
- MTP 现已支持 torchair 图模式。 [#2145](https://github.com/vllm-project/vllm-ascend/issues/2145)

##### 其他

- Bug修复：
- 修复了多模态模型（如 Qwen2-audio）与 Aclgraph 的功能性问题。 [#1803](https://github.com/vllm-project/vllm-ascend/issues/1803)
- 修复了外部启动场景下的进程组创建错误。 [#1681](https://github.com/vllm-project/vllm-ascend/issues/1681)
- 修复了引导解码的功能性问题。 [#2022](https://github.com/vllm-project/vllm-ascend/issues/2022)
- 修复了 DP 场景下常见 MoE 模型的精度问题。 [#1856](https://github.com/vllm-project/vllm-ascend/issues/1856)
- 通过大量PR提升了性能：
- 缓存 sin/cos 而非每层计算。 [#1890](https://github.com/vllm-project/vllm-ascend/issues/1890)
- 改进共享专家多流并行。 [#1891](https://github.com/vllm-project/vllm-ascend/issues/1891)
- 实现了 tp 启用时 prefill 阶段 allreduce 和 matmul 的融合。通过设置 VLLMASCENDENABLEMATMULALLREDUCE 为 1 启用此功能。 [#1926](https://github.com/vllm-project/vllm-ascend/issues/1926)
- 通过减少 All2All 通信优化量化 MoE 性能。 [#2195](https://github.com/vllm-project/vllm-ascend/issues/2195)
- 使用多播避免将 decode 请求填充至 prefill 大小。 [#1555](https://github.com/vllm-project/vllm-ascend/issues/1555)
- LoRA 性能已得到提升。 [#1884](https://github.com/vllm-project/vllm-ascend/issues/1884)
- 一批重构 PR 以增强代码架构：
- Torchair 模型运行器重构。 [#2205](https://github.com/vllm-project/vllm-ascend/issues/2205)
- 重构 forwardcontext 和 modelrunnerv1。 [#1979](https://github.com/vllm-project/vllm-ascend/issues/1979)
- 重构 AscendMetaData 注释。 [#1967](https://github.com/vllm-project/vllm-ascend/issues/1967)
- 重构 torchair 工具函数。 [#1892](https://github.com/vllm-project/vllm-ascend/issues/1892)
- 重构 torchair worker。 [#1885](https://github.com/vllm-project/vllm-ascend/issues/1885)
- 注册激活自定义算子而非覆盖 forwardoot。 [#1841](https://github.com/vllm-project/vllm-ascend/issues/1841)
- 参数变更：
- additionalconfig 中的 experttensorparallelsize 现已移除，EP 和 TP 现已与 vLLM 对齐。 [#1681](https://github.com/vllm-project/vllm-ascend/issues/1681)
- 在环境变量中添加 VLLMASCENDMLAPA ，使用此变量启用 deepseek mla decode 的 mla 分页注意力算子。
- 在环境变量中添加 VLLMASCENDENABLEMATMULALLREDUCE ，在张量并行启用时开启 MatmulAllReduce 融合内核。此功能在 A2 上受支持，eager 模式将获得更优性能。
- 在环境变量中添加 VLLMASCENDENABLEMOEALL2ALLSEQ ，是否启用 moe all2all seq，这为基于 alltoall 的扩展提供了基础框架。
- 在此 RFC 之后的一批 PR 使 UT 覆盖率达到了 76.34%： [#1298](https://github.com/vllm-project/vllm-ascend/issues/1298)
- 现已添加中文在线文档。 [#1870](https://github.com/vllm-project/vllm-ascend/issues/1870)

##### 已知问题

- Aclgraph 当前无法与 DP + EP 配合使用，主要差距在于 Aclgraph 捕获图所需的 npu 流数量不足。 [#2229](https://github.com/vllm-project/vllm-ascend/issues/2229)
- 启用多流时，W8A8 动态量化 DeepSeek 存在精度问题。此问题将在下一个版本中修复。 [#2232](https://github.com/vllm-project/vllm-ascend/issues/2232)
- MTP 当前不支持 V1 调度器，将在 Q3 修复。 [#2254](https://github.com/vllm-project/vllm-ascend/issues/2254)
- 当 DP > 1 运行 MTP 时，由于 vLLM 的某些问题，需要禁用指标记录器。 [#2254](https://github.com/vllm-project/vllm-ascend/issues/2254)

#### v0.9.1rc2 · 2025.08.04（中文）

##### 亮点

- 现在支持MOE和密集w4a8量化： [#1320](https://github.com/vllm-project/vllm-ascend/issues/1320) [#1910](https://github.com/vllm-project/vllm-ascend/issues/1910) [#1275](https://github.com/vllm-project/vllm-ascend/issues/1275) [#1480](https://github.com/vllm-project/vllm-ascend/issues/1480)
- 在 [#1943](https://github.com/vllm-project/vllm-ascend/issues/1943) 中支持动态EPLB
- V1引擎的分离式预填充支持与改进，持续开发和稳定分离式预填充功能，包括单机设置的性能增强和错误修复： [#1953](https://github.com/vllm-project/vllm-ascend/issues/1953) [#1612](https://github.com/vllm-project/vllm-ascend/issues/1612) [#1361](https://github.com/vllm-project/vllm-ascend/issues/1361) [#1746](https://github.com/vllm-project/vllm-ascend/issues/1746) [#1552](https://github.com/vllm-project/vllm-ascend/issues/1552) [#1801](https://github.com/vllm-project/vllm-ascend/issues/1801) [#2083](https://github.com/vllm-project/vllm-ascend/issues/2083) [#1989](https://github.com/vllm-project/vllm-ascend/issues/1989)

##### 模型改进

- DeepSeek DBO 支持与改进： [#1285](https://github.com/vllm-project/vllm-ascend/issues/1285) [#1291](https://github.com/vllm-project/vllm-ascend/issues/1291) [#1328](https://github.com/vllm-project/vllm-ascend/issues/1328) [#1420](https://github.com/vllm-project/vllm-ascend/issues/1420) [#1445](https://github.com/vllm-project/vllm-ascend/issues/1445) [#1589](https://github.com/vllm-project/vllm-ascend/issues/1589) [#1759](https://github.com/vllm-project/vllm-ascend/issues/1759) [#1827](https://github.com/vllm-project/vllm-ascend/issues/1827) [#2093](https://github.com/vllm-project/vllm-ascend/issues/2093)
- DeepSeek MTP 改进与问题修复： [#1214](https://github.com/vllm-project/vllm-ascend/issues/1214) [#943](https://github.com/vllm-project/vllm-ascend/issues/943) [#1584](https://github.com/vllm-project/vllm-ascend/issues/1584) [#1473](https://github.com/vllm-project/vllm-ascend/issues/1473) [#1294](https://github.com/vllm-project/vllm-ascend/issues/1294) [#1632](https://github.com/vllm-project/vllm-ascend/issues/1632) [#1694](https://github.com/vllm-project/vllm-ascend/issues/1694) [#1840](https://github.com/vllm-project/vllm-ascend/issues/1840) [#2076](https://github.com/vllm-project/vllm-ascend/issues/2076) [#1990](https://github.com/vllm-project/vllm-ascend/issues/1990) [#2019](https://github.com/vllm-project/vllm-ascend/issues/2019)
- DeepSeek MLA 在 chunked prefill/图模式/多流方面的改进与问题修复： [#1240](https://github.com/vllm-project/vllm-ascend/issues/1240) [#933](https://github.com/vllm-project/vllm-ascend/issues/933) [#1135](https://github.com/vllm-project/vllm-ascend/issues/1135) [#1311](https://github.com/vllm-project/vllm-ascend/issues/1311) [#1750](https://github.com/vllm-project/vllm-ascend/issues/1750) [#1872](https://github.com/vllm-project/vllm-ascend/issues/1872) [#2170](https://github.com/vllm-project/vllm-ascend/issues/2170) [#1551](https://github.com/vllm-project/vllm-ascend/issues/1551)
- Ray：修复使用 ray 时的设备错误，新增 initializecache 并完善告警信息： [#1234](https://github.com/vllm-project/vllm-ascend/issues/1234) [#1501](https://github.com/vllm-project/vllm-ascend/issues/1501)

##### 图模式改进

- 修复 DeepSeek 与 deepseek 在 mc2 中的问题 [#1269](https://github.com/vllm-project/vllm-ascend/issues/1269)
- 修复 torchairgraphbatchsizes 错误 [#1570](https://github.com/vllm-project/vllm-ascend/issues/1570)
- 启用 torchair 图模式下 tp <= 4 的限制 [#1404](https://github.com/vllm-project/vllm-ascend/issues/1404)
- 修复 rope 精度错误 [#1887](https://github.com/vllm-project/vllm-ascend/issues/1887)
- 支持 FusedMoE 中共享专家的多流 [#997](https://github.com/vllm-project/vllm-ascend/issues/997)
- 在 torchair 图模式下为解码过程启用 kvcachenz [#1098](https://github.com/vllm-project/vllm-ascend/issues/1098)
- 修复 torchair 下的 chunked-prefill 情况，以解决 UnboundLocalError: local variable 'decodehsorqc' 问题 [#1378](https://github.com/vllm-project/vllm-ascend/issues/1378)
- 改进 w8a8 动态场景下共享专家多流性能 [#1561](https://github.com/vllm-project/vllm-ascend/issues/1561)
- 修复设置多流时的 moe 错误 [#1882](https://github.com/vllm-project/vllm-ascend/issues/1882)
- 在 EP 情况下将图批次大小向上取整到 tp 大小 [#1610](https://github.com/vllm-project/vllm-ascend/issues/1610)
- 修复启用 DP 时的 torchair 错误 [#1727](https://github.com/vllm-project/vllm-ascend/issues/1727)
- 为 torchairgraphconfig 添加额外检查 [#1675](https://github.com/vllm-project/vllm-ascend/issues/1675)
- 修复 torchair+chunk-prefill 场景下的 rope 错误 [#1693](https://github.com/vllm-project/vllm-ascend/issues/1693)
- 修复 chunkedprefill 为 true 时的 torchairgraph 错误 [#1748](https://github.com/vllm-project/vllm-ascend/issues/1748)
- 改进 prefill 优化以支持 torchair 图模式 [#2090](https://github.com/vllm-project/vllm-ascend/issues/2090)
- 修复 DP 场景下的 rank 设置 [#1247](https://github.com/vllm-project/vllm-ascend/issues/1247)
- 重置所有未使用位置以防止越界，解决 GatherV3 错误 [#1397](https://github.com/vllm-project/vllm-ascend/issues/1397)
- 移除 ModelRunner 中重复的多模态代码 [#1393](https://github.com/vllm-project/vllm-ascend/issues/1393)
- 修复块表形状以解决精度问题 [#1297](https://github.com/vllm-project/vllm-ascend/issues/1297)
- 在有限场景下实现原始全图 [#1503](https://github.com/vllm-project/vllm-ascend/issues/1503)
- 在全图中恢复分页注意力内核以提升性能 [#1677](https://github.com/vllm-project/vllm-ascend/issues/1677)
- 修复极端 --gpu-memory-utilization 场景下的 DeepSeek OOM 问题 [#1829](https://github.com/vllm-project/vllm-ascend/issues/1829)
- 启用 TorchAir 时关闭 aclgraph [#2154](https://github.com/vllm-project/vllm-ascend/issues/2154)

##### 算子改进

- 添加自定义 AscendC 内核 vocabparallelembedding [#796](https://github.com/vllm-project/vllm-ascend/issues/796)
- 修复 rope sin/cos 缓存错误 [#1267](https://github.com/vllm-project/vllm-ascend/issues/1267)
- 重构 AscendFusedMoE ([#1229](https://github.com/vllm-project/vllm-ascend/issues/1229)) [#1264](https://github.com/vllm-project/vllm-ascend/issues/1264)
- 在采样器中使用融合算子 nputopktopp [#1920](https://github.com/vllm-project/vllm-ascend/issues/1920)

##### 核心

- 在 [#2036](https://github.com/vllm-project/vllm-ascend/issues/2036) 中将 CANN 升级至 8.2.RC1
- 在 [#2135](https://github.com/vllm-project/vllm-ascend/issues/2135) 中将 TorchNPU 升级至 2.5.1.post1
- 在 [#2136](https://github.com/vllm-project/vllm-ascend/issues/2136) 中将 python 升级至 3.11
- 在 [#1749](https://github.com/vllm-project/vllm-ascend/issues/1749) 中禁用了 mindieturbo 中的量化
- 在 [#1323](https://github.com/vllm-project/vllm-ascend/issues/1323) 中修复了 v0 投机解码
- 仅在使用 V0 投机解码时直接启用 ACLOPINITMODE=1 ，见 [#1271](https://github.com/vllm-project/vllm-ascend/issues/1271)
- 在 [#1422](https://github.com/vllm-project/vllm-ascend/issues/1422) 中重构了 forwardcontext 和 modelrunnerv1
- 在 [#1423](https://github.com/vllm-project/vllm-ascend/issues/1423) 中修复了采样参数
- 在 [#1409](https://github.com/vllm-project/vllm-ascend/issues/1409) 中新增了在权重中启用 NZ layout 的开关，并为 GMM 启用 NZ
- 在 [#1449](https://github.com/vllm-project/vllm-ascend/issues/1449) [#1554](https://github.com/vllm-project/vllm-ascend/issues/1554) [#1598](https://github.com/vllm-project/vllm-ascend/issues/1598) 中修复了 ascendforwardcontext 中的缺陷
- 在 [#1492](https://github.com/vllm-project/vllm-ascend/issues/1492) 中处理 PrefillCacheHit 状态，修复前缀缓存精度问题
- 在 [#1651](https://github.com/vllm-project/vllm-ascend/issues/1651) 中修复了权重加载错误并新增端到端用例
- 在 [#1614](https://github.com/vllm-project/vllm-ascend/issues/1614) 中优化了 deepseek 中 rope 相关索引选择的次数
- 在 [#1642](https://github.com/vllm-project/vllm-ascend/issues/1642) 中新增了 mc2 mask
- 在 [#1667](https://github.com/vllm-project/vllm-ascend/issues/1667) [#1896](https://github.com/vllm-project/vllm-ascend/issues/1896) [#2003](https://github.com/vllm-project/vllm-ascend/issues/2003) 中修复了静态 EPLB 的 log2phy 条件并改进了单元测试
- 在 [#1703](https://github.com/vllm-project/vllm-ascend/issues/1703) 中为 prefill 新增了 chunk mc2
- 在 [#1711](https://github.com/vllm-project/vllm-ascend/issues/1711) 中修复了 mc2 op GroupCoordinator 的缺陷
- 在 [#1721](https://github.com/vllm-project/vllm-ascend/issues/1721) 中修复了无法识别实际量化类型的问题
- 在 [#1755](https://github.com/vllm-project/vllm-ascend/issues/1755) 中修复了 tpsize == 1 时的 DeepSeek 缺陷
- 在 [#1691](https://github.com/vllm-project/vllm-ascend/issues/1691) 中新增了对 prefill 节点中无延迟 block 的支持
- 在 [#1547](https://github.com/vllm-project/vllm-ascend/issues/1547) 中针对非量化 RL 训练优化了 MoE alltoallv 通信，并使 alltoallv 支持 dpo
- 在 [#1822](https://github.com/vllm-project/vllm-ascend/issues/1822) 中适配了 dispatchV2 接口
- 在 [#1807](https://github.com/vllm-project/vllm-ascend/issues/1807) 中修复了长输出场景下分离式 prefill 挂起的问题
- 在 [#1859](https://github.com/vllm-project/vllm-ascend/issues/1859) 中修复了 engine v0 下的 flashcommv1 问题
- 修复了某些情况下 epgroup 不等于 worldsize 的问题，见 [#1862](https://github.com/vllm-project/vllm-ascend/issues/1862) 。
- 在 [#1808](https://github.com/vllm-project/vllm-ascend/issues/1808) 中修复了 wheel 的 glibc 版本不兼容问题。
- 在 [#1831](https://github.com/vllm-project/vllm-ascend/issues/1831) 中修复了 mc2 进程组，解决了 self.cpugroup 为 None 的问题。
- 在 [#1904](https://github.com/vllm-project/vllm-ascend/issues/1904) 中将 vllm 版本固定为 v0.9.1，使 mypy 检查通过。
- 在 [#1902](https://github.com/vllm-project/vllm-ascend/issues/1902) 中为 moe 应用 npumoegatingtopksoftmax 以提升性能。
- 在 [#1919](https://github.com/vllm-project/vllm-ascend/issues/1919) 中修复了 engine v0 下 pathdecorator 的缺陷。
- 在 [#1644](https://github.com/vllm-project/vllm-ascend/issues/1644) 中避免了在分离式 prefill 场景下执行 cpu allreduce。
- 在 [#1916](https://github.com/vllm-project/vllm-ascend/issues/1916) 中于 decode MoE 中新增了 super kernel
- 在 [#1802](https://github.com/vllm-project/vllm-ascend/issues/1802) 中进行了 [Prefill 性能] 并行策略优化（以显存换速度）。
- 在 [#2016](https://github.com/vllm-project/vllm-ascend/issues/2016) 中移除了 sharedexperts.downproj 中不必要的 reduceresults 访问。
- 在 [#2002](https://github.com/vllm-project/vllm-ascend/issues/2002) 中使用向量化优化了贪心拒绝采样器。
- 在 [#1936](https://github.com/vllm-project/vllm-ascend/issues/1936) 中实现了多个 P 与 D 在单台机器上运行。
- 在 [#2075](https://github.com/vllm-project/vllm-ascend/issues/2075) 中修复了 tp > 1 且启用 multistreammoe 时 deepseek 模型共享专家与路由专家之间的 shape 冲突。
- 新增了 CPU 绑核支持 [#2031](https://github.com/vllm-project/vllm-ascend/issues/2031) 。
- 在 [#2129](https://github.com/vllm-project/vllm-ascend/issues/2129) 中新增了 withprefill cpu allreduce 以处理 D 节点重计算。
- 在 [#2038](https://github.com/vllm-project/vllm-ascend/issues/2038) 中新增了 D2H 与 initRoutingQuantV2 以提升 prefill 性能。

##### 文档

- 提供执行耗时 profiling 的端到端指南 [#1113](https://github.com/vllm-project/vllm-ascend/issues/1113)
- 为 CANN 软件包下载 url 添加 Referer 请求头。 [#1192](https://github.com/vllm-project/vllm-ascend/issues/1192)
- 新增重装说明文档 [#1370](https://github.com/vllm-project/vllm-ascend/issues/1370)
- 更新分离式 prefill README [#1379](https://github.com/vllm-project/vllm-ascend/issues/1379)
- 支持 kv cache register 风格的分离式 prefill [#1296](https://github.com/vllm-project/vllm-ascend/issues/1296)
- 在 [#1965](https://github.com/vllm-project/vllm-ascend/issues/1965) 中修复了 examples/disaggregateprefillv1/README.md 中的错误和不规范之处

##### 已知问题

- 对于启用了 fullcudagraphenable 的特定硬件类型，尚不支持完整的图模式。 [#2182](https://github.com/vllm-project/vllm-ascend/issues/2182)
- 正如 v0.9.1rc1 发行说明所述，Atlas 300I 系列支持未包含在 v0.9.1 正式版本中。该限制已在 v0.9.2rc1 中解除，同时性能得到提升并支持 W8A8 量化。

#### v0.9.2rc1 · 2025.07.11（中文）

##### 亮点

- 提升了 Atlas 300I 系列上的性能。 [#1591](https://github.com/vllm-project/vllm-ascend/issues/1591)

##### 核心

- Ascend PyTorch 适配器 (torchnpu) 已升级至 2.5.1.post1.dev20250619 。请记得在您的环境中更新它。 [#1347](https://github.com/vllm-project/vllm-ascend/issues/1347)
- 使用 aclgraph 模式时，GatherV3 错误已修复。 [#1416](https://github.com/vllm-project/vllm-ascend/issues/1416)
- W8A8 量化现在可以在 Atlas 300I 系列上工作。 [#1560](https://github.com/vllm-project/vllm-ascend/issues/1560)
- 修复了部署具有并行参数的模型时的精度问题。 [#1678](https://github.com/vllm-project/vllm-ascend/issues/1678)
- 预构建的 wheel 包现在需要较低版本的 glibc。用户可以直接通过 pip install vllm-ascend 使用它。 [#1582](https://github.com/vllm-project/vllm-ascend/issues/1582)

##### 其他

- 官方文档已更新，以提供更好的阅读体验。例如，添加了更多部署教程，更新了用户/开发者文档。更多指南即将推出。
- 新增环境变量 VLLMASCENDENABLETOPKTOPPOPTIMIZATION 以提升 topk-topp 采样的性能。默认值为 0，我们未来会考虑默认启用它。 [#1732](https://github.com/vllm-project/vllm-ascend/issues/1732)
- 修复了数据并行场景下的一批错误。 [#1273](https://github.com/vllm-project/vllm-ascend/issues/1273) [#1322](https://github.com/vllm-project/vllm-ascend/issues/1322) [#1275](https://github.com/vllm-project/vllm-ascend/issues/1275) [#1478](https://github.com/vllm-project/vllm-ascend/issues/1478)
- DeepSeek 性能已得到提升。 [#1194](https://github.com/vllm-project/vllm-ascend/issues/1194) [#1395](https://github.com/vllm-project/vllm-ascend/issues/1395) [#1380](https://github.com/vllm-project/vllm-ascend/issues/1380)
- Ascend 调度器现在可以与前缀缓存一起工作。 [#1446](https://github.com/vllm-project/vllm-ascend/issues/1446)
- DeepSeek 现在可以与前缀缓存一起工作。 [#1498](https://github.com/vllm-project/vllm-ascend/issues/1498)
- 支持 prompt logprobs 以恢复 V1 中的 ceval 精度。 [#1483](https://github.com/vllm-project/vllm-ascend/issues/1483)

##### 已知问题

- 流水线并行无法与 ray 和图模式一起工作： 问题 [#1751](https://github.com/vllm-project/vllm-ascend/issues/1751) 、 问题 [#1754](https://github.com/vllm-project/vllm-ascend/issues/1754)

#### v0.9.1rc1 · 2025.06.22（中文）

##### 实验性

- 支持 EAGLE-3 用于推测解码。 [#1032](https://github.com/vllm-project/vllm-ascend/issues/1032)

##### 核心

- Ascend PyTorch 适配器 (torchnpu) 已升级至 2.5.1.post1.dev20250528 。请记得在您的环境中更新它。 [#1235](https://github.com/vllm-project/vllm-ascend/issues/1235)
- 支持 Atlas 300I 系列容器镜像。您可以从 quay.io 获取。
- 修复了逐 token 填充机制，使多卡图模式能够工作。 [#1300](https://github.com/vllm-project/vllm-ascend/issues/1300)
- 将 vLLM 升级至 0.9.1。 [#1165](https://github.com/vllm-project/vllm-ascend/issues/1165)

##### 其他改进

- 初步支持 MLA 的 Chunked Prefill。 [#1172](https://github.com/vllm-project/vllm-ascend/issues/1172)
- 新增了使用 ETP 运行 DeepSeek 的最佳实践示例。 [#1101](https://github.com/vllm-project/vllm-ascend/issues/1101)
- 使用 TorchAir 图对 DeepSeek 进行了性能改进。 [#1098](https://github.com/vllm-project/vllm-ascend/issues/1098) , [#1131](https://github.com/vllm-project/vllm-ascend/issues/1131)
- 支持使用 AscendScheduler 的推测解码功能。 [#943](https://github.com/vllm-project/vllm-ascend/issues/943)
- 提升 VocabParallelEmbedding 自定义算子的性能。该功能将在下一个版本中启用。 [#796](https://github.com/vllm-project/vllm-ascend/issues/796)
- 修复了在 Ray 上运行 vLLM Ascend 时的设备发现和设置错误。 [#884](https://github.com/vllm-project/vllm-ascend/issues/884)
- 带有 MC2 （合并计算与通信）的 DeepSeek 现在可以正常工作。 [#1268](https://github.com/vllm-project/vllm-ascend/issues/1268)
- 修复了静态 EPLB 功能中的 log2phy NoneType 错误。 [#1186](https://github.com/vllm-project/vllm-ascend/issues/1186)
- 改进了启用 DBO 的 DeepSeek 的性能。 [#997](https://github.com/vllm-project/vllm-ascend/issues/997) , [#1135](https://github.com/vllm-project/vllm-ascend/issues/1135)
- 重构 AscendFusedMoE。 [#1229](https://github.com/vllm-project/vllm-ascend/issues/1229)
- 新增单元测试框架。 [#1201](https://github.com/vllm-project/vllm-ascend/issues/1201)

##### 已知问题

- 在某些情况下，当启用 aclgraph 时，vLLM 进程可能会因 GatherV3 错误而崩溃。我们正在处理此问题，并将在下一个版本中修复。 [#1038](https://github.com/vllm-project/vllm-ascend/issues/1038)
- 前缀缓存功能在启用 Ascend Scheduler 但未启用分块预填充时无法正常工作。此问题将在下一个版本中修复。 [#1350](https://github.com/vllm-project/vllm-ascend/issues/1350)

#### v0.9.0rc1 · 2025.06.09（中文）

##### 亮点

- DeepSeek 现在支持图模式。请参考 官方文档 进行尝试。 [#789](https://github.com/vllm-project/vllm-ascend/issues/789)
- Qwen 系列模型现在支持图模式。在 V1 引擎下默认启用。请注意，在此版本中，只有 Qwen 系列模型经过了图模式的充分测试。我们将在下一个版本中使其稳定并通用化。如果遇到任何问题，请随时在 GitHub 上提交 issue，并暂时通过初始化模型时设置 enforceeager=True 回退到 eager 模式。

##### 核心

- 多步调度器（multi-step scheduler）的性能已得到提升。感谢招商银行的贡献。 [#814](https://github.com/vllm-project/vllm-ascend/issues/814)
- V1 Engine 现已支持 LoRA、Multi-LoRA 和动态 Serving。感谢招商银行的贡献。 [#893](https://github.com/vllm-project/vllm-ascend/issues/893)
- Prefix cache 和 chunked prefill 特性现已可用 [#782](https://github.com/vllm-project/vllm-ascend/issues/782) [#844](https://github.com/vllm-project/vllm-ascend/issues/844)
- Spec decode 和 MTP 特性现已支持 V1 Engine。 [#874](https://github.com/vllm-project/vllm-ascend/issues/874) [#890](https://github.com/vllm-project/vllm-ascend/issues/890)
- DP 特性现已支持 DeepSeek。 [#1012](https://github.com/vllm-project/vllm-ascend/issues/1012)
- Input embedding 特性现已支持 V0 Engine。 [#916](https://github.com/vllm-project/vllm-ascend/issues/916)
- Sleep mode（休眠模式）特性现已支持 V1 Engine。 [#1084](https://github.com/vllm-project/vllm-ascend/issues/1084)

##### 模型

- 新增了一种名为双批次重叠（DBO）的新型 DeepSeek 模型。请设置 VLLMASCENDENABLEDBO=1 以使用它。 [#941](https://github.com/vllm-project/vllm-ascend/issues/941)

##### 其他

- 在线推理现已支持昇腾量化。 [#877](https://github.com/vllm-project/vllm-ascend/issues/877)
- 修复了图模式和MoE模型的一批错误。 [#773](https://github.com/vllm-project/vllm-ascend/issues/773) [#771](https://github.com/vllm-project/vllm-ascend/issues/771) [#774](https://github.com/vllm-project/vllm-ascend/issues/774) [#816](https://github.com/vllm-project/vllm-ascend/issues/816) [#817](https://github.com/vllm-project/vllm-ascend/issues/817) [#819](https://github.com/vllm-project/vllm-ascend/issues/819) [#912](https://github.com/vllm-project/vllm-ascend/issues/912) [#897](https://github.com/vllm-project/vllm-ascend/issues/897) [#961](https://github.com/vllm-project/vllm-ascend/issues/961) [#958](https://github.com/vllm-project/vllm-ascend/issues/958) [#913](https://github.com/vllm-project/vllm-ascend/issues/913) [#905](https://github.com/vllm-project/vllm-ascend/issues/905)
- 合并了一批性能优化PR。 [#784](https://github.com/vllm-project/vllm-ascend/issues/784) [#803](https://github.com/vllm-project/vllm-ascend/issues/803) [#966](https://github.com/vllm-project/vllm-ascend/issues/966) [#839](https://github.com/vllm-project/vllm-ascend/issues/839) [#970](https://github.com/vllm-project/vllm-ascend/issues/970) [#947](https://github.com/vllm-project/vllm-ascend/issues/947) [#987](https://github.com/vllm-project/vllm-ascend/issues/987) [#1085](https://github.com/vllm-project/vllm-ascend/issues/1085)
- 从本版本开始，也将发布二进制wheel包。 [#775](https://github.com/vllm-project/vllm-ascend/issues/775)
- 贡献者文档站点已 添加 。

##### 已知问题

- 在某些情况下，启用aclgraph可能导致vLLM进程崩溃。我们正在处理此问题，并将在下一个版本中修复。
- 本版本不支持多节点数据并行。这是vllm的一个已知问题，已在主分支上修复。 [#18981](https://github.com/vllm-project/vllm-ascend/issues/18981)

#### v0.7.3.post1 · 2025.05.29（中文）

##### 亮点

- 新增了一份性能指南。该指南旨在帮助用户在系统层面提升 vllm-ascend 的性能，涵盖操作系统配置、库优化、部署指南等内容。 [#878](https://github.com/vllm-project/vllm-ascend/issues/878) 文档链接

##### 错误修复

- 用户现在可以从在线权重启动模型，例如直接从 huggingface 或 modelscope 加载 [#858](https://github.com/vllm-project/vllm-ascend/issues/858) [#918](https://github.com/vllm-project/vllm-ascend/issues/918)
- 已清理无意义的日志信息 UserWorkspaceSize0 。 [#911](https://github.com/vllm-project/vllm-ascend/issues/911)
- Failed to import vllmascendC 的日志级别已从 error 改为 warning 。 [#956](https://github.com/vllm-project/vllm-ascend/issues/956)
- DeepSeek MLA 现已在 V1 Engine 中支持 chunked prefill。请注意，0.7.3 中的 V1 engine 仅为实验性质，仅供测试使用。 [#849](https://github.com/vllm-project/vllm-ascend/issues/849) [#936](https://github.com/vllm-project/vllm-ascend/issues/936)

##### 文档

- 添加说明，明确只有"modelscope<1.23.0"与0.7.3版本兼容。 [#954](https://github.com/vllm-project/vllm-ascend/issues/954)

#### v0.7.3 · 2025.05.08（中文）

##### 亮点

- 此版本包含之前所有候选版本（ v0.7.1rc1 、 v0.7.3rc1 、 v0.7.3rc2 ）中引入的所有功能。所有功能均已充分测试和验证。请访问官方文档查看详细的 功能 和 模型 支持矩阵。
- 将CANN升级至8.1.RC1以启用分块预填充和自动前缀缓存功能。您现在可以启用这些功能。
- 将PyTorch升级至2.5.1。vLLM Ascend不再依赖TorchNPU的开发版本。现在用户无需手动安装TorchNPU，2.5.1版本的TorchNPU将自动安装。 [#662](https://github.com/vllm-project/vllm-ascend/issues/662)

##### 核心

- 现已支持 LoRA、Multi-LoRA 和动态 Serving。性能将在下个版本中得到提升。请参阅官方文档以获取更多使用信息。感谢招商银行的贡献。 [#700](https://github.com/vllm-project/vllm-ascend/issues/700)

##### 模型

- 提升了 applypenalties 和 topKtopP 算子的性能。 [#525](https://github.com/vllm-project/vllm-ascend/issues/525)

##### 其他

- 修复了可能导致CPU内存泄漏的问题。 [#691](https://github.com/vllm-project/vllm-ascend/issues/691) [#712](https://github.com/vllm-project/vllm-ascend/issues/712)
- 新增环境变量 SOCVERSION 。如果在启用自定义算子时构建遇到soc检测错误，请将 SOCVERSION 设置为合适的值。 [#606](https://github.com/vllm-project/vllm-ascend/issues/606)
- 支持带有 v0.7.3-openeuler 标签的 openEuler 容器镜像。 [#665](https://github.com/vllm-project/vllm-ascend/issues/665)
- 前缀缓存功能现在可在 V1 引擎上运行。 [#559](https://github.com/vllm-project/vllm-ascend/issues/559)

#### v0.8.5rc1 · 2025.05.06（中文）

##### 亮点

- 将 CANN 版本升级至 8.1.RC1，以在启用 V1 时支持 chunked prefill 和自动前缀缓存（ --enableprefixcaching ） [#747](https://github.com/vllm-project/vllm-ascend/issues/747)

##### 核心

- 将 vLLM 升级到 0.8.5.post1 [#715](https://github.com/vllm-project/vllm-ascend/issues/715)
- 修复 profilerun 期间 CustomDeepseekV2MoE.forward 中的提前返回问题 [#682](https://github.com/vllm-project/vllm-ascend/issues/682)
- 适配 modelslim 生成的新量化模型 [#719](https://github.com/vllm-project/vllm-ascend/issues/719)
- 基于 llmdatadist 初步支持 P2P Disaggregated Prefill [#694](https://github.com/vllm-project/vllm-ascend/issues/694)
- 使用 /vllm-workspace 作为代码路径并在容器镜像中包含 .git ，以修复在 /workspace 下启动 vllm 时的问题 [#726](https://github.com/vllm-project/vllm-ascend/issues/726)
- 修复 setup.py 中 PYTHONINCLUDEPATH 的拼写错误 [#762](https://github.com/vllm-project/vllm-ascend/issues/762)

##### 其他

- 添加 Qwen3-0.6B 测试 [#717](https://github.com/vllm-project/vllm-ascend/issues/717)
- 添加 nightly CI [#668](https://github.com/vllm-project/vllm-ascend/issues/668)
- 添加精度测试报告 [#542](https://github.com/vllm-project/vllm-ascend/issues/542)

#### v0.8.4rc2 · 2025.04.29（中文）

##### 亮点

- 现已支持昇腾 W8A8 量化方法。请参考 官方文档 中的示例。欢迎提供任何 反馈 。 [#580](https://github.com/vllm-project/vllm-ascend/issues/580)

##### 核心

- ACLGraph功能现已支持V1引擎。由于该功能依赖CANN 8.1版本，默认情况下处于禁用状态。我们将在下一个版本中默认启用它。 [#426](https://github.com/vllm-project/vllm-ascend/issues/426)
- 将PyTorch升级至2.5.1。vLLM Ascend不再依赖TorchNPU的开发版本。现在用户无需手动安装TorchNPU，2.5.1版本的TorchNPU将自动安装。 [#661](https://github.com/vllm-project/vllm-ascend/issues/661)

##### 其他

- MiniCPM 模型现已可用。 [#645](https://github.com/vllm-project/vllm-ascend/issues/645)
- 支持带有 v0.8.4-openeuler 标签的 openEuler 容器镜像，并且对于 openEuler OS，自定义算子构建默认启用。 [#689](https://github.com/vllm-project/vllm-ascend/issues/689)
- 修复 ModuleNotFoundError 错误，使 Lora 能够正常工作 [#600](https://github.com/vllm-project/vllm-ascend/issues/600)
- 添加“使用 EvalScope 评估”文档 [#611](https://github.com/vllm-project/vllm-ascend/issues/611)
- 添加 VLLMVERSION 环境变量，使 vLLM 版本可配置，以帮助开发者在本地手动修改 vLLM 代码时设置正确的 vLLM 版本。 [#651](https://github.com/vllm-project/vllm-ascend/issues/651)

#### v0.8.4rc1 · 2025.04.18（中文）

##### 亮点

- 本版本包含了对 vLLM V1 engine 的实验性支持。您可以访问 官方指南 了解更多详情。默认情况下，如果 V1 无法正常工作，vLLM 会回退到 V0，如果您希望强制使用 V1，请设置环境变量 VLLMUSEV1=1 。
- 现已支持 LoRA、Multi-LoRA 和动态 Serving。性能将在下个版本中得到提升。请参阅 官方文档 以获取更多使用信息。感谢招商银行的贡献。 [#521](https://github.com/vllm-project/vllm-ascend/issues/521) 。
- 现已支持 Sleep Mode（休眠模式）特性。目前它仅在 V0 engine 上可用。对 V1 engine 的支持即将推出。 [#513](https://github.com/vllm-project/vllm-ascend/issues/513)

##### 核心

- 为V1引擎添加了Ascend调度器。该调度器与Ascend硬件具有更好的亲和性。未来将添加更多调度策略。 [#543](https://github.com/vllm-project/vllm-ascend/issues/543)
- 支持分离式预填充功能。目前仅支持1P1D模式。NPND正在由vllm团队设计。vllm-ascend将在vLLM就绪后支持该功能。请按照 官方指南 使用。 [#432](https://github.com/vllm-project/vllm-ascend/issues/432)
- 推测解码功能现已可用。目前仅支持V0引擎，V1引擎支持即将推出。 [#500](https://github.com/vllm-project/vllm-ascend/issues/500)
- V1引擎现已支持结构化输出功能。目前仅支持xgrammar后端，使用guidance后端可能会遇到一些错误。 [#555](https://github.com/vllm-project/vllm-ascend/issues/555)

##### 其他

- 新增了一个通信器 pyhccl 。它用于直接调用 CANN HCCL 库，而不是使用 torch.distributed 。下一个版本将补充更多用法 [#503](https://github.com/vllm-project/vllm-ascend/issues/503)
- 自定义算子构建默认启用。从源码构建 vllm-ascend 前，应先安装 gcc 、 cmake 等软件包。如果不需要，可设置 COMPILECUSTOMKERNELS=0 环境变量来禁用编译。 [#466](https://github.com/vllm-project/vllm-ascend/issues/466)
- 自定义算子 rotary embedding 现已默认启用，以提升性能。 [#555](https://github.com/vllm-project/vllm-ascend/issues/555)

#### v0.7.3rc2 · 2025.03.29（中文）

##### 亮点

- 新增昇腾自定义算子（Custom Ops）框架。开发者现在可以使用 AscendC 编写自定义算子，并新增了示例算子 rotaryembedding 。更多教程即将推出。安装 vllm-ascend 时自定义算子编译默认关闭，设置 COMPILECUSTOMKERNELS=1 即可启用。 [#371](https://github.com/vllm-project/vllm-ascend/issues/371)
- 本版本已基本支持 V1 引擎，完整支持将在 0.8.X 版本中完成。如果您在使用 V1 引擎时遇到任何问题或有任何需求，请通过 该 issue 告知我们。 [#376](https://github.com/vllm-project/vllm-ascend/issues/376)
- Prefix cache（前缀缓存）功能现已可用，设置 enableprefixcaching=True 即可启用。 [#282](https://github.com/vllm-project/vllm-ascend/issues/282)

##### 核心

- 升级torchnpu版本至dev20250320.3，以提高精度并修复 !!! 输出问题。 [#406](https://github.com/vllm-project/vllm-ascend/issues/406)

##### 其他

- 修复了一个错误，确保多步调度器功能正常工作。 [#349](https://github.com/vllm-project/vllm-ascend/issues/349)
- 修复了一个错误，使前缀缓存功能能够以正确的精度工作。 [#424](https://github.com/vllm-project/vllm-ascend/issues/424)

#### v0.7.3rc1 · 2025.03.14（中文）

##### 亮点

- 支持推测解码功能。 [#252](https://github.com/vllm-project/vllm-ascend/issues/252)
- 支持多步调度器功能。 [#300](https://github.com/vllm-project/vllm-ascend/issues/300)

##### 核心

- 将 torchnpu 版本升级至 dev20250308.3，以提升 exponential 的精度
- 新增对池化（pooling）模型的初步支持。基于 BERT 的模型（例如 BAAI/bge-base-en-v1.5 和 BAAI/bge-reranker-v2-m3 ）现在可以正常工作。 [#229](https://github.com/vllm-project/vllm-ascend/issues/229)

##### 模型

- 现已支持MiniCPM。 [#164](https://github.com/vllm-project/vllm-ascend/issues/164)

##### 其他

- [文档] 新增了更多模型教程，包括 DeepSeek、QwQ、Qwen 和 Qwen 2.5VL。详情请参阅 官方文档
- 在 vLLM v0.7.3 上固定 modelscope<1.23.0 以解决： vLLM PR [#13807](https://github.com/vllm-project/vllm-ascend/issues/13807)

##### 已知问题

- 在 某些情况下 ，尤其是当输入/输出非常长时，输出的精度可能不正确。我们正在处理该问题，将在下一个版本中修复。
- 减少了模型输出中的乱码。但如果您仍然遇到该问题，请尝试更改生成配置值（例如 temperature ）后重试。下面还有一个已知问题。欢迎提供任何 反馈 。 [#277](https://github.com/vllm-project/vllm-ascend/issues/277)

#### v0.7.1rc1 · 2025.02.19（中文）

##### 亮点

- 初步支持vLLM上的Ascend NPU。 #3
- 现已支持DeepSeek。 #88 #68

##### 核心

- 添加了Ascend量化配置选项，具体实现即将推出。 #7 #73
- 添加siluandmul和rope算子，并将混合算子添加到注意力层。 #18

##### 其他

- [CI] 启用Ascend CI以主动监控并提升vLLM在Ascend上的质量。 #3
- [Docker] 添加vllm-ascend容器镜像 #64
- [文档] 添加 在线文档 #55

##### 已知问题

- 本版本依赖尚未发布的 torchnpu 版本，该版本已预装在官方容器镜像中。如果您使用非容器环境，请参考 安装指南 手动安装。
- 运行 vllm-ascend 时会出现类似 No platform detected, vLLM is running on UnspecifiedPlatform 或 Failed to import from vllm.C with ModuleNotFoundError("No module named 'vllm.C'") 的日志。实际上它不会影响任何功能和性能，您可以直接忽略。该问题已在此 PR 中修复，并将很快包含在 v0.7.3 中。
- 运行 vllm-ascend 时会出现类似 # CPU blocks: 35064, # CPU blocks: 2730 的日志，此处本应显示为 # NPU blocks: 。实际上它不会影响任何功能和性能，您可以直接忽略。该问题已在此 PR 中修复，并将很快包含在 v0.7.3 中。
