---
layout: default
title: "Horizon Summary: 2026-11-28 (EN)"
date: 2026-11-28
lang: en
---

> From 81 items, 26 important content pieces were selected

---

**Technology News**
1. [Unkernel: Real Linux kernel compiled to WebAssembly](#item-tech-news-1) ⭐️ 8.0/10
2. [Netflix treats GPU reliability as a distributed systems problem](#item-tech-news-2) ⭐️ 8.0/10
3. [Rayshader 1.0: Major Release for R 3D Visualization](#item-tech-news-3) ⭐️ 7.0/10
4. [Google updates SRE book after ten years with AI-era content](#item-tech-news-4) ⭐️ 7.0/10
5. [Implementing Durable Workflows in PostgreSQL Without External Orchestrator](#item-tech-news-5) ⭐️ 7.0/10
6. [Hidden Apple thread constraint traced as cause of elusive iOS crash](#item-tech-news-6) ⭐️ 7.0/10
7. [InfoQ interview on 2027 tech trends lacks accessible details](#item-tech-news-7) ⭐️ 6.0/10
8. [JioHotstar evaluation: file search remains competitive for AI coding agents](#item-tech-news-8) ⭐️ 6.0/10
9. [Nerve-connected prosthetic hand lets trial participant feel and move](#item-tech-news-9) ⭐️ 6.0/10
10. [Bouncemarket: live prediction market game for a bouncing ball](#item-tech-news-10) ⭐️ 5.0/10
11. [datasette-charts 0.4a0 improves plugin hook, adds docs site](#item-tech-news-11) ⭐️ 5.0/10

**Financial News**
1. [Brazil&\#x27;s stock exchange and banks to launch real-pegged stablecoin](#item-finance-news-1) ⭐️ 6.0/10
2. [Tether Freezes Stolen Crypto in Minutes, Recovery Takes Years](#item-finance-news-2) ⭐️ 6.0/10
3. [K33: AI math advances haven&\#x27;t broken Bitcoin&\#x27;s cryptography](#item-finance-news-3) ⭐️ 6.0/10
4. [Bank of Japan official urges reserve rules for stablecoins](#item-finance-news-4) ⭐️ 6.0/10
5. [Medicare Advantage plans to drop drug coverage for nearly 640,000 enrollees](#item-finance-news-5) ⭐️ 6.0/10
6. [S&amp;P 500 enters correction after November sell-off](#item-finance-news-6) ⭐️ 5.0/10
7. [Kalshi shifts to small business markets as sports legal battles loom](#item-finance-news-7) ⭐️ 5.0/10
8. [Franklin Templeton adds HYPE token to crypto index ETF](#item-finance-news-8) ⭐️ 5.0/10
9. [Bitcoin&\#x27;s Largest Monthly Options Expiry Hits $7 Billion](#item-finance-news-9) ⭐️ 5.0/10
10. [Bitcoin whales accumulate despite market downturn](#item-finance-news-10) ⭐️ 4.0/10
11. [CryptoQuant: Bitcoin recovery needs USDT supply growth; K33: AI security threat](#item-finance-news-11) ⭐️ 4.0/10
12. [Tether buys $10 million of Bitdeer shares](#item-finance-news-12) ⭐️ 4.0/10
13. [Kalshi Says About 500 Small Businesses Used Its Markets to Hedge Tariff and Weather Risks](#item-finance-news-13) ⭐️ 4.0/10
14. [Ethereum Schedules Glamsterdam Testnet Upgrade for December 15](#item-finance-news-14) ⭐️ 4.0/10
15. [Luxury Advent calendars see sales spike](#item-finance-news-15) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Unkernel: Real Linux kernel compiled to WebAssembly](https://unkernel.dev/) ⭐️ 8.0/10

Unkernel, a new project, compiles a real Linux kernel to WebAssembly, enabling unmodified Linux binaries to run in browsers and other WASM environments. The project is available at unkernel.dev and demonstrates deep systems engineering, realizing a capability predicted in 2014 but only now achieved. It is a significant technical achievement, though not yet a proven industry-changing paradigm shift.

hackernews · nreece · Nov 28, 03:19 · [Discussion](https://news.ycombinator.com/item?id=50674218)

**「Background」** WebAssembly has been explored as a portable target for running Linux binaries in browsers, and a November 2025 Phoronix report described a direct Linux kernel port to wasm that required no emulation. Unkernel builds on this line of work by compiling a real Linux kernel to WebAssembly, allowing unmodified Linux binaries to run in browsers and other WASM environments.

**「Impact」** A developer reports building unlab on top of Unkernel, citing fast startup and strong Wayland compositor performance, suggesting the kernel-in-WASM approach is practical for browser-based Linux workloads.

**「Community Discussion」** One commenter \(daugasauron\) argues that POSIX runtimes for WASM still have advantages for small specialized agent sandboxes, likening them to &\#x27;docker in the browser,&\#x27; and notes that most workloads don&\#x27;t need 90% of the Linux kernel. Another commenter \(red\_hare\) notes the approach was predicted in Gary Bernhardt&\#x27;s 2014 PyCon talk.

<details><summary>References</summary>
<ul>
<li>Linux comes to the browser: the kernel runs in WebAssembly</li>
<li>Linux Kernel Ported To WebAssembly - Demo Lets You Run It ... - Phoronix</li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux kernel`, `#browser`, `#systems`, `#virtualization`

---

<a id="item-tech-news-2"></a>
### [Netflix treats GPU reliability as a distributed systems problem](https://www.infoq.cn/article/PdhfyXFhNVWNK5055l2H?utm_source=rss&amp;utm_medium=article) ⭐️ 8.0/10

Netflix is reframing GPU reliability as a distributed systems problem, designing fault-tolerant infrastructure that treats hardware failures as a software design challenge rather than a hardware procurement issue. The approach applies distributed systems principles—fault tolerance, checkpointing, and redundancy—to GPU-heavy AI workloads so that individual GPU failures are handled gracefully. This shift has direct implications for software engineers and AI infrastructure practitioners building large-scale GPU clusters.

rss · InfoQ 人工智能 · Nov 28, 10:00

**「Background」** In large-scale AI training, fault tolerance is already a core architectural requirement, and systematic checkpointing is the principal technique for achieving resilience against hardware failures. Research on fault-tolerant checkpointing for sparse mixture-of-experts models extends this approach to specialized architectures, while checkpointing itself creates significant storage bottlenecks that infrastructure must account for.

**「Impact」** Engineers building GPU-heavy AI infrastructure should design for failure at the software layer—using checkpointing and redundancy—rather than relying on hardware reliability alone, since Netflix&\#x27;s approach demonstrates that graceful degradation is achievable in practice.

<details><summary>References</summary>
<ul>
<li><a href="https://apxml.com/courses/advanced-ai-infrastructure-design-optimization/chapter-2-engineering-distributed-model-training/fault-tolerance-checkpointing">Fault Tolerance and Checkpointing in Training</a></li>
<li><a href="https://arxiv.org/pdf/2408.04307">MoC- System : Efficient Fault Tolerance for Sparse Mixture-of-Experts...</a></li>
<li><a href="https://www.cudocompute.com/blog/storage-requirements-for-ai-clusters">How checkpointing impacts AI infrastructure storage requirements...</a></li>

</ul>
</details>

**Tags**: `#distributed-systems`, `#GPU`, `#reliability`, `#fault-tolerance`, `#AI-infrastructure`

---

<a id="item-tech-news-3"></a>
### [Rayshader 1.0: Major Release for R 3D Visualization](https://www.tylermw.com/posts/rayverse/rayshader-1-0-exit-the-matrix.html) ⭐️ 7.0/10

Rayshader 1.0, the R package for 3D data visualization, has been released as a major version update. The release introduces new features and improvements for rendering 3D visualizations from elevation data and other geospatial sources. The package is available for R users, with the release blog post detailing the technical changes. The update represents a significant milestone for the package, which is widely used in the R ecosystem for 3D visualization.

hackernews · tylermw · Nov 27, 14:30 · [Discussion](https://news.ycombinator.com/item?id=50667371)

**「Background」** Rayshader is an R package for rendering 3D visualizations of elevation and spatial data. Before version 1.0, users had to manually transform spatial objects such as sf lines and polygons into an aligned matrix coordinate system before passing them to render functions. The 1.0 release changes this by caching the heightmap, extent, CRS, and zscale in the scene, so spatial lines and polygons can be passed directly to render\_\*\(\) functions and are automatically converted to the correct coordinate system.

**「Impact」** R users working with geospatial data and 3D visualization will benefit from the new features and improvements in Rayshader 1.0. The release demonstrates that R can be used for high-performance 3D rendering, countering common criticisms about the language&\#x27;s performance. Users should review the release notes to understand the specific changes and any potential compatibility considerations.

**「Community reaction」** Hacker News commenters expressed strong appreciation for the release, with one noting the &\#x27;clearly so much love went into this&\#x27; and another praising the package as &\#x27;impressive&\#x27; despite limited familiarity with R. One commenter mentioned a broken bibliography video on iPad, and another shared a related project using similar geospatial data pipelines. The comments reflect positive reception but do not establish consensus on specific technical details.

<details><summary>References</summary>
<ul>
<li><a href="https://www.yolcy.com/article/rayshader-10-exit-the-matrix">RayShader 1.0: Exit the Matrix with Stunning Cartographic ...</a></li>
<li><a href="https://daily.dev/posts/rayshader-1-0-exit-the-matrix-mj4jywhaw">Rayshader 1.0: Exit the Matrix - daily.dev</a></li>

</ul>
</details>

**Tags**: `#R`, `#data visualization`, `#3D rendering`, `#geospatial`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Google updates SRE book after ten years with AI-era content](https://www.infoq.cn/article/vD2gdB9ER7QgjD0W5wds?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

Google has updated its foundational Site Reliability Engineering book, ten years after the original edition appeared. The new edition addresses the AI era, adding content on how AI systems and AI-assisted operations affect reliability engineering. The update is aimed at SRE practitioners and DevOps teams who rely on the book as a reference for operating large-scale services.

rss · InfoQ 人工智能 · Nov 28, 11:00

**「Context: The original SRE book and the AI-era shift in reliability」** Google&\#x27;s original Site Reliability Engineering book, published in 2016, became a foundational text for the discipline. The 2026 update arrives as the AI era is redefining what reliability means: LogicMonitor&\#x27;s SRE Report 2026 found that reliability is no longer proven by uptime alone, and practitioners are increasingly focused on reliability engineering for production-ready AI systems.

**「Impact on SRE teams」** SRE teams that rely on the original edition as a reference should expect to update their operational playbooks: Google&\#x27;s rewritten edition explicitly covers AI&\#x27;s impact on reliability and agentic AI operations, reflecting a decade of evolved practices.

<details><summary>References</summary>
<ul>
<li>The SRE Report 2026: Reliability Is Being Redefined | APMdigest</li>
<li>Google site reliability engineering second edition 2026 priorities</li>
<li><a href="https://sre.google/resources/">Google SRE: Digital Library, Books and Resources Hub</a></li>
<li><a href="https://cloud.google.com/blog/products/devops-sre/how-google-sre-is-using-agentic-ai-to-improve-operations">How Google SRE is using agentic AI to improve operations ...</a></li>

</ul>
</details>

**Tags**: `#SRE`, `#Google`, `#AI`, `#site reliability engineering`, `#DevOps`

---

<a id="item-tech-news-5"></a>
### [Implementing Durable Workflows in PostgreSQL Without External Orchestrator](https://www.infoq.cn/article/ASHxIY37Q9IFf52OWmo3?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

This technical article, published by InfoQ on November 27, 2026, explains how to implement durable workflows directly in PostgreSQL, avoiding the need for a separate orchestration service. The approach is relevant to backend engineers and architects who want to reduce infrastructure complexity by using the database as the workflow state store. The article is a technical explanation rather than a product release, so specific implementation details and performance claims are not independently verified.

rss · InfoQ 人工智能 · Nov 27, 10:00

**「Background」** Durable workflow execution traditionally relies on an external orchestration service such as Temporal, Airflow, or Step Functions to coordinate steps, retries, and state. Postgres-native durable execution libraries like DBOS and Microsoft&\#x27;s pg\_durable instead keep workflow state and checkpoints inside the database itself, removing the need for a separate orchestrator.

<details><summary>References</summary>
<ul>
<li><a href="https://clickhouse.com/blog/dbos-clickhouse-managed-postgres-durable-workflows">Durable and auditable workflows with DBOS and... | ClickHouse</a></li>
<li><a href="https://github.com/microsoft/pg_durable">GitHub - microsoft/pg_ durable : PostgreSQL in-database durable ...</a></li>
<li><a href="https://sesamedisk.com/microsoft-open-sources-pg-durable-postgresql/">Microsoft open sources pg_ durable - Sesame Disk</a></li>

</ul>
</details>

**Tags**: `#PostgreSQL`, `#workflow orchestration`, `#database`, `#backend architecture`, `#distributed systems`

---

<a id="item-tech-news-6"></a>
### [Hidden Apple thread constraint traced as cause of elusive iOS crash](https://www.infoq.cn/article/dgyrhBUSBtDo85O5cXiU?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

An iOS app crash that could not be reproduced was traced to a hidden Apple thread constraint, according to an InfoQ investigation published on November 27, 2026. The debugging process spanned nearly 10 versions before the root cause was identified. The case highlights that non-reproducible crashes in iOS apps may stem from concurrency constraints rather than code logic, and that standard reproduction attempts can fail to surface them.

rss · InfoQ 人工智能 · Nov 27, 10:00

**「Background」** The article&\#x27;s hard-to-reproduce iOS crash is tied to a hidden Apple thread constraint, a class of issue where Auto Layout constraints are resolved before the view hierarchy is assembled. Developers can catch this condition by setting a breakpoint on \`-\[UIView\(UIConstraintBasedLayout\) \_viewHierarchyUnpreparedForConstraint:\]\`, which is a standard debugging entry point for constraint-resolution crashes.

**「Impact」** For iOS developers, the case suggests that when a crash cannot be reproduced through normal testing, hidden thread constraints should be considered as a potential cause, since the investigation found the issue only after testing nearly 10 versions.

<details><summary>References</summary>
<ul>
<li><a href="https://stackoverflow.com/questions/32743403/app-crashing-sometimes-when-transitioning-between-views-how-to-debug-constraint">ios - App crashing sometimes when transitioning... - Stack Overflow</a></li>

</ul>
</details>

**Tags**: `#iOS`, `#threading`, `#debugging`, `#concurrency`, `#Apple`

---

<a id="item-tech-news-7"></a>
### [InfoQ interview on 2027 tech trends lacks accessible details](https://www.infoq.cn/article/FBXHYmfe2kQm7gTAu4yK?utm_source=rss&amp;utm_medium=article) ⭐️ 6.0/10

An InfoQ interview with Werner about 2027 technology trends was published on 2026-11-28, authored by 王一鹏. The supplied RSS item contains only a link to the full article and no article body, so the specific predictions, technical details, and any concrete changes cannot be verified from the source. Readers should consult the original article for the actual claims and any supporting evidence.

rss · InfoQ 人工智能 · Nov 28, 12:07

**「Background」** The InfoQ interview follows Amazon CTO Werner Vogels&\#x27; recently published 2027 predictions, which include AI agents that test software, self-protecting software, and non-invasive brain interfaces. Vogels&\#x27; annual predictions provide the framework for the interview&\#x27;s discussion of 2027 technology trends.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/werner-vogels-tech-predictions-2027">Amazon CTO Werner Vogels’ tech predictions for 2027</a></li>
<li><a href="https://gadgetsnow.indiatimes.com/tech-news/werner-vogels-2027-predictions-neuron-chips-to-mind-reading/articleshow/136222008.cms">Werner Vogels’ 2027 Predictions: Neuron Chips To Mind Reading</a></li>

</ul>
</details>

**Tags**: `#technology trends`, `#interview`, `#software engineering`, `#AI`, `#future predictions`

---

<a id="item-tech-news-8"></a>
### [JioHotstar evaluation: file search remains competitive for AI coding agents](https://www.infoq.cn/article/Ql4GGMIEqA3bI2W2lh7h?utm_source=rss&amp;utm_medium=article) ⭐️ 6.0/10

JioHotstar&\#x27;s evaluation of six knowledge-base approaches for AI coding agents reports that file search remains a competitive retrieval method, while adding a knowledge base may increase token consumption. The source provides only the article headline and link, so the specific methodology, metrics, and results are not available.

rss · InfoQ 人工智能 · Nov 27, 15:00

**「Background」** AI coding agents traditionally locate relevant code by searching files directly, while knowledge-base systems index repository content and retrieve snippets to improve context. The trade-off is token efficiency: indexing and retrieval add context that consumes model tokens, so a simpler file-search baseline can remain competitive.

**「Impact」** Developers choosing a retrieval strategy for AI coding agents should not assume that semantic retrieval or RAG will cut token costs: JioHotstar&\#x27;s comparison of six approaches found that structured search suits clear tasks and semantic retrieval helps with ambiguity, but neither guarantees better accuracy or lower token consumption, leaving plain file search competitive.

<details><summary>References</summary>
<ul>
<li><a href="https://cctest.ai/en/articles/more-retrieval-can-cost-more-tokens-jiohotstar-tests-six-coding-agent-approaches">Coding-Agent Retrieval: Why File Search Still Competes - CCTest</a></li>

</ul>
</details>

**Tags**: `#AI编码智能体`, `#知识库`, `#Token效率`, `#文件搜索`, `#评测`

---

<a id="item-tech-news-9"></a>
### [Nerve-connected prosthetic hand lets trial participant feel and move](https://www.technologyreview.com/2026/11/27/1149946/cutting-edge-prosthetics-allow-researchers-to-probe-the-human-mind/) ⭐️ 6.0/10

Avi Davidson, a trauma therapist and the ninth participant in a University of Utah clinical trial, is the first to take home a prosthetic hand that connects directly to nerves in his arm, allowing him to move and feel with it. The device requires implanted electrodes and external wires, and Davidson has fitted hundreds of hours of lab training around his job. He will keep the device until at least late January 2027, possibly longer, but will eventually need surgery to remove the electrodes and will not keep the prosthetic long term. The trial aims to test how the technology performs in real-world settings, though researchers do not yet know how it might affect his brain or how long it will last in the body.

rss · AI News \(MIT Tech Review\) · Nov 27, 10:00

**「Background」** Standard prosthetics are controlled by residual muscle movement and provide no sensation. This trial tests a bionic hand that interfaces directly with arm nerves, enabling both movement and sensory feedback, and is being evaluated outside the lab for the first time.

**「Impact」** Davidson&\#x27;s independent home use—drinking from a cup and writing—demonstrates the device can support daily tasks, but he also reports that the prosthetic wrist feels sore and stiff after overuse, a sensation relieved by stretching that researchers cannot yet explain.

**Tags**: `#prosthetics`, `#neural interfaces`, `#bionic limbs`, `#clinical trial`, `#medical technology`

---

<a id="item-tech-news-10"></a>
### [Bouncemarket: live prediction market game for a bouncing ball](https://bouncemarket.minhanhday.com/) ⭐️ 5.0/10

Bouncemarket is a live prediction market game in which players bet on where a bouncing ball will land. The ball&\#x27;s entire drop is simulated server-side and streamed to clients via server-sent events with a small buffer, and every round is deterministic from its starting position so it can be replayed exactly. The game also includes AI traders that use a naive rule set and drop out of any round with more than five human players, leaving the market to real people. The project is available at bouncemarket.minhanhday.com.

hackernews · mday404 · Nov 27, 15:01 · [Discussion](https://news.ycombinator.com/item?id=50667726)

**「Context」** Prediction markets let participants trade on the outcome of a future event, and this project applies that mechanic to a physics simulation rather than a real-world event. The author notes that the ball&\#x27;s path is chaotic, so tiny variations in the starting position can change the final landing spot, which is what makes the market tradable.

**「Consequence」** For players, the practical consequence is that the market can be gamed: one commenter reports that buying both cheap share types and ignoring the ball is a surprisingly efficient strategy, and another notes that because anyone can instruct an AI model to play the game, it becomes a battle of bots. The author also flags a usability issue: odds can jump from 0.01 to 0.99 in about a tenth of a second, which makes betting difficult.

**「Community discussion」** Commenters highlight both the game&\#x27;s appeal and its exploitable mechanics. One argues the drop should be slower so players have time to bet, while another reports that buying both kinds of shares cheaply wins regardless of the outcome. A third notes that the only hidden variable is the fractional part of the ball&\#x27;s starting position, which is revealed gradually by the chaotic path, and that a frontier model could build an exact solver for it.

**Tags**: `#prediction market`, `#simulation`, `#game`, `#server-sent events`, `#AI agents`

---

<a id="item-tech-news-11"></a>
### [datasette-charts 0.4a0 improves plugin hook, adds docs site](https://simonwillison.net/2026/Nov/27/datasette-charts/) ⭐️ 5.0/10

datasette-charts 0.4a0, released on 27 November 2026, revises the plugin hook for defining custom chart types after an experimental plugin built with Claude Opus 5.5 exposed friction points in the design. The release also adds a documentation website at charts.datasette.io with a plugin-author tutorial and an interactive gallery of core charts and annotations, each linking to a demo on Datasette Lite. The changes are aimed at plugin authors who want to extend the charting plugin, though the version remains an alpha.

rss · Simon Willison · Nov 27, 23:57

**「Background」** datasette-charts is a Datasette plugin for rendering charts from SQL query results. It exposes a plugin hook that lets other plugins define new chart types; this alpha release refines that hook after the author tested it with an experimental plugin built by Claude Opus 5.5.

**「Impact」** For plugin authors, the revised hook reduces friction when defining custom chart types, and the new documentation site provides a step-by-step tutorial and interactive gallery, lowering the barrier to creating and testing new chart plugins.

**Tags**: `#datasette`, `#plugin`, `#charts`, `#developer-tools`, `#open-source`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Brazil&\#x27;s stock exchange and banks to launch real-pegged stablecoin](https://www.coindesk.com/business/2026/11/27/brazil-s-stock-exchange-teams-up-with-major-banks-to-launch-real-pegged-stablecoin) ⭐️ 6.0/10

Brazil&\#x27;s stock exchange and major banks are launching a stablecoin pegged to the Brazilian real, a notable step for the country&\#x27;s digital asset market, according to a CoinDesk report.

rss · CoinDesk · Nov 27, 10:51

**「Background」** B3, the operator of Brazil&\#x27;s stock exchange, is developing Open BRL with six financial institutions—Bradesco, BTG Pactual, Itaú Unibanco, Safra, Santander and XP—a stablecoin pegged one-to-one to the Brazilian real, with launch planned for the first quarter of 2027. The token, to be issued by Banco B3, is intended for payments and digital-asset settlement.

**「Impact」** The Open BRL stablecoin, being developed by B3 and six banks including Itaú Unibanco and Santander, targets institutional settlement of tokenized securities—a market estimated at R$800 million—rather than consumer payments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/11/27/brazil-s-stock-exchange-teams-up-with-major-banks-to-launch-real-pegged-stablecoin">Brazil’s stock exchange teams up with major banks to launch ...</a></li>
<li><a href="https://crypto.news/brazil-b3-banks-open-brl-stablecoin-launch/">Brazil’s stock exchange B3 partners with six financial firms ...</a></li>
<li><a href="https://www.analyticsinsight.net/news/brazils-b3-six-banks-to-launch-real-pegged-stablecoin-in-2027">Brazil&#x27;s B3, Six Banks to Launch Real-Pegged Stablecoin in 2027</a></li>
<li><a href="https://valorinternational.globo.com/markets/news/2026/11/27/b3-and-banks-team-up-to-launch-real-backed-stablecoin.ghtml">B3 and banks team up to launch real-backed stablecoin</a></li>
<li><a href="https://www.ainvest.com/news/brazil-real-pegged-stablecoin-bet-settlement-crypto-2611/">Brazil&#x27;s New Real-Pegged Stablecoin Is a Bet on Settlement ...</a></li>

</ul>
</details>

**Tags**: `#Brazil`, `#stablecoin`, `#stock exchange`, `#banks`, `#digital currency`

---

<a id="item-finance-news-2"></a>
### [Tether Freezes Stolen Crypto in Minutes, Recovery Takes Years](https://www.coindesk.com/business/2026/11/27/tether-can-freeze-stolen-crypto-in-minutes-getting-it-back-can-take-years) ⭐️ 6.0/10

Tether can freeze stolen crypto within minutes, but recovering the funds can take years, according to a CoinDesk analysis of the stablecoin issuer&\#x27;s operational capabilities and the practical challenges of crypto asset recovery.

rss · CoinDesk · Nov 27, 10:00

**「Background」** Tether can freeze USDT on its blockchain within minutes, but returning it to victims requires a separate reissuance process that can take years and may involve fees of up to 20%, according to the company&\#x27;s published procedures and a BitOK study cited by CoinDesk.

**「Impact on victims」** For victims of crypto theft, the practical consequence is that even when Tether freezes stolen USDT within minutes, recovering funds can take years and cost up to 20% in fees, according to Tether&\#x27;s reported $1.28 billion in returned frozen USDT.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/11/27/tether-can-freeze-stolen-crypto-in-minutes-getting-it-back-can-take-years">Tether can freeze stolen crypto in minutes. Getting it back ...</a></li>
<li><a href="https://cryptonews.net/news/security/33816649/">Tether can freeze stolen crypto in minutes. Getting it back ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4441714-tether-usdt-freeze-recovery-study/">Tether freeze policy leaves stolen USDT tied up for years ...</a></li>
<li><a href="https://www.coindesk.com/business/2026/11/27/tether-can-freeze-stolen-crypto-in-minutes-getting-it-back-can-take-years">Tether freezes stolen USDT in minutes. But victims wait years and...</a></li>

</ul>
</details>

**Tags**: `#Tether`, `#crypto regulation`, `#stablecoins`, `#asset recovery`, `#law enforcement`

---

<a id="item-finance-news-3"></a>
### [K33: AI math advances haven&\#x27;t broken Bitcoin&\#x27;s cryptography](https://www.theblock.co/news/ecosystems/2026-11-27-ai-math-breakthroughs-revive-bitcoin-security-fears-but-practical-threat-remains-unproven-k33-447549) ⭐️ 6.0/10

K33 Research said recent AI mathematical advances have not demonstrated a compromise of Bitcoin&\#x27;s cryptography, but urged closer attention to AI as a potential future risk.

rss · The Block · Nov 27, 14:24

**「Background」** The concern stems from recent reports that AI systems, working with mathematicians, have begun solving long-standing mathematical problems that had stumped top experts for generations, raising questions about whether such capabilities could eventually be turned against the cryptographic assumptions underpinning Bitcoin.

<details><summary>References</summary>
<ul>
<li>Will Bitcoin inevitably go to zero? - Social Capital Research</li>

</ul>
</details>

**Tags**: `#Bitcoin`, `#Cryptography`, `#AI`, `#Security`, `#K33 Research`

---

<a id="item-finance-news-4"></a>
### [Bank of Japan official urges reserve rules for stablecoins](https://www.theblock.co/news/regulation/2026-11-27-bank-of-japan-official-says-stablecoins-need-reserve-rules-to-preserve-singleness-of-money-447059) ⭐️ 6.0/10

A Bank of Japan official said stablecoins and tokenized deposits need reserve requirements to preserve the &\#x27;singleness of money&\#x27; and prevent fragmentation across the financial system, according to a speech reported by The Block.

rss · The Block · Nov 27, 10:45

**「Background」** Bank of Japan Executive Director Kazushige Kamiyama said in a speech that &\#x27;the singleness of money should not be taken for granted&\#x27;—the principle that all money forms are interchangeable at par—arguing central bank money underpins it as the settlement asset for commercial bank money, and that stablecoins need reserve regulation and carefully designed links to central bank money to avoid fragmenting the financial system.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theblock.co/news/regulation/2026-11-27-bank-of-japan-official-says-stablecoins-need-reserve-rules-to-preserve-singleness-of-money-447059">Bank of Japan official says stablecoins need reserve rules to ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4442386-boj-stablecoin-reserve-rules-digital-money/">Bank of Japan calls for stablecoin reserve rules as digital ...</a></li>
<li><a href="https://financefeeds.com/bank-of-japan-official-stablecoin-reserve-rules/">Bank of Japan: Stablecoins Need Reserve Rules and BOJ Links</a></li>

</ul>
</details>

**Tags**: `#stablecoin regulation`, `#Bank of Japan`, `#financial stability`, `#crypto regulation`, `#monetary policy`

---

<a id="item-finance-news-5"></a>
### [Medicare Advantage plans to drop drug coverage for nearly 640,000 enrollees](https://www.marketwatch.com/story/coming-next-year-medicare-advantage-plans-without-drug-coverage-for-almost-640-000-people-and-fewer-choices-for-the-rest-25242d69?mod=mw_rss_topstories) ⭐️ 6.0/10

Nearly 640,000 Medicare Advantage enrollees will lose prescription drug coverage next year as plans drop the all-in-one benefit, according to a MarketWatch report.

rss · MarketWatch · Nov 27, 19:55

**「Background」** Medicare Advantage, also known as Medicare Part C, is a private-insurer alternative to original Medicare, and many plans bundle prescription drug coverage with other benefits—the all-in-one structure that is now changing for some enrollees next year.

**「Impact on enrollees」** The roughly 640,000 Medicare Advantage enrollees who lose drug coverage next year will need to find alternative prescription drug coverage, likely through standalone Part D plans, which could mean higher premiums or out-of-pocket costs.

<details><summary>References</summary>
<ul>
<li><a href="https://financebuzz.com/medicare-part-d-and-advantage-changes-7">4 Changes to Both Medicare Part D and Medicare Advantage Taking...</a></li>

</ul>
</details>

**Tags**: `#Medicare Advantage`, `#healthcare`, `#insurance`, `#drug coverage`, `#seniors`

---

<a id="item-finance-news-6"></a>
### [S&amp;P 500 enters correction after November sell-off](https://www.cnbc.com/2026/11/27/the-sp-500-is-in-a-correction-bear-markets-and-recessions-dont-always-follow.html) ⭐️ 5.0/10

The S&amp;P 500 has entered a correction following the November sell-off, with historical data suggesting that corrections don&\#x27;t always lead to bear markets or recessions.

rss · CNBC Finance · Nov 27, 13:21

**「Background」** The correction follows a sell-off in AI-related stocks that, a week earlier, wiped out the Nasdaq&\#x27;s gains for the year and pushed the Dow and S&amp;P 500 into correction territory. Over the past decade, the S&amp;P 500 has had eight corrections, and history shows they don&\#x27;t always lead to a bear market or recession.

<details><summary>References</summary>
<ul>
<li><a href="https://www.foxbusiness.com/markets/wall-street-stages-major-comeback-thanksgiving-shortened-trading-week">Wall Street rebounds, and S &amp; P 500 logs largest weekly... | Fox Business</a></li>
<li><a href="https://finance.yahoo.com/news/investors-breathe-easy-now-p-084800158.html">Can Investors Breathe Easy Now That the S &amp; P 500 Correction Seems...</a></li>

</ul>
</details>

**Tags**: `#S&amp;P 500`, `#market correction`, `#stock market`, `#bear market`, `#recession`

---

<a id="item-finance-news-7"></a>
### [Kalshi shifts to small business markets as sports legal battles loom](https://www.coindesk.com/business/2026/11/27/kalshi-turns-to-small-businesses-as-legal-battles-threaten-forecasts-on-sports) ⭐️ 5.0/10

Kalshi is pivoting to small business prediction markets as legal battles threaten its sports forecasting operations.

rss · CoinDesk · Nov 27, 13:19

**「Background」** Kalshi, a Manhattan-based prediction market launched in July 2021, derives more than 90% of site activity and 89% of 2025 revenue from sports betting, and is fighting legal battles with the CFTC and states, including a New Jersey case in which 34 states argue its event contracts are unlicensed sports betting rather than federally regulated commodities.

**「Small businesses」** Small businesses are the focus of Kalshi&\#x27;s expansion, with the company saying hundreds already use its prediction-market contracts to hedge against risks such as tariffs and extreme weather.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kalshi">Kalshi - Wikipedia</a></li>
<li><a href="https://www.alphascope.app/blog/kalshi-lawsuit">Kalshi Lawsuit and Legal History: CFTC Battles and... | Alphascope</a></li>
<li><a href="https://www.linkedin.com/posts/igamingtoday_kalshi-legal-battle-in-new-jersey-heats-up-activity-7341156668086390784-Hq84">Kalshi legal battle in New Jersey heats up as 34 states unite against...</a></li>
<li><a href="https://finance.yahoo.com/small-business/articles/kalshi-targets-small-businesses-prediction-155600246.html?fr=sycsrp_catchall">Kalshi Targets Small Businesses With Prediction Markets in ...</a></li>
<li><a href="https://www.cbsnews.com/news/kalshi-small-business-hedge-financial-risk/">Small businesses roll the dice on Kalshi to manage their risks</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#Kalshi`, `#regulation`, `#sports betting`, `#business strategy`

---

<a id="item-finance-news-8"></a>
### [Franklin Templeton adds HYPE token to crypto index ETF](https://cointelegraph.com/news/franklin-templeton-hype-crypto-index-etf?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Franklin Templeton is adding Hyperliquid&\#x27;s HYPE token to a crypto index ETF, with US spot products tracking the token reaching $266.5 million in assets under management.

rss · Cointelegraph · Nov 27, 21:15

**「Background」** The Franklin Crypto Index ETF \(ticker EZPZ\) is an existing fund that tracks a basket of digital assets; it will add HYPE to its holdings on Dec. 1, 2026, following a Nov. 25 SEC filing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tradingview.com/news/cryptobriefing:0b2bb198d094b:0-franklin-templeton-adds-hyperliquid-s-hype-token-to-its-crypto-index-etf/">Franklin Templeton adds Hyperliquid&#x27;s HYPE token to its crypto ...</a></li>
<li><a href="https://en.coinotag.com/hyperliquid-hype-rallies-8-percent-franklin-templeton-etf-inclusion">Hyperliquid ( HYPE ) Rallies 8% as Franklin Templeton ETF Adds Token</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#ETF`, `#Franklin Templeton`, `#Hyperliquid`, `#institutional adoption`

---

<a id="item-finance-news-9"></a>
### [Bitcoin&\#x27;s Largest Monthly Options Expiry Hits $7 Billion](https://decrypt.co/384154/7-billion-bitcoin-options-just-expired-what-it-means) ⭐️ 5.0/10

Bitcoin saw its largest monthly options expiry of $7 billion, with traders hedging against further losses, some targeting a drop to $40,000 by year-end.

rss · Decrypt News · Nov 27, 18:16

**「Background」** Options are contracts that give traders the right to buy or sell Bitcoin at a set price by a deadline; the November 27 expiry, the largest of the month, covers about $7 billion in notional value, with positioning skewed toward downside protection as volatility rises.

<details><summary>References</summary>
<ul>
<li><a href="https://news.bit2me.com/en/Bitcoin-options-expiration-November/">Bitcoin options expiring: almost $7.000 billion at stake</a></li>
<li><a href="https://www.coindesk.com/markets/2026/11/26/usd7-billion-of-bitcoin-options-expire-friday-and-the-biggest-bets-look-starkly-different-from-october">Bitcoin (BTC) news: $7 billion of bitcoin options expire Friday</a></li>

</ul>
</details>

**Tags**: `#Bitcoin`, `#options expiry`, `#crypto derivatives`, `#market sentiment`, `#hedging`

---

<a id="item-finance-news-10"></a>
### [Bitcoin whales accumulate despite market downturn](https://cointelegraph.com/markets/bitcoin-whales-pile-btc-despite-shrinking-profit-cushion?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

CryptoQuant data shows Bitcoin whales are breaking with historical fourth-quarter selling patterns and accumulating BTC despite a market downturn.

rss · Cointelegraph · Nov 27, 19:23

**「Background」** CryptoQuant&\#x27;s Q4 2026 whale playbook shows addresses holding 1,000–10,000 BTC added 121,117 BTC during a roughly 30% price drawdown, a pattern that contrasts with seven of the previous nine fourth quarters, when balances in that bracket fell. The group had shed 202,981 BTC in Q4 2025 and another 28,632 BTC from January through September 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptoquant.com/insights/research/6b09826595404f64aada3190-27-November-2026-Q4-Whale-Playbook-Accumulating-Supported-By-CoinRabbit">[27 November 2026] Q4 Whale Playbook: Accumulating ...</a></li>
<li><a href="https://crypto.news/bitcoin-whale-addresses-add-121117-btc-q4-2026/">Bitcoin whale addresses add 121,117 BTC as price falls 29.5%</a></li>

</ul>
</details>

**Tags**: `#Bitcoin`, `#whales`, `#market analysis`, `#CryptoQuant`, `#accumulation`

---

<a id="item-finance-news-11"></a>
### [CryptoQuant: Bitcoin recovery needs USDT supply growth; K33: AI security threat](https://www.theblock.co/newsletters/the-daily/2026-11-27-bitcoin-recovery-usdt-supply-ai-threat-bitcoin-more-crypto-news-447571) ⭐️ 4.0/10

CryptoQuant said Bitcoin&\#x27;s price recovery depends on growth in the supply of the stablecoin USDT, while K33 assessed that artificial intelligence poses a growing threat to Bitcoin network security.

rss · The Block · Nov 28, 04:11

**「Background」** CryptoQuant&\#x27;s view is based on a historical correlation between USDT supply and Bitcoin price; USDT&\#x27;s market cap has recently fallen by about $1 billion, and during 2024–2025 rallies it grew by billions over 60-day periods. K33&\#x27;s assessment follows recent AI-assisted math breakthroughs that revived concerns about Bitcoin&\#x27;s cryptographic security, though the firm says no evidence shows the network has been compromised.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptoquant.com/insights/quicktake/6ad79af6444bbe21a1eb192b-USDT-Loses-Nearly-1-Billion-as-Bitcoins-Recovery-Faces-a-Test">USDT Loses Nearly $1 Billion as Bitcoin ’s Recovery ... | CryptoQuant</a></li>
<li><a href="https://happycoin.news/en/bitcoin-price-usdt-supply-correlation/">CryptoQuant : Bitcoin &#x27;s growth depends on an increase in USDT ...</a></li>
<li><a href="https://www.theblock.co/news/ecosystems/2026-11-27-ai-math-breakthroughs-revive-bitcoin-security-fears-but-practical-threat-remains-unproven-k33-447549">AI math breakthroughs revive Bitcoin security fears, but ...</a></li>
<li><a href="https://www.gate.com/news/detail/k33-report-ai-mathematical-advances-have-not-broken-bitcoin-security-25914949">K33 Report: AI Mathematical Advances Have Not Broken Bitcoin ...</a></li>

</ul>
</details>

**Tags**: `#Bitcoin`, `#cryptocurrency`, `#market analysis`, `#stablecoin`, `#security`

---

<a id="item-finance-news-12"></a>
### [Tether buys $10 million of Bitdeer shares](https://www.theblock.co/news/business/2026-11-27-tether-buys-10-million-of-bitdeer-shares-as-stock-hovers-near-all-time-low-447554) ⭐️ 4.0/10

Tether, the issuer of the USDT stablecoin, spent about $10 million to buy 3.72 million Class A ordinary shares of Bitcoin miner Bitdeer, the company said, as the stock trades near its all-time low.

rss · The Block · Nov 27, 15:00

**「Background」** Bitdeer is a Singapore-based cryptocurrency mining and AI cloud infrastructure company listed on Nasdaq under the ticker BTDR, and Tether is the issuer of the USDT stablecoin.

**「Stake increase」** Tether&\#x27;s purchase raises its stake in Bitdeer to about 18% of Class A shares, according to a regulatory filing.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bitdeer">Bitdeer - Wikipedia</a></li>
<li><a href="https://happycoin.news/en/tether-uvelichila-dolyu-v-majnere-bitdeer-do-18/">Tether bought $ 10 million worth of Bitdeer shares , bringing its stake...</a></li>

</ul>
</details>

**Tags**: `#Tether`, `#Bitdeer`, `#Bitcoin mining`, `#stablecoin`, `#equity investment`

---

<a id="item-finance-news-13"></a>
### [Kalshi Says About 500 Small Businesses Used Its Markets to Hedge Tariff and Weather Risks](https://decrypt.co/384118/kalshi-courts-small-businesses-with-microinsurance-as-state-crackdowns-bite) ⭐️ 4.0/10

Kalshi says about 500 small businesses have used its prediction markets to hedge risks such as tariffs and bad weather, as state legal challenges weigh on its sports markets.

rss · Decrypt News · Nov 27, 11:19

**「Background」** Kalshi, a prediction market operator, faces lawsuits from states including Connecticut, Michigan and Washington over sports betting, and the U.S. government has sued three states over their crackdowns; those cases could determine who regulates companies like Kalshi.

<details><summary>References</summary>
<ul>
<li>As hoops betting spikes, it&#x27;s states vs. prediction markets - NPR</li>
<li>Feds sue three states over prediction market crackdowns</li>
<li>Prediction markets under pressure to crack down on rogue bettors and ...</li>

</ul>
</details>

**Tags**: `#Kalshi`, `#prediction markets`, `#microinsurance`, `#small business`, `#regulation`

---

<a id="item-finance-news-14"></a>
### [Ethereum Schedules Glamsterdam Testnet Upgrade for December 15](https://decrypt.co/384104/ethereum-sets-december-15-date-for-delayed-glamsterdam-testnet-upgrade) ⭐️ 4.0/10

Ethereum core developers have set December 15 for the delayed Glamsterdam testnet upgrade, which will ship the contested gas changes unaltered after security concerns halted the Hoodi fork in October.

rss · Decrypt News · Nov 27, 10:15

**「Background」** The Glamsterdam upgrade was originally set for October 26 on the Hoodi testnet but was postponed after security firm ChainSecurity warned that proposed changes to the network&\#x27;s gas-accounting system could leave some projects vulnerable. Developers have now scheduled the delayed activation for December 15, keeping the contested EIP-8037 gas changes unaltered.

<details><summary>References</summary>
<ul>
<li><a href="https://tangem.com/en/news/security/48804-ethereum-delays-glamsterdam-upgrade-on-security-concerns/">Ethereum delays Glamsterdam upgrade on security concerns</a></li>
<li><a href="https://www.fxstreet.com/cryptocurrencies/news/ethereum-sets-december-15-glamsterdam-testnet-launch-despite-gas-concerns-202611280532">Ethereum sets December 15 Glamsterdam testnet launch despite ...</a></li>
<li><a href="https://www.cryptotimes.io/2026/10/23/ethereum-delays-oct-26-glamsterdam-hoodi-upgrade-over-security-risks/">Ethereum Delays Oct 26 Glamsterdam Hoodi Upgrade Over ...</a></li>

</ul>
</details>

**Tags**: `#Ethereum`, `#cryptocurrency`, `#blockchain`, `#testnet`, `#network upgrade`

---

<a id="item-finance-news-15"></a>
### [Luxury Advent calendars see sales spike](https://www.marketwatch.com/story/12-days-of-sardines-and-croc-charms-are-advent-calendars-getting-out-of-control-81f24548?mod=mw_rss_topstories) ⭐️ 4.0/10

MarketWatch reports a spike in sales of luxury Advent calendars, which can cost hundreds of dollars, as holiday gift trends shift toward more elaborate and expensive options.

rss · MarketWatch · Nov 27, 17:04

**「Background」** The surge follows the popularity of viral calendars like Bonne Maman&\#x27;s 2026 edition, which packs 24 one-ounce jars of fruit, caramel and chocolate spreads and is currently on rare sale, according to Yahoo Shopping.

<details><summary>References</summary>
<ul>
<li><a href="https://shopping.yahoo.com/gift-ideas/article/bonne-mamans-viral-advent-calendar-is-on-rare-sale-right-now--snag-it-while-its-still-in-stock-143401040.html">Bonne Maman&#x27;s viral Advent calendar is on rare sale right now...</a></li>

</ul>
</details>

**Tags**: `#consumer spending`, `#retail`, `#luxury goods`, `#holiday trends`

---