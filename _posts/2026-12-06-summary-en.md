---
layout: default
title: "Horizon Summary: 2026-12-06 (EN)"
date: 2026-12-06
lang: en
---

> From 56 items, 21 important content pieces were selected

---

**Technology News**
1. [Claude piloting a $100 drone in an indoor autonomy demo](#item-tech-news-1) ⭐️ 7.0/10
2. [TikTok algorithm pushes looksmaxxing, self-harm content to teen boys](#item-tech-news-2) ⭐️ 7.0/10
3. [DeepMind announces Gemini Robotics 2.5 robotics model](#item-tech-news-3) ⭐️ 7.0/10
4. [The Case for a Third Mobile OS and Its Technical Barriers](#item-tech-news-4) ⭐️ 6.0/10
5. [Datasette Agent: AI assistant for SQLite data analysis](#item-tech-news-5) ⭐️ 6.0/10
6. [Claude Code adds experimental JavaScript code mode for tool orchestration](#item-tech-news-6) ⭐️ 6.0/10
7. [Mistral Vibe: Le Chat rebranded as a coding agent for large codebases](#item-tech-news-7) ⭐️ 5.0/10
8. [Linux 7.3 runs on a stock 4 MB Macintosh Plus](#item-tech-news-8) ⭐️ 5.0/10
9. [Pebble&\#x27;s $75 Index 01 ring offers AI-assisted notes and reminders](#item-tech-news-9) ⭐️ 5.0/10
10. [TechCrunch highlights 8 iPhone Duo apps using foldable screen](#item-tech-news-10) ⭐️ 5.0/10
11. [Vercel launches experimental kanban for human–AI agent task scheduling](#item-tech-news-11) ⭐️ 5.0/10
12. [AReno training-inference integrated architecture for LLM post-training at AICon Beijing](#item-tech-news-12) ⭐️ 5.0/10
13. [Rust security claims questioned as AI repair services grow](#item-tech-news-13) ⭐️ 5.0/10
14. [datasette-llm 0.2a0 adds \`datasette llm\` sub-command for API key setup](#item-tech-news-14) ⭐️ 4.0/10
15. [China tests first-ever space-based weapon, US Pacific Command confirms](#item-tech-news-15) ⭐️ 4.0/10
16. [Deploying inherently uncertain large language models in financial-grade systems](#item-tech-news-16) ⭐️ 4.0/10

**Financial News**
1. [Trump signs law to speed up energy project permitting](#item-finance-news-1) ⭐️ 6.0/10
2. [BIS paper links stablecoin demand to lower Treasury yields, stronger dollar](#item-finance-news-2) ⭐️ 6.0/10
3. [Iran restricts bank withdrawals at 8 crypto exchanges as rial weakens against dollar](#item-finance-news-3) ⭐️ 5.0/10
4. [Binance unveils post-quantum security upgrade with $10M commitment](#item-finance-news-4) ⭐️ 5.0/10
5. [Bronx man charged in $6M Coinbase impersonation fraud](#item-finance-news-5) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Claude piloting a $100 drone in an indoor autonomy demo](https://oleksgorpynich.com/blog/claude-drone) ⭐️ 7.0/10

A blog post demonstrates autonomous drone control by feeding a live video stream to Claude, using a $100 drone. The control loop enforces a safety criterion that keeps the drone at least 0.35m from objects and relies on Depth Anything V2 for depth estimation. The demo is indoor, so outdoor depth accuracy remains a limitation, but it shows hobbyists and robotics researchers a low-cost path to autonomy.

hackernews · oleksg · Dec 5, 23:13 · [Discussion](https://news.ycombinator.com/item?id=50778976)

**「Background」** Prior autonomous drone navigation relied on expensive specialized stacks—Skydio raised $110M at a $4.4B valuation—and DARPA&\#x27;s 2020 Subterranean Challenge demonstrated autonomous navigation in complex environments. This experiment instead uses a multimodal LLM \(Claude\) with a $100 drone, relying on depth estimation models like Depth Anything V2 for obstacle avoidance.

**「Impact」** For hobbyists and small robotics teams, the experiment shows that a consumer drone paired with a multimodal LLM can replace far more expensive autonomy stacks for indoor navigation, but outdoor use remains constrained by depth-estimation accuracy: Depth Anything V2 is roughly ±10 m outdoors, and the demonstrated safety margin requires staying at least 0.35 m from objects.

**「Community Discussion」** Commenters note the demo echoes DARPA SubT challenges but at a fraction of the cost; pj\_mukh argues models are &quot;starting to eat away&quot; at $100M autonomy stacks, while plaidfuji cautions that Depth Anything V2 is only accurate to +/-10m outdoors, making the indoor safety criterion unrealistic outside.

**Tags**: `#AI`, `#robotics`, `#drones`, `#LLM`, `#autonomous navigation`

---

<a id="item-tech-news-2"></a>
### [TikTok algorithm pushes looksmaxxing, self-harm content to teen boys](https://arstechnica.com/tech-policy/2026/12/tiktok-pushed-looksmaxxing-self-harm-videos-to-fake-teen-accounts/) ⭐️ 7.0/10

Researchers from the Center for Countering Digital Harm report that TikTok&\#x27;s recommendation algorithm responds to teen boys&\#x27; body anxiety by inundating their feeds with looksmaxxing and self-harm content. The report, &quot;The Looks Trap,&quot; places blame on platforms rather than trend figureheads, arguing that TikTok&\#x27;s &quot;relentless promotion of body image content&quot; has allowed harmful content to go unchecked among teen boys, leading to &quot;new levels of intensity and risk.&quot;

rss · Ars Technica · Dec 5, 12:00

**「The looksmaxxing trend」** Looksmaxxing is an online trend in which young men pursue extreme physical self-improvement, often through risky methods such as injecting copper peptides, severe dieting, and unregulated drugs, with serious physical and mental health risks and little benefit.

**「Impact on teen boys and TikTok」** For teen boys, the report&\#x27;s findings mean that expressing body anxiety on TikTok can trigger a feed of looksmaxxing and self-harm content, exposing them to risky practices such as severe dieting, unregulated drug use, and self-harm. The report&\#x27;s authors place blame on TikTok&\#x27;s &quot;relentless promotion of body image content&quot; rather than individual creators, but the source does not document any policy change or company response.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wired.com/story/researchers-posed-as-insecure-teen-boys-on-tiktok-they-were-flooded-with-looksmaxxing-content/">Researchers Posed as Insecure Teen Boys on TikTok . | WIRED</a></li>

</ul>
</details>

**Tags**: `#algorithmic accountability`, `#recommendation systems`, `#AI ethics`, `#social media`, `#platform governance`

---

<a id="item-tech-news-3"></a>
### [DeepMind announces Gemini Robotics 2.5 robotics model](https://www.infoq.cn/article/BDDoiabRmViHsqQMrfYD?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

DeepMind announced Gemini Robotics 2.5, a new robotics model. The announcement title claims the model improves safety, dexterity, and learning speed, but the available source contains no technical details to verify these claims. The model&\#x27;s actual capabilities, availability, and compatibility remain unconfirmed.

rss · InfoQ 人工智能 · Dec 6, 11:00

**「Background」** Gemini Robotics 2.5 is a successor in DeepMind&\#x27;s Gemini Robotics series, which applies Gemini multimodal models to robot control. The source provides only a headline and link, with no details on the predecessor or the specific improvements, so the background is limited to the announced model name and its place in the series.

**Tags**: `#robotics`, `#DeepMind`, `#Gemini`, `#AI`, `#machine learning`

---

<a id="item-tech-news-4"></a>
### [The Case for a Third Mobile OS and Its Technical Barriers](https://blog.ovalerio.net/archives/3359) ⭐️ 6.0/10

A blog post argues that the mobile ecosystem needs a third operating system option, not merely a copy of existing ecosystems, and examines the technical and ecosystem challenges involved. For users and developers, the post&\#x27;s central claim is that reliance on specific mobile apps and phone hardware is a problem a third OS could address. The piece is an opinion and analysis rather than a report of a concrete product, version, or shipped capability.

hackernews · brazukadev · Dec 5, 19:30 · [Discussion](https://news.ycombinator.com/item?id=50776982)

**「Background」** Mobile computing has been effectively a two-ecosystem market since the collapse of earlier challengers such as Windows Phone and Firefox OS, with Linux-based efforts like Ubuntu Touch remaining niche. A third option would need to overcome the same barriers that defeated those attempts: proprietary cellular basebands, access to carrier network protocols such as SS7 and DIAMETER, and hardware driver support that manufacturers have been reluctant to provide.

**「Impact」** For developers and users, the practical consequence is that a third mobile OS remains contingent on hardware vendors providing driver support and on a manufacturer building the OS and its hardware together. Without such support, Linux-based mobile operating systems remain a hack job on existing hardware and are unlikely to become a mainstream option.

**「Community Discussion」** Commenters disagree on feasibility: ethin cites proprietary basebands and the SS7/DIAMETER walled garden as a financial and security barrier, while Danox argues a third OS must be built with its own hardware as a vertically integrated company. Kristopher1337 notes existing Linux-based mobile OSes are hampered by manufacturers&\#x27; lack of hardware support, and PaulKeeble says the key barrier is hardware drivers and ecosystem support.

**Tags**: `#mobile OS`, `#Linux`, `#open source`, `#technology industry`, `#software engineering`

---

<a id="item-tech-news-5"></a>
### [Datasette Agent: AI assistant for SQLite data analysis](https://simonwillison.net/2026/Dec/5/datasette-agent/) ⭐️ 6.0/10

Simon Willison introduced Datasette Agent, an AI assistant for analyzing and exploring data in SQLite databases, in a video demo as part of Datasette Advent Day 4. The tool integrates with Datasette Charts, allowing users to ask the agent to add annotations to a chart to explain gaps in visualized data. It is available through the agent.datasette.io preview instance, which requires GitHub sign-in to discourage abuse.

rss · Simon Willison · Dec 5, 23:57

**「Background」** Datasette is an open-source tool for exploring and publishing SQLite databases through a web interface, and Datasette Charts is a companion plugin that lets users build visualizations from that data. Datasette Agent builds on these existing capabilities by adding an AI assistant that can query and analyze the data, and can even annotate charts to explain patterns such as gaps in visualized data.

**「Impact」** Users can try Datasette Agent on the agent.datasette.io preview instance by signing in with GitHub, and can use its chart annotation capability to explain gaps in Datasette Charts visualizations.

**Tags**: `#Datasette`, `#AI assistant`, `#SQLite`, `#data analysis`, `#charts`

---

<a id="item-tech-news-6"></a>
### [Claude Code adds experimental JavaScript code mode for tool orchestration](https://www.infoq.cn/article/HUdVL13figaTiIIyb0Nh?utm_source=rss&amp;utm_medium=article) ⭐️ 6.0/10

Claude Code has introduced an experimental code mode that uses JavaScript to orchestrate tool calls, according to an InfoQ report. The feature targets developers using the AI coding assistant, enabling them to script sequences of tool invocations. The report does not specify a version, availability, or compatibility details.

rss · InfoQ 人工智能 · Dec 5, 10:00

**「Background」** Claude Code is a command-line AI coding assistant that lets developers delegate coding tasks to an AI agent. The new experimental code mode adds a JavaScript-based layer for programmatically orchestrating the tool calls the assistant makes, giving developers more control over how the agent sequences its actions.

**Tags**: `#Claude Code`, `#JavaScript`, `#AI coding assistant`, `#tool orchestration`, `#experimental feature`

---

<a id="item-tech-news-7"></a>
### [Mistral Vibe: Le Chat rebranded as a coding agent for large codebases](https://mistral.ai/products/vibe/) ⭐️ 5.0/10

Mistral has rebranded Le Chat as Vibe, a coding agent aimed at large codebases, with existing conversations, settings, and plans carrying over. Users report it works as a VS Code extension and offers Mistral&\#x27;s own models plus GLM and DeepSeek, all hosted on European servers. Early testing suggests Vibe matches Claude Code for chat and many coding tasks, though users note Claude is more thorough in deep research and that API-based usage can exceed a Claude Max subscription in cost.

hackernews · doener · Dec 5, 15:38 · [Discussion](https://news.ycombinator.com/item?id=50774578)

**「Le Chat rebranded as Vibe」** Mistral&\#x27;s Le Chat was the company&\#x27;s general-purpose AI assistant, and the Vibe page&\#x27;s FAQ confirms the rebrand: &quot;Le Chat is now Vibe. All your conversations, settings, and plans carry over.&quot; Vibe is therefore not a new product but a renamed and refocused version of Le Chat, now positioned as a coding agent for large codebases.

**「Impact」** European developers seeking to avoid US-hosted AI providers can use Vibe as a practical alternative: one user reports the VS Code extension handled identical coding tasks comparably to Claude Code, with Mistral&\#x27;s own model plus GLM and Deepseek all hosted on European servers, and the FAQ confirms conversations, settings, and plans carry over from Le Chat. However, other users note it is not a frontier model and API pricing via opencode can exceed a Claude Max subscription for heavy use, so cost-sensitive users may not save money.

**「Community Discussion」** Users report Vibe performs comparably to Claude Code for chat and many coding tasks, with one tester finding Claude more thorough in deep research while Mistral was faster. Another user values the lack of dependence on OpenAI or Anthropic but notes API pricing can make heavy use more expensive than a Claude Max subscription, and one commenter found the announcement itself too oblique to understand without the FAQ.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/">Mistral | #1 in Sovereign AI: Frontier Open Models You Own</a></li>

</ul>
</details>

**Tags**: `#coding agents`, `#Mistral AI`, `#developer tools`, `#LLM`, `#AI assistants`

---

<a id="item-tech-news-8"></a>
### [Linux 7.3 runs on a stock 4 MB Macintosh Plus](https://github.com/ActionRetro/nugget-linux) ⭐️ 5.0/10

The nugget-linux project demonstrates Linux 7.3 running on a stock 4 MB Macintosh Plus, a 68000-based machine. The project is hosted on GitHub under ActionRetro/nugget-linux and is a hobbyist retrocomputing effort. It has drawn moderate interest but offers limited practical relevance for modern software engineering or AI.

hackernews · hochmartinez · Dec 6, 00:37 · [Discussion](https://news.ycombinator.com/item?id=50779630)

**「Background」** The Macintosh Plus is a 1986 Apple computer built around the Motorola 68000 processor, an architecture Linux has supported through its m68k port. Nugget Linux targets this specific machine, requiring the full 4 MB of RAM and at least one 800K floppy drive, with networking available via SLIP over the serial printer port or an Asante EN/SC SCSI Ethernet adapter.

**「Impact」** The project does not change the practical landscape for modern Linux users, as it targets a 68000-based machine with 4 MB RAM.

**「Community discussion」** Commenters were mixed: wasabinator said they love the ActionRetro channel but find &\#x27;X runs on Y&\#x27; initiatives hard to get excited about, while pugworthy and 1over137 wondered whether even smaller Macs or other operating systems like NetBSD could run on the hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ActionRetro/nugget-linux">GitHub - ActionRetro / nugget - linux : Mainline Linux on a stock 4 MB ...</a></li>
<li><a href="https://hackaday.com/2026/12/03/mainline-linux-on-a-mac-plus/">Mainline Linux On A Mac Plus | Hackaday</a></li>
<li><a href="https://www.youtube.com/watch?v=66Vu42qfWV4">I Got Modern Linux on a 1986 Mac Plus - YouTube</a></li>

</ul>
</details>

**Tags**: `#retrocomputing`, `#Linux`, `#Macintosh`, `#68000`, `#operating systems`

---

<a id="item-tech-news-9"></a>
### [Pebble&\#x27;s $75 Index 01 ring offers AI-assisted notes and reminders](https://techcrunch.com/2026/12/05/pebbles-75-ring-puts-ai-agents-at-your-fingertips/) ⭐️ 5.0/10

Pebble announced the Index 01, a $75 smart ring that can take notes and set reminders, with optional AI agents to assist. The ring is notable for its low price and wearable form factor, and the core note-taking and reminder features work even without AI, according to TechCrunch.

rss · TechCrunch · Dec 5, 16:15

**「Background」** Smart rings have primarily served as health-tracking wearables, but Pebble&\#x27;s Index 01 applies the form factor to productivity tasks. The source indicates the ring can capture notes and reminders even without AI, establishing a baseline capability that operates independently of the AI agent features.

**Tags**: `#wearable technology`, `#AI agents`, `#consumer hardware`, `#smart ring`

---

<a id="item-tech-news-10"></a>
### [TechCrunch highlights 8 iPhone Duo apps using foldable screen](https://techcrunch.com/2026/12/05/8-more-iphone-duo-apps-that-put-its-foldable-screen-to-good-use/) ⭐️ 5.0/10

TechCrunch&\#x27;s roundup highlights eight indie apps that use the iPhone Duo&\#x27;s foldable screen in creative ways. The article notes that 400,000 apps are now optimized for the device, but it does not provide independent benchmarks or technical details.

rss · TechCrunch · Dec 5, 15:18

**「Background」** The iPhone Duo is Apple&\#x27;s foldable smartphone, whose screen can fold to offer a larger, tablet-like display or a more compact form. Developers can optimize their apps for this foldable layout, and Apple has reported that 400,000 apps now support it.

**「For developers and users」** For developers, the 400,000-app milestone makes the &quot;Made for iPhone Duo&quot; label a practical discovery and marketing signal, but users should still check app details because partially optimized apps stretch across the main display while retaining a black navigation sidebar on both screens.

<details><summary>References</summary>
<ul>
<li><a href="https://gizmodo.com/iphone-duo-app-optimization-400k-2000849115">iPhone Duo App Optimization Hits 400 , 000</a></li>
<li><a href="https://www.gadgets360.com/mobiles/features/apple-iphone-duo-optimised-supported-apps-at-launch-12224106">iPhone Duo App Support Revealed: List of Apps Optimised for...</a></li>
<li><a href="https://www.vietnam.vn/en/iphone-duo-vuot-moc-200-000-ung-dung-toi-uu-chi-sau-10-ngay-apple-dap-ung-ky-vong-man-hinh-gap">iPhone Duo surpasses 200, 000 optimized apps in just 10 days, Apple...</a></li>

</ul>
</details>

**Tags**: `#iPhone Duo`, `#foldable`, `#mobile apps`, `#Apple`, `#app development`

---

<a id="item-tech-news-11"></a>
### [Vercel launches experimental kanban for human–AI agent task scheduling](https://www.infoq.cn/article/XmvfSmNkTp214EKmZA4g?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

Vercel has introduced an experimental kanban board for coordinating task scheduling between human developers and code agents, per an InfoQ announcement published December 6, 2026. The headline indicates the board is meant to enable human–AI agent collaboration on development tasks, but the supplied article body contained only a link, so specific features, availability, and compatibility could not be verified. The announcement describes the board as experimental, indicating it may not yet be a stable, generally available product.

rss · InfoQ 人工智能 · Dec 6, 10:00

**「Background」** Vercel is a cloud application company that maintains the Next.js framework and provides developer tools, including the v0 AI website builder and the AI SDK \(tool-1-1\). The company also offers agentic infrastructure for coding agents, including APIs, CLIs, MCP, and Skills, with sandboxed VMs and access to 400+ models \(tool-1-2\). This existing agentic tooling provides the context for Vercel&\#x27;s experimental kanban board for coordinating tasks between humans and code agents.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vercel">Vercel - Wikipedia</a></li>
<li><a href="https://vercel.com/">Agentic Infrastructure - Vercel</a></li>

</ul>
</details>

**Tags**: `#Vercel`, `#AI agents`, `#developer tools`, `#task scheduling`, `#kanban`

---

<a id="item-tech-news-12"></a>
### [AReno training-inference integrated architecture for LLM post-training at AICon Beijing](https://www.infoq.cn/article/P3Ua2QtTMwhiszcaGAva?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

AICon Beijing scheduled a talk on AReno, a training-inference integrated architecture for large model post-training. The supplied RSS item contains only a link and no abstract, speaker, or technical details, so the architecture&\#x27;s capabilities, availability, and measured results cannot be verified from this source.

rss · InfoQ 人工智能 · Dec 6, 10:00

**「Background」** Post-training is the stage after a large model&\#x27;s initial pretraining, where the model is refined for downstream tasks. AReno is presented as a training-inference integrated architecture, meaning it is designed to combine training and inference workloads in a single system.

**Tags**: `#大模型后训练`, `#训推一体架构`, `#AI系统`, `#LLM`

---

<a id="item-tech-news-13"></a>
### [Rust security claims questioned as AI repair services grow](https://www.infoq.cn/article/voNoklSOkqSvGuFmYDQq?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

An InfoQ report discusses security vulnerabilities in Rust, challenging the language&\#x27;s memory-safety reputation, and describes a growing market for AI-powered security repair services. The supplied content contains only a link back to the original article, so specific vulnerabilities, affected products, and vendor claims could not be verified. The report frames AI-based repair tools as an emerging commercial response to persistent memory-safety issues, but no concrete product names, versions, or measured results are available in the source material.

rss · InfoQ 人工智能 · Dec 5, 11:09

**「Background」** Rust is a general-purpose programming language that emphasizes memory safety, type safety, and concurrency \(tool-1-1\), and it is used in production by hundreds of companies \(tool-1-3\). The article&\#x27;s premise is that even Rust&\#x27;s safety guarantees have not eliminated security vulnerabilities, leading vendors to market AI-powered repair services.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Rust_%28programming_language%29">Rust (programming language ) - Wikipedia</a></li>
<li><a href="https://rust-lang.org/">Rust Programming Language</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#AI security`, `#vulnerability`, `#memory safety`, `#security tools`

---

<a id="item-tech-news-14"></a>
### [datasette-llm 0.2a0 adds \`datasette llm\` sub-command for API key setup](https://simonwillison.net/2026/Dec/5/datasette-llm/) ⭐️ 4.0/10

datasette-llm 0.2a0 adds a \`datasette llm\` sub-command to Datasette, exposing all standard LLM CLI commands through Datasette itself. Users can now configure an API key with \`datasette llm keys set openai\` instead of invoking LLM directly. The change fixes a PATH problem for users who installed Datasette via Homebrew or \`uv tool install datasette\` followed by the plugin, where LLM was not on their \`$PATH\`. Installing Datasette Agent always pulls in datasette-llm, which itself pulls in LLM.

rss · Simon Willison · Dec 5, 23:12

**「Background」** datasette-llm is a Datasette plugin that bundles Simon Willison&\#x27;s LLM CLI tool, and it is pulled in automatically when installing Datasette Agent. Previously, users who installed Datasette via Homebrew or \`uv tool install datasette\` could not run LLM commands directly because LLM was not on their \`$PATH\`, forcing them to configure API keys through a separate LLM installation. This release adds a \`datasette llm\` sub-command to expose those commands through Datasette itself.

**「Impact」** Homebrew and \`uv tool install datasette\` users can now configure LLM API keys through Datasette&\#x27;s CLI without LLM on their system PATH, removing a setup friction point for Datasette Agent users.

**Tags**: `#datasette`, `#llm`, `#cli`, `#python`, `#plugin`

---

<a id="item-tech-news-15"></a>
### [China tests first-ever space-based weapon, US Pacific Command confirms](https://arstechnica.com/space/2026/12/chinas-military-conducted-the-first-ever-test-of-a-new-kind-of-space-weapon/) ⭐️ 4.0/10

China conducted the first-ever test of a space-based weapon, according to Adm. Samuel Paparo, commander of US Pacific Command, who confirmed the missile defense test in remarks at the Reagan National Defense Forum on Saturday. Paparo said he was &quot;surprised by the brazenness&quot; of China&\#x27;s employment of a weapon from space, though not necessarily by the capability itself, and called it &quot;a challenge we must answer.&quot; The test, first revealed earlier this week, marks the first known use of a weapon from space by any nation.

rss · Ars Technica · Dec 5, 20:24

**「Background」** Space-based weapons have been a theoretical concept in missile defense since the Cold War, but no nation had publicly tested one until now. Adm. Paparo&\#x27;s remarks suggest the US military had anticipated China&\#x27;s development of such a capability, even if the timing and openness of the test were unexpected.

**Tags**: `#space weapons`, `#military technology`, `#China`, `#geopolitics`, `#defense`

---

<a id="item-tech-news-16"></a>
### [Deploying inherently uncertain large language models in financial-grade systems](https://www.infoq.cn/article/HJAvAfamzoHPhfUBc0sN?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

The article examines the engineering challenge of deploying large language models, which produce inherently probabilistic outputs, into financial-grade production systems that demand deterministic, auditable behavior. It also highlights that AI systems used to evaluate other AI models are themselves unreliable, complicating quality assurance for such deployments. The discussion centers on the tension between the &quot;inherent uncertainty&quot; of generative models and the strict reliability requirements of financial infrastructure.

rss · InfoQ 人工智能 · Dec 5, 11:00

**「Background」** Large language models generate outputs probabilistically rather than deterministically, which makes their behavior difficult to guarantee in financial-grade production systems where correctness and auditability are required. The article examines whether AI-based evaluators, which are themselves also probabilistic, can reliably assess such models before deployment.

**Tags**: `#大模型`, `#可靠性`, `#金融级系统`, `#AI评估`, `#生产部署`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law to speed up energy project permitting](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 6.0/10

President Trump signed a law to speed up federal permitting for energy projects, a change that could benefit data centers and related industries.

rss · CNBC Finance · Dec 5, 16:58

**「Background」** The law is the Bipartisan American Affordability and Jobs Act, which overhauls federal permitting for energy and infrastructure projects and includes provisions on how data centers connect to the power grid.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/geopolitical/trump-breaks-ground-largest-foreign-investment-us-history-then-tsmc-corrects-his-365">Trump Breaks Ground On Largest Foreign Investment In... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#energy policy`, `#permitting reform`, `#infrastructure`, `#data centers`, `#regulation`

---

<a id="item-finance-news-2"></a>
### [BIS paper links stablecoin demand to lower Treasury yields, stronger dollar](https://www.coindesk.com/business/2026/12/03/stablecoin-demand-lowers-u-s-treasury-yields-and-lifts-the-dollar-bis-paper) ⭐️ 6.0/10

A Bank for International Settlements research paper reports that stablecoin demand lowers U.S. Treasury yields and strengthens the dollar.

rss · CoinDesk · Dec 5, 13:00

**「Background」** The Bank for International Settlements&\#x27; Bulletin No. 141 finds that dollar stablecoins are mostly held outside the United States, with estimates placing two-thirds to three-quarters of holdings abroad, mainly in emerging market and developing economies. The bulletin, which focuses on this foreign demand, reports that stablecoin growth lowers U.S. Treasury bill yields and tends to strengthen the dollar, but that these effects dissipate within a few weeks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bis.org/publications/bulletin-141-foreign-demand-stablecoins-and-us-dollar.pdf">Foreign demand for stablecoins and the US dollar</a></li>

</ul>
</details>

**Tags**: `#stablecoins`, `#Treasury yields`, `#US dollar`, `#BIS`, `#monetary policy`

---

<a id="item-finance-news-3"></a>
### [Iran restricts bank withdrawals at 8 crypto exchanges as rial weakens against dollar](https://www.coindesk.com/business/2026/12/05/iran-restricts-bank-withdrawals-at-8-crypto-exchanges-as-rial-weakens-against-dollar) ⭐️ 5.0/10

Iran restricted bank withdrawals at eight cryptocurrency exchanges on Dec. 5, 2026, amid the rial&\#x27;s weakness against the dollar.

rss · CoinDesk · Dec 5, 16:10

**「Background」** Iran&\#x27;s 2026 war response, including blocking the Strait of Hormuz, has fueled high inflation and a global cost-of-living surge, adding to pressure on the rial.

**「Impact on Iranian crypto users」** Iranian crypto users at the eight affected exchanges face restricted access to bank withdrawals, limiting their ability to convert crypto into cash as the rial—already among the world&\#x27;s weakest currencies—continues to weaken.

<details><summary>References</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/2026_Iran_war">2026 Iran war - Wikipedia</a></li>
<li><a href="https://visament.com/blog/weakest-currencies-in-the-world">Weakest Currency in the World with Exchange Rates USD 2026</a></li>

</ul>
</details>

**Tags**: `#Iran`, `#cryptocurrency`, `#currency policy`, `#rial`, `#regulation`

---

<a id="item-finance-news-4"></a>
### [Binance unveils post-quantum security upgrade with $10M commitment](https://cointelegraph.com/news/binance-announces-post-quantum-upgrade-for-blockchain-security?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Binance announced a post-quantum security upgrade plan that includes migrating funds to cold wallets and committing at least $10 million to blockchain security work, the exchange said.

rss · Cointelegraph · Dec 5, 14:23

**「Background」** Post-quantum cryptography aims to protect systems from future quantum computers, which could break the elliptic-curve cryptography that secures blockchain wallets. Binance&\#x27;s plan moves cold-wallet funds in batches to addresses whose public keys have never appeared on-chain and updates its proof of reserves, a public audit of its holdings.

<details><summary>References</summary>
<ul>
<li><a href="https://www.binance.com/en/support/announcement/detail/b22b2ee7892c40daa7033f7c9298955a">Advancing Security Together: Binance ’s Initial Post - Quantum Actions...</a></li>
<li><a href="https://crypto.news/binance-post-quantum-plan/">Binance lays out a $10M quantum plan. Here’s what changes for users</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#blockchain security`, `#Binance`, `#post-quantum cryptography`, `#exchange security`

---

<a id="item-finance-news-5"></a>
### [Bronx man charged in $6M Coinbase impersonation fraud](https://cointelegraph.com/news/bronx-man-charged-with-6m-crypto-theft-in-coinbase-impersonation-fraud?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Federal prosecutors charged a Bronx man with allegedly orchestrating a $6 million crypto theft from more than 50 Coinbase customers by impersonating support staff.

rss · Cointelegraph · Dec 5, 10:23

**「Background」** Federal prosecutors allege the suspect and co-conspirators impersonated Coinbase support staff to gain access to customer accounts.

**Tags**: `#cryptocurrency`, `#fraud`, `#law enforcement`, `#Coinbase`, `#security`

---