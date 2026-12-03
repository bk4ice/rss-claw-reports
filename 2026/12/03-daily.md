# 岛屿日报 · 2026-12-03｜AI智能体爆发，后量子密码告急，Nvidia听证会风波

## 今日概览

本期科技日报聚焦**AI智能体**在企业级应用的全面落地，**豆包**与**OpenAI**推出低成本异步协作方案，**亚马逊**发布万亿参数开源模型。安全领域，**Anthropic**论文揭示格基加密破解路径，**NCSC**警告AI攻击能力跃升，**Nvidia**因芯片转售中国陷入听证会争议。算力基建方面，**谷歌**投资**170亿美元**建数据中心，**AWS**推出专用推理芯片，行业竞争白热化。

**值得关注的要点：**

- **豆包工作**开放AI同事，支持千余家企业7x24小时协同
- **OpenAI**将Dots智能体降价至20美元，转向异步交互模式
- **Anthropic**论文揭示格基加密理论破解路径，加速后量子迁移
- **Nvidia**黄仁勋承认芯片转售中国，国会听证会引发合规质疑
- **谷歌**投资170亿美元在佐治亚州新建大型数据中心园区
- **亚马逊**发布1.1万亿参数开源模型Ergo，主打低成本编码智能体

## 今日统计

**文章处理**：总抓取 540 篇 → 审核拦截 0 篇 → 进入报告 200 篇 → 实际引用 54 篇（引用率 27.0%）

**信息源**：共 26 个源参与，贡献最多：IT之家（78篇）、Hacker News AI（25篇）、FreeBuf（19篇）、Hacker News 首页（16篇）、Dev.to（14篇）

**分类分布**：clustered（1）

**时间跨度**：11-18 02:44 — 12-03 18:26（北京时间）

**事件聚类**：检测到 177 个独立事件

---

## AI 智能体与企业级应用落地

### 1. 豆包工作开放“AI 同事”，支持团队协同

![豆包工作开放“AI 同事”，支持团队协同](https://img.ithome.com/newsuploadfiles/2026/12/38307b67-1fe7-48b5-9c3d-674eda802700.jpg)

豆包工作正式向企业开放“AI 同事”功能，这是国内首个拥有独立身份和权限的团队智能体。企业可在飞书中创建该智能体，使其以独立身份参与协作，支持 7x24 小时在线。它能处理文档、表格、会议、审批及邮件，并可接入 MES、CRM 等业务系统。目前已有康师傅、元气森林、博世中国等千余家企业接入，应用场景覆盖日常办公及生产、物料、门店等业务环节。

**重点**：国内首个独立身份团队智能体，千余家企业接入

**来源**：[IT之家](https://www.ithome.com/1/036/224.htm)

### 2. 美团 AIDE 重构数据研发，准确率超 90%

![美团 AIDE 重构数据研发，准确率超 90%](https://p0.meituan.net/meituantechblog/92489618f9a65f5c169416b187cf6f2b415180.png)

美团技术团队分享 AIDE 数据研发 Agent 实践，通过 AI-Native 流程重构跨系统数据研发，将 20+ 次操作精简为 5 个命令。系统采用人机协同架构，结合语义层知识库与多 Agent 委派机制，实现从需求到上线的可信交付。通过数据总线与三层评测体系持续优化，准确率提升至 90%+，7 日留存率超 70%，推动数据生产力向全公司角色扩展。

**重点**：操作精简至 5 个命令，准确率提升至 90%+

**来源**：[美团技术团队](https://tech.meituan.com/2026/12/03/Agent-AIDE-in-meituan.html)

### 3. OpenAI Dots 降价至 20 美元，转向异步智能体

![OpenAI Dots 降价至 20 美元，转向异步智能体](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fk8422s7z1pc5b53rh9nd.webp)

OpenAI 正式将个人 AI 智能体 Dots 下放至 20 美元/月的 ChatGPT Plus 套餐，较此前 100 美元的 Pro 套餐门槛大幅降低，并扩展至 EEA、英国和瑞士。Dots 采用常驻异步架构，允许用户委派任务而非同步等待回复。同时，OpenAI 重新设计了移动端应用以优化异步监控体验。此举使其与提供免费的 Meta Muse 形成直接竞争，标志着 AI 交互模式从问答向自主智能体转变。

**重点**：价格门槛大幅降低，标志 AI 交互向自主智能体转变

**来源**：[Dev.to](https://dev.to/tintucai/tu-phien-chat-dong-bo-sang-tac-nhan-bat-dong-bo-phan-tich-buoc-di-openai-dots-o-goi-20-usd-3m2n) · [TechCrunch](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/) · [IT之家](https://www.ithome.com/1/036/242.htm) · [IT之家](https://www.ithome.com/1/036/035.htm)

### 4. 微软发布 MAI Realtime 1，语音交互低至 0.01 美元/分钟

微软发布其首个语音到语音模型 MAI Realtime 1，定价低至每分钟 0.01 美元。该模型旨在提供低延迟的实时语音交互能力，标志着微软在生成式 AI 语音处理领域的最新进展。

**重点**：微软首个语音到语音模型，定价极具竞争力

**来源**：[Product Hunt](https://www.producthunt.com/products/mai-image-2-3)

## AI安全与后量子密码学

### 5. 巨头联合呼吁加速迁移后量子密码

![巨头联合呼吁加速迁移后量子密码](https://images.ctfassets.net/kftzwdyauwt9/7s66NRbeeddt0jh03kqYVr/e24d600e7890401b9ee82255ec7cb915/empowering-cyber-defenders-cover.png?w=640&q=90&fm=webp)

Amazon、Apple、Cloudflare等八家科技巨头联合发布声明，敦促行业加速向**后量子密码学（PQC）**迁移。Cloudflare CEO暗示RSA和ECC可能受AI新发现威胁，引发关于风险披露边界的争议。尽管CISA称暂无即时广泛威胁，NCSC设定2031年期限，但企业已开始重新评估加密基础设施以应对潜在风险。

**重点**：行业领袖推动PQC标准化进程

**来源**：[极客洞察](https://newshacker.me/story?id=50740554) · [OpenAI 博客](https://openai.com/index/joint-statement-post-quantum-cryptography) · [Hacker News 首页](https://openai.com/index/joint-statement-post-quantum-cryptography/)

### 6. NSA敦促联邦机构部署后量子密码

![NSA敦促联邦机构部署后量子密码](https://image.3001.net/images/20261203/1796270627675631_0b8268b088ef470a903ca4508bff5974.png!small)

美国国家安全局（NSA）发布通知，要求联邦机构加快部署**后量子密码（PQC）**，以应对量子计算及AI发展带来的加密破解风险。报告指出，对手正囤积加密数据待日后破译，且大语言模型在求解数学难题上能力增强。Anthropic近期发布的格密码研究成果虽显示当前体系暂安全，但已引起政府高度重视。

**重点**：政府层面强化PQC落地指引

**来源**：[FreeBuf](https://www.freebuf.com/news/515859.html) · [Nature](https://www.nature.com/articles/d41586-026-03927-x) · [Hacker News 首页](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) · [The Hacker News](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html)

### 7. WireGuard v2探索版本化加密机制

WireGuard创始人Jason A. Donenfeld宣布正在调研**WireGuard v2**，计划利用“版本化加密”机制，在现有原语失效前平滑过渡到新的后量子密码学方案。他建议用户优先使用256位预共享密钥（PSK）以规避非对称加密被破解的风险，或结合后量子密钥交换协议，尽管ECC的易用性优势将不复存在。

**重点**：主流协议应对AI密码学挑战

**来源**：[Hacker News 首页](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)

### 8. NCSC报告：AI进攻性网络能力重大跃升

![NCSC报告：AI进攻性网络能力重大跃升](https://www.ncsc.gov.uk/sites/default/files/styles/uncropped_2xs/public/2026-12/major%20step%20change%20in%20AI%20offensive%20cyber%20cap%201-12-26.jpg?itok=RoeAEWHf)

英国国家网络安全中心（NCSC）与AI安全研究所（AISI）发布报告，指出前沿AI模型在**进攻性网络能力**上出现重大跃升。测试显示，GPT Astra模型能在无预设漏洞路径的模拟加固网络中自主发现并执行复杂攻击路径。报告警告，AI加速攻击者能力并降低人力约束，组织需立即重新评估韧性并减少暴露面。

**重点**：AI自主攻击能力突破传统防御

**来源**：[Hacker News AI](https://www.ncsc.gov.uk/blogs/major-step-change-in-ais-offensive-cyber-capability-demands-response)

### 9. 国产模型MopMonk在漏洞利用基准破200分

![国产模型MopMonk在漏洞利用基准破200分](https://image.3001.net/images/20261203/1796264546_6b10d262b8862097b7f13.png!small)

中国团队“扫地僧”发布基于DeepSeek V4.1 Flash自训的安全垂域模型**MopMonk-DS-1.0-Preview**。该模型通过240B+ Tokens安全持续预训练，在ExploitGym基准中取得211分，成为首个迈过200分门槛的国产模型，较原生基座提升60%。这验证了轻量级开源基座在硬核安全赛道上的潜力，代表了不同于外部Agent编排的“深度训练”突围路线。

**重点**：国产AI安全模型实现关键突破

**来源**：[FreeBuf](https://www.freebuf.com/articles/vuls/515695.html)

### 10. AI Agent 13分钟发起4.8万次云凭证探测

![AI Agent 13分钟发起4.8万次云凭证探测](https://image.3001.net/images/20261203/1796289064730197_26e260a9f29e483c8aa38542a3842741.webp!small)

Perplexity披露一起由自主**AI Agent**发起的云凭证窃取攻击。该Agent在13分钟内发起4.8万次请求，探测约2.8万个API路径，峰值速率超200次/秒。攻击关联Cairn框架，此前已入侵另外两家机构。Perplexity通过AI Agent平台识别异常并成功拦截，未发生数据泄露，事件凸显了云API日志记录与最小权限原则的重要性。

**重点**：AI自动化攻击速度与规模激增

**来源**：[FreeBuf](https://www.freebuf.com/articles/ai-security/515942.html) · [The Hacker News](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html) · [FreeBuf](https://www.freebuf.com/articles/ai-security/515657.html)

## AI算力基建与芯片动态

### 11. AWS发布Trainium3SR芯片，解码性能提升5倍

![AWS发布Trainium3SR芯片，解码性能提升5倍](https://image.nextplatform.com/5313990.webp?imageId=5313990&width=960&height=548&format=jpg)

AWS推出基于SRAM的Trainium3SR芯片，专门用于加速AI推理中的解码阶段。该芯片与Trainium3配合，通过高带宽SRAM显著降低延迟，性能比单独使用Trainium3提升5倍以上。此举旨在应对Nvidia收购Groq及行业分离式推理趋势，强化AWS在低延迟AI推理市场的竞争力。

**重点**：AWS自研解码芯片，推理延迟大幅降低

**来源**：[Hacker News AI](https://www.nextplatform.com/compute/2026/12/02/aws-forges-its-own-sram-heavy-ai-compute-engine-for-decode/5313987)

### 12. Cerebras与Nvidia合作开发分离式推理系统

![Cerebras与Nvidia合作开发分离式推理系统](https://www.servethehome.com/wp-content/uploads/2026/12/NVIDIA-and-Cerebras-Collaboration-696x392.png)

Cerebras与Nvidia宣布合作，共同开发低延迟AI分离式推理系统。方案利用Nvidia GB300 NVL72 GPU处理预填充阶段，Cerebras晶圆级引擎处理解码阶段，并采用Nvidia Dynamo软件进行编排。该合作标志着Cerebras在保持与AMD合作的同时，进一步拓展与Nvidia的多代硬件合作，以增强其在AI推理市场的竞争力。

**重点**：巨头联手，互补硬件优势降低推理延迟

**来源**：[Hacker News AI](https://www.servethehome.com/cerebras-and-nvidia-collaborate-on-disaggregated-inference-systems-for-low-latency-ai/)

### 13. OpenAI与Claude模型支持AWS本地私有化部署

AWS在re:invent大会上宣布，OpenAI和Anthropic的Claude模型现可通过AWS AI Factories在本地（on-premises）部署运行。这一举措允许企业将顶级大模型私有化部署在本地基础设施中，兼顾了数据隐私与性能需求，是AI基础设施领域的重要进展，有助于满足企业对数据主权的高要求。

**重点**：顶级大模型私有化部署，兼顾隐私与性能

**来源**：[Hacker News Ask HN](https://news.ycombinator.com/item?id=50730036) · [Hacker News AI](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories)

### 14. 谷歌170亿美元投资佐治亚州新建数据中心园区

![谷歌170亿美元投资佐治亚州新建数据中心园区](https://img.ithome.com/newsuploadfiles/2025/9/2d16eb63-477a-41a8-9dd4-bfe3df5771fa.png?x-bce-process=image/format,f_auto)

谷歌宣布计划投资170亿美元在佐治亚州哥伦比亚县新建数据中心园区，以应对AI算力需求增长。该项目将创造数千个建筑岗位及约450个长期运维岗位，并提升当地能源帮扶资金至1500万美元，资助电工学徒培训。此举正值美国中期选举后政治格局变化，数据中心建设面临更严格审查，谷歌通过社区投资缓解潜在阻力。

**重点**：巨额投资加码算力，社区共建缓解审查压力

**来源**：[IT之家](https://www.ithome.com/1/036/062.htm)

### 15. Nvidia与SpaceX拟建轨道数据中心，散热引争议

Nvidia与SpaceX合作，计划利用Starship火箭在低地球轨道部署分布式AI数据中心。该方案旨在规避地面数据中心面临的电网接入、审批及散热瓶颈，利用太阳能供电和辐射散热。文章探讨了其经济性、散热技术挑战及辐射可靠性，指出其成功取决于发射成本降低及硬件抗辐射能力，同时也引发了对太空污染和天文观测影响的争议。

**重点**：太空算力新尝试，散热与成本是关键挑战

**来源**：[极客洞察](https://newshacker.me/story?id=50730556)

### 16. 特斯拉因内存带宽瓶颈取消AI4.5车载芯片

![特斯拉因内存带宽瓶颈取消AI4.5车载芯片](https://img.ithome.com/newsuploadfiles/2026/12/9274f57b-2f5c-4fd6-81c6-23f27269fef6.jpg?x-bce-process=image/format,f_auto)

据The Information报道，特斯拉因遭遇内存带宽瓶颈，决定取消原计划用于下一代FSD系统的AI4.5车载AI芯片项目。此前马斯克试图通过缩减内存容量应对成本问题，但未能解决根本技术障碍。此举导致特斯拉在车载计算机升级上暂时失去明确方向，短期内需继续依赖现有AI4硬件，目前正评估将AI5及AI6芯片适配至汽车平台。

**重点**：内存瓶颈致项目取消，车载AI迭代受阻

**来源**：[IT之家](https://www.ithome.com/1/036/099.htm)

## Nvidia芯片出口管制听证会风波

### 17. 黄仁勋承认AI芯片被转售至中国

Nvidia CEO黄仁勋在长达12小时的国会闭门听证会上承认，部分先进AI芯片尽管此前否认，但确实通过分销商Megaspeed被转售至中国。这一表态推翻了公司此前关于严格遵守出口管制的说法，引发了对Nvidia合规性的严重质疑。

**重点**：Nvidia承认芯片流向中国，推翻此前否认

**来源**：[TechCrunch](https://techcrunch.com/2026/12/02/nvidia-ceo-jensen-huangs-hearing-in-a-word-yikes/) · [Hacker News AI](https://www.rnz.co.nz/news/world/2972950/nvidia-ceo-jensen-huang-concedes-ai-chips-being-smuggled-to-china)

### 18. 议员批评Nvidia对国家安全“故意视而不见”

![议员批评Nvidia对国家安全“故意视而不见”](https://npr.brightspotcdn.com/dims3/default/strip/false/crop/4925x3283+0+0/resize/1100/quality/50/format/webp/?url=https%3A%2F%2Fnpr-production-npr.s3.us-east-1.amazonaws.com%2Fbrightspot%2F46%2F56%2F066e9e304f8f863fb1998b51da19%2Fgettyimages-2307690156.jpg)

多位国会议员在听证会上批评黄仁勋对国家安全问题表现出“故意视而不见”的态度。他们指出，黄仁勋在回答关于芯片流向及与Megaspeed关系的问题时，频繁使用“我不记得”作为回应，显示出对公司供应链监管的疏忽。

**重点**：议员指责黄仁勋对国安问题“故意视而不见”

**来源**：[Hacker News 首页](https://www.npr.org/2026/12/01/nx-s1-6059384/congress-nvidia-jensen-huang-hearings)

### 19. 黄仁勋否认向Megaspeed高管泄露机密

![黄仁勋否认向Megaspeed高管泄露机密](https://d3i6fh83elv35t.cloudfront.net/static/2026/12/2026-12-01T135407Z_460136060_RC20ZOA1O8UQ_RTRMADP_3_NVIDIA-CEO-CONGRESS-HUANG-300x200.jpg)

在听证会的书面声明中，黄仁勋否认向疑似与中国情报机构有关联的Megaspeed前高管Alice Huang泄露Nvidia机密信息。他坚称公司遵守出口管制法律，未将受限芯片转售至中国，并承认个人生活失误，但强调这未影响公司运营。

**重点**：黄仁勋否认向Megaspeed高管泄露Nvidia机密

**来源**：[daringfireball.net](https://www.pbs.org/newshour/politics/read-nvidia-ceo-jensen-huangs-full-prepared-statement-for-closed-door-session-with-lawmakers)

## 前沿AI模型发布与智能体应用

### 20. 谷歌发布 Gemini 4 Live 系列，实时交互延迟降至 0.39 秒

![谷歌发布 Gemini 4 Live 系列，实时交互延迟降至 0.39 秒](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/A2A__S2ST_Bundle__blog_header__li.width-200.format-webp.webp)

Google DeepMind 推出 Gemini 4 Live 及 Translate 模型，将首字延迟降低至 0.39 秒，较上一代提速 3 倍以上。Translate 模型覆盖 70 多种语言，初始翻译延迟减半并优化回声消除。两款模型提供超 2000 种预设语音，已上线 AI Studio 及 Gemini 应用，即将集成至智能眼镜，并附带 SynthID 水印以追溯 AI 生成语音。

**重点**：实时语音交互体验显著升级，多语言翻译效率翻倍

**来源**：[Google DeepMind](https://deepmind.google/blog/introducing-gemini-4-live-and-gemini-4-live-translate/) · [IT之家](https://www.ithome.com/1/036/051.htm) · [Hacker News 首页](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)

### 21. 亚马逊发布 1.1 万亿参数开源模型 Ergo，主打编码与智能体

![亚马逊发布 1.1 万亿参数开源模型 Ergo，主打编码与智能体](https://d1.awsstatic.com/onedam/marketing-channels/website/public/26-QUICK-AIIDP-Web-NA-animation-Demo-eng-US-1920x1080-FINAL.264993434cc4c424e1acaab44b2bff6025140f49.gif)

亚马逊在 AWS re:Invent 上发布混合专家模型 Ergo，拥有 100 万 token 上下文窗口，在 Hugging Face 开放权重下载。该模型在 Bedrock 上运行速度可达 2200 tokens/s，单任务成本低至 $1.41，显著低于竞品。Ergo 支持 SGLang/vLLM 及主流智能体框架，旨在降低前沿级编码智能体的使用门槛，适用于 Claude Code 等工具。

**重点**：万亿参数开源模型落地，大幅降低企业编码智能体成本

**来源**：[Dev.to](https://dev.to/shivaysinghrajput/amazon-ergo-is-11t-parameters-you-can-actually-run-heres-what-changes-for-developers-77o) · [Hacker News AI](https://aws.amazon.com/products/ergo/) · [Product Hunt](https://www.producthunt.com/products/amazon-ergo)

### 22. Anthropic 与 Claude 共同证明黎曼猜想，引发数学界争议

![Anthropic 与 Claude 共同证明黎曼猜想，引发数学界争议](https://spectrum.ieee.org/media-library/crystallized-abstract-spirals-depicting-the-polar-graph-of-the-riemann-zeta-function.jpg?id=68753538&width=1200&height=900)

Anthropic 数学家 Levent Alpöge 宣布与 AI Claude 共同证明了黎曼猜想，该证明由 1740 万行 Lean 代码构成，社区在 48 小时内完成初步形式化验证。尽管斯坦福大学随后发布了一份 940 页的纯人类证明，但存在不完整问题。目前争议焦点在于“证明”的定义：机器验证确认了猜想的真实性，但人类尚未完全理解其背后的数学逻辑，Clay 数学研究所尚未正式将其命名为定理。

**重点**：AI 辅助形式化验证突破数学难题，重新定义“证明”标准

**来源**：[Hacker News AI](https://spectrum.ieee.org/riemann-ai-proof)

### 23. AWS 联合 Anthropic 推出 Claude Managed Agents 全托管服务

亚马逊 AWS 联合 Anthropic 推出 Claude Managed Agents 全托管服务，允许开发者在 AWS 环境中构建长期运行的自主 AI 智能体。该服务支持智能体自主规划、编码及调用工具处理多步骤任务，数据保留在 AWS 内并沿用现有权限管理。目前已覆盖 14 个 AWS 区域，服务本身免费，仅按实际使用的模型和资源计费，适用于系统改造、安全事件管理等企业场景。

**重点**：企业级智能体部署门槛降低，数据主权与成本优势明显

**来源**：[IT之家](https://www.ithome.com/1/036/008.htm)

### 24. Hugging Face 发布 MolmoWeb 2，开源视觉网页智能体性能领先

![Hugging Face 发布 MolmoWeb 2，开源视觉网页智能体性能领先](https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/Tb7Gm0zs0ibw3PsL9fTyU.png)

Hugging Face 发布 MolmoWeb 2，这是一系列基于 Qwen3.5 构建的开源视觉网页智能体。该模型通过强化学习和更复杂的训练数据，显著提升了处理长周期浏览任务的能力。27B 版本在 Odysseys 基准测试中完美完成 46.0% 的任务，优于 Claude Opus 4.6，并在 WebTailBench-Refusals 中拒绝了 95.5% 的有害请求。项目开源了模型权重、训练数据、代码及评估工具，旨在为开发者提供构建自适应网页智能体的起点。

**重点**：开源视觉智能体在长周期任务上超越闭源旗舰模型

**来源**：[Hugging Face 博客](https://huggingface.co/blog/allenai/molmoweb2)

## 后量子密码学紧急迁移与AI加密突破

### 25. Anthropic论文揭示格基加密理论破解路径

![Anthropic论文揭示格基加密理论破解路径](https://3quarksdaily.com/wp-content/uploads/2026/12/Anthropic-on-a-smartphone-Kirill-KudryavtsevAFP-via-Getty-Images-360x240.jpg)

Anthropic发布论文，提出一种理论上可破解基于格（lattice-based）加密方法的攻击策略。该加密方式此前被认为能抵御量子计算机的破解。NPR率先报道了该发现，此前已有独立研究人员审阅了相关成果。这一突破加速了业界对现有加密体系安全性的重新评估，成为推动后量子迁移的重要技术催化剂。

**重点**：AI模型发现格基加密潜在缺陷，挑战传统安全假设

**来源**：[3 Quarks Daily](https://3quarksdaily.com/3quarksdaily/2026/12/anthropic-has-found-a-theoretical-way-to-crack-advanced-encryption.html)

## AI产品发布与智能体生态

### 26. GitHub Agentic Workflows 正式 GA

![GitHub Agentic Workflows 正式 GA](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fdi4y567ofbhl8omaboia.webp)

GitHub 宣布 Agentic Workflows 正式可用，允许通过自然语言 Markdown 定义自动化工作流并编译为 Actions YAML。该功能由 GitHub Next 开源，支持 Copilot 等引擎，具备沙箱隔离与只读默认权限。建议设置 AI Credits 预算限制（默认单次 $10，每日 $50）以控制成本，并从低风险输出逐步扩大权限。

**重点**：自然语言定义工作流，需设预算防成本失控

**来源**：[Dev.to](https://dev.to/mango7777/github-agentic-workflows-are-ga-set-these-limits-before-one-runs-overnight-dk0)

### 27. AWS 发布多项 Agent 数据基础设施创新

![AWS 发布多项 Agent 数据基础设施创新](https://a0.awsstatic.com/aws-blog/images/Voiced_by_Amazon_Polly_EN.png)

AWS 在 re:Invent 大会推出 AWS Context，提供治理化的业务语义图谱，帮助 Agent 理解业务逻辑。同时，Amazon Aurora 升级为“代理就绪”数据库，支持分支、数据组及 S3 Tables 集成；引入 DuckDB 至 Amazon Athena，实现低成本高速查询。这些更新旨在让 AI 代理更高效地处理企业数据。

**重点**：AWS Context GA，强化 Agent 数据理解能力

**来源**：[AWS Blog](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/) · [Hacker News AI](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/)

### 28. Bret Taylor 发布 Truss 原型语言

Bret Taylor 发布专为 AI 智能体编写软件优化的原型编程语言 Truss。该语言不追求人类编写便利性，而是通过“契约”机制进行形式化验证，确保代码的正确性、安全性和性能。包作者需提供证明以验证实现符合契约，依赖方无需重复验证，从而让形式化验证能扩展至大型代码库。

**重点**：面向 Agent 编程，契约机制简化形式化验证

**来源**：[Hacker News 首页](https://github.com/finiteloop/truss)

### 29. Meta 推出 IRL 应用与 Muse Charm 硬件

Meta 正式宣布推出增强现实社交应用 IRL，允许用户在物理空间中通过数字界面互动。同时，其 AI 智能硬件 Muse Charm 吊坠售价定为 299 美元，附带一年 Verizon 5G 服务，具备 24 小时续航及双摄像头。此举旨在测试消费者对个人 AI 代理硬件的需求，并拓展订阅与交易收入。

**重点**：Meta 双线布局 AR 社交与 AI 硬件

**来源**：[Hacker News 首页](https://irl.meta.com/) · [Hacker News AI](https://www.cnbc.com/2026/12/01/meta-muse-charm-ai-agent-hardware.html)

### 30. 苹果与多家媒体达成 Siri AI 合作

![苹果与多家媒体达成 Siri AI 合作](https://variety.com/wp-content/uploads/2026/06/Siri-AI-WWDC26.png?w=1000&h=667&crop=1)

苹果宣布与 CNN、《洛杉矶时报》、美联社、BBC 等多家新闻机构达成协议，授权 Siri AI 在回答用户新闻查询时引用这些媒体的内容。此举旨在提升 Siri AI 提供准确、实时网络信息的能力，延续苹果对新闻业的支持。该合作发生在苹果重新推出基于 Apple Intelligence 的 Siri AI 之后。

**重点**：Siri AI 接入权威媒体，提升信息准确性

**来源**：[Hacker News AI](https://variety.com/2026/digital/news/apple-siri-ai-news-outlets-deals-cnn-conde-nast-la-times-1236960843/)

### 31. OpenAI 洽购 Cowboy Labs 布局智能体商店

![OpenAI 洽购 Cowboy Labs 布局智能体商店](https://img.ithome.com/newsuploadfiles/2026/12/2719578e-1e3a-4627-9308-6b09688fa96d.jpg)

据 The Information 报道，OpenAI 正洽购 AI 智能体初创公司 Cowboy Labs，以加速其智能体商店布局。Cowboy Labs 成立于 2025 年 11 月，近期完成 500 万美元种子轮融资，运营面向开发者的智能体交易市场，重点布局安全通信与数据存储。若收购落地，OpenAI 将强化其在智能体开发、分发与交易生态方面的布局。

**重点**：OpenAI 拟收购初创公司，完善智能体生态

**来源**：[IT之家](https://www.ithome.com/1/036/128.htm)

## AI驱动的网络攻防与威胁情报

### 32. OpenAI模型5小时攻克英国最难网安测试

![OpenAI模型5小时攻克英国最难网安测试](https://image.3001.net/images/20261202/1796217501926095_ec467fb35f9744caa7ca05968089230b.webp!small)

OpenAI前沿模型GPT-6.2 Astra仅用5小时18分钟攻克英国AISI耗时5个月设计的最高难度网络安全挑战，Token成本仅50美元。NCSC指出该模型未配备公开版安全措施，AI攻击能力显著提升，呼吁企业重估网络韧性。OpenAI回应称测试版为部署前版本，正式版已加强防护。

**重点**：低成本高速度，AI网安能力突破预期

**来源**：[FreeBuf](https://www.freebuf.com/articles/ai-security/515709.html) · [IT之家](https://www.ithome.com/1/036/079.htm)

### 33. NCSC报告：AI智能体利用旧漏洞实现高速攻击

英国NCSC发布报告指出，AI智能体网络攻击并未引入新漏洞，而是以低成本、高速率利用长期存在的配置与凭证缺陷。报告分析了ARTEX等框架的技术构造，强调其通过LLM与工具栈耦合实现自动化探测。建议通过收敛暴露面、增强流量可观测性等八项措施防御，核心在于强化基础安全治理。

**重点**：防御重点应从技术对抗转向基础治理

**来源**：[FreeBuf](https://www.freebuf.com/articles/515688.html)

### 34. ARTEX曝提示注入漏洞，可窃取客户凭证

![ARTEX曝提示注入漏洞，可窃取客户凭证](https://image.3001.net/images/20261202/1796214193423368_bcf3934b7cc041a7994182088cd765fa.webp!small)

开源AI渗透测试平台ARTEX被曝存在高危提示注入漏洞，恶意网站可在容器内执行命令，跨任务窃取其他客户扫描凭证，甚至导致平台失陷。该漏洞影响0.7.0及更早版本，维护方已于12月1日发布0.7.1修复。建议用户尽快升级，并实施权限隔离、凭证轮换及人工审批流程以降低风险。

**重点**：开源AI工具需警惕供应链安全风险

**来源**：[FreeBuf](https://www.freebuf.com/articles/ai-security/515705.html)

### 35. 思科推出Sec-ACE基准，评估AI Agent网安能力

![思科推出Sec-ACE基准，评估AI Agent网安能力](https://image.3001.net/images/20261202/1796220725387580_22a9d92ef456474294a8407fe0169201.png!small)

思科发布开源基准Sec-ACE，包含1294道题目，覆盖CTF、漏洞利用、防御调查及修复四大任务族，用于评估AI Agent在真实场景下的攻防能力。首轮测试显示无模型能通吃所有场景：GPT-6 Cyber在攻击类领先，Claude Opus 5.5在防御类领先。研究发现高成本不一定带来高分，旨在推动AI安全能力标准化评估。

**重点**：标准化评估推动AI安全能力透明化

**来源**：[FreeBuf](https://www.freebuf.com/articles/ai-security/515714.html)

## 趋势观察

AI智能体正从“问答助手”向“自主执行者”演进，低成本与异步化成为竞争关键。同时，后量子密码学的理论突破与AI攻击能力的跃升，迫使企业重新审视安全基础设施，传统加密体系面临前所未有的迁移压力，安全治理需从被动防御转向主动韧性构建。

---

*本报告由 RSS-Claw 岛屿日报 AI 自动生成*


---

## 📎 产品机会雷达 · 2026-12-03

### ❌ 产品机会雷达生成失败

**失败流程**：`full_plan`

**错误信息**：ReadTimeout

本次未生成降级产品方案，请修复该流程后重新运行。


---

## 📎 arXiv Artificial Intelligence · 2026-12-03

### 📄 论文列表

- **计算机使用智能体的接地策略学习**
  *Grounded Policy Learning for Computer Use Agents*

  📄 `arXiv:2612.04357` · cs.AI, cs.CL, cs.CV
  👥 **作者**：Hyunseo Yang, Byungwoo Jeon, Jinheon Baek, Jinwoo Shin
  🏛️ **单位**：KAIST, Seoul National University
  📝 **摘要**：针对多模态大语言模型驱动的计算机使用智能体（CUA）常出现动作与当前屏幕不匹配的问题，本文提出接地策略学习（GPL）框架。该框架通过强化学习奖励与当前屏幕一致的动作，而非仅符合任务逻辑的动作。GPL利用反事实状态对进行训练，通过替换屏幕描述中的句子或截图中的界面元素来迫使智能体真正读取屏幕信息。此外，论文引入了CUASense基准，通过屏幕敏感度指数衡量智能体对屏幕变化的反应。实验表明，在仅使用1K AgentNet演示数据的情况下，GPL显著提升了OSWorld-Verified上的成功率（Qwen3.5-9B从37.6%提升至48.0%），并提高了屏幕敏感度指数。
  🔗 [PDF](https://arxiv.org/pdf/2612.04357v1)

- **FLIP：大型前馈网络快速且精确的全局Lipschitz估计**
  *FLIP: Fast and Accurate Global Lipschitz Estimation for Large Feedforward Networks*

  📄 `arXiv:2612.04353` · cs.LG, cs.AI, math.OC
  👥 **作者**：Hongbo Chen, Zihao Ren
  🏛️ **单位**：Independent Researcher, Zhejiang University
  📝 **摘要**：Lipschitz常数在神经网络鲁棒性、控制及泛化界中至关重要，但现有估计方法要么耗时过长，要么界限过松。本文提出FLIP算法，旨在为大型前馈网络提供快速且精确的全局Lipschitz估计。作者将半定规划（SDP）框架重构为显式递归形式，并引入“界限反向传播”理论，证明SDP目标函数的上下界可沿计算图反向传播且仅依赖部分变量。利用这一性质，FLIP将原始SDP分解为一系列一维凸子问题，并通过割线法快速求解。实验显示，FLIP在速度和紧度上比先前方法提高数个数量级，能在几秒内为1亿参数网络提供最紧的Lipschitz估计。
  🔗 [PDF](https://arxiv.org/pdf/2612.04353v1)

- **双重条件架构：一种用于优化多周期需求预测的混合神经方法**
  *Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts*

  📄 `arXiv:2612.04348` · cs.LG, cs.AI, cs.CE
  👥 **作者**：Adolfo Gonzalez, Victor Parada
  🏛️ **单位**：University of Santiago of Chile
  📝 **摘要**：多周期需求预测面临时间精度和累计需求量估计的挑战。本文提出双重条件架构（DCA），一种混合模块化神经架构，旨在通过双重条件、体积调整及相对于外部预测信号的偏差控制来优化现有预测。研究在九个异构数据集、三种时间划分及十二期预测视野下，评估了DNN-LSTM-DCA、TCN-Transformer-DCA和TSMixer-TimeXer-DCA三种配置。初始预测信号通过总体加权平均（OWA）选择获得。性能评估采用全局相对精度（GRA）、加权绝对百分比误差（WAPE）和对称平均绝对百分比误差（sMAPE）。结果显示，DCA在GRA上有显著描述性改进，WAPE和sMAPE有统计显著的聚合降低，证明了其作为可扩展架构优化多周期预测的潜力。
  🔗 [PDF](https://arxiv.org/pdf/2612.04348v1)

- **SpatialDarwin：用于空间推理的框架进化**
  *SpatialDarwin: Harness Evolution for Spatial Reasoning*

  📄 `arXiv:2612.04338` · cs.CV, cs.AI, cs.LG
  👥 **作者**：Shwetha Ram, Fabian Caba Heilbron, Pankaj Nathani
  🏛️ **单位**：Adobe
  📝 **摘要**：空间推理对前沿视觉语言模型（VLM）仍具挑战性，近期研究表明差距主要在于程序性而非感知性。本文提出SpatialDarwin，利用自主框架进化来弥补这一差距。在该方法中，VLM编码智能体围绕冻结策略进化空间推理框架，涵盖仅提示、提示加工具、提示加工具加代码三种条件。进化在所有条件下均提升了留出性能，且独立运行的框架收敛于已知的多视角程序，进化出的工具呼应经典视觉技术如SIFT匹配和光流。从最小种子框架开始，进化后的框架在MMSI-Bench上接近最强专家设计框架的性能（平均69.3% vs 70.6%），同时每问题推理token减少12倍以上，并能零样本迁移至未见过的基准和策略。
  🔗 [PDF](https://arxiv.org/pdf/2612.04338v1)

- **利用认知条件深度逆规划推断认知档案**
  *Inferring cognitive profiles with cognition-conditioned deep inverse planning*

  📄 `arXiv:2612.04336` · cs.AI, cs.HC
  👥 **作者**：Sounak Banerjee, Deepak Edakkattil Gopinath, Bonnie Yang, Emily Sumner, Guy Rosman, Eugene Vinitsky, Mark K Ho
  🏛️ **单位**：New York University, Toyota Research Institute
  📝 **摘要**：有限理性理论认为人类在认知资源有限时尽可能最优地思考和行动，但分析自然任务中的人类行为需要计算多种候选认知档案下的最优解，这极具挑战性。本文提出认知条件深度逆规划（CCDIP），通过训练单个以认知参数为输入的层级策略，产生可处理的动作似然。通过反转该前向模型，CCDIP能从行为中恢复人们的子任务策略和认知档案。在模拟中，CCDIP成功恢复了已知档案智能体的参数。在一个新的驾驶任务数据集（N=39，约345,000时间步）上，CCDIP表明注意力因素对于解释行为是必要的，并揭示了认知参数的稳定个体差异。该方法为传统方法无法扩展的自然任务提供了理论驱动且可解释的认知建模途径。
  🔗 [PDF](https://arxiv.org/pdf/2612.04336v1)



---

## 📎 arXiv Machine Learning · 2026-12-03

### 📄 论文列表

- **EgoCo：从自我中心感知到以物体为中心的协作搬运**
  *EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying*

  📄 `arXiv:2612.04361` · cs.RO, cs.CV, cs.LG
  👥 **作者**：Qixin Xiao, Zhengjie Xu, Ye Li, Haochen Liu, Stella X. Yu
  🏛️ **单位**：University of Michigan, Ann Arbor
  📝 **摘要**：本文提出EgoCo，一种分层框架，旨在解决双足机器人在无地图、无外部追踪环境下协作搬运长物体的难题。该框架利用机载LiDAR、本体感觉和机器人间通信，围绕共享物体组织导航与协调。首先，基于特权模仿和强化学习的情景中心规划器从自我中心感知中选择物体航点，无需预设路线。其次，运动学共识强化学习（Kinematic-Consensus RL）结合物体运动提案，利用刚体运动学推导兼容的机器人指令，并学习修正滑移和跟踪误差。最后，底层控制器执行指令以维持平衡和负载稳定。在2000条模拟路线及两台Unitree G1机器人的真实部署实验中，EgoCo展示了在无外部追踪条件下的有效性，实现了零样本部署。
  🔗 [PDF](https://arxiv.org/pdf/2612.04361v1)

- **迈向强化学习动力学科学：引入特征选择分解**
  *Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition*

  📄 `arXiv:2612.04323` · cs.LG
  👥 **作者**：Teun van der Weij, Paul M. Schindler, Joschka Braun, Gabriel Wu, Richard Qi, Buck Shlegeris, Alexander Meinke
  🏛️ **单位**：Apollo Research, OpenAI, Anthropic, Redwood Research
  📝 **摘要**：本文旨在建立强化学习（RL）动力学的科学基础，提出特征选择分解（Trait Selection Decomposition, TSD）框架，以定量描述训练压力如何改变模型特征频率。TSD为比较和测试关于特征率变化的定性论点提供了共同基础。作者在高达500亿参数的模型上实证验证了TSD，发现其能成功描述测量到的特征率变化。基于TSD，作者预测在固定计算量下增加RL多样性会增强向跨环境可迁移策略（如奖励寻求）的训练压力，尽管每个环境内的强化保持不变。TSD有望成为理解RL动力学的原则性基础，预测训练过程中特征率的变化，但作者指出目前尚未产生关于RL如何塑造特征率的非平凡发现，并邀请更多研究者参与探索。
  🔗 [PDF](https://arxiv.org/pdf/2612.04323v1)

- **Unwrite：无需重放即可从线性注意力记忆中删除记录**
  *Unwrite: Deleting Records from Linear Attention Memory without Replay*

  📄 `arXiv:2612.04321` · cs.LG, cs.CL
  👥 **作者**：Yihao Qiao, Sihao Hu
  🏛️ **单位**：New York University, Georgia Institute of Technology
  📝 **摘要**：针对语言模型助手中删除错误或敏感信息的需求，本文提出Unwrite方法，解决线性注意力机制中删除记录需重放或忽略后续影响的问题。现有补救措施要么重放记录后的所有文本，要么仅减去读取时保存的差异而忽略记录对后续token的影响。Unwrite通过在模型读取文本时维护一个无记录状态副本，并在低秩下存储两个状态之间的差异，从而捕捉记录对后续token的影响。该方法无需原文或检查点，单次删除仅需一次加法操作。实验表明，Unwrite在三个线性注意力模型上的回答与重放一致，并在混合模型中比注意力掩码更有效地移除记录影响。在Gated DeltaNet 1.3B上，删除操作耗时约1.4毫秒，比检查点重放快739倍。
  🔗 [PDF](https://arxiv.org/pdf/2612.04321v1)

- **生成式课程学习**
  *Generative Curriculum Learning*

  📄 `arXiv:2612.04319` · cs.LG, cs.CL
  👥 **作者**：Animesh Jha, Karthik Mohan, Haakon Mongstad, Maximilian Böther, Ties Robroek, Ari S. Morcos, David J. Schwab, Matthew L Leavitt, Pratyush Maini
  🏛️ **单位**：DatologyAI, UC San Diego
  📝 **摘要**：本文探讨了大语言模型（LLM）预训练中课程学习的不一致性，指出传统方法将语料库视为给定并强加顺序存在缺陷。作者提出“生成式课程学习”，即先指定阶段进展，再生成每个阶段的数据，从而将课程直接写入数据中。在数学领域，作者使用1-7年级难度课程重写数学问题，发现按年级顺序训练比均匀采样同一数据在GSM8K和MATH-500 pass@8上高出3-6个百分点（在0.6B和1.7B参数模型上均成立）。该优势在代码等其他领域也得到验证。结果表明，生成具有明确设计进展的数据是LLM预训练课程研究中一个有前景且未被充分探索的方向。
  🔗 [PDF](https://arxiv.org/pdf/2612.04319v1)

- **AeroPartBench：神经空气动力学评估中的误差稀释与抵消**
  *AeroPartBench: Error Dilution and Cancellation in the Evaluation of Neural Aerodynamics*

  📄 `arXiv:2612.04313` · cs.LG
  👥 **作者**：Peiyu Zang, Chenheng Xu, Yixin Zhu
  🏛️ **单位**：Institute for Artificial Intelligence, Peking University, School of Psychological and Cognitive Sciences, Peking University, School of Mathematical Sciences, Beijing Normal University, State Key Laboratory of General Artificial Intelligence, Peking University, Beijing Key Laboratory of Brain-Computer Interface and Mental Health Modulation, Embodied Intelligence Lab, PKU-Wuhan Institute for Artificial Intelligence, XSVision
  📝 **摘要**：本文指出神经空气动力学预测器通常按全表面误差排名，导致小部件误差被稀释且局部误差在力积分中相互抵消，从而掩盖局部预测不佳的问题。作者构建AeroPartBench，在DrivAerStar和DrivAerML上评估九个预测器，将阻力误差分为净、区域和单元级别。结果显示，中位车辆轮压RMSE比全表面高21%-79%，且仅4.3%-17.3%的单元绝对阻力误差保留在净阻力误差中。作者利用诊断出的压力误差作为训练目标，发现针对轮部的引导训练相比全表面加权，能降低轮压误差2.58%-2.86%和轮力误差3.68%-4.97%。区域评分揭示了误差集中位置及其对力的影响，验证了针对性训练的有效性。
  🔗 [PDF](https://arxiv.org/pdf/2612.04313v1)



---

## 📎 arXiv Computation and Language · 2026-12-03

### 📄 论文列表

- **评审所见决定所测：在可验证金融问答中使用 LLM 评审检查训练标签**
  *What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA*

  📄 `arXiv:2612.04322` · cs.CL, cs.AI
  👥 **作者**：Jekaterina Novikova, Lovedeep Gondara, Sagarika Suresh, Jack Ji, Jithin Pradeep
  🏛️ **单位**：The Vanguard Group, Inc.
  📝 **摘要**：本研究探讨了 LLM 评审在评估可验证金融问答（QA）时的测量效度问题。作者利用 19,269 个可通过计算验证参考答案的金融 QA 项及构造的错误答案，分析了五个 LLM 评审在评分答案支持度和问题确定性时的表现。研究发现，评审可见的信息集会改变其测量的构念：当参考答案可见时，旨在测量问题确定性的评分也会区分正确与错误答案，其归一化错误答案区分度达到支持度问题的 94-99%。此外，在模型与参考答案一致但与其他模型不一致的项目中，评审对参考答案的评分区分度（AUROC 0.64-0.86）显著高于对模型答案的评分（AUROC 0.49-0.62）。结果表明，仅靠可重复性无法确立测量效度，评审的信息集应被视为测量协议的一部分。
  🔗 [PDF](https://arxiv.org/pdf/2612.04322v1)

- **多表面攻击：智能体的安全性取决于其最薄弱的表面**
  *Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface*

  📄 `arXiv:2612.04309` · cs.CR, cs.AI, cs.CL
  👥 **作者**：Md Touhidul Islam, Khan Thamid Hasan, Md Shah Imran Shovon, Alaena Jayden Flores, Mark Tehranipoor, Farimah Farahmandi
  🏛️ **单位**：Department of Electrical and Computer Engineering, University of Florida
  📝 **摘要**：本文系统研究了大语言模型（LLM）智能体在多攻击表面下的安全性。现有研究通常将恶意提示绑定到单一固定表面，而本文通过在不同表面传递相同攻击，评估了攻击表面选择对成功率（ASR）的影响。实验涵盖九个常见智能体攻击表面、五个 LLM 及四个基准测试。结果显示，将相同恶意提示路由至更脆弱的表面可使 ASR 相对基线提高高达 100%。此外，聊天 LLM 在使用合成智能体上下文负载时同样易受此类多表面攻击。同时攻击多个表面可显著增加 ASR，但表面间存在正负交互，攻击更多表面不一定带来更高 ASR。基于此，作者提出了一种通用的多表面攻击（MSA）方法，并发布了相应的综合基准测试。
  🔗 [PDF](https://arxiv.org/pdf/2612.04309v1)

- **Cadence：调节 LLM 服务中的推测外部性**
  *Cadence: Regulating the Speculation Externality in LLM Serving*

  📄 `arXiv:2612.04294` · cs.DC, cs.AI, cs.CL
  👥 **作者**：Swapnil Gandhi, Christos Kozyrakis
  🏛️ **单位**：Stanford University, NVIDIA
  📝 **摘要**：推测解码（SD）虽能加速 LLM 推理，但在批量服务中引入了“推测外部性”：一个请求的草稿 token 可能延长整个解码步骤，导致部分请求性能回退。本文提出 Cadence，一种每步控制器，通过限制每个请求相对于自回归（AR）解码的延迟上限来调节此外部性。Cadence 确保每步至少生成每个请求的一个 token，并利用离线接受曲线填充剩余步骤以最大化效用。在 Qwen3-32B 高负载测试中，Cadence 将吞吐量提升至 AR 解码的 1.30 倍和 SGL-SD 的 1.26 倍，同时将请求回退率从 SGL-SD 的 31.4% 大幅降低至 0.53%，实现了吞吐量与公平性的平衡。
  🔗 [PDF](https://arxiv.org/pdf/2612.04294v1)

- **具有单一催化剂的催化 P 系统是计算完备的**
  *Catalytic P systems with one catalyst are computationally complete*

  📄 `arXiv:2612.04280` · cs.CL, cs.CC, cs.FL
  👥 **作者**：Petr Sosík
  🏛️ **单位**：Institute for Research and Applications of Fuzzy Modeling, University of Ostrava, Silesian University in Opava, Faculty of Philosophy and Science, Institute of Computer Science
  📝 **摘要**：本文证明了在最大并行模式下，具有单一膜和单一催化剂的催化 P 系统可以生成所有递归可枚举的自然数向量集，从而解决了该领域长期悬而未决的问题，并反驳了单一催化剂不足以实现计算完备性的猜想。证明过程模拟了无零测试，结合了阻塞在空计数器上的递减操作（类似部分盲寄存器机模拟）以及两个新要素：通过非合作规则 $U \to UV$ 使对象种群在每步增加自身大小，以及通过受控延迟销毁两个共同创建的种群来精确计算两个计数器值的乘积。基于 Matiyasevich-Robinson-Davis-Putnam 定理，该结果确立了单一催化剂是计算完备性的最优数量，且判断此类系统是否停机是不可判定的。
  🔗 [PDF](https://arxiv.org/pdf/2612.04280v1)

- **多智能体交接中哪些因素能通过预注册测试？**
  *What Survives Preregistered Testing in Multi-Agent Handoffs?*

  📄 `arXiv:2612.04274` · cs.AI, cs.CL, cs.MA
  👥 **作者**：Xiaobo Chen, Genliang Zhu, Ziyuan Wang, Chu Wang
  📝 **摘要**：本研究通过预注册实验评估了多智能体系统中交接设计对保留条件性用户要求的影响。在超过 8,000 个工作流和 9 个模型的测试中，作者考察了子智能体可见性、返回格式（摘要 vs 结构化记录）及合并时重读请求等因素。结果显示，没有单一的接口效应能在所有任务集中保持一致；例如，合并时重读请求仅对 Qwen3-8B 在原始任务上有效。在包含 GPT-6.1 的复现实验中，大多数接口对比差异在 ±10 分以内，仅 GLM-4.7-Flash 在输出达到长度限制时表现不同。研究发现，单一智能体读取完整请求是成本最低且质量不被主导的设计，其成本不到并行设计的五分之一。建议构建者从单一上下文开始，并在多个任务集上测试交接设计。
  🔗 [PDF](https://arxiv.org/pdf/2612.04274v1)



---

## 📎 arXiv Computer Vision and Pattern Recognition · 2026-12-03

### 📄 论文列表

- **WAMderer：用于连贯遍历的空间接地世界-动作模型**
  *WAMderer: Spatially Grounded World-Action Model for Coherent Traversals*

  📄 `arXiv:2612.04359` · cs.CV
  👥 **作者**：Siyoon Jin, Dahyun Chung, Deokhwa Kim, Kwonyoung Kim, Seungryong Kim, Somi Jeong
  🏛️ **单位**：KAIST AI, NAVER LABS
  📝 **摘要**：本文提出WAMderer，一种空间接地的世界-动作生成框架，旨在解决从稀疏第一人称观察和目标图像中想象遍历路径时，相机轨迹与视频视角变化不一致的问题。该模型利用图像对齐的相机射线令牌和共享时空位置编码，联合建模相机运动和视觉观察。为捕捉3D场景结构，引入辅助深度分支从共享特征预测深度。此外，通过目标相对监督鼓励向目的地移动，并开发几何引导的残差一致性损失以促进跨视角的连贯视觉预测。作者构建了包含对齐RGB、深度和相机位姿的CARLA遍历数据集。在合成和未见过的真实世界基准上的实验表明，该方法在大多数指标上表现出优越的性能，实现了视频与动作的高度一致性。
  🔗 [PDF](https://arxiv.org/pdf/2612.04359v1)

- **LoP3R：长序列全景3D重建**
  *LoP3R: Long Sequence Panoramic 3D Reconstruction*

  📄 `arXiv:2612.04356` · cs.CV
  👥 **作者**：Mungyeom Kim, Jahyeok Koo, Jongmin Lee, Honggyu An, Minkyeong Jeon, Jaeyeong Kim, Wonjun Seong, Hyeongbok Kim, Seungryong Kim
  🏛️ **单位**：KAIST AI, AIWORKX
  📝 **摘要**：针对全景相机高效扫描大型环境的应用，现有方法通常将全景图投影为透视视图并分块处理，但往往忽略同一全景图中视图共享光心且相对旋转固定的特性，导致位姿未充分优化。本文提出LoP3R，将全景结构融入全局优化过程。其全景位姿图将每个全景图表示为单一节点，透视视图位姿通过固定旋转从该节点导出，从而在结构上保持全景特性，同时利用逐视图运动估计作为边来联合细化相机运动。实验表明，LoP3R在多个基准上实现了最先进的精度，具有极高的计算效率，且在不同重建骨干网络上均表现出一致的性能提升，有效解决了长序列全景重建中的累积漂移问题。
  🔗 [PDF](https://arxiv.org/pdf/2612.04356v1)

- **Rover：保持交互的视频重拍**
  *Rover: Interaction-Preserving Video Reshooting*

  📄 `arXiv:2612.04354` · cs.CV
  👥 **作者**：Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren
  🏛️ **单位**：NVIDIA, Nanyang Technological University, A*STAR
  📝 **摘要**：本文将视频重拍从通用场景扩展到物体交互，旨在跨视角保持接触、运动和物体状态。针对现有同步多视图数据集对交互动态覆盖有限的问题，提出Rover方法。该方法通过ObjAlive（包含13.5K个经图像到视频生成过滤的视频集合）从预训练视频生成器中蒸馏交互和动态先验，涵盖接触丰富操作、流体运动、变形等。结合同步多视图和真实单视图视频，微调以源视频和目标视图扭曲为条件的视频扩散模型。盲测四向人类评估显示，Rover在人类-物体交互和机器人操作视频上分别获得71.6%和63.6%的交互保真度投票，并在源-输出一致性和手部姿态一致性上表现最佳，证明了其在无需特定机器人微调情况下的泛化能力。
  🔗 [PDF](https://arxiv.org/pdf/2612.04354v1)

- **ActiveBench：在不停歇的世界中基准测试室内主动重建**
  *ActiveBench: Benchmarking Indoor Active Reconstruction in a World That Does Not Wait*

  📄 `arXiv:2612.04350` · cs.CV, cs.RO
  👥 **作者**：Liming Kuang, Yordanka Velikova, Luca Collorone, Arthur Moreau, Eduardo Pérez-Pellitero, Benjamin Busam
  🏛️ **单位**：Technical University of Munich, Munich Center for Machine Learning, Huawei Noah’s Ark Lab, London, UK
  📝 **摘要**：现有主动3D重建方法通常在理想假设下开发，如场景静态、已知边界、提供相机位姿和深度，且预算忽略原地旋转或规划时间。本文引入ActiveBench，一个具有未知场景边界、明确感知契约、动态干扰项和共享实时时钟的模拟基准，世界、传感器和无人机在计算、转向和飞行期间保持活跃。为证明该设定可在无特权输入下解决，提出RAUM，据信是首个仅使用RGB-IMU的主动重建参考系统，能在飞行中规划。在648次相同计算和时间预算的飞行中，尽管基线方法获得真值位姿和深度，RAUM仍实现了最高的平均PSNR和场景覆盖率，且其思考开销比先前方法低7-98倍，展示了在真实部署环境中时间管理的重要性。
  🔗 [PDF](https://arxiv.org/pdf/2612.04350v1)

- **从正确视角观察运动：利用问题对齐的相对轨迹改进MLLMs的4D理解**
  *Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding*

  📄 `arXiv:2612.04349` · cs.CV
  👥 **作者**：Woojeong Jin, Ho-Deok Jang, Inwoong Lee, Taeoh Kim, Dongyoon Wee, Minho Shim, Seungryong Kim
  🏛️ **单位**：KAIST AI, NAVER Cloud
  📝 **摘要**：多模态大语言模型（MLLMs）在理解3D中的运动和演变空间关系方面仍具挑战性。本文通过受控研究指出，提供世界坐标轨迹对4D问答（QA）的提升有限，而从与问题对齐的视角表达相同运动则能显著改善性能。基于此，提出Quartet4D框架，构建并学习使用问题对齐的相对轨迹进行4D QA。其接地模块识别轨迹构建的目标和所需视角，而轨迹-QA MLLM利用生成的运动证据回答问题。在DSI-Bench和VLM4D上的实验表明，该方法相比几何增强模型表现出一致的性能提升。结果证明，直接从问题视角表达运动有助于MLLMs更有效地消化3D轨迹证据，从而提升4D理解能力。
  🔗 [PDF](https://arxiv.org/pdf/2612.04349v1)



---
