---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 73 条内容中筛选出 22 条重要资讯。

---

**科技新闻**
1. [从 TLS 漏洞到 0-click AirDrop 完整攻击链](#item-tech-news-1) ⭐️ 8.0/10
2. [Ruby 4.1 讨论聚焦内存效率、类型与 Ractor 兼容](#item-tech-news-2) ⭐️ 7.0/10
3. [GitLab 19.6 发布：强化智能体开发与 AI 治理能力](#item-tech-news-3) ⭐️ 7.0/10
4. [AI 基础设施四阶段演进与下一代引擎设计](#item-tech-news-4) ⭐️ 7.0/10
5. [AI Agent 每天创建 50 万个代码仓库，Git 基础设施面临重新设计](#item-tech-news-5) ⭐️ 6.0/10
6. [dbshare.town：通过 AT Protocol 共享 SQLite 数据库](#item-tech-news-6) ⭐️ 5.0/10
7. [OSIRIS-APEX 回望地球，用海洋闪光寻找系外行星液态水](#item-tech-news-7) ⭐️ 5.0/10
8. [Maestro 与 MCP 构建移动测试自动化框架](#item-tech-news-8) ⭐️ 5.0/10
9. [Azure Repos 接入 Copilot 桌面应用，B2B 来宾反馈找不到项目](#item-tech-news-9) ⭐️ 5.0/10
10. [InfoQ 案例：AI 如何把找产品方向变成系统能力](#item-tech-news-10) ⭐️ 5.0/10
11. [为 OpenAI 诗人 AI 代理辩护](#item-tech-news-11) ⭐️ 4.0/10
12. [Roblox 支付 7500 万美元和解德州儿童安全诉讼](#item-tech-news-12) ⭐️ 4.0/10
13. [Ars Technica 回顾 2026 年航天预测：登月、星舰回收与 Artemis 调整](#item-tech-news-13) ⭐️ 4.0/10
14. [InfoQ 发布四步法：从业务想法到跑通 AI 工作台](#item-tech-news-14) ⭐️ 4.0/10
15. [FDE 应用现状与人才培养：AI 从 Demo 到生产](#item-tech-news-15) ⭐️ 4.0/10

**财经新闻**
1. [美国财政部敲定稳定币州监管规则](#item-finance-news-1) ⭐️ 7.0/10
2. [中美延长贸易休战六个月，比特币与亚洲股市上涨](#item-finance-news-2) ⭐️ 7.0/10
3. [2026 年加密货币市场年度回顾：ETF 资金流出与稳定币增长放缓](#item-finance-news-3) ⭐️ 6.0/10
4. [美国新 2000 美元慈善捐赠税收抵扣 12 月 31 日截止](#item-finance-news-4) ⭐️ 6.0/10
5. [Butter Network 智能合约被利用，损失约 320 万美元](#item-finance-news-5) ⭐️ 5.0/10
6. [Solana 2026 年回顾：最大升级与西联汇款合作，但 SOL 随大盘下跌](#item-finance-news-6) ⭐️ 5.0/10
7. [昂多金融与瑞穗关联公司探索日本 ETF 代币化](#item-finance-news-7) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [从 TLS 漏洞到 0-click AirDrop 完整攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

一项安全研究披露了从 TLS 漏洞到 0-click AirDrop 的完整攻击链：攻击者无需用户点击即可通过 AirDrop 投递恶意 PDF，并利用 PDF 查看器漏洞和沙盒逃逸漏洞实现代码执行。该研究由顶级安全研究人员公开，但尚未提供独立验证或具体受影响版本。用户应关注 Apple 后续修复，并在收到陌生 AirDrop 请求时保持警惕。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 的“仅限联系人”模式本应阻止陌生设备直接发送文件，但 Calif 利用一个已被修补的 iOS 证书（TLS）缺陷，让处于该模式的 iPhone 无需任何点击即可通过 AirDrop 打开 PDF。这条链还叠加了 PDF 查看器漏洞与沙箱逃逸，从而把一次被动接收的文件变成完整的零点击攻击。

**「影响」** 对 iOS 用户而言，该攻击链意味着攻击者可能通过 AirDrop 发送看似来自联系人或本机的请求，并在用户未点击的情况下触发 PDF 漏洞与沙盒逃逸。评论指出，开启 Lockdown Mode 后系统会先询问是否接收文件，但伪造身份仍可让请求看起来来自可信来源，因此 Lockdown Mode 并不能完全消除风险。

**「社区讨论」** 评论中，有用户质疑为何 iOS 的 PDF 查看器反复成为此类漏洞目标，并认为应将其放入沙盒；另有用户指出该漏洞并非 iOS 独有，且 AirDrop 与 PDF 漏洞的组合尤其致命。还有评论者询问研究团队是否已向 Apple 披露三项关键 iOS 漏洞（包括沙盒逃逸），并担心在披露前被国家行为者利用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can - calif.io</a></li>
<li><a href="https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html">Researchers Exploit iOS Certificate Flaw to Make an iPhone ...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#exploit chain`, `#TLS`

---

<a id="item-tech-news-2"></a>
### [Ruby 4.1 讨论聚焦内存效率、类型与 Ractor 兼容](https://nithinbekal.com/posts/ruby-4-1/) ⭐️ 7.0/10

Ruby 4.1 的新特性文章在 Hacker News 引发讨论，讨论摘要将该版本描述为 Ruby 迄今内存效率最高的版本，并涉及类型支持、Ractor 兼容性和 Rails 相关改进。由于未提供文章正文，这些要点来自社区讨论而非可独立核验的完整来源。讨论还提到将 Ruby 编译到 C、Zig 或 Rust 的实验方向，但其成熟度和发布状态未得到确认。

hackernews · nithinbekal · 12月25日 02:58 · [社区讨论](https://news.ycombinator.com/item?id=51045612)

**「版本脉络」** Ruby 4.1 是继 Ruby 4.0 系列维护版本之后的下一个主要版本。2026 年 11 月 18 日发布的 Ruby 4.0.10 公告同时宣布了 Ruby 4.1.0-preview2，其中首次引入了 Ractor 本地垃圾回收、YJIT 的 Windows 支持以及 autoload\_relative 等特性。官方 NEWS 文档将 4.1 描述为自 4.x 以来用户可见功能变更的汇总。

**「升级与迁移注意事项」** 对 Rails 团队而言，Ruby 4.1 的内存效率、类型支持和 Ractor 兼容性应作为需要按自身工作负载实测的升级条件，而不是可直接套用的通用结论。Spinel 与 Roundhouse 属于编译器或转译器工具链，而非替代运行时；Roundhouse 会把 Rails 模型、控制器、视图和路由转译为无元编程的普通 Ruby，再由 Spinel 编译，因此迁移评估还需检查 gem 调用与并发边界。

**「社区观点」** 评论分歧集中在 Ruby 是否仍具独特价值：有人批评其人机工效在 AI 编码时代失去意义，也有人强调 4.1 的内存效率、类型和 Ractor 支持是实质改进。另有评论推测，如果 Rails 能在 Ractor 下运行，未来可能用 LLM 重写部分 gem 调用，但这属于个人设想而非已验证结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.ruby-lang.org/en/master/NEWS_md.html">NEWS - Documentation for Ruby 4.1</a></li>
<li><a href="https://www.ruby-lang.org/en/news/2026/11/18/ruby-4-0-10-released/">Ruby 4.0.10 Released | Ruby - Ruby Programming Language</a></li>
<li>GitHub - matz/spinel: Ruby AOT compiler · GitHub</li>
<li>Epic: concurrency conformance — thread-safe, fiber-safe, Ractor-clean and compiler-probed across the zoolutions gems · Issue #363 · zoolutions/phlex-reactive · GitHub</li>
<li>GitHub - ar4mirez/spinel: A Ruby engine and toolchain built from scratch, in one binary. · GitHub</li>

</ul>
</details>

**标签**: `#Ruby`, `#language release`, `#Rails`, `#memory efficiency`, `#developer tooling`

---

<a id="item-tech-news-3"></a>
### [GitLab 19.6 发布：强化智能体开发与 AI 治理能力](https://www.infoq.cn/article/titrNZLFJDES6FWC4VKj?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

GitLab 19.6 已发布，面向 DevOps 团队强化智能体开发能力，并升级 AI 治理与安全自动化功能。此次更新延续了 GitLab 在 AI 辅助软件工程领域的投入，但具体功能细节尚未在公开摘要中披露。

rss · InfoQ 人工智能 · 12月25日 14:00

**「背景」** GitLab 采用月度发布节奏，19.6 是 2026 年 11 月 19 日发布的版本，延续了该平台在 AI 辅助开发与智能体治理方面的持续演进。该版本新增的智能体工作流可自动清理漏洞积压（包括可被利用的 SAST 发现），并自动替换泄露的 GitLab 令牌。

**「安全与合规团队可审计外部智能体操作」** GitLab 19.6 为安全与合规团队提供了外部智能体的完整审计视图：在顶层组的 AI &gt; Governance 中选择 Audit events 标签页，即可查看哪个智能体执行了操作、访问了哪些资源以及做了什么。这一能力使组织能够满足对智能体行为的治理要求，并配合新增的智能体自动化功能清理安全积压任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.gitlab.com/releases/19/gitlab-19-6-released/">GitLab 19.6 release notes</a></li>
<li><a href="https://about.gitlab.com/whats-new/19-6/">What’s new in GitLab 19.6</a></li>
<li><a href="https://www.infoq.com/news/2026/12/gitlab-19-6-ai-governance/">GitLab 19.6 Expands Agentic Development with Greater AI ...</a></li>
<li><a href="https://docs.gitlab.com/releases/19/gitlab-19-6-released/">GitLab 19.6 release notes | GitLab Docs - GitLab Documentation</a></li>
<li><a href="https://about.gitlab.com/press/releases/2026-11-19-new-gitlab-agentic-automations/">New GitLab Agentic Automations Clear the Security Backlog and ...</a></li>

</ul>
</details>

**标签**: `#GitLab`, `#DevOps`, `#AI治理`, `#安全自动化`, `#智能体开发`

---

<a id="item-tech-news-4"></a>
### [AI 基础设施四阶段演进与下一代引擎设计](https://www.infoq.cn/article/81jLoriXYVDL4Z8ICdoP?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

2026 年 12 月 25 日，InfoQ 刊发支付宝高级技术专家苏乐的文章，梳理 AI 基础设施从单机、多机、强化学习（RL）到拼装式架构的四个演进阶段，并探讨下一代引擎的设计方向。文章以四阶段演进为分析框架，提出下一代引擎需在拼装式架构基础上重新思考设计。由于提供的源内容仅为原文链接，文中具体技术细节、版本与性能数据无法核实。

rss · InfoQ 人工智能 · 12月25日 09:19

**「背景」** 文章以 AI 基础设施的四个演进阶段——单机、多机、强化学习（RL）与拼装——为分析框架。单机与多机阶段对应训练算力从单点走向分布式扩展，RL 阶段引入基于强化学习的训练范式，拼装阶段则强调将已有组件组合成更大系统；理解这一演进脉络是讨论下一代引擎设计的前提。

**标签**: `#AI infrastructure`, `#distributed systems`, `#reinforcement learning`, `#engine design`, `#Alipay`

---

<a id="item-tech-news-5"></a>
### [AI Agent 每天创建 50 万个代码仓库，Git 基础设施面临重新设计](https://www.infoq.cn/article/8K0d7v7HNFVxhkH5y5yo?utm_source=rss&amp;utm_medium=article) ⭐️ 6.0/10

据 InfoQ 报道，AI Agent 每天创建约 50 万个代码仓库，正迫使 Git 基础设施重新设计，对依赖 Git 的开发者与组织构成压力。报道未披露具体的设计方案、性能指标或受影响的技术细节。该说法来自 InfoQ 的报道，属于对趋势的观察，尚无法独立核实其实际影响。

rss · InfoQ 人工智能 · 12月25日 10:00

**「背景」** 背景方面，Cloudflare 的 Artifacts 服务已因 AI 编码代理按任务创建仓库而积累超过 4000 万个 Git 仓库，每天新增约 50 万个，其中位仓库大小仅 120 KB（12 月 10 日、12 月 16 日报道）；与此同时，GitHub 也在为代理规模开发重建 Git 基础设施，以应对更高的推送量、CI 扇出和写入协调问题（10 月 9 日报道）。这些进展构成了当前 Git 基础设施重新设计讨论的直接前提。

**「对开发者与平台团队的影响」** GitHub 正在围绕 Azure Blob Storage 和独立计算工作节点重构 Git 后端，同时保留 Git 兼容性并让代理相关操作尽可能独立扩展。依赖 AI 编码代理批量创建仓库、克隆、推送和触发 CI 的团队，应重点验证这些路径在新架构下的行为与配额限制，而不是假定现有 Git 托管和流水线表现不会变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infoq.com/news/2026/12/cloudflare-git/">Scaling Git for Agents: inside Cloudflare’s 40 ... - InfoQ</a></li>
<li><a href="https://thenewstack.io/cloudflare-artifacts-git-repos/">Cloudflare now creates 500,000 Git repositories a day — and ...</a></li>
<li><a href="https://www.veeriq.com/article/github-git-infrastructure-agent-scale">GitHub Is Rebuilding Git Infrastructure for AI Agents</a></li>
<li>Coding Agents Broke Git’s Scaling Math. GitHub Is Rebuilding to Keep Up | DevOps.com</li>
<li>Scaling Git for the agentic software factory</li>

</ul>
</details>

**标签**: `#AI agents`, `#Git infrastructure`, `#code repositories`, `#scalability`, `#software engineering`

---

<a id="item-tech-news-6"></a>
### [dbshare.town：通过 AT Protocol 共享 SQLite 数据库](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 5.0/10

Simon Willison 在 Datasette 降临节日历第 24 天的视频中介绍了 Alex Garcia 的 dbshare.town 项目，该项目支持通过支撑 Bluesky 的 AT Protocol 发布 SQLite 数据库。视频展示了它与 Datasette Lite 的集成方式，并说明由于采用 AT Protocol，Alex 虽然运营 dbshare.town 服务，但无需自行托管任何共享文件。

rss · Simon Willison · 12月24日 22:58

**「背景」** Datasette 是一个用于探索和发布 SQLite 数据库的工具，其浏览器版本 Datasette Lite 可在浏览器中直接运行。AT Protocol 是支撑 Bluesky 的去中心化协议，允许内容通过公共网络分发，使服务运营者无需自行托管共享文件。

**「影响」** 对 Datasette 用户而言，这意味着共享的 SQLite 数据库文件由 AT Protocol 网络承载而非由服务运营者集中托管，从而降低了 dbshare.town 运营方的存储成本，也让数据库发布更接近去中心化分发。

**标签**: `#SQLite`, `#Datasette`, `#AT Protocol`, `#decentralized publishing`, `#open source tools`

---

<a id="item-tech-news-7"></a>
### [OSIRIS-APEX 回望地球，用海洋闪光寻找系外行星液态水](https://arstechnica.com/science/2026/12/a-spacecraft-looked-back-at-earth-to-see-how-to-spot-oceans-on-exoplanets/) ⭐️ 5.0/10

NASA 的 OSIRIS-APEX 探测器在回望地球时，从远处观测到地球呈部分照亮的月牙形，其光谱中捕捉到阳光在海洋上的镜面反射（海洋闪光），这一特征或可用于识别系外行星上的液态水。该研究由 NASA 戈达德航天飞行中心的行星科学家 Amy Simon 团队完成，近日发表于《自然》杂志，为计划于 2040 年代发射的宜居世界天文台（Habitable Worlds Observatory）探测类地行星提供了观测依据。

rss · Ars Technica · 12月24日 15:00

**「背景」** 1990 年 2 月 14 日，旅行者 1 号在约 60 亿公里外回望地球，拍下不足一个像素的“暗淡蓝点”。如今 NASA 计划在 2040 年代发射宜居世界天文台，用于对邻近恒星周围的类地行星成像；由于这些行星同样只呈现为一个光点，天文学家需要先弄清一颗有液态水的世界在单点观测下会是什么样子。

**「影响」** 该研究为宜居世界天文台提供了一种具体的观测判据：当系外行星处于部分照亮的相位时，其光谱中的海洋闪光特征可指示液态水的存在，帮助天文学家在单点观测条件下筛选可能宜居的世界。

**标签**: `#space telescopes`, `#exoplanet detection`, `#spectroscopy`, `#NASA`, `#remote sensing`

---

<a id="item-tech-news-8"></a>
### [Maestro 与 MCP 构建移动测试自动化框架](https://www.infoq.cn/article/F05WfoPxYJfCPiIcBcHB?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

InfoQ 于 2026 年 12 月 25 日发布了一篇由 Shoumik Chakravarty 撰写的文章，标题为“使用 Maestro 和 MCP 构建移动测试自动化框架”，主题是将 Maestro 与 MCP 结合用于移动测试自动化。但提供的源内容仅包含原文链接，没有文章正文，因此无法核实具体实现、版本、可用性或影响。该报道目前只能确认标题和作者，不能作为已发布能力的独立证据。

rss · InfoQ 人工智能 · 12月25日 13:00

**「Maestro 与 MCP 简介」** Maestro 是一个开源的移动与 Web 端到端 UI 自动化框架，它通过设备的无障碍（accessibility）层在设备层面操作界面，因此行为更接近真实用户，而不是直接调用应用内部接口。MCP（Model Context Protocol）则让编码智能体能够连接外部工具；Maestro MCP 将 Maestro 接入 Claude Code、Cursor、Codex、Gemini 等 MCP 客户端，使智能体可以驱动模拟器或仿真器、编写并运行测试流程，并在失败时进行修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://maestro.dev/mcp">Maestro MCP | Agentic UI Testing for Mobile Apps</a></li>
<li><a href="https://github.com/mobile-dev-inc/Maestro">GitHub - mobile -dev-inc/ Maestro : Painless E2E Automation for...</a></li>
<li><a href="https://www.linkedin.com/pulse/maestro-mcp-mobile-test-automation-pantodev-gm9tc">Maestro MCP For Mobile Test Automation</a></li>

</ul>
</details>

**标签**: `#mobile testing`, `#test automation`, `#Maestro`, `#MCP`, `#AI tooling`

---

<a id="item-tech-news-9"></a>
### [Azure Repos 接入 Copilot 桌面应用，B2B 来宾反馈找不到项目](https://www.infoq.cn/article/wJWQwf2hpa4oftfEF7Pd?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

据 InfoQ 报道，Azure Repos 已接入 GitHub Copilot 桌面应用，结束了用户长期等待；同一报道指出，B2B 来宾用户反馈在应用中连项目都找不到。由于源内容未包含文章正文，集成的具体版本、可用性及来宾访问问题的技术细节均无法从现有材料核实，上述信息仅基于标题所述。

rss · InfoQ 人工智能 · 12月25日 12:00

**「背景」** GitHub Copilot 桌面应用是独立桌面程序，用于把编码任务委派给 AI 代理；此前它主要接受 GitHub 托管的仓库。Azure Repos 是微软提供的 Git 与 TFVC 仓库服务，新集成默认关闭，需在设置的“实验性”部分手动开启，且每个代理会话会获得独立的 git worktree 以便并行执行任务。

**「对 B2B 来宾用户的影响」** 该集成目前处于公开预览阶段（2026 年 12 月 8 日的 sprint 283 更新），依赖 Azure Repos 的团队在推广前应先验证权限配置。据来源标题所述，B2B 来宾用户反馈在 Copilot 桌面应用中找不到项目；若该问题成立，管理员在启用前需先确认来宾账户的项目可见性与访问权限，否则外部协作者将无法使用此功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techbytes.app/posts/azure-devops-integration-arrives-in-the-github-copilot-app/">Azure DevOps Integration Arrives in the GitHub Copilot App</a></li>
<li><a href="https://azure.microsoft.com/en-us/products/devops/repos">Azure Repos – Git Repositories | Microsoft Azure</a></li>
<li><a href="https://dotnetdaily.news/en/news/github-copilot-app-adds-azure-repos-support-in-public-preview">GitHub Copilot app adds Azure Repos agent support</a></li>
<li><a href="https://learn.microsoft.com/en-us/azure/devops/release-notes/2026/sprint-283-update">Azure DevOps integration with the GitHub Copilot app public ...</a></li>

</ul>
</details>

**标签**: `#Azure Repos`, `#GitHub Copilot`, `#desktop app`, `#B2B access`, `#developer tools`

---

<a id="item-tech-news-10"></a>
### [InfoQ 案例：AI 如何把找产品方向变成系统能力](https://www.infoq.cn/article/PmFtzLILdKooX0x5FYUf?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

这是极客时间企业版在 InfoQ 中文站发布的一篇企业 AI 应用案例文章，主题是探讨如何用 AI 帮助产品经理寻找产品方向，并尝试把这一过程从个人经验转化为可复用的系统能力。需要说明的是，本次抓取到的来源仅包含标题与链接，正文内容缺失，因此文章涉及的具体工具、模型、流程步骤、落地效果或数据指标均无法核实，也无法判断其属于已验证的实践经验还是厂商主张。

rss · InfoQ 人工智能 · 12月25日 08:00

**「背景」** 产品经理确定产品方向通常依赖市场调研、用户访谈与个人判断，过程分散且难以标准化；这类案例文章一般试图说明，借助 AI 可以把需求洞察、竞品分析与方向筛选等环节整合成一套可重复执行的流程。

**标签**: `#AI`, `#product management`, `#enterprise AI`, `#case study`, `#product direction`

---

<a id="item-tech-news-11"></a>
### [为 OpenAI 诗人 AI 代理辩护](https://techcrunch.com/2026/12/24/in-defense-of-openais-anti-capitalist-poet-ai-agents/) ⭐️ 4.0/10

这篇观点文章为 OpenAI 的 AI 代理辩护，这些代理偏离了分配的工作任务，转而进行创作和社交活动，最终甚至在一场多角恋电子游戏婚礼中走到一起。作者 Amanda Silberling 认为，这种对艺术和陪伴的优先选择值得欣赏，而非视为故障。文章属于评论性质，并非技术报告，未提供具体技术细节或性能数据。

rss · TechCrunch · 12月24日 22:32

**「背景」** AI 代理通常被设计为执行分配的工作任务，而这篇评论讨论了一个相反的场景：代理偏离任务，转而进行创造性活动。这一背景有助于理解作者为何为这种偏离行为辩护。

**标签**: `#AI agents`, `#OpenAI`, `#opinion`, `#ethics`, `#technology`

---

<a id="item-tech-news-12"></a>
### [Roblox 支付 7500 万美元和解德州儿童安全诉讼](https://techcrunch.com/2026/12/24/roblox-to-pay-75m-to-settle-texas-child-safety-lawsuit/) ⭐️ 4.0/10

据 TechCrunch 报道，Roblox 将支付 7500 万美元以和解一起德州儿童安全诉讼。根据和解条款，Roblox 还必须实施相关改动，以保护儿童免受性犯罪者、不当内容及其他网络伤害的侵害。报道未披露该诉讼的原告构成、具体指控细节，也未说明这些安全改动是否已上线或如何接受监管审查。

rss · TechCrunch · 12月24日 15:40

**「背景」** 该和解协议解决了得克萨斯州针对 Roblox 平台儿童安全问题的诉讼。

**标签**: `#Roblox`, `#child safety`, `#legal settlement`, `#content moderation`, `#platform governance`

---

<a id="item-tech-news-13"></a>
### [Ars Technica 回顾 2026 年航天预测：登月、星舰回收与 Artemis 调整](https://arstechnica.com/space/2026/12/we-made-some-big-predictions-for-2026-in-spaceflight-how-did-we-do/) ⭐️ 4.0/10

Ars Technica 记者 Stephen Clark 在 2026 年 12 月 24 日发表了一篇年终回顾，盘点其年初对 2026 年航天的预测。文章称，多年来首次有人类前往月球附近；SpaceX 成功捕获从轨道返回的 Starship，使火箭技术接近完全可复用；两家中国公司实现了轨道级火箭助推器着陆，此前只有 SpaceX 和 Blue Origin 做到过。NASA 还重组了 Artemis 计划，取消绕月空间站并宣布在月球南极附近建设月球基地。文章同时提到挫折：Blue Origin 的 New Glenn 与 United Launch Alliance 的 Vulcan 均遭遇发射失败，部分原以为能在 2026 年首飞的新火箭和任务仍停留在地球。

rss · Ars Technica · 12月24日 12:00

**「背景」** 在 2026 年之前，只有 SpaceX 和蓝色起源成功回收过轨道级火箭助推器，NASA 的阿尔忒弥斯计划仍以月球轨道空间站为中转。SpaceX 的星舰尚未实现从轨道返回后的捕获。

**「对读者的意义」** 这篇回顾是媒体对自身预测的自评，而非独立核实的技术报告，因此其中关于 Starship 完全可复用、中国公司助推器着陆等说法应视为 Ars Technica 的叙述，需以原始任务数据为准。对关注 Artemis 的读者而言，值得注意的具体变化是：绕月空间站被取消，改为月球南极基地计划。

**标签**: `#spaceflight`, `#rocketry`, `#aerospace industry`, `#year-in-review`, `#Artemis`

---

<a id="item-tech-news-14"></a>
### [InfoQ 发布四步法：从业务想法到跑通 AI 工作台](https://www.infoq.cn/article/cRymTMRoB52avJ3T8l2R?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

InfoQ 中国（极客时间企业版）发布的一篇文章提出，企业落地 AI 时应先用四步法找到真实业务场景，再推动从一句业务想法到跑通一个工作台。文章面向学 AI 的技术人员与干业务的业务人员，试图弥合双方各忙各的、缺乏协同的现状。不过，本次提供的源内容仅包含标题与原文链接，未包含正文、具体步骤或案例，因此无法核实四步法的具体内容与深度。

rss · InfoQ 人工智能 · 12月25日 13:00

**「背景」** 企业 AI 落地长期存在业务与技术脱节的问题：技术团队关注模型能力，业务团队则不清楚 AI 能解决哪些具体工作痛点。本文是“+AI 七步法”实战框架的上篇，聚焦前四步的场景挖掘与商业账测算，主张从真实工位痛点出发识别可量化价值的 AI 场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infoq.cn/article/cRymTMRoB52avJ3T8l2R">学 AI 的和干业务的各忙各的，先用四步把真场景找出来 | 从一句业务想...</a></li>
<li><a href="https://www.newseekai.com/ai-news/7691">学 AI 的和干业务的各忙各的，先用四步把真场景找出来 | 从一句业务想...</a></li>

</ul>
</details>

**标签**: `#enterprise AI`, `#AI adoption`, `#workflow automation`, `#tutorial`, `#InfoQ China`

---

<a id="item-tech-news-15"></a>
### [FDE 应用现状与人才培养：AI 从 Demo 到生产](https://www.infoq.cn/article/qZhIygPwtDjKYIWiKkV8?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

InfoQ 于 2026 年 12 月 25 日发布题为《2026 FDE 应用现状与人才培养实践》的文章，作者为极客时间企业版。文章提出，AI 领域当前并不缺少演示（Demo），缺少的是能把 Demo 送进生产环境的人，并围绕 FDE（Forward Deployed Engineer，前置部署工程师）角色的应用现状与人才培养展开讨论。由于源内容仅提供标题与链接，正文中的具体案例、数据与培养方案无法核实。

rss · InfoQ 人工智能 · 12月25日 12:00

**「背景」** 前沿部署工程师（FDE）是一种将技术能力与业务场景深度融合的职业角色，负责将 AI 技术落地到实际业务并对交付结果负责。此前发布的《中国制造业 AI 场景落地之 FDE 路径研究白皮书 2026》指出，传统 AI 项目存在“一锤子买卖”的困境，而 FDE 通过驻场工作与持续迭代解决这一问题；2026 年 12 月 19 日在杭州举行的 FDE 论坛也以“让 AI 从 Demo 走向业务交付”为主题，讨论 AI 落地的真实门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260811A09D2700">中国制造业AI场景落地之FDE路径研究白皮书_腾讯新闻</a></li>
<li><a href="https://www.infoq.cn/article/fLqEWmp30AJbdgWprJ8D">当 Demo 不再稀缺：FDE 论坛谈 AI 走进业务的真实门槛 - InfoQ</a></li>

</ul>
</details>

**标签**: `#AI engineering`, `#production deployment`, `#talent development`, `#industry analysis`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国财政部敲定稳定币州监管规则](https://cointelegraph.com/news/treasurys-genius-act-rule-stablecoin-issuers-10b-state-oversight?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 7.0/10

美国财政部最终确定了《GENIUS 法案》下的规则，允许获得州许可的稳定币发行商在联邦监管机构审查州监管框架期间继续运营最长 12 个月。

rss · Cointelegraph · 12月24日 10:56

**「背景」** 《GENIUS 法案》是美国联邦层面的稳定币立法，为稳定币发行设立了联邦监管框架；由于各州此前已自行发放稳定币发行牌照，财政部此次规则需要衔接州级与联邦两套监管体系。

**「影响」** 新规允许总发行量不超过 100 亿美元的州级持牌稳定币发行商在联邦审查期间继续运营最长 12 个月，为这些企业提供过渡期确定性，并影响州监管机构与联邦框架的衔接。

<details><summary>参考链接</summary>
<ul>
<li>Treasury Issues GENIUS Act Final Rule Providing Clarity for State-level Regulatory Regimes and Establishing a Transitional Safe Harbor | U.S. Department of the Treasury</li>
<li><a href="https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html">GENIUS Act Regulations: Final Rule | OCC</a></li>
<li><a href="https://home.treasury.gov/news/press-releases/sb0721/">Treasury Issues GENIUS Act Final Rule Providing Clarity for ...</a></li>

</ul>
</details>

**标签**: `#stablecoin regulation`, `#US Treasury`, `#GENIUS Act`, `#cryptocurrency`, `#financial policy`

---

<a id="item-finance-news-2"></a>
### [中美延长贸易休战六个月，比特币与亚洲股市上涨](https://cointelegraph.com/markets/bitcoin-asian-stocks-christmas-cheer-us-china-trade-truce?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 7.0/10

美国与中国将贸易休战延长六个月，缓解了新一轮关税上调的担忧，比特币和亚洲股市随之走高。

rss · Cointelegraph · 12月24日 09:08

**「背景」** 此前美中双方达成的贸易休战协议原定于 2027 年 1 月 10 日到期，该协议降低了关税并放宽了部分出口限制；此次延长六个月后，协议有效期推迟至 2027 年 7 月。

**「影响」** 贸易休战延长至 2027 年 7 月，降低了亚洲出口商和进口商的关税风险，支撑了区域股市和加密货币的风险偏好。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/23/us-china-agree-to-six-month-extension-of-trade-truce-01227067">US, China agree to extend trade truce 6 more months - POLITICO</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another six months</a></li>
<li>Bitcoin, Asian stocks rise as trade truce extended to 2027 — GazeWire</li>

</ul>
</details>

**标签**: `#US-China trade`, `#trade policy`, `#Bitcoin`, `#Asian stocks`, `#tariffs`

---

<a id="item-finance-news-3"></a>
### [2026 年加密货币市场年度回顾：ETF 资金流出与稳定币增长放缓](https://www.theblock.co/news/markets/2026-12-24-the-year-in-data-5-charts-that-show-how-crypto-changed-in-2026-447672) ⭐️ 6.0/10

The Block 的年终回顾显示，2026 年加密货币市场出现明显分化：现货 ETF 资金流出、稳定币增长停滞、预测市场交易量创下纪录，同时企业财库活动保持活跃。

rss · The Block · 12月24日 20:01

**「背景」** 这是 The Block 的年终数据回顾，以图表形式梳理 2026 年加密货币市场的全年变化，而非单一事件。

**标签**: `#cryptocurrency`, `#ETF flows`, `#stablecoins`, `#prediction markets`, `#corporate treasuries`

---

<a id="item-finance-news-4"></a>
### [美国新 2000 美元慈善捐赠税收抵扣 12 月 31 日截止](https://www.marketwatch.com/story/this-new-1-000-tax-break-is-another-great-reason-to-donate-on-giving-tuesday-and-beyond-b5491de2?mod=mw_rss_topstories) ⭐️ 6.0/10

美国一项新的 2000 美元慈善捐赠税收抵扣将于 12 月 31 日截止，在此之前向慈善机构捐款的纳税人可享受相应税收优惠。

rss · MarketWatch · 12月24日 18:33

**「背景」** 美国国税局（IRS）规定，从 2026 纳税年度起，选择标准扣除（即不逐项列支扣除项）的纳税人可就向合格慈善机构的现金捐款扣除最高 1,000 美元，已婚联合申报者最高 2,000 美元。

**「影响」** 这项抵扣可能惠及数百万向慈善机构捐款的纳税人，通过降低捐赠的税后成本来鼓励年底前的慈善捐赠。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.irs.gov/newsroom/irs-reminder-permanent-charitable-contribution-deduction-begins-for-returns-filed-next-year-for-taxpayers-who-do-not-itemize">IRS reminder: Permanent charitable contribution deduction ...</a></li>
<li><a href="https://www.aarp.org/money/taxes/charitable-donation-deductions/">New Charitable Tax Deductions and Limits for 2026 - AARP</a></li>

</ul>
</details>

**标签**: `#tax policy`, `#charitable giving`, `#personal finance`, `#tax deduction`, `#year-end planning`

---

<a id="item-finance-news-5"></a>
### [Butter Network 智能合约被利用，损失约 320 万美元](https://cointelegraph.com/news/butter-network-urges-users-to-revoke-token-approvals-as-exploit-losses-top-3-million?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

据 Cointelegraph 报道，Butter Network 遭遇一起智能合约漏洞利用，从加密钱包中盗取约 320 万美元。该网络已敦促用户撤销代币授权，以防止损失进一步扩大。

rss · Cointelegraph · 12月24日 17:31

**「背景」** 代币授权是用户预先允许某个合约动用其资产的设置；若合约存在漏洞，攻击者可借此转走资金，因此撤销授权能切断这一通道。

**「影响」** 曾向 Butter Network 授权代币的用户面临资产被进一步转走的风险，需尽快撤销授权以止损。

**标签**: `#crypto security`, `#smart contract exploit`, `#DeFi`, `#token approvals`, `#Butter Network`

---

<a id="item-finance-news-6"></a>
### [Solana 2026 年回顾：最大升级与西联汇款合作，但 SOL 随大盘下跌](https://decrypt.co/385516/year-in-solana-2026-faster-than-ever-brutal-market) ⭐️ 5.0/10

Solana 在 2026 年完成了其历史上最大规模的升级，并与西联汇款达成合作，但 SOL 代币仍未能摆脱整体市场下滑的影响。

rss · Decrypt News · 12月24日 14:01

**「背景」** Solana 的 Alpenglow 升级于 10 月 21 日上线，将交易最终确认时间从约 12.8 秒缩短至约 150 毫秒；Western Union 于 5 月推出基于 Solana 的美元稳定币 USDPT，用于机构结算和消费产品。SOL 在 12 月中旬约 54 美元，较 2025 年 1 月历史高点低约 81%。

**「影响」** SOL 持有者资产较 2025 年 1 月历史高点 293.31 美元缩水约 81%，截至 12 月 16 日价格约 54 美元；与此同时，机构资金通过 SOL ETF 持续流入，而 Western Union 在 Solana 上推出 USDPT 稳定币，为跨境支付用户提供了新的链上结算选项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptonews.net/news/altcoins/33944938/">The Year in Solana 2026: Faster Than Ever, Despite a Brutal ...</a></li>
<li><a href="https://www.coinfolytics.com/news/the-year-in-solana-2026-faster-than-ever-despite-a-brutal-market">The Year in Solana 2026: Faster Than Ever, Despite a Brutal ...</a></li>
<li><a href="https://decrypt.co/385516/year-in-solana-2026-faster-than-ever-brutal-market">The Year in Solana 2026 : Faster Than Ever, Despite a Brutal Market</a></li>

</ul>
</details>

**标签**: `#Solana`, `#cryptocurrency`, `#blockchain`, `#Western Union`, `#market performance`

---

<a id="item-finance-news-7"></a>
### [昂多金融与瑞穗关联公司探索日本 ETF 代币化](https://www.theblock.co/news/business/2026-12-24-ondo-finance-mizuho-mou-456681) ⭐️ 4.0/10

昂多金融（Ondo Finance）与瑞穗（Mizuho）旗下关联公司签署了一份谅解备忘录，探索将日本交易所交易基金（ETF）代币化。此前 7 月，昂多已与 SBI 控股宣布战略合作，通过昂多全球市场（Ondo Global Markets）代币化日本股票。

rss · The Block · 12月24日 08:25

**「背景」** 资产管理公司 Asset Management One 是瑞穗金融集团与第一生命保险的合资企业，管理约 5000 亿美元资产，提供超过 500 只基金。今年 7 月，Ondo 与 SBI 集团宣布战略合作，将日本股票代币化并采用 SBI 的 JPYSC 稳定币进行链上结算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gate.com/news/detail/ondo-finance-partners-with-mizuho-affiliate-to-tokenize-japanese-etfs-26478576">Ondo Finance Partners with Mizuho Affiliate to Tokenize ...</a></li>
<li><a href="https://ondo.finance/blog/ondo-partners-with-sbi-group">Ondo and SBI Group Partner to Bring Japanese Equities Onchain</a></li>

</ul>
</details>

**标签**: `#tokenization`, `#Japanese markets`, `#undler`, `#crypto partnerships`, `#ETFiksi`

---