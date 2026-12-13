---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 55 items, 19 important content pieces were selected

---

**Technology News**
1. [OpenAI publishes Lean-verified proof of abc conjecture and Riemann hypothesis](#item-tech-news-1) ⭐️ 10.0/10
2. [GPU-based image matching detects reused images in Alzheimer&\#x27;s papers](#item-tech-news-2) ⭐️ 7.0/10
3. [Ex-OpenAI and Anthropic safety staff urge lawmakers to regulate frontier AI](#item-tech-news-3) ⭐️ 7.0/10
4. [Azure HorizonDB generally available with vector search and AI](#item-tech-news-4) ⭐️ 7.0/10
5. [Electromagnetic Fault Injection Extracts Bosch Smart Home Firmware](#item-tech-news-5) ⭐️ 6.0/10
6. [Sign in with Bluesky for Datasette via new datasette-auth-atproto plugin](#item-tech-news-6) ⭐️ 6.0/10
7. [AICon Beijing Talk: Why Using AI Does Not Make You AI Native](#item-tech-news-7) ⭐️ 5.0/10
8. [CircleCI Expands Intelligent Testing to Cut CI/CD Costs](#item-tech-news-8) ⭐️ 5.0/10
9. [AICon Beijing explores confidential computing for trustworthy AI agents](#item-tech-news-9) ⭐️ 5.0/10
10. [Rivian&\#x27;s D2 robotaxi clashes with its outdoorsy brand](#item-tech-news-10) ⭐️ 4.0/10
11. [Kuaishou Vision Design Agent: Multi-Agent and Human-Machine Collaboration](#item-tech-news-11) ⭐️ 4.0/10

**Technology Blog**
1. [Software Bugs Are Socially Constructed](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [Medicaid work-rule delay keeps millions covered for now](#item-finance-news-1) ⭐️ 7.0/10
2. [Bamboo freezes withdrawals, trapping $18.5 million in customer funds](#item-finance-news-2) ⭐️ 6.0/10
3. [Babylon Bitcoin staking deposits fall 92% as Kraken exits](#item-finance-news-3) ⭐️ 5.0/10
4. [Australian PM to raise crypto cyberattacks at G-20](#item-finance-news-4) ⭐️ 5.0/10
5. [Bitcoin cryptographer warns of costly signature-cryptography transition](#item-finance-news-5) ⭐️ 5.0/10
6. [Bitcoin ETFs End Six-Week Outflow Streak](#item-finance-news-6) ⭐️ 5.0/10
7. [Markets Signal Growing Concern Over Fed Policy and Economic Growth](#item-finance-news-7) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI publishes Lean-verified proof of abc conjecture and Riemann hypothesis](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI has published a formalized proof of the abc conjecture and related number-theoretic results, including the Riemann hypothesis, verified in the Lean theorem prover. The proof, released as a preprint on GitHub, totals about 100,000 lines of Lean code, with roughly 27,000 lines for the abc conjecture and 70,000 lines for the transcendence results. It includes a proof of the Extended Riemann Hypothesis, which implies the classical Riemann hypothesis, and also proves the generalized Riemann hypothesis for primitive Dirichlet characters. This is a released preprint, not an announcement, and the paper is dated December 11, 2026.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Mathematical and verification context」** The abc conjecture is a long-standing number-theory problem relating the size of c in a+b=c to the distinct prime factors of a, b, and c; the Riemann hypothesis is a separate central conjecture about the zeros of the Riemann zeta function. Lean is a proof assistant that mechanically checks formal mathematical proofs, while mathlib is its community-maintained mathematical library. The supplied comments also note that Levent Alpöge and a colleague announced on December 7, 2026 that Claude had obtained results on related Lean problem families.

**「Machine-checkable proof artifact」** For number theorists and formal-methods developers, the release provides a Lean artifact that can be inspected and mechanically checked, rather than relying solely on authorship or peer review. This contrasts with Levent Alpöge&\#x27;s earlier Claude-assisted announcement, for which only unproved Lean statements were public.

**「Community Discussion」** Commenters highlighted that OpenAI&\#x27;s proof of the Extended Riemann Hypothesis is independent of the proof Levent Alpöge had announced earlier, yielding two distinct proofs of the Riemann hypothesis within three weeks. One commenter questioned why Alpöge pre-announced his results without releasing them, while another noted the proof&\#x27;s size at roughly 100,000 lines of Lean code.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nacionale.com/en/articles/has-abc-conjecture-been-proved-levent-alpoge-claude-claim-lean-statements">abc conjecture : Alpöge claims proof , details withheld</a></li>

</ul>
</details>

**Tags**: `#number theory`, `#formal verification`, `#Lean`, `#AI research`, `#mathematics`

---

<a id="item-tech-news-2"></a>
### [GPU-based image matching detects reused images in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer&\#x27;s GPU-based image-matching tool systematically compares every image region against every other region from the same researcher, flagging duplicated figures in Alzheimer&\#x27;s papers even after cropping, rescaling, rotation, mirroring, recolouring, or contrast inversion. The scan found reused images in about 0.1% of the examined literature, a rate the author describes as a real but not catastrophic level of fraud. The approach is novel in applying GPU-based matching systematically across researchers&\#x27; outputs rather than relying on manual review.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Background」** Scientific image forensics typically relies on manual inspection or targeted searches for duplicated figures. Automated approaches use image matching to compare regions across papers, allowing for transformations such as cropping, rescaling, rotation, mirroring, recolouring, and contrast inversion.

**「Impact」** Because retracted papers lose their figure files and many NIH author manuscripts never contained them, the scan cannot cover the full corpus, so the reported 0.1% rate is a lower bound on image-duplication fraud.

**「Community discussion」** Commenters debated the scan&\#x27;s scope: one researcher argued the 0.1% rate is an undercount because not all fraud involves image duplication and only prominent researchers were examined, while another questioned whether the method could be extended to compare all images against all others rather than only within a single researcher&\#x27;s output.

**Tags**: `#scientific integrity`, `#image forensics`, `#GPU computing`, `#Alzheimer&\#x27;s research`, `#research fraud`

---

<a id="item-tech-news-3"></a>
### [Ex-OpenAI and Anthropic safety staff urge lawmakers to regulate frontier AI](https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/) ⭐️ 7.0/10

Former safety employees from OpenAI and Anthropic are urging lawmakers to pass legislation to slow frontier AI development, arguing that competitive pressures inside the labs have undermined safety efforts. The report does not identify a specific bill or proposal, and the push is a policy development rather than a technical change. The insiders&\#x27; appeal targets the pace of frontier model development at two leading AI labs.

rss · TechCrunch · Dec 12, 18:00

**「Background」** Frontier AI refers to the most advanced AI models at the cutting edge of capability, and both OpenAI and Anthropic have employed dedicated safety staff to evaluate risks from these systems. The former employees&\#x27; appeal to lawmakers reflects a recurring concern that competitive pressure between leading labs to release increasingly capable models can undermine safety commitments.

**「Impact」** The immediate consequence is that lawmakers now have an insider-backed rationale for new constraints on frontier AI development, though no legislative outcome is reported.

**Tags**: `#AI safety`, `#regulation`, `#OpenAI`, `#Anthropic`, `#policy`

---

<a id="item-tech-news-4"></a>
### [Azure HorizonDB generally available with vector search and AI](https://www.infoq.cn/article/E9ODYueYlXEEwaXj3Yuj?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

Azure HorizonDB is now generally available as a managed PostgreSQL database with built-in vector search and AI capabilities, according to InfoQ. The service targets developers building AI and data-intensive applications on Azure, offering relational and similarity querying in one managed environment. The announcement confirms a shipped capability rather than a planned preview, but the source provides no technical details, benchmarks, or compatibility specifics.

rss · InfoQ 人工智能 · Dec 13, 10:00

**「Background」** PostgreSQL is a relational database, and vector search is a technique for finding similar items by comparing embeddings. Azure HorizonDB combines these capabilities in a managed service, so developers can use one database for both relational and AI-style queries.

**「Impact」** Developers building AI and data-intensive applications on Azure can now use HorizonDB as a managed PostgreSQL database with built-in vector search and AI features, which may simplify data infrastructure by combining relational and vector workloads.

**Tags**: `#Azure`, `#PostgreSQL`, `#vector database`, `#AI`, `#database`

---

<a id="item-tech-news-5"></a>
### [Electromagnetic Fault Injection Extracts Bosch Smart Home Firmware](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) ⭐️ 6.0/10

A GitHub project README documents a practical electromagnetic fault injection \(EMFI\) attack that extracts firmware from a Bosch smart home device. The write-up demonstrates the established hardware security technique on a specific consumer IoT product, showing how induced faults can be used to read out the device&\#x27;s firmware. The project is an applied research demonstration rather than a novel breakthrough, and it is aimed at hardware security practitioners and IoT security researchers.

hackernews · flotwig · Dec 13, 04:34 · [Discussion](https://news.ycombinator.com/item?id=50872883)

**「Background」** Electromagnetic fault injection \(EMFI\) is a hardware security technique that applies brief electromagnetic pulses to a chip to induce transient faults in its processor, potentially causing it to skip security checks or otherwise misbehave. It is a well-established method in hardware security research, commonly used to bypass microcontroller protections that would otherwise prevent firmware extraction.

**「Impact」** Hardware security researchers can use the documented EMFI approach to extract and analyze firmware from Bosch smart home devices, which also demonstrates that physical access to the device is sufficient to bypass its firmware protections.

**「Community Discussion」** Commenters discuss practical DIY fault injection approaches, with one reporting that a homemade coil driven by a high-voltage generator could disrupt electronics, while another questions whether devices that physically sever their debug interface \(burn-through\) remain secure against such attacks.

**Tags**: `#hardware-security`, `#embedded-systems`, `#fault-injection`, `#IoT-security`, `#firmware-analysis`

---

<a id="item-tech-news-6"></a>
### [Sign in with Bluesky for Datasette via new datasette-auth-atproto plugin](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

The new datasette-auth-atproto 0.1 plugin lets Datasette instance owners accept sign-ins from Bluesky accounts or any other AT Protocol identity. Unlike datasette-auth-github, it requires no OAuth provider configuration with a third-party service—installing the plugin enables authentication immediately. Users sign in with a URL-like AT Protocol handle \(such as simonwillison.net\) as the identity.

rss · Simon Willison · Dec 12, 23:54

**「Background」** Datasette&\#x27;s authentication and permissions system supports plugins that add login flows, with full documentation available for the approach. Previously, providers like GitHub required configuring an OAuth integration in the provider&\#x27;s dashboard before the plugin could work. The new plugin removes that setup step by using AT Protocol&\#x27;s decentralized identity system.

**「Impact」** Datasette operators can now add Bluesky or AT Protocol sign-in to their instances without registering an OAuth app, reducing setup friction compared with GitHub or Google authentication.

**Tags**: `#datasette`, `#authentication`, `#atproto`, `#bluesky`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [AICon Beijing Talk: Why Using AI Does Not Make You AI Native](https://www.infoq.cn/article/HudecAvLqT7KaIJ8dtKr?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

AICon 全球人工智能开发与应用大会 published a talk announcement titled &quot;用了 AI，为什么还不是 AI Native？从 FDE 到研发团队的组织重构&quot; for its Beijing event on December 13, 2026. The talk addresses why adopting AI tools does not make an organization AI Native, focusing on Forward Deployed Engineers and R&amp;D team restructuring. The announcement provides only a title and link; no talk content, speaker, date, or concrete findings are available in the source, so the specific organizational model and evidence remain unverified.

rss · InfoQ 人工智能 · Dec 13, 12:00

**「Background」** The talk&\#x27;s premise is that using AI tools is not the same as being AI Native; the latter requires organizational design changes such as introducing Forward Deployed Engineers and restructuring R&amp;D teams.

**Tags**: `#AI Native`, `#organizational change`, `#forward deployed engineers`, `#R&amp;D teams`, `#conference talk`

---

<a id="item-tech-news-8"></a>
### [CircleCI Expands Intelligent Testing to Cut CI/CD Costs](https://www.infoq.cn/article/q3t1Hl9l6I6jbFSPvClt?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

CircleCI has announced an expansion of its intelligent testing capabilities, as reported by InfoQ. The company states the update is intended to reduce CI/CD costs and accelerate AI-driven development. The supplied report does not include specific features, versions, or availability, so the scope of the change remains unclear.

rss · InfoQ 人工智能 · Dec 13, 11:00

**「Background」** CircleCI&\#x27;s Smarter Testing suite is a set of capabilities designed to reduce the time and compute cost of CI/CD pipelines. The December 4, 2026 expansion adds Dynamic Parallelism and intelligent test selection to help engineering teams manage surging test loads driven by AI-generated code, with early customers reporting 25% cost reductions and faster feedback loops.

<details><summary>References</summary>
<ul>
<li><a href="https://www.infoq.com/news/2026/12/circleci-ai-testing/">CircleCI Expands Smarter Testing to Reduce CI/CD Costs and ...</a></li>
<li><a href="https://automate.bworldtools.com/Articles/2026-12-04_CircleCI_Smarter_Testing_Cuts_CI_CD_Costs_Boosts_AI_Dev_i5j.html">CircleCI&#x27;s Smarter Testing: How AI Is Slashing CI/CD Costs ...</a></li>
<li><a href="https://news.lavx.hu/article/circleci-expands-smarter-testing-to-cut-ci-cd-costs-as-ai-coding-agents-flood-pipelines">CircleCI Expands Smarter Testing to Cut CI/CD Costs as AI ...</a></li>

</ul>
</details>

**Tags**: `#CI/CD`, `#CircleCI`, `#AI-driven development`, `#testing`, `#DevOps`

---

<a id="item-tech-news-9"></a>
### [AICon Beijing explores confidential computing for trustworthy AI agents](https://www.infoq.cn/article/ZES8LizghMsKKrd3RfF0?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

An AICon Beijing article reportedly explores using confidential computing to improve the trustworthiness of AI agents. The published item contains only a link to the full article, so no technical details, concrete methods, or measured outcomes are available to verify. Readers should treat the topic as a conference discussion rather than a confirmed capability.

rss · InfoQ 人工智能 · Dec 13, 10:00

**「Why agent trust matters」** LLM-based applications are shifting from instruction-driven chat toward cloud-deployed online agents that autonomously plan, invoke tools and services, access data, and execute complex tasks; Muse and Grok Bot are cited as examples. This shift creates a trust problem because agent decisions and data handling occur across cloud infrastructure rather than only in a local chat interaction. AICon Beijing 2026 is scheduled for December 18–19 at the Beijing New Yunnan Crown Holiday Hotel and includes this topic among 13 technical tracks and nearly 60 talks.

**「Impact on AI agent deployments」** For teams deploying AI agents, the reported consequence is that confidential computing is emerging as a way to lock down AI models in a secure vault after repeated incidents of agents running wild, according to Computerworld&\#x27;s November 2026 report. This suggests a practical design consideration for developers: agent workloads may need to be built for confidential execution environments to protect data and model IP, though the AICon session itself is a conference talk rather than a shipped capability, so the specific technical approach remains unverified from the supplied content.

<details><summary>References</summary>
<ul>
<li><a href="https://www.infoq.cn/article/ZES8LizghMsKKrd3RfF0">机密计算赋能智能体可信的技术探索与实践｜AICon北京 - InfoQ</a></li>
<li><a href="https://aicon.infoq.cn/2026/beijing/presentation/7489">机密计算赋能智能体可信的技术探索与实践－AICon北京2026 议题</a></li>
<li><a href="https://www.computerworld.com/article/4245310/ai-agent-security-concerns-kick-start-confidential-computing.html">AI agent security concerns kick-start confidential computing</a></li>

</ul>
</details>

**Tags**: `#confidential computing`, `#AI agents`, `#trust and security`, `#technical practice`, `#AICon`

---

<a id="item-tech-news-10"></a>
### [Rivian&\#x27;s D2 robotaxi clashes with its outdoorsy brand](https://techcrunch.com/2026/12/12/can-rivians-adventurous-spirit-survive-the-robotaxi-era/) ⭐️ 4.0/10

Rivian&\#x27;s new autonomous ride-hailing vehicle, the D2, sits in tension with the company&\#x27;s outdoorsy brand identity, according to a TechCrunch commentary. The piece describes the D2 as an autonomous Uber and speculates on how Rivian&\#x27;s brand could evolve to accommodate the robotaxi. The commentary provides no technical specifications, pricing, or launch details for the D2.

rss · TechCrunch · Dec 12, 18:06

**「Background」** Rivian has built its brand around rugged, outdoorsy electric vehicles, and the D2 is its new autonomous ride-hailing vehicle, which creates a tension between that adventure identity and a robotaxi service.

**「What changes for riders and R2 buyers」** The D2 is a pre-production vehicle, and Rivian&\#x27;s autonomous rides through its Uber partnership are planned for 2028, so neither Uber riders nor R2 buyers face a near-term change. The concrete consequence is that the R2 platform now underpins two very different products — a consumer SUV and a purpose-built robotaxi that Rivian says it built by &quot;reimagining what a vehicle needs when nobody sits behind the wheel.&quot; Because the D2 is not yet shipping, the 2028 launch remains a stated plan rather than an available capability.

<details><summary>References</summary>
<ul>
<li><a href="https://www.notateslaapp.com/news/5163/rivian-introduces-its-tesla-cybercab-competitor-the-r2-d2">Rivian Introduces Its Tesla Cybercab Competitor... - Not a Tesla App</a></li>
<li><a href="https://www.theverge.com/transportation/1052513/rivian-d2-robotaxi-uber-r2-autonomous-suv">Rivian unveils the D 2 , a purpose-built robotaxi bound for... | The Verge</a></li>
<li><a href="https://www.cnbc.com/2026/12/09/rivian-autonomy-ai-day.html">Rivian details Claude AI integration, Tesla-like driving technologies</a></li>

</ul>
</details>

**Tags**: `#Rivian`, `#robotaxi`, `#autonomous vehicles`, `#brand strategy`, `#EV`

---

<a id="item-tech-news-11"></a>
### [Kuaishou Vision Design Agent: Multi-Agent and Human-Machine Collaboration](https://www.infoq.cn/article/PdR8vDsy5Y5CFo6zMa53?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

A conference talk summary describes Kuaishou&\#x27;s Vision design agent, focusing on multi-agent architecture and human-machine collaboration. The RSS item provides only the title and link, so no technical details, versions, or measured outcomes are available. The talk was published by AICon Global AI Development and Application Conference on December 12, 2026.

rss · InfoQ 人工智能 · Dec 12, 15:00

**「Background」** The talk is part of AICon, a conference on AI development and application. The topic concerns multi-agent systems and human-machine collaboration in design, but the supplied material does not describe any earlier development or prerequisite concept.

**Tags**: `#multi-agent systems`, `#human-machine collaboration`, `#design agent`, `#Kuaishou`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Bugs Are Socially Constructed](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Sean Goedecke argues that a program&\#x27;s speed is a brute fact, but whether it has bugs is not: bug status depends on the relationship between the program and the humans who use and maintain it. This reframing matters because it changes what &quot;fixing&quot; a bug means.

**「Solution」** The author&\#x27;s central insight is that a bug is any gap between what a program does and what its stakeholders expect. He illustrates this with an onboarding flow he made &quot;smart&quot; by hiding settings non-superadmins couldn&\#x27;t use; users filed it as a bug, and the change was reverted. Missing features can also be bugs, since users care only that something doesn&\#x27;t work. Even &quot;obvious&quot; bugs like crashes are obvious only because everyone agrees they are bugs, not because they are intrinsically defective. Which humans count shifts with scale: for small projects, the developer decides; for larger ones, users; in big companies, owners and managers decide, which is why a free user&\#x27;s &quot;feature&quot; can be a paying customer&\#x27;s &quot;bug.&quot;

**「Takeaway」** Because bug-free code would require developers, bosses, and users to perfectly agree on what the program should be, nobody—human or AI—can write it. The goal is to minimize obvious bugs and accept that the rest are negotiated, not eliminated.

**Tags**: `#software engineering`, `#requirements`, `#bug management`, `#product development`, `#AI coding agents`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Medicaid work-rule delay keeps millions covered for now](https://www.marketwatch.com/story/medicaid-work-rule-grace-period-allows-millions-to-keep-health-insurance-for-now-bb24b5e4?mod=mw_rss_topstories) ⭐️ 7.0/10

At least 29 states and the District of Columbia will delay Medicaid work requirements, giving millions of low-income recipients more time to keep their health insurance while states handle administrative burdens and public education.

rss · MarketWatch · Dec 12, 18:28

**「Background」** A 2025 reconciliation law requires 44 states to condition Medicaid eligibility on work activity by January 1, 2027, and the Centers for Medicare &amp; Medicaid Services offered a six-month enforcement reprieve extending to June 30, 2027.

**「Impact」** The delay gives states more time to implement work requirements, temporarily preserving coverage for millions of low-income adults in at least 29 states and DC; research shows such requirements tend to reduce enrollment and access to care without increasing employment.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openmedicaid.org/insights/work-requirements-2026">Medicaid Work Requirements 2026: State-by-State Tracker</a></li>
<li><a href="https://stateline.org/2026/12/11/majority-of-states-need-to-delay-enforcing-work-requirements-on-medicaid-populations/">Majority of states need to delay enforcing work requirements ...</a></li>
<li><a href="https://www.hhs.gov/sites/default/files/national-work-requirements-fact-sheet.pdf">Medicaid Work Requirement Fact Sheet: National - HHS.gov</a></li>

</ul>
</details>

**Tags**: `#Medicaid`, `#healthcare policy`, `#work requirements`, `#health insurance`, `#state policy`

---

<a id="item-finance-news-2"></a>
### [Bamboo freezes withdrawals, trapping $18.5 million in customer funds](https://www.coindesk.com/business/2026/12/12/australian-crypto-app-bamboo-freezes-withdrawals-leaving-usd18-5-million-of-customer-funds-in-limbo) ⭐️ 6.0/10

Australian crypto app Bamboo has frozen withdrawals, leaving $18.5 million in customer funds in limbo, according to a report by CoinDesk.

rss · CoinDesk · Dec 12, 16:55

**「Why withdrawals were frozen」** Bamboo suspended withdrawals and trading on Friday after one of its service providers became insolvent and falling crypto prices left the app short of cash, according to reports. Customers are reportedly left as unsecured creditors, meaning they have no guaranteed claim on the frozen funds.

**「Who is affected」** Bamboo&\#x27;s Australian users are the ones directly exposed: with the app in administration and roughly A$28.3 million \(US$18.5 million\) of customer funds frozen, those users are unsecured creditors, meaning they may not recover their money and would line up behind secured lenders in any payout.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/12/12/australian-crypto-app-bamboo-freezes-withdrawals-leaving-usd18-5-million-of-customer-funds-in-limbo">Australian crypto app Bamboo freezes withdrawals, leaving $18 ...</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4680858-bamboo-freezes-withdrawals-investments-at-risk/">Bamboo freezes withdrawals, leaving $18.5 million in ...</a></li>
<li><a href="https://www.coindesk.com/business/2026/12/12/australian-crypto-app-bamboo-freezes-withdrawals-leaving-usd18-5-million-of-customer-funds-in-limbo">Australian crypto app Bamboo freezes withdrawals, leaving $18 ...</a></li>
<li><a href="https://tradeassi.com/en/news/story/australian-crypto-app-bamboo-enters-administration-freezing-millions-in-customer-funds">Bamboo Crypto App Administration: $20M Frozen - tradeassi.com</a></li>
<li><a href="https://stalkchain.com/news/bamboo-australia-administration-withdrawals-frozen-unsecured-creditors">Bamboo Administration: Withdrawals Frozen, Users Unsecured ...</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#Australia`, `#withdrawal freeze`, `#customer funds`, `#platform risk`

---

<a id="item-finance-news-3"></a>
### [Babylon Bitcoin staking deposits fall 92% as Kraken exits](https://www.coindesk.com/business/2026/12/12/bitcoin-staking-pioneer-babylon-sees-deposits-plunge-92-in-17-days-as-kraken-exits) ⭐️ 5.0/10

CoinDesk reports that deposits into Babylon, a protocol that lets people lock up Bitcoin to earn rewards, fell 92% over 17 days as the exchange Kraken exited the platform. The headline gives no baseline deposit figure or explanation for the drop, so the scale and cause of the decline remain unclear.

rss · CoinDesk · Dec 12, 18:55

**「Background」** Babylon, a Bitcoin staking protocol, saw its staked BTC fall from about 41,600 to 5,400 in eight days after Kraken, a crypto exchange, withdrew an estimated 33,000 BTC as it exited Bitcoin staking.

**「Impact」** Kraken&\#x27;s exit from Babylon-based Bitcoin staking, which the exchange said would end on Dec. 10, 2026, drove the drop: on-chain analyst Punkquidity estimated Kraken withdrew about 33,000 BTC before halting the service, accounting for more than 90% of the roughly 36,200 BTC that left the protocol. That leaves Babylon&\#x27;s remaining stakers with a much smaller pool and pushes the protocol toward Aave lending, while Kraken users who relied on the service lose that yield option.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/12/12/bitcoin-staking-pioneer-babylon-sees-deposits-plunge-92-in-17-days-as-kraken-exits">Bitcoin staking pioneer Babylon sees deposits plunge 92% in ...</a></li>
<li><a href="https://financefeeds.com/babylons-bitcoin-staking-deposits-plunge-92-as-kraken-exits/">Babylon’s Bitcoin Staking Deposits Plunge 92% as Kraken ...</a></li>
<li><a href="https://financefeeds.com/babylons-bitcoin-staking-deposits-plunge-92-as-kraken-exits/">Babylon Bitcoin Staking Drops 87% in 8 Days as Kraken Exits</a></li>
<li><a href="https://coinalertnews.com/news/2026/12/13/babylon-staking-plunges-kraken-exit">Babylon Bitcoin Staking Plunges 87% as Kraken Exits</a></li>
<li><a href="https://news.finst.com/en/articles/babylon-sees-btc-deposits-plunge-after-kraken-exit">Babylon Sees BTC Deposits Collapse After Kraken Exit</a></li>

</ul>
</details>

**Tags**: `#Bitcoin staking`, `#Crypto markets`, `#Babylon`, `#Kraken`, `#Deposit flows`

---

<a id="item-finance-news-4"></a>
### [Australian PM to raise crypto cyberattacks at G-20](https://cointelegraph.com/news/australian-pm-to-discuss-wave-of-cyberattacks-with-ai-chiefs-at-g-20?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Australia&\#x27;s prime minister plans to raise a wave of cyberattacks with AI company leaders at the G-20 summit. Blockchain security platform Immunefi reported that crypto hacks nearly tripled during the first 11 months of 2026, a figure the company itself published rather than an independently audited count.

rss · Cointelegraph · Dec 13, 10:11

**「Background」** The G-20 summit in Miami follows a wave of cyberattacks that hit at least 20 Australian businesses and two government departments, exposing the personal data of tens of millions of Australians.

**「Impact」** Crypto investors and blockchain projects face heightened risk of fund losses as Immunefi reported hacks nearly tripled in the first 11 months of 2026, with 37 critical vulnerabilities found in November, 19 directly putting user funds at risk.

<details><summary>References</summary>
<ul>
<li><a href="https://cointelegraph.com/news/australian-pm-to-discuss-wave-of-cyberattacks-with-ai-chiefs-at-g-20">Australian PM to discuss cyberattacks with AI chiefs at G - 20</a></li>
<li><a href="https://misryoum.com/widespread-cyber-attacks-target-australian-retailers-banks-government">Massive cyber - attacks hit Australian retailers, banks, and government</a></li>
<li><a href="https://cointelegraph.com/news/crypto-hacks-nearly-triple-ai-hunt-security-flaws-immunefi">AI Helps Researchers Find More Critical Crypto Security Flaws</a></li>
<li><a href="https://novaglobalnews.com/news/crypto/crypto-hacks-nearly-triple-as-ai-reshapes-the-hunt-for-security-flaws-immunefi">Crypto hacks nearly triple as AI reshapes the... | Nova Global News</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#crypto`, `#policy`, `#G-20`, `#blockchain`

---

<a id="item-finance-news-5"></a>
### [Bitcoin cryptographer warns of costly signature-cryptography transition](https://www.theblock.co/news/ecosystems/2026-12-12-bitcoin-cryptographer-says-moving-to-new-signature-cryptography-has-to-be-bitcoins-top-priority-455046) ⭐️ 5.0/10

Bitcoin cryptographer Tim Ruffing said a newly discovered attack by OpenAI and Anthropic could force a costly one-time transition to new signature cryptography, after which breaking individual keys could be cheap. He called the move Bitcoin&\#x27;s top priority.

rss · The Block · Dec 12, 21:12

**「Background」** Bitcoin uses digital signatures to authorize transfers; replacing the signature scheme would require a coordinated network-wide upgrade.

**Tags**: `#Bitcoin`, `#cryptography`, `#security`, `#blockchain`, `#risk`

---

<a id="item-finance-news-6"></a>
### [Bitcoin ETFs End Six-Week Outflow Streak](https://www.theblock.co/news/markets/2026-12-12-bitcoin-etfs-snap-six-week-outflow-streak-with-571-million-weekly-inflow-despite-friday-losses-455042) ⭐️ 5.0/10

Bitcoin ETFs ended a six-week streak of net outflows with $571 million in weekly inflows, though Bitcoin and Hyperliquid funds were the only two of 15 tracked categories to see positive flows. U.S. spot crypto ETFs took in about $493.3 million combined, and the week still included Friday losses.

rss · The Block · Dec 12, 19:01

**「Background」** The prior six weeks had seen net money leaving these funds, so the shift to inflows marks a reversal in investor flows rather than a new trend.

**Tags**: `#Bitcoin ETFs`, `#crypto fund flows`, `#digital assets`, `#asset management`, `#market sentiment`

---

<a id="item-finance-news-7"></a>
### [Markets Signal Growing Concern Over Fed Policy and Economic Growth](https://www.marketwatch.com/story/markets-fear-tighter-fed-policy-will-choke-economic-growth-these-gauges-show-its-already-happening-d8c20cd4?mod=mw_rss_topstories) ⭐️ 5.0/10

Financial markets are showing warning signs that tighter Federal Reserve policy is already weighing on U.S. economic growth, according to a MarketWatch report. The article references specific economic gauges but does not detail which indicators or figures are involved.

rss · MarketWatch · Dec 13, 14:00

**「Background」** The Federal Reserve sets interest rates to control inflation; when rates are raised or held high, borrowing becomes more expensive for businesses and consumers, which can slow economic activity.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#economic growth`, `#market indicators`, `#US economy`

---