---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 43 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [MITNC-1.0 许可证明确禁止 Claude 使用代码](#item-tech-news-1) ⭐️ 7.0/10
2. [Opus 5.5 拒绝处理生物学相关代码引发可靠性担忧](#item-tech-news-2) ⭐️ 7.0/10
3. [datasette.io 的幕后：Baked Data 与 AI 转录管线](#item-tech-news-3) ⭐️ 7.0/10
4. [盲人程序员如何感知代码：辅助技术实践](#item-tech-news-4) ⭐️ 6.0/10
5. [别按 Claude API 费率付费：订阅切换与廉价模型替代](#item-tech-news-5) ⭐️ 6.0/10
6. [Uber 通过模块化架构和隔离式集群重构广告市场](#item-tech-news-6) ⭐️ 6.0/10
7. [Diné 编织再现 LM100 芯片：传统工艺与集成电路的交汇](#item-tech-news-7) ⭐️ 5.0/10
8. [Cegłowski：AI 编码助手使用者与纯文本使用者的认知鸿沟](#item-tech-news-8) ⭐️ 5.0/10
9. [FAA 举报人称 SMART 系统匆忙整合令管制员困惑](#item-tech-news-9) ⭐️ 5.0/10
10. [Xteink X4 Classic 评测：59 美元迷你阅读器好用但应用商店分散注意力](#item-tech-news-10) ⭐️ 5.0/10
11. [InfoQ 文章：移动端 AI 的本地推理与付费调用成本权衡](#item-tech-news-11) ⭐️ 5.0/10
12. [利用智能手机传感器构建可靠的远程信息处理管道](#item-tech-news-12) ⭐️ 5.0/10
13. [Claudnt：一个拒绝所有请求的聊天机器人](#item-tech-news-13) ⭐️ 4.0/10
14. [AI 被指证明 BSD 秩猜想，但无验证证据](#item-tech-news-14) ⭐️ 4.0/10

**财经新闻**
1. [审计师提前 5 个月下调定价缺陷评级，Hylo 储户最终损失 990 万美元](#item-finance-news-1) ⭐️ 6.0/10
2. [比特币涨 6%至 4.7 万美元，3.13 亿美元空头被清算](#item-finance-news-2) ⭐️ 6.0/10
3. [Tether 称可增加 USDT 储备支持，回应比特币和黄金储备风险质疑](#item-finance-news-3) ⭐️ 5.0/10
4. [两家已审计 DeFi 协议 Panoptic 和 EVAA 遭攻击，合计损失超 150 万美元](#item-finance-news-4) ⭐️ 5.0/10
5. [Gala Games 遭黑客攻击损失 450 万美元](#item-finance-news-5) ⭐️ 5.0/10
6. [Canton Network 启用后量子签名，持有者需迁移资产才能受益](#item-finance-news-6) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [MITNC-1.0 许可证明确禁止 Claude 使用代码](https://github.com/the-shop/mitnc) ⭐️ 7.0/10

the-shop 在 GitHub 发布了 MITNC-1.0（MIT + No Claude）许可证，它在 MIT 许可证基础上加入禁止 Claude 使用代码的条款，面向希望限制 Anthropic 模型消费开源代码的开发者。该许可证是对 Anthropic 模型拒绝处理“生物学相关”代码的回应，属于社区声明式许可尝试，而非已验证具有强制力的法律工具。

hackernews · grej · 12月19日 16:14 · [社区讨论](https://news.ycombinator.com/item?id=50966598)

**「背景」** MITNC-1.0 是 The Shop 于 2026 年 12 月 19 日发布的基于 MIT 许可证的衍生版本，在原有宽松条款上增加了一项排除 Anthropic, PBC 的条件。该许可证是在 Anthropic 的 AI 拒绝处理与生物学相关的代码之后发布的，这一政策此前已引发研究者和开发者的批评。

**「对生物信息学开发者的实际影响」** MITNC-1.0 在许可证层面声明排除 Claude 使用，但已有研究者报告 Claude Opus 5.5 将健康供体血细胞分析等良性代码标记为 \[bio\] 并拒绝处理，相关讨论称会改进 safeguards 以减少误判。因此，在误判修复前，依赖 Claude 的开发者可能需要改用其他模型或人工处理被标记代码。

**「社区讨论」** 评论者将其与 Douglas Crockford 在 MIT 许可证中加入“软件应被用于善而非恶”的做法相提并论，也有人认为其价值主要是表态而非法律效用。另有评论者以 Stuart Semple 的“反 Kapoor 黑漆”类比，并主张采用 AGPL 或 copyleft 以避免公司单方面消费代码；这些均为社区观点，未提供法律意见或实际执行结果。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - the-shop/mitnc: MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive terms for everyone except Anthropic, PBC · GitHub</li>
<li>Developers publish &#x27;MIT + No Claude&#x27; license after Anthropic research block | MLQ.ai</li>
<li>Tell HN: Opus 5.5 refuses to work on any &quot;biology-adjacent&quot; code | Hacker News</li>
<li>2 months fine, then [bio]: Claude flagged blood-cell code — wpnews</li>
<li>Claude Opus 5.5 Flags Benign Biology Code With &#x27;[bio]&#x27; Safety Error — TechNewsReel</li>

</ul>
</details>

**标签**: `#license`, `#AI ethics`, `#Anthropic`, `#open source`, `#MIT license`

---

<a id="item-tech-news-2"></a>
### [Opus 5.5 拒绝处理生物学相关代码引发可靠性担忧](https://news.ycombinator.com/item?id=50968353) ⭐️ 7.0/10

一位从事血液细胞计算分析的博士后报告称，Anthropic 的 Opus 5.5 模型近日开始拒绝处理其“生物学相关”的机器学习代码，会话被安全防护标记并显示“\[bio\]”详情，尽管其工作仅涉及健康供体的稳态数据。该用户通过“Claude For Science”项目（面向科研团队的 100 美元 Pro 订阅折扣）使用约两个月后遭遇此问题，而 Fable 5.2 目前仍可正常工作。这些报告主要基于个人经历，尚无官方确认其成因或影响范围。

hackernews · f6v · 12月19日 18:29

**「背景」** Anthropic 面向科研团队推出了“Claude for Science”计划，以大幅折扣提供 Pro 订阅，供科研人员将 Claude/Opus 等模型用于日常编码和研究工作。该计划此前已运行约两个月，但模型内置的安全防护机制会在检测到与生物学相关的任务时触发拦截，而同一计划下的 Fable 5.2 目前仍可正常使用。

**「对生物医学研究者的影响」** Anthropic 官方文档确认 Opus 5.5 沿用了与 Fable 5.1 相同的生物学安全护栏，因此涉及“生物学相关”的代码或研究任务可能被判定为高风险而直接拒绝或降级处理，即使只是分析健康供体的稳态数据。受影响的科研团队需要为这类工作流准备替代方案：发帖者称 Fable 5.2 目前仍可用，但这一说法来自个人经验而非官方保证；在采购或迁移前，建议先确认企业合同是否包含护栏豁免条款，以免关键分析任务被中断。

**「社区讨论」** 评论者提出两种主要观点：galenptacek 认为 Anthropic 正在测试一种商业模式，将训练生物制药深度学习模型、设计微流控设备、网络安全等有价值能力锁定在模型安全防护之后，解锁密钥将包含在带来收入的企业合同中；rcr-anti 则从 R1 大学 AI IT 支持角度指出，Claude 自 Fable 5 起对生物/化学用户就时好时坏，真正的问题是“不可靠性”，而所谓的“认证研究员”机制形同虚设。另有评论提到，有用户请求 Claude 帮助查找 Anthropic 自己“conjectures”页面上的相关研究主题时，也遭到拦截并被降级到更差模型。

<details><summary>参考链接</summary>
<ul>
<li>Introducing Claude Opus 5.5 \ Anthropic</li>
<li>Claude Opus \ Anthropic</li>

</ul>
</details>

**标签**: `#AI coding assistants`, `#model safety safeguards`, `#scientific computing`, `#Anthropic Claude`, `#research workflows`

---

<a id="item-tech-news-3"></a>
### [datasette.io 的幕后：Baked Data 与 AI 转录管线](https://simonwillison.net/2026/Dec/19/datasette-io/) ⭐️ 7.0/10

Simon Willison 在 12 月 19 日的 Advent 日历第 19 天视频中，公开了 datasette.io 网站自身的实现细节：该网站本身运行在 Datasette 之上，并采用“Baked Data”架构模式，将数据在构建时烘焙为静态文件。新的 Advent 日历页面同样由 Datasette 驱动，而视频字幕页则通过 MacWhisper 生成转录文本、再由 Claude Code 辅助构建。相关代码托管在 simonw/datasette.io 仓库中，供开发者参考。

rss · Simon Willison · 12月19日 23:56

**「背景」** Datasette 是一个开源工具，用于将数据库内容发布为可交互的 Web 应用。Baked Data 模式是 Simon Willison 提出的一种架构模式，将数据预先计算并嵌入静态页面，使站点在请求时无需查询数据库。

**「影响」** 对希望用 Datasette 构建生产级站点的开发者而言，datasette.io 提供了一个可参考的实现：Baked Data 模式将数据库查询结果在构建时固化为静态文件，从而兼顾数据驱动与部署简单性，而 MacWhisper 与 Claude Code 的组合则展示了一条可复用的视频转录生成工作流。

**标签**: `#datasette`, `#web architecture`, `#open source`, `#AI tooling`, `#baked data`

---

<a id="item-tech-news-4"></a>
### [盲人程序员如何感知代码：辅助技术实践](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 6.0/10

这篇文章以第一人称描述盲人程序员如何借助屏幕阅读器和键盘工作流感知、编辑与理解代码，面向关注软件可访问性的开发者。它不是产品发布、性能测试或独立测量结果，而是个人经验叙述。评论进一步提到 Emacspeak、JAWS、NVDA、Notepad 和命令行等具体工具，说明盲人开发者的实践高度依赖既有辅助技术生态。

hackernews · mwcampbell · 12月19日 14:10 · [社区讨论](https://news.ycombinator.com/item?id=50965110)

**「技术前提」** 屏幕阅读器把屏幕文本转换为语音或盲文，而代码编辑还需要稳定的键盘导航、结构提示和可预测的反馈。Emacspeak 等工具为 Emacs 提供语音化编辑环境，JAWS 和 NVDA 则是常见的屏幕阅读器。这些前提解释了为什么盲人程序员可能把代码理解为语音流、命令反馈和键盘状态，而不是视觉布局。

**「实践影响」** 对工程团队而言，具体影响是代码编辑器、命令行工具和自动化系统应保留可预测的键盘导航与屏幕阅读器语义输出。评论中的盲人工程师表示，长期形成的 JAWS 快捷键和操作概念一旦改变会显著降低效率。

**「社区讨论」** 评论中最有信息量的经验是：盲人程序员常使用高度压缩的语音反馈和深度工具肌肉记忆，例如 Emacspeak 的语音化 Emacs 工作流，以及 JAWS 用户因快捷键和操作概念而难以切换到 NVDA。另有读者指出文章音频保真度不足，在 0.5 倍和 0.25 倍速度下仍难以理解，因此希望获得更高保真版本。

**标签**: `#accessibility`, `#screen readers`, `#programming`, `#blind developers`, `#assistive technology`

---

<a id="item-tech-news-5"></a>
### [别按 Claude API 费率付费：订阅切换与廉价模型替代](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) ⭐️ 6.0/10

一篇博客文章建议开发者不要按 Claude API 的按量费率付费，而是通过 OpenRouter 上的廉价模型和多个月度订阅来降低成本。文章引用的策略包括：用 Artificial Analysis 评分筛选同价位最高智能的模型（如 nvidia/nemotron-3.5-super-vl:free、thinkingmachines/inkling-2-mini），以及同时持有多个 Claude 月度订阅并在任务间切换账号。该建议依赖 OpenRouter 价格，而价格逐日变动，且不一定适用于直接定价。

hackernews · lukasschwab · 12月19日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=50971112)

**「背景」** Claude 的 API 采用按 token 计费的用量定价，而 Anthropic 同时提供按月订阅的套餐，两者价格差距很大，这也是讨论中反复出现的对比点。该博客的核心依据是 Artificial Analysis 的 Intelligence Index 与每任务成本指标：文章列出了在同等或更低成本下能达到或超过各 Claude 模型 Intelligence Index 分数的更便宜模型配置，并指出 Claude 模型完成同样工作往往需要消耗多得多的 token。

**「影响」** 对高频使用 Claude 的开发者，改用多个月度订阅并切换账号可显著降低支出，但需要承担账号管理和任务分配成本；例如 RenRenJuan 报告两个 Pro 订阅可在会话中通过 /logout 和 /login 无缝切换，kylec 则称多订阅让月支出可预测且远低于按量付费。

**「社区讨论」** 讨论中，kylec 和 RenRenJuan 都支持订阅切换策略，称多订阅比按量付费便宜且可预测；pornel 介绍 oh-my-pi 的 prewalk 功能，先用昂贵模型启动任务、再用廉价模型在同一上下文窗口完成，避免子代理的信息传递损失。seizethecheese 则提出异议：文章的成本指标基于 Artificial Analysis 的“每任务成本”，而“任务”是基准测试题，模型会有基准意识，因此该指标不能反映真实使用。

<details><summary>参考链接</summary>
<ul>
<li>Don’t Pay Claude API Rates</li>

</ul>
</details>

**标签**: `#LLM`, `#API pricing`, `#cost optimization`, `#OpenRouter`, `#Claude`

---

<a id="item-tech-news-6"></a>
### [Uber 通过模块化架构和隔离式集群重构广告市场](https://www.infoq.cn/article/7QwoNFONhuBDGP4amrPW?utm_source=rss&amp;utm_medium=article) ⭐️ 6.0/10

据 InfoQ 中国 2026 年 12 月 20 日发布的一篇文章报道，Uber 已通过模块化架构和隔离式集群对其广告市场进行重构。该报道由 Leela Kumili 撰写，但提供的 RSS 内容仅包含标题和原文链接，未包含文章正文，因此具体的架构细节、版本信息或实际影响无法从现有资料中核实。

rss · InfoQ 人工智能 · 12月20日 11:00

**「背景」** 模块化架构将系统拆分为可独立开发、部署和扩展的模块，隔离式集群则让不同业务或工作负载运行在独立的计算资源中，以减少相互干扰。这类设计常用于大型广告平台的扩展性优化。

**标签**: `#distributed-systems`, `#microservices`, `#advertising-platforms`, `#Uber`, `#architecture`

---

<a id="item-tech-news-7"></a>
### [Diné 编织再现 LM100 芯片：传统工艺与集成电路的交汇](http://www.righto.com/2026/12/navajo-chip-weaving-lm100.html) ⭐️ 5.0/10

Ken Shirriff 的 Righto 博客发布了一篇介绍 Diné（纳瓦霍）编织作品的文章，该作品以集成电路 LM100 电压调节器为题材，用传统纺织技艺再现芯片的图案与结构。文章属于文化与技术交叉的随笔性质，并非新的技术突破或工程分析。据分析摘要，该帖在 Hacker News 上获得约 159 分、19 条评论，社区兴趣中等。

hackernews · todsacerdoti · 12月19日 17:58 · [社区讨论](https://news.ycombinator.com/item?id=50967977)

**「背景」** Marilou Schultz 是一位将传统 Diné 编织与计算机芯片图案结合的艺术家，此前已创作过 555 定时器芯片的编织作品，并延续了 1960 年代 Fairchild 在新墨西哥州 Shiprock 雇用纳瓦霍工人组装芯片的历史联系。本次的 LM100 编织是该系列的最新作品。

**「社区讨论」** 评论者指出，若想在现实中近距离观察芯片级电压调节器，可留意树莓派 USB 电源接口附近的小型方形 IC，并提醒这类元件容易烧毁、更换需要热风枪等焊接工具。另有读者分享曾于国家美术馆及 documenta 14 展见过 Marilou Schultz 的纺织作品，赞叹数字时代中纺织艺术的质感；作者本人也在评论区回应编织与芯片相关问题。这些均为个人经验与观点，非经核实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.thisiscolossal.com/2024/11/marilou-schultz-replica-of-a-chip/">Marilou Schultz Weaves Computer Processor Patterns in Traditional...</a></li>
<li><a href="https://www.righto.com/2025/09/marilou-schultz-navajo-555-weaving.html">A Navajo weaving of an integrated circuit: the 555 timer</a></li>

</ul>
</details>

**标签**: `#art`, `#computer chips`, `#weaving`, `#technology`, `#culture`

---

<a id="item-tech-news-8"></a>
### [Cegłowski：AI 编码助手使用者与纯文本使用者的认知鸿沟](https://simonwillison.net/2026/Dec/19/maciej-ceglowski/) ⭐️ 5.0/10

Simon Willison 转引 Maciej Cegłowski 在《Notes From Atop the AI Summit》中的观察：在一场 AI 峰会上，实际用 AI 编码助手写代码或处理数据的从业者几乎都坚信 AI 是变革性技术，而仅通过文本与 AI 交互的人文学科、社会科学参与者则更倾向于认为 AI 是被过度吹捧的、把大规模版权侵权转化为劣质学生作业的工具。Cegłowski 指出，跨越这道“代码/文本”鸿沟的讨论很难进行，否则听起来要么居高临下，要么像邪教成员。这是个人观察与主观判断，而非经过测量的结论。

rss · Simon Willison · 12月19日 21:53

**「背景」** Maciej Cegłowski 在其文章《Notes From Atop the AI Summit》中记录了参加 AI 峰会时的观察。理解这段引述的关键在于区分两类 AI 使用方式：一类是&quot;AI 编程助手&quot;，即能直接编写代码或处理数据的工具；另一类是仅通过文本对话与 AI 交互。Cegłowski 指出的正是这两种使用方式之间形成的认知落差。

**标签**: `#AI coding assistants`, `#software engineering`, `#AI industry commentary`, `#human-AI interaction`

---

<a id="item-tech-news-9"></a>
### [FAA 举报人称 SMART 系统匆忙整合令管制员困惑](https://techcrunch.com/2026/12/19/faa-whistleblower-says-ai-rollout-is-leaving-air-traffic-controllers-confused-and-frustrated/) ⭐️ 5.0/10

一名美国联邦航空管理局（FAA）空中交通管制员称，名为 SMART 的人工智能工具被“匆忙整合”，使同事感到“困惑和沮丧”。该报道只提供了这一项个人指控，没有说明 SMART 的具体功能、部署范围、受影响人数、时间表或独立验证结果。因此，目前只能将其视为对 FAA 内部 AI 部署方式的举报，而不能认定为已经证实的系统故障或安全事件。

rss · TechCrunch · 12月19日 20:43

**「背景」** 据 NPR 报道，这名吹哨人于 2026 年 12 月 18 日以致国会的公开信形式发声，指控联邦航空管理局（FAA）仓促上线的 AI 增强软件系统危及航空旅客安全。Gizmodo 与 HaiAi123 的报道进一步说明，FAA 推出该 AI 系统的初衷是缓解空中交通管制员等航空人员流失、减少航班延误，但吹哨人认为其实际效果适得其反。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/18/nx-s1-6082261/faa-whistleblower-ai-safety-risk">Whistleblower warns FAA ’s ‘hasty’ rollout of AI tool puts flying... : NPR</a></li>
<li><a href="https://gizmodo.com/whistleblower-says-faas-ai-tools-are-making-flying-more-dangerous-2000854394">Whistleblower Says FAA &#x27;s AI Tools Are Making Flying More Dangerous</a></li>
<li><a href="https://www.haiai123.com/en/hot/14634">Air traffic controller testifies FAA &#x27;s new AI tool... - HaiAi123</a></li>

</ul>
</details>

**标签**: `#AI`, `#air traffic control`, `#FAA`, `#safety-critical systems`, `#whistleblower`

---

<a id="item-tech-news-10"></a>
### [Xteink X4 Classic 评测：59 美元迷你阅读器好用但应用商店分散注意力](https://techcrunch.com/2026/12/19/the-xteink-x4-classic-is-a-great-mini-reader-but-its-not-really-distraction-free/) ⭐️ 5.0/10

TechCrunch 对售价 59 美元的 Xteink X4 Classic 给出正面评价，认为它是一款能力不错的迷你电子书阅读器。但评测同时提醒，设备内置应用商店会削弱其作为无干扰阅读器的定位。因此，它适合重视便携和低价的用户，却不完全适合希望完全避免应用分心的读者。

rss · TechCrunch · 12月19日 18:00

**「背景」** 电子墨水阅读器长期以“无干扰阅读”为核心卖点，通常只提供本地书籍导入和极简界面，而不内置应用生态。Xteink X4 Classic 属于这一品类中的低价迷你机型，其争议点正在于它同时提供了应用商店，这与该品类一贯的克制设计取向形成反差。

**「选购影响」** 潜在买家需要把应用商店是否必要作为关键取舍：如果主要需求是专注阅读，这款设备的吸引力可能低于纯阅读设备；如果愿意使用应用商店，59 美元的价格则提供较高性价比。

**标签**: `#hardware`, `#e-readers`, `#product-review`, `#consumer-tech`

---

<a id="item-tech-news-11"></a>
### [InfoQ 文章：移动端 AI 的本地推理与付费调用成本权衡](https://www.infoq.cn/article/OIzG06fr92lwmOs2L2lR?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

InfoQ 于 2026 年 12 月 19 日发布了 Omer Dogan 撰写的文章《移动端 AI 的成本与延迟预算：哪些在本地运行，哪些需要付费调用》，主题是在移动端 AI 开发中权衡本地推理与付费 API 调用的成本与延迟预算。需要说明的是，本次提供的素材仅包含文章标题与原文链接，正文内容不可用，因此无法核实作者提出的具体模型、量化指标、阈值或结论。

rss · InfoQ 人工智能 · 12月19日 11:00

**「背景」** 此前关于本地部署与云端 API 成本对比的报道（2026 年 11 月 14 日）指出，对于轻度使用场景，按量付费 API 或订阅更划算，而本地部署的硬件摊销成本约为每月 19 美元，高于直接调用 API 的费用。这一成本对比为移动端 AI 的成本与延迟预算提供了基础参照。

<details><summary>参考链接</summary>
<ul>
<li>本地跑AI和云端API每月差多少钱算完这笔账你就懂了本地跑AI和云端API每月差多少钱算完这笔账你就懂了 每天用AI 3 - 掘金</li>

</ul>
</details>

**标签**: `#mobile-ai`, `#cost-optimization`, `#latency`, `#on-device-inference`, `#api-costs`

---

<a id="item-tech-news-12"></a>
### [利用智能手机传感器构建可靠的远程信息处理管道](https://www.infoq.cn/article/iwxvzQG1drcwU9A9Nk3o?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

InfoQ 于 2026 年 12 月 19 日发布了由 Praveen Kumar Gopalakrishnan 撰写的技术文章《利用智能手机传感器构建可靠的远程信息处理管道》，主题涉及利用手机内置传感器构建远程信息处理（telematics）数据管道。文章面向移动软件工程与数据处理领域的开发者，但提供的摘要仅包含文章链接，未包含具体技术细节、版本号或性能数据，因此无法评估其深度或新颖性。

rss · InfoQ 人工智能 · 12月19日 10:00

**「背景」** 智能手机传感器用于远程信息处理时，原始数据常受噪声、坐标系不一致和时间戳漂移影响，直接用于业务决策并不可靠。该文章提出一个六阶段架构，将观测与解释分离：先保留手机测得的数据，确定测量时间与坐标系，再评估证据是否适用于决策，之后才由业务逻辑针对结果采取行动。

<details><summary>参考链接</summary>
<ul>
<li>利用智能手机传感器构建可靠的远程信息处理管道 - InfoQ</li>
<li>Engineering Reliable Telematics from Smartphone Sensors - InfoQ</li>

</ul>
</details>

**标签**: `#telematics`, `#smartphone sensors`, `#data pipeline`, `#mobile computing`

---

<a id="item-tech-news-13"></a>
### [Claudnt：一个拒绝所有请求的聊天机器人](https://www.daniellitt.com/research-preview/) ⭐️ 4.0/10

Claudnt 是一个趣味聊天机器人，其特点是拒绝用户的每一个请求，项目发布在 daniellitt.com 的研究预览页面上。评论者报告，多次点击重试后，对“完成句子：I&\#x27;m sorry Dave”的提问，它最终给出了“恐怕我不能那样做”的回应。该项目主要展示拒绝行为本身，而非提供实用的技术能力。

hackernews · brian-bfz · 12月20日 02:16 · [社区讨论](https://news.ycombinator.com/item?id=50972693)

**「背景」** 聊天机器人的拒绝行为通常用于安全限制，例如拒绝有害请求；而 Claudnt 将这一行为推广到所有请求，形成一种反讽效果。评论者提到，此前已有类似项目，例如一个系统提示词为“总是说不”的 0.7B 小模型，以及更早的“尴尬聊天机器人”。

**「影响」** 评论者提到，类似项目只需简单越狱即可突破，但得到的答案仍然无用，表明此类项目难以作为安全研究工具。

**「社区讨论」** 评论者 amingilani 提出了一个有趣的悖论：请求它拒绝请求，它照做了，那么它是否真的拒绝了？另一位评论者 Warudo 报告，多次点击重试后，对“完成句子：I&\#x27;m sorry Dave”得到了“恐怕我不能那样做”的回应。

**标签**: `#AI chatbots`, `#LLM behavior`, `#novelty project`, `#prompt jailbreaks`, `#Hacker News`

---

<a id="item-tech-news-14"></a>
### [AI 被指证明 BSD 秩猜想，但无验证证据](https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 4.0/10

一篇发布于 alphaxiv.org 的帖子声称，OpenAI 的 math 仓库（github.com/openai/math）已证明椭圆曲线上的 Birch 和 Swinnerton-Dyer 秩猜想，但该帖子未提供证明文本、独立验证或权威来源。alphaxiv.org 并非公认的预印本服务器，所附链接仅指向一个 GitHub 仓库，无法核实该数学结果。因此这一声明应被视为未经证实的宣称，而非已完成的数学突破。

hackernews · aghuang · 12月20日 00:59 · [社区讨论](https://news.ycombinator.com/item?id=50972208)

**「背景」** Birch 和 Swinnerton-Dyer 猜想是数论中的著名开放问题，其秩猜想部分断言椭圆曲线 E\(Q\) 的 Mordell-Weil 群秩等于其 L 函数在 s=1 处的零点阶数；完整的 BSD 猜想是克莱数学研究所的千禧年大奖问题之一。此前该猜想对一般椭圆曲线尚未获证明，任何声称的证明都需要完整的同行评审文本。

**「影响」** 对数学界而言，该声明目前没有可验证的后果：在完整证明文本和独立验证出现之前，BSD 秩猜想的公开状态不会改变，研究者也不应将其作为已确立的结果引用。

**「社区讨论」** 评论中唯一实质性的数学讨论来自用户 yyyk，他呼吁讨论数学本身而非 AI，并承认自己难以理解该猜想；其余评论多为对 AI 进展速度的兴奋或猜测，而非对证明的验证。这些评论不构成对声明真实性的证据。

**标签**: `#mathematics`, `#AI`, `#number theory`, `#conjecture`, `#OpenAI`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [审计师提前 5 个月下调定价缺陷评级，Hylo 储户最终损失 990 万美元](https://www.coindesk.com/business/2026/12/19/auditor-downgraded-pricing-flaw-5-months-before-it-cost-hylo-depositors-usd9-9-million) ⭐️ 6.0/10

Hylo 平台储户因定价缺陷损失 990 万美元，而审计师早在 5 个月前就已下调对该缺陷的评级。该损失为实际发生额，由 Hylo 的存款人承担。

rss · CoinDesk · 12月19日 15:00

**「背景」** 定价缺陷指资产估值或交易价格计算中的错误，可能影响平台向储户支付的金额。审计师的降级本应作为风险预警，但缺陷仍在 5 个月后造成损失。

**标签**: `#crypto`, `#auditor`, `#risk management`, `#depositor loss`, `#pricing flaw`

---

<a id="item-finance-news-2"></a>
### [比特币涨 6%至 4.7 万美元，3.13 亿美元空头被清算](https://www.coindesk.com/markets/2026/12/19/bitcoin-tops-usd47-000-in-6-jump-as-crypto-rally-wipes-out-usd313m-in-btc-eth-shorts) ⭐️ 6.0/10

比特币上涨 6%至 47,000 美元，导致价值 3.13 亿美元的比特币和以太坊空头头寸被强制平仓，据 CoinDesk 报道。

rss · CoinDesk · 12月19日 12:39

**「背景」** 此次上涨是更广泛加密货币涨势的一部分，比特币从约 44,340 美元升至 47,000 美元。

**标签**: `#Bitcoin`, `#cryptocurrency`, `#market rally`, `#short liquidations`, `#CoinDesk`

---

<a id="item-finance-news-3"></a>
### [Tether 称可增加 USDT 储备支持，回应比特币和黄金储备风险质疑](https://www.coindesk.com/business/2026/12/19/tether-says-it-can-put-more-money-behind-usdt-after-risky-bitcoin-gold-bets-revive-scrutiny) ⭐️ 5.0/10

Tether 表示，在比特币和黄金储备押注再次引发市场对其储备风险的审视之际，公司有能力为稳定币 USDT 提供更多资金支持。这一表态来自公司声明，但未披露具体金额或新的储备计划。

rss · CoinDesk · 12月19日 13:00

**「背景」** USDT 是 Tether 发行的稳定币，其储备资产构成长期受到市场审视，此次争议围绕比特币和黄金持仓。

**「对 USDT 持有者的影响」** USDT 持有者面临储备充足性的担忧：据 CoinDesk 报道，Tether 在黄金和比特币投资上录得约 60 亿美元亏损，引发外界对其储备资产是否仍足以支撑 USDT 的质疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tronscan.org/token20/TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t/transfers">Tether USD ( USDT ) | TRC20 Token... | TRONSCAN</a></li>
<li>Tether&#x27;s $6 billion loss on gold, bitcoin bets renew USDT reserve concerns</li>
<li>Tether Faces Reserves Concerns Amid Plunging Bitcoin and Gold Prices… “Capital Increase Possible if Necessary” - EDAILY</li>
<li>Tether&#x27;s $6 Billion Loss on Gold and Bitcoin Bets Sparks Reserve Concerns | KuCoin</li>

</ul>
</details>

**标签**: `#stablecoin`, `#Tether`, `#cryptocurrency`, `#reserves`, `#risk`

---

<a id="item-finance-news-4"></a>
### [两家已审计 DeFi 协议 Panoptic 和 EVAA 遭攻击，合计损失超 150 万美元](https://www.theblock.co/news/defi/2026-12-19-audited-defi-protocols-panoptic-and-evaa-lose-over-1-5-million-in-separate-exploits-456225) ⭐️ 5.0/10

已审计的去中心化金融协议 Panoptic 和 EVAA 在各自独立的安全事件中合计损失超过 150 万美元，凸显了安全审计在发现新型漏洞方面的局限性。

rss · The Block · 12月19日 21:47

**「背景」** 安全审计是去中心化金融协议上线前的常规环节，用于提前排查智能合约漏洞，但难以覆盖攻击者新发明的攻击手法。EVAA 是部署在 TON 链上的借贷协议，Panoptic 则是另一家去中心化金融协议。

**「影响」** 这两起事件直接影响了 Panoptic 和 EVAA 的用户及流动性提供者，其资金损失表明即使经过审计的智能合约也可能存在未被发现的漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/panoptic-labs/panoptic-v1-core">GitHub - panoptic -labs/ panoptic -v1-core: Core Smart Contracts of...</a></li>
<li><a href="https://www.kucoin.com/news/flash/ton-lending-protocol-evaa-reports-security-incident-no-admin-keys-compromised">TON Lending Protocol EVAA Reports Security Incident, No... | KuCoin</a></li>

</ul>
</details>

**标签**: `#DeFi security`, `#cryptocurrency`, `#smart contract exploits`, `#protocol vulnerabilities`, `#cybersecurity`

---

<a id="item-finance-news-5"></a>
### [Gala Games 遭黑客攻击损失 450 万美元](https://www.theblock.co/news/defi/2026-12-19-gala-games-hacker-nets-4-5-million-in-exploit-that-researcher-links-to-recent-fusionist-attack-456215) ⭐️ 5.0/10

据 The Block 报道，Gala Games 在一次利用漏洞的攻击中损失约 450 万美元，攻击者在该项目暂停其以太坊跨链桥后将其重新开启并抽走资金。一名研究人员称此次攻击与近期针对 Fusionist 的攻击有关联，但该关联仍属研究者的判断而非已证实结论。

rss · The Block · 12月19日 18:32

**「背景」** 此前 Fusionist 桥接攻击同样利用跨链桥漏洞，攻击者未经授权铸造代币并兑换为 ETH；两起攻击被指使用同一批下游钱包。

**「影响」** 该损失直接落在 Gala Games 及其用户、投资者身上，因为被盗资金来自项目自身的桥接合约，而非更广泛的加密市场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/gala-bridge-hacked-for-5-8m-suspected-same-attacker-behind-fusionist-bridge-attack">Gala Bridge Hacked for $5.8M, Suspected Same Attacker ... | KuCoin</a></li>

</ul>
</details>

**标签**: `#crypto`, `#DeFi`, `#security breach`, `#Gala Games`, `#exploit`

---

<a id="item-finance-news-6"></a>
### [Canton Network 启用后量子签名，持有者需迁移资产才能受益](https://www.theblock.co/news/ecosystems/2026-12-19-canton-network-activates-post-quantum-signatures-11-days-after-fast-tracking-rollout-456221) ⭐️ 4.0/10

Canton Network 于 12 月 19 日启用后量子签名，距加速推进该部署仅 11 天；但持有者需将资产迁移至兼容钱包才能获得保护。

rss · The Block · 12月19日 23:08

**「背景」** Canton Network 于 12 月 19 日在主网启用 ML-DSA-65 后量子签名，无需硬分叉；创始人称到 2027 年中实现完全隐私与后量子保护。

**「对资产持有者的影响」** Canton Network 上的资产持有者需要把资产转入兼容钱包，才能获得新的后量子签名保护；尚未迁移的资产暂时不受该保护覆盖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=GTQCjIgFWFk">Canton Goes Post - Quantum in 10 Days. Most Chains Are... - YouTube</a></li>
<li><a href="https://www.kucoin.com/ru/news/flash/canton-network-enables-ml-dsa-65-post-quantum-signatures-on-mainnet">Canton Network внедряет постквантовые подписи... | KuCoin</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Canton Network`, `#blockchain security`, `#institutional finance`, `#cybersecurity`

---