# 岛屿周报 · 11月30日 - 12月06日

## 本周概览

本周共收录 295 篇文章，来自 31 个信息源，其中 295 篇具有较高关注度。主要关注领域：clustered。

---

## 本周核心


### 1. NFS2ROOT漏洞潜伏12年，攻击者可未授权远程获取Linux root权限

潜伏12年的Linux NFS高危漏洞NFS2ROOT（CVE-2026-99362）被披露，CVSS评分9.8。攻击者无需认证即可通过堆溢出缺陷远程获取root权限。该漏洞源于2014年引入的代码缺陷，影响所有运行NFSv4.1/4.2且暴露TCP 2049端口的服务器。官方已发布补丁，建议用户尽快升级内核或限制端口访问以缓解风险。

**来源**：[FreeBuf](https://www.freebuf.com/articles/system/515156.html)


### 2. 现在可以公开了

Scott Aaronson 证实 Anthropic 即将发布论文，提出针对 RingLWE 和 ModuleLWE 的准多项式量子算法。这意味着 NIST 标准化的部分后量子加密方案不再具备量子抗性，迫使领域回归通用 LWE 等更稳健但密钥更大的方案。虽然当前加密系统因算法常数大且需量子计算机而未受即时威胁，但这是密码学领域的重大突破。

**来源**：[Hacker News 首页](https://scottaaronson.blog/?p=10405)


### 3. 格问题的量子准多项式算法

Scott Aaronson 博客披露 Anthropic 即将发布关于格问题的准多项式量子算法论文。该算法由 AI 发现，表明 RingLWE 和 ModuleLWE 等主流后量子密码标准在量子计算下不再安全，尽管当前常数较大导致实用性有限。这一发现可能迫使后量子密码领域转向通用 LWE 等更稳健但密钥更大的方案。文章还回顾了围绕该消息泄露的争议及 Aaronson 本人受到的舆论压力。

**来源**：[Hacker News 首页](https://scottaaronson.blog/?p=10405)


### 4. Nvidia 向以色列带来 20 万块 GPU，推进 200 亿美元 AI 基础设施计划

Nvidia宣布在以色列投资约200亿美元建设AI基础设施，计划部署超过20万块GPU。该项目由Nebius、Crusoe、SDS AI和Highrise AI等“新云”提供商参与，数据中心将分阶段在2030年前上线。此举旨在解决以色列算力短缺问题，为当地初创企业和研究机构提供大规模计算资源，并深化Nvidia在以色列的业务布局。

**来源**：[Hacker News AI](https://www.calcalistech.com/ctechnews/article/dxjgchqry)


### 5. 英伟达联合供应链伙伴扩大美国制造：计划在美生产 5000 亿美元算力基础设施，提供超 30 万个岗位

英伟达在GTC大会宣布联合美光、德州仪器、台积电等供应链伙伴扩大美国制造，计划生产价值5000亿美元的算力基础设施，预计创造超30万个岗位。合作涵盖半导体、光通信及数据中心领域，并推出模块化AI工厂集装箱及多项人才培养计划，旨在推动美国制造业升级。

**来源**：[IT之家](https://www.ithome.com/1/035/218.htm)


### 6. AWS 为更雄心勃勃的智能体构建

AWS在re:Invent大会上发布Amazon Ergo（高性能开源权重模型）和AWS Greenlight（智能体治理服务），并更新Bedrock、Graviton5及Trainium能力。Ergo在软件工程和智能体工作流中表现优异，成本仅为同类模型的十分之一；Greenlight通过自动化推理将企业策略转化为确定性规则，帮助客户控制智能体权限并实现规模化部署。

**来源**：[AWS Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)


### 7. 亚马逊 Ergo：一款快速且高性价比的开放权重模型

亚马逊发布首个完全开放权重的智能推理模型 Amazon Ergo。该模型专为实际工作场景设计，在编码基准测试中位居美国开放权重模型首位，性能超越 GPT-5.5 和 Opus 4.8。Ergo 运行在 AWS Trainium3 上，速度超过 400 tokens/s，成本极具竞争力（输入 $1/M，输出 $3/M）。其架构为 1.1 万亿参数的混合专家模型，通过软硬件协同设计实现高效推理，并具备...

**来源**：[Hacker News 首页](https://www.aboutamazon.com/amazon-ergo)


### 8. Amazon Ergo 是亚马逊首个自研开源权重智能体编程前沿模型

亚马逊在2026年12月1日的AWS re:Invent大会上发布了其首个自研开源权重前沿模型Amazon Ergo。该模型专为智能体编程设计，拥有1.1万亿参数（MoE架构，激活550亿），支持100万token上下文。Ergo在Amazon Bedrock上的定价为每百万输入token 1美元，输出3美元，并支持零数据保留。其权重可在Hugging Face下载，兼容SGLang和vLLM，允...

**来源**：[Dev.to](https://dev.to/iacompa/amazon-ergo-is-amazons-first-in-house-open-weights-frontier-model-for-agentic-coding-475n)



---

## 趋势观察

本周信息集中在 clustered 等领域。从更长的时间维度看，这些方向正在持续演进，建议关注其后续发展与跨领域融合趋势。

---

*本报告由 RSS-Claw 岛屿周报 AI 自动生成*