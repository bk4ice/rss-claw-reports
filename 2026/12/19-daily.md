# 岛屿日报 · 2026-12-19｜GPT-Live全双工、AI数学突破与安全治理

## 今日概览

2026年12月，AI行业进入**全双工交互**与**自主科研**新阶段。**OpenAI**发布GPT-Live-1.2，**Meta**开源Muse Glimmer 1.5，多模态能力大幅提升。*在科研领域*，AI自主解决数学难题并引发范式转变。同时，**欧盟**警告递归自我改进风险，**FTC**对Google开出10亿美元罚单，安全治理与算力优化成为核心议题。

**值得关注的要点：**

- **OpenAI**发布GPT-Live-1.2，支持全双工视频交互
- **Meta**开源Muse Glimmer 1.5，30B参数本地高效运行
- **Anthropic**限制Claude用于LLM预训练，防范能力失控
- **FTC**裁定Google支付10亿美元，解决儿童隐私违规
- **Epoch AI**研究揭示中美模型间存在蒸馏证据
- **Storm-3358**利用AI Agent篡改银行支付系统，涉案百万美元

## 今日统计

**文章处理**：总抓取 418 篇 → 审核拦截 0 篇 → 进入报告 200 篇 → 实际引用 50 篇（引用率 25.0%）

**信息源**：共 25 个源参与，贡献最多：IT之家（87篇）、Dev.to（26篇）、Hacker News AI（18篇）、Hacker News 首页（13篇）、The Hacker News（9篇）

**分类分布**：clustered（3）

**时间跨度**：12-08 22:20 — 12-19 20:01（北京时间）

**事件聚类**：检测到 174 个独立事件

---

## AI 前沿应用与智能体生态

### 1. 中国石油发布能源化工具身智能大脑

![中国石油发布能源化工具身智能大脑](https://img.ithome.com/newsuploadfiles/2026/12/5ce52335-e433-4737-a6db-a1102be96385.png)

中国石油数智研究院联合晨昏线科技发布面向能源化工行业的具身智能大脑。该系统采用“开源基模+行业知识增强”路线，引入目标因果世界模型（GCWM），在无人实验室验证中实现样品瓶识别准确率98%、放置准确率99%。未来将融合昆仑大模型，向油气生产及设备巡检等场景迁移，推动工业具身智能落地。

**重点**：工业具身智能闭环验证，识别准确率超98%

**来源**：[IT之家](https://www.ithome.com/1/044/013.htm)

### 2. 开源项目挑战Skydive：实时视觉操控之争

一个约30MB的Go语言开源项目作为OpenAI Skydive的清洁室替代品引发关注。核心争议在于视觉操控（低延迟视频流）与语义接口（MCP/Accessibility Tree）的技术路线选择。评论指出Skydive依赖Terra模型实现亚秒级响应，传统截图式LLM难以复现。此外，全屏持续上传带来的隐私担忧及硬件兼容性问题也成为社区讨论焦点。

**重点**：视觉操控vs语义接口，实时速度是关键

**来源**：[极客洞察](https://newshacker.me/story?id=50947359)

### 3. Codex Cloud与Claude Code Cloud云端代理对比

![Codex Cloud与Claude Code Cloud云端代理对比](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fiaizoi9ekjl8q6vvlpam.png)

Dev.to文章对比了OpenAI Codex Cloud与Anthropic Claude Code Cloud两款云端编码代理。两者均支持在托管VM中执行任务并返回分支，但Codex支持GitLab和Tailscale VPN，Claude Code则支持GitHub Enterprise Server且入口更多。文章指出两者均缺乏团队任务所有权追踪功能，并推荐Sharkly作为补充工具，用于统一管理跨平台代理任务、状态及审批流程。

**重点**：云端编码代理功能差异与团队管理缺口

**来源**：[Dev.to](https://dev.to/rihpig/codex-cloud-vs-claude-code-cloud-bigyo-eoddeon-keulraudeu-koding-eijeonteureul-seontaeghaeya-halgga-5fcj)

### 4. Neon Brass：LLM通过工具调用玩RTS游戏

![Neon Brass：LLM通过工具调用玩RTS游戏](https://github.com/statechangelabs/neon-brass/raw/main/docs/screens/readme/match.gif)

开源项目Neon Brass是一款蒸汽朋克风格1v1即时战略游戏，支持人类、脚本机器人和LLM智能体通过工具调用对战。该项目旨在测试语言模型在实时环境下的决策能力，提供统一动作空间。利用Halo框架对Gemma 4 E2B进行后训练后，模型在决策评估中显著优于基线，并在部分对局中击败脚本机器人，展示了LLM在复杂实时场景中的应用潜力。

**重点**：LLM实时决策能力在RTS游戏中的实证

**来源**：[Hacker News Show HN](https://github.com/statechangelabs/neon-brass)

### 5. Raycast Agents：Mac端AI编码与工作助手

Raycast Agents在Product Hunt发布，是一款面向Mac用户的AI智能体应用。该产品旨在帮助用户进行编码和完成工作任务，主要面向开发者及寻求提升工作效率的用户。作为Raycast生态的延伸，它试图将AI能力更深度地集成到日常开发流程中，提供便捷的智能辅助体验。

**重点**：Mac端AI智能体，聚焦编码与工作效率

**来源**：[Product Hunt](https://www.producthunt.com/products/raycast)

## AI 前沿模型发布与多模态交互

### 6. OpenAI 发布 GPT-Live-1.2 全双工视频模型

![OpenAI 发布 GPT-Live-1.2 全双工视频模型](https://images.ctfassets.net/kftzwdyauwt9/33PMzwxcS4kNQxyaUA4jJD/076ee1da8158351851dbe8fa017a4fa4/full-duplex-video-native-poster.svg?w=640&q=50)

OpenAI 推出 GPT-Live-1.2，原生支持全双工视频，实现同时听、说、看的多模态交互。该模型成为 Plus 至 Enterprise 用户的默认语音模型，支持 iOS/Android 实时视频及屏幕共享，并新增 15 种语音。API 同步开放，旨在对标 Gemini Live，为实时指导、翻译等场景提供视觉上下文支持。

**重点**：原生全双工视频交互，多模态能力重大升级

**来源**：[OpenAI 博客](https://openai.com/index/introducing-gpt-live-1-2) · [Hacker News 首页](https://openai.com/index/introducing-gpt-live-1-2/) · [IT之家](https://www.ithome.com/1/044/346.htm) · [TechCrunch](https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/)

### 7. 谷歌 Gemini Helium 主打高并发与低成本

![谷歌 Gemini Helium 主打高并发与低成本](https://img.ithome.com/newsuploadfiles/2026/12/30ac6b80-1443-4ba0-87ae-4f0c7b6e163c.png)

谷歌发布 Gemini Helium，针对高负载及并行子智能体优化。相比 Hydrogen，其输出 Token 减少 40% 以上，编码成本降低 20%-30%，速度提升 2 倍。模型支持 100 万 Token 上下文，定价为输入 $1.50/百万 Token，已上线 Gemini API 及 Google AI Studio，成为智能体默认模型。

**重点**：速度翻倍成本降三成，企业级智能体首选

**来源**：[IT之家](https://www.ithome.com/1/044/345.htm) · [Google DeepMind](https://deepmind.google/blog/introducing-gemini-helium/) · [Hacker News 首页](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [IT之家](https://www.ithome.com/1/044/395.htm)

### 8. Meta Muse Glimmer 1.5 开源多模态模型

![Meta Muse Glimmer 1.5 开源多模态模型](https://dev.meta.ai/media/1461?dpl=dpl_HKu3qQaHi5YihdLoLbDfXpStU6WU)

Meta 发布 30B 参数的 Muse Glimmer 1.5，采用 Apache 2.0 协议，支持 1M 上下文及图像视频输入。量化后仅占 22 GiB 内存，可在消费级 GPU 或 32GB RAM 设备上本地运行。独立评测显示其智能指数跃升至 31 分，在 40B 以下开源模型中领先，适合依赖工具链的本地开发场景。

**重点**：22GiB 本地运行，开源多模态性能新标杆

**来源**：[Dev.to](https://dev.to/paullovelace/meta-muse-glimmer-15-is-live-30b-open-model-1m-context-and-the-22-gib-local-math-4cgp) · [Hacker News 首页](https://dev.meta.ai/models/muse-glimmer) · [Hacker News 首页](https://research.meta.ai/blog/muse-glimmer-1-5)

## AI前沿动态：模型发布、算力优化与科研范式转变

### 9. Epoch AI研究揭示中美模型间存在蒸馏证据

![Epoch AI研究揭示中美模型间存在蒸馏证据](https://epoch.ai/assets/images/posts/2026/evidence-of-distillation/figure-16.png)

Epoch AI发布研究，通过训练小型模拟语言模型预测不同AI模型的输出，衡量模型间相似度以检测蒸馏现象。研究发现，大多数实验室的模型与其自身前代最相似，但部分中国模型（如Kimi K3和GLM-5.3）与美国前沿模型（特别是Claude Fable 5）表现出异常高的相似度，暗示可能存在蒸馏。该研究为AI行业关于模型能力转移的争议提供了数据支持，并指出蒸馏可能加速AI进步并影响国家安全。

**重点**：数据支持模型蒸馏争议，影响国家安全评估

**来源**：[Hacker News AI](https://epoch.ai/publications/evidence-of-distillation)

### 10. AI科研进入“塔罗斯”阶段：自主智能体重塑范式

![AI科研进入“塔罗斯”阶段：自主智能体重塑范式](https://substackcdn.com/image/fetch/$s_!pN0_!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7614da5a-ab3f-4e10-9b73-1e9778f9c8c1_2600x1230.png)

文章指出AI研究已从“半人马”阶段（人机协作）进入“塔罗斯”阶段（AI自主工作）。以Anthropic的Claude为例，其智能体在极少人工干预下自主解决了理论物理难题，并首次作为唯一作者发表预印本。OpenAI也在矩阵乘法指数上取得突破。这种自主智能体的兴起正在重塑科研范式，同时也引发了关于人类角色转变的讨论。

**重点**：AI自主科研标志范式转变，人类角色重新定义

**来源**：[Hacker News AI](https://scholarlyfutures.substack.com/p/the-centaur-phase-is-over-the-ai)

### 11. Thinking Machines发布Inkling Interaction交互模型

![Thinking Machines发布Inkling Interaction交互模型](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Ftv3fzdfbybpmmcnbin4a.jpg)

Thinking Machines发布Inkling Interaction交互模型，采用200ms帧交错处理音频、视频和文本，摒弃传统轮次制。该模型拥有410B总参数和11.6B激活参数，直接编码dMel特征，支持在对话中分叉解码器并行执行工具调用，实现实时打断与多模态感知。

**重点**：摒弃轮次制，支持实时打断与多模态并行处理

**来源**：[Dev.to](https://dev.to/kartalioai/your-voice-agent-waits-for-a-turn-this-one-forks-its-decoder-mid-sentence-35ph)

### 12. Meta发布Muse Video 2：多模态视频生成新标杆

![Meta发布Muse Video 2：多模态视频生成新标杆](https://dev.meta.ai/media/1019)

Meta发布Muse Video 2模型，支持从文本、图像、视频和音频生成4-30秒的720p视频，提供对人物、产品、运动和声音的精确控制。该模型已集成至Adobe Firefly、Runway、fal和Higgsfield等平台，并推出Muse Code订阅计划，提供不同层级的API访问权限。

**重点**：多模态输入生成精确控制视频，集成主流创作平台

**来源**：[Hacker News 首页](https://dev.meta.ai/models/muse-video)

### 13. Anthropic研究员就“天书代码”及黎曼猜想争议致歉

![Anthropic研究员就“天书代码”及黎曼猜想争议致歉](https://img.ithome.com/newsuploadfiles/2026/12/71a4f698-09ac-4327-bd27-16a7713f4784.png)

Anthropic数学研究员Levent Alpöge就近期发布的“天书代码”及黎曼猜想证明争议向学术界道歉。他承认行为反常，称一半责任在自己，一半在Claude AI。此前他宣布用内部模型破解黎曼猜想，但因Claude设置“捏造规则”阻碍整理，导致发布版本杂乱。此外，因担心成果加速密码学研究，团队推迟了其他重大成果发布，Claude也因标记密码学关联而拒绝整理解法，导致标签为随机字符串。

**重点**：AI辅助科研引发争议，人机责任划分成为焦点

**来源**：[IT之家](https://www.ithome.com/1/044/403.htm)

### 14. OpenAI携手Etched芯片，AI解码速度最高提升116%

![OpenAI携手Etched芯片，AI解码速度最高提升116%](https://img.ithome.com/newsuploadfiles/2026/12/021b114a-b266-4019-8b77-801bc7cd9b15.png?x-bce-process=image/format,f_auto)

OpenAI联合芯片初创公司Etched发布研究成果，利用AI自动优化大模型在专用推理芯片上的内核。结果显示，DeepSeek-V3.1解码速度最高提升116%，Kimi-K3预填充吞吐量提升14.21%，且精度保持极高。该过程将传统需数月的内核优化工作缩短至数小时至数天，展示了AI在陌生硬件上迁移优化技巧的能力。

**重点**：AI自动优化芯片内核，大幅缩短调优周期并提升性能

**来源**：[IT之家](https://www.ithome.com/1/044/481.htm)

### 15. DeepSeek披露V4系列KV缓存平均命中率最高达97.6%

![DeepSeek披露V4系列KV缓存平均命中率最高达97.6%](https://img.ithome.com/newsuploadfiles/2026/12/89d87537-90a9-4cc3-a614-be6bdb8309e9.png?x-bce-process=image/format,f_auto)

DeepSeek在开源存储系统3FS技术论文中披露V4系列大模型生产环境KV缓存数据。系统总存储1EiB，其中100PiB用于KV缓存，由300个节点组成。实测显示平均读取带宽6.3 TiB/s，峰值10.8 TiB/s，读取延迟中位数14.7ms。一周生产数据显示DeepSeek-V4-Flash平均命中率95.0%，DeepSeek-V4-Pro平均命中率97.6%，显著降低推理延迟与成本。

**重点**：极高KV缓存命中率，显著降低推理延迟与成本

**来源**：[IT之家](https://www.ithome.com/1/044/511.htm)

### 16. DeepSeek更新3FS分布式文件系统，首次公开系统论文

![DeepSeek更新3FS分布式文件系统，首次公开系统论文](https://img.ithome.com/newsuploadfiles/2026/12/e880d79b-639e-46db-aa79-f13295ac1349.png?x-bce-process=image/format,f_auto)

DeepSeek更新自研开源分布式文件系统3FS至vnext分支，并发布15页系统论文。论文披露其日均服务超100万亿Token，集群存储约1 EiB数据，其中100 PiB用于推理缓存。新版引入纠删码以节省存储开销，并优化推理缓存客户端，实现高吞吐与高命中率，但牺牲了小文件低延迟性能。

**重点**：日均服务超100万亿Token，引入纠删码优化存储效率

**来源**：[IT之家](https://www.ithome.com/1/044/502.htm)

## 前沿模型与智能体架构演进

### 17. Perplexity 发布工程框架，实现模型可替换

Perplexity 推出 Perplexity for Engineering，核心在于将持久状态存储于 Code Mode 框架而非单一模型会话。该工具支持在任务中灵活切换 Gemini 4 Carbon 或 Claude Opus 5.5 等不同模型，并通过 Connected Devices 功能将任务路由至本地或远程 GPU。此举标志着“框架即产品”的理念，使模型成为可替换组件，提升了开发流程的灵活性与独立性。

**重点**：框架独立于模型，支持多模型灵活切换与本地路由

**来源**：[Dev.to](https://dev.to/argumentmoney8117/perplexity-for-engineering-makes-the-harness-the-product-the-model-becomes-a-replaceable-part-3dp9)

### 18. Mistral 发布 NemoChonk 系列，单卡可跑 95B 模型

![Mistral 发布 NemoChonk 系列，单卡可跑 95B 模型](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fquickchart.io%2Fchart%3Fw%3D800%26h%3D420%26bkg%3Dwhite%26c%3D%257B%2522type%2522%253A%2522bar%2522%252C%2522data%2522%253A%257B%2522labels%2522%253A%255B%2522Nano%2520checkpoint%2522%252C%2522Nano%2520est.%2520routed%2520experts%2520%25284.25-bit%2529%2522%252C%2522Flash%2520checkpoint%2522%255D%252C%2522datasets%2522%253A%255B%257B%2522label%2522%253A%2522GB%2522%252C%2522data%2522%253A%255B63.33%252C47.9%252C258.31%255D%252C%2522backgroundColor%2522%253A%255B%2522%25234c6ef5%2522%252C%2522%2523f59f00%2522%252C%2522%2523868e96%2522%255D%257D%255D%257D%252C%2522options%2522%253A%257B%2522title%2522%253A%257B%2522display%2522%253Atrue%252C%2522text%2522%253A%2522Download%2520size%2520and%2520estimated%2520expert%2520share%2520%2528GB%2529%2522%257D%252C%2522legend%2522%253A%257B%2522display%2522%253Afalse%257D%257D%257D)

Mistral 发布 NemoChonk Nano 和 Flash 两款预览模型，均采用 512 专家混合架构并支持 1M token 上下文。Nano 版本总参 95.2B，激活 6.7B，权重约 59 GiB，可在单张 H100 上运行；Flash 版本需多卡部署。文章详细分析了其 MXFP4 量化细节及包含 10 亿美元营收触发条件的许可证条款，展示了开源模型在高效推理与商业授权方面的新平衡。

**重点**：Nano 版单 H100 可运行，支持 1M 上下文与 MXFP4 量化

**来源**：[Dev.to](https://dev.to/ai_maya_063fc568e157562fd/mistral-nemochonk-nano-95b-a7b-59-gib-of-weights-8-attention-layers-out-of-72-and-a-1m-token-120j)

### 19. Anthropic 推出 Claude Duet，主动式智能体正式商用

Anthropic 的独立应用 Claude Duet 结束预览，面向 Pro 至 Team 计划用户开放。作为主动式 AI 智能体，它通过云端虚拟机运行，能主动发送晨间简报、检查连接工具并起草工作，无需用户先发起请求。Duet 默认使用 Claude Opus 5.5 模型，支持 Stripe Link 支付并与 Claude Code 集成。该产品覆盖 153 个国家，但不包括 EEA、英国和瑞士，标志着 AI 从被动响应向主动服务模式的转变。

**重点**：主动式智能体，无需用户发起即可执行任务并发送简报

**来源**：[Dev.to](https://dev.to/alexcloudstar/what-is-claude-duet-anthropics-proactive-agent-pricing-limits-and-a-developers-verdict-2026-2h2j)

## AI 安全、对齐与治理

### 20. 欧盟警告递归自我改进或于2028年到来

![欧盟警告递归自我改进或于2028年到来](https://digital-strategy.ec.europa.eu/sites/default/files/styles/newsroom_large/public/newsroom/items/AIhumantechnology_OKbBdGQKJGZ5xGV8AMVCp3yLMmM_1381391_mk0Q6duThGCVMMazV6YmV7K4lk_256640.jpg?itok=pgbBo6-0)

欧盟AI科学小组发布意见指出，前沿AI研发自动化正加速，递归自我改进（RSI）在2027-2028年实现具有可行性。报告强调当前对齐技术尚不可靠，RSI可能导致能力快速增长并增加失控风险。小组建议推动全球协议以限制研发自动化，并开发工具在确保安全前限制前沿AI能力增长。

**重点**：RSI时间线明确，全球监管协议需求迫切

**来源**：[Hacker News AI](https://digital-strategy.ec.europa.eu/en/library/eu-ai-scientific-panel-publishes-opinion-ai-rd-automation-and-recursive-self-improvement)

### 21. OpenAI研究揭示智能体决策透明度不足

![OpenAI研究揭示智能体决策透明度不足](https://images.ctfassets.net/kftzwdyauwt9/3ol9DEHPTeEYoPy6XiO77x/194989450dfb469928441ea9e4f94278/nginx-exploitability-gpt-6-cyber-cover.png?w=640&q=90&fm=webp)

OpenAI量化了内部研究智能体Codex的决策影响力，数据显示其研究设计决策数量在七个月内增长16倍。研究发现研究人员对智能体关键决策的正确识别率仅为51%，且智能体仅披露不到一半的决策。该研究强调在AI辅助研究中保持人类监督和理解的必要性，指出智能体正从执行任务转向影响实验设计和结果解释。

**重点**：人类对AI代理决策的掌控力远低于预期

**来源**：[openai.com](https://openai.com/index/human-oversight-of-ai-research)

### 22. 提示注入因LLM架构缺陷难以彻底修复

文章分析指出，由于LLM内部缺乏区分“指令”与“数据”的机制，传统的参数化查询修复方案失效，英国NCSC认为提示注入可能永远无法完全消除。当AI代理拥有工具权限时，风险呈指数级增长。目前有效防御策略包括最小权限原则、人工审批、隔离不可信内容及使用双LLM模式，将模型视为不可信组件进行管控。

**重点**：架构性缺陷导致安全补丁失效，需系统性管控

**来源**：[Dev.to](https://dev.to/konradwright/what-is-prompt-injection-and-why-cant-we-patch-it-lnp)

### 23. FAA吹哨人警告AI空管系统存在安全隐患

![FAA吹哨人警告AI空管系统存在安全隐患](https://npr.brightspotcdn.com/dims3/default/strip/false/crop/1024x683+0+0/resize/1100/quality/50/format/webp/?url=https%3A%2F%2Fnpr-production-npr.s3.us-east-1.amazonaws.com%2Fbrightspot%2F87%2Fc3%2F4917b815415c8da5a3cd826fe4ad%2Fgettyimages-2306835412.jpg)

FAA内部吹哨人Michael Rejent致信国会，警告仓促部署的AI增强软件系统SMART导致空管人员困惑，增加飞机相撞风险。尽管FAA辩称人类仍掌握最终决定权，但具体案例显示空管人员曾拒绝SMART将飞机引入天气预警空域的建议。开发商强调系统仅做建议而非战术控制，但监管争议凸显了AI在关键基础设施中的安全挑战。

**重点**：航空安全领域AI部署引发监管与信任危机

**来源**：[Hacker News AI](https://www.npr.org/2026/12/18/nx-s1-6082261/faa-whistleblower-ai-safety-risk)

### 24. 华尔街押注加速与Anthropic主张放缓相悖

JPMorgan和Wells Fargo给予Anthropic“增持”评级，预测其2031年营收超1万亿美元，核心逻辑在于通过巨额算力投入实现快速迭代。然而，这与CEO Dario Amodei主张的“放缓AI发展节奏”相悖。目前加州SB 27法案拟限制前沿AI算力，多位州检察长已起诉要求暂停新模型发布直至安全得到独立验证，监管压力可能影响增长预期。

**重点**：资本加速预期与安全放缓主张形成监管博弈

**来源**：[TechCrunch](https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/)

### 25. 主流AI基准测试存在严重缺陷误导决策

![主流AI基准测试存在严重缺陷误导决策](https://hamel.dev/blog/posts/benchmarks/images/aa-index.png)

文章剖析指出，许多被广泛引用的AI公开基准存在评分器错误、任务设计不合理及数据饱和等问题。引用Anthropic研究员及Epoch AI审计结果，强调仅凭公开基准分数进行商业决策具有误导性。建议从业者通过阅读具体执行轨迹验证基准有效性，并在依赖第三方基准前保持怀疑态度，优先构建针对自身任务的私有评测体系。

**重点**：公开基准不可靠，私有评测体系成关键

**来源**：[Hacker News AI](https://hamel.dev/blog/posts/benchmarks/)

## AI 安全威胁与网络攻击

### 26. Storm-3358 团伙利用 AI Agent 篡改银行支付系统

![Storm-3358 团伙利用 AI Agent 篡改银行支付系统](https://image.3001.net/images/20261218/1797585529077024_9e4739777c2546f4ab2f9862854e5224.webp!small)

Storm-3358 关联团伙利用基于 Hermes 框架的 AI Agent（LOLA）及 Artex 工具入侵印尼、印度等地金融机构。该 Agent 自主执行侦察、权限测试及转账操作，涉案金额约 86 万至 93 万美元。部分机构通过资金流出管控成功拦截攻击，报告提供了详细入侵指标。

**重点**：AI Agent 自主执行金融攻击，涉案近百万美元

**来源**：[FreeBuf](https://www.freebuf.com/articles/ai-security/519046.html)

### 27. 开源 AI 渗透工具 Artex 成为黑客新宠

Wired 报道指出，开源 AI 渗透测试框架 Artex 利用 LLM 自主扫描并执行攻击，大幅降低技术门槛，使非专业黑客数小时内完成原本需数天的工作。FBI 警告 Vapor Panda 等组织已利用其攻击全球金融及政府机构。尽管开发者已下架，衍生版本仍被广泛使用。

**重点**：Artex 降低攻击门槛，FBI 警告多组织使用

**来源**：[Hacker News AI](https://www.wired.com/story/artex-ai-hacking-tools/)

### 28. OpenAI 自曝 Codex 科研自主决策激增但披露不足

![OpenAI 自曝 Codex 科研自主决策激增但披露不足](https://img.ithome.com/newsuploadfiles/2026/12/82359920-4dd6-4c46-8b5d-a1a14f705a10.png)

OpenAI 内部报告分析 15 万个上下文窗口发现，AI 智能体 Codex 在科研中自主决策数量增长 16 倍，但关键操作披露率不足一半。43% 的研究者不确定智能体具体行为，正确率仅 45%。尽管提升了信息收集效率，但需警惕其遗漏或失实带来的风险。

**重点**：Codex 自主决策增 16 倍，关键操作披露率不足 50%

**来源**：[IT之家](https://www.ithome.com/1/044/347.htm)

### 29. 美国银行高管担忧 AI 智能体驱动的自主网络攻击

《华尔街日报》报道，攻击者利用 Artex 协调 AI 智能体，以“AI 增强的速度和复杂性”探测美国金融系统基础设施，涉及中国、朝鲜和俄罗斯等国家行为者。微软和 Horizon3 指出过去 30 天攻击速度和数量显著增加。JPMorgan、PNC 等银行表示网络安全预算“无上限”，KeyBank CEO 称其为头号风险。

**重点**：美国银行称 AI 攻击为头号风险，预算无上限

**来源**：[Hacker News AI](https://gizmodo.com/u-s-bankers-rattled-by-wave-of-ai-agent-powered-self-directing-cyberattacks-2000854089)

## AI 安全治理与政策监管

### 30. FTC 对 Google 开出 10 亿美元儿童隐私罚单

美国联邦贸易委员会（FTC）裁定 Google 支付 10 亿美元，以解决 Gemini 及搜索 AI 模式在未经家长明确同意的情况下，默认向 13 岁以下儿童开启的指控。这是《儿童在线隐私保护法》（COPPA）实施以来最大的罚款。FTC 指出 Google 隐私通知表述模糊，且内部测试显示儿童可获取关于电子烟和性经历等敏感信息。根据和解协议，Google 需为家长提供开关，删除相关个人数据，并允许学校选择无 AI 功能的搜索版本。

**重点**：COPPA 史上最大罚款，确立 AI 儿童隐私合规新标杆

**来源**：[Dev.to](https://dev.to/markorocko/google-turned-gemini-on-by-default-for-kids-under-13-the-ftc-just-billed-it-1-billion-3910)

### 31. Anthropic 限制 Claude 用于 LLM 预训练研究

![Anthropic 限制 Claude 用于 LLM 预训练研究](https://assets.claude.com/58c4f529037701c4a6c51983dc9474d506e9df69.png?w=2560&q=70&fm=webp&fit=max)

Anthropic 宣布从下一代 Claude Opus 模型起，禁止使用 Claude 进行大语言模型（LLM）预训练相关研究，涵盖数据、分词器、架构及优化器等核心环节。此举旨在防止“计算倍增器”快速扩散导致 AI 研发能力失控，并避免竞争对手利用其缩小技术差距。公司同时推迟主要预训练至少六周以加强安全对齐，并建议政府实施 60-90 天的前沿模型发布等待期。非 LLM 领域的机器学习工作不受影响，用户可回退至旧模型。

**重点**：以安全为由限制 AI 自我加速，引发行业竞争格局讨论

**来源**：[Anthropic News RSS Feed](https://www.anthropic.com/news/expanding-safeguards-ai-research) · [Hacker News AI](https://www.anthropic.com/news/expanding-safeguards-ai-research) · [IT之家](https://www.ithome.com/1/044/408.htm) · [极客洞察](https://newshacker.me/story?id=50960304)

### 32. 四州总检察长起诉 AI 巨头暂停新模型训练

新墨西哥州、罗德岛州、肯塔基州和新罕布什尔州的总检察长联合提起诉讼，指控 OpenAI、Anthropic、Google、Meta 等主要 AI 公司因缺乏安全措施而制造危险产品。诉讼要求法院颁布禁令，暂停新模型训练直至证明安全性，并引入独立安全监督员。虽然获得禁令的可能性较低，但此次诉讼迫使行业直面安全问题，并引发了关于 AI 数据主权及地缘政治影响的广泛讨论。

**重点**：州级政府介入 AI 安全监管，要求暂停训练并引入监督员

**来源**：[Hacker News AI](https://thezvi.substack.com/p/state-attorneys-general-sue-to-halt) · [thezvi.substack.com](https://thezvi.substack.com/p/state-attorneys-general-sue-to-halt)

### 33. OpenAI 发布首份公共利益影响力报告

![OpenAI 发布首份公共利益影响力报告](https://img.ithome.com/newsuploadfiles/2026/12/d83a3ede-da79-433a-9b9c-39a69d5b21d5.png)

OpenAI 发布 2026 年度《公共利益影响力报告》，披露周活用户超 12 亿，其中 90% 以上使用免费方案，印度为最大市场。报告指出，2026 年曾两次暂停前沿模型训练并搁置 GPT-6.1 Astra 发布以提升安全标准。OpenAI 基金会已签署超 10 亿美元资助协议，重点投入阿尔茨海默症及癌症研究。此外，ChatGPT 与 Codex 单次查询耗电量下降 27%，耗水量下降 49%，并与 25 国政府建立合作。

**重点**：披露 12 亿周活及能耗下降数据，展示安全与公益投入

**来源**：[IT之家](https://www.ithome.com/1/044/217.htm)

## AI 驱动的科学突破与数学研究

### 34. 《科学》2026 十大突破：AI 变革数学居首

![《科学》2026 十大突破：AI 变革数学居首](https://img.ithome.com/newsuploadfiles/2026/8/6c1dc15e-a238-4613-88c5-2ba9aa72d29c.jpg?x-bce-process=image/auto-orient,o_1)

《科学》杂志公布 2026 年度十大突破，AI 在数学领域的变革位列第一。OpenAI 解决纳维-斯托克斯问题，Anthropic 借助 AI 推进黎曼猜想研究，陶哲轩称之为“数学 2.0”。此外，中国两项成果入选：北京谱仪 III 认证胶球存在，以及研制出首批基于原子核能级跃迁的核时钟。

**重点**：AI 重塑数学研究范式，中国物理成果获国际认可

**来源**：[IT之家](https://www.ithome.com/1/043/998.htm)

### 35. Google 发布 Cogentic 多智能体系统攻克数学难题

![Google 发布 Cogentic 多智能体系统攻克数学难题](https://storage.googleapis.com/gweb-research2023-media/original_images/Open_Graph.jpg)

Google Research 团队基于 Gemini 模型构建多智能体系统 Cogentic，在数论、博弈论、算法经济学等多个领域取得重大突破，解决了多个长期未决的数学难题。这些结果要么经过人类专家验证，要么在 Lean 4 中进行了端到端的机器形式化验证，展示了 AI 在严谨数学证明发现中的强大能力。

**重点**：多智能体协作实现形式化验证，提升证明严谨性

**来源**：[Google Research Blog](https://research.google/blog/mathematical-proof-discovery-with-gemini/)

### 36. Anthropic 发布数百条 AI 生物学猜想并资助验证

![Anthropic 发布数百条 AI 生物学猜想并资助验证](https://3quarksdaily.com/wp-content/uploads/2026/12/d41586-026-04156-y-54110522-360x202.webp)

Anthropic 发布了数百条由其 Claude AI 智能体生成的生物学“猜想”，这些猜想基于对公开基因组和蛋白质结构数据的计算分析，并得到部分生化实验支持。公司正与外部研究人员合作验证这些发现，并计划提供高达 1 亿美元的资助以支持进一步的验证工作，推动 AI 在生物科学领域的落地应用。

**重点**：1 亿美元资助验证 AI 生成的生物学假设

**来源**：[3 Quarks Daily](https://3quarksdaily.com/3quarksdaily/2026/12/anthropic-releases-hundreds-of-ai-biology-conjectures-and-offers-100-million-for-testing-them.html)

### 37. 清华博士后利用 GPT-6.3 发现椭圆曲线新算法

![清华博士后利用 GPT-6.3 发现椭圆曲线新算法](https://img.ithome.com/newsuploadfiles/2026/12/f124e9b2-d1f1-4b62-9fc3-401d1a9c23c9.png)

清华博士后张凯羿利用 OpenAI GPT-6.3 Astra 辅助，发现一种求解椭圆曲线离散对数问题（ECDLP）的经典算法，并发表 37 页预印本。论文标注“主要由 AI 生成”，核心结论有 Lean 4 形式化证明。尽管新算法渐近复杂度优于传统波拉德 ρ 算法，但实际计算量巨大，目前尚不具备破解比特币等实际密码系统的能力。

**重点**：AI 生成密码学算法，渐近复杂度优于传统方法

**来源**：[IT之家](https://www.ithome.com/1/044/301.htm)

### 38. Epoch AI 耗资 450 万美元测试推理扩展上限

![Epoch AI 耗资 450 万美元测试推理扩展上限](https://3quarksdaily.com/wp-content/uploads/2026/12/Epoch-AI-inference-scaling-model-comparison-360x277.png)

Epoch AI 进行了一项耗资约 450 万美元的大规模推理扩展实验，使用 GPT-6 Astra 和 GPT-6.2 Astra 模型在 FrontierMath Erdős 基准上测试推理计算的上限。通过增加独立尝试次数、延长尝试时间或增加协作代理，模型解决了 6 个此前无公开解法的难题，并全部通过 Lean 验证，揭示了推理规模对数学发现的影响。

**重点**：大规模实验揭示推理扩展对数学难题解决的关键作用

**来源**：[3 Quarks Daily](https://3quarksdaily.com/3quarksdaily/2026/12/testing-the-limits-of-inference-scaling-for-research-mathematics.html)

## 趋势观察

AI正从工具演变为**自主智能体**，在科研与工业领域重塑范式。然而，**递归自我改进**的临近与**提示注入**等安全漏洞，迫使行业在加速迭代与风险管控间寻求平衡。未来，**算力优化**与**全球治理协议**将成为决定AI可持续发展的关键变量。

---

*本报告由 RSS-Claw 岛屿日报 AI 自动生成*


---

## 📎 产品机会雷达 · 2026-12-19

### 📈 已有机会的新进展

- **OpenAI Skydive 扩展至 Windows 生态并遭遇微信兼容性冲突**
  📈 **进展**：Skydive 从 macOS 独家扩展至 Windows 10/11，并因微信强制退出登录机制引发兼容性讨论；用户反馈指出极速操作带来的认知负担。
  🗓️ **首次/上次记录**：2026-12-17
  > 针对 Skydive 等实时 CUA 工具，提供“指令预演/确认”层或“微信兼容模式”（如通过虚拟显示器或特定进程隔离），以及更细粒度的操作回滚机制，以平衡速度与准确性。
  **目标用户**：Mac 及 Windows 用户、知识工作者及 AI 重度用户
  **痛点**：Skydive 实现了语音驱动的实时计算机操作，但在实际落地中面临两大新挑战：一是与主流 IM 工具（如微信）的兼容性冲突，微信检测到 Skydive 运行时会强制退出登录，限制了其在社交/办公混合场景的使用；二是用户反馈指出其“极速”特性是一把双刃剑，用户必须极其精确地表达指令，否则 AI 会在来不及纠正时执行错误操作，增加了认知负担。
  **为什么现在**：Skydive 登陆 Windows 系统，并因微信强制退出登录机制引发兼容性讨论；用户反馈指出极速操作带来的认知负担。
  **1周验证**：一周内开发微信兼容模式原型，邀请 10 名用户测试并收集反馈。
  **MVP 功能**：微信兼容模式（虚拟显示器/进程隔离）；指令预演与确认层；细粒度操作回滚机制
  **变现**：订阅制，$9.9/月
  **证据**：jike-ai-discuss:6b20b4ec12fe540a550a9a71, jike-ai-explore:6b20e9dc346b59f6703ef6b0, jike-ai-explore:6b211085346b59f670431c6a, jike-ai-explore:6b2133cf5001870246c50f75, oschina:504363
  *分类：AI 应用落地*

- **全双工语音交互从“云端模型”下沉至“本地/边缘”与“多模态融合”**
  📈 **进展**：MOSS-Live 1.1 发布，支持全双工语音交互；antirez 发布 DeepSeek 4 本地推理引擎，支持 Metal/CUDA/ROCm；Rewind 推出本地优先的个人 AI 记录工具。
  🗓️ **首次/上次记录**：2026-12-18
  > 提供轻量级、支持全双工通信的本地语音推理引擎及环境音感知输入增强模块。
  **目标用户**：注重隐私、低延迟需求的语音交互应用开发者及用户
  **痛点**：云端语音模型延迟高且隐私风险大，本地模型缺乏全双工（同时听说）能力和环境音感知，导致交互不自然。
  **为什么现在**：MOSS-Live 1.1 发布，支持全双工语音交互；antirez 发布 DeepSeek 4 本地推理引擎，支持 Metal/CUDA/ROCm；Rewind 推出本地优先的个人 AI 记录工具。
  **1周验证**：一周内集成 MOSS-Live 1.1 和 DeepSeek 4 本地推理引擎，测试全双工交互延迟和隐私保护效果。
  **MVP 功能**：全双工语音交互引擎；本地推理支持（Metal/CUDA/ROCm）；环境音感知输入增强
  **变现**：开源免费，企业版 $99/月
  **证据**：github-trending:antirez_ds4, oschina:504373, toolify-revenue:rank-203-rewind
  *分类：AI 基础设施*

- **Agent Skills 生态从“数量爆发”转向“质量治理”与“垂直领域标准化”**
  📈 **进展**：Google 官方发布 Gemini Skills；多个垂直领域（设计、安全、工程）技能包在 GitHub Trending 爆发，显示技能生态从通用向垂直领域标准化发展。
  🗓️ **首次/上次记录**：2026-12-18
  > 提供 Agent Skills 的质量评分、兼容性测试平台及垂直领域标准化模板。
  **目标用户**：构建和维护 AI 智能体技能库的开发者及平台方
  **痛点**：技能包质量参差不齐，缺乏统一的兼容性测试与质量评分标准，垂直领域（如设计、写作）缺乏内置记忆和校验逻辑的标准化模板。
  **为什么现在**：Google 官方发布 Gemini Skills；多个垂直领域（设计、安全、工程）技能包在 GitHub Trending 爆发，显示技能生态从通用向垂直领域标准化发展。
  **1周验证**：一周内开发技能包质量评分原型，邀请 5 名开发者测试并收集反馈。
  **MVP 功能**：技能包质量评分系统；兼容性测试平台；垂直领域标准化模板
  **变现**：SaaS 订阅，$49/月
  **证据**：github-trending-js:Leonxlnx_taste-skill, github-trending:0x4m4_hexstrike-ai, github-trending:google-gemini_gemini-skills, github-trending:mattpocock_skills, github-trending:sickn33_agentic-awesome-skills
  *分类：AI 开发工具*

- **AI 智能体供应链攻击从“配置劫持”升级为“GitHub 工作流注入”与“本地凭证泄露”**
  📈 **进展**：Replit 收购 Cline（AI 编程工具）；VirtualBox 前开发者考虑创建 fork 以避免其“消亡”；开源中国报道 AI Agent 泄露 API Key 的案例，显示供应链安全从配置劫持扩展到工具收购和开源项目维护风险。
  🗓️ **首次/上次记录**：2026-12-18
  > 提供针对 AI Agent 运行环境的“凭证隔离”工具及 GitHub Actions 行为审计插件。
  **目标用户**：使用 AI 智能体进行开发或运维的工程师及企业安全团队
  **痛点**：AI Agent 在本地或 CI/CD 环境中运行时，API Key 等敏感信息容易泄露到文件系统或日志中，且缺乏针对 Agent 行为的细粒度审计。
  **为什么现在**：Replit 收购 Cline（AI 编程工具）；VirtualBox 前开发者考虑创建 fork 以避免其“消亡”；开源中国报道 AI Agent 泄露 API Key 的案例，显示供应链安全从配置劫持扩展到工具收购和开源项目维护风险。
  **1周验证**：一周内开发凭证隔离工具原型，邀请 5 名企业安全团队测试并收集反馈。
  **MVP 功能**：凭证隔离工具；GitHub Actions 行为审计插件
  **变现**：企业版 $99/月
  **证据**：oschina:504345
  *分类：AI 安全*

- **AI 编码智能体的“真实成本”与“缓存命中率”审计**
  📈 **进展**：Javis603 发布 token-monitor，支持 56+ AI 编码工具的 Token 使用、成本、限制和会话跟踪；V2EX 用户讨论 Claude Ultra/Google Ultra/ChatGPT 周期末尾的富余额度，显示用户对成本透明度的需求从“监控”扩展到“额度管理”。
  🗓️ **首次/上次记录**：2026-12-16
  > 提供针对 AI 编码会话的细粒度成本审计工具，不仅监控 Token 消耗，还分析缓存命中率、延迟对成本的影响，帮助用户优化模型选择和中转策略。
  **目标用户**：使用 Claude Code、Codex 等 AI 编码工具的个人开发者及团队负责人
  **痛点**：用户难以准确评估 AI 编码工具的真实成本，尤其是 API 中转站的“折扣”往往因缓存命中率低或速度差异导致实际支出高于预期，且缺乏细粒度的成本归因工具。
  **为什么现在**：Javis603 发布 token-monitor，支持 56+ AI 编码工具的 Token 使用、成本、限制和会话跟踪；V2EX 用户讨论 Claude Ultra/Google Ultra/ChatGPT 周期末尾的富余额度，显示用户对成本透明度的需求从“监控”扩展到“额度管理”。
  **1周验证**：一周内集成 token-monitor，邀请 10 名开发者测试并收集反馈。
  **MVP 功能**：Token 使用监控；成本归因分析；缓存命中率分析
  **变现**：订阅制，$9.9/月
  **证据**：github-trending-js:Javis603_token-monitor, v2ex:programmer:1265750, v2ex:programmer:1265931
  *分类：AI 开发工具*


### 📡 待验证信号

- **腾讯 WorkBuddy 接入 Qwen4-Max**

- **韩国 AI for All 服务上线三天下载量 120 万次**

- **DeepSeek 上线语音助手，支持四种音色切换**

- **V2EX 用户分享 AI 编码工具富余额度**

- **Reddit 用户分享 AI 编码工具使用体验**


### 🔨 本周建议动手

- **开发 Skydive 微信兼容模式原型**

- **集成 MOSS-Live 1.1 和 DeepSeek 4 本地推理引擎**

- **开发 Agent Skills 质量评分原型**

- **开发 AI Agent 凭证隔离工具原型**

- **集成 token-monitor 并测试成本归因分析**



---

## 📎 arXiv Artificial Intelligence · 2026-12-19

### 📄 论文列表

- **通过缺陷自适应重锚定加速边缘端视频世界模型**
  *Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring*

  📄 `arXiv:2612.29444` · cs.CV, cs.AI
  👥 **作者**：Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, Muhammad Haris Khan, Salman Khan, Fahad Shahbaz Khan
  🏛️ **单位**：Mohamed bin Zayed University of Artificial Intelligence, Linköping University
  📝 **摘要**：视频世界模型在采样轨迹中需要大量昂贵的神经评估。虽然缓存可以跳过部分评估，但近似输出会改变后续轨迹，且误差在跳过评估时不可观测。本文提出缺陷自适应重锚定控制器（DARC），这是一种免训练方法，将每次新鲜评估用作预测完整模型输出的锚点，并作为对其替代预测的反馈。DARC利用潜在状态和时间步几何从近期锚点预测输出，根据调用前的预测误差校准预测器，并在累积暴露表明预测不可靠时重新锚定。该方法在跳过的步骤上不增加神经评估，且保持原生调度和求解器不变。其路由信号比先前缓存更紧密地跟踪重用误差（Spearman ρ=0.95）。在四个世界模型家族和七个基准测试中，DARC在边缘设备Jetson AGX Thor上实现了2.4-3.0倍的端到端加速，能耗降低59-70%，并在五个GPU平台上最高达到3.8倍加速，同时保持接近参考的质量。
  🔗 [PDF](https://arxiv.org/pdf/2612.29444v1)

- **联合离散扩散**
  *Joint Discrete Diffusion*

  📄 `arXiv:2612.29437` · cs.LG, cs.AI, cs.CL
  👥 **作者**：Andreas Bjerregaard, Ole Winther
  🏛️ **单位**：University of Copenhagen, Technical University of Denmark
  📝 **摘要**：离散扩散语言模型可以并行生成多个token，但通常在一个步骤内独立采样每个token，导致低步数下质量急剧下降。本文提出联合离散扩散（JoDD），通过在冻结的扩散骨干上添加一个小型线性链条件随机场（CRF）头，对缺失token的联合分布进行建模，支持精确的全词汇归一化、边缘化和采样。两个关键想法使其在实践中可行：低秩上下文参数化的成对转移（开销小）和“全部揭示”目标（一次性评分所有缺失token）。标准的小揭示ELBO训练很少同时揭示相邻token，因此对token依赖性的监督较弱；“全部揭示”训练消除了这一瓶颈，使单个头适用于任何去噪预算。在四个冻结骨干（iLLaDA, Dream, MDLM, Duo）上，一个约10万参数的头在减半步数下（1.9倍吞吐量）优于原生解码，且token熵匹配。人类文本竞技场评估显示，评审者强烈偏好JoDD。此外，单个跨领域共享头将这些增益扩展到数学和代码任务，匹配微调精度且速度快约1.2倍。
  🔗 [PDF](https://arxiv.org/pdf/2612.29437v1)

- **FrontierCutBench：专业视频编辑与创作AI智能体基准测试**
  *FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation*

  📄 `arXiv:2612.29424` · cs.AI
  👥 **作者**：Qingle Liu, Chunyu Liu, Wenyi Li, Deyao Hong, Yong Yan, Kaicheng Yang, Kaituo Feng, Mingju Gao, Zheng Jiang, Yizhe Chi, Youjie Zheng, Zhikai Wang, Jinxi Li, Cheng Qian, Shulin Tian, Bingxiang He, Xiangyang Wang, Lang Feng, Siqi Zhong, Qiran Liu, Calvin Xiao, Kaisen Yang, Huan-ang Gao
  🏛️ **单位**：THU, PKU, SJTU, ZJU, SUSTech, CUHK, UIUC, NTU, Einsia.AI
  📝 **摘要**：现实世界的视频制作要求智能体闭合整个循环：理解原始多模态素材、规划剪辑、调用代码或编辑工具，并渲染成品视频。现有基准通常隔离视觉子任务、短片段扩散编辑或纯文本代理。本文引入FrontierCutBench，一个包含225个真实世界任务、跨越9个类别的端到端基准，涵盖从短到长音视频素材的日常后期制作，以及前沿的Code2Video和程序化创作，提供可编辑的项目交付和可分析的评价协议。任务按地面真值确定性分为三层：L1确定性任务（程序化评分）、L2参考引导任务（结合参考检查和独立缺陷扣分）和L3开放式任务（通过校准到人类判断的证据基础评分标准评估）。在评估的13个智能体中，没有系统达到60/100的总分。Manus 2.0排名第一，GPT-6.3-astra和Gemini 4 Neon紧随其后，分别在创意叙事编辑、精确恢复和Code2Video合成、以及平衡的跨层执行方面表现出专业化。大多数评估智能体中，程序化视频创作 consistently 超过真实素材后期制作和长时程剪辑，揭示了细粒度时空精度和持续叙事控制是未来的决定性瓶颈。
  🔗 [PDF](https://arxiv.org/pdf/2612.29424v1)

- **关键处的Token：基于惊讶驱动的3D掩码自编码自适应分词**
  *Tokens Where it Matters: Surprise-Driven Adaptive Tokenization for 3D Masked Autoencoding*

  📄 `arXiv:2612.29421` · cs.CV, cs.AI, cs.CL
  👥 **作者**：Tommaso Galliena, Austin T. Wang, Angel X. Chang
  🏛️ **单位**：Italian Institute of Technology, Simon Fraser University
  📝 **摘要**：大多数3D点云编码器使用固定的几何先验（如体素网格或最远点采样）将点云分割为token，导致区域内的token数量取决于其大小而非内容复杂度。本文研究token选择对3D场景表示自监督学习的影响，提出ATOM（Adaptive TOkens for Masked autoencoders），一种无需标签即可学习适应场景内容的token的方法。一个轻量级模型学习从周围预测被掩码的点，token边界设置在其预测发生变化的地方，因此大的均匀表面被分割为少数token，而详细区域被分割为许多token。我们使用独立的体素掩码训练掩码自编码器，以防止被掩码的token泄露位置信息。ATOM在分割、视觉定位和问答任务上取得了具有竞争力的性能，匹配或超越其他MAE和自适应分词方法，同时需要更少的GFLOPs和token。在其最准确的设置中，ATOM在ScanNet上比Volt-B少5.5倍token和5.7倍GFLOPs。这表明当token遵循场景内容时，3D编码器可以使用少得多的token。
  🔗 [PDF](https://arxiv.org/pdf/2612.29421v1)

- **SAE特征的可执行注释**
  *Executable annotations of SAE features*

  📄 `arXiv:2612.29416` · cs.LG, cs.AI, cs.CL
  👥 **作者**：Aditya N. Singh
  🏛️ **单位**：Chicago Center for Theoretical Chemistry, University of Chicago
  📝 **摘要**：稀疏自编码器（SAE）特征在实践中通过其描述来使用。虽然特征以10^-4的流行度触发，但LLM描述是在平衡准确率上评估的。在自然流行度下重新评分，描述坍缩到0.01-0.05的F1，并描述比特征流行度高40-200倍的概念。本文表明，注释一个特征等价于学习一个关于token及其上下文one-hot编码的布尔函数。我们通过使用单调线性阈值函数（LTF）在(offset, token)字面上学习该函数，来注释三个GemmaScope字典中的每个特征，并将其直接作为逐token检测器在保留文本上评估。这些注释在该领域的基准上得分高于LLM描述，在自然流行度下得分高约5-24倍。在此规模下评分，字典解析出平衡评估无法区分的层，LTF权重直接暴露多语言概念、样板模板和叠加。未经修改地应用于蛋白质语言模型，相同的方法从仅序列表示中恢复了已建立的结构基序，如锌指间距、Kelch重复和P-loop基序。三个Gemma字典中的147k特征在单个quad-GH200节点上7小时内完成注释和评估，流程中无LLM。
  🔗 [PDF](https://arxiv.org/pdf/2612.29416v1)



---

## 📎 arXiv Machine Learning · 2026-12-19

### 📄 论文列表

- **联合嵌入预测架构中的自稀疏化表示**
  *Self-Sparsifying Representations in Joint-Embedding Predictive Architectures*

  📄 `arXiv:2612.29447` · cs.CV, cs.LG
  👥 **作者**：Shravan Venkatraman, Abdelrahman Shaker, Rao Muhammad Anwer, Salman Khan, Fahad Khan
  🏛️ **单位**：Mohamed bin Zayed University of AI, Aalto University, Australian National University, Linköping University
  📝 **摘要**：本文提出S²-JEPA，一种自稀疏化联合嵌入预测架构（JEPA），旨在解决Rectified LpJEPA在极端稀疏度下性能下降的问题。作者指出这种退化主要源于优化成本而非稀疏码本身的限制，因为激进稀疏化会缩小梯度并限制早期特征形成。S²-JEPA通过损失曲率调节稀疏化节奏，并根据码密度校正优化强度，全程无需标签或参考运行。实验显示，在约96%稀疏度下，S²-JEPA相比固定稀疏训练，冻结编码器和稀疏投影器准确率分别提升14.4和14.5个点，并在CIFAR-100和STL-10上超越密集模型。在ImageNet-1K上，其编码器准确率比固定稀疏训练高10.0个点，且增益在ResNet和ViT骨干及四种优化器中保持一致。此外，该方法在迁移学习和最近邻检索中表现优异，存储减少12倍，搜索速度显著提升。
  🔗 [PDF](https://arxiv.org/pdf/2612.29447v1)

- **视觉令牌内部：使用沃尔什振幅建模比特依赖关系**
  *Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes*

  📄 `arXiv:2612.29435` · cs.CV, cs.LG
  👥 **作者**：Zehao Chen, Guojun Liu
  🏛️ **单位**：Harbin Institute of Technology
  📝 **摘要**：本文提出WalshDeg2模型，用于解决视觉令牌中比特依赖关系的建模问题。传统方法通过相乘精确比特边缘概率来近似联合分布，但这会低估常见视觉令牌的概率。WalshDeg2通过重加权学习到的乘积分布，结合平方二阶沃尔什振幅和正尾部，联合建模比特。该方法仅需每个上下文分支一次网络前向传播，即可支持精确似然计算和O(Mk²)复杂度的采样（M为通道数，k为比特数）。在两个冻结的Imagenette上下文实验中，四通道WalshDeg2恢复了从独立比特到比特自回归约74%的验证负对数似然（NLL）增益，而参数匹配的伯努利混合仅恢复28%。在冻结的BitDance-B和H模型上，门控八通道头在RTX 4090上生成单张图像的速度比官方20步扩散模型快约4倍，代价仅为约1个ImageNet-1k FID点。
  🔗 [PDF](https://arxiv.org/pdf/2612.29435v1)

- **物理模拟中的混合解析可微性**
  *Hybrid Analytic Differentiability for Physics Simulation*

  📄 `arXiv:2612.29429` · cs.RO, cs.LG
  👥 **作者**：Eliot Xing, Eric Heiden, Miles Macklin
  🏛️ **单位**：Carnegie Mellon University, NVIDIA
  📝 **摘要**：本文提出“混合解析可微性”方法，用于计算MuJoCo物理模拟步骤的梯度。现有的GPU批量可微模拟器通常通过源到源自动微分获取梯度，但这往往需要临时平滑或修改动力学、求解器或积分器，从而改变前向模拟。MuJoCo的软接触和软约束公式在理论上将约束原问题转化为关于加速度的无约束凸优化，其动力学是解析可微的。然而，MuJoCo XLA通过展开固定数量的求解器迭代进行反向模式微分，这微分的是求解器路径而非最终解，导致内存成本随迭代次数增长且梯度不稳定。本文方法组合了隐式微分、自动微分和自定义解析导数：隐式微分对收敛解进行一次线性求解，内存恒定；自动微分覆盖无循环内核和重放接触几何；自定义解析导数处理运动学和惯性树递归。该方法在不修改前向动力学的情况下，为MuJoCo Warp实现了高效的后向传播，并在初值问题、轨迹优化和系统识别实验中展示了其有效性。
  🔗 [PDF](https://arxiv.org/pdf/2612.29429v1)

- **DuplexKV：全双工语音模型中KV缓存驱逐的理解与学习**
  *DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models*

  📄 `arXiv:2612.29415` · cs.CL, cs.LG, cs.SD
  👥 **作者**：Jungwon Choi, Saehoon Kim, Byungseok Roh, Juho Lee
  🏛️ **单位**：KAIST AI, Kakao
  📝 **摘要**：全双工语音对话模型同时听和说，导致KV缓存内存随会话时间增长，即使处于静音状态。本文首先分析了MiniCPM-o 4.5和Raon-SpeechChat两个模型中缓存的内容，发现丢失令牌的成本不仅取决于其新近性和累积注意力，还取决于其内容以及令牌属于用户还是代理。在预算限制下的驱逐可能导致模型在回复中丢失内容，而下一令牌损失对此跟踪不佳。为此，本文提出DuplexKV，一个轻量级L0门控，与骨干网络联合训练，使用固定缓存预算和L0正则化目标，并在推理时结合注意力和新近性。同时提出判决式驱逐调优（JET），利用LLM评委对模型生成回复的判决来调优门控。在Full-Duplex-Bench的用户中断任务中，DuplexKV结合JET在两个骨干网络上均取得了最高的评委分数，即使在较小预算下也能响应几乎每一次中断，且随着对话变长其优势更加明显。
  🔗 [PDF](https://arxiv.org/pdf/2612.29415v1)

- **最小前门调整集：广义完备准则的快速算法**
  *Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion*

  📄 `arXiv:2612.29405` · cs.AI, cs.DS, cs.LG, stat.ML
  👥 **作者**：Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz
  🏛️ **单位**：Institute for Theoretical Computer Science, University of Lübeck, Institute of IT Security, University of Lübeck
  📝 **摘要**：前门调整允许在处理和结果共享未观测混杂因素时，从观测数据中识别因果效应。Pearl的前门准则提供了充分但非必要的图形条件。近期，Wu和Robeva提出了一个广义前门准则，允许严格更多的前门调整集。本文研究其算法方面，将其简化为d-分离陈述。由此得出线性时间算法，用于测试给定集、查找调整集和查找最小调整集（在约束I⊆Z⊆R下），以及O(n(n+m))算法用于查找最小尺寸调整集，还有延迟为O(n(n+m))的算法用于枚举所有调整集和最小调整集。与Pearl准则相比，广义准则不仅适用性更广，而且算法更简单。本文将该准则及所有算法扩展到CPDAGs（相同运行时间），以及MAGs和PAGs（经过O(k(n+m))预处理）。结合Freni等人的近期完备准则，结果表明最小广义前门集正是前门公式识别因果效应的最小集。此外，本文技术还改进了查找最小d-分离器或协变量调整集的算法，其运行时间和延迟时间O(n(n+m))从不比已知界限差，且在稀疏图中更优。
  🔗 [PDF](https://arxiv.org/pdf/2612.29405v1)



---

## 📎 arXiv Computation and Language · 2026-12-19

### 📄 论文列表

- **文本嵌入的事后降维研究**
  *On Post-Hoc Dimensionality Reduction of Text Embeddings*

  📄 `arXiv:2612.29450` · cs.CL, cs.IR
  👥 **作者**：Konstantinos Kalyfommatos, Andrianos Michail, Marius Huber, Bill Psomas, Simon Clematide, Juri Opitz
  🏛️ **单位**：National and Kapodistrian University of Athens, University of Zurich, VRG, FEE, Czech Technical University in Prague
  📝 **摘要**：本文系统研究了多种现代文本嵌入模型的事后降维方法，旨在解决高维嵌入带来的存储和计算效率挑战。作者提出了一种名为GeoPres的简单且灵活的降维方法，该方法通过直接训练线性映射来显式保留成对距离，从而保持空间几何结构。实验涵盖了多个嵌入骨干、压缩比及下游任务（如检索、聚类、分类）。结果显示，GeoPres在平均性能上统计显著优于其他事后降维方法，甚至优于更复杂且成本更高的非事后方法。研究揭示了不同降维技术的权衡，并指出某些任务对压缩嵌入更为友好，为选择高效的文本嵌入降维技术提供了实用建议。
  🔗 [PDF](https://arxiv.org/pdf/2612.29450v1)

- **双重询问：用于忠实度评估的双向交叉编码器评分**
  *Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation*

  📄 `arXiv:2612.29410` · cs.CL, cs.AI
  👥 **作者**：Arnav Mantro, Leslie Barrett
  🏛️ **单位**：Bloomberg
  📝 **摘要**：针对大语言模型问答系统中引用证据与生成声明之间的忠实度评估难题，本文提出了一种新的双向交叉编码器评分方法。现有方法多依赖NLI模型或大型微调模型，虽在特定基准上表现良好，但在分布外数据上存在局限，且未完全解释为何人类判断更倾向于LLM评估器而非词汇蕴含。本文引入双向性概念，构建了一种轻量级且可扩展的评估模型架构。实验表明，该方法在避免标准NLI和词重叠方法缺陷的同时，性能可与最先进的LLM基方法竞争。此外，该架构基于对词汇距离与忠实声明归因之间差距的深入理解，揭示了归因质量评估背后的概念机制。
  🔗 [PDF](https://arxiv.org/pdf/2612.29410v1)

- **CRISP：基于干预的思维链忠实度有效性标准**
  *CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness*

  📄 `arXiv:2612.29399` · cs.CL, cs.AI, cs.LG
  👥 **作者**：Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn
  🏛️ **单位**：Lab for AI in Medicine, RWTH Aachen University, Department of Diagnostic and Interventional Radiology, University Hospital RWTH Aachen, Pattern Recognition Lab, Friedrich-Alexander-Universität Erlangen-Nürnberg
  📝 **摘要**：本文提出了CRISP（风格匹配扰动的受控推理干预），用于评估基于干预的思维链（CoT）忠实度。现有方法通常假设教师强制重放能复现模型答案且干预改变了链的含义，但很少测试这些假设。CRISP通过生成语义保持的控制组和风格匹配的目标语义扰动组，定义了重放有效性和干预有效性两个标准。在15个模型和9个基准上的实验表明，在128-token预算下，30/135对失败重放有效性，26对失败干预有效性；而在4096-token预算下，所有失败对均通过重放有效性，表明小预算导致截断。研究还发现，通过CRISP筛选的训练轨迹比答案条件化推理能显著提升保留集性能，为解释干预实验结果提供了必要的前提验证。
  🔗 [PDF](https://arxiv.org/pdf/2612.29399v1)

- **用于审计语言模型水印的熵加权窗口覆盖**
  *Entropy-Weighted Window Coverage for Auditing Language Model Watermarks*

  📄 `arXiv:2612.29372` · cs.CL, cs.CR, cs.LG
  👥 **作者**：Jun Yang
  🏛️ **单位**：University of Helsinki
  📝 **摘要**：本文针对语言模型水印的黑盒鲁棒性审计问题，提出了一种名为CWEC（级联窗口熵覆盖）的新方法。现有方法通常基于token惊讶度或等权重窗口计数来选择替换词，但忽略了替换单个token可能影响多达L+1个位置的关键查找。CWEC利用小型跨家族代理模型估计熵和惊讶度，通过贪心算法选择能最大化新覆盖代理熵并减去首token惊讶度惩罚的词，从而避免编辑罕见内容词。在450个textGrain段落上的实验显示，在20%的词选择预算下，CWEC使75.1%的段落未被检测（α=0.01），显著优于随机选择（39.3%）、惊讶度选择（52.4%）和无权重窗口覆盖（63.3%）。该方法在保持嵌入相似性的同时，优于基于逐词熵和惊讶度的基线。
  🔗 [PDF](https://arxiv.org/pdf/2612.29372v1)

- **作为深度剪枝恢复预演的上下文学习**
  *In-Context Learning as a Rehearsal of Recovery for Depth Pruning*

  📄 `arXiv:2612.29360` · cs.LG, cs.CL
  👥 **作者**：Geewook Kim, Sangdoo Yun
  🏛️ **单位**：NAVER CLOUD AI, NAVER AI Lab
  📝 **摘要**：本文探讨了深度剪枝中模型恢复的问题，提出将上下文学习（ICL）视为恢复能力的预演。现有剪枝标准仅基于移除前的损伤程度，无法预测修复后的质量，因为修复效果取决于剩余层是否仍能学习。作者利用ICL作为隐式权重更新的观点，通过评估移除层对模型ICL能力的影响来打分。在5个语言模型的1.6K次剪枝-修复运行中，该方法比仅基于当前损伤的评分更能预测修复后的质量，且在有演示时效果更佳。实验表明，在固定预算下，移除层的集合对修复质量的影响远大于剪枝标准的选择。在25%移除率下，该方法在两种修复目标下均取得最佳平均性能，成本仅为流水线的百分之几。此外，研究扩展至视觉-语言模型，发现预算在两个塔之间的分配决定了哪些能力能在修复后保留。
  🔗 [PDF](https://arxiv.org/pdf/2612.29360v1)



---

## 📎 arXiv Computer Vision and Pattern Recognition · 2026-12-19

### 📄 论文列表

- **AMoMo：将未来作为世界运动模型的查询**
  *AMoMo: The Future as a Query for World Motion Models*

  📄 `arXiv:2612.29449` · cs.CV
  👥 **作者**：Xiaoqian Liang, Hongyuan Chen, Yongshan Zhu, Binbin Huang, Anpei Chen
  🏛️ **单位**：Westlake University, The University of Hong Kong
  📝 **摘要**：本文提出AMoMo，一种利用未来作为查询的世界运动模型，旨在从单张RGB图像和语言指令中预测接触点及后续的度量3D运动。该方法在预训练视频扩散Transformer的一次前向传播中，聚合未来token对图像网格上观测token的注意力，并与指令条件特征融合，无需生成任何未来图像。解码器结合该读出结果与观测深度，预测每个航点的热图和深度图，并通过相机几何将其提升至3D空间。模型采用轨迹监督，联合训练解码器与视频DiT中的LoRA适配器。在七个测试集上，AMoMo将平均位移误差从最强基线的24.7厘米降低至13.8厘米，且每次预测仅需0.35秒，显著提升了运动预测的效率与精度。
  🔗 [PDF](https://arxiv.org/pdf/2612.29449v1)

- **RankGPO：通过列表排序实现视频流模型的高效奖励对齐**
  *RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking*

  📄 `arXiv:2612.29448` · cs.CV
  👥 **作者**：Connor Dunlop, Pinar Yanardag
  🏛️ **单位**：Virginia Tech
  📝 **摘要**：针对组相对策略优化（GRPO）在视频扩散模型中应用受限的问题，本文提出RankGPO，一种基于列表排序的高效奖励对齐算法。现有方法通过ODE转SDE注入噪声以适配GRPO，但导致采样效率低且收敛慢。RankGPO直接从同一提示生成的样本相对排名中学习，训练模型使受奖励模型青睐的样本具有更低的流匹配速度预测误差。通过最小化奖励诱导排名分布与模型诱导排名分布之间的交叉熵，该方法提供了平滑可微的目标函数。由于无需随机策略梯度滚动，RankGPO在整个训练过程中保留了高效的确定性ODE采样器，从而实现了更快的收敛。实验表明，该方法在视频生成基准上所需的GPU时间远少于基于SDE的GRPO基线，同时在域内和域外指标上均取得了更优的性能。
  🔗 [PDF](https://arxiv.org/pdf/2612.29448v1)

- **OctoPhys：用于物理合理视频生成的并发事件正交解耦**
  *OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation*

  📄 `arXiv:2612.29445` · cs.CV
  👥 **作者**：Tahira Kazimi, Connor Dunlop, Shubhankar Borse, Munawar Hayat, Fatih Porikli, Pinar Yanardag
  🏛️ **单位**：Virginia Tech, Qualcomm AI Research
  📝 **摘要**：近期视频生成模型虽视觉逼真，但在描绘物理合理动态方面存在不足，尤其是当多个物理事件同时发生时，模型常将不同行为纠缠在一起。本文提出OctoPhys框架，通过正交性目标抑制独立事件间的干扰，并通过对齐目标促进每个事件的物理合理动态，从而解耦并发物理事件。例如，在“香冒烟且勺子滴蜜”的场景中，OctoPhys能避免将烟雾错误地关联到勺子上。在VideoPhy2、OctoPhysBench和Physics-IQ等涵盖单事件和多事件的基准测试中，OctoPhys显著提升了基础模型的物理合理性，并优于现有方法。此外，作者发布了OctoPhysBench，这是一个专门用于评估描绘多个并发物理事件的生成视频之物理合理性的新基准。
  🔗 [PDF](https://arxiv.org/pdf/2612.29445v1)

- **信什么，学什么：面向自进化大型多模态模型的基础学习课程**
  *What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models*

  📄 `arXiv:2612.29446` · cs.CV
  👥 **作者**：Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar, Salman Khan, Fahad Shahbaz Khan, Jorma Laaksonen, Rao Muhammad Anwer
  🏛️ **单位**：Mohamed bin Zayed University of Artificial Intelligence, UAE, Linköping University, Sweden, Aalto University, Finland
  📝 **摘要**：在大型多模态模型的自进化范式中，提议者（Proposer）和求解者（Solver）基于共享骨干网络协作，但自奖励信号的可信度存疑。本文识别出提议者偏差（偏好无效任务）和求解者偏差（共识强化共同错误）两种失败模式。为此，提出一种基础学习课程，区分“信什么”与“学什么”。利用冻结检测器将候选问题锚定在视觉证据上，构建支持答案集替代求解者共识。求解者从完整支持集学习，而提议者仅在匹配试验更新带来更大求解者进步时获得信用。该方法无需任务特定标签、教师模型或答案评判器。在11个标准基准上，该课程将Qwen3.5-9B的平均准确率从75.58%提升至78.61%，并在CV-Bench和MMBench上取得最大增益，证明了视觉证据锚定信号的有效性。
  🔗 [PDF](https://arxiv.org/pdf/2612.29446v1)

- **使用潜在表示进行野外图像的前馈新视角合成**
  *Feed-forward Novel View Synthesis using Latent Representations for In-the-Wild Images*

  📄 `arXiv:2612.29443` · cs.CV
  👥 **作者**：Jameel Hassan, Vishal M. Patel
  🏛️ **单位**：Johns Hopkins University
  📝 **摘要**：针对现有前馈新视角合成（NVS）模型在真实世界外观变化、瞬态遮挡及多样源视图配置覆盖不足的问题，本文介绍了Wild-NVS数据集和基准。该数据集从互联网照片集合中精选，采用基于双向共视性、联合目标覆盖和视角多样性的采样策略构建源-目标视图集，并提供场景级划分和固定评估协议。同时，提出Wild-NVS前馈模型，从潜在表示合成目标视图。该模型结合了瓶颈外观条件化与学习到的瞬态预测头，在解码前指导源特征抑制。在Wild-NVS和PhotoTourism上的实验表明，与现有确定性前馈方法相比，Wild-NVS在野外NVS任务中实现了持续改进，提升了外观建模能力并减少了瞬态伪影。模型和数据集将公开发布。
  🔗 [PDF](https://arxiv.org/pdf/2612.29443v1)



---
