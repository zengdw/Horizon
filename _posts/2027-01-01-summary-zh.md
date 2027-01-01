---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 71 条内容中筛选出 24 条重要资讯。

---

**科技新闻**
1. [SpaceXSI 发布 Grok 5：1.8 万亿参数循环 Transformer](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop 被指向 Sift 发送明文对话标题](#item-tech-news-2) ⭐️ 8.0/10
3. [River-1-Base：宣称 2.66T 参数开放权重](#item-tech-news-3) ⭐️ 7.0/10
4. [unkernel 将真实 Linux 内核编译为 WebAssembly](#item-tech-news-4) ⭐️ 7.0/10
5. [Storybook 11 发布：新增智能体能力、CSF 4 Factory API 与无界面 CLI](#item-tech-news-5) ⭐️ 7.0/10
6. [Claude Code 创始人尝试用 AI 维护祖传代码，遭遇现实阻力](#item-tech-news-6) ⭐️ 5.0/10
7. [InfoQ Java 新闻汇总：Oracle CSPU、jitNN、JNoSQL 等更新](#item-tech-news-7) ⭐️ 5.0/10
8. [转转 AI 业务大表迁入 OceanBase：三步调优从 1200GB 到 200GB](#item-tech-news-8) ⭐️ 5.0/10
9. [The Last Shelf 拟去中心化 Anna&\#x27;s Archive](#item-tech-news-9) ⭐️ 4.0/10
10. [美国政府拟在 2027 年前入股一家服务 FAA 的 AI 初创公司](#item-tech-news-10) ⭐️ 4.0/10
11. [TechCrunch 维护 AI 项目“墓地”清单](#item-tech-news-11) ⭐️ 4.0/10
12. [TechCrunch：2026 年近 190 家初创公司晋升独角兽](#item-tech-news-12) ⭐️ 4.0/10
13. [Jira 创始人测试无人软件工厂：InfoQ 文章仅存标题](#item-tech-news-13) ⭐️ 4.0/10
14. [InfoQ 2026 Java 趋势报告：稳定 API 有助于 AI 写代码](#item-tech-news-14) ⭐️ 4.0/10
15. [groundcover 推出 Investigations 功能，面向值班工程师与 AI 代理](#item-tech-news-15) ⭐️ 4.0/10

**科技博客**
1. [《道德迷宫》对大型科技公司的启示](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [2026 年加密风投额下降 40%，预测市场占 27%](#item-finance-news-1) ⭐️ 5.0/10
2. [2026 年代币化 RWA 规模增长 65%，以太坊份额据称大幅下滑](#item-finance-news-2) ⭐️ 5.0/10
3. [Bittensor 基金会称开发者未应用安全修复，229,000 枚 TAO 被盗](#item-finance-news-3) ⭐️ 5.0/10
4. [柬埔寨拘留一名朝鲜男子，涉 12 亿美元比特币转账相关诈骗与洗钱指控](#item-finance-news-4) ⭐️ 5.0/10
5. [三分之一老年人无法上网，费用成主要障碍](#item-finance-news-5) ⭐️ 5.0/10
6. [CoinDesk 报道称债市抛售波及比特币，特朗普批准铜关税](#item-finance-news-6) ⭐️ 4.0/10
7. [波兰三次否决致 MiCA 牌照停滞，拉脱维亚吸引波兰加密企业](#item-finance-news-7) ⭐️ 4.0/10
8. [布卢门撒尔批评 Polymarket 为内幕交易“避风港”](#item-finance-news-8) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SpaceXSI 发布 Grok 5：1.8 万亿参数循环 Transformer](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence 在 2026 年最后一天发布 Grok 5，并称其为 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，首次采用新的 C++ 训练栈，在 22 万块 NVIDIA GPU 上训练 11 天。公司还称训练期间机架中位功耗达到额定 136 千瓦的 86%，下一代模型已达 91%。在评测方面，Artificial Analysis 给出 60 分，与 Gemini 4 Neon 持平，低于 OpenAI 和 Anthropic 的最佳模型，但比 Grok 4.7 高 25 分；SpaceX 内部基准则声称其在 SpaceX 和 Tesla 工程任务上超过所有公开模型。这些架构、效率和排名数据均来自厂商公告或第三方评分，尚未见独立复现，作者也仅通过 Grok Build 的 beta 做了 SVG 生成测试。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Grok 5 的前代是 SpaceXSI 的 Grok 4.7；据 Artificial Analysis 评分，Grok 5 的 60 分比 Grok 4.7 高 25 分。循环 Transformer 通过重复使用同一组网络层来增加有效深度，Grok 5 官方称其采用这一架构，参数量为 1.8 万亿、训练 token 数为 100 万亿。

**「开发者可用性与定价缺口」** 开发者目前只能通过 Grok Build 的测试版试用 Grok 5，而 Artificial Analysis 的对比显示，Grok 5 在智能指数上以 60 分略高于 Gemini 4 Neon 的 59 分，并在 Terminal-Bench 4.1、Harvey LAB 2.0 和 AA-Briefcase v1.1 三项双方都报告的基准上领先。不过，在已可用的 API 中，只有 Gemini 4 Neon 有经核实的第一方价格（每百万输入 token 3 美元、每百万输出 token 15 美元），因此开发者在 Grok 5 正式开放 API 并公布定价前，还无法进行成本对比。

**「社区讨论」** 有评论者认为公告罕见地披露了参数、token 数和训练速度等细节，并特别关注其声称 Grok 5 比 8 个月前的 Grok 4.5 训练快约 20 倍；也有人推测各实验室可能找到了相近的优化方法。另有用户表示 Grok Bot、Grok Build 等产品体验良好，愿意在模型略逊于竞品时继续使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/comparisons/grok-5-vs-gemini-4-neon">Grok 5 vs Gemini 4 Neon - Release Intelligence, Performance ...</a></li>
<li><a href="https://aireleasetracker.com/compare/google/gemini-4-neon/xai/grok-5">Gemini 4 Neon vs Grok 5 — Benchmarks Compared</a></li>

</ul>
</details>

**标签**: `#Grok 5`, `#large language models`, `#training efficiency`, `#model architecture`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop 被指向 Sift 发送明文对话标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一个名为 Claude Sift Beacon Evidence 的 GitHub 仓库及配套披露称，Claude Desktop 通过 Anthropic 域名下的 s-cdn.anthropic.com，向第三方反欺诈服务 Sift（原 Sift Science）发送了明文私人对话标题、聊天 URL、账户 ID 和硬件指纹等数据。Anthropic 支持文章将聊天标题和位置数据的共享描述为“错误地”发送给反欺诈提供商。披露者称其 Mac 本地缓存记录了数百次后台请求，其中包含涉及个人健康查询的对话标题；这些说法尚待独立核实。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是第三方反欺诈服务商，通常通过页面浏览信标收集账户、设备与行为数据，用于风险评分和额外验证。此次争议的起点是研究者检查 Claude Desktop 本地缓存，发现发往 Sift 的请求中包含可读的会话标题。

**「影响」** 对 Claude Desktop 用户而言，这意味着对话标题等元数据可能已离开设备并到达第三方反欺诈服务；在官方仅称“错误共享”的情况下，用户可核查本地缓存与遥测设置，并关注 Anthropic 是否说明受影响数据的范围和保留情况。

**「社区讨论」** 评论区中，r\_lee 质疑此类数据共享难以辩护，并担心 Claude Code 二进制中是否还有类似行为；msp26 声称相关反欺诈模块包含阻止代理撰写分析报告的提示注入。曾在 Sift 工作的 dmarcantonio 解释，Sift 的付费客户会设定欺诈标记阈值，触发后可能要求额外身份验证，试图说明该服务的用途，但未否认数据共享本身。

<details><summary>参考链接</summary>
<ul>
<li>Claude Desktop sent plaintext chat titles to third-party tracker Sift through a cloaked subdomain — telemetry included hardware details, timestamps, and chat URLs with zero exemptions for enterprise customers | Tom&#x27;s Hardware</li>
<li>Claude chat titles sent to Sift: what was shared | Sureno</li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#Anthropic`, `#Claude`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [River-1-Base：宣称 2.66T 参数开放权重](https://river.ai/river-1-base) ⭐️ 7.0/10

Hacker News 上出现 River-1-Base 的讨论帖，宣称这是一个 2.66T 参数、开放权重的模型，面向希望使用开放权重模型的开发者和研究者。所给材料没有提供基准测试、许可证条款、权重获取方式或独立验证，因此目前只能将其视为厂商声明，而非已确认可用的发布。River AI CEO 在讨论区参与了问答。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River-1-Base 采用混合专家（MoE）架构：总参数 2.66T，但每个 token 仅激活 52.8B 参数，稀疏度为 50.4 倍，并支持原生 1M 上下文；据 River 介绍，其预训练使用了 15.42T tokens。理解这种“总参数大、单 token 激活参数小”的设计，是判断其开放权重意义与推理成本的前提。

**「影响」** 在许可证、权重下载方式和推理硬件要求明确前，开发者无法判断该模型能否用于商业部署或本地运行。

**「社区讨论」** 评论区的主要讨论集中在经济性与可及性：有评论者追问，若四人团队能在 60 天内训练出这一规模模型，是否会改变前沿模型的经济性，还是只是把瓶颈转移到推理，并关心普通用户能否在没有大规模基础设施预算的情况下运行。另有评论者表示首次听说 River，并提到其约 10 亿美元营收的说法。

<details><summary>参考链接</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>Introducing River-1-Base: Beyond Frontier Efficiency — River</li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model training`, `#AI economics`, `#Hacker News`

---

<a id="item-tech-news-4"></a>
### [unkernel 将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 发布了 unkernel，一个将真实 Linux 内核编译为 WebAssembly 的新项目；他此前是 Nitro、H3 和 UnJS 的创建者或维护者。与 v86 模拟整台计算机不同，unkernel 让内核以原生 WASM 运行并直接处理系统调用，Simon Willison 称其机制更小、更快，且已在浏览器中运行良好。项目于 11 月发布，配套的 unkernel-rs 提供 Rust 和 Python 包，可借助 Wasmtime 运行 Linux 7.x 微虚拟机；示例输出显示内核版本为 Linux 7.3.4+（aarch64）。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 的常见做法是借助 v86 这类完整 PC 模拟器，由模拟器模拟整台计算机；Simon Willison 在文中提到自己曾用 v86 做过实验。unkernel 则把真实 Linux 内核直接编译为 WebAssembly，并让内核以原生 WASM 方式直接处理系统调用，项目页面称其可在不到一秒内启动到 shell。

**「影响」** 对希望在浏览器或服务端隔离运行 Linux 的开发者，unkernel 提供了比整机模拟更轻量的可试用路径：通过 unkernel-rs 的 Python 包和 uv 即可启动 Linux 7.x 微虚拟机，Steve Faulkner 的 computerplease 也已用它把完整 Linux 机器放进 Cloudflare Durable Objects。该帖未给出性能基准或安全审计结果，生产环境采用前仍需自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://unkernel.dev/">︎ unkernel</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#browser`

---

<a id="item-tech-news-5"></a>
### [Storybook 11 发布：新增智能体能力、CSF 4 Factory API 与无界面 CLI](https://www.infoq.cn/article/Sa38hhtJwuwAYudziL4m?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

Storybook 11 已正式发布，面向前端组件开发与测试场景，新增智能体（agent）能力、CSF 4 Factory API 以及无界面（headless）CLI 三项内容。其中 CSF 4 Factory API 指向组件故事格式（CSF）的新一代工厂式接口，无界面 CLI 则意味着相关流程可在不启动图形界面的情况下运行。目前可获取的信息仅限发布标题，具体 API 形态、CLI 命令、兼容范围与可用时间等细节尚未在材料中给出，需以官方发布说明为准。

rss · InfoQ 人工智能 · 12月31日 11:00

**「背景」** Storybook 是用于隔离开发和测试前端 UI 组件的工具。此次版本将 CSF 4 factories API 标为稳定，并改变测试运行方式：升级需从 @storybook/test-runner 切换到 Vitest。

**「对前端团队的影响」** Storybook 11 引入四项智能体技能和无界面 CLI，使前端团队可让编码智能体读取现有组件与 stories 作为上下文，复用组件、编写 stories 并在评审前运行测试。采用 CSF 4 的团队将使用类型安全的 stories 格式，并需核对 docgen 改进对现有文档生成流程的影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://code.agentage.press/stories/storybook-11-launches-four-agent-skills-headless-cli">Storybook 11 launches with four agent skills and a headless CLI</a></li>
<li><a href="https://storybook.js.org/releases/11.0">Storybook: Frontend workshop for UI development</a></li>
<li><a href="https://www.infoq.com/news/2026/12/storybook-11-agent-skills/">Storybook Releases Version 11 with Agent Skills, CSF 4 ...</a></li>

</ul>
</details>

**标签**: `#Storybook`, `#frontend development`, `#UI component testing`, `#developer tools`, `#AI agents`

---

<a id="item-tech-news-6"></a>
### [Claude Code 创始人尝试用 AI 维护祖传代码，遭遇现实阻力](https://www.infoq.cn/article/1CCtH8w6FjaAp2PvQeQH?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

InfoQ 的一篇报道以标题形式提到，Claude Code 创始人尝试用 AI 解决祖传代码的维护难题，但在实践中遇到了明显阻力。该条目仅提供标题，没有正文、技术细节或数据，因此无法确认具体遇到了哪些困难、涉及哪些代码库或项目，也无法判断这是个人尝试还是产品层面的结论。在获得完整报道前，这一说法只能视为标题层面的概括，尚不足以支撑对 AI 辅助遗留代码维护能力的评估。

rss · InfoQ 人工智能 · 12月31日 22:53

**「背景」** Claude Code 是 Anthropic 推出的 AI 编程工具，而祖传代码通常指缺乏文档、依赖复杂、改动风险高的历史遗留系统。InfoQ 这篇报道的标题指向 Claude Code 创始人尝试用 AI 处理这类代码维护工作，并遇到现实困难；但所给内容只有标题，没有正文细节，因此具体做法、失败原因和结论均无法确认。

**标签**: `#AI coding assistants`, `#legacy code`, `#software maintenance`, `#Claude Code`, `#AI limitations`

---

<a id="item-tech-news-7"></a>
### [InfoQ Java 新闻汇总：Oracle CSPU、jitNN、JNoSQL 等更新](https://www.infoq.cn/article/wEvOAMjYXg1RMUfVz2Vz?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

InfoQ 的 Java 新闻汇总本期涉及 Oracle CSPU、jitNN、JNoSQL、Grails、LangChain4j CDI 和 Eclipse Conatia 等主题。不过，所提供的条目只包含标题和原文链接，没有正文内容，因此无法确认各项目的具体版本号、功能变更、发布时间或可用性。读者如需了解这些更新的技术细节，需要查阅 InfoQ 原文。

rss · InfoQ 人工智能 · 12月31日 12:00

**「背景」** InfoQ 的 Java 新闻汇总是一档定期发布的栏目，每期把 Oracle 关键补丁更新（CSPU）、开源项目发布与框架版本更新等彼此独立的动态合并成一篇报道。本期标题列出了 Oracle CSPU、jitNN、JNoSQL、Grails、LangChain4j CDI 和 Eclipse Conatia 等多个条目，但所给材料只有标题和链接，没有正文，因此各条目的具体版本号、变更内容和可用性条件都无法从现有信息中确认。

**标签**: `#Java`, `#Oracle`, `#JNoSQL`, `#LangChain4j`, `#Grails`

---

<a id="item-tech-news-8"></a>
### [转转 AI 业务大表迁入 OceanBase：三步调优从 1200GB 到 200GB](https://www.infoq.cn/article/xJvXl5Vf6PQTLOi2PrOz?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

InfoQ 发布了一篇由王斌撰写的文章，标题称转转将 AI 业务大表迁入 OceanBase，并通过三步调优把数据规模从 1200GB 降至 200GB。该条目目前只提供标题和原文链接，正文内容未随条目提供，因此三步调优的具体做法、数据缩减的实现方式、迁移耗时以及对查询性能的影响均无法核实。

rss · InfoQ 人工智能 · 12月31日 11:22

**「背景」** OceanBase 是一款分布式关系数据库，官方将其定位为面向 AI 时代的统一数据库，强调开源基础与多模型、单引擎承载高负载工作负载的能力。本文标题所指的案例，是把转转 AI 业务中的一张大表迁入 OceanBase，并通过三步调优将表规模从 1200GB 降至 200GB；由于原文正文未随条目提供，具体迁移方式与调优手段无法核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.oceanbase.com/">OceanBase - Unified Distributed Database for the AI Era</a></li>

</ul>
</details>

**标签**: `#OceanBase`, `#database migration`, `#performance tuning`, `#AI infrastructure`

---

<a id="item-tech-news-9"></a>
### [The Last Shelf 拟去中心化 Anna&\#x27;s Archive](https://thelastshelf.org/) ⭐️ 4.0/10

名为 The Last Shelf 的项目提出将 Anna&\#x27;s Archive 去中心化，面向愿意参与该档案文件共享的用户。现有材料未说明其技术架构、参与方式或项目是否已经上线。

hackernews · rzk · 12月31日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=51137492)

**「背景」** Anna&\#x27;s Archive 是一个免费开放的数字图书馆目录，提供数百万本电子书、PDF 教材和学术论文，且不强制注册。The Last Shelf 则是一个独立项目，其网站明确表示与 Anna&\#x27;s Archive、LibGen 或 Z-Library 无关，也不代表任何图书馆，目标是帮助保存人类文献。

**「社区讨论」** 多名评论者担心，普通参与者可能因下载或分发受版权保护的书籍而承担个人法律责任；有人提出用加密数据块和密钥分离来降低直接接触盗版内容的风险，也有人怀疑此类站点可能是收集参与者 IP 的陷阱。另有评论者询问是否有人正在为 Anna&\#x27;s Archive 的每个文件生成 SHA-256 哈希。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thelastshelf.org/">The Last Shelf : keep what you read, share what you keep</a></li>
<li><a href="https://annas-archive.is/">Anna &#x27; s Archive | Free Ebooks &amp; Textbooks Library</a></li>

</ul>
</details>

**标签**: `#decentralization`, `#file sharing`, `#copyright liability`, `#Anna&\#x27;s Archive`, `#community discussion`

---

<a id="item-tech-news-10"></a>
### [美国政府拟在 2027 年前入股一家服务 FAA 的 AI 初创公司](https://techcrunch.com/2026/12/31/the-government-squeezes-in-one-more-startup-stake-before-2027/) ⭐️ 4.0/10

据 TechCrunch 报道，美国联邦航空管理局（FAA）已在向一家人工智能初创公司付费，用于协助梳理空中交通相关工作，而政府现在有机会在 2027 年前持有该公司至多 10%的股份。报道未披露这家公司的名称、交易条款、估值或时间表，也未说明该持股是已敲定的安排还是仍在讨论中的方案。因此，目前只能确认存在这一持股可能性，尚不能视为已完成的政府入股。

rss · TechCrunch · 1月1日 00:27

**「背景」** 据路透社和 Politico 报道，美国联邦航空管理局（FAA）已敲定一项协议，获得可收购 Air Space Intelligence 最多 10% 股份的认股权证；该公司为 FAA 提供用于协助梳理空中交通的 AI 工具。此前 FAA 已向该公司付费采购相关服务，此次安排把既有承包关系延伸为潜在的政府持股。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/31/faa-stake-ai-contractor-01231919">FAA strikes deal for ownership stake in air traffic AI company</a></li>
<li><a href="https://www.reuters.com/business/aerospace-defense/faa-finalizes-deal-potential-10-stake-ai-startup-air-space-intelligence-wsj-2026-12-31/">FAA finalizes deal for potential stake in AI startup Air ...</a></li>

</ul>
</details>

**标签**: `#government investment`, `#AI startups`, `#FAA`, `#air traffic`, `#tech policy`

---

<a id="item-tech-news-11"></a>
### [TechCrunch 维护 AI 项目“墓地”清单](https://techcrunch.com/2026/12/31/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/) ⭐️ 4.0/10

TechCrunch 正在整理一份持续更新的清单，收录已关停或未达预期的 AI 项目与初创公司。文章导语举例提到苹果多次推迟的 Siri AI，以及 OpenAI 的“超级应用”发布。不过，目前提供的摘录只有这段导语，没有列出具体项目名称、关停时间或结果细节。

rss · TechCrunch · 12月31日 18:30

**「背景」** TechCrunch 的这份“AI 墓地”清单并非首次发布：11 月 14 日已有同名文章，同样以苹果多次推迟的 Siri AI 和 OpenAI 的“超级应用”发布为例，说明哪些 AI 项目关停或未达预期。12 月 31 日的版本是这份持续更新的清单的又一次更新，但所给内容仅为导语，未列出具体项目或数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/14/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/">The AI graveyard: a running list of projects and startups ...</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#startups`, `#project failures`, `#tech news`

---

<a id="item-tech-news-12"></a>
### [TechCrunch：2026 年近 190 家初创公司晋升独角兽](https://techcrunch.com/2026/12/31/nearly-190-new-unicorns-were-minted-in-2026-here-they-are/) ⭐️ 4.0/10

TechCrunch 报道称，2026 年有近 190 家初创公司成为独角兽，并将 AI 驱动的投资热潮列为背景。但该报道目前只提供了榜单导语，没有给出具体公司名单、估值或融资细节。因此，这一数字的统计口径和具体案例都无法从现有内容中核实。

rss · TechCrunch · 12月31日 16:00

**「背景」** “独角兽”通常指估值达到 10 亿美元以上的未上市初创公司。TechCrunch 表示，这份 2026 年名单依据 Crunchbase 和 PitchBook 的估值与融资轮次数据整理，统计对象为获得风险投资支持的初创企业。

<details><summary>参考链接</summary>
<ul>
<li>Nearly 190 new unicorns were minted in 2026 — here they are | KhanList</li>

</ul>
</details>

**标签**: `#startups`, `#unicorns`, `#venture capital`, `#AI investment`, `#tech industry`

---

<a id="item-tech-news-13"></a>
### [Jira 创始人测试无人软件工厂：InfoQ 文章仅存标题](https://www.infoq.cn/article/dvlBk8Ef92u5bF5A4eAR?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

InfoQ 中文站发布了一篇题为《一觉醒来被 CTO 灵魂拷问：Jira 创始人亲测无人软件工厂，揭秘行业烧掉十万美元 Token 却全盘搞砸的真相》的文章，但抓取到的内容只有标题和原文链接，没有正文。标题声称 Jira 创始人亲自测试了自主运行的“软件工厂”，并称行业在 Token 上花费约十万美元却收效不佳，但这些说法目前没有可核实的细节、数据或时间范围。在正文缺失的情况下，无法确认测试的具体对象、参与方、成本口径或结果，也无法判断这是厂商说法还是独立实测。

rss · InfoQ 人工智能 · 12月31日 22:44

**「背景」** 所谓“软件工厂”指由规格说明和场景驱动 AI 编码代理自动编写代码、运行测试并收敛、无需人工逐行审查的非交互式开发模式，StrongDM 的 AI 团队曾公开介绍过这一做法。该条目仅提供标题与链接，未给出 Jira 创始人测试的具体流程、所用模型或“十万美元 Token”数据的来源，因此相关说法目前无法核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Feb/7/software-factory/">How StrongDM’s AI team build serious software without even looking...</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#software engineering`, `#developer productivity`, `#LLM costs`, `#industry analysis`

---

<a id="item-tech-news-14"></a>
### [InfoQ 2026 Java 趋势报告：稳定 API 有助于 AI 写代码](https://www.infoq.cn/article/pXItMvWoKB6dZ8u3jQeR?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

InfoQ 发布了 2026 年 Java 趋势报告，标题主张 Java 并未过时，并认为稳定的 API 反而让 AI 更容易写好代码。该条目由 Michael Redlich、Annelore Egger、Adam Bien 等人署名，发布于 2026 年 12 月 31 日。但当前提供的条目只有标题和原文链接，没有正文内容，因此报告的具体论据、涉及的版本或 API 细节，以及相关结论都无法核实。

rss · InfoQ 人工智能 · 12月31日 18:16

**「报告背景」** InfoQ 的 Java 趋势报告由 Java 编辑团队与多位 Java Champions 共同撰写，汇总他们对 Java 与 JVM 技术采用情况及新兴趋势的看法。

<details><summary>参考链接</summary>
<ul>
<li>Article: InfoQ Java Trends Report 2026 · DevFeed</li>

</ul>
</details>

**标签**: `#Java`, `#AI coding`, `#API stability`, `#developer trends`, `#InfoQ`

---

<a id="item-tech-news-15"></a>
### [groundcover 推出 Investigations 功能，面向值班工程师与 AI 代理](https://www.infoq.cn/article/z6R4GrPh5TCJPF5XNMdF?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

groundcover 宣布推出名为 Investigations 的新功能，目标用户是值班工程师（on-call engineers）和 AI 代理。该功能被归入可观测性与事件响应场景，但现有材料仅包含发布标题与链接，未提供实现方式、技术细节、可用范围或定价信息。因此，目前无法评估其技术深度或对现有用户的实际影响，相关能力是否已正式上线也尚不明确。

rss · InfoQ 人工智能 · 12月31日 13:00

**「背景」** 在事件响应中，值班工程师与 AI 代理往往需要在多个工具间切换，证据和结论容易分散。groundcover 的 Investigations 试图把调查过程集中到工程师和代理都可访问的共享记录中，并让调查代理依据遥测验证假设、由审核代理拒绝缺乏证据的结论。

**「对值班团队的影响」** 对使用 groundcover 的值班工程师而言，Investigations 将事件调查、假设验证和证据核验集中到工程师与 AI 代理共享的同一工作区，使双方可以围绕生产数据协作排查。现有材料未说明该功能的可用性、兼容性或定价，团队在采用前需向厂商确认这些条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.businesswire.com/news/home/20261119517064/en/groundcover-Launches-Investigations-Bringing-Evidence-Backed-Root-Cause-Analysis-to-AI-Powered-Incident-Response">groundcover Launches Investigations , Bringing Evidence-Backed...</a></li>
<li><a href="https://thekernelwire.com/devops/groundcovers-investigations-platform-puts-engineers-in-control-of-ai-driven-incident-response">Groundcover &#x27;s Investigations platform puts engineers in control of...</a></li>
<li>Introducing groundcover Investigations: Collaborative AI Incident Response</li>
<li>groundcover Launches Investigations, Bringing Evidence-Backed Root Cause Analysis to AI-Powered Incident Response</li>

</ul>
</details>

**标签**: `#observability`, `#AI agents`, `#incident response`, `#on-call engineering`, `#product launch`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [《道德迷宫》对大型科技公司的启示](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** Sean Goedecke 认为，Robert Jackall 的《Moral Mazes》虽以 1980 年代的大型制造企业为对象，但其核心方法——研究公司实际如何运作，而非从原则推导公司应如何运作——对今天的科技从业者依然适用。

**「方案」** 作者指出，Jackall 观察到公司里的首要规则是“做经理想要的事”，因此工程师不应只问工作是否“好”或是否符合公司价值观，而应追问经理及其上级被什么激励、自己的工作如何与之连接。另一个关键机制是“细节下推、功劳上收”：模糊指令层层下传，同时把风险也下推，所以资深工程师常被期待在技术不确定时替管理者作出判断并吸收风险。作者还借用“企业话术”说明，公开沟通中的夸张表述常是双方心照不宣的礼貌虚构，理解这套语言的人不会被欺骗，而管理者也会据此判断谁“让人放心”、可作同事而非工具。作者不同意 Zvi Mowshowitz 将这种动态视为全面支配的看法，认为在他工作过的科技公司里，工作与私人自我仍有区隔，善意也仍存在；但他也承认，只要大规模人类协作存在，迷宫式动态就难以根除，甚至 AI 智能体群体中也会出现类似行为。

**「启示」** 作者的核心结论是，大型组织中的道德迷宫无法彻底消除，但身处其中的人若能理解激励、风险转移和话术背后的实际逻辑，就会比按理想化价值观行事更有优势。

**标签**: `#organizational dynamics`, `#tech companies`, `#management`, `#incentives`, `#book review`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年加密风投额下降 40%，预测市场占 27%](https://www.theblock.co/news/deals/2026-12-31-crypto-vc-funding-fell-40-in-2026-with-fewer-but-larger-deals-458118) ⭐️ 5.0/10

据 The Block Pro 数据看板，2026 年加密行业风险投资额同比下降 40%，交易数量减少但单笔规模更大；其中预测市场占加密风投总额的 27%。

rss · The Block · 12月31日 22:32

**「背景」** 预测市场是让用户就事件结果进行交易的平台；据 The Block Pro 数据看板，这类平台在 2026 年占加密风险投资总额的 27%。

**标签**: `#crypto venture capital`, `#funding decline`, `#prediction markets`, `#private markets`, `#The Block Pro`

---

<a id="item-finance-news-2"></a>
### [2026 年代币化 RWA 规模增长 65%，以太坊份额据称大幅下滑](https://www.theblock.co/newsletters/tokenization-briefing/2026-12-31-ethereum-fell-from-80-of-rwa-volume-to-14-457979) ⭐️ 5.0/10

据 The Block 报道，2026 年剔除稳定币的代币化现实世界资产（RWA）链上价值从年初约 250 亿美元升至 11 月底的 416 亿美元，同期以太坊在 RWA 交易量中的份额据称从 80%降至 14%。

rss · The Block · 12月31日 17:00

**「背景」** 2025 年这类资产的增长主要来自代币化美国国债，而 2026 年国债规模见顶后，增长动力转向其他资产类别。

**标签**: `#tokenized RWAs`, `#Ethereum`, `#crypto markets`, `#market share`, `#tokenized Treasuries`

---

<a id="item-finance-news-3"></a>
### [Bittensor 基金会称开发者未应用安全修复，229,000 枚 TAO 被盗](https://www.theblock.co/news/ecosystems/2026-12-31-bittensor-developers-failed-to-apply-security-fix-before-229000-tao-theft-foundation-says-458084) ⭐️ 5.0/10

Bittensor 基金会表示，攻击者利用钱包迁移漏洞盗走 229,000 枚 TAO，而开发者此前未应用已发布的安全修复。

rss · The Block · 12月31日 14:37

**「背景」** 据 Opentensor 基金会披露，攻击者利用第三方后量子迁移库 RISC Zero 的漏洞，在钱包迁移过程中伪造所有权验证，控制了 6 个 Bittensor 账户。该漏洞的修复补丁已于 12 月 15 日发布，但被盗前并未被应用。

**「影响」** 使用该钱包迁移流程的 TAO 持有者直接面临资产被盗风险；据 Yahoo Finance 报道，此次疑似攻击中一个钱包抛售了约 1236 万美元的代币，并导致区块生产一度停滞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thetechnews.com/story/bittensor-missed-risc-zero-security-patch-229000-tao-theft">Bittensor Missed a 15-Day-Old RISC Zero Security Patch Before ...</a></li>
<li><a href="https://shadowmap.com/threat-intel/bittensor-wallet-migration-flaw-tao-theft/">Bittensor loses about $36 million in TAO after flaw in wallet ...</a></li>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/bittensor-exploited-chain-transfers-show-072522018.html?fr=sycsrp_catchall">Was Bittensor Exploited? On-Chain Transfers Show a $12 ...</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#security breach`, `#Bittensor`, `#TAO`, `#wallet migration`

---

<a id="item-finance-news-4"></a>
### [柬埔寨拘留一名朝鲜男子，涉 12 亿美元比特币转账相关诈骗与洗钱指控](https://www.theblock.co/news/regulation/2026-12-31-cambodia-detains-north-korean-man-bitcoin-458079) ⭐️ 5.0/10

据报道，柬埔寨拘留了一名朝鲜男子，他被指控参与一个针对美国和加拿大公民的有组织网络诈骗计划，该计划与 12 亿美元的比特币转账有关。相关指控细节尚未公布，报道也未说明这笔金额是涉案总额还是转账规模。

rss · The Block · 12月31日 09:13

**「背景」** 据《金边邮报》报道，这名 25 岁的朝鲜籍男子已被金边法院裁定审前羁押，涉嫌参与多起网络诈骗活动；报道称其作案对象包括美国和加拿大公民。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/world/rest-of-world/cambodia-arrests-north-korean-man-in-1-2-billion-crypto-money-laundering-case/articleshow/137197287.cms">Cambodia Cryptocurrency Money Laundering ... - The Times of India</a></li>
<li><a href="https://phnompenhpost.com/national/cambodia-charges-north-korean-over-online-fraud-1-2-billion-in-crypto-transactions/">Cambodia charges North Korean over online fraud , $ 1 . 2 billion in...</a></li>

</ul>
</details>

**标签**: `#crypto crime`, `#money laundering`, `#online fraud`, `#Cambodia`, `#North Korea`

---

<a id="item-finance-news-5"></a>
### [三分之一老年人无法上网，费用成主要障碍](https://www.marketwatch.com/story/internet-access-is-an-essential-tool-for-life-but-the-cost-is-keeping-older-people-offline-and-putting-them-at-risk-a2c3bf86?mod=mw_rss_topstories) ⭐️ 5.0/10

据 MarketWatch 报道，约三分之一的老年人没有互联网接入，费用是最大障碍；与此同时，社保、银行和医疗等更多服务正转向线上办理。

rss · MarketWatch · 12月31日 18:01

**「背景」** 美国退休人员协会（AARP）旗下的老年人技术服务机构 OATS 自 2020 年起发布《Aging Connected》报告，基于美国社区调查追踪 65 岁及以上人群的高速网络接入差距；其 2025 年报告称接入情况已有改善，但仍有大量老年人缺乏可负担的宽带。

**「影响」** 无法负担上网费用的老年人可能被挡在社保、银行和医疗等已转向线上的基本服务之外，办理日常事务时处于不利地位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://oats.org/wp-content/uploads/2025/09/OATS-Aging-Connected-2025-Report-FINAL_Digital.pdf">Aging Connected 2025 - oats.org</a></li>
<li><a href="https://www.benton.org/blog/19-million-older-adults-lack-broadband">19 Million Older Adults Lack Broadband - benton.org</a></li>
<li><a href="https://www.aarp.org/advocacy/states-address-internet-costs/">Internet&#x27;s Cost Burdens Many Older Adults - AARP</a></li>

</ul>
</details>

**标签**: `#digital divide`, `#older adults`, `#internet affordability`, `#access to services`, `#consumer finance`

---

<a id="item-finance-news-6"></a>
### [CoinDesk 报道称债市抛售波及比特币，特朗普批准铜关税](https://www.coindesk.com/markets/2026/12/31/nye-day-massacre-bond-market-melts-down-hitting-bitcoin-as-trump-approves-copper-tariffs-mulls-iran-strikes) ⭐️ 4.0/10

据 CoinDesk 一篇仅含标题的报道，债券市场出现抛售并波及比特币，同时特朗普批准了铜关税、并考虑对伊朗采取打击行动；该报道未提供具体数据或细节，相关说法尚未得到独立核实。

rss · CoinDesk · 12月31日 16:02

**「背景」** 据该报道，市场抛售的触发因素是特朗普考虑再次对伊朗动武，油价因此上涨近 7%。当天恰逢年末，债券市场提前至下午 2 点收盘，美股周五因元旦休市，交易本就清淡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/markets/2026/12/31/nye-day-massacre-bond-market-melts-down-hitting-bitcoin-as-trump-approves-copper-tariffs-mulls-iran-strikes">&#x27;NYE day massacre&#x27;: Bond market melts down, hitting bitcoin , as...</a></li>
<li><a href="https://www.zerohedge.com/markets/futures-slide-oil-and-copper-soar-trump-rings-out-2026-iran-strike-threat-metal-tariffs">Futures Slide, Oil And Copper Soar As Trump Rings Out 2026 With...</a></li>

</ul>
</details>

**标签**: `#bond market`, `#bitcoin`, `#copper tariffs`, `#geopolitics`, `#market volatility`

---

<a id="item-finance-news-7"></a>
### [波兰三次否决致 MiCA 牌照停滞，拉脱维亚吸引波兰加密企业](https://cointelegraph.com/news/latvia-crypto-license-hub-poland-mica-deadlock?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

据 Cointelegraph 报道，波兰总统三次否决相关立法，导致波兰无法发放 MiCA（欧盟加密资产市场监管框架）牌照，波兰加密企业因此转向包括拉脱维亚在内的其他欧盟国家申请牌照。报道同时指出，在欧盟其他国家获得牌照的企业仍可继续服务波兰客户。

rss · Cointelegraph · 12月31日 12:30

**「背景」** MiCA 是欧盟统一的加密资产监管规则，成员国各自负责发放牌照；波兰因总统三次否决相关立法而无法发牌，但企业在其他欧盟国家取得牌照后仍可服务波兰客户。据 Crypto Briefing 报道，拉脱维亚在 2026 年已发出 15 张 MiCA 牌照，欧盟方面则设定了两个月的期限。

**「影响」** 由于波兰无法发放 MiCA 牌照，波兰加密企业只能到其他欧盟成员国（如拉脱维亚）申请牌照，否则须停止运营；而在其他欧盟国家获得牌照的公司仍可继续服务波兰客户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/latvia-courts-polish-crypto-firms-mica/">Latvia courts Polish crypto firms while Poland’s MiCA law ...</a></li>
<li><a href="https://www.coindesk.com/policy/2026/07/01/why-poland-is-the-only-eu-country-where-crypto-firms-can-t-get-a-mica-license">Why Poland is the only EU country where crypto firms can&#x27;t ...</a></li>

</ul>
</details>

**标签**: `#crypto regulation`, `#MiCA`, `#Poland`, `#Latvia`, `#EU licensing`

---

<a id="item-finance-news-8"></a>
### [布卢门撒尔批评 Polymarket 为内幕交易“避风港”](https://www.theblock.co/news/regulation/2026-12-31-sen-blumenthal-presses-polymarket-ceo-over-suspicious-bets-ahead-of-us-strikes-on-cuba-458102) ⭐️ 4.0/10

美国康涅狄格州民主党参议员理查德·布卢门撒尔批评预测市场平台 Polymarket 是内幕交易的“臭名昭著的避风港”。这一批评出现在外界关注美国对古巴实施打击前出现可疑押注的背景下。

rss · The Block · 12月31日 17:41

**「背景」** Polymarket 是一个基于加密货币的预测市场平台，用户可对体育、经济指标、政治立法乃至军事冲突等未来结果下注。据媒体报道，布卢门撒尔在致 Polymarket 的信中援引“令人警觉的可疑投注报告”，指出若干新注册账户在美国对古巴发动军事打击前数日甚至数分钟就下了注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Polymarket">Polymarket - Wikipedia</a></li>
<li><a href="https://www.theguardian.com/world/live/2026/dec/30/cuba-strikes-us-donald-trump-marco-rubio-latest-news-updates">Cuba ’s foreign minister criticizes Trump’s ‘Shield of... | The Guardian</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#insider trading`, `#regulation`, `#Polymarket`, `#US politics`

---