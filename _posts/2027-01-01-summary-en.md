---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 71 items, 24 important content pieces were selected

---

**Technology News**
1. [SpaceX Super Intelligence announces Grok 5, a 1.8T-parameter looped transformer](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop reportedly sent plaintext chat titles to Sift](#item-tech-news-2) ⭐️ 8.0/10
3. [River AI claims 2.66T-parameter open-weight model](#item-tech-news-3) ⭐️ 7.0/10
4. [unkernel compiles a real Linux kernel to WebAssembly](#item-tech-news-4) ⭐️ 7.0/10
5. [Storybook 11 Released with Agent Capabilities, CSF 4 Factory API, and Headless CLI](#item-tech-news-5) ⭐️ 7.0/10
6. [Claude Code founder&\#x27;s AI legacy-code maintenance effort meets practical limits](#item-tech-news-6) ⭐️ 5.0/10
7. [InfoQ Java Roundup Covers Oracle CSPU, jitNN, JNoSQL, Grails, LangChain4j CDI](#item-tech-news-7) ⭐️ 5.0/10
8. [InfoQ link stub: Zhuanzhuan OceanBase tuning case, 1200GB to 200GB](#item-tech-news-8) ⭐️ 5.0/10
9. [The Last Shelf: Decentralizing Anna&\#x27;s Archive Draws Liability Concerns](#item-tech-news-9) ⭐️ 4.0/10
10. [FAA Could Take Up to 10% Stake in AI Air-Traffic Startup](#item-tech-news-10) ⭐️ 4.0/10
11. [TechCrunch compiles running list of failed AI projects and startups](#item-tech-news-11) ⭐️ 4.0/10
12. [TechCrunch Tallies Nearly 190 New Unicorns in 2026](#item-tech-news-12) ⭐️ 4.0/10
13. [Jira founder tests autonomous software factory; report lacks details](#item-tech-news-13) ⭐️ 4.0/10
14. [InfoQ Java Trends Report Argues Stable APIs Aid AI Coding](#item-tech-news-14) ⭐️ 4.0/10
15. [groundcover launches Investigations for on-call engineers and AI agents](#item-tech-news-15) ⭐️ 4.0/10

**Technology Blog**
1. [Moral Mazes and the Real Rules of Big Tech](#item-tech-blog-1) ⭐️ 7.0/10

**Financial News**
1. [Crypto venture funding fell 40% in 2026](#item-finance-news-1) ⭐️ 5.0/10
2. [Ethereum’s Share of Tokenized RWA Volume Reportedly Falls to 14%](#item-finance-news-2) ⭐️ 5.0/10
3. [Bittensor Foundation Says Unapplied Security Fix Preceded 229,000 TAO Theft](#item-finance-news-3) ⭐️ 5.0/10
4. [Cambodia Detains North Korean Man Over Alleged $1.2 Billion Bitcoin Fraud Scheme](#item-finance-news-4) ⭐️ 5.0/10
5. [One in Three Older Adults Lack Internet Access as Costs Rise](#item-finance-news-5) ⭐️ 5.0/10
6. [Report Claims Bond Selloff Hit Bitcoin as Trump Approves Copper Tariffs](#item-finance-news-6) ⭐️ 4.0/10
7. [Latvia Attracts Polish Crypto Firms as MiCA Licensing Stalls in Poland](#item-finance-news-7) ⭐️ 4.0/10
8. [Blumenthal Criticizes Polymarket Over Insider Trading Concerns](#item-finance-news-8) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SpaceX Super Intelligence announces Grok 5, a 1.8T-parameter looped transformer](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence \(formerly SpaceXSI\) announced Grok 5, a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, which it says is its first model using a new C++ stack and was trained on 220,000 NVIDIA GPUs in 11 days. The company claims Grok 5 exceeds all publicly available models on internal SpaceX and Tesla engineering benchmarks, while Artificial Analysis scores it at 60—equal to Gemini 4 Neon and 25 points above Grok 4.7, but behind OpenAI&\#x27;s and Anthropic&\#x27;s best models. SpaceXSI also reports that the median training rack ran at 86% of the 136 kW GB300 NVL72 rating, with its next model at 91%; the architecture, training, and power figures are company-reported and not independently verified. Simon Willison obtained beta access in Grok Build and published a sample SVG-generation transcript.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Grok 5 is presented as the successor to Grok 4.7, which Artificial Analysis scored 25 points lower. The announcement also compares its training speed with Grok 4.5, a 1.5-trillion-parameter model from roughly eight months earlier, according to the Hacker News discussion.

**「Developer access and cost comparison」** For developers evaluating Grok 5, access is currently through the Grok Build beta, while Artificial Analysis scores it at 60—level with Gemini 4 Neon but behind OpenAI and Anthropic&\#x27;s best models. The supplied comparison lists no verified first-party API price for Grok 5, so cost-based comparisons remain unresolved.

**「Community discussion」** Commenters focused on the disclosed training details: one read the claimed ~20x speedup over Grok 4.5 as evidence that well-resourced firms can train frontier models much faster, while another wondered whether labs are converging on the same optimizations. Others praised the unusual transparency and said they hoped Grok 5 would match competing models despite reported benchmark gaps.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/comparisons/grok-5-vs-gemini-4-neon">Grok 5 vs Gemini 4 Neon - Release Intelligence, Performance ...</a></li>
<li><a href="https://aireleasetracker.com/compare/google/gemini-4-neon/xai/grok-5">Gemini 4 Neon vs Grok 5 — Benchmarks Compared</a></li>

</ul>
</details>

**Tags**: `#Grok 5`, `#large language models`, `#training efficiency`, `#model architecture`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop reportedly sent plaintext chat titles to Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A public disclosure and an Anthropic support article report that Claude Desktop sent plaintext private chat titles and related data to third-party fraud-prevention provider Sift through a cloaked Anthropic subdomain, s-cdn.anthropic.com. The support article describes chat titles and location data as erroneously shared. The disclosure alleges additional data, including account ID, a hardware fingerprint, and chat URLs, based on the complainant&\#x27;s local cache; those details are not independently verified in the supplied material.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Reports describe the disclosure as stemming from a researcher&\#x27;s examination of Claude Desktop&\#x27;s local cache, which reportedly captured a Sift page-view beacon containing plaintext conversation titles, account IDs, device fingerprints, timestamps, and chat URLs sent to third-party fraud-prevention firm Sift. The same reporting says the telemetry had no exemptions for enterprise customers and that at least one request sent a readable, sensitive chat title to Sift infrastructure.

**「Impact」** Claude Desktop users who put sensitive information in conversation titles should treat those titles as potentially disclosed to Sift, and organizations evaluating the client should verify telemetry destinations before deployment.

**「Community discussion」** Commenters largely criticized the reported data sharing, with one user citing local cache evidence of account IDs, hardware fingerprints, chat URLs, and plaintext titles sent to Sift, and another questioning what similar telemetry may exist in Claude Code. A former Sift employee offered context on how Sift uses fraud flags to trigger additional authentication, while another commenter alleged that fraud-detection modules include prompt-injection text intended to discourage write-ups.

<details><summary>References</summary>
<ul>
<li>Claude Desktop sent plaintext chat titles to third-party tracker Sift through a cloaked subdomain — telemetry included hardware details, timestamps, and chat URLs with zero exemptions for enterprise customers | Tom&#x27;s Hardware</li>
<li>Claude Desktop Privacy: Captured Request Reportedly Sent Chat Title to Sift; Tracker Remains | Windows Forum</li>
<li>Claude chat titles sent to Sift: what was shared | Sureno</li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#Anthropic`, `#Claude`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [River AI claims 2.66T-parameter open-weight model](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI has announced River-1-Base, which it describes as a 2.66T-parameter open-weight model, and its CEO answered questions in a Hacker News thread. The supplied material provides no benchmarks, license terms, availability details, or independent verification, so the parameter count and open-weight status remain unconfirmed claims.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River-1-Base is a mixture-of-experts model, so its 2.66T total parameters are not all used per token: the release lists 52.8B active parameters and a 50.4× sparsity ratio, with a native 1M-token context and pretraining on 15.42T tokens \(tool-2-1, tool-2-2\). A third-party summary also lists a River Open Model license and 59.91% on SWE-bench Verified Func \(tool-2-3\).

**「Community discussion」** Commenters focused less on the parameter count than on access and economics: one asked whether a four-person team training at this scale in 60 days shifts the bottleneck to inference and how many users could realistically run the model without major infrastructure. Another said they had not previously heard of River and questioned how visible alternatives are amid frequent frontier-lab announcements.

<details><summary>References</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>Introducing River-1-Base: Beyond Frontier Efficiency — River</li>
<li>River-1-Base: 2.66T Open MoE, Benchmarks, License | AI/TLDR</li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#model training`, `#AI economics`, `#Hacker News`

---

<a id="item-tech-news-4"></a>
### [unkernel compiles a real Linux kernel to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel is a new project from Pooya Parsa that describes itself as a real Linux kernel compiled to WebAssembly, with syscalls handled directly by the kernel running as native WASM. Simon Willison reports that it works well in a browser and offers a smaller, faster mechanism than his earlier v86 experiments, which emulated an entire computer. The project launched in November and has already attracted activity; unkernel-rs provides a Rust and Python package for running Linux 7.x micro-VMs on Wasmtime, with a uv one-liner producing a Linux 7.3.4+ aarch64 shell. Willison also highlights its potential as a server-side sandbox and notes that computerplease uses unkernel to run full Linux machines inside Cloudflare Durable Objects.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Earlier approaches such as v86 run Linux in WebAssembly by emulating an entire computer. unkernel instead compiles the Linux kernel itself to WebAssembly and handles syscalls directly; its project page says this lets it boot to a shell in under a second.

**「Impact」** Developers can try unkernel-rs with a single uv command to run a Linux 7.x micro-VM through Wasmtime, and computerplease demonstrates the same approach running full Linux machines inside Cloudflare Durable Objects.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://unkernel.dev/">︎ unkernel</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#browser`

---

<a id="item-tech-news-5"></a>
### [Storybook 11 Released with Agent Capabilities, CSF 4 Factory API, and Headless CLI](https://www.infoq.cn/article/Sa38hhtJwuwAYudziL4m?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

Storybook 11 has been released, adding new agent capabilities, a CSF 4 Factory API, and a headless CLI. The release targets frontend and developer-tooling users of the component development and testing tool. The supplied item contains only the title and link, so version requirements, availability details, and the specific behavior of the new features could not be verified.

rss · InfoQ 人工智能 · Dec 31, 11:00

**「Background」** Storybook&\#x27;s Component Story Format \(CSF\) is the format used to define component stories, and version 11 makes the CSF 4 factories API stable for type-safe stories while adding a headless CLI available through the \`storybook tools\` command. The upgrade also requires switching from \`@storybook/test-runner\` to Vitest.

**「Impact」** Frontend teams can now let AI coding agents read existing components and stories to reuse components, write stories, and run tests before review, with the headless CLI enabling those workflows without opening the Storybook UI.

<details><summary>References</summary>
<ul>
<li><a href="https://brevfeed.com/cluster/storybook-11-introduces-ai-agent-skills-headless-cli-and">Storybook 11 Introduces AI Agent Skills, Headless CLI ... — BrevFeed</a></li>
<li><a href="https://code.agentage.press/stories/storybook-11-launches-four-agent-skills-headless-cli">Storybook 11 launches with four agent skills and a headless CLI</a></li>
<li><a href="https://storybook.js.org/releases/11.0">Storybook: Frontend workshop for UI development</a></li>
<li><a href="https://www.infoq.com/news/2026/12/storybook-11-agent-skills/">Storybook Releases Version 11 with Agent Skills, CSF 4 ...</a></li>

</ul>
</details>

**Tags**: `#Storybook`, `#frontend development`, `#UI component testing`, `#developer tools`, `#AI agents`

---

<a id="item-tech-news-6"></a>
### [Claude Code founder&\#x27;s AI legacy-code maintenance effort meets practical limits](https://www.infoq.cn/article/1CCtH8w6FjaAp2PvQeQH?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

InfoQ published an item reporting that Claude Code&\#x27;s founder tried to use AI to tackle legacy code maintenance and ran into practical difficulties. The supplied source contains only the headline, with no article body, so the specific obstacles, any tools or versions involved, and whether the difficulties were measured or anecdotal cannot be confirmed. No technical details or evidence are available from this item.

rss · InfoQ 人工智能 · Dec 31, 22:53

**「Background」** Claude Code is Anthropic&\#x27;s AI coding tool built on its Claude models, which Anthropic describes as trained with Constitutional AI for safety and accuracy. Legacy code maintenance is a long-standing challenge because such codebases often carry undocumented dependencies and implicit behavior that make automated changes risky.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/">Claude by Anthropic | The AI for problem solvers</a></li>

</ul>
</details>

**Tags**: `#AI coding assistants`, `#legacy code`, `#software maintenance`, `#Claude Code`, `#AI limitations`

---

<a id="item-tech-news-7"></a>
### [InfoQ Java Roundup Covers Oracle CSPU, jitNN, JNoSQL, Grails, LangChain4j CDI](https://www.infoq.cn/article/wEvOAMjYXg1RMUfVz2Vz?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

InfoQ published a Java ecosystem news roundup by Michael Redlich, dated December 31, 2026, whose title lists Oracle CSPU, jitNN, JNoSQL, Grails, LangChain4j CDI, and Eclipse Conatia as its subjects. The roundup aggregates several separate project and vendor updates rather than a single change. The supplied item contains only the title and a link to the original article, so no version numbers, release details, availability conditions, or vendor claims are available to report.

rss · InfoQ 人工智能 · Dec 31, 12:00

**「Context」** InfoQ&\#x27;s Java news roundup is a periodic digest that groups separate vendor and project announcements; the December 14, 2026 installment listed the December 2026 Oracle CSPUs and the introduction of jitNN and Eclipse Conatia. The supplied excerpt for this item contains only the headline, so the specific changes behind Oracle CSPU, jitNN, JNoSQL, Grails, LangChain4j CDI, and Eclipse Conatia are not available here.

<details><summary>References</summary>
<ul>
<li><a href="https://www.infoq.com/news/2026/12/java-news-roundup-dec14-2026/">Java News Roundup : Oracle CSPUs , jitNN , JNoSQL , Grails ... - InfoQ</a></li>

</ul>
</details>

**Tags**: `#Java`, `#Oracle`, `#JNoSQL`, `#LangChain4j`, `#Grails`

---

<a id="item-tech-news-8"></a>
### [InfoQ link stub: Zhuanzhuan OceanBase tuning case, 1200GB to 200GB](https://www.infoq.cn/article/xJvXl5Vf6PQTLOi2PrOz?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

This InfoQ item is a link stub with no article body, so its technical details cannot be verified. Its headline describes a three-step OceanBase tuning case study by Zhuanzhuan \(转转\) that reduced a large AI business table from 1200GB to 200GB, attributed to author 王斌 and dated December 31, 2026. The methodology, the specific steps, and whether the reduction reflects data deletion, compression, or schema changes are not available in the supplied material.

rss · InfoQ 人工智能 · Dec 31, 11:22

**「Background」** OceanBase is an open-source, multi-model distributed database that its vendor positions as a single engine for demanding workloads, including AI-era data. The linked InfoQ article is presented as a three-step tuning case study for migrating a large AI business table into OceanBase, with the title citing a reduction from 1200GB to 200GB; no article body was supplied, so the specific steps and conditions behind that figure cannot be verified.

<details><summary>References</summary>
<ul>
<li><a href="https://en.oceanbase.com/">OceanBase - Unified Distributed Database for the AI Era</a></li>

</ul>
</details>

**Tags**: `#OceanBase`, `#database migration`, `#performance tuning`, `#AI infrastructure`

---

<a id="item-tech-news-9"></a>
### [The Last Shelf: Decentralizing Anna&\#x27;s Archive Draws Liability Concerns](https://thelastshelf.org/) ⭐️ 4.0/10

The Last Shelf was posted to Hacker News as a project to decentralize Anna&\#x27;s Archive, but the supplied material contains no implementation details, availability information, or technical documentation. The discussion centered on whether participating could expose individuals to copyright liability and piracy-related legal risk. Commenters also floated possible mitigations, including encrypted blobs and key matching, while questioning whether such a design would preserve decentralization.

hackernews · rzk · Dec 31, 19:19 · [Discussion](https://news.ycombinator.com/item?id=51137492)

**「Background」** Anna&\#x27;s Archive is a free open library and archive catalog offering ebooks, PDF textbooks, and academic papers without mandatory registration. The Last Shelf describes itself as independent and says it does not speak for Anna&\#x27;s Archive, LibGen, or Z-Library.

**「Impact」** Prospective contributors face an unresolved legal-risk question: commenters said they would hesitate to share storage or IP addresses because participation could be treated as facilitating piracy, and the supplied material does not describe safeguards addressing that concern.

**「Community Discussion」** Commenters largely questioned whether participation would expose ordinary users to personal liability, with one suggesting encrypted blobs and key matching as a possible mitigation and another warning that a site could be used to collect pirates&\#x27; IPs. A separate commenter asked for SHA-256 hashes for Anna&\#x27;s Archive files, indicating interest in verification tooling.

<details><summary>References</summary>
<ul>
<li><a href="https://thelastshelf.org/">The Last Shelf : keep what you read, share what you keep</a></li>
<li><a href="https://annas-archive.is/">Anna &#x27; s Archive | Free Ebooks &amp; Textbooks Library</a></li>

</ul>
</details>

**Tags**: `#decentralization`, `#file sharing`, `#copyright liability`, `#Anna&\#x27;s Archive`, `#community discussion`

---

<a id="item-tech-news-10"></a>
### [FAA Could Take Up to 10% Stake in AI Air-Traffic Startup](https://techcrunch.com/2026/12/31/the-government-squeezes-in-one-more-startup-stake-before-2027/) ⭐️ 4.0/10

The FAA is already paying an unnamed AI startup for work related to untangling air traffic, and the government now has a shot at owning up to 10% of the company before 2027. The report does not name the startup, disclose deal terms or valuation, or confirm that the stake has been finalized. It also gives no technical detail on the air-traffic work the FAA is funding.

rss · TechCrunch · Jan 1, 00:27

**「Existing FAA relationship」** The FAA was already a paying customer of Air Space Intelligence, whose AI tool is used to help manage air traffic. Under the newly reported agreement, the government would receive a warrant to acquire up to a 10% stake, according to Politico and Reuters.

<details><summary>References</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/31/faa-stake-ai-contractor-01231919">FAA strikes deal for ownership stake in air traffic AI company</a></li>
<li><a href="https://www.reuters.com/business/aerospace-defense/faa-finalizes-deal-potential-10-stake-ai-startup-air-space-intelligence-wsj-2026-12-31/">FAA finalizes deal for potential stake in AI startup Air ...</a></li>

</ul>
</details>

**Tags**: `#government investment`, `#AI startups`, `#FAA`, `#air traffic`, `#tech policy`

---

<a id="item-tech-news-11"></a>
### [TechCrunch compiles running list of failed AI projects and startups](https://techcrunch.com/2026/12/31/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/) ⭐️ 4.0/10

TechCrunch has published a running list of AI projects and startups that shut down or missed expectations. The teaser cites Apple&\#x27;s repeatedly delayed Siri AI and OpenAI&\#x27;s &quot;super app&quot; launch as examples. The supplied excerpt names no specific shutdowns, dates, or inclusion criteria beyond those two examples, so the list&\#x27;s scope and completeness cannot be assessed from it.

rss · TechCrunch · Dec 31, 18:30

**「A running list, not a one-off report」** TechCrunch&\#x27;s graveyard is a running list rather than a single retrospective: a November 14, 2026 version of the same page already covered Apple&\#x27;s repeatedly delayed Siri AI and OpenAI&\#x27;s &quot;super app&quot; launch, and the December 31 update keeps that same framing. The premise is that AI projects can stall or miss expectations even at well-funded companies, so the list tracks shutdowns and delays alongside startup closures.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/14/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/">The AI graveyard: a running list of projects and startups ...</a></li>

</ul>
</details>

**Tags**: `#AI industry`, `#startups`, `#project failures`, `#tech news`

---

<a id="item-tech-news-12"></a>
### [TechCrunch Tallies Nearly 190 New Unicorns in 2026](https://techcrunch.com/2026/12/31/nearly-190-new-unicorns-were-minted-in-2026-here-they-are/) ⭐️ 4.0/10

TechCrunch reports that nearly 190 startups reached unicorn status in 2026, a pace the article attributes to an AI-driven investor frenzy that produced new unicorns every month. The piece is a year-end roundup, and the supplied excerpt only teases the full list, so no individual companies, funding rounds, or valuations are available here. The figure is TechCrunch&\#x27;s own tally rather than an independently verified count.

rss · TechCrunch · Dec 31, 16:00

**「Background」** A unicorn is a privately held startup valued at $1 billion or more. For this roundup, TechCrunch says it used Crunchbase and PitchBook data on estimated valuations and funding rounds to identify the VC-backed startups that crossed that threshold in 2026.

<details><summary>References</summary>
<ul>
<li>Nearly 190 new unicorns were minted in 2026 — here they are | KhanList</li>

</ul>
</details>

**Tags**: `#startups`, `#unicorns`, `#venture capital`, `#AI investment`, `#tech industry`

---

<a id="item-tech-news-13"></a>
### [Jira founder tests autonomous software factory; report lacks details](https://www.infoq.cn/article/dvlBk8Ef92u5bF5A4eAR?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

InfoQ published an article whose headline claims that Jira&\#x27;s founder personally tested an autonomous software factory and that the industry has burned $100,000 in tokens with poor results. The supplied item contains only the headline and a link to the original article, with no technical details, evidence, named participants, or dates. As a result, the claims about the test and the token spending cannot be verified from the available material.

rss · InfoQ 人工智能 · Dec 31, 22:44

**「Background」** The headline refers to an &quot;autonomous software factory,&quot; a term used for non-interactive AI development pipelines in which specifications and test scenarios drive coding agents that write code, run harnesses, and iterate toward convergence without human review, as described in a StrongDM engineering account \(tool-1-3\). Public examples such as an MIT-licensed &quot;Autonomous Software Factory&quot; repository frame the same idea as an AI-driven software development lifecycle pipeline \(tool-1-1\). The supplied item contains only the headline and link, so the specific test and token-cost claims are not documented in the available source.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/slslabbertEDU/autonomous-software-factory">GitHub - slslabbertEDU/ autonomous - software - factory : AI pipeline...</a></li>
<li><a href="https://simonwillison.net/2026/Feb/7/software-factory/">How StrongDM’s AI team build serious software without even looking...</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#software engineering`, `#developer productivity`, `#LLM costs`, `#industry analysis`

---

<a id="item-tech-news-14"></a>
### [InfoQ Java Trends Report Argues Stable APIs Aid AI Coding](https://www.infoq.cn/article/pXItMvWoKB6dZ8u3jQeR?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

InfoQ published a 2026 Java trends report whose headline argues that Java has not become obsolete and that stable APIs make it easier for AI to write code. The supplied item contains only the title and a link to the original article, with no body text, so the report&\#x27;s specific claims, cited versions, and supporting evidence cannot be verified. The piece is attributed to Michael Redlich, Annelore Egger, Adam Bien, and other authors, and is tagged with Java, AI coding, API stability, and developer trends.

rss · InfoQ 人工智能 · Dec 31, 18:16

**「About the report」** The 2026 report is presented as an assessment by InfoQ&\#x27;s Java editorial team and several Java Champions of technology adoption and emerging trends in the Java and JVM ecosystem.

<details><summary>References</summary>
<ul>
<li>Article: InfoQ Java Trends Report 2026 · DevFeed</li>

</ul>
</details>

**Tags**: `#Java`, `#AI coding`, `#API stability`, `#developer trends`, `#InfoQ`

---

<a id="item-tech-news-15"></a>
### [groundcover launches Investigations for on-call engineers and AI agents](https://www.infoq.cn/article/z6R4GrPh5TCJPF5XNMdF?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

groundcover has announced Investigations, a feature aimed at on-call engineers and AI agents. The available material consists only of the announcement title and a link to the original article, so it does not specify how the feature works, which platforms or agents it supports, when it will be available, or how it is priced. No independent evaluation or technical detail is provided, so the depth and practical impact of the capability cannot yet be assessed.

rss · InfoQ 人工智能 · Dec 31, 13:00

**「Background」** Incident response typically requires on-call engineers to reconstruct a timeline from telemetry and logs, while AI agents may propose conclusions without showing their evidence. According to launch coverage, groundcover&\#x27;s Investigations addresses this by giving engineers and agents a shared workspace in which investigator agents test hypotheses against groundcover telemetry and moderator agents reject conclusions lacking evidence, with findings synced to Slack.

**「Impact」** For on-call engineers, groundcover Investigations provides a shared workspace where they can investigate incidents alongside AI agents, test hypotheses against production data, and validate evidence in one place rather than coordinating across separate tools.

<details><summary>References</summary>
<ul>
<li><a href="https://www.businesswire.com/news/home/20261119517064/en/groundcover-Launches-Investigations-Bringing-Evidence-Backed-Root-Cause-Analysis-to-AI-Powered-Incident-Response">groundcover Launches Investigations , Bringing Evidence-Backed...</a></li>
<li><a href="https://thekernelwire.com/devops/groundcovers-investigations-platform-puts-engineers-in-control-of-ai-driven-incident-response">Groundcover &#x27;s Investigations platform puts engineers in control of...</a></li>
<li>Introducing groundcover Investigations: Collaborative AI Incident Response</li>
<li>groundcover Launches Investigations, Bringing Evidence-Backed Root Cause Analysis to AI-Powered Incident Response</li>

</ul>
</details>

**Tags**: `#observability`, `#AI agents`, `#incident response`, `#on-call engineering`, `#product launch`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes and the Real Rules of Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Sean Goedecke revisits Robert Jackall’s Moral Mazes, a sociological study of 1980s megacorporations such as Dow Chemical and Ford, and argues that its account of managerial incentives still explains post-ZIRP big tech better than idealized company values. Jackall’s enduring contribution, Goedecke says, is a method: study how companies actually behave rather than how they ought to behave.

**「Solution」** Goedecke applies that method to modern engineering organizations. The primary rule Jackall observed—do what your manager wants—still holds, so engineers should reason from their manager’s incentives rather than from whether work is good, aligned with stated values, or technically impressive. Subordinates owe fealty to their immediate boss and must avoid overcommitting or blindsiding them; in return, bosses are expected to protect subordinates who uphold those obligations. Jackall also describes how “details are pushed down and credit is pulled up”: vague instructions delegate concrete decisions downward, and with them risk. Goedecke argues this is why senior engineers are expected to absorb risk by making calls under technical uncertainty. He adds that corporate-speak functions as a polite fiction that lets managers communicate without deceiving colleagues who understand the incentives, and that “comfort” is managers’ intuitive sense of who is trustworthy and predictable. Goedecke disagrees with Zvi Mowshowitz’s more totalizing reading, saying the dynamics are not all-encompassing in the tech companies he has worked at, though he accepts that coordination at scale will always produce mazes—even, he notes, among swarms of AI agents.

**「Takeaway」** Goedecke’s conclusion is that tech workers are better off understanding managerial incentives, risk delegation, and corporate-speak than relying on idealized company values. Moral mazes are inevitable in large-scale coordination, so the practical goal is to navigate them, not to expect their elimination.

**Tags**: `#organizational dynamics`, `#tech companies`, `#management`, `#incentives`, `#book review`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Crypto venture funding fell 40% in 2026](https://www.theblock.co/news/deals/2026-12-31-crypto-vc-funding-fell-40-in-2026-with-fewer-but-larger-deals-458118) ⭐️ 5.0/10

Crypto venture funding fell 40% in 2026, with fewer but larger deals, according to The Block Pro data dashboard. Prediction markets accounted for 27% of that funding, the dashboard said.

rss · The Block · Dec 31, 22:32

**「Background」** The 40% decline, with fewer but larger deals, and the 27% prediction-market share are year-end figures from The Block Pro&\#x27;s data dashboard, which tracks crypto venture funding.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/ru/news/flash/2026-crypto-vc-funding-drops-40-prediction-markets-account-for-27">Финансирование криптостартапов в 2026 году снизилось на 40 ...</a></li>

</ul>
</details>

**Tags**: `#crypto venture capital`, `#funding decline`, `#prediction markets`, `#private markets`, `#The Block Pro`

---

<a id="item-finance-news-2"></a>
### [Ethereum’s Share of Tokenized RWA Volume Reportedly Falls to 14%](https://www.theblock.co/newsletters/tokenization-briefing/2026-12-31-ethereum-fell-from-80-of-rwa-volume-to-14-457979) ⭐️ 5.0/10

The Block reports that Ethereum’s share of tokenized real-world asset volume fell from 80% to 14%, while the value of tokenized RWAs excluding stablecoins rose from about $25 billion at the start of 2026 to $41.6 billion by the end of November. The available excerpt does not identify which networks gained that share.

rss · The Block · Dec 31, 17:00

**「Background」** Ethereum’s share of transfer volume for tokenized real-world assets \(RWAs, blockchain tokens representing assets such as Treasuries\) fell from about 80% in January 2026 to 14% in November, while Base reached 38% and Solana 20%, The Block reported.

<details><summary>References</summary>
<ul>
<li>Ethereum Fell From 80% of RWA Volume to 14%. Here’s Who Took It - The Block</li>

</ul>
</details>

**Tags**: `#tokenized RWAs`, `#Ethereum`, `#crypto markets`, `#market share`, `#tokenized Treasuries`

---

<a id="item-finance-news-3"></a>
### [Bittensor Foundation Says Unapplied Security Fix Preceded 229,000 TAO Theft](https://www.theblock.co/news/ecosystems/2026-12-31-bittensor-developers-failed-to-apply-security-fix-before-229000-tao-theft-foundation-says-458084) ⭐️ 5.0/10

Bittensor&\#x27;s foundation said developers had not applied a previously released security fix when attackers exploited a wallet migration flaw to steal 229,000 TAO. The foundation attributed the theft to that unapplied fix; the source does not give a dollar value for the stolen tokens.

rss · The Block · Dec 31, 14:37

**「Background」** The Opentensor Foundation said the theft exploited a flaw in RISC Zero, a third-party library used to verify wallet ownership during post-quantum wallet migrations, after a fix released on Dec. 15 was not applied.

**「Impact」** The loss falls on TAO holders and Bittensor network participants, and reporting on the incident said block production stalled, a disruption that affects anyone relying on the network.

<details><summary>References</summary>
<ul>
<li><a href="https://thetechnews.com/story/bittensor-missed-risc-zero-security-patch-229000-tao-theft">Bittensor Missed a 15-Day-Old RISC Zero Security Patch Before ...</a></li>
<li><a href="https://shadowmap.com/threat-intel/bittensor-wallet-migration-flaw-tao-theft/">Bittensor loses about $36 million in TAO after flaw in wallet ...</a></li>
<li><a href="https://finance.yahoo.com/markets/crypto/articles/bittensor-exploited-chain-transfers-show-072522018.html?fr=sycsrp_catchall">Was Bittensor Exploited? On-Chain Transfers Show a $12 ...</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#security breach`, `#Bittensor`, `#TAO`, `#wallet migration`

---

<a id="item-finance-news-4"></a>
### [Cambodia Detains North Korean Man Over Alleged $1.2 Billion Bitcoin Fraud Scheme](https://www.theblock.co/news/regulation/2026-12-31-cambodia-detains-north-korean-man-bitcoin-458079) ⭐️ 5.0/10

Cambodia has reportedly detained a North Korean man accused of taking part in an organized online fraud and money-laundering scheme tied to $1.2 billion in bitcoin transfers, according to a report. The scheme allegedly targeted American and Canadian nationals; the report does not detail the specific charges or the period covered by the transfers.

rss · The Block · Dec 31, 09:13

**「Background」** Cambodia placed 25-year-old North Korean national Tong Kang Ryok in pre-trial detention after charging him over an alleged role in multiple online fraud operations involving more than $1.2 billion in cryptocurrency transactions.

<details><summary>References</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/world/rest-of-world/cambodia-arrests-north-korean-man-in-1-2-billion-crypto-money-laundering-case/articleshow/137197287.cms">Cambodia Cryptocurrency Money Laundering ... - The Times of India</a></li>
<li><a href="https://phnompenhpost.com/national/cambodia-charges-north-korean-over-online-fraud-1-2-billion-in-crypto-transactions/">Cambodia charges North Korean over online fraud , $ 1 . 2 billion in...</a></li>

</ul>
</details>

**Tags**: `#crypto crime`, `#money laundering`, `#online fraud`, `#Cambodia`, `#North Korea`

---

<a id="item-finance-news-5"></a>
### [One in Three Older Adults Lack Internet Access as Costs Rise](https://www.marketwatch.com/story/internet-access-is-an-essential-tool-for-life-but-the-cost-is-keeping-older-people-offline-and-putting-them-at-risk-a2c3bf86?mod=mw_rss_topstories) ⭐️ 5.0/10

One in three older adults lack internet access, with affordability cited as the main barrier, according to MarketWatch. The gap matters because more essential services, including Social Security, banking, and medical care, are now handled online.

rss · MarketWatch · Dec 31, 18:01

**「Background」** Older Adults Technology Services \(OATS\) from AARP has tracked broadband gaps among Americans 65 and older since a 2020 report based on 2018 American Community Survey data, and a 2025 analysis still found 19 million older adults without broadband.

**「Who is affected」** Older adults who cannot afford home internet risk losing practical access to Social Security, banking and medical services as those move online, and AARP reports that several federal programs that made internet affordable for low-income households have expired or been scrapped.

<details><summary>References</summary>
<ul>
<li><a href="https://oats.org/wp-content/uploads/2025/09/OATS-Aging-Connected-2025-Report-FINAL_Digital.pdf">Aging Connected 2025 - oats.org</a></li>
<li><a href="https://www.benton.org/blog/19-million-older-adults-lack-broadband">19 Million Older Adults Lack Broadband - benton.org</a></li>
<li><a href="https://www.aarp.org/advocacy/states-address-internet-costs/">Internet&#x27;s Cost Burdens Many Older Adults - AARP</a></li>

</ul>
</details>

**Tags**: `#digital divide`, `#older adults`, `#internet affordability`, `#access to services`, `#consumer finance`

---

<a id="item-finance-news-6"></a>
### [Report Claims Bond Selloff Hit Bitcoin as Trump Approves Copper Tariffs](https://www.coindesk.com/markets/2026/12/31/nye-day-massacre-bond-market-melts-down-hitting-bitcoin-as-trump-approves-copper-tariffs-mulls-iran-strikes) ⭐️ 4.0/10

A CoinDesk report dated Dec. 31, 2026, says a bond-market selloff weighed on bitcoin, while President Trump approved copper tariffs and was considering strikes on Iran. The item is headline-only and provides no figures, baselines, or supporting details, so the scale of the market moves and the status of the policy decisions cannot be verified from it.

rss · CoinDesk · Dec 31, 16:02

**「Background」** The report landed on New Year&\#x27;s Eve, when the bond market was set for an early 2 p.m. close and U.S. markets were shut the next day for New Year&\#x27;s Day, leaving thin holiday trading that can magnify price swings.

**「Impact」** U.S. manufacturers that import refined copper would face higher input costs under the 15% tariff, while the bond selloff raises borrowing costs for households and businesses.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/futures-slide-oil-and-copper-soar-trump-rings-out-2026-iran-strike-threat-metal-tariffs">Futures Slide, Oil And Copper Soar As Trump Rings Out 2026 With...</a></li>
<li><a href="https://www.coindesk.com/markets/2026/12/31/nye-day-massacre-bond-market-melts-down-hitting-bitcoin-as-trump-approves-copper-tariffs-mulls-iran-strikes">&#x27;NYE day massacre&#x27;: Bond market melts down, hitting bitcoin , as...</a></li>

</ul>
</details>

**Tags**: `#bond market`, `#bitcoin`, `#copper tariffs`, `#geopolitics`, `#market volatility`

---

<a id="item-finance-news-7"></a>
### [Latvia Attracts Polish Crypto Firms as MiCA Licensing Stalls in Poland](https://cointelegraph.com/news/latvia-crypto-license-hub-poland-mica-deadlock?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Three presidential vetoes have left Poland unable to issue licenses under MiCA, the EU&\#x27;s crypto regulation framework, prompting Polish crypto firms to seek licenses elsewhere in the EU, including Latvia. Firms licensed in another EU country can still serve Polish customers.

rss · Cointelegraph · Dec 31, 12:30

**「Background」** MiCA is the EU-wide rulebook for crypto firms; Poland has been unable to issue MiCA licenses after three presidential vetoes, but a license from another EU country still lets a firm serve Polish customers.

**「Impact」** Polish crypto firms that cannot obtain a MiCA license at home must be licensed in another EU country such as Latvia or stop operating, while Polish customers can still be served by firms licensed elsewhere in the bloc.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/latvia-crypto-license-hub-poland-mica-deadlock">Latvia Attracts Polish Crypto Firms Amid MiCA Deadlock</a></li>
<li><a href="https://www.coindesk.com/policy/2026/07/01/why-poland-is-the-only-eu-country-where-crypto-firms-can-t-get-a-mica-license">Why Poland is the only EU country where crypto firms can&#x27;t ...</a></li>

</ul>
</details>

**Tags**: `#crypto regulation`, `#MiCA`, `#Poland`, `#Latvia`, `#EU licensing`

---

<a id="item-finance-news-8"></a>
### [Blumenthal Criticizes Polymarket Over Insider Trading Concerns](https://www.theblock.co/news/regulation/2026-12-31-sen-blumenthal-presses-polymarket-ceo-over-suspicious-bets-ahead-of-us-strikes-on-cuba-458102) ⭐️ 4.0/10

Sen. Richard Blumenthal, D-Conn., called Polymarket a &quot;notorious haven&quot; for insider trading amid scrutiny of suspicious bets placed ahead of U.S. strikes on Cuba. The source provides no figures, evidence, company response, or regulatory action.

rss · The Block · Dec 31, 17:41

**「Background」** Polymarket is a cryptocurrency-based prediction market where users can bet on outcomes including military conflicts; Blumenthal&\#x27;s criticism follows his demand that the platform disclose information about newly created accounts that placed bets days or minutes before U.S. strikes on Cuba.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Polymarket">Polymarket - Wikipedia</a></li>
<li><a href="https://www.theguardian.com/world/live/2026/dec/30/cuba-strikes-us-donald-trump-marco-rubio-latest-news-updates">Cuba ’s foreign minister criticizes Trump’s ‘Shield of... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#insider trading`, `#regulation`, `#Polymarket`, `#US politics`

---