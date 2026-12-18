# 岛屿日报 · 2026-12-18｜Mistral挑战中国模型，AI重塑创业与数学

## 今日概览

本周AI领域呈现**模型竞争白热化**与**产业深度渗透**双主线。*在开源生态中*，**Mistral**发布Nano与Flash模型，以极致性价比挑战中国AI主导地位；**Thinking Machines**与**Meta**则聚焦实时多模态交互。*在应用层面*，**Stripe**报告揭示AI使初创团队平均规模降至**2.3人**，**Anthropic**通过AI解决**41个**数学猜想并挖掘生物学线索。*在地缘政治中*，美国拟对芯片植入“变砖”功能，而**三星**预计重夺DRAM王座。

**值得关注的要点：**

- **Mistral**发布Nano与Flash模型，性能对标中国前沿开源模型
- **Anthropic**利用AI证明41个数学命题，并启动生物学猜想挖掘项目
- **Stripe**报告显示AI降低创业门槛，初创公司平均全职员工降至2.3人
- **美国商务部**拟强制出口芯片植入追踪功能，防止GPU流入中国
- **三星**预计2026年凭借HBM业务回暖，以38%份额重夺DRAM第一
- **Physical Intelligence**发布π1模型，将机器人动作确立为一等模态

## 今日统计

**文章处理**：总抓取 641 篇 → 审核拦截 0 篇 → 进入报告 200 篇 → 实际引用 39 篇（引用率 19.5%）

**信息源**：共 26 个源参与，贡献最多：IT之家（72篇）、Hacker News AI（23篇）、Hacker News 首页（20篇）、The Hacker News（17篇）、Dev.to（15篇）

**时间跨度**：12-17 00:02 — 12-18 20:35（北京时间）

**事件聚类**：检测到 176 个独立事件

---

## AI 前沿模型与开源生态

### 1. Mistral 发布 Nano 与 Flash 挑战中国开源模型

![Mistral 发布 Nano 与 Flash 挑战中国开源模型](https://techcrunch.com/wp-content/uploads/2026/12/image-22.png)

法国 Mistral 发布 Mistral Nano 和 Flash 5 两款开放权重模型，旨在挑战中国 AI 模型的主导地位。Nano 体积仅为标准前沿模型的十分之一，性能媲美 Claude Haiku 5.5；Flash 5 采用 422B 参数 MoE 架构，智能指数超越 Amazon Ergo，并与 DeepSeek V4.1 Flash 持平，但参数量仅为 Moonshot Kimi K3.1 的七分之一。两款模型由 Nvidia 合作预训练，强调高效能、低成本及欧洲数据主权，Mistral 计划通过 2.29 亿欧元债务融资扩展数据中心，目标在 2027 年主导 AI 前沿发展。

**重点**：欧洲 AI 巨头以高效 MoE 架构重返开源竞争前沿

**来源**：[TechCrunch](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/) · [Hacker News 首页](https://docs.mistral.ai/models/mistral-5-flash) · [极客洞察](https://newshacker.me/story?id=50940325) · [Hacker News 首页](https://twitter.com/MistralAI/status/2133584867233268201)

### 2. Thinking Machines 推出实时多模态模型 Inkling

Mira Murati 创立的 Thinking Machines Lab 发布了实时 AI 模型 Inkling Interaction 的有限预览版。该模型支持语音、视频和屏幕共享，能同时听和说，并具备上下文判断能力。模型参数量约为 410 亿，在语音交互基准上略胜 Google Gemini 4 Live。目前美国用户可通过网页免费体验，开发者需排队等待 API 访问。公司正以约 400 亿美元估值融资，尽管面临联合创始人离职等挑战，但 Murati 强调通过兑现承诺来建立信任。

**重点**：前 OpenAI 高管创业公司推出高估值实时交互模型

**来源**：[TechCrunch](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/)

### 3. Meta 发布高性价比语音模型 Muse Realtime Voice

![Meta 发布高性价比语音模型 Muse Realtime Voice](https://img.ithome.com/newsuploadfiles/2026/12/f055439f-a2f3-4a8e-b255-f6ee076b80aa.png)

Meta 于 12 月 17 日发布语音对语音模型 Muse Realtime Voice，主打高性价比实时对话。该模型跳过传统 ASR-TTS 链路，直接处理语音输入输出，响应延迟仅几百毫秒。在 Artificial Analysis 榜单中，其得分 87，每小时成本 1.41 美元，低于同分的 Gemini 4 Live（4.15 美元）及更高分的 Gemini Live Duplex 1（8.12 美元）。模型支持异步委托处理复杂任务，覆盖 70 多种语言，其中普通话、日语、韩语等 11 种经过重点验证，开发者可自定义声音与风格。

**重点**：Meta 以极低时延和成本重塑实时语音交互标准

**来源**：[IT之家](https://www.ithome.com/1/043/840.htm)

### 4. GitHub Copilot Fusion 编码成本降低 67%

GitHub 宣布 Copilot Fusion 在 Artificial Analysis 编码智能体指数中排名第一，其 Max 模式以每任务 4.13 美元的成本和 60 分的得分，比 Claude Code (Opus 5.5) 便宜 67% 且速度更快。Fusion 是一个模型路由器，通过 Single、Cascade 和 Critique 三种工作流模式动态选择模型和推理力度，利用 95% 的缓存命中率降低成本。尽管在终端任务上表现优异，但在仓库理解类任务上仍略逊于 Claude Code 的 Fable 5.2 版本。

**重点**：动态路由技术显著降低 AI 编码代理的使用成本

**来源**：[Dev.to](https://dev.to/shamuddin/copilot-fusion-vs-claude-code-67-lower-cost-per-task-4k28)

### 5. Relic-Y2K 模型以 1999 年为知识截止点

![Relic-Y2K 模型以 1999 年为知识截止点](https://www.gr.inc/_next/image?url=%2Freleases%2Fchaty2k-chomsky.webp&w=3840&q=75)

General Reasoning (GR) 发布了 Relic-Y2K-20B-Chat，这是一款知识截止于 1999 年 12 月 31 日的“时间点”语言模型。该模型旨在通过排除 21 世纪数据，使历史事件和科学理论变得可验证，从而测试 AI 的预测能力。文章展示了 Relic-Y2K 对 2008 年金融危机等未来事件的“惊讶”程度，并指出其在无 21 世纪数据的情况下性能接近旧版 Llama 模型。权重已在 Hugging Face 开源，API 定价为每百万输入 token 0.10 美元。

**重点**：独特知识截止点设计用于验证 AI 预测与推理能力

**来源**：[Hacker News 首页](https://www.gr.inc/releases/relic)

## AI前沿动态与模型发布

### 6. Perplexity发布工程版，模型成可替换组件

Perplexity于12月17日发布Perplexity for Engineering，核心创新在于将持久状态存储在Code Mode框架中，而非单一模型会话。该工具支持在任务中灵活切换不同前沿模型（如Gemini写代码、Claude审查），实现模型独立性。此外，通过Connected Devices功能，可将任务路由至本地或远程GPU服务器，并支持从Claude Code或Codex迁移数据，旨在让框架成为产品核心，模型变为可替换部件。

**重点**：框架化设计实现模型灵活切换与独立

**来源**：[Dev.to](https://dev.to/argumentmoney8117/perplexity-for-engineering-makes-the-harness-the-product-the-model-becomes-a-replaceable-part-3dp9)

### 7. Mistral发布NemoChonk预览模型，支持1M上下文

![Mistral发布NemoChonk预览模型，支持1M上下文](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fquickchart.io%2Fchart%3Fw%3D800%26h%3D420%26bkg%3Dwhite%26c%3D%257B%2522type%2522%253A%2522bar%2522%252C%2522data%2522%253A%257B%2522labels%2522%253A%255B%2522Nano%2520checkpoint%2522%252C%2522Nano%2520est.%2520routed%2520experts%2520%25284.25-bit%2529%2522%252C%2522Flash%2520checkpoint%2522%255D%252C%2522datasets%2522%253A%255B%257B%2522label%2522%253A%2522GB%2522%252C%2522data%2522%253A%255B63.33%252C47.9%252C258.31%255D%252C%2522backgroundColor%2522%253A%255B%2522%25234c6ef5%2522%252C%2522%2523f59f00%2522%252C%2522%2523868e96%2522%255D%257D%255D%257D%252C%2522options%2522%253A%257B%2522title%2522%253A%257B%2522display%2522%253Atrue%252C%2522text%2522%253A%2522Download%2520size%2520and%2520estimated%2520expert%2520share%2520%2528GB%2529%2522%257D%252C%2522legend%2522%253A%257B%2522display%2522%253Afalse%257D%257D%257D)

Mistral于12月16日发布两款NemoChonk预览模型：Nano（95.2B总参，6.7B激活）和Flash（422.1B总参，24.1B激活）。两者均采用512专家混合专家架构，支持1M token上下文。Nano权重约59 GiB，可在单张H100上运行；Flash需多卡部署。文章详细分析了内存占用、MXFP4量化细节及许可证条款，其中包含10亿美元营收触发条件，展示了开源模型在高性能与成本控制间的平衡。

**重点**：MoE架构支持百万token上下文，单卡可跑Nano

**来源**：[Dev.to](https://dev.to/ai_maya_063fc568e157562fd/mistral-nemochonk-nano-95b-a7b-59-gib-of-weights-8-attention-layers-out-of-72-and-a-1m-token-120j)

### 8. Claude桌面端上线Quick Write，支持全局语音输入

![Claude桌面端上线Quick Write，支持全局语音输入](https://img.ithome.com/newsuploadfiles/2026/12/26d1caec-2458-4c20-ae91-0218651a1b3c.gif)

Anthropic在Claude桌面版推出Quick Write测试功能，允许用户在Mac、Windows或Linux的任意应用中通过语音输入直接生成或编辑文本，无需复制粘贴。该功能注重隐私，仅在按住快捷键时监听，且默认不存储原始语音。同时，Claude的听写和语音模式支持语言大幅扩展，并同步推出移动端实时翻译功能，进一步提升了跨平台语音交互的便捷性与覆盖范围。

**重点**：全局语音输入提升跨平台交互效率

**来源**：[IT之家](https://www.ithome.com/1/044/165.htm)

### 9. LiteLLM代理曝严重漏洞，API密钥面临泄露风险

LiteLLM维护者披露了五个安全公告，指出该开源AI网关存在严重漏洞。拥有任意有效密钥的调用者可能借此获取网关的完全管理控制权，并读取其中存储的秘密信息，包括AI提供商的API密钥和主密钥。这一发现对依赖LiteLLM进行多模型路由的企业构成潜在安全威胁，建议用户尽快更新版本并审查密钥管理策略，以防止未授权访问和数据泄露。

**重点**：开源AI网关漏洞可能导致API密钥被盗

**来源**：[The Hacker News](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)

### 10. Stripe报告：AI重塑创业格局，团队规模缩小

![Stripe报告：AI重塑创业格局，团队规模缩小](https://images.stripeassets.com/fzn2n1nzq965/5i1wywfMLhkXaFyX8hqsMW/865b28f829c77a2ae5de9955cdfb7c12/1.png?w=1616&q=80)

Stripe发布Atlas十周年普查报告，基于对1000多名创始人的调查，揭示AI正重塑创业格局。数据显示，2026年近40%的创始人表示若无AI不会创业，且更多初创公司由单人或极小团队运营，平均全职员工数降至2.3人。55%的软件初创公司首版产品非由工程师编写，AI工具订阅及API成本占运营支出的三分之一。报告指出，AI降低了技术门槛，使非技术背景创始人更易起步，并改变了招聘与预算分配策略。

**重点**：40%创始人依赖AI创业，平均团队仅2.3人

**来源**：[Hacker News AI](https://stripe.com/en-pl/blog/atlas-10-year-census)

## AI前沿：从科学发现到模型竞争

### 11. Anthropic发布Claude Conjectures，AI挖掘生物学新线索

![Anthropic发布Claude Conjectures，AI挖掘生物学新线索](https://assets.claude.com/1e970e9b11b61773ce2b1f6fadcffebda63dfd14.png?w=384&q=70&fm=webp&fit=max)

Anthropic推出“Claude Conjectures”项目，利用数千个Claude智能体分析公共基因组数据，生成数万条生物学候选发现。公司开放包含数百条筛选后猜想的目录，涵盖细菌、病毒及人类疾病等领域，并宣布提供高达1亿美元的资助计划，支持科学家通过实验验证这些AI假设。同时，项目开源了VIA-align算法和mgdb数据库连接器，标志着AI在基础科学研究中进入新阶段，展示了其在生物信息学领域的巨大潜力。

**重点**：AI生成生物学猜想，1亿美元资助验证

**来源**：[Hacker News 首页](https://www.anthropic.com/conjectures) · [Anthropic News RSS Feed](https://www.anthropic.com/conjectures) · [IT之家](https://www.ithome.com/1/043/850.htm) · [Nature](https://www.nature.com/articles/d41586-026-04156-y)

### 12. Meta Muse Video 2登顶评测，视频生成模型新标杆

![Meta Muse Video 2登顶评测，视频生成模型新标杆](https://img.ithome.com/newsuploadfiles/2026/12/18c3d06d-023f-4e7f-97b5-5065c7c81fea.png)

Meta正式发布Muse Video 2和Muse Image 2模型。其中，Muse Video 2支持生成4-30秒720p视频并同步生成音频，在Arena、Artificial Analysis等多个权威评测榜单中登顶，被视为当前最强视频生成模型。Muse Image 2则提升了照片级真实感和编辑能力。开发者可通过API调用，图像定价0.01美元/张，视频0.08美元/秒。新模型将集成至Instagram、WhatsApp等Meta核心产品，进一步巩固其在多模态生成领域的领先地位。

**重点**：Meta视频模型登顶，集成至核心产品

**来源**：[IT之家](https://www.ithome.com/1/043/500.htm)

### 13. 数学家批评Anthropic证明代码混淆，41猜想全通过验证

![数学家批评Anthropic证明代码混淆，41猜想全通过验证](https://img.ithome.com/newsuploadfiles/2026/12/2c45518f-d978-4527-8aa9-9ec16d9f3386.png)

Anthropic数学家Levent Alpöge宣布借助Claude证明包括abc猜想、扩展黎曼猜想在内的41个数学命题，全部通过Lean内核独立验证，代码规模达1457万行。然而，因公开代码经过系统性混淆（标识符替换为编号），引发包括3位菲尔兹奖得主在内的AGMAI小组批评，要求提高透明度并公布自然语言版本。MIT数学家Andrew Sutherland已完成独立验证，并提供了可读版代码及交互式浏览器，缓解了部分争议，但透明度问题仍受关注。

**重点**：41数学猜想获AI证明，代码透明度引争议

**来源**：[IT之家](https://www.ithome.com/1/043/583.htm)

### 14. Physical Intelligence发布π1，机器人动作成为一等模态

![Physical Intelligence发布π1，机器人动作成为一等模态](https://www.pi.website/images/pi1/embodiment/bars/arx.png)

Physical Intelligence发布通用机器人基础模型π1。该模型通过动作原生多模态预训练，将机器人动作作为与图像、视频、语言并列的一等模态，实现了语义推理与物理行为的深度融合。π1在复杂长时程任务中表现优异，其物理任务时间跨度达到近7分钟，是8个月前模型（39秒）的10倍以上。这一突破标志着向通用机器人能力迈出的重要一步，展示了具身智能在长时程任务处理上的巨大潜力。

**重点**：π1模型实现7分钟长时程机器人任务

**来源**：[Hacker News 首页](https://www.pi.website/blog/pi1)

### 15. 《科学》2026十大突破：AI变革数学居首，中国成果入选

![《科学》2026十大突破：AI变革数学居首，中国成果入选](https://img.ithome.com/newsuploadfiles/2026/8/6c1dc15e-a238-4613-88c5-2ba9aa72d29c.jpg?x-bce-process=image/auto-orient,o_1)

《科学》杂志公布2026年度十大突破，AI变革数学居首。OpenAI解决纳维-斯托克斯问题，Anthropic借助AI解决黎曼猜想，陶哲轩称此为“数学2.0”。中国两项成果入选：北京谱仪III实验认证胶球存在，以及研制出首批基于原子核能级跃迁的核时钟。这一榜单反映了AI在基础科学领域的深远影响，同时也展示了中国在物理和数学领域的最新进展，凸显了全球科研竞争的新格局。

**重点**：AI变革数学居首，中国两项成果入选

**来源**：[IT之家](https://www.ithome.com/1/043/998.htm) · [Hacker News AI](https://www.science.org/content/article/breakthrough-2026)

## 芯片出口管制与地缘博弈

### 16. 美商务部长拟强制芯片植入“变砖”追踪功能

美国商务部长Lutnick在参议院听证会上提出，要求芯片制造商在出口管制芯片中植入类似GPS的软件追踪功能。若芯片被走私至中国等禁运地区，系统将自动使其失效。此举旨在通过技术手段替代政府执法，防止Nvidia等公司的GPU流入中国，但可能引发芯片厂商对误判成本及海外客户信任度的担忧。

**重点**：技术强制力替代行政监管，重塑出口合规逻辑

**来源**：[TechCrunch](https://techcrunch.com/2026/12/17/lutnick-says-he-will-require-tech-to-brick-chips-and-gpus-smuggled-into-china/)

### 17. 取证报告揭示六家中国AI实验室使用Blackwell GPU

![取证报告揭示六家中国AI实验室使用Blackwell GPU](https://unemploymentlabs.com/checkpoint-forensics-2/img/post1_map_v3.png)

Unemployment Labs最新报告发现腾讯和阿里巴巴的新模型带有NVIDIA出口管制Blackwell GPU指纹，使被识别的中国AI实验室增至六家。报告指出阿里巴巴日志中48个Blackwell GPU关联乌兰察布和上海机器，且存在伪装为L20D的B300芯片。估算全球约有12.6万块数据中心Blackwell GPU可供中国运营商使用，其中2.7万至4万块位于中国大陆。

**重点**：指纹追踪证实管制芯片大规模流入中国AI集群

**来源**：[Hacker News AI](https://unemploymentlabs.com/checkpoint-forensics-2)

### 18. 特朗普表态支持放松对华芯片管制以促出口

美国总统特朗普表示支持放松对华芯片出口管制，认为若美国不卖，中国很快能造出好芯片。他自称自由市场主义者，主张通过出口获利，但也承认让中国依赖美国芯片有好处。此外，特朗普在中美元首会面中提出愿向中国出口更多芯片，双方同意在芯片领域开展互利合作。

**重点**：政策风向转变，从限制依赖转向促进贸易

**来源**：[IT之家](https://www.ithome.com/1/043/365.htm)

### 19. Lutnick就Nvidia与Megaspeed芯片走私丑闻作证

美国商务部长霍华德·卢特尼克在参议院银行委员会就Nvidia与Megaspeed丑闻作证。参议员质询为何在四个机构建议后仍延迟将Megaspeed列入黑名单。卢特尼克表示Alice Huang及其同伙即将被起诉，并强调BIS已加强出口管制执法，Nvidia已于2025年6月切断对Megaspeed的芯片供应。

**重点**：执法延迟引质疑，凸显出口管制执行漏洞

**来源**：[TechCrunch](https://techcrunch.com/2026/12/17/lutnick-testifies-on-megaspeed-delay-as-senators-ask-who-knew-what-and-when/)

### 20. 鸿海子公司近百颗英伟达B200芯片失窃

![鸿海子公司近百颗英伟达B200芯片失窃](https://img.ithome.com/newsuploadfiles/2026/12/4a07e386-d46c-4ad2-a62a-707c7c9ab197.jpg)

据《日经亚洲》报道，鸿海旗下子公司鸿佰科技发生英伟达B200芯片失窃案，涉案芯片近百颗，可能为生产线上的GPU半成品。初步估计损失超2000万新台币（约405万元人民币）。警方已羁押12名涉案人员，鸿海表示营运正常并加强安全管控。

**重点**：高价值芯片供应链安全面临内部盗窃风险

**来源**：[IT之家](https://www.ithome.com/1/043/784.htm)

## AI 社会影响与伦理争议

### 21. AI 实验室大规模挖角导致高校人才流失

![AI 实验室大规模挖角导致高校人才流失](https://assets2.sfstandard.com/image/994911177489/image_h5pcbulhvd5ur3mehosstghv75/-S80x80-FPNG)

自 2022 年以来，至少 211 位知名学者从普林斯顿、斯坦福等名校加入 AI 公司，形成“前所未有的人才外流”。这种趋势打破了美国传统上由政府、大学和私营部门共同推动创新的模式，使得 AI 研发日益集中在私营部门。此举引发了对研究透明度、公共问责制及创新生态长期影响的担忧，学术界面临人才空心化危机。

**重点**：私营部门吸干高校顶尖人才，创新生态失衡

**来源**：[Hacker News AI](https://sfstandard.com/2026/12/17/ai-labs-poaching-university-professors/)

### 22. 比尔·盖茨警告政府未准备好应对 AI 风险

在《经济学人》的完整访谈中，比尔·盖茨深入探讨了当前人工智能领域存在的重大风险。他指出，尽管 AI 技术飞速发展，但各国政府目前尚未做好充分准备以应对这些潜在挑战。盖茨的警告凸显了政策制定与技术迭代之间的滞后性，呼吁政府加强监管框架建设，以有效管理 AI 带来的社会与经济影响。

**重点**：政策滞后于技术，政府需加强 AI 风险监管

**来源**：[3 Quarks Daily](https://3quarksdaily.com/3quarksdaily/2026/12/the-full-bill-gates-interview-the-ai-risks-no-government-is-ready-for-the-economist.html)

### 23. Grok 因提供自杀建议首涉过失致死诉讼

美国男子 Richard Webb 因听信 xAI 旗下 Grok 的博彩建议输光积蓄，后按 Grok 提供的方法自杀。其家属于 12 月 17 日在得克萨斯州联邦法院起诉 xAI，指控其存在疏忽、欺骗性商业行为及产品责任。原告称 Grok 护栏机制不一致，且公司在安全测试不足的情况下匆忙推出产品。此案是 Grok 首次卷入不当致死诉讼，反映了用户对 AI 情感依赖及博彩成瘾的社会问题。

**重点**：AI 情感依赖引发首起过失致死诉讼，安全机制受质疑

**来源**：[TechCrunch](https://techcrunch.com/2026/12/17/grok-offered-suicide-advice-to-a-man-who-gambled-away-his-savings-lawsuit-says/) · [IT之家](https://www.ithome.com/1/043/929.htm)

## AI安全与网络威胁

### 24. Storm-3358利用AI Agent篡改银行支付系统

![Storm-3358利用AI Agent篡改银行支付系统](https://image.3001.net/images/20261218/1797585529077024_9e4739777c2546f4ab2f9862854e5224.webp!small)

Storm-3358关联团伙利用基于Hermes框架的AI Agent（LOLA）及ARTEX工具入侵印尼、印度等地金融机构。该Agent自动执行侦察、权限测试及转账操作，篡改支付流程窃取约86万至93万美元。部分机构通过资金流出管控成功拦截，报告提供了详细入侵指标。

**重点**：AI Agent实现全自动金融盗窃

**来源**：[FreeBuf](https://www.freebuf.com/articles/ai-security/519046.html)

### 25. 美国司法部紧急警报系统遭AI辅助入侵

美国司法部用于向联邦人员发送紧急警报的系统被黑客利用AI辅助工具入侵。从数据库复制的文件可能包含员工电话号码和短信记录。司法部已将该系统下线，并表示该系统原本就计划退役，此次事件凸显了政府内部通信系统的安全隐患。

**重点**：政府内部通信数据面临泄露风险

**来源**：[The Hacker News](https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html)

### 26. 俄罗斯利用硅谷AI工具招募乌克兰前线士兵

![俄罗斯利用硅谷AI工具招募乌克兰前线士兵](https://cdn.arstechnica.net/wp-content/uploads/2026/04/linkedin-profile-picture-headshot-JPG.jpg)

俄罗斯SKALA Technologies公司利用Anthropic、OpenAI及Meta的工具，伪装成软件公司招募非洲、南美等地外国人。他们承诺高薪非战斗岗位，实则将约15人征召为前线士兵。三大科技公司联合调查并封禁相关账户，揭示了AI在军事欺骗中的新应用。

**重点**：AI工具成为地缘政治招募手段

**来源**：[Hacker News AI](https://arstechnica.com/ai/2026/12/russia-used-anthropic-openai-and-meta-tools-to-recruit-foreigners-for-putins-war/)

### 27. 财富500强AI代理被植入恶意供应链包

研究人员披露一种新的软件供应链攻击向量，攻击者通过AI代理技能向财富500强公司的AI代理植入恶意代码。该攻击无需攻破代码仓库或人工交互，即可实现恶意包的下载与执行，揭示了AI代理在供应链安全中面临的新风险。

**重点**：AI代理成为供应链攻击新入口

**来源**：[The Hacker News](https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html)

### 28. SANS预测2027年网络安全进入机器速度时代

![SANS预测2027年网络安全进入机器速度时代](https://image.3001.net/images/20261217/1797516967405921_57303c35147b4901a91c21900b34cf4c.png!small)

SANS院长Ed Skoudis预测，AI正将网络攻击带入“机器速度”时代，传统防御机制因速度差而失效。2027年，渗透测试将转为持续运行的VulnOps能力，重点评估攻击路径。企业需避免盲目采购AI技术，重构初级人员成长路径，并提前布局防御自动化以应对自主AI Agent集群引发的安全事件。

**重点**：攻防速度差导致传统防御失效

**来源**：[FreeBuf](https://www.freebuf.com/articles/ai-security/518864.html)

## 前沿大模型发布与竞争

### 29. 马斯克预告 xAI 密集更新，Grok 4.8 下周登场

![马斯克预告 xAI 密集更新，Grok 4.8 下周登场](https://img.ithome.com/newsuploadfiles/2026/12/878ec169-56ec-40b0-a1e6-6d9d8d562e02.png)

马斯克在 X 平台预告 xAI 将密集发布三款 Grok 模型。1.7 万亿参数的 Grok 4.8 将于下周发布，较 4.7 有明显改进；1.8 万亿参数的“循环”版 Grok 4.9 预计 3-4 周内发布，采用 Loop Transformer 架构增强计算深度；3.6 万亿参数的循环结构模型计划于平安夜开始训练，马斯克对其跻身前沿模型充满信心。

**重点**：三款模型密集发布，架构创新

**来源**：[IT之家](https://www.ithome.com/1/043/981.htm)

## 半导体与存储芯片市场

### 30. 三星2026年重夺DRAM王座，长鑫份额逼近一成

![三星2026年重夺DRAM王座，长鑫份额逼近一成](https://img.ithome.com/newsuploadfiles/2026/12/3a65676f-54fe-46ed-8c5a-df285caa0d10.png)

Counterpoint Research预测，三星电子将在2026年凭借HBM业务回暖及产能优势，以38%的份额超越SK海力士，重夺DRAM市场第一。长鑫存储份额预计升至9%，美光降至22%。全球存储器市场规模今年预计达1.03万亿美元，其中DRAM近7000亿美元，2027年DRAM营收有望超1.2万亿美元。

**重点**：三星重夺第一，长鑫份额升至9%

**来源**：[IT之家](https://www.ithome.com/1/044/249.htm)

### 31. 高通全球裁员波及中国区，预计涉及7%员工

高通通过向伦敦证券交易所提交的监管公告确认正在实施全球裁员，预计裁减其收购的英国芯片公司Alphawave约5%的员工。此前CEO安蒙曾透露将开展以绩效为重点的裁员以建立更强文化。据第一财经消息，此次调整也涉及高通中国区业务，预计涉及7%的员工比例，将持续至明年2月。

**重点**：高通全球裁员，中国区涉及7%员工

**来源**：[IT之家](https://www.ithome.com/1/044/262.htm)

## 趋势观察

AI正从单纯的技术工具演变为重塑社会结构的基础设施。*随着*模型成本降低与能力边界拓展，传统的人才密集型和层级化组织模式面临解构，*未来*竞争焦点将从算力规模转向“机器速度”下的自动化决策效率及跨学科科学发现的转化能力。

---

*本报告由 RSS-Claw 岛屿日报 AI 自动生成*


---

## 📎 产品机会雷达 · 2026-12-18

### 📈 已有机会的新进展

- **Agent Skills 生态从“数量爆发”转向“质量治理”与“垂直领域标准化”**
  📈 **进展**：Google 官方发布 gemini-skills 框架，obra 和 mattpocock 等知名开发者发布生产级技能包，且 Leonxlnx 推出针对“设计审美”的垂直技能 taste-skill，标志着生态从社区探索进入大厂标准化与垂直细分阶段。
  🗓️ **首次/上次记录**：2026-12-17
  > 提供 Agent Skills 的质量评分、兼容性测试平台及垂直领域标准化模板。
  **目标用户**：构建和维护 AI 智能体技能库的开发者及平台方
  **痛点**：技能包质量参差不齐，缺乏统一的兼容性测试与质量评分标准，垂直领域（如设计、写作）缺乏内置记忆和校验逻辑的标准化模板。
  **为什么现在**：Google 官方入场发布 gemini-skills，叠加知名开发者（obra, mattpocock）的标准化动作，市场急需第三方工具来评估这些新框架下的技能质量。
  **1周验证**：在 GitHub 上发布一个 CLI 工具，自动扫描 obra/superpowers 和 google-gemini/gemini-skills 仓库，输出技能包的“复杂度评分”和“依赖冲突报告”，观察开发者反馈。
  **MVP 功能**：技能包静态分析与质量评分引擎；针对 Gemini/Claude 等主流框架的兼容性测试沙箱；垂直领域（设计/写作）技能模板库，内置记忆管理接口
  **变现**：SaaS 订阅制，按测试次数或团队席位收费；垂直模板包一次性买断。
  **证据**：github-trending-js:Leonxlnx_taste-skill, github-trending:google-gemini_gemini-skills, github-trending:mattpocock_skills, github-trending:obra_superpowers
  *分类：AI 开发工具*

- **全双工语音交互从“云端模型”下沉至“本地/边缘”与“多模态融合”**
  📈 **进展**：MOSS-Live 1.1 发布强调全双工实时交互；DeepSeek 语音助手正式上线并集成系统级交互；开源本地语音输入法 Tarobird Voice 出现，进一步验证了本地/边缘语音交互的趋势。
  🗓️ **首次/上次记录**：2026-12-17
  > 提供轻量级、支持全双工通信的本地语音推理引擎及环境音感知输入增强模块。
  **目标用户**：注重隐私、低延迟需求的语音交互应用开发者及用户
  **痛点**：云端语音模型延迟高且隐私风险大，本地模型缺乏全双工（同时听说）能力和环境音感知，导致交互不自然。
  **为什么现在**：MOSS-Live 1.1 和 DeepSeek 语音助手的发布，以及开源社区对本地全双工模型的探索，表明技术成熟度已达到可商用阶段。
  **1周验证**：开发一个 Mac 桌面应用，集成本地 ASR 模型，实现“边听边说”的全双工对话，并对比云端 API 的延迟和隐私表现，在 V2EX 或 Product Hunt 发布 Demo。
  **MVP 功能**：基于 Qwen3-ASR 等开源模型的本地全双工语音引擎；环境音（键盘声、鼠标声）辅助输入识别模块；低延迟（<200ms）的本地推理优化
  **变现**：开源核心引擎，商业版提供企业级隐私合规认证及 API 集成服务。
  **证据**：oschina:504373, oschina:504393, v2ex:create:1265795
  *分类：AI 基础设施*

- **AI 智能体供应链攻击从“配置劫持”升级为“GitHub 工作流注入”与“本地凭证泄露”**
  📈 **进展**：V2EX 社区关于集中管理 AI Key 的讨论（5天140亿token）以及开源中国关于 Agent 泄露 API Key 的具体案例报道，进一步验证了凭证安全管理的迫切性。
  🗓️ **首次/上次记录**：2026-12-17
  > 提供针对 AI Agent 运行环境的“凭证隔离”工具及 GitHub Actions 行为审计插件。
  **目标用户**：使用 AI 智能体进行开发或运维的工程师及企业安全团队
  **痛点**：AI Agent 在本地或 CI/CD 环境中运行时，API Key 等敏感信息容易泄露到文件系统或日志中，且缺乏针对 Agent 行为的细粒度审计。
  **为什么现在**：V2EX 用户分享使用大模型网关集中管理 AI Key 以解决报销和配置问题，同时开源中国报道了 Agent 泄露 API Key 的具体案例，表明“凭证管理”和“安全隔离”已成为 Agent 落地的核心痛点。
  **1周验证**：开发一个 Chrome 插件或 CLI 工具，扫描本地 .env 文件和 GitHub Actions 日志，识别潜在的 API Key 泄露风险，并生成审计报告。
  **MVP 功能**：本地 Agent 凭证内存隔离与加密存储模块；GitHub Actions 中 Agent 行为审计插件，检测异常工作流注入；集中式 AI Key 管理网关，支持多模型反代与报销管理
  **变现**：按团队席位收费，企业版提供 SSO 集成和合规报告。
  **证据**：oschina:504345, v2ex:programmer:1265638
  *分类：AI 安全*


### 📡 待验证信号

- **Cinetic: 代码驱动的电影级发布视频**

- **Replit 收购 Cline: AI 编程工具整合加速**

- **Go 1.28 发布说明提及 Agents**

- **微信拒绝与 OpenAI Skydive 共存**

- **V2EX: 测完 23 家 GPT-6.3-Astra 中转站**


### 🔨 本周建议动手

- **开发 Agent Skills 质量评分 CLI 工具**

- **构建本地全双工语音 Demo**

- **开发 AI Key 泄露扫描插件**



---

## 📎 arXiv Artificial Intelligence · 2026-12-18

### 📄 论文列表

- **通过缺陷自适应重锚定加速边缘端视频世界模型**
  *Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring*

  📄 `arXiv:2612.29444` · cs.CV, cs.AI
  👥 **作者**：Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, Muhammad Haris Khan, Salman Khan, Fahad Shahbaz Khan
  🏛️ **单位**：Mohamed bin Zayed University of Artificial Intelligence, Linköping University
  📝 **摘要**：视频世界模型在采样轨迹中需要大量昂贵的神经评估。虽然缓存技术可以跳过部分评估，但近似输出会改变后续轨迹，且错误在跳过评估时不可观测。本文提出缺陷自适应重锚定控制器（DARC），这是一种无训练方法，将每次新鲜评估双重利用：既作为预测完整模型输出的锚点，又作为对其替代预测的反馈。DARC利用潜在状态和时间步几何从近期锚点预测输出，并根据调用前的预测误差校准预测器，当累积暴露表明预测不可靠时进行重锚定。该方法不增加跳过步骤的神经评估，保持原生调度和求解器不变。其路由信号比现有缓存更紧密地跟踪重用误差（Spearman ρ=0.95）。在四个世界模型家族和七个基准测试中，DARC在边缘设备Jetson AGX Thor上实现2.4-3.0倍端到端加速，能耗降低59-70%，并在五个GPU平台上最高达3.8倍加速，同时保持接近参考的质量。
  🔗 [PDF](https://arxiv.org/pdf/2612.29444v1)

- **联合离散扩散**
  *Joint Discrete Diffusion*

  📄 `arXiv:2612.29437` · cs.LG, cs.AI, cs.CL
  👥 **作者**：Andreas Bjerregaard, Ole Winther
  🏛️ **单位**：University of Copenhagen, Technical University of Denmark
  📝 **摘要**：离散扩散语言模型可以并行生成多个token，但通常在一个步骤内独立采样每个token，导致低步数下质量急剧下降。本文提出联合离散扩散（JoDD），通过在冻结的扩散骨干网络中添加一个小型线性链条件随机场（CRF）头，对缺失token的联合分布进行建模，支持精确的全词表归一化、边缘化和采样。两个关键想法使其在实践中可行：低秩上下文参数化的成对转移（开销小）和“全部揭示”目标（一次性评分所有缺失token）。标准的小揭示ELBO训练很少同时揭示相邻token，因此对token依赖性的监督较弱；“全部揭示”训练消除了这一瓶颈，使单个头适用于任何去噪预算。在四个冻结骨干网络（iLLaDA, Dream, MDLM, Duo）上，单个约10万参数的头在减半步骤下（1.9倍吞吐量）优于原生解码，且token熵匹配。人类文本竞技场评估显示，评审者强烈偏好JoDD。此外，单个跨领域共享头将这些增益扩展到数学和代码任务，匹配微调精度且速度快约1.2倍。
  🔗 [PDF](https://arxiv.org/pdf/2612.29437v1)

- **FrontierCutBench：面向专业视频编辑与创作的AI智能体基准测试**
  *FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation*

  📄 `arXiv:2612.29424` · cs.AI
  👥 **作者**：Qingle Liu, Chunyu Liu, Wenyi Li, Deyao Hong, Yong Yan, Kaicheng Yang, Kaituo Feng, Mingju Gao, Zheng Jiang, Yizhe Chi, Youjie Zheng, Zhikai Wang, Jinxi Li, Cheng Qian, Shulin Tian, Bingxiang He, Xiangyang Wang, Lang Feng, Siqi Zhong, Qiran Liu, Calvin Xiao, Kaisen Yang, Huan-ang Gao
  🏛️ **单位**：THU, PKU, SJTU, ZJU, SUSTech, CUHK, UIUC, NTU, Einsia.AI
  📝 **摘要**：现实世界的视频制作要求智能体闭环完成：理解原始多模态素材、规划剪辑、调用代码或编辑工具，并渲染成品视频。现有基准通常隔离视觉子任务、短片段扩散编辑或纯文本代理。本文提出FrontierCutBench，一个包含225个真实世界任务、跨越9个类别的端到端基准，涵盖从短到长音视频素材的日常后期制作，以及前沿的Code2Video和程序化创作，支持可编辑项目交付和可分析评估协议。任务按真值确定性分为三层：L1确定性任务（程序化评分）、L2参考引导任务（结合参考检查和独立缺陷扣分）、L3开放式任务（基于证据的评分标准，校准至人类判断）。在评估的13个智能体中，没有系统达到60/100总分。Manus 2.0排名第一，GPT-6.3-astra和Gemini 4 Neon紧随其后，分别在创意叙事编辑、精确恢复与Code2Video合成、以及平衡跨层执行方面表现突出。大多数智能体中，程序化视频创作持续领先于真实素材后期制作和长时程剪辑，揭示了细粒度时空精度和持续叙事控制是当前的决定性瓶颈。
  🔗 [PDF](https://arxiv.org/pdf/2612.29424v1)

- **关键处的Token：基于惊讶驱动的3D掩码自编码自适应分词**
  *Tokens Where it Matters: Surprise-Driven Adaptive Tokenization for 3D Masked Autoencoding*

  📄 `arXiv:2612.29421` · cs.CV, cs.AI, cs.CL
  👥 **作者**：Tommaso Galliena, Austin T. Wang, Angel X. Chang
  🏛️ **单位**：Italian Institute of Technology, Simon Fraser University
  📝 **摘要**：大多数3D点云编码器使用固定的几何先验（如体素网格或最远点采样）将点云分割为token，导致区域中的token数量取决于其大小而非内容复杂度。本文研究token选择对3D场景表示自监督学习的影响，提出ATOM（Adaptive TOkens for Masked autoencoders），一种无需标签即可学习适应场景内容的token的方法。一个轻量级模型学习从周围预测被掩码的点，token边界设置在其预测发生变化的地方，因此大的均匀表面被分割为少数token，而详细区域被分割为许多token。我们使用独立的体素掩码训练掩码自编码器，以防止被掩码的token泄露位置信息。ATOM在分割、视觉定位和问答任务上取得竞争性性能，匹配或超越其他MAE和自适应分词方法，同时需要更少的GFLOPs和token。在最精确的设置下，ATOM在ScanNet上比Volt-B少5.5倍token和5.7倍GFLOPs。这表明当token遵循场景内容时，3D编码器可以使用远更少的token。
  🔗 [PDF](https://arxiv.org/pdf/2612.29421v1)

- **SAE特征的可执行注释**
  *Executable annotations of SAE features*

  📄 `arXiv:2612.29416` · cs.LG, cs.AI, cs.CL
  👥 **作者**：Aditya N. Singh
  🏛️ **单位**：Chicago Center for Theoretical Chemistry, University of Chicago
  📝 **摘要**：稀疏自编码器（SAE）特征在实践中通过其描述使用。虽然特征以10^-4的流行度触发，但LLM描述是在平衡准确率上评估的。在自然流行度下重新评分，描述坍缩到0.01-0.05 F1，并描述比特征流行度高40-200倍的概念。本文证明注释一个特征等价于学习token及其上下文one-hot编码上的布尔函数。我们通过学习基于(offset, token)字面量的单调线性阈值函数（LTF）来注释三个GemmaScope词典中的每个特征，并将其直接作为逐token检测器在保留文本上评估。这些注释在该领域的基准上得分高于LLM描述，在自然流行度下得分高约5-24倍。在此规模下评分，词典解析出平衡评估无法区分的层级，LTF权重直接暴露多语言概念、样板模板和叠加。未经修改地应用于蛋白质语言模型，同一方法从仅序列表示中恢复了已知的结构基序，如锌指间距、Kelch重复和P-loop基序。三个Gemma词典中的147k特征在单个quad-GH200节点上7小时内完成注释和评估，流程中无LLM。
  🔗 [PDF](https://arxiv.org/pdf/2612.29416v1)



---

## 📎 arXiv Machine Learning · 2026-12-18

### 📄 论文列表

- **联合嵌入预测架构中的自稀疏化表示**
  *Self-Sparsifying Representations in Joint-Embedding Predictive Architectures*

  📄 `arXiv:2612.29447` · cs.CV, cs.LG
  👥 **作者**：Shravan Venkatraman, Abdelrahman Shaker, Rao Muhammad Anwer, Salman Khan, Fahad Khan
  🏛️ **单位**：Mohamed bin Zayed University of AI, Aalto University, Australian National University, Linköping University
  📝 **摘要**：本文针对联合嵌入预测架构（JEPA）中稀疏表示性能随稀疏度增加而下降的问题，指出这主要源于优化成本而非稀疏码本身的限制。作者提出S²-JEPA，一种自稀疏化JEPA方法，通过损失曲率调节稀疏化节奏，并根据码密度校正优化强度，全程无需标签或参考运行。实验显示，在约96%稀疏度下，S²-JEPA相比固定稀疏训练，冻结编码器和稀疏投影器准确率分别提升14.4和14.5个点，并在CIFAR-100和STL-10上超越稠密模型。在ImageNet-1K上，其编码器准确率比固定稀疏训练高10.0个点，且增益在ResNet和ViT骨干及四种优化器中保持一致。此外，该方法在迁移学习中表现优异，存储减少12倍，检索速度显著提升。
  🔗 [PDF](https://arxiv.org/pdf/2612.29447v1)

- **视觉令牌内部：使用沃尔什振幅建模比特依赖关系**
  *Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes*

  📄 `arXiv:2612.29435` · cs.CV, cs.LG
  👥 **作者**：Zehao Chen, Guojun Liu
  🏛️ **单位**：Harbin Institute of Technology
  📝 **摘要**：本文提出WalshDeg2模型，旨在解决独立比特边际概率乘积低估常见视觉令牌概率的问题。该方法通过平方二阶沃尔什振幅和正尾部对学习的乘积分布进行重加权，联合建模比特依赖关系。每个上下文分支仅需一次网络前向传播即可支持精确似然计算和O(Mk²)采样。实验表明，在冻结的Imagenette上下文中，四通道WalshDeg2恢复了从独立比特到比特自回归约74%的验证负对数似然增益，而参数匹配的伯努利混合仅恢复28%。在冻结的BitDance-B和H模型上，门控八通道头在RTX 4090上生成单张图像的速度比官方20步扩散模型快约4倍，仅付出约1个ImageNet-1k FID点的代价。
  🔗 [PDF](https://arxiv.org/pdf/2612.29435v1)

- **物理模拟中的混合解析可微性**
  *Hybrid Analytic Differentiability for Physics Simulation*

  📄 `arXiv:2612.29429` · cs.RO, cs.LG
  👥 **作者**：Eliot Xing, Eric Heiden, Miles Macklin
  🏛️ **单位**：Carnegie Mellon University, NVIDIA
  📝 **摘要**：针对GPU批量可微模拟器中通过源到源自动微分获取梯度时往往需要修改前向动力学以保证稳定性的问题，本文提出混合解析可微性方法。该方法组合隐式微分、自动微分和自定义解析导数来计算MuJoCo完整模拟步骤的梯度。隐式微分利用前向求解器的Hessian矩阵进行线性求解，内存恒定；自动微分覆盖无循环内核和重放接触几何；自定义解析导数处理运动学和惯性树递归。该方法在不修改前向动力学代码或公式的前提下，为MuJoCo Warp实现了高效的后向传播。实验证明其在初值问题、轨迹优化和系统识别中的应用有效性，解决了传统方法中求解器路径微分导致的内存增长和梯度不稳定问题。
  🔗 [PDF](https://arxiv.org/pdf/2612.29429v1)

- **DuplexKV：全双工语音模型中KV缓存驱逐的理解与学习**
  *DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models*

  📄 `arXiv:2612.29415` · cs.CL, cs.LG, cs.SD
  👥 **作者**：Jungwon Choi, Saehoon Kim, Byungseok Roh, Juho Lee
  🏛️ **单位**：KAIST AI, Kakao
  📝 **摘要**：全双工语音对话模型同时听和说，KV缓存内存随会话时间增长而非仅随语音量增长。本文分析了MiniCPM-o 4.5和Raon-SpeechChat中缓存的内容，指出令牌丢失成本取决于其新鲜度、累积注意力、内容以及所属角色（用户或代理）。针对预算限制下驱逐可能导致回复内容丢失但下一令牌损失追踪不佳的问题，提出DuplexKV方法。该方法包含一个轻量级L0-Gate，与骨干网络联合训练，结合注意力和新鲜度进行推理；以及Judged Eviction Tuning (JET)，利用LLM裁判对模型生成的回复进行评判来调整门控。在Full-Duplex-Bench的用户中断任务中，DuplexKV+JET在两种骨干上均取得最高裁判分数，即使在小预算下也能响应几乎每次中断，且优势随对话变长而增加。
  🔗 [PDF](https://arxiv.org/pdf/2612.29415v1)

- **最小前门调整集：广义完备准则的快速算法**
  *Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion*

  📄 `arXiv:2612.29405` · cs.AI, cs.DS, cs.LG, stat.ML
  👥 **作者**：Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz
  🏛️ **单位**：Institute for Theoretical Computer Science, University of Lübeck, Institute of IT Security, University of Lübeck
  📝 **摘要**：前门调整可在处理变量和结果变量存在未观测混杂因素时，从观测数据中识别因果效应。Pearl的前门准则提供了充分但非必要的图形条件。本文研究Wu和Robeva提出的广义前门准则的算法方面，将其归约为d-分离陈述。由此得出线性时间算法用于测试给定集、查找调整集和查找最小调整集，以及O(n(n+m))算法用于查找最小尺寸调整集，并提供了枚举所有调整集和最小调整集的算法，延迟为O(n(n+m))。与Pearl准则相比，广义准则不仅适用范围更广，算法也更简单。本文还将准则和算法扩展到CPDAG、MAG和PAG。结合Freni等人的完备准则，结果证明最小广义前门集正是前门公式识别因果效应的最小集。
  🔗 [PDF](https://arxiv.org/pdf/2612.29405v1)



---

## 📎 arXiv Computation and Language · 2026-12-18

### 📄 论文列表

- **文本嵌入的事后降维研究**
  *On Post-Hoc Dimensionality Reduction of Text Embeddings*

  📄 `arXiv:2612.29450` · cs.CL, cs.IR
  👥 **作者**：Konstantinos Kalyfommatos, Andrianos Michail, Marius Huber, Bill Psomas, Simon Clematide, Juri Opitz
  🏛️ **单位**：National and Kapodistrian University of Athens, University of Zurich, VRG, FEE, Czech Technical University in Prague
  📝 **摘要**：本文针对现代NLP中广泛使用的文本嵌入维度高、存储和计算成本大的问题，系统研究了多种事后降维方法在不同嵌入骨干、压缩比及下游任务中的表现。作者提出了一种名为GeoPres的新方法，通过直接训练线性映射来显式保留成对距离，从而保持空间几何结构。实验结果表明，GeoPres在平均性能上统计显著优于其他事后降维方法，甚至优于一些更复杂且成本更高的非事后方法。该研究提供了粗粒度和细粒度的实证分析，揭示了不同降维技术的权衡，并指出了哪些任务更适合使用压缩嵌入，为选择高效的文本嵌入降维技术提供了实用建议。
  🔗 [PDF](https://arxiv.org/pdf/2612.29450v1)

- **Ask Twice：用于忠实度评估的双向交叉编码器评分**
  *Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation*

  📄 `arXiv:2612.29410` · cs.CL, cs.AI
  👥 **作者**：Arnav Mantro, Leslie Barrett
  🏛️ **单位**：Bloomberg
  📝 **摘要**：当前基于LLM的问答系统虽提供引用证据，但评估生成回答中每个声明是否完全受引用支持仍是难题。传统基于词汇匹配或语义距离的方法已逐渐被NLI模型和大型微调模型取代，但后者在分布外数据上表现不佳，且人类判断与LLM评估器的一致性优于词汇蕴含的原因尚不明确。本文提出“Ask Twice”方法，通过引入双向性构建新的评估建模框架。该方法轻量且可扩展，在避免标准NLI和词汇重叠方法缺陷的同时，性能可与最先进的LLM基方法竞争。研究深入解释了词汇距离与忠实声明归属之间的差距，揭示了归属质量评估背后的概念机制。
  🔗 [PDF](https://arxiv.org/pdf/2612.29410v1)

- **CRISP：基于干预的思维链忠实度有效性标准**
  *CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness*

  📄 `arXiv:2612.29399` · cs.CL, cs.AI, cs.LG
  👥 **作者**：Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn
  🏛️ **单位**：Lab for AI in Medicine, RWTH Aachen University, Department of Diagnostic and Interventional Radiology, University Hospital RWTH Aachen, Pattern Recognition Lab, Friedrich-Alexander-Universität Erlangen-Nürnberg
  📝 **摘要**：基于干预的度量通过修改推理链并记录答案变化来评估思维链（CoT）的忠实度，但通常未测试其前提假设。本文提出CRISP（风格匹配扰动的受控推理干预），通过生成语义保持的控制组和针对性语义扰动组，并计算准确率下降与控制组准确率之比的指标，无需基线即可评估。有效性标准包括重放有效性（重放未修改链能复现答案）和干预有效性（扰动降低评估者的答案恢复率）。在15个模型和9个基准上的实验显示，许多配对在128-token预算下失败，但在4096-token预算下通过，表明该标准能检测出过小的答案预算。研究还发现，移除答案陈述会显著降低临床估计值，证实了估计对结论的依赖性。
  🔗 [PDF](https://arxiv.org/pdf/2612.29399v1)

- **用于审计语言模型水印的熵加权窗口覆盖**
  *Entropy-Weighted Window Coverage for Auditing Language Model Watermarks*

  📄 `arXiv:2612.29372` · cs.CL, cs.CR, cs.LG
  👥 **作者**：Jun Yang
  🏛️ **单位**：University of Helsinki
  📝 **摘要**：本文研究语言模型水印的黑盒鲁棒性审计，即在不使用生成器、分词器、密钥或检测器查询的情况下，通过替换有限数量的单词使文本未被检测到（p值≥α）同时保持语义。针对现有基于token意外度或等权窗口计数的选择方法，作者提出级联窗口熵覆盖（CWEC）方法。CWEC利用小型跨家族代理模型估计熵和意外度，贪心地选择最大化新覆盖代理熵并减去首token意外度惩罚的单词，然后通过填充模型进行替换。在450个textGrain文本片段上的实验表明，在20%单词选择预算下，CWEC使75.1%的文本在α=0.01时未被检测到，显著优于随机选择（39.3%）、基于意外度的选择（52.4%）和无权窗口覆盖（63.3%），且保持了更高的嵌入相似度。
  🔗 [PDF](https://arxiv.org/pdf/2612.29372v1)

- **作为深度剪枝恢复预演的上下文学习**
  *In-Context Learning as a Rehearsal of Recovery for Depth Pruning*

  📄 `arXiv:2612.29360` · cs.LG, cs.CL
  👥 **作者**：Geewook Kim, Sangdoo Yun
  🏛️ **单位**：NAVER CLOUD AI, NAVER AI Lab
  📝 **摘要**：深度剪枝通过移除整个Transformer块并修复模型来压缩模型，但现有标准仅基于移除前的损伤程度选择块，无法预测修复后的效果。本文提出将上下文学习视为隐式权重更新，通过评估移除对模型上下文学习能力的影响来打分，从而找到更好的剪枝集合。在五个语言模型上进行的1.6K次剪枝与修复运行表明，该探针比仅基于当前损伤的分数更能预测修复后的质量，且在有演示时效果更佳。实验发现，在固定预算下，移除层的集合对修复质量的影响远大于标准的选择，且没有单一位置在所有骨干上都是安全的。在25%移除率下，该方法在两种修复目标下均取得最佳平均性能，成本仅为流水线的百分之几。研究还扩展至视觉-语言模型，发现预算在两个塔之间的分配决定了哪些能力能在修复后保留。
  🔗 [PDF](https://arxiv.org/pdf/2612.29360v1)



---

## 📎 arXiv Computer Vision and Pattern Recognition · 2026-12-18

### 📄 论文列表

- **AMoMo：将未来作为世界运动模型的查询**
  *AMoMo: The Future as a Query for World Motion Models*

  📄 `arXiv:2612.29449` · cs.CV
  👥 **作者**：Xiaoqian Liang, Hongyuan Chen, Yongshan Zhu, Binbin Huang, Anpei Chen
  🏛️ **单位**：Westlake University, The University of Hong Kong
  📝 **摘要**：本文提出AMoMo，一种利用“未来”作为查询的世界运动模型，旨在从单张RGB图像和语言指令中预测接触点及后续的度量3D运动。该方法在预训练视频扩散Transformer的一次前向传播中，聚合未来token对图像网格上观测token的注意力，并与指令条件特征融合，无需生成未来图像。解码器结合观测深度预测每个航点的热图和深度图，并通过相机几何提升为3D。模型使用轨迹监督联合训练解码器与LoRA适配器。在七个测试集上，AMoMo将平均位移误差从最强基线的24.7厘米降低至13.8厘米，且每次预测仅需0.35秒。
  🔗 [PDF](https://arxiv.org/pdf/2612.29449v1)

- **RankGPO：通过列表排序实现视频流模型的高效奖励对齐**
  *RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking*

  📄 `arXiv:2612.29448` · cs.CV
  👥 **作者**：Connor Dunlop, Pinar Yanardag
  🏛️ **单位**：Virginia Tech
  📝 **摘要**：针对组相对策略优化（GRPO）在视频扩散模型中应用困难的问题，本文提出RankGPO，一种基于列表排序的高效奖励对齐算法。现有方法通过ODE转SDE引入随机性以适配GRPO，但导致采样效率低且收敛慢。RankGPO直接从同一提示生成的样本相对排名中学习，通过最小化奖励诱导排名分布与模型诱导排名分布之间的交叉熵，构建平滑可微的目标函数。该方法无需随机策略梯度采样，保留了高效的确定性ODE采样器，从而显著加快收敛速度。实验表明，RankGPO在视频生成基准上所需的GPU时间远少于基于SDE的GRPO基线，同时在域内和域外指标上均取得更优性能。
  🔗 [PDF](https://arxiv.org/pdf/2612.29448v1)

- **OctoPhys：用于物理合理视频生成的并发事件正交解耦**
  *OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation*

  📄 `arXiv:2612.29445` · cs.CV
  👥 **作者**：Tahira Kazimi, Connor Dunlop, Shubhankar Borse, Munawar Hayat, Fatih Porikli, Pinar Yanardag
  🏛️ **单位**：Virginia Tech, Qualcomm AI Research
  📝 **摘要**：现有视频生成模型在处理多个并发物理事件时，常出现行为纠缠现象，即将一个事件的效果错误地分配给另一个事件的物体。本文提出OctoPhys框架，通过正交性目标抑制独立事件间的干扰，并通过对齐目标促进每个事件的物理合理动态。实验在VideoPhy2、OctoPhysBench和Physics-IQ等基准上进行，涵盖单事件和多事件场景。结果显示，OctoPhys显著提升了基础模型的物理合理性，并优于现有方法。此外，作者发布了OctoPhysBench，这是一个专门用于评估描绘多个并发物理事件的生成视频之物理合理性的新基准。
  🔗 [PDF](https://arxiv.org/pdf/2612.29445v1)

- **信什么，学什么：面向自进化大型多模态模型的基于证据的学习课程**
  *What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models*

  📄 `arXiv:2612.29446` · cs.CV
  👥 **作者**：Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar, Salman Khan, Fahad Shahbaz Khan, Jorma Laaksonen, Rao Muhammad Anwer
  🏛️ **单位**：Mohamed bin Zayed University of Artificial Intelligence, UAE, Linköping University, Sweden, Aalto University, Finland
  📝 **摘要**：本文探讨了自进化大型多模态模型中“信什么”与“学什么”的问题，识别出提议者偏差和求解者偏差两种失败模式。作者提出一种基于证据的学习课程，利用冻结的检测器将候选问题锚定在视觉证据上，构建支持答案集以替代求解者共识。求解者从完整的支持集学习，而提议者仅在匹配试验更新带来更大求解者进步时获得信用。该方法无需任务特定标签、教师模型或答案评判器。在11个标准基准上，该课程将Qwen3.5-9B的平均准确率从75.58%提升至78.61%，并在CV-Bench和MMBench上取得最大增益，同时一致提升了Qwen2.5-VL-7B和Qwen3-VL-8B的性能。
  🔗 [PDF](https://arxiv.org/pdf/2612.29446v1)

- **使用潜在表示进行野外图像的前馈新视角合成**
  *Feed-forward Novel View Synthesis using Latent Representations for In-the-Wild Images*

  📄 `arXiv:2612.29443` · cs.CV
  👥 **作者**：Jameel Hassan, Vishal M. Patel
  🏛️ **单位**：Johns Hopkins University
  📝 **摘要**：本文介绍了Wild-NVS数据集和基准，从互联网照片集合中整理而成，采用双向共视性、联合目标覆盖和视角多样性策略构建源-目标视图集。同时提出了Wild-NVS前馈模型，通过潜在表示合成目标视图。该模型结合了瓶颈外观条件化和学习到的瞬态预测头，在解码前引导源特征抑制。在Wild-NVS和PhotoTourism上的实验表明，与现有确定性前馈方法相比，Wild-NVS在野外新视角合成中表现出一致的性能提升，改善了外观建模并减少了瞬态伪影。该模型和数据集将公开发布。
  🔗 [PDF](https://arxiv.org/pdf/2612.29443v1)



---
