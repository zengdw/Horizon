---
layout: default
title: "Horizon Summary: 2026-11-28 (ZH)"
date: 2026-11-28
lang: zh
---

> 从 81 条内容中筛选出 26 条重要资讯。

---

**科技新闻**
1. [Unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-1) ⭐️ 8.0/10
2. [Netflix 将 GPU 可靠性视为分布式系统问题](#item-tech-news-2) ⭐️ 8.0/10
3. [Rayshader 1.0 正式发布：R 语言 3D 可视化包重大更新](#item-tech-news-3) ⭐️ 7.0/10
4. [谷歌十年后更新 SRE 著作，新增 AI 时代内容](#item-tech-news-4) ⭐️ 7.0/10
5. [PostgreSQL 上实现持久化工作流，免外部编排器](#item-tech-news-5) ⭐️ 7.0/10
6. [Apple 隐藏线程约束致 iOS 应用诡异崩溃](#item-tech-news-6) ⭐️ 7.0/10
7. [Werner 谈 2027 技术趋势：技术未按时改变世界](#item-tech-news-7) ⭐️ 6.0/10
8. [JioHotstar 实测六种知识库方案：文件搜索仍能打](#item-tech-news-8) ⭐️ 6.0/10
9. [神经连接假肢：首位参与者居家使用并感知触觉](#item-tech-news-9) ⭐️ 6.0/10
10. [bouncemarket：弹跳球落点预测市场游戏](#item-tech-news-10) ⭐️ 5.0/10
11. [datasette-charts 0.4a0 改进插件钩子并新增文档网站](#item-tech-news-11) ⭐️ 5.0/10

**财经新闻**
1. [巴西证券交易所联手大银行推出雷亚尔锚定稳定币](#item-finance-news-1) ⭐️ 6.0/10
2. [Tether 冻结被盗加密货币只需数分钟，追回却需数年](#item-finance-news-2) ⭐️ 6.0/10
3. [K33：AI 数学进展尚未证明比特币加密被破解](#item-finance-news-3) ⭐️ 6.0/10
4. [日本央行官员：稳定币需储备规则以维护货币单一性](#item-finance-news-4) ⭐️ 6.0/10
5. [近 64 万 Medicare Advantage 参保人明年将失去药品保障](#item-finance-news-5) ⭐️ 6.0/10
6. [标普 500 指数进入回调，历史数据显示未必演变为熊市或衰退](#item-finance-news-6) ⭐️ 5.0/10
7. [Kalshi 转向小企业预测市场](#item-finance-news-7) ⭐️ 5.0/10
8. [富兰克林坦伯顿将 HYPE 纳入加密指数 ETF](#item-finance-news-8) ⭐️ 5.0/10
9. [70 亿美元比特币期权到期，交易者对冲进一步下跌](#item-finance-news-9) ⭐️ 5.0/10
10. [比特币巨鲸逆势增持，打破第四季度抛售惯例](#item-finance-news-10) ⭐️ 4.0/10
11. [CryptoQuant：比特币回升依赖 USDT 供应增长；K33 评估 AI 安全威胁](#item-finance-news-11) ⭐️ 4.0/10
12. [泰达购入比特鹿约 1000 万美元股票](#item-finance-news-12) ⭐️ 4.0/10
13. [Kalshi 称约 500 家小企业用预测市场对冲关税和天气风险](#item-finance-news-13) ⭐️ 4.0/10
14. [以太坊定于 12 月 15 日进行延迟的 Glamsterdam 测试网升级](#item-finance-news-14) ⭐️ 4.0/10
15. [高端降临节日历销量激增，但缺乏具体数据](#item-finance-news-15) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Unkernel：将真实 Linux 内核编译为 WebAssembly](https://unkernel.dev/) ⭐️ 8.0/10

Unkernel 项目将真实的 Linux 内核编译为 WebAssembly，使未经修改的 Linux 二进制文件能够在浏览器及其他 WASM 环境中运行。这一技术早在 2014 年就被预测，但直到现在才得以实现，展现了深厚的系统工程能力。该项目已引起社区广泛关注，并催生了后续项目。

hackernews · nreece · 11月28日 03:19 · [社区讨论](https://news.ycombinator.com/item?id=50674218)

**「背景」** 此前已有将 Linux 内核移植到 WebAssembly 的尝试。2025 年 11 月的报道指出，直接移植 Linux 内核到 wasm 无需模拟，性能应显著优于模拟方案；另一篇报道也描述了 Linux 内核通过 WebAssembly 在浏览器中直接运行的技术变化。

**「影响」** Unkernel 使开发者能够在浏览器中直接运行未经修改的 Linux 二进制文件，社区成员 gregbell 已基于此构建了 unlab 项目，并报告其启动速度极快、Wayland 合成器性能出色。然而，与 POSIX 运行时方案相比，Unkernel 可能过于庞大，对于仅需小型专用代理沙箱的场景，POSIX 运行时仍具优势。

**「社区讨论」** 社区讨论中，有用户指出 Unkernel 的实现与 Gary Bernhardt 在 2014 年 Pycon 演讲中的预测一致，并提及了相关项目。另有用户建议将 Unkernel 用于在浏览器中运行 Windows 程序，通过 WebUSB 连接设备，同时有用户对比了 POSIX 运行时方案，认为其更适合构建小型专用代理沙箱。

<details><summary>参考链接</summary>
<ul>
<li>Linux comes to the browser: the kernel runs in WebAssembly</li>
<li>Linux Kernel Ported To WebAssembly - Demo Lets You Run It ... - Phoronix</li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#browser`, `#systems`, `#virtualization`

---

<a id="item-tech-news-2"></a>
### [Netflix 将 GPU 可靠性视为分布式系统问题](https://www.infoq.cn/article/PdhfyXFhNVWNK5055l2H?utm_source=rss&amp;utm_medium=article) ⭐️ 8.0/10

Netflix 将 GPU 可靠性重新定义为分布式系统问题，而非单纯的硬件采购挑战。该公司设计了具备容错能力的基础设施，通过检查点（checkpointing）和冗余机制，使 AI 工作负载在 GPU 故障时能够优雅降级或恢复。这一方法将硬件故障视为软件设计中的常态条件，为运行 GPU 密集型 AI 工作负载的工程团队提供了具体的容错设计参考。

rss · InfoQ 人工智能 · 11月28日 10:00

**「背景」** 在大规模 AI 训练中，硬件故障难以避免，业界普遍采用周期性检查点（checkpointing）机制保存模型状态，以便在故障后恢复训练，这已成为分布式训练架构的核心要求。Netflix 的新思路是在此基础上，将 GPU 可靠性问题重新定义为分布式系统问题，通过软件层面的容错设计来应对硬件故障。

**「影响」** 对 AI 基础设施工程师而言，这一思路意味着在设计阶段就应将 GPU 故障视为预期事件，而非异常情况，从而在架构中主动纳入检查点与冗余策略，而非依赖硬件层面的可靠性保障。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apxml.com/courses/advanced-ai-infrastructure-design-optimization/chapter-2-engineering-distributed-model-training/fault-tolerance-checkpointing">Fault Tolerance and Checkpointing in Training</a></li>
<li><a href="https://www.cudocompute.com/blog/storage-requirements-for-ai-clusters">How checkpointing impacts AI infrastructure storage requirements...</a></li>

</ul>
</details>

**标签**: `#distributed-systems`, `#GPU`, `#reliability`, `#fault-tolerance`, `#AI-infrastructure`

---

<a id="item-tech-news-3"></a>
### [Rayshader 1.0 正式发布：R 语言 3D 可视化包重大更新](https://www.tylermw.com/posts/rayverse/rayshader-1-0-exit-the-matrix.html) ⭐️ 7.0/10

Rayshader 1.0 正式发布，这是 R 语言 3D 数据可视化包的重大版本更新。该版本带来了新的功能和改进，为 R 用户和地理空间可视化领域提供了更强大的工具。社区反馈显示这一版本获得了广泛认可。

hackernews · tylermw · 11月27日 14:30 · [社区讨论](https://news.ycombinator.com/item?id=50667371)

**「背景」** Rayshader 是 Tyler Morgan-Wall 开发的 R 语言 3D 可视化包，用于将高程数据渲染为三维场景，1.0 版本历经八年开发。此前用户需要手动将空间数据（如 sf 线或面对象）转换为矩阵坐标，并自行处理范围、坐标系和缩放比例；1.0 版本通过缓存地形的高度图、范围、CRS 和 zscale，使这些空间对象可以直接传入 render\_\*\(\) 函数，自动完成坐标转换和裁剪。

**「影响」** 对于使用 R 进行地理空间数据可视化的用户来说，Rayshader 1.0 的发布意味着一个更稳定、功能更丰富的工具。社区评论显示用户对此次发布表示赞赏，认为该项目展示了 R 语言在性能方面的潜力。

**「社区讨论」** 社区讨论中，用户 jszymborski 认为该项目展示了 R 语言在性能方面的潜力，并指出对 R 性能的批评更多是技能问题而非语言本身的问题。用户 vintagedave 对包的质量表示印象深刻，提到“美是基本要求”这一观点。用户 phpp 分享了类似的项目经验，但未直接评论 Rayshader 本身。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tylermw.com/posts/rayverse/rayshader-1-0-exit-the-matrix.html">Rayshader 1.0: Exit the Matrix – Tyler Morgan-Wall</a></li>
<li><a href="https://www.yolcy.com/article/rayshader-10-exit-the-matrix">RayShader 1.0: Exit the Matrix with Stunning Cartographic ...</a></li>
<li><a href="https://daily.dev/posts/rayshader-1-0-exit-the-matrix-mj4jywhaw">Rayshader 1.0: Exit the Matrix - daily.dev</a></li>

</ul>
</details>

**标签**: `#R`, `#data visualization`, `#3D rendering`, `#geospatial`, `#open source`

---

<a id="item-tech-news-4"></a>
### [谷歌十年后更新 SRE 著作，新增 AI 时代内容](https://www.infoq.cn/article/vD2gdB9ER7QgjD0W5wds?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

谷歌在首版《Site Reliability Engineering》出版十年后更新了这部 SRE 领域的奠基之作，新增内容聚焦人工智能时代。此次更新面向站点可靠性工程师与 DevOps 从业者，但具体章节、版本号及 AI 相关细节尚未在现有资料中披露，需以官方发布为准。

rss · InfoQ 人工智能 · 11月28日 11:00

**「背景」** 谷歌的《Site Reliability Engineering》原版于 2016 年出版，首次系统性地将站点可靠性工程确立为一门独立学科，成为该领域的奠基性著作。随着 AI 系统在生产环境中的普及，可靠性不再仅由正常运行时间衡量，谷歌正在推出第二版以应对 AI 时代的可靠性工程新挑战。

**「影响」** 对 SRE 从业者而言，这次十年后的全面重写意味着需要将 AI 辅助开发与智能运维纳入可靠性工程实践；新版内容覆盖可靠性价值、云可靠性与 AI 影响，而 Google 已公开其 SRE 团队使用代理式 AI 改善运维的具体做法，可作为组织调整流程的参考。

<details><summary>参考链接</summary>
<ul>
<li>The SRE Report 2026: Reliability Is Being Redefined | APMdigest</li>
<li>Google site reliability engineering second edition 2026 priorities</li>
<li><a href="https://sre.google/resources/practices-and-processes/ai-engineering-reliable-operations/">https://sre.google/resources/practices-and-processes/ai ...</a></li>
<li><a href="https://sre.google/resources/">Google SRE: Digital Library, Books and Resources Hub</a></li>
<li><a href="https://cloud.google.com/blog/products/devops-sre/how-google-sre-is-using-agentic-ai-to-improve-operations">How Google SRE is using agentic AI to improve operations ...</a></li>

</ul>
</details>

**标签**: `#SRE`, `#Google`, `#AI`, `#site reliability engineering`, `#DevOps`

---

<a id="item-tech-news-5"></a>
### [PostgreSQL 上实现持久化工作流，免外部编排器](https://www.infoq.cn/article/ASHxIY37Q9IFf52OWmo3?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

InfoQ 刊出技术文章，介绍一种以 PostgreSQL 作为持久化存储来实现持久化工作流的方案，从而避免依赖独立的外部编排服务。该模式面向后端工程师，将工作流状态直接保存在数据库中，以简化分布式系统的部署与运维。由于本次提供的源内容仅包含标题与元数据，文章的具体实现细节及适用边界尚无法从现有信息中核实。

rss · InfoQ 人工智能 · 11月27日 10:00

**「背景」** 持久化工作流通常依赖 Temporal、Airflow 等外部编排服务来管理状态与重试；为省去这一组件，业界已有直接在 PostgreSQL 内实现持久执行的方案，例如开源的 DBOS 和微软开源的 pg\_durable，后者将工作流检查点与恢复逻辑内嵌到数据库中。

**「影响」** 对于已使用 PostgreSQL 并希望减少独立编排服务运维负担的后端团队，该文章描述的方案可能将工作流状态管理纳入现有数据库，从而减少一个需要单独部署、监控和扩展的组件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://clickhouse.com/blog/dbos-clickhouse-managed-postgres-durable-workflows">Durable and auditable workflows with DBOS and... | ClickHouse</a></li>
<li><a href="https://github.com/microsoft/pg_durable">GitHub - microsoft/pg_ durable : PostgreSQL in-database durable ...</a></li>
<li><a href="https://sesamedisk.com/microsoft-open-sources-pg-durable-postgresql/">Microsoft open sources pg_ durable - Sesame Disk</a></li>

</ul>
</details>

**标签**: `#PostgreSQL`, `#workflow orchestration`, `#database`, `#backend architecture`, `#distributed systems`

---

<a id="item-tech-news-6"></a>
### [Apple 隐藏线程约束致 iOS 应用诡异崩溃](https://www.infoq.cn/article/dgyrhBUSBtDo85O5cXiU?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

据 InfoQ 报道，开发者排查一个始终无法稳定复现的 iOS 应用崩溃，在连续测试近 10 个版本后，将根因锁定为 Apple 一个隐藏的线程约束。该问题涉及并发与线程调度，对依赖多线程的 iOS 开发者具有直接参考价值。由于当前仅能获取文章标题与摘要，具体崩溃场景、复现步骤及受影响系统版本尚不明确。

rss · InfoQ 人工智能 · 11月27日 10:00

**「背景知识」** iOS 的 Auto Layout 约束解析要求视图层级已经组装完成；如果约束在视图层级尚未就绪时被解析，系统会触发 \_viewHierarchyUnpreparedForConstraint 异常，导致应用崩溃。这是排查此类难以复现崩溃时需要理解的前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://stackoverflow.com/questions/32743403/app-crashing-sometimes-when-transitioning-between-views-how-to-debug-constraint">ios - App crashing sometimes when transitioning... - Stack Overflow</a></li>

</ul>
</details>

**标签**: `#iOS`, `#threading`, `#debugging`, `#concurrency`, `#Apple`

---

<a id="item-tech-news-7"></a>
### [Werner 谈 2027 技术趋势：技术未按时改变世界](https://www.infoq.cn/article/FBXHYmfe2kQm7gTAu4yK?utm_source=rss&amp;utm_medium=article) ⭐️ 6.0/10

InfoQ 于 2026 年 11 月 28 日发布了对 Werner 的访谈，主题为 2027 年技术趋势。文章标题“技术没有按时改变世界，但有些事正在发生”表明，访谈围绕技术预测未能如期实现的现象展开，同时关注正在发生的变化。由于提供的源内容仅包含原文链接，访谈中的具体观点、技术细节和预测内容无法从现有材料中核实。

rss · InfoQ 人工智能 · 11月28日 12:07

**「背景」** Werner Vogels 是亚马逊首席技术官，其 2027 年技术预测包括 AI 智能体测试软件、无需手术的脑机接口等方向；本次 InfoQ 访谈围绕这些预测展开，但预测本身尚未成为已实现的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/werner-vogels-tech-predictions-2027">Amazon CTO Werner Vogels’ tech predictions for 2027</a></li>
<li><a href="https://gadgetsnow.indiatimes.com/tech-news/werner-vogels-2027-predictions-neuron-chips-to-mind-reading/articleshow/136222008.cms">Werner Vogels’ 2027 Predictions: Neuron Chips To Mind Reading</a></li>

</ul>
</details>

**标签**: `#technology trends`, `#interview`, `#software engineering`, `#AI`, `#future predictions`

---

<a id="item-tech-news-8"></a>
### [JioHotstar 实测六种知识库方案：文件搜索仍能打](https://www.infoq.cn/article/Ql4GGMIEqA3bI2W2lh7h?utm_source=rss&amp;utm_medium=article) ⭐️ 6.0/10

JioHotstar 对 AI 编码智能体的知识库方案进行了实证评测，比较了六种不同方案。评测发现，为编码智能体引入知识库反而更费 Token，而传统的文件搜索方案在 Token 效率上依然具有竞争力。该评测聚焦于知识库方案在编码任务中的效率表现。

rss · InfoQ 人工智能 · 11月27日 15:00

**「背景」** AI 编码智能体在理解大型代码库时，通常需要借助知识库来提供项目上下文，但知识库的引入反而更费 Token，因此评测不同方案在效果与成本之间的平衡成为常见需求。JioHotstar 对六种知识库方案进行了评测，结果显示文件搜索作为基线方法仍具竞争力。

**「对开发者的影响」** 对评估编码智能体检索方案的开发者而言，JioHotstar 的六方案对比显示，结构化文件搜索在任务明确时仍具竞争力，而语义检索虽有助于处理模糊需求，但两者都不能保证更低的 Token 消耗或更高准确率；因此团队应基于自身任务类型实测，而非默认采用 RAG 或长上下文方案。另有测算显示，RAG 与长上下文窗口在 Token 消耗上可相差 5–20 倍，进一步支持按场景基准测试的必要性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ai-cost-estimator.com/blog/rag-vs-long-context-window-ai-coding-cost-comparison">RAG vs. Long Context Window: Which Costs Less for AI Coding ...</a></li>
<li><a href="https://cctest.ai/en/articles/more-retrieval-can-cost-more-tokens-jiohotstar-tests-six-coding-agent-approaches">Coding-Agent Retrieval: Why File Search Still Competes - CCTest</a></li>

</ul>
</details>

**标签**: `#AI编码智能体`, `#知识库`, `#Token效率`, `#文件搜索`, `#评测`

---

<a id="item-tech-news-9"></a>
### [神经连接假肢：首位参与者居家使用并感知触觉](https://www.technologyreview.com/2026/11/27/1149946/cutting-edge-prosthetics-allow-researchers-to-probe-the-human-mind/) ⭐️ 6.0/10

在犹他大学开展的临床试验中，截肢者亚历山大·戴维森成为第九位试用神经连接假肢手的人，也是首位将其带回家独立使用的人。该假肢直接连接手臂神经，使他能够移动假手并感知触觉；他为此接受了植入电极的手术，未来还需再次手术取出。戴维森至少可使用该设备至 2027 年 1 月底，可能再延长一年，但最终无法长期保留。

rss · AI News \(MIT Tech Review\) · 11月27日 10:00

**「背景」** 传统假肢通常依赖残肢肌肉或外部控制，无法提供感觉反馈；而这款新型假肢通过手术将电极植入手臂神经，直接与神经相连，让使用者既能控制运动又能获得触觉。此前该技术主要在实验室环境中测试，此次试验旨在观察其在真实世界中的表现。

**「影响」** 对戴维森而言，参与试验意味着需要投入数百小时实验室训练和物理治疗，并接受两次手术，且最终无法保留设备；但作为首位居家使用者，他的经验将帮助研究团队回答该技术在真实世界中的表现、用途及改进方向。

**标签**: `#prosthetics`, `#neural interfaces`, `#bionic limbs`, `#clinical trial`, `#medical technology`

---

<a id="item-tech-news-10"></a>
### [bouncemarket：弹跳球落点预测市场游戏](https://bouncemarket.minhanhday.com/) ⭐️ 5.0/10

bouncemarket 是一个已上线的实时预测市场游戏：玩家对弹跳球的落点下注，整个下落过程由服务端确定性模拟，并通过服务器发送事件（SSE）流式传输到客户端，带有小缓冲。每轮下落由起始位置决定，可精确重放，但起始位置的微小变化会改变最终结果。游戏内置了基于简单规则的 AI 交易者，在参与人数超过五人时会退出，因此真实玩家之间的博弈才是难点。

hackernews · mday404 · 11月27日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=50667726)

**「背景」** 预测市场允许参与者对事件结果下注，价格反映市场对概率的估计；bouncemarket 将这一机制应用于物理模拟的弹跳球落点，并利用服务端确定性模拟保证每轮可重放。

**「影响」** 评论者实测发现，下落速度过快使赔率在约 0.1 秒内从 0.01 跳到 0.99，玩家难以在合适时机下注；而忽略球本身、只购买低价份额的策略被证明有效，可能削弱预测市场的价格发现功能。

**「社区讨论」** 有评论者认为，由于任何人都可以指示 AI 助手“去赢下 bouncemarket”，这实际上变成了一场“机器人之战”；唯一未知量是球的起始位置的小数部分，它会随混沌路径逐渐显露，前沿模型可据此写出精确求解器。另有玩家报告称，完全忽略球、只买低价份额的策略经常能同时买到两种份额，从而无论结果如何都盈利。

**标签**: `#prediction market`, `#simulation`, `#game`, `#server-sent events`, `#AI agents`

---

<a id="item-tech-news-11"></a>
### [datasette-charts 0.4a0 改进插件钩子并新增文档网站](https://simonwillison.net/2026/Nov/27/datasette-charts/) ⭐️ 5.0/10

datasette-charts 0.4a0 改进了自定义图表类型的插件钩子设计，并新增了文档网站 charts.datasette.io。该版本针对 Claude Opus 5.5 构建实验性插件时暴露出的摩擦点进行了调整，使其他插件定义新图表类型更加顺手。新网站包含面向插件作者的教程和展示所有核心图表与标注的图库，每个示例都链接到 Datasette Lite 上的交互式演示。

rss · Simon Willison · 11月27日 23:57

**「背景」** datasette-charts 的早期版本已引入一个插件钩子，允许其他插件定义新的图表类型，但该钩子此前从未被实际使用过。作者用 Claude Opus 5.5 构建了一个实验性插件来测试这个钩子，从而发现了设计中的多处摩擦点，0.4a0 版本正是针对这些摩擦点进行的改进。

**「影响」** 对想要为 Datasette 构建自定义图表插件的开发者而言，这个版本提供了更顺手的钩子接口，并新增了官方教程和图库作为参考，降低了开发门槛；但作为 alpha 版本，其 API 仍可能变动。

**标签**: `#datasette`, `#plugin`, `#charts`, `#developer-tools`, `#open-source`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [巴西证券交易所联手大银行推出雷亚尔锚定稳定币](https://www.coindesk.com/business/2026/11/27/brazil-s-stock-exchange-teams-up-with-major-banks-to-launch-real-pegged-stablecoin) ⭐️ 6.0/10

巴西证券交易所与多家大型银行合作，计划推出一款锚定巴西雷亚尔的稳定币，这标志着该国数字资产市场的重要进展。

rss · CoinDesk · 11月27日 10:51

**「背景」** 巴西证券交易所运营商 B3 与六家主要金融机构合作开发名为 Open BRL 的稳定币，该稳定币与雷亚尔一比一挂钩，预计于 2027 年第一季度推出，用于支付和数字资产结算。参与机构包括 Bradesco、BTG Pactual、Itaú Unibanco、Safra、Santander 和 XP。

**「影响」** 该稳定币名为 Open BRL，由 B3 与六家主要银行（Bradesco、BTG Pactual、Itaú Unibanco、Safra、Santander 和 XP）共同开发，旨在为机构资金划转和数字资产结算提供共享基础设施。其目标市场约为 8 亿雷亚尔，聚焦代币化证券结算，而非面向消费者的支付或储蓄。因此，主要影响巴西的机构投资者和数字资产市场参与者，通过共享结算基础设施简化代币化证券交易结算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/11/27/brazil-s-stock-exchange-teams-up-with-major-banks-to-launch-real-pegged-stablecoin">Brazil’s stock exchange teams up with major banks to launch ...</a></li>
<li><a href="https://crypto.news/brazil-b3-banks-open-brl-stablecoin-launch/">Brazil’s stock exchange B3 partners with six financial firms ...</a></li>
<li><a href="https://www.analyticsinsight.net/news/brazils-b3-six-banks-to-launch-real-pegged-stablecoin-in-2027">Brazil&#x27;s B3, Six Banks to Launch Real-Pegged Stablecoin in 2027</a></li>
<li><a href="https://cryptobriefing.com/open-brl-stablecoin-launch-brazil/">B3 and six major banks unite to build real-pegged stablecoin ...</a></li>
<li><a href="https://valorinternational.globo.com/markets/news/2026/11/27/b3-and-banks-team-up-to-launch-real-backed-stablecoin.ghtml">B3 and banks team up to launch real-backed stablecoin</a></li>
<li><a href="https://www.ainvest.com/news/brazil-real-pegged-stablecoin-bet-settlement-crypto-2611/">Brazil&#x27;s New Real-Pegged Stablecoin Is a Bet on Settlement ...</a></li>

</ul>
</details>

**标签**: `#Brazil`, `#stablecoin`, `#stock exchange`, `#banks`, `#digital currency`

---

<a id="item-finance-news-2"></a>
### [Tether 冻结被盗加密货币只需数分钟，追回却需数年](https://www.coindesk.com/business/2026/11/27/tether-can-freeze-stolen-crypto-in-minutes-getting-it-back-can-take-years) ⭐️ 6.0/10

据 CoinDesk 报道，Tether 可在数分钟内冻结被盗的加密货币，但受害者追回资产的过程可能耗时数年，凸显加密资产追回的实际困难。

rss · CoinDesk · 11月27日 10:00

**「背景」** Tether 是发行与美元挂钩的稳定币 USDT 的公司，可快速冻结被盗代币，但追回过程常需数年；公司称已返还 12.8 亿美元被冻结的 USDT，其公开回收程序对误转交易最高收取 10% 费用，律师还讨论过 20% 的再发行费。

**「影响」** 对被盗加密资产的受害者而言，冻结只是第一步：Tether 称已返还 12.8 亿美元被冻结的 USDT，但受害者往往要等数年才能拿回资金，且需支付最高 20% 的费用；例如 2024 年 12 月，Tether 曾配合执法部门冻结并重新发行 325,060 USDT 至执法控制的钱包。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/11/27/tether-can-freeze-stolen-crypto-in-minutes-getting-it-back-can-take-years">Tether can freeze stolen crypto in minutes. Getting it back ...</a></li>
<li><a href="https://cryptonews.net/news/security/33816649/">Tether can freeze stolen crypto in minutes. Getting it back ...</a></li>
<li><a href="https://www.linkedin.com/pulse/from-investment-scam-tether-freeze-lessons-recent-fbi-mzgwf">From Investment Scam to Tether Freeze – Lessons from a Recent FBI...</a></li>
<li><a href="https://www.coindesk.com/business/2026/11/27/tether-can-freeze-stolen-crypto-in-minutes-getting-it-back-can-take-years">Tether freezes stolen USDT in minutes. But victims wait years and...</a></li>

</ul>
</details>

**标签**: `#Tether`, `#crypto regulation`, `#stablecoins`, `#asset recovery`, `#law enforcement`

---

<a id="item-finance-news-3"></a>
### [K33：AI 数学进展尚未证明比特币加密被破解](https://www.theblock.co/news/ecosystems/2026-11-27-ai-math-breakthroughs-revive-bitcoin-security-fears-but-practical-threat-remains-unproven-k33-447549) ⭐️ 6.0/10

K33 研究公司表示，近期人工智能领域的数学进展尚未证明比特币的加密算法已被攻破，但建议市场密切关注 AI 作为潜在的未来风险。

rss · The Block · 11月27日 14:24

**「背景」** 比特币的安全性依赖椭圆曲线密码学（如 secp256k1）和 SHA-256 哈希函数；K33 Research 表示，近期 AI 在数学上的突破尚未证明能破解这些算法，但建议业界更密切留意 AI 带来的潜在风险。

**标签**: `#Bitcoin`, `#Cryptography`, `#AI`, `#Security`, `#K33 Research`

---

<a id="item-finance-news-4"></a>
### [日本央行官员：稳定币需储备规则以维护货币单一性](https://www.theblock.co/news/regulation/2026-11-27-bank-of-japan-official-says-stablecoins-need-reserve-rules-to-preserve-singleness-of-money-447059) ⭐️ 6.0/10

日本央行官员警告称，稳定币和代币化存款需要储备金规则等保障措施，以防止金融体系碎片化，维护“货币单一性”原则。

rss · The Block · 11月27日 10:45

**「背景」** 日本央行执行董事 Kazushige Kamiyama 在讲话中表示，随着稳定币和代币化存款扩张，需通过储备金规则等保障维持“货币单一性”，即央行货币作为商业银行货币结算资产的核心地位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theblock.co/news/regulation/2026-11-27-bank-of-japan-official-says-stablecoins-need-reserve-rules-to-preserve-singleness-of-money-447059">Bank of Japan official says stablecoins need reserve rules to ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4442386-boj-stablecoin-reserve-rules-digital-money/">Bank of Japan calls for stablecoin reserve rules as digital ...</a></li>
<li><a href="https://financefeeds.com/bank-of-japan-official-stablecoin-reserve-rules/">Bank of Japan: Stablecoins Need Reserve Rules and BOJ Links</a></li>

</ul>
</details>

**标签**: `#stablecoin regulation`, `#Bank of Japan`, `#financial stability`, `#crypto regulation`, `#monetary policy`

---

<a id="item-finance-news-5"></a>
### [近 64 万 Medicare Advantage 参保人明年将失去药品保障](https://www.marketwatch.com/story/coming-next-year-medicare-advantage-plans-without-drug-coverage-for-almost-640-000-people-and-fewer-choices-for-the-rest-25242d69?mod=mw_rss_topstories) ⭐️ 6.0/10

据 MarketWatch 报道，明年将有近 64 万名 Medicare Advantage（联邦医疗保险优势计划）参保人失去处方药保障，因为部分保险公司将停止提供包含药品福利的“一站式”计划；其余参保人可选择的计划数量也将减少。

rss · MarketWatch · 11月27日 19:55

**「背景」** Medicare Advantage（也称 Medicare Part C）是由私营保险公司提供的、替代传统 Medicare 的保险方案，许多计划把处方药保障和牙科、视力等额外福利打包在一起。此次变化意味着这些计划将不再包含处方药保障，受影响者可能需要另行购买 Part D 或其他药物保险。

**「影响」** 据 MarketWatch 报道，受影响的是约 64 万名 Medicare Advantage 参保人，他们明年将失去处方药保障，需自行寻找替代方案，可能面临更高费用或更少选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://financebuzz.com/medicare-part-d-and-advantage-changes-7">4 Changes to Both Medicare Part D and Medicare Advantage Taking...</a></li>

</ul>
</details>

**标签**: `#Medicare Advantage`, `#healthcare`, `#insurance`, `#drug coverage`, `#seniors`

---

<a id="item-finance-news-6"></a>
### [标普 500 指数进入回调，历史数据显示未必演变为熊市或衰退](https://www.cnbc.com/2026/11/27/the-sp-500-is-in-a-correction-bear-markets-and-recessions-dont-always-follow.html) ⭐️ 5.0/10

11 月的抛售已将标普 500 指数推入回调区间，即较近期高点下跌至少 10%。历史数据显示，回调并不总是演变为熊市（通常指下跌 20%或以上）或经济衰退。

rss · CNBC Finance · 11月27日 13:21

**「背景」** 此前一周，AI 类股遭大规模抛售，纳斯达克年内涨幅尽失，道指和标普 500 指数已跌入回调区间。历史数据显示，过去 10 年标普 500 出现 8 次回调，其中一些虽短暂，但随后数月表现不佳，例如 2015 年 8 月跌幅超过 10%。

**「影响」** 持有标普 500 指数基金或相关股票的投资者将直接感受到净值波动，因为该指数已从近期高点下跌至少 10%，进入技术性修正区间；但历史数据显示，修正并不必然演变为熊市或经济衰退。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.foxbusiness.com/markets/wall-street-stages-major-comeback-thanksgiving-shortened-trading-week">Wall Street rebounds, and S &amp; P 500 logs largest weekly... | Fox Business</a></li>
<li><a href="https://finance.yahoo.com/news/investors-breathe-easy-now-p-084800158.html">Can Investors Breathe Easy Now That the S &amp; P 500 Correction Seems...</a></li>
<li><a href="https://www.nytimes.com/article/stock-market-correction.html">What Is a Stock Market Correction ? - The New York Times</a></li>

</ul>
</details>

**标签**: `#S&amp;P 500`, `#market correction`, `#stock market`, `#bear market`, `#recession`

---

<a id="item-finance-news-7"></a>
### [Kalshi 转向小企业预测市场](https://www.coindesk.com/business/2026/11/27/kalshi-turns-to-small-businesses-as-legal-battles-threaten-forecasts-on-sports) ⭐️ 5.0/10

Kalshi 正将业务重心转向小企业预测市场，原因是针对其体育预测业务的法律诉讼威胁到该业务运营。

rss · CoinDesk · 11月27日 13:19

**「背景」** Kalshi 是一家总部位于纽约的预测市场平台，2021 年 7 月上线，其业务高度依赖体育博彩——2025 年体育博彩占网站活动逾 90%、占收入 89%。该平台正面临法律挑战：新泽西州等 34 个州认为其赛事合约属于无牌体育博彩而非联邦商品合约，这威胁到其核心业务，促使其转向小企业预测市场。

**「影响」** 小型企业可通过 Kalshi 的预测市场合约对冲关税、极端天气等经营风险；据 Kalshi 称，已有数百家小企业使用该平台。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kalshi">Kalshi - Wikipedia</a></li>
<li><a href="https://www.linkedin.com/posts/igamingtoday_kalshi-legal-battle-in-new-jersey-heats-up-activity-7341156668086390784-Hq84">Kalshi legal battle in New Jersey heats up as 34 states unite against...</a></li>
<li><a href="https://finance.yahoo.com/small-business/articles/kalshi-targets-small-businesses-prediction-155600246.html?fr=sycsrp_catchall">Kalshi Targets Small Businesses With Prediction Markets in ...</a></li>
<li><a href="https://www.cbsnews.com/news/kalshi-small-business-hedge-financial-risk/">Small businesses roll the dice on Kalshi to manage their risks</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#Kalshi`, `#regulation`, `#sports betting`, `#business strategy`

---

<a id="item-finance-news-8"></a>
### [富兰克林坦伯顿将 HYPE 纳入加密指数 ETF](https://cointelegraph.com/news/franklin-templeton-hype-crypto-index-etf?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

富兰克林坦伯顿（Franklin Templeton）将 Hyperliquid 的原生代币 HYPE 纳入其加密指数 ETF，据 Cointelegraph 报道。目前美国现货投资产品追踪 HYPE 的资产管理规模达 2.665 亿美元。

rss · Cointelegraph · 11月27日 21:15

**「背景」** 富兰克林坦伯顿的加密指数 ETF（代码 EZPZ）将于 2026 年 12 月 1 日纳入 Hyperliquid 的原生代币 HYPE，该决定依据 11 月 25 日提交给美国证券交易委员会的文件。此前，美国现货 HYPE 产品在 11 月录得约 3900 万美元资金流出，为 5 月以来最大单月流出。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cryptobriefing:0b2bb198d094b:0-franklin-templeton-adds-hyperliquid-s-hype-token-to-its-crypto-index-etf/">Franklin Templeton adds Hyperliquid&#x27;s HYPE token to its crypto ...</a></li>
<li><a href="https://en.coinotag.com/hyperliquid-hype-rallies-8-percent-franklin-templeton-etf-inclusion">Hyperliquid ( HYPE ) Rallies 8% as Franklin Templeton ETF Adds Token</a></li>

</ul>
</details>

**标签**: `#crypto`, `#ETF`, `#Franklin Templeton`, `#Hyperliquid`, `#institutional adoption`

---

<a id="item-finance-news-9"></a>
### [70 亿美元比特币期权到期，交易者对冲进一步下跌](https://decrypt.co/384154/7-billion-bitcoin-options-just-expired-what-it-means) ⭐️ 5.0/10

比特币本月最大规模的期权到期，名义价值达 70 亿美元，交易者正寻求对冲进一步损失，部分人押注年底前可能跌至 4 万美元。

rss · Decrypt News · 11月27日 18:16

**「背景」** 比特币期权每月到期属常规市场事件；本次 11 月 27 日到期的约 70 亿美元合约为当月最大，且到期前交易者已转向看跌保护，部分以年底前跌至 4 万美元作为对冲目标。

**「影响」** 对加密货币交易者而言，这一大规模期权到期意味着对冲仓位需调整，可能加大短期价格波动；部分交易者已押注年底前跌至 4 万美元，显示市场看空情绪升温。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.bit2me.com/en/Bitcoin-options-expiration-November/">Bitcoin options expiring: almost $7.000 billion at stake</a></li>
<li><a href="https://www.coindesk.com/markets/2026/11/26/usd7-billion-of-bitcoin-options-expire-friday-and-the-biggest-bets-look-starkly-different-from-october">Bitcoin (BTC) news: $7 billion of bitcoin options expire Friday</a></li>

</ul>
</details>

**标签**: `#Bitcoin`, `#options expiry`, `#crypto derivatives`, `#market sentiment`, `#hedging`

---

<a id="item-finance-news-10"></a>
### [比特币巨鲸逆势增持，打破第四季度抛售惯例](https://cointelegraph.com/markets/bitcoin-whales-pile-btc-despite-shrinking-profit-cushion?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

CryptoQuant 数据显示，比特币巨鲸在近期市场低迷中逆势增持，打破了历史上第四季度通常抛售的惯例。

rss · Cointelegraph · 11月27日 19:23

**「背景」** CryptoQuant 数据显示，持有 1000 至 10000 枚 BTC 的鲸鱼地址在 2026 年第四季度已增持 121,117 枚 BTC，而此前九个第四季度中有七个出现减持，2025 年第四季度曾减持 202,981 枚 BTC；同期 BTC 价格下跌约 30%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptoquant.com/insights/research/6b09826595404f64aada3190-27-November-2026-Q4-Whale-Playbook-Accumulating-Supported-By-CoinRabbit">[27 November 2026] Q4 Whale Playbook: Accumulating ...</a></li>
<li><a href="https://crypto.news/bitcoin-whale-addresses-add-121117-btc-q4-2026/">Bitcoin whale addresses add 121,117 BTC as price falls 29.5%</a></li>

</ul>
</details>

**标签**: `#Bitcoin`, `#whales`, `#market analysis`, `#CryptoQuant`, `#accumulation`

---

<a id="item-finance-news-11"></a>
### [CryptoQuant：比特币回升依赖 USDT 供应增长；K33 评估 AI 安全威胁](https://www.theblock.co/newsletters/the-daily/2026-11-27-bitcoin-recovery-usdt-supply-ai-threat-bitcoin-more-crypto-news-447571) ⭐️ 4.0/10

CryptoQuant 表示，比特币价格回升需要 USDT（一种与美元挂钩的稳定币）供应量增长；K33 则评估认为，人工智能对比特币网络安全的威胁正在上升。

rss · The Block · 11月28日 04:11

**「背景」** CryptoQuant 指出，2024–2025 年比特币上涨期间，USDT（Tether 发行的稳定币）市值曾在 60 天周期内多次增长数十亿美元，而近期 USDT 供应收缩（部分反映资金转向波场网络），因此比特币回升需流动性恢复；K33 则表示，AI 辅助数学突破虽重燃对比特币密码学安全的担忧，但尚无证据表明网络已被攻破，实际威胁仍未证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptoquant.com/insights/quicktake/6ad79af6444bbe21a1eb192b-USDT-Loses-Nearly-1-Billion-as-Bitcoins-Recovery-Faces-a-Test">USDT Loses Nearly $1 Billion as Bitcoin ’s Recovery ... | CryptoQuant</a></li>
<li><a href="https://happycoin.news/en/bitcoin-price-usdt-supply-correlation/">CryptoQuant : Bitcoin &#x27;s growth depends on an increase in USDT ...</a></li>
<li><a href="https://ru.coinalertnews.com/news/2026/11/27/tether-usdt-drop-bitcoin-recovery">CryptoQuant : резкое сокращение предложения USDT на $8,1 млрд...</a></li>
<li><a href="https://www.theblock.co/news/ecosystems/2026-11-27-ai-math-breakthroughs-revive-bitcoin-security-fears-but-practical-threat-remains-unproven-k33-447549">AI math breakthroughs revive Bitcoin security fears, but ...</a></li>
<li><a href="https://www.gate.com/news/detail/k33-report-ai-mathematical-advances-have-not-broken-bitcoin-security-25914949">K33 Report: AI Mathematical Advances Have Not Broken Bitcoin ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4445077-ai-math-crypto-security-bitcoin-threat/">K33 says AI-driven math advances revive crypto security ...</a></li>

</ul>
</details>

**标签**: `#Bitcoin`, `#cryptocurrency`, `#market analysis`, `#stablecoin`, `#security`

---

<a id="item-finance-news-12"></a>
### [泰达购入比特鹿约 1000 万美元股票](https://www.theblock.co/news/business/2026-11-27-tether-buys-10-million-of-bitdeer-shares-as-stock-hovers-near-all-time-low-447554) ⭐️ 4.0/10

泰达（Tether）本周早些时候斥资约 1000 万美元，购入了比特鹿（Bitdeer）372 万股 A 类普通股，而该比特币矿企的股价正接近历史低点。

rss · The Block · 11月27日 15:00

**「背景」** Bitdeer 是一家总部位于新加坡的加密货币挖矿和人工智能云基础设施公司，在纳斯达克上市，股票代码为 BTDR。Tether 是发行 USDT 稳定币的公司。

**「影响」** 对 Bitdeer 股东而言，Tether 此次增持后持股比例升至约 18%，成为公司重要股东，改变了股权结构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bitdeer">Bitdeer - Wikipedia</a></li>
<li><a href="https://happycoin.news/en/tether-uvelichila-dolyu-v-majnere-bitdeer-do-18/">Tether bought $ 10 million worth of Bitdeer shares , bringing its stake...</a></li>

</ul>
</details>

**标签**: `#Tether`, `#Bitdeer`, `#Bitcoin mining`, `#stablecoin`, `#equity investment`

---

<a id="item-finance-news-13"></a>
### [Kalshi 称约 500 家小企业用预测市场对冲关税和天气风险](https://decrypt.co/384118/kalshi-courts-small-businesses-with-microinsurance-as-state-crackdowns-bite) ⭐️ 4.0/10

Kalshi 表示，约 500 家小企业已使用其预测市场来对冲关税和恶劣天气等风险；与此同时，州级法律挑战正对其体育市场业务造成压力。

rss · Decrypt News · 11月27日 11:19

**「背景」** Kalshi 等预测市场公司正与康涅狄格、密歇根、华盛顿等多个州就监管权打官司，联邦政府也已起诉三个州，这些案件可能决定谁真正有权监管 Kalshi 和 Polymarket。

<details><summary>参考链接</summary>
<ul>
<li>As hoops betting spikes, it&#x27;s states vs. prediction markets - NPR</li>
<li>Feds sue three states over prediction market crackdowns</li>

</ul>
</details>

**标签**: `#Kalshi`, `#prediction markets`, `#microinsurance`, `#small business`, `#regulation`

---

<a id="item-finance-news-14"></a>
### [以太坊定于 12 月 15 日进行延迟的 Glamsterdam 测试网升级](https://decrypt.co/384104/ethereum-sets-december-15-date-for-delayed-glamsterdam-testnet-upgrade) ⭐️ 4.0/10

以太坊核心开发者已将延迟的 Glamsterdam 测试网升级定于 12 月 15 日进行，其中包括 10 月因安全问题被叫停的争议性 gas 变更，且这些变更将原样保留。

rss · Decrypt News · 11月27日 10:15

**「背景」** 原定 10 月 26 日进行的 Glamsterdam 升级因安全公司 ChainSecurity 警告部分智能合约可能受影响而推迟，开发者随后审查了相关项目并调整了升级规范。此次定于 12 月 15 日启动的 Hoodi 测试网分叉保留了争议的 EIP-8037（以太坊改进提案，涉及 gas 记账系统变更），但尚未在主网实施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tangem.com/en/news/security/48804-ethereum-delays-glamsterdam-upgrade-on-security-concerns/">Ethereum delays Glamsterdam upgrade on security concerns</a></li>
<li><a href="https://www.cryptotimes.io/2026/10/23/ethereum-delays-oct-26-glamsterdam-hoodi-upgrade-over-security-risks/">Ethereum Delays Oct 26 Glamsterdam Hoodi Upgrade Over ...</a></li>

</ul>
</details>

**标签**: `#Ethereum`, `#cryptocurrency`, `#blockchain`, `#testnet`, `#network upgrade`

---

<a id="item-finance-news-15"></a>
### [高端降临节日历销量激增，但缺乏具体数据](https://www.marketwatch.com/story/12-days-of-sardines-and-croc-charms-are-advent-calendars-getting-out-of-control-81f24548?mod=mw_rss_topstories) ⭐️ 4.0/10

MarketWatch 报道称，售价可达数百美元的高端降临节日历近期销量激增，但报道未提供具体销售数据或市场背景。

rss · MarketWatch · 11月27日 17:04

**「背景」** 将临期日历（Advent calendar）原是圣诞节前每天拆开一份小礼物的倒计时日历，如今奢侈品牌版本售价可达数百美元，例如 Bonne Maman 2026 年版内含 24 小罐果酱、焦糖和巧克力酱，因走红而罕见打折。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://shopping.yahoo.com/gift-ideas/article/bonne-mamans-viral-advent-calendar-is-on-rare-sale-right-now--snag-it-while-its-still-in-stock-143401040.html">Bonne Maman&#x27;s viral Advent calendar is on rare sale right now...</a></li>

</ul>
</details>

**标签**: `#consumer spending`, `#retail`, `#luxury goods`, `#holiday trends`

---