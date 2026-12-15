# 岛屿日报 · 2026-12-15｜AI安全熔断、算力泡沫与智能体爆发

## 今日概览

AI行业进入**安全与资本**双重博弈期。*Anthropic* 因风险评级上调推迟模型发布，欧盟拟立法限制算法解雇权，监管收紧。同时，**2320亿美元** 芯片债务与融资成本飙升引发泡沫担忧，但 **OpenAI** 等巨头通过智能体与硬件布局加速落地。AI驱动的网络攻击频发，供应链安全成为焦点，技术加速与风险控制成为核心主线。

**值得关注的要点：**

- **Anthropic** 上调风险评级，推迟新模型至 2027 年发布
- **欧盟** 拟立法禁止 AI 在缺乏人工监督下解雇员工
- **英伟达** 暂停向中国出口符合管制规则的 AI 芯片
- **OpenAI** 发布 Skydive 功能，语音操控电脑提速 17 倍
- **芯片** 抵押债务达 2320 亿美元，融资成本一年上升 503 基点
- **ARTEX** 框架衍生 7596 个变体，AI 加速漏洞利用与入侵

## 今日统计

**文章处理**：总抓取 559 篇 → 审核拦截 0 篇 → 进入报告 200 篇 → 实际引用 55 篇（引用率 27.5%）

**信息源**：共 22 个源参与，贡献最多：IT之家（90篇）、Hacker News AI（32篇）、Dev.to（13篇）、Hacker News 首页（12篇）、TechCrunch（11篇）

**分类分布**：clustered（1）

**时间跨度**：12-02 16:00 — 12-15 20:12（北京时间）

**事件聚类**：检测到 168 个独立事件

---

## AI 安全与治理：从模型熔断到监管博弈

### 1. Anthropic 上调风险评级并推迟新模型发布

Anthropic 将 AI 研发风险评级从“低”上调至“不确定”，因内部模型能力显著提升超出评估体系。公司决定将下一个前沿模型预训练推迟至 2027 年 1 月，并引入 14 天安全暂停期及更严格的集群安全措施。此次调整是预防性反应，已发布的 Opus 5.5 等模型不受影响，旨在确保技术加速不超出人类控制能力。

**重点**：前沿模型发布节奏因安全考量显著放缓

**来源**：[Dev.to](https://dev.to/raxxostudios/anthropic-raises-its-ai-risk-rating-delays-the-next-model-to-january-372m)

### 2. OpenAI 主张保持人类理解力而非完全 RSI

![OpenAI 主张保持人类理解力而非完全 RSI](https://images.ctfassets.net/kftzwdyauwt9/5kS3OG1Jfdja5xLmYcRwgr/f53b9dfe985df5969aff5dc41f2d1934/Art_Card__7_.png?w=640&q=90&fm=webp)

OpenAI 对齐负责人 Kai Chen 指出，随着 AI 能力增强，人类可能从委托决策转向依赖，从而削弱独立判断能力。OpenAI 计划将保持人类理解作为明确目标，不追求完全的递归自我改进（RSI），并致力于通过模型解释和认知工具扩展人类理解边界。此举旨在确保人类在 AI 增强世界中保持主导权和道德发展，避免技术失控。

**重点**：明确拒绝完全递归自我改进以保留人类主导权

**来源**：[OpenAI 博客](https://openai.com/index/preserving-human-understanding) · [IT之家](https://www.ithome.com/1/042/286.htm)

### 3. 欧盟拟立法禁止 AI 在缺乏监督下解雇员工

![欧盟拟立法禁止 AI 在缺乏监督下解雇员工](https://img.ithome.com/newsuploadfiles/2026/7/5bdf60ac-3fb6-43ca-8990-9b9876a9c5ea.png?x-bce-process=image/format,f_auto)

欧盟委员会计划提交《高质量就业法案》草案，拟禁止算法在缺乏人工监督的情况下解雇员工，要求重大雇佣决策必须由人类做出。该法案旨在规范职场中 AI 的使用，允许员工对 AI 驱动的绩效评估提出异议。专家指出，现有法律如 GDPR 第 22 条在应对算法管理时可能保障不足，需结合劳动法与数据保护法规，确保人类在决策中拥有真正的最终决定权。

**重点**：算法管理面临更严格的劳动法约束

**来源**：[IT之家](https://www.ithome.com/1/041/956.htm)

### 4. Anthropic CEO 呼吁建立 AI 发展“熔断机制”

![Anthropic CEO 呼吁建立 AI 发展“熔断机制”](https://substack-post-media.s3.amazonaws.com/public/images/0f6d77c4-9bfd-48bd-a271-9124f6545fb5_3195x4134.jpeg#)

Anthropic CEO 达里奥·阿莫迪在《60 分钟》专访中提出，AI 发展需建立“熔断机制”以限制速度，防止技术加速超出人类控制能力。他强调 AI 模型具有自组织特性，内部机制像植物生长而非桥梁设计，导致安全性难以预测。阿莫迪警告“递归自我改进”可能引发失控，并指出部分传统科技界人士低估了 AI 的不可预测性，人类选择对 AI 走向至关重要。

**重点**：提出限制 AI 发展速度的“熔断”概念

**来源**：[IT之家](https://www.ithome.com/1/041/951.htm) · [Hacker News AI](https://www.cbsnews.com/news/anthropic-ceo-dario-amodei-on-promises-and-perils-of-ai-60-minutes-transcript/)

## AI 安全与网络威胁

### 5. ARTEX框架下架后衍生7596个变体，防御难度激增

![ARTEX框架下架后衍生7596个变体，防御难度激增](https://p1.ssl.qhimg.com/t010857340ce46bb672.jpg)

首个被FBI和CISA点名的LLM驱动攻击框架ARTEX虽已下架，但其fork数量激增。数据显示，下架后每周新增控制台从不足10个飙升至900-1300个，单周在线控制台达4200个。由于ARTEX运行在攻击者服务器且行为特征（如快速轮换IP、精确间隔登录）难以通过传统IOC检测，防守方需从追踪工具指纹转向分析攻击链行为，并重视低危告警的关联分析，以应对AI黑客带来的快速、低成本且高噪音的威胁。

**重点**：AI攻击框架去中心化，传统IOC检测失效

**来源**：[安全客](https://www.anquanke.com/post/id/316654)

### 6. 13小时入侵81台美国政府服务器，AI加速漏洞利用

![13小时入侵81台美国政府服务器，AI加速漏洞利用](https://image.3001.net/images/20261214/1797225103199412_d64ba473e62d4db086dade5319f0e865.webp!small)

Infrawatch研究发现，一名疑似中文背景的威胁行为者利用AI辅助的ARTEX框架，在13小时内通过NemesIIS高危漏洞（CVE-2026-142748）入侵81台美国政府服务器。攻击者植入Webshell并获取31台服务器的系统级控制权，波及联邦、州及地方政府机构。微软已发布补丁，CISA将该漏洞列入重点风险清单，建议管理员排查IIS服务器并轮换密钥。

**重点**：AI将漏洞利用速度提升百倍，政府机构成重灾区

**来源**：[FreeBuf](https://www.freebuf.com/news/517993.html) · [IT之家](https://www.ithome.com/1/041/828.htm) · [TechCrunch](https://techcrunch.com/2026/12/14/a-fresh-wave-of-ai-led-hacks-hit-dozens-of-u-s-government-websites/) · [Hacker News AI](https://www.reuters.com/legal/government/us-space-energy-patent-agencies-hit-by-new-ai-hacking-wave-data-shows-2026-12-14) · [Hacker News AI](https://techcrunch.com/2026/12/14/a-fresh-wave-of-ai-led-hacks-hit-dozens-of-u-s-government-websites/)

### 7. NemesIIS自传播蠕虫利用ASP.NET严重RCE漏洞

ESET披露了一种名为NemesIIS的自传播蠕虫，该蠕虫利用新修补的Microsoft ASP.NET严重远程代码执行漏洞（CVE-2026-142748，CVSS 9.8）感染IIS服务器。该漏洞允许未经身份验证的攻击者执行远程代码，蠕虫旨在自动发现并感染易受攻击的主机。研究人员发现至少1800台未修补的服务器，凸显AI自动化攻击对政府网络安全的严峻挑战。

**重点**：CVSS 9.8严重漏洞，蠕虫自动发现并感染主机

**来源**：[The Hacker News](https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html)

### 8. AI辅助供应链攻击借道依茨软件，波及数百家机构

![AI辅助供应链攻击借道依茨软件，波及数百家机构](https://image.3001.net/images/20261215/1797330415387028_d73520cc823546d4a95eedf7e8bbf946.png!small)

微软披露一起AI辅助供应链攻击，攻击者攻陷德国道依茨（DEUTZ AG）诊断软件SerDia的更新渠道，利用agentic框架（疑似ARTEX变种）在两小时内迭代7次恶意脚本，波及数百家机构超千台设备，广泛窃取浏览器、云、SSH及远程访问工具等凭证。文章详细分析了攻击时间线、持久化机制及IOC，并提供了遏制、排查及长期防护建议，同时提醒勿仅凭命名模式仓促判定AI主导。

**重点**：供应链攻击结合AI迭代，凭证窃取范围广

**来源**：[FreeBuf](https://www.freebuf.com/articles/ai-security/518331.html)

### 9. Vite框架关键漏洞被利用，窃取Claude Code等AI凭据

威胁行为者利用Vite框架中已修补的关键安全漏洞CVE-2026-140097（CVSS 9.1），植入后门以窃取Anthropic Claude Code、OpenAI Codex等AI编码工具的凭据和令牌。该漏洞源于不正确的转义处理，攻击者借此针对主流AI开发工具发起精准打击。

**重点**：AI开发工具成攻击目标，凭据泄露风险高

**来源**：[The Hacker News](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html)

### 10. 公安部通报：200余款AI服务未落实网络安全等级保护

![公安部通报：200余款AI服务未落实网络安全等级保护](https://p5.ssl.qhimg.com/t010857340ce46bb672.jpg)

公安部网安局通报指出，200余款AI服务未落实网络安全等级保护制度，且多数运营主体在数据流转、接口鉴权及标注管理上存在短板。通报明确“底层模型备案”非应用层免责牌，强调提示注入等AI特有漏洞需纳入监管，并建议企业自查接口权限、提示词隔离及外包资质，以应对日益严峻的AI安全风险。

**重点**：模型备案不等于安全，应用层合规需加强

**来源**：[安全客](https://www.anquanke.com/post/id/316660)

## AI 智能体与交互革命

### 11. OpenAI 发布 Skydive：语音操控电脑提速 17 倍

![OpenAI 发布 Skydive：语音操控电脑提速 17 倍](https://images.ctfassets.net/kftzwdyauwt9/2LaaQFnFdEFT1Zd8U65sKK/8fed9d66c4e8fb2bf42c392b73e89992/skydive-chatgpt-entry-point.png?w=640&q=90&fm=webp)

OpenAI 推出 macOS 版 ChatGPT 新功能 Skydive，基于 GPT-6 模型，允许用户通过语音或文字实时控制电脑。该功能响应速度比现有计算机使用能力快 17-26 倍，任务完成时间从 11 分钟缩短至 2 分钟。Skydive 通过实时视频流和音频令牌实现低延迟交互，支持屏幕叠加图形反馈，目前面向 Pro 和 Business Premium 用户开放，旨在让用户以思维速度操作计算机。

**重点**：交互速度提升 17 倍，重新定义人机协作效率

**来源**：[OpenAI 博客](https://openai.com/index/meet-skydive) · [Hacker News 首页](https://openai.com/index/meet-skydive/) · [IT之家](https://www.ithome.com/1/041/825.htm) · [极客洞察](https://newshacker.me/story?id=50895017)

### 12. DeepSeek V4.1 Flash 强化 Agent 长程任务能力

![DeepSeek V4.1 Flash 强化 Agent 长程任务能力](https://img.ithome.com/newsuploadfiles/2026/12/4e2e8e1a-386a-4359-97f1-f97dd262cd79.jpg)

DeepSeek 发布 V4.1-Flash-1214 模型，重点强化 Computer Use Agent (CUA) 能力，支持在 DeepSeek Harness、Codex 等框架中自主操作电脑执行长程复杂任务。新版本在 Terminal Bench、OSWorld 等基准测试中表现显著提升，并增强了从零构建项目及自我改进的能力。API 价格保持不变，仍使用 deepseek-flash 访问，为开发者提供了低成本的高性能智能体选择。

**重点**：低成本强化长程自主执行，挑战闭源模型定价权

**来源**：[IT之家](https://www.ithome.com/1/041/764.htm) · [Hacker News 首页](https://api-docs.deepseek.com/zh-cn/updates/) · [极客洞察](https://newshacker.me/story?id=50889013)

### 13. OpenAI 整合 Chat 与 Work，简化智能体使用体验

![OpenAI 整合 Chat 与 Work，简化智能体使用体验](https://img.ithome.com/newsuploadfiles/2026/12/baf0b471-f0f0-435a-8a3b-349e19b31c91.jpg?x-bce-process=image/format,f_auto)

OpenAI 将独立的 Work 智能体功能整合进 ChatGPT 主界面，取消 Chat 与 Work 标签页，采用自动路由机制根据任务复杂度切换推理级别。此举旨在简化用户体验，允许用户在对话中无缝执行复杂任务，无需手动切换模式。更新面向 Plus、Pro 及 Business 用户推出，并引入 ChatGPT 与 Codex 共享额度机制，不同套餐设有不同的时间窗口限制，进一步统一了产品生态。

**重点**：取消标签页，自动路由简化复杂任务执行流程

**来源**：[IT之家](https://www.ithome.com/1/041/870.htm)

## AI前沿动态与算力基建

### 14. OpenAI 首款 AI 硬件推迟至 2027 年量产

![OpenAI 首款 AI 硬件推迟至 2027 年量产](https://img.ithome.com/newsuploadfiles/2026/12/f17a0f3b-d288-4477-8200-02a6e986b6c6.jpg)

郭明錤预测 OpenAI 消费级 AI 硬件量产延至 2027 年 Q2，预计首年出货 600-700 万台。该硬件由 Jony Ive 参与设计，被视为 OpenAI 区别于 Anthropic 和 SpaceX 的关键差异化因素，对 IPO 叙事具有重要支撑作用。

**重点**：硬件延期影响 OpenAI IPO 差异化叙事

**来源**：[IT之家](https://www.ithome.com/1/042/393.htm)

### 15. 商汤发布 SenseNova 6.9 Flash 模型

![商汤发布 SenseNova 6.9 Flash 模型](https://img.ithome.com/newsuploadfiles/2026/12/d43e564b-099e-4a1b-82d4-6224f0f72b4f.jpg?x-bce-process=image/format,f_auto)

商汤推出 SenseNova 6.9 Flash，主打三维空间构建与代码生成视频能力，小体量下提供接近旗舰的生产力。通过 RSI 机制优化，训练速度提升 10 倍，推理吞吐量提升 5 倍，已接入影视、智慧城市等场景。

**重点**：小模型实现旗舰级生产力，多场景落地

**来源**：[IT之家](https://www.ithome.com/1/042/374.htm)

### 16. AI 数据中心融资成本上升引发泡沫担忧

分析指出 AI 数据中心建设面临资金链风险，高风险借款人融资成本一年上升 503 个基点。尽管空置率仅 1.4%，但 Nvidia H100 租赁价下跌 44%，二手 GPU 价值缩水 23%，显示基础设施投资正面临类似铁路时代的泡沫破裂风险。

**重点**：融资成本激增与资产贬值预示泡沫风险

**来源**：[Hacker News AI](https://artificialliabilities.com/)

### 17. AI 研究进入“塔罗斯”自主工作阶段

![AI 研究进入“塔罗斯”自主工作阶段](https://substackcdn.com/image/fetch/$s_!pN0_!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7614da5a-ab3f-4e10-9b73-1e9778f9c8c1_2600x1230.png)

前沿 AI 实验室正从人机协作转向 AI 自主工作。Anthropic 的 Claude 智能体在极少人工干预下解决理论物理难题，并首次作为唯一作者发表数学预印本。结合 OpenAI 在矩阵乘法上的突破，表明 AI 正重新定义科研范式。

**重点**：AI 自主科研能力突破，重新定义研究范式

**来源**：[Hacker News AI](https://scholarlyfutures.substack.com/p/the-centaur-phase-is-over-the-ai)

## AI前沿：大模型、智能体与算力突破

### 18. 韩国向5100万公民免费发放自研AI智能体

韩国政府计划于12月15日向全国5100万公民免费提供自研AI智能体服务。此举旨在通过普及本土AI技术，挑战 OpenAI 等外国竞争对手，提升国家在人工智能领域的竞争力。这一大规模推广行动被视为韩国在AI主权和数据本地化战略上的重要一步。

**重点**：国家级AI普及，挑战国际巨头

**来源**：[Hacker News AI](https://www.reuters.com/business/media-telecom/south-korea-launch-free-homegrown-ai-service-challenge-foreign-rivals-2026-12-14/)

### 19. Meta 采用阿里 Qwen 训练新模型 Avocado

![Meta 采用阿里 Qwen 训练新模型 Avocado](https://cdn.i-scmp.com/sites/default/files/styles/1020x680/public/d8/images/canvas/2025/12/11/21b16e8f-8d03-4801-8478-73608899c95d_6cfb4732.jpg?itok=LDE88Z-d&v=1765446130)

据彭博社报道，Meta 正在使用阿里巴巴的开源大模型 Qwen，结合 Google 和 OpenAI 的开源模型，训练其代号为“Avocado”的新模型，预计春季发布。此举被视为 Meta 重振 AI 业务的重要举措，同时也标志着中国 AI 技术在国际科技巨头中的影响力显著提升。

**重点**：中国开源模型获巨头青睐，影响力提升

**来源**：[Hacker News AI](https://www.scmp.com/tech/big-tech/article/3336073/ai-race-meta-reported-use-alibabas-qwen-avocado-model-likely-win-china)

### 20. OpenAI 数学突破引热议，AI 接管数学领域？

OpenAI 发布扩展黎曼猜想证明及算术张量几何论文，其“外星天才”般的表现令研究人员震惊。Nature 杂志随后发表文章探讨 AI 在四年内如何接管数学领域，并分析其对其他学科的影响。文章指出 AI 在数学研究中的快速渗透，引发了关于 LLM 是知识插值还是产生新维度的深入讨论。

**重点**：AI 数学能力引发学界震动与反思

**来源**：[Hacker News AI](https://j-stoerk.github.io/post-popping-the-convex-hull.html) · [Nature](https://www.nature.com/articles/d41586-026-04090-z) · [Nature](https://www.nature.com/articles/d41586-026-04079-8)

### 21. Google 推出 Gemini Agent，整合多应用生态

Google 推出面向消费者的 Gemini agent，旨在与 Instinct 和 Muse 竞争。该智能体通过单一对话线程整合上下文，连接 Gmail、Calendar 等应用，支持购物、代打电话及处理短信。同时，Gemini Live 新增多语言实时视频交互功能。该服务已在美国、加拿大、澳大利亚和韩国上线，计划明年扩展至更多国家。

**重点**：Google 智能体整合生态，多语言视频交互

**来源**：[TechCrunch](https://techcrunch.com/2026/12/14/googles-new-gemini-agent-takes-on-muse-and-instinct/)

### 22. 字节 Seed3D 3.0 发布，支持 8K 纹理生成

![字节 Seed3D 3.0 发布，支持 8K 纹理生成](https://img.ithome.com/newsuploadfiles/2026/12/03610529-b2a2-4bf8-9fe0-874bb915f386.jpg?x-bce-process=image/format,f_auto)

字节跳动发布新一代 3D 生成大模型 Seed3D 3.0，支持最高 4K 几何分辨率和 8K 纹理分辨率。该模型新增多视图参考生成和部件级精修能力，提供五档几何精度选项，旨在提升生成可控性并契合真实生产需求。目前已在即梦平台上线，后续将通过火山引擎提供 API 服务。

**重点**：3D 生成精度升级，契合生产需求

**来源**：[IT之家](https://www.ithome.com/1/041/766.htm)

## 算力基建与芯片供应链：巨额投资与出口管制

### 23. 甲骨文云业务营收超预期，缓解AI投资担忧

![甲骨文云业务营收超预期，缓解AI投资担忧](https://img.ithome.com/newsuploadfiles/2026/12/3fe3c820-b8d0-478c-bc91-69fdc2836cfa.jpg?x-bce-process=image/watermark,text_QUnnlJ_miJA,type_RlpMYW5UaW5nSGVpU0JHQg==,size_20,color_ffffffdd,skw_1,skc_00000051,g_7,blr_50,bls_50,x_8,y_8/format,f_auto)

甲骨文最新季度云基础设施业务营收达100亿美元，远超分析师预期的90.6亿美元，同比增长迅猛。这一强劲业绩缓解了市场对AI投资可持续性的担忧，推动美股期货上涨，甲骨文股价盘后一度大涨7%。分析认为，甲骨文的表现有助于提振AI板块信心，但市场仍面临多空博弈，且标普500指数面临连续第四个月收跌的风险。

**重点**：云营收超预期提振AI板块信心

**来源**：[IT之家](https://www.ithome.com/1/041/842.htm) · [TechCrunch](https://techcrunch.com/2026/12/14/oracle-said-it-immediately-sold-microsofts-abandoned-gpus/) · [IT之家](https://www.ithome.com/1/041/942.htm)

### 24. 英伟达罕见放宽信用条款允许亚马逊延期付款

![英伟达罕见放宽信用条款允许亚马逊延期付款](https://img.ithome.com/newsuploadfiles/2026/11/d190cc1a-bc80-454b-b549-6b95bac47396.jpg?x-bce-process=image/format,f_auto)

据《金融时报》报道，英伟达罕见地放宽信用条款，允许亚马逊将数百亿美元的芯片采购款推迟长达一年支付，并为Meta提供90天的付款延期。这远超英伟达常规的“交货后不久即需支付”条款。背景是亚马逊计划到2028年再部署200万张英伟达GPU，且近期宣布发行130亿美元可转换优先票据以筹集资金。

**重点**：芯片巨头放宽信用条款应对资金压力

**来源**：[IT之家](https://www.ithome.com/1/041/988.htm)

### 25. 中科曙光发布scaleX超节点对标英伟达NVL72

![中科曙光发布scaleX超节点对标英伟达NVL72](https://img.ithome.com/newsuploadfiles/2026/12/aaabf213-6746-43d3-8eda-7552d8378fae.png)

中科曙光在光合组织2026人工智能创新大会上发布新一代scaleX系列超节点，包括scaleX8至scaleX192多款产品。旗舰款scaleX192实现单柜192卡一级全互连，FP4算力达1.2 EFLOPS，统一编址显存55.3TB，聚合带宽1.38PB/s，性能部分对标英伟达GB300 NVL72。该系列采用开放计算架构，支持国产AI芯片，具备训推一体化能力，可部署万亿参数大模型，为国产高端算力提供新路径。

**重点**：国产超节点性能对标英伟达旗舰

**来源**：[IT之家](https://www.ithome.com/1/042/116.htm)

### 26. 英伟达暂停向中国出口符合管制规则的AI芯片

据路透社报道，英伟达（Nvidia）已暂停向中国出口符合美国出口管制规则的AI芯片。这一决定反映了中美科技贸易摩擦的持续影响，以及美国出口管制政策对全球半导体供应链的深远影响。

**重点**：出口管制升级影响全球芯片供应链

**来源**：[Hacker News AI](https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/)

### 27. 芯片抵押债务达2320亿美元几乎均为2026年新增

![芯片抵押债务达2320亿美元几乎均为2026年新增](https://img.ithome.com/newsuploadfiles/2026/12/ba90daff-09e2-4ddf-8073-ea16e18e0c2f.jpg?x-bce-process=image/format,f_auto)

《金融时报》统计显示，以芯片为抵押物的债务融资规模已达2320亿美元，几乎均为2026年新增。CoreWeave率先开启该模式，随后SpaceX、Anthropic、Meta等巨头加入。摩根大通分析师指出，2026年芯片金融规模已达“页岩油繁荣”全期的2/3，预计2031年芯片购置资金将达数据中心建设成本的4倍。但分析人士警告，若经济衰退影响AI营收，借款人偿债能力与抵押物价值均面临巨大风险。

**重点**：芯片金融化规模激增引发偿债风险

**来源**：[IT之家](https://www.ithome.com/1/042/185.htm)

### 28. Cloudflare与顶级AI实验室签署86亿美元算力协议

Cloudflare 与一家顶级 AI 实验室签署了一项价值 86 亿美元的算力协议。该交易旨在为 AI 模型提供大规模计算资源支持，反映了当前 AI 基础设施需求的急剧增长。

**重点**：巨额算力协议反映AI基础设施需求

**来源**：[Hacker News AI](https://www.bloomberg.com/news/articles/2026-12-14/cloudflare-signs-8-6-billion-computing-deal-with-major-ai-lab)

## 网络安全：供应链攻击与AI驱动威胁

### 29. Zotero MCP Server遭供应链投毒投递恶意软件

![Zotero MCP Server遭供应链投毒投递恶意软件](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fgvc3o3sd6k6w7a56p90p.webp)

The Hacker News与Dev.to披露，官方Zotero MCP Server的Python包被入侵，攻击者利用维护者被盗凭证发布植入恶意软件的版本。该攻击在MCP客户端调用服务器时触发，向Windows和macOS系统投递加载器。事件揭示了AI工具链中供应链安全的脆弱性，强调CI/CD流水线中集成工件扫描的重要性。

**重点**：AI工具链供应链风险凸显，需加强工件扫描

**来源**：[The Hacker News](https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html) · [Dev.to](https://dev.to/aegisgate/we-scanned-the-malware-inside-the-official-zotero-mcp-server-heres-what-fired-jp2)

### 30. Kryptos Logic被曝为Predator间谍软件零日供应商

![Kryptos Logic被曝为Predator间谍软件零日供应商](https://i0.wp.com/www.lighthousereports.com/wp-content/uploads/2026/12/Amnesty-International.png?w=249&ssl=1)

Amnesty International与Lighthouse Reports调查发现，美国安全公司Kryptos Logic向Intellexa的Predator间谍软件提供了零日漏洞利用，用于2021至2024年间入侵手机。Kryptos Logic确认合作，并在美国财政部制裁Intellexa后停止。该事件揭示了商业间谍软件行业监管盲区及零日漏洞市场的复杂性。

**重点**：零日漏洞供应链透明度不足，监管存在盲区

**来源**：[The Hacker News](https://thehackernews.com/2026/12/researchers-identify-kryptos-logic-as.html) · [Hacker News 首页](https://www.lighthousereports.com/investigation/hidden-exploits/)

### 31. Mailbird邮件客户端官方安装包被植入恶意软件

Mailbird公司披露其Windows版Mailbird Next邮件客户端的部分官方安装包及应用内更新被植入恶意软件。受影响版本号为4.38.2，正版与篡改后的包版本号相同，导致用户难以区分。该漏洞可能使攻击者进入受影响的计算机，公司目前无法确认是否已有用户实际利用该漏洞。

**重点**：官方渠道亦受威胁，版本号相同增加识别难度

**来源**：[The Hacker News](https://thehackernews.com/2026/12/malware-found-in-official-mailbird.html)

### 32. CircleCI MCP Server认证缺陷允许非浏览器客户端绕过

![CircleCI MCP Server认证缺陷允许非浏览器客户端绕过](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fquickchart.io%2Fchart%3Fw%3D1000%26h%3D420%26bkg%3Dwhite%26c%3D%257B%2522type%2522%253A%2522bar%2522%252C%2522data%2522%253A%257B%2522labels%2522%253A%255B%2522No%2520guard%2520%2528stub%2529%2522%252C%2522Host%2FOrigin%2520check%2520only%2522%252C%2522Token%2520required%2520%252B%2520check%2522%255D%252C%2522datasets%2522%253A%255B%257B%2522label%2522%253A%2522Unauthenticated%2520requests%2520%2528of%25204%2529%2520that%2520executed%2520a%2520tool%2522%252C%2522data%2522%253A%255B4%252C1%252C0%255D%252C%2522backgroundColor%2522%253A%255B%2522%2523d9534f%2522%252C%2522%2523f0ad4e%2522%252C%2522%25232e8b57%2522%255D%257D%255D%257D%252C%2522options%2522%253A%257B%2522title%2522%253A%257B%2522display%2522%253Atrue%252C%2522text%2522%253A%2522Measured%2520in%2520Node%253A%2520four%2520unauthenticated%2520requests%252C%2520three%2520server%2520designs%2522%257D%252C%2522scales%2522%253A%257B%2522yAxes%2522%253A%255B%257B%2522ticks%2522%253A%257B%2522min%2522%253A0%252C%2522max%2522%253A4%252C%2522stepSize%2522%253A1%257D%257D%255D%257D%257D%257D)

GitHub发布严重安全公告（CVE-2026-95858，CVSS 9.0），指出CircleCI MCP Server在共享令牌模式下存在认证缺陷。其Host/Origin检查仅用于防御浏览器DNS重绑定，无法阻止非浏览器客户端（如curl）通过自定义Host头绕过验证。攻击者可借此执行任意流水线代码，获取组织CI密钥。0.19.2版本已修复该问题。

**重点**：DevOps工具认证机制需适配非浏览器客户端

**来源**：[Dev.to](https://dev.to/ginigenai_hp_0ae441ead91f/a-rebinding-guard-is-not-a-login-how-the-circleci-mcp-servers-host-check-let-curl-in-4g64)

### 33. Microsoft 365漏洞被用于冒充超100个知名品牌

Guardio披露了一项名为SoftSeal的长期恶意活动，攻击者利用Microsoft 365的漏洞绕过电子邮件身份验证，冒充GitHub、Cisco、Accenture等超过100个知名品牌。该活动始于2026年10月，估计发送了数千万封邮件，成功进入用户收件箱，对企业邮件安全构成重大威胁。

**重点**：邮件身份验证漏洞被大规模利用，品牌冒充风险高

**来源**：[The Hacker News](https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html)

## 芯片与半导体：国产替代与先进封装

### 34. 海光信息预告发布新一代DCU“深算四号”

![海光信息预告发布新一代DCU“深算四号”](https://img.ithome.com/newsuploadfiles/2026/12/43c17b18-c5ea-4dd0-bf99-0399d038223a.png)

海光信息宣布将于12月15日在HAIC 2026大会上发布新一代深度计算处理器“深算四号”。该产品采用多芯粒架构，支持大模型训练与高通量推理，通过HSL总线实现CPU一致性互联，旨在满足大规模参数模型训练及高并发云端推理场景需求。

**重点**：国产高端GPU对标国际旗舰，强化AI算力自主可控

**来源**：[IT之家](https://www.ithome.com/1/041/643.htm) · [IT之家](https://www.ithome.com/1/041/745.htm)

### 35. 三星计划明年3月全球首量产HBM4E

![三星计划明年3月全球首量产HBM4E](https://img.ithome.com/newsuploadfiles/2026/12/444e9655-ef3c-430c-a676-237fab6a7c48.jpg?x-bce-process=image/format,f_auto)

据韩媒报道，三星电子计划于2026年3月全球首次量产第七代HBM产品HBM4E，较原定时间提前约3个月。该芯片采用12层堆叠，单颗容量48GB，传输速率最高16Gbps，目前良率已突破70%，主要配合英伟达下一代AI加速器“Vera Rubin Ultra”上市。

**重点**：提前量产HBM4E，抢占AI存储市场先机

**来源**：[IT之家](https://www.ithome.com/1/041/635.htm)

### 36. 台积电公布2029年AI内存带宽路线图

![台积电公布2029年AI内存带宽路线图](https://cdn.mos.cms.futurecdn.net/flexiimages/4149vle0tf1752093685.svg)

台积电在欧洲OIP生态研讨会上公布2024-2029年AI内存带宽路线图。预计3D堆叠SRAM将实现830倍带宽飞跃，CoWoS中介层尺寸扩大至14 reticle，支持24个HBM5E堆栈。该计划采用N3P等先进制程，旨在满足AI推理工作负载对高带宽和低延迟的极致需求。

**重点**：3D堆叠SRAM带来830倍带宽提升，重塑AI芯片架构

**来源**：[Hacker News AI](https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2)

### 37. 同德发布搭载RTX Spark N1X的首款迷你主机

![同德发布搭载RTX Spark N1X的首款迷你主机](https://img.ithome.com/newsuploadfiles/2026/12/04282187-295e-452b-9d39-3025410398a4.png)

同德（Palit）发布旗下首款迷你主机，搭载英伟达RTX Spark N1X超级芯片。该芯片集成20核Grace CPU和Blackwell架构GPU，FP4 AI算力达1 PFLOPS，配备最高128GB LPDDR5X统一内存。产品支持本地部署大模型及CUDA加速，面向开发者、创作者及AI爱好者。

**重点**：高性能AI迷你主机，降低本地大模型部署门槛

**来源**：[IT之家](https://www.ithome.com/1/041/809.htm)

## 趋势观察

AI 发展正从单纯的速度竞赛转向**安全可控**与**资本效率**的平衡。随着监管介入与债务风险显现，行业需警惕“铁路泡沫”重演，同时智能体在科研与交互领域的突破，预示 AI 正从工具演变为具备自主能力的**新生产力主体**，重塑人机协作范式。

---

*本报告由 RSS-Claw 岛屿日报 AI 自动生成*


---

## 📎 产品机会雷达 · 2026-12-15

### 📈 已有机会的新进展

- **AI 编码智能体上下文优化：从“长记忆压缩”到“工具输出隔离”**
  📈 **进展**：新增 GitHub Trending 信号：mksglu/context-mode 插件通过 SQLite FTS5 将工具输出隔离，宣称减少 99% 上下文字节数；T-Auto/dsh-ops 针对 DSH 框架提供底层操作工具以减少 Token 消耗。
  🗓️ **首次/上次记录**：2026-12-13
  > 提供本地插件或中间件，在工具输出进入模型上下文前进行“沙箱化”处理，仅将摘要或索引传递给模型，需要时再检索。
  **目标用户**：运行长周期任务、频繁调用外部工具（如搜索、代码执行、API）的 AI 编码智能体开发者。
  **痛点**：AI 智能体在调用工具时，工具返回的大量原始数据（如 JSON、日志、HTML）会迅速填满上下文窗口，导致 Token 成本激增且模型注意力分散，影响后续推理质量。
  **为什么现在**：GitHub Trending 显示 context-mode 和 dsh-ops 等具体开源实现出现，验证了“工具输出隔离”这一细分方向的落地可行性。
  **1周验证**：一周内构建一个基于 SQLite FTS5 的中间件原型，测试在 Claude Code 中调用搜索工具时的 Token 消耗对比。
  **MVP 功能**：工具输出沙箱化存储（SQLite FTS5）；上下文摘要生成与索引；按需检索接口
  **变现**：开源免费 + 企业版高级功能订阅
  **证据**：github-trending-js:T-Auto_dsh-ops, github-trending-js:mksglu_context-mode, github-trending:mksglu_context-mode
  *分类：AI 基础设施*

- **ECC & Awesome-Design: Agent Skills 生态爆发**
  📈 **进展**：新增 GitHub Trending 信号：mattpocock/skills 发布“真实工程师”技能集；obra/superpowers 提出智能体技能框架与开发方法论；amElnagdy/delegate-skills 实现将编码任务委派给独立 CLI 智能体并审查 diff 的工作流。
  🗓️ **首次/上次记录**：2026-12-12
  > 针对 Agent Skills 的清理、去重和质量评估工具或方法论。
  **目标用户**：构建和维护 AI 智能体技能库（Skills）的开发者及平台方。
  **痛点**：随着 Agent Skills 数量激增，出现了大量冗余、过时或质量不一的技能包，导致智能体调用效率下降和维护成本增加，缺乏有效的清理和治理机制。
  **为什么现在**：今日信号显示 Skills 生态从“集合”向“方法论”和“委派机制”演进，出现了针对特定工作流（如委派编码任务）的专用技能包。
  **1周验证**：一周内收集 50 个热门 Skills 仓库，运行去重和质量评分脚本，验证是否能识别出 80% 的冗余技能。
  **MVP 功能**：技能包元数据解析；重复/过时技能检测；技能质量评分算法
  **变现**：SaaS 订阅 + API 调用计费
  **证据**：github-trending-js:amElnagdy_delegate-skills, github-trending:mattpocock_skills, github-trending:obra_superpowers
  *分类：AI 开发工具*

- **AI 智能体远程操控：从“跨设备共享”到“iPhone 远程 Mac”与“本地优先工作台”**
  📈 **进展**：新增 V2EX 信号：用户分享通过“哈基米”（原生远程）替代 UU 远程来操控 AI 编码智能体，强调原生体验的低延迟和稳定性；Runner 0.22.0 发布，新增免账号直连远程控制与 iOS 公测，进一步降低移动端管理 Agent 的门槛。
  🗓️ **首次/上次记录**：2026-12-12
  > 提供移动端（iPhone）和本地优先（OpenBot）的 AI 智能体远程监控与控制工具，实现“随时随地”管理 Agent。
  **目标用户**：需要在不同设备间切换或远程监控 AI 智能体执行过程的开发者
  **痛点**：AI 智能体通常在本地终端或 IDE 中运行，当用户离开电脑或想在另一台设备上查看/控制智能体状态时，缺乏一种轻量级、低延迟的“智能体专用”远程桌面方案。
  **为什么现在**：今日信号强调了“原生”体验对“第三方远程工具”的替代，以及移动端对 AI 编码智能体的直接控制需求。
  **1周验证**：一周内开发一个 iOS 客户端原型，通过 WebSocket 连接本地 Runner 0.22.0，测试延迟和稳定性。
  **MVP 功能**：iOS 原生远程连接；免账号直连协议；Agent 状态实时同步
  **变现**：免费基础版 + Pro 订阅（高级监控功能）
  **证据**：v2ex:programmer:1264964, v2ex:share:1264772
  *分类：AI 基础设施*

- **QuotaPanel: AI 订阅额度与成本聚合监控**
  📈 **进展**：新增开源中国信号：QuotaPanel v0.5.0 发布，新增额度快满自动提醒及 30 天额度历史曲线功能；新增 V2EX 信号：用户分享“2026 AI 用量年鉴”网页，通过本地 Agent 快速输出年度 AI 使用结果卡片，反映用户对 AI 成本回顾的强烈需求。
  🗓️ **首次/上次记录**：2026-12-13
  > 跨平台 AI 额度、重置时间及消耗成本的聚合监控与年度分析工具。
  **目标用户**：同时使用 Claude、Codex、Cursor 等多个 AI 服务的重度开发者。
  **痛点**：用户分散在不同 AI 平台的订阅额度、重置时间及消耗成本，缺乏统一的视图来监控“余额”和“重置”，导致在额度耗尽前无法及时切换模型或调整使用策略。
  **为什么现在**：今日信号显示该领域从单纯的“额度监控”扩展到“年度用量分析”和“多模型成本对比”，且出现了针对特定模型（如 GPT-6.3 Astra）的用量追踪需求。
  **1周验证**：一周内集成 Claude 和 Codex 的 API 额度查询，开发一个简单的 Web 仪表盘展示历史曲线。
  **MVP 功能**：多平台额度聚合面板；额度快满自动提醒；30 天/年度用量历史曲线
  **变现**：免费基础版 + 高级分析订阅
  **证据**：oschina:504213, v2ex:share:1264899
  *分类：AI 开发工具*

- **Agent-Desktop: 标准化 AI 智能体计算机操作 CLI 接口**
  📈 **进展**：新增开源中国及即刻信号：OpenAI 发布 Skydive，通过实时视频流和音频令牌实现比现有 CUA 快 17 倍的电脑操控；DeepSeek V4.1-Flash-1214 发布，重点强化 CUA 能力，支持后台执行长程复杂任务。这表明底层 OS 交互接口正成为大模型厂商的核心竞争点。
  🗓️ **首次/上次记录**：2026-11-26
  > 提供名为 agent-desktop 的 CLI 工具，封装底层操作系统交互，允许 AI 智能体通过标准命令执行鼠标、键盘及屏幕感知操作，简化智能体与物理/虚拟桌面的连接。
  **目标用户**：构建需要执行桌面操作（点击、输入、截图）的 AI 智能体应用的开发者
  **痛点**：AI Agent 从“代码生成”向“环境交互”演进时，缺乏统一、低耦合的基础设施层，导致每个开发者都要重复造轮子处理底层 OS 交互。
  **为什么现在**：今日信号显示“计算机操作”能力正从通用 CLI 接口向“实时视频流+语音”的高性能原生集成演进，且 DeepSeek 等开源模型也在强化此能力，竞争加剧。
  **1周验证**：一周内开发一个 CLI 原型，支持通过命令控制鼠标和键盘，并测试与 Skydive 的兼容性。
  **MVP 功能**：标准 CLI 接口封装 OS 交互；实时视频流接入；音频令牌支持
  **变现**：开源免费 + 企业版高级功能订阅
  **证据**：jike-ai-explore:6b20707ddad3a5d399f1e04d, oschina:deepseek-v4-1-flash-1214, oschina:openai-skydive
  *分类：AI 基础设施*


### 📡 待验证信号

- **OpenAI Skydive 实时视频流操控**

- **DeepSeek V4.1-Flash-1214 CUA 能力强化**

- **V2EX 用户分享“2026 AI 用量年鉴”**

- **GitHub Trending: mksglu/context-mode**


### 🔨 本周建议动手

- **构建基于 SQLite FTS5 的工具输出隔离中间件**

- **开发 iOS 原生远程连接客户端**

- **集成多平台 AI 额度查询 API**



---

## 📎 arXiv Artificial Intelligence · 2026-12-15

### 📄 论文列表

- **AtomHarness：面向高效智能体机器人的原子级驾驭**
  *AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots*

  📄 `arXiv:2612.22959` · cs.RO, cs.AI, cs.CL
  👥 **作者**：Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, Di Wu, Yuzhang Shang
  🏛️ **单位**：University of Central Florida, University of Arizona
  📝 **摘要**：本文提出AtomHarness，一种基于原子动作（atoms）的高效智能体机器人框架。针对现有系统因每步调用LLM导致的高成本和低延迟问题，作者将任务分解为具有单一可检查效果的短动作。研究发现，执行原子动作主要依赖精确控制而非推理，且解析原语与冻结的视觉-语言-动作（VLA）模型在不同原子类型上各有优势。AtomHarness利用LLM规划器生成任务级计划，根据优势分配由解析原语或VLA执行具体原子，仅在失败时调用LLM进行恢复。实验表明，无需任务记忆或微调，该方法在LIBERO-PRO上将冻结π0.5的成功率提升48.0个百分点，在RoboTwin 2.0上提升15.8个百分点，并以1/7的LLM调用量和约1/80的输入token数匹配了Harness VLA的性能。
  🔗 [PDF](https://arxiv.org/pdf/2612.22959v1)

- **静默补全：语言模型如何处理未陈述的物理前提**
  *Silent Completion: What Language Models Do with Unstated Physical Premises*

  📄 `arXiv:2612.22952` · cs.CL, cs.AI
  👥 **作者**：Arkan Kautsar, Shibo Jin
  🏛️ **单位**：University of Pennsylvania
  📝 **摘要**：本研究探讨了前沿语言模型在解决物理问题时对未陈述标准理想化前提（如无摩擦斜坡）的“静默补全”行为。通过为每个物理问题构造删除前提和注入矛盾两种单编辑版本，作者发现模型能捕捉几乎所有矛盾，却很少标记被删除的前提，即使这些前提涉及教科书惯例未确定的开放间隙。进一步实验表明，要求模型比较两种显式解读可恢复间隙标记能力而不增加误报；而要求模型在解题前陈述假设虽能增加前提可见性，却会提高完整问题上的误报率且未改善间隙检测。该研究建议物理基准测试应记录假设披露和间隙标记，以揭示模型做出的具体物理选择，而非仅评估其是否与未陈述的惯例一致。
  🔗 [PDF](https://arxiv.org/pdf/2612.22952v1)

- **即时世界：一个随用户探索而增长的智能体世界模型**
  *Just-in-Time Worlds: An Agentic World Model That Grows Where You Go*

  📄 `arXiv:2612.22951` · cs.CV, cs.AI
  👥 **作者**：Canyu Zhao, Xunzhi Xiang, Zhu Yu, Wenbo Hu, Kunhao Liu, Hao Chen, Mingyu Liu, Weijie Wang, Hua Geng, Duochao Shi, Liyang Li, Ying Shan, Chunhua Shen
  🏛️ **单位**：Zhejiang University, Tencent ARC Lab, Nanjing University
  📝 **摘要**：本文提出JiT-World，一种即时（Just-in-Time）智能体世界模型，旨在构建随用户探索而动态生成的世界。针对视频模型缺乏显式世界状态、编码智能体难以实时建模所有表面和运动的局限，JiT-World通过2D框连接编码智能体与流式视频模型。智能体按需构建3D框布局和NPC程序，世界引擎将其投影为2D框，视频模型结合这些框及基于相机位姿检索的历史片段生成视频。由于2D框可从野外视频中追踪，该模型无需昂贵的3D标注即可学习。实验表明，JiT-World实现了按需世界构建、持久的用户与NPC交互以及视野外动态，兼具视频模型的视觉真实感和智能体的逻辑构建能力，并能直接受益于两者未来的技术进步。
  🔗 [PDF](https://arxiv.org/pdf/2612.22951v1)

- **LLM多轮交互失败的元认知解剖**
  *The Metacognitive Anatomy of Multi-Turn Failures in LLMs*

  📄 `arXiv:2612.22939` · cs.CL, cs.AI
  👥 **作者**：Gabrielle Kaili-May Liu, Ben Bogin, Shawn Xu, Dror Marcus, Shruthi Prabhakara, Avinatan Hassidim, Yossi Matias, Arman Cohan, Alon Jacovi, Mohit Agarwal
  🏛️ **单位**：Yale University, Google Research
  📝 **摘要**：本研究首次系统分析了大语言模型（LLM）在多轮交互中元认知行为与失败模式的关系。借鉴心理学范式，作者从LLM中引出8种元认知判断，并将其与模型内部表征及特定多轮失败（如上下文丢失、自相矛盾）的起始相关联。在跨越10多个领域的多个模型和任务中，研究发现：(a) LLM的元认知判断从第一轮起就较弱且受领域限制，但其结果可从判断前的隐藏状态线性解码，表明存在表达瓶颈而非监控信息缺失；(b) 多轮失败模式在领域内可线性解码，其可言语化签名在失败后随轮次累积；(c) 多轮失败有时先于可言语化元认知信号的退化，但这种耦合具有失败模式特异性。这些发现挑战了仅依赖行为评估的充分性，并识别出可改善多轮失败和元认知的内部几何结构。
  🔗 [PDF](https://arxiv.org/pdf/2612.22939v1)

- **BigRabbit：基于动态合适批次大小的并发本地MoE服务**
  *BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching*

  📄 `arXiv:2612.22935` · cs.AI, cs.MA, cs.OS, cs.PF, cs.SE
  👥 **作者**：Nengneng Yu, Peiqing Chen, Yuchen You, Sixian Xiong, Yibo Zhao, Lin Yang, Zaoxing Liu
  🏛️ **单位**：University of Maryland, College Park, University of California, Los Angeles
  📝 **摘要**：本文提出BigRabbit，一种针对消费级GPU上自托管混合专家（MoE）模型的并发服务引擎，旨在解决权重超出显存导致的专家缓存与请求状态竞争问题。由于解码吞吐量在随上下文增长而缩小的内部批次大小处达到峰值，现有引擎往往错过该最优值。BigRabbit基于三个核心思想：(1) 一个仅依赖两个工作负载参数即可预测专家缺失并证明存在唯一最优批次大小的性能模型；(2) 一个无需知晓未来到达或输出长度即可近似离线全知调度的在线学习器；(3) 一个通过CUDA虚拟内存池在无拷贝情况下在请求状态和专家缓存间移动显存，并将多余请求暂停至主机内存而非重新计算的机制。实验显示，在35B至320B参数的MoE模型上，BigRabbit比最快的开源基线Strata提供高达1.75倍的解码吞吐量，并将多智能体构建速度提升1.13至6.58倍。
  🔗 [PDF](https://arxiv.org/pdf/2612.22935v1)



---

## 📎 arXiv Machine Learning · 2026-12-15

### 📄 论文列表

- **SuperSafe：基于约束强化学习的安全人形机器人全身控制**
  *SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning*

  📄 `arXiv:2612.22962` · cs.RO, cs.LG, eess.SY
  👥 **作者**：Sangli Teng, Huixuan Cheng, Andy Yat Ho Liu, Qiayuan Liao, Koushil Sreenath
  🏛️ **单位**：University of California, Berkeley
  📝 **摘要**：本文提出了SuperSafe，一种人形机器人全身控制框架，旨在解决在物理世界中追踪多样化人类动作时保持安全性的挑战。该方法将人形运动追踪建模为安全约束最优控制问题，并通过双层优化求解其表形形式。在内层问题中，利用可微世界模型学习预算条件追踪策略，其中预算规定了为确保安全可牺牲的追踪性能程度；外层问题则搜索最优预算。实验表明，该方法使单一策略能够在物理人形机器人上追踪高敏捷性人类动作，同时在动态环境中保持安全。演示视频展示了机器人在不同安全规范下模仿人类舞蹈并躲避障碍物的能力，这些躲避动作源于约束而非数据集本身。
  🔗 [PDF](https://arxiv.org/pdf/2612.22962v1)

- **基于雅可比与无迹非线性递归输入拒绝估计：刚度、阻尼及Bouc-Wen滞回的联合识别**
  *Jacobian-Based versus Unscented Nonlinear Recursive Input-Rejection Estimation: Joint Identification of Stiffness, Damping, and Bouc-Wen Hysteresis*

  📄 `arXiv:2612.22960` · cs.LG, eess.SY, math.OC
  👥 **作者**：Ibrahim Engin Taze, Martin Masanes Didyk, Yashar Eftekhar Azam
  🏛️ **单位**：Department of Civil and Environmental Engineering, University of New Hampshire, USA
  📝 **摘要**：本研究针对仅输出结构状态参数识别中未知激励带来的复杂性，开发了一种无迹实现的非线性递归输入拒绝估计器（NRIRE）。该方法用两次无迹变换替代一阶雅可比矩传播，同时保留代数输入拒绝特性，无需输入演化模型或显式输入估计。研究在两个三层剪切建筑基准上进行了验证：一个是具有未知刚度和阻尼的线性机械系统，另一个是首层具有Bouc-Wen滞回的系统，需额外估计内部状态和三个形状参数。数值结果表明，刚度识别效果相当，但在高噪声受损滞回基准中，无迹方法将平均最终关节参数误差从13.025%降低至10.696%；而在基线噪声健康滞回基准中，雅可比方法表现更好。这些初步结果展示了方法的可行性及场景依赖的权衡，而非普遍优越性。
  🔗 [PDF](https://arxiv.org/pdf/2612.22960v1)

- **世界模型的来源追踪：这个智能体是在我的世界模型中训练的吗？**
  *Provenance Tracing for World Models: Was This Agent Trained in My World Model?*

  📄 `arXiv:2612.22953` · cs.LG
  👥 **作者**：Bihe Zhao, Xun Wang, Franziska Boenisch, Adam Dziedzic
  🏛️ **单位**：CISPA Helmholtz Center for Information Security, TU Munich, Fraunhofer AISEC, Munich Center for Machine Learning
  📝 **摘要**：世界模型已成为智能体训练的基础环境，但现有机制无法验证部署的智能体是否源自特定的世界模型。本文提出了DreamPrint，首个能够追踪智能体至其训练世界模型的方法。通过在智能体策略中植入依赖密钥的信号来为世界模型添加水印，后续仅通过查询智能体即可恢复水印，从而确定其是否由特定世界模型训练。具体而言，世界模型所有者使用秘密密钥选择特定的潜在状态（锚点潜在变量），并将其与锚点动作配对；当智能体在锚点潜在变量附近采取锚点动作时，世界模型会轻微偏向。通过普通强化学习，智能体吸收了对这些锚点动作的偏好。在五个最先进的世界模型上的评估显示，该方法在保持标记智能体任务性能的同时，实现了高检测率和低误报率。
  🔗 [PDF](https://arxiv.org/pdf/2612.22953v1)

- **区间上凸赌博机的极小极大遗憾**
  *The minimax regret of convex bandits on an interval*

  📄 `arXiv:2612.22929` · cs.LG
  👥 **作者**：Andrew Gao, William Gao
  🏛️ **单位**：Stanford University
  📝 **摘要**：本文确定了一维赌博机问题中允许凸损失在轮次间变化的代价。对于T轮且从[0,1]到[0,1]的凸损失，相对于事后最佳固定点的极小极大期望遗憾量级为√(T log(2T))。即使是在游戏前固定的确定性二次序列，在精确反馈下也强制要求这一速率。上界允许损失作为过去动作和观测的函数被选择，且噪声条件均值为零、方差有界；对于具有此类噪声的固定未知损失，量级为√T。在下界中，连续最小化器位于嵌套区间内。对于上界，我们追踪事后最佳点位于一系列二进区间中每个区间的条件概率。该研究回答了Lattimore提出的关于变化凸目标是否比固定目标学习成本更高的问题，表明对抗速率严格介于√T和√(T log T)之间，而平稳问题达到较小的速率。
  🔗 [PDF](https://arxiv.org/pdf/2612.22929v1)

- **遗忘存在于Actor-Critic的何处？持续强化学习中的组件级诊断与针对性保护**
  *Where Does Forgetting Live in Actor-Critic? Component-Wise Diagnosis and Targeted Protection in Continual Reinforcement Learning*

  📄 `arXiv:2612.22921` · cs.LG, cs.AI
  👥 **作者**：Kisung Shin, Chang-Hoon Jeong, Hanwool Sul, Byoung-Tak Zhang
  🏛️ **单位**：Interdisciplinary Program in Artificial Intelligence, Seoul National University, Department of Computer Science and Engineering, Seoul National University
  📝 **摘要**：顺序学习任务的强化学习智能体倾向于覆盖之前学到的内容。现有方法通常预先决定保护对象（如所有权重或仅Actor），但很少检验这种固定选择是否与实际遗忘方式匹配。本文通过探测Actor-Critic智能体在持续训练过程中的Actor、Critic和共享编码器，发现遗忘远非均匀：Critic的值误差首先上升，策略分歧随后，而共享表示在任务性能崩溃后仍编码过去任务信息。然而，当将相同的保护预算置于单个组件时，保护Actor能保留过去任务性能，保护Critic保留最少。基于此，我们提出COMPASS（组件级保护分配）。COMPASS在训练期间测量每个组件相对于过去任务学习内容的偏移，并相应分配单一函数空间保护预算。在包含奖励、动力学和观测变化的任务序列中，COMPASS在保持过去任务性能方面与最佳手工挑选保护相当，同时学习新任务的速度接近无保护智能体，且在训练步数有限且目标冲突时优于仅保护Actor的方法。
  🔗 [PDF](https://arxiv.org/pdf/2612.22921v1)



---

## 📎 arXiv Computation and Language · 2026-12-15

### 📄 论文列表

- **从零到进化：Zevo 用于自我改进的自主模型开发**
  *From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo*

  📄 `arXiv:2612.22933` · cs.AI, cs.CL
  👥 **作者**：Haoyan Yang, Sai Akhil Kogilathota, Xiang Li, Solha Park, Tianming Sha, Jiawei Zhou
  🏛️ **单位**：Zesearch NLP Lab, Stony Brook University
  📝 **摘要**：本文提出了 Zevo，一个用于语言模型自我改进的自主多智能体系统，旨在将模型开发转化为基于反馈的持续过程。Zevo 协调模型改进的全生命周期，根据验证反馈和累积的执行经验，在连续迭代中调整实验策略。为了系统研究自主模型改进，作者引入了四个训练自主性级别和 ZevoBench 基准框架。在 32B 语言模型的通用指令微调及数学、医学、法律领域的特定模型改进评估中，Zevo 在 14 次运行中完成了 139 次训练迭代，消耗 3,224 GPU 小时。在独立保留测试集上，Zevo 演化的模型平均比起始模型和人类训练参考模型分别高出 11.79 和 4.57 个百分点。此外，连续实验在所有运行中均带来进一步改进，平均增益为 5.12 个百分点。该工作开源了 Zevo 并提供交互式研究平台，展示了自主多智能体系统在长周期实验和持续改进语言模型方面的潜力。
  🔗 [PDF](https://arxiv.org/pdf/2612.22933v1)

- **语码转换能力源于双语预训练**
  *Code-Switching Ability Emerges From Bilingual Pre-Training*

  📄 `arXiv:2612.22901` · cs.CL
  👥 **作者**：Dries Rooryck, Sara Kangaslahti, Nihal V. Nayak, Wilka Carvalho, David Alvarez-Melis
  🏛️ **单位**：Harvard University, Kempner Institute
  📝 **摘要**：本文首次对语言模型在双语预训练过程中语码转换（code-switching）能力的涌现进行了受控研究。尽管混合语言文本在预训练分布中占比极小，多语言模型仍表现出语码转换能力。作者在不包含混合语言文档的受控语料库上预训练英德双语语言模型，发现这些模型能连贯地进行语码转换，且表现优于仅用混合语言文本训练的小型模型。研究进一步分析了模型规模、数据量和语言不平衡对这种组合泛化能力的影响，发现随着数据增加，语码转换性能比模型规模增大更快达到平台期。此外，增加特定语言的数据能一致地改善切换到该语言的性能，并对从该语言切换出去产生依赖语言的效果。最后，对比了双语训练与引入混合语言数据的效果，发现后者能适度提升建模能力并帮助模型区分人类可接受的语码转换与消融版本。这些发现为理解语言模型如何学习语码转换提供了全面见解。
  🔗 [PDF](https://arxiv.org/pdf/2612.22901v1)

- **零代码预训练先验下子结构逻辑的神经可学习性与验证器信息效率**
  *Neural Learnability and Verifier Information Efficiency of Substructural Logic Under Zero-Code Pretraining Priors*

  📄 `arXiv:2612.22881` · cs.LG, cs.CL
  👥 **作者**：Kunjian Wang
  🏛️ **单位**：Beijing Computational Science Research Center
  📝 **摘要**：本研究探讨了 Transformer 语言模型在零代码预训练先验下获取子结构逻辑不变量（如结构使用、仿射所有权、线性量子资源守恒）的能力。作者将规范稳定器有向无环图（ResourceFlowDAG）一对一编译为结构化 Python、仿射移动 Rust 和线性 Stim QEC，并结合四路形式验证器和反事实捷径消除套件，在 TPU v5e 上评估了 1B DataDecide 模型。控制分词和解码上限后，揭示了 3.9 倍的子结构冗长税：仿射 Rust 平均估计 ID 令牌为 736.1，远高于 Stim 的 187.3，导致大量 Rust 回滚在 512 令牌上限处截断。在无混淆的 OOD-Scale Stim 电路中，子结构资源违反率（RVR）主导了失败模式。经典代码预训练（dolma1_7）在早期 OOD-Scale 迁移中表现积极，而 10 次 GRPO 迭代可将 Stim OOD-Scale RVR 降低最多 18.3 个百分点。残差流线性探针揭示了 Rust 中表征与生成的解离，量子比特排列测试则发现了显著的相对捷径差距。
  🔗 [PDF](https://arxiv.org/pdf/2612.22881v1)

- **KV-Cheese：面向长周期智能体的主动学习型 KV 驱逐**
  *KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents*

  📄 `arXiv:2612.22802` · cs.CL
  👥 **作者**：Wenhui Sun, Ming Zhao, Jianhua Lu
  🏛️ **单位**：Tsinghua University, Beijing, China
  📝 **摘要**：针对长周期工具使用智能体中探索性推理和工具观察占用大量上下文导致 GPU 内存耗尽及前缀缓存抖动的问题，本文提出了 KV-CHEESE，一种主动学习型 KV 驱逐机制与低侵入稀疏服务运行时的协同设计。KV-CHEESE 包含一个轻量级 Dual-Delta 控制器，以恒定大小的递归内存跟踪剧集历史和已提交的移除操作；运行时则保持逻辑前缀重用，无需重新预填充即可继续解码，并异步回收释放的物理槽位。在 SWE-Bench Pro V2 基准测试中，KV-CHEESE 在驱逐约 60% 的 KV 缓存的情况下，匹配了完整 KV 的通过率，且轨迹开销适中，避免了无训练驱逐启发式方法带来的额外轮次、工具调用和上下文增长。在多轮服务场景中，将驱逐的 KV 直接转化为可重用容量（无需重新预填充）使峰值吞吐量比弹性池化无驱逐基线提高约 40%，几乎是完整 KV 峰值吞吐量的两倍，并在 Hard-51 上实现了比完整 KV 高近 3 倍的全批次已解决任务吞吐量。
  🔗 [PDF](https://arxiv.org/pdf/2612.22802v1)

- **PROF 是否修复了其声称的问题？RLVR 中过程一致性过滤的诊断评估**
  *Does PROF Fix What It Claims? A Diagnostic Evaluation of Process Consistency Filtering in RLVR*

  📄 `arXiv:2612.22800` · cs.LG, cs.CL
  👥 **作者**：Mehreen Hossain Chowdhury, Sumaiya Ahmed Rani, Jannatul Fardus Rakhi, Syed Rifat Raiyan
  🏛️ **单位**：Islamic University of Technology, Gazipur, Bangladesh
  📝 **摘要**：本文独立重新实现了 PROF-GRPO（一种用于数学推理 RLVR 的过程奖励过滤方法），并进行了超越平均准确率的诊断评估，包括相对于基线模型的 pass@k、配对自举检验以及跨家族的推理-答案一致性（RAC）判断。在 MATH-500 上，基线 GRPO 运行并未显著改善 pass@1，而 PROF 过滤训练可靠地优于基线（+2.9 pp），但该对比无法证明 PROF 缓解了熵坍缩，因为基线本身没有 pass@1 增益可供支付。50 步 bf16 试点显示，尽管梯度流动且熵变化，但高达 70% 的回滚组奖励方差为零，导致无梯度贡献，这指向有效批量大小而非管道故障。两个不同模型家族的 RAC 判断器对 PROF-GRPO 差距的符号存在分歧且几乎不相关，其中一个具有明显的长度偏差。作者认为，平均准确率掩盖了这些细节，RLVR 方法的准确率声明应伴随 pass@k 锚点、配对显著性检验和多判断器忠实度分数。
  🔗 [PDF](https://arxiv.org/pdf/2612.22800v1)



---

## 📎 arXiv Computer Vision and Pattern Recognition · 2026-12-15

### 📄 论文列表

- **Track Action Model：将3D点跟踪器重构为通用化操作策略**
  *Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy*

  📄 `arXiv:2612.22942` · cs.CV
  👥 **作者**：Jini Yang, Chenglin Cui, Seungryong Kim, Changjae Oh
  🏛️ **单位**：KAIST AI, Queen Mary University of London
  📝 **摘要**：本文提出Track Action Model (TAM)，一种将预训练视频扩散3D点跟踪器重构为机器人操作策略的方法。TAM仅需单帧RGB-D观测和指令，即可预测锚定在初始场景上的密集3D场景运动，并通过动作头在任务相关点读取运动潜变量，预测完整的机器人位姿和夹爪指令序列。该模型仅在合成数据上训练，即可零样本迁移到包含遮挡、干扰物和倾倒动作的真实世界任务中，性能优于视频生成流水线和基于VLM的策略。此外，TAM仅需10个演示即可学习新任务并适应基线方法失败的布局。研究还发现，在动作学习过程中保留密集跟踪监督能同时提高预测准确性和任务成功率。
  🔗 [PDF](https://arxiv.org/pdf/2612.22942v1)

- **GenMap：利用视频生成先验扩展前馈3D重建**
  *GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors*

  📄 `arXiv:2612.22925` · cs.CV
  👥 **作者**：Qi Wu, Tarasha Khurana, Deva Ramanan, Khiem Vuong
  🏛️ **单位**：Carnegie Mellon University
  📝 **摘要**：大多数多视角前馈3D重建模型基于自蒸馏预训练图像编码器（如DINO）。本文证明视频扩散模型为扩展3D重建提供了更强基础，随着预训练模型容量增加，其几何精度提升更显著。作者提出GenMap，一种结合预训练视频扩散Transformer与直接几何解码的前馈模型，能在单次前向传播中从稀疏无位姿图像联合预测场景几何、相机位姿、内参及度量尺度。实验显示，在相同训练数据和监督下，1.3B至14B参数的视频扩散骨干网络比0.3B至6.7B的DINO初始化模型表现出更陡峭的精度提升。进一步训练后，14B模型在MapAnything基准中取得最佳点图精度，超越VGGT-Ω、Depth Anything 3等，平均点图误差降低30%以上。
  🔗 [PDF](https://arxiv.org/pdf/2612.22925v1)

- **Surround：通过持久3D条件从稀疏视角生成相机可控的360°视频**
  *Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning*

  📄 `arXiv:2612.22924` · cs.CV
  👥 **作者**：Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman
  🏛️ **单位**：Carnegie Mellon University, Meta Reality Labs
  📝 **摘要**：本文提出Surround，一种从可变数量的无序透视图像生成相机可控360°视频的方法。现有新视角合成方法通常生成窄视场角透视视频，而现有360°生成模型要么仅做全景外推，要么需要全景输入。Surround通过微调预训练视频扩散模型实现，利用点云渲染而非Plücker射线作为条件，以获得更精确的相机控制。由于360°渲染倾向于保持重建点在视野内，即使相机离开输入视场也能持续引导生成。此外，Surround将输入图像作为上下文以补充渲染缺失的外观细节。作者进一步将其蒸馏为少步自回归生成器，能以高达6.8帧/秒的速度流式传输长360°视频。实验表明，Surround在视频质量和相机控制上优于现有方法，且生成的视频能产生比透视方法更好的3D Gaussian Splatting重建。
  🔗 [PDF](https://arxiv.org/pdf/2612.22924v1)

- **TorchTomo：用于CT自校准和运动恢复的可微扫描几何**
  *TorchTomo: Differentiable Scan Geometry for CT Self-Calibration and Motion Recovery*

  📄 `arXiv:2612.22915` · eess.IV, cs.CV, cs.MS, physics.med-ph
  👥 **作者**：Mehmet Ozan Unal, Hasan Taşkın, Metin Ertas, Isa Yildirim
  🏛️ **单位**：Department of Electronics and Communication Engineering, Biomedical Imaging and AI Laboratory (BIAI Lab), Istanbul Technical University
  📝 **摘要**：CT重建通常假设扫描几何已知，但旋转中心偏移或患者运动会导致图像伪影。本文提出TorchTomo，一个支持平行束、扇形束和锥形束CT的PyTorch库，其中每视角角度、探测器/源偏移和扇形距离均为可训练参数。通过结合前向投影器、其精确离散伴随算子、反投影和FBP算子的几何梯度，TorchTomo利用重建自身的数据一致性作为无真值目标进行校准和运动估计。其CUDA反投影几何梯度在512像素、360视角下仅需4.15毫秒，比现有可微反投影器快30-60倍。在实测扫描中，旋转中心校准精度与精细网格搜索相当且速度快2.5-3.5倍；在模拟运动中，联合拟合每视角偏移和角度可将角度误差从0.303°降至0.162°。
  🔗 [PDF](https://arxiv.org/pdf/2612.22915v1)

- **NeuralBoneReg中的训练种子敏感性：一种无训练距离网格替代方案**
  *Training-Seed Sensitivity in NeuralBoneReg: A Training- Free Distance-Grid Alternative*

  📄 `arXiv:2612.22913` · cs.CV, cs.AI
  👥 **作者**：Hamed Amini, Shohreh Kasaei
  🏛️ **单位**：Department of Computer Engineering, Sharif University of Technology
  📝 **摘要**：在计算机辅助骨科手术中，将术前骨骼模型与术中不完整且含噪的点云配准是关键任务。NeuralBoneReg通过为每块骨骼学习无符号距离场（UDF）实现无配对数据配准，但其结果受训练种子影响。本研究量化了训练种子的影响，并对比了一种无训练的预计算点云距离网格（PDG）方法，结合缓存和基于平台的早停以减少运行时。在SpineDepth、UltraBonesHip和UltraBones100k数据集上评估发现，UDF训练的成功率差异达8.9-12.4个百分点，而PDG在SpineDepth上将成功率从88.8%提升至97.1%，在UltraBonesHip上比UDF平均成功率高12.9个百分点。PDG全流水线加速可达21倍，尽管构建2mm网格的时间（平均297秒）略长于UDF训练（约264秒）。
  🔗 [PDF](https://arxiv.org/pdf/2612.22913v1)



---
