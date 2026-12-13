---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 55 条内容中筛选出 19 条重要资讯。

---

**科技新闻**
1. [OpenAI 用 Lean 形式化证明 abc 猜想及黎曼猜想](#item-tech-news-1) ⭐️ 10.0/10
2. [GPU 图像匹配发现阿尔茨海默病论文中的重复图像](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenAI 和 Anthropic 前安全员工呼吁立法约束前沿 AI](#item-tech-news-3) ⭐️ 7.0/10
4. [Azure HorizonDB 正式可用，内置向量检索与 AI 能力](#item-tech-news-4) ⭐️ 7.0/10
5. [利用电磁故障注入提取博世智能家居设备固件](#item-tech-news-5) ⭐️ 6.0/10
6. [Datasette 新插件支持 Bluesky/AT Protocol 登录](#item-tech-news-6) ⭐️ 6.0/10
7. [AICon 北京：用了 AI 为何还不是 AI Native？从 FDE 到研发团队重构](#item-tech-news-7) ⭐️ 5.0/10
8. [CircleCI 扩展智能测试能力，降低 CI/CD 成本并加速 AI 开发](#item-tech-news-8) ⭐️ 5.0/10
9. [AICon 北京：以机密计算提升智能体可信度的技术探索](#item-tech-news-9) ⭐️ 5.0/10
10. [Rivian D2 与户外品牌定位的张力](#item-tech-news-10) ⭐️ 4.0/10
11. [快手 Vision 设计 Agent 多智能体实践（AICon 北京）](#item-tech-news-11) ⭐️ 4.0/10

**科技博客**
1. [软件缺陷是社会建构的](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [多州推迟医疗补助工作要求，数百万民众暂保医保](#item-finance-news-1) ⭐️ 7.0/10
2. [澳大利亚加密应用 Bamboo 冻结提现，1850 万美元客户资金被搁置](#item-finance-news-2) ⭐️ 6.0/10
3. [比特币质押协议 Babylon 存款 17 天内骤降 92%](#item-finance-news-3) ⭐️ 5.0/10
4. [澳大利亚总理将在 G-20 与 AI 负责人讨论网络攻击浪潮](#item-finance-news-4) ⭐️ 5.0/10
5. [比特币密码学家：转向新签名密码学必须成为比特币的首要任务](#item-finance-news-5) ⭐️ 5.0/10
6. [比特币 ETF 结束六周资金流出，单周净流入 5.71 亿美元](#item-finance-news-6) ⭐️ 5.0/10
7. [市场警示信号显示美国经济韧性承压](#item-finance-news-7) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 用 Lean 形式化证明 abc 猜想及黎曼猜想](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 于 12 月 11 日发布了一份在 Lean 中形式化验证的预印本，证明了 abc 猜想及相关数论结果，包括经典黎曼猜想和广义黎曼猜想。该证明总计约 10 万行 Lean 代码，其中 abc 猜想部分约 2.7 万行，超越数论部分约 7 万行，不含 mathlib 库。值得注意的是，OpenAI 的证明与 Levent Alpöge 此前用 Claude 辅助获得的 GRH 证明相互独立，因此三周内出现了两个不同的黎曼猜想证明。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中一个长期悬而未决的难题，它刻画了三个整数 a、b、c 满足 a+b=c 时，a、b、c 的“无平方因子部分”（radical）与 c 的大小之间的关系，其成立会牵动大量关于整数解分布的结论。近年来，Lean 4 配合 mathlib 库成为数学界用于机器可检验证明的主流工具，证明可以被逐行检查而不依赖人工审阅。据社区评论，OpenAI 此次发布的 Lean 证明规模约为 10 万行代码（其中 abc 部分约 2.7 万行、超越性部分约 7 万行，不含 mathlib），而 Levent Alpöge 团队也曾在 2026 年 12 月 7 日宣布借助 Claude 得到相关问题上的结果。

**「独立核验的可行性」** OpenAI 将 Lean 验证的证明发布在 openai/math 仓库中，社区报告该形式化开发约含 10 万行 Lean 代码（不含 mathlib），可供任何人直接检查。与此同时，Alpöge 借助 Claude 得到的证明至今未公开，目前仅有未经证明的 Lean 命题对外可见，因此 OpenAI 版本是当前唯一可供独立核验的完整形式化证明。

**「社区讨论」** 评论者指出，OpenAI 的证明包含扩展黎曼假设的证明，与 Alpöge 此前发表的 GRH 证明相互独立，因此三周内出现了两个不同的黎曼猜想证明。另有评论者质疑 Alpöge 提前宣布却未发布结果的做法，并讨论前沿实验室在重大发现上的发布路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nacionale.com/en/articles/has-abc-conjecture-been-proved-levent-alpoge-claude-claim-lean-statements">abc conjecture : Alpöge claims proof , details withheld</a></li>

</ul>
</details>

**标签**: `#number theory`, `#formal verification`, `#Lean`, `#AI research`, `#mathematics`

---

<a id="item-tech-news-2"></a>
### [GPU 图像匹配发现阿尔茨海默病论文中的重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer 开发了一套基于 GPU 的图像匹配工具，系统性地比对了阿尔茨海默病研究论文中的图像区域，报告检出约 0.1% 的文献存在图像重复使用。该工具允许裁剪、缩放、旋转、镜像、重新着色和对比度反转，但仅比较同一研究者的不同论文。作者指出这一数字是低估，因为并非所有欺诈都涉及图像重复，且调查仅覆盖最知名研究者；最严重的案例（如 Masliah）仍属罕见。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 图像重复使用是科研不端的一种常见形式，指同一张实验图片被裁剪、缩放、旋转、镜像或改色后出现在不同论文中，用以冒充独立实验结果。此前已有针对阿尔茨海默病领域论文图像重复的报道，本次工作则改用 GPU 加速的图像匹配方法，将同一研究者名下所有图像区域两两比对，以系统性地检测跨论文重复的像素。

**「影响」** 对科研诚信领域而言，该工具将图像取证从人工抽查扩展为可系统化的大规模筛查，但 0.1% 的检出率与仅限同一作者论文的比对范围，意味着它只能作为发现潜在问题的辅助手段，而非全面审计。

**「社区讨论」** 评论中，研究者 pcrh 指出 0.1% 的检出率是低估，因为并非所有欺诈都涉及图像重复，且调查仅覆盖最知名研究者；fc417fc802 则质疑仅按作者过滤的比对会漏掉跨作者重复，并指出撤稿论文常丢失图文件，使检测更困难。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>

</ul>
</details>

**标签**: `#scientific integrity`, `#image forensics`, `#GPU computing`, `#Alzheimer&\#x27;s research`, `#research fraud`

---

<a id="item-tech-news-3"></a>
### [OpenAI 和 Anthropic 前安全员工呼吁立法约束前沿 AI](https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/) ⭐️ 7.0/10

OpenAI 和 Anthropic 的前安全员工正推动立法，以减缓前沿 AI 开发，理由是实验室内部的竞争压力削弱了安全努力。这一动向表明，曾参与安全工作的内部人士认为，仅靠自愿承诺不足以应对风险。目前相关诉求仍处于倡议阶段，尚未形成具体法规或正式提案。

rss · TechCrunch · 12月12日 18:00

**「背景」** 前沿人工智能安全团队通常负责评估和缓解模型风险。OpenAI 和 Anthropic 均设有此类团队，但离职员工认为，实验室之间的竞争压力削弱了内部安全努力，因此转向立法机构寻求约束。

**标签**: `#AI safety`, `#regulation`, `#OpenAI`, `#Anthropic`, `#policy`

---

<a id="item-tech-news-4"></a>
### [Azure HorizonDB 正式可用，内置向量检索与 AI 能力](https://www.infoq.cn/article/E9ODYueYlXEEwaXj3Yuj?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

Azure HorizonDB 现已正式上线（GA），这是一款托管 PostgreSQL 数据库，内置向量检索与 AI 能力。该服务面向在 Azure 上构建 AI 和数据密集型应用的开发者，将向量搜索直接集成到 PostgreSQL 中，无需额外部署独立向量数据库。目前公开信息未提供具体性能基准或技术细节。

rss · InfoQ 人工智能 · 12月13日 10:00

**「背景」** PostgreSQL 生态中向量检索通常依赖扩展（如 pgvector）实现，Azure HorizonDB 则将向量检索与 AI 能力作为内置功能提供。

**「影响」** 对于在 Azure 上构建 AI 应用的开发者而言，这意味着可以使用单一托管 PostgreSQL 服务同时处理关系型数据和向量相似度搜索，从而减少对独立向量数据库的依赖。不过，由于缺乏公开的性能基准，其实际性能优势尚未得到验证。

**标签**: `#Azure`, `#PostgreSQL`, `#vector database`, `#AI`, `#database`

---

<a id="item-tech-news-5"></a>
### [利用电磁故障注入提取博世智能家居设备固件](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) ⭐️ 6.0/10

该 GitHub 项目文档展示了通过电磁故障注入（EMFI）从博世智能家居设备中提取固件的具体方法，为硬件安全从业者提供了一条可复现的实践路径。EMFI 是一种成熟的硬件安全技术，通过电磁脉冲诱导芯片电压毛刺，从而绕过安全机制或读取受保护内存。该项目属于应用型研究而非突破性发现，但明确演示了针对嵌入式 IoT 设备的实际攻击面。

hackernews · flotwig · 12月13日 04:34 · [社区讨论](https://news.ycombinator.com/item?id=50872883)

**「背景」** 电磁故障注入通过外部电磁场在芯片内部产生瞬时电压波动，可能使处理器跳过安全检查或错误执行指令，从而泄露原本受保护的数据。在硬件安全研究中，固件提取是评估设备安全性的常见目标，而 EMFI 是绕过调试接口保护或加密启动的常用手段之一。

**「社区讨论」** 社区讨论中，有用户分享了使用线圈和高压发生器进行 DIY 故障注入的实践经验，并质疑烧断调试接口的设备是否仍能抵御此类攻击。另有用户询问能否用类似方法提取博世 Intuvia 自行车码表的固件，但未获直接回应。

**标签**: `#hardware-security`, `#embedded-systems`, `#fault-injection`, `#IoT-security`, `#firmware-analysis`

---

<a id="item-tech-news-6"></a>
### [Datasette 新插件支持 Bluesky/AT Protocol 登录](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison 发布了 Datasette 的新认证插件 datasette-auth-atproto 0.1，允许用户使用 Bluesky 账号或任何其他 AT Protocol 身份登录 Datasette 实例。与需要先在第三方服务中配置 OAuth 提供商的 datasette-auth-github 不同，该插件安装后即可直接使用，无需任何前置设置。登录过程使用类似 URL 的标识符（例如 simonwillison.net）作为身份，体验与 OpenAI 的登录方式相似。

rss · Simon Willison · 12月12日 23:54

**「背景」** Datasette 的认证与权限系统通过插件扩展登录方式，此前使用 GitHub 等第三方 OAuth 登录需要先在对应服务商的控制台配置集成。datasette-auth-atproto 利用 AT Protocol 的身份验证机制，绕过了这一配置步骤，使安装即用的认证成为可能。

**「影响」** 对于 Datasette 实例运营者而言，这意味着可以跳过第三方 OAuth 仪表盘的配置流程，直接为实例启用 Bluesky 或 AT Protocol 身份登录，降低了部署认证功能的门槛。

**标签**: `#datasette`, `#authentication`, `#atproto`, `#bluesky`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [AICon 北京：用了 AI 为何还不是 AI Native？从 FDE 到研发团队重构](https://www.infoq.cn/article/HudecAvLqT7KaIJ8dtKr?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

这是 AICon 全球人工智能开发与应用大会（北京站）的一篇会议演讲预告，主题为“用了 AI，为什么还不是 AI Native？从 FDE 到研发团队的组织重构”。演讲的核心论点是：仅仅在现有流程中引入 AI 工具，并不足以让组织成为 AI Native，真正的转变需要从 Forward Deployed Engineer（FDE，前置部署工程师）这一角色出发，对研发团队的组织结构进行重构。需要说明的是，本次抓取到的来源仅包含标题与原文链接，没有正文内容，因此演讲的具体观点、案例与结论均无法核实。

rss · InfoQ 人工智能 · 12月13日 12:00

**「背景」** AI Native 指从架构、流程到组织都围绕 AI 原生设计，而非在既有系统上叠加 AI 能力；FDE 则是一种直接深入客户现场、把工程能力与业务交付绑在一起的工程师角色。这两个概念常被用来解释“工具已用、组织未变”的落差。

**标签**: `#AI Native`, `#organizational change`, `#forward deployed engineers`, `#R&amp;D teams`, `#conference talk`

---

<a id="item-tech-news-8"></a>
### [CircleCI 扩展智能测试能力，降低 CI/CD 成本并加速 AI 开发](https://www.infoq.cn/article/q3t1Hl9l6I6jbFSPvClt?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

CircleCI 宣布扩展其智能测试能力，旨在降低 CI/CD 成本并加速 AI 驱动开发。据 InfoQ 报道，此次扩展涉及 CircleCI 的智能测试相关功能，但具体版本、功能细节和可用性尚未在报道中披露。该消息目前仅代表厂商公告，尚无法确认其实际交付能力或独立验证结果。

rss · InfoQ 人工智能 · 12月13日 11:00

**「背景」** CircleCI 的 Smarter Testing 是一套旨在降低持续集成/持续交付（CI/CD）流水线成本与时间的能力组合。随着 AI 编码代理生成更多代码，测试负载激增，此次扩展新增了动态并行（Dynamic Parallelism）与智能测试选择，以帮助工程团队应对这一变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infoq.com/news/2026/12/circleci-ai-testing/">CircleCI Expands Smarter Testing to Reduce CI/CD Costs and ...</a></li>
<li><a href="https://automate.bworldtools.com/Articles/2026-12-04_CircleCI_Smarter_Testing_Cuts_CI_CD_Costs_Boosts_AI_Dev_i5j.html">CircleCI&#x27;s Smarter Testing: How AI Is Slashing CI/CD Costs ...</a></li>
<li><a href="https://news.lavx.hu/article/circleci-expands-smarter-testing-to-cut-ci-cd-costs-as-ai-coding-agents-flood-pipelines">CircleCI Expands Smarter Testing to Cut CI/CD Costs as AI ...</a></li>

</ul>
</details>

**标签**: `#CI/CD`, `#CircleCI`, `#AI-driven development`, `#testing`, `#DevOps`

---

<a id="item-tech-news-9"></a>
### [AICon 北京：以机密计算提升智能体可信度的技术探索](https://www.infoq.cn/article/ZES8LizghMsKKrd3RfF0?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

AICon 全球人工智能开发与应用大会北京站发布了一篇题为《机密计算赋能智能体可信的技术探索与实践》的文章，主题是将机密计算（confidential computing）应用于 AI 智能体，以提升其可信度。文章定位为一场会议的技术分享，涵盖技术探索与工程实践两个层面。需要说明的是，本次抓取到的内容仅包含标题与原文链接，没有正文，因此具体的技术方案、所依赖的硬件或平台能力、以及实际效果均无法核实。

rss · InfoQ 人工智能 · 12月13日 10:00

**「背景」** 大语言模型应用正从以指令交互为核心的聊天模式，演进为依托云端基础设施部署和运行、能够自主规划并调用云端工具与服务、访问数据并执行复杂任务的在线智能体系统，Muse、Grok Bot 等个人智能体应用即为例证。这类系统在云端处理敏感数据，机密计算通过硬件级隔离保护使用中数据，成为提升智能体可信度的一种技术路径。AICon 北京 2026 大会将于 12 月 18-19 日举办，该议题将分享相关技术探索与实践。

**「对开发者和企业的影响」** 对部署智能体的开发者和企业而言，机密计算提供了一条可落地的安全路径：将模型和数据置于受保护的可信执行环境中，在训练、微调和推理阶段同时保护数据与模型知识产权，并缓解提示注入、数据暴露等智能体安全风险。随着智能体安全事件频发，机密计算正被用作锁定 AI 模型的安全保险库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infoq.cn/article/ZES8LizghMsKKrd3RfF0">机密计算赋能智能体可信的技术探索与实践｜AICon北京 - InfoQ</a></li>
<li><a href="https://aicon.infoq.cn/2026/beijing/presentation/7489">机密计算赋能智能体可信的技术探索与实践－AICon北京2026 议题</a></li>
<li><a href="https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-ai">Confidential AI - Azure Confidential Computing | Microsoft Learn</a></li>
<li><a href="https://www.computerworld.com/article/4245310/ai-agent-security-concerns-kick-start-confidential-computing.html">AI agent security concerns kick-start confidential computing</a></li>
<li><a href="https://www.ibm.com/think/tutorials/ai-agent-security">AI Agent Security Best Practices and Tutorial | IBM</a></li>

</ul>
</details>

**标签**: `#confidential computing`, `#AI agents`, `#trust and security`, `#technical practice`, `#AICon`

---

<a id="item-tech-news-10"></a>
### [Rivian D2 与户外品牌定位的张力](https://techcrunch.com/2026/12/12/can-rivians-adventurous-spirit-survive-the-robotaxi-era/) ⭐️ 4.0/10

TechCrunch 的评论指出，Rivian 以户外探险为核心的品牌定位与其新自动驾驶网约车车型 D2 存在明显张力。文章称 D2 是 Rivian 面向 Uber 的自动驾驶车型，但只提出品牌可能如何演化，没有提供规格、发布时间、运营地区或实际可用性。因此，这属于媒体观点，而非已交付能力或独立验证结果。

rss · TechCrunch · 12月12日 18:06

**「背景」** Rivian 的品牌形象长期与户外探险和越野生活方式绑定，而它新推出的 D2 是一款面向 Uber 的自动驾驶网约车，两者形成鲜明对比。这一背景有助于理解外界对其品牌定位能否适应自动驾驶时代的讨论。

**「对 Uber 乘客与 R2 车主的影响」** 由于 D2 目前仍为预生产车型，且 Rivian 计划到 2028 年才通过 Uber 合作提供自动驾驶出行服务，Uber 乘客与 Rivian 现有车主短期内都无法实际使用该车，因此品牌定位之争目前仍是规划层面的问题，而非已交付产品的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notateslaapp.com/news/5163/rivian-introduces-its-tesla-cybercab-competitor-the-r2-d2">Rivian Introduces Its Tesla Cybercab Competitor... - Not a Tesla App</a></li>
<li><a href="https://www.cnbc.com/2026/12/09/rivian-autonomy-ai-day.html">Rivian details Claude AI integration, Tesla-like driving technologies</a></li>

</ul>
</details>

**标签**: `#Rivian`, `#robotaxi`, `#autonomous vehicles`, `#brand strategy`, `#EV`

---

<a id="item-tech-news-11"></a>
### [快手 Vision 设计 Agent 多智能体实践（AICon 北京）](https://www.infoq.cn/article/PdR8vDsy5Y5CFo6zMa53?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

InfoQ 在 AICon 全球人工智能开发与应用大会（北京）栏目下发布了一篇会议演讲摘要，主题为快手 Vision 设计 Agent 的多智能体架构与人机协同实践。该演讲面向 AI 应用开发者，介绍快手在设计场景下构建 Agent 系统的工程经验。本次抓取到的 RSS 条目仅包含标题与原文链接，未提供演讲正文，因此智能体分工方式、模型选型、评测指标等具体技术细节无法确认。

rss · InfoQ 人工智能 · 12月12日 15:00

**「背景概念」** 多智能体系统指由多个承担不同职责的 Agent 协同完成任务的架构，常用于把复杂流程拆分为规划、执行、校验等阶段；设计 Agent 则指能够理解设计需求并生成或修改界面与视觉稿的 AI 系统。人机协同强调在自动化流程中保留人工审核与干预环节，以控制生成结果的质量与可控性。

**标签**: `#multi-agent systems`, `#human-machine collaboration`, `#design agent`, `#Kuaishou`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 作者认为，软件缺陷并非像运行速度那样是程序自身的客观事实，而是程序与使用、维护它的人之间关系的产物。理解这一点，需要先弄清“谁在定义缺陷”。

**「方案」** 文章以多个例子说明缺陷的社会性：作者曾把引导流程中用户无法交互的步骤隐藏起来，结果用户报“间歇性视觉 bug”，最终回退改动；功能缺失本身也可算缺陷，因为用户只关心“不能用”。专业软件还有“你拿错了”类缺陷，如 Linux 安装失误，只有熟练用户才有资格判定。缺陷的判定者随项目规模变化：小项目由开发者决定，稍大由用户决定，大公司则由所有者（如经理、大客户）决定。因此“无缺陷代码”在概念上不可能——它要求开发者、老板和用户对程序应然状态完全一致，而人类无法完美一致。尽管如此，消除“明显缺陷”一端仍值得努力。

**「启示」** 作者的核心结论是：没有人能写出无缺陷代码，缺陷是利益相关者期望的落差，而非纯程序属性。对超级智能 AI 代理也应保持合理预期：它们能减少明显缺陷，但无法消除社会性缺陷。

**标签**: `#software engineering`, `#requirements`, `#bug management`, `#product development`, `#AI coding agents`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [多州推迟医疗补助工作要求，数百万民众暂保医保](https://www.marketwatch.com/story/medicaid-work-rule-grace-period-allows-millions-to-keep-health-insurance-for-now-bb24b5e4?mod=mw_rss_topstories) ⭐️ 7.0/10

至少 29 个州和华盛顿特区将推迟实施医疗补助（Medicaid）的工作要求，使数百万低收入居民在州政府处理行政负担期间暂时保留医疗保险。

rss · MarketWatch · 12月12日 18:28

**「背景」** 2025 年 7 月 4 日签署的《2025 年预算协调法案》要求 44 个州在 2027 年 1 月 1 日前，将医疗补助（Medicaid，面向低收入人群的政府医疗保险）资格与工作活动挂钩，但多数州尚未建成相应的行政系统。

**「影响」** 此次宽限期使 29 个州及华盛顿特区的数百万低收入成年人暂时保留医疗补助（Medicaid）保障，避免因工作申报要求而立即失去保险覆盖和就医渠道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openmedicaid.org/insights/work-requirements-2026">Medicaid Work Requirements 2026: State-by-State Tracker</a></li>
<li><a href="https://stateline.org/2026/12/11/majority-of-states-need-to-delay-enforcing-work-requirements-on-medicaid-populations/">Majority of states need to delay enforcing work requirements ...</a></li>
<li><a href="https://www.hhs.gov/sites/default/files/national-work-requirements-fact-sheet.pdf">Medicaid Work Requirement Fact Sheet: National - HHS.gov</a></li>

</ul>
</details>

**标签**: `#Medicaid`, `#healthcare policy`, `#work requirements`, `#health insurance`, `#state policy`

---

<a id="item-finance-news-2"></a>
### [澳大利亚加密应用 Bamboo 冻结提现，1850 万美元客户资金被搁置](https://www.coindesk.com/business/2026/12/12/australian-crypto-app-bamboo-freezes-withdrawals-leaving-usd18-5-million-of-customer-funds-in-limbo) ⭐️ 6.0/10

澳大利亚加密应用 Bamboo 已冻结提现，导致约 1850 万美元客户资金暂时无法取出。该金额来自媒体报道，属于当前实际状况，而非预测或目标。

rss · CoinDesk · 12月12日 16:55

**「背景」** Bamboo 于 12 月 12 日暂停提现和交易，此前其服务提供商破产、加密货币价格暴跌，导致流动性紧张。用户约 1850 万美元资金被冻结，用户作为无担保债权人，在清算中受偿顺序靠后。

**「影响」** Bamboo 的用户（澳大利亚加密货币投资者）无法提取约 1850 万美元（约 2830 万澳元）资金；由于平台条款规定客户并不实际持有加密货币，这些用户可能作为无担保债权人参与破产清算，回收前景不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/12/12/australian-crypto-app-bamboo-freezes-withdrawals-leaving-usd18-5-million-of-customer-funds-in-limbo">Australian crypto app Bamboo freezes withdrawals, leaving $18 ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4680858-bamboo-freezes-withdrawals-investments-at-risk/">Bamboo freezes withdrawals, leaving $18.5 million in ...</a></li>
<li><a href="https://www.coindesk.com/business/2026/12/12/australian-crypto-app-bamboo-freezes-withdrawals-leaving-usd18-5-million-of-customer-funds-in-limbo">Australian crypto app Bamboo freezes withdrawals, leaving $18 ...</a></li>
<li><a href="https://tradeassi.com/en/news/story/australian-crypto-app-bamboo-enters-administration-freezing-millions-in-customer-funds">Bamboo Crypto App Administration: $20M Frozen - tradeassi.com</a></li>
<li><a href="https://stalkchain.com/news/bamboo-australia-administration-withdrawals-frozen-unsecured-creditors">Bamboo Administration: Withdrawals Frozen, Users Unsecured ...</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#Australia`, `#withdrawal freeze`, `#customer funds`, `#platform risk`

---

<a id="item-finance-news-3"></a>
### [比特币质押协议 Babylon 存款 17 天内骤降 92%](https://www.coindesk.com/business/2026/12/12/bitcoin-staking-pioneer-babylon-sees-deposits-plunge-92-in-17-days-as-kraken-exits) ⭐️ 5.0/10

据 CoinDesk 报道，比特币质押协议 Babylon 的存款在 17 天内下降 92%，同期交易所 Kraken 退出该平台。报道未提供存款的基准数值、具体原因或更广泛的市场背景，因此该事件的完整影响尚无法评估。

rss · CoinDesk · 12月12日 18:55

**「背景」** Babylon 是比特币质押协议，允许用户存入 BTC 以获取收益，Kraken 曾是其主要质押合作方之一。Kraken 退出后撤走约 3.3 万枚 BTC，使质押量从约 4.16 万枚降至约 5,400 枚（总锁仓价值从 24.8 亿美元降至 1.94 亿美元），协议正转向 Aave 借贷，并有一项关闭提案待批。

**「影响」** Kraken 于 12 月 10 日终止其基于 Babylon 的比特币质押服务后，约 3.3 万枚 BTC 被提取，占协议总流出逾九成，Babylon 锁仓量较 11 月 25 日下降逾 92%，质押者资金被赎回，协议转向 Aave 借贷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/12/12/bitcoin-staking-pioneer-babylon-sees-deposits-plunge-92-in-17-days-as-kraken-exits">Bitcoin staking pioneer Babylon sees deposits plunge 92% in ...</a></li>
<li><a href="https://financefeeds.com/babylons-bitcoin-staking-deposits-plunge-92-as-kraken-exits/">Babylon’s Bitcoin Staking Deposits Plunge 92% as Kraken ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4681453-babylon-staking-deposits-kraken-exit/">Babylon’s staking deposits fall 92% as Kraken exits</a></li>
<li><a href="https://financefeeds.com/babylons-bitcoin-staking-deposits-plunge-92-as-kraken-exits/">Babylon Bitcoin Staking Drops 87% in 8 Days as Kraken Exits</a></li>
<li><a href="https://coinalertnews.com/news/2026/12/13/babylon-staking-plunges-kraken-exit">Babylon Bitcoin Staking Plunges 87% as Kraken Exits</a></li>
<li><a href="https://news.finst.com/en/articles/babylon-sees-btc-deposits-plunge-after-kraken-exit">Babylon Sees BTC Deposits Collapse After Kraken Exit</a></li>

</ul>
</details>

**标签**: `#Bitcoin staking`, `#Crypto markets`, `#Babylon`, `#Kraken`, `#Deposit flows`

---

<a id="item-finance-news-4"></a>
### [澳大利亚总理将在 G-20 与 AI 负责人讨论网络攻击浪潮](https://cointelegraph.com/news/australian-pm-to-discuss-wave-of-cyberattacks-with-ai-chiefs-at-g-20?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

澳大利亚总理计划在 G-20 峰会上与人工智能企业负责人讨论近期网络攻击浪潮。区块链安全平台 Immunefi 数据显示，2026 年前 11 个月加密货币黑客攻击事件数量几乎增至原来的三倍。

rss · Cointelegraph · 12月13日 10:11

**「背景」** 此前澳大利亚已遭遇一波针对至少 20 家企业和两个政府部门的网络攻击，据报道导致数千万人的个人数据泄露；阿尔巴尼斯总理在迈阿密 G-20 峰会上将与 AI 技术领袖讨论网络安全问题。

**「对加密资产持有者的影响」** 加密资产持有者面临更高的资金被盗风险：Immunefi 数据显示，2026 年 11 月确认的关键安全漏洞达 37 个，而一年前仅 6 个，其中 19 个直接威胁用户资金。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cointelegraph.com/news/australian-pm-to-discuss-wave-of-cyberattacks-with-ai-chiefs-at-g-20">Australian PM to discuss cyberattacks with AI chiefs at G - 20</a></li>
<li><a href="https://misryoum.com/widespread-cyber-attacks-target-australian-retailers-banks-government">Massive cyber - attacks hit Australian retailers, banks, and government</a></li>
<li><a href="https://novaglobalnews.com/news/crypto/crypto-hacks-nearly-triple-as-ai-reshapes-the-hunt-for-security-flaws-immunefi">Crypto hacks nearly triple as AI reshapes the... | Nova Global News</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#crypto`, `#policy`, `#G-20`, `#blockchain`

---

<a id="item-finance-news-5"></a>
### [比特币密码学家：转向新签名密码学必须成为比特币的首要任务](https://www.theblock.co/news/ecosystems/2026-12-12-bitcoin-cryptographer-says-moving-to-new-signature-cryptography-has-to-be-bitcoins-top-priority-455046) ⭐️ 5.0/10

比特币密码学家蒂姆·拉芬警告，OpenAI 和 Anthropic 发现的新攻击可能迫使比特币转向新的签名密码学，一次性成本高昂，但之后破解每个密钥的成本可能很低。

rss · The Block · 12月12日 21:12

**「背景」** 比特币交易依赖签名密码学（用于验证交易所有权的数学方法）来确保安全，新攻击威胁这一基础，可能迫使网络进行昂贵升级。

**标签**: `#Bitcoin`, `#cryptography`, `#security`, `#blockchain`, `#risk`

---

<a id="item-finance-news-6"></a>
### [比特币 ETF 结束六周资金流出，单周净流入 5.71 亿美元](https://www.theblock.co/news/markets/2026-12-12-bitcoin-etfs-snap-six-week-outflow-streak-with-571-million-weekly-inflow-despite-friday-losses-455042) ⭐️ 5.0/10

比特币 ETF 上周录得 5.71 亿美元净流入，结束了连续六周的资金流出。比特币和 Hyperliquid 基金是 15 个追踪类别中仅有的两个实现资金流入的类别。

rss · The Block · 12月12日 19:01

**「背景」** 此前比特币 ETF 经历了连续六周的资金流出，本次净流入为六周来首次。

**标签**: `#Bitcoin ETFs`, `#crypto fund flows`, `#digital assets`, `#asset management`, `#market sentiment`

---

<a id="item-finance-news-7"></a>
### [市场警示信号显示美国经济韧性承压](https://www.marketwatch.com/story/markets-fear-tighter-fed-policy-will-choke-economic-growth-these-gauges-show-its-already-happening-d8c20cd4?mod=mw_rss_topstories) ⭐️ 5.0/10

金融市场正对美国经济的韧性发出多项警示信号，显示市场担忧美联储收紧货币政策可能已开始抑制经济增长。

rss · MarketWatch · 12月13日 14:00

**「背景」** 美联储持续收紧货币政策，市场担心政策过度紧缩将拖累经济增长，这些担忧正反映在多项市场指标上。

**标签**: `#Federal Reserve`, `#monetary policy`, `#economic growth`, `#market indicators`, `#US economy`

---