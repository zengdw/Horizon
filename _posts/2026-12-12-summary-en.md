---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 74 items, 27 important content pieces were selected

---

**Technology News**
1. [OpenAI releases GPT-6.3 Astra with 24-hour persistent reasoning and 3x usage](#item-tech-news-1) ⭐️ 8.0/10
2. [Discord begins early-access rollout of Rust-based Phoenix client](#item-tech-news-2) ⭐️ 7.0/10
3. [Sponsored MIT Tech Review piece proposes &\#x27;dim software factories&\#x27;](#item-tech-news-3) ⭐️ 7.0/10
4. [datasette-graphql 3.2a0 adds Datasette Agent integration](#item-tech-news-4) ⭐️ 6.0/10
5. [Karman raises $320M for data center heat pump cooling](#item-tech-news-5) ⭐️ 6.0/10
6. [Security clearance rules complicate U.S. &\#x27;soft nationalization&\#x27; of AI](#item-tech-news-6) ⭐️ 6.0/10
7. [myQ revises terms after seeking irrevocable rights to user camera footage](#item-tech-news-7) ⭐️ 6.0/10
8. [Detecting unreported random number generation in scientific papers](#item-tech-news-8) ⭐️ 5.0/10
9. [Hyprlabs shape-shifting delivery robot aims to eliminate delivery fees](#item-tech-news-9) ⭐️ 5.0/10
10. [Jensen Huang faces congressional criticism over AI chip exports](#item-tech-news-10) ⭐️ 5.0/10
11. [FAA reports record drone noise complaints as delivery drones expand](#item-tech-news-11) ⭐️ 5.0/10
12. [Kuaishou&\#x27;s Vision Design Agent: Multi-Agent and Human-AI Collaboration](#item-tech-news-12) ⭐️ 5.0/10
13. [InfoQ analysis: AI output evaluation needs domain knowledge](#item-tech-news-13) ⭐️ 5.0/10
14. [AICon Beijing Talk: Sandbox Runtime for Enterprise AI Agents](#item-tech-news-14) ⭐️ 5.0/10
15. [Tech Teams&\#x27; Role When Business Units Build AI Agents](#item-tech-news-15) ⭐️ 5.0/10
16. [NASA restores Voyager 1 data link after month-long silence](#item-tech-news-16) ⭐️ 4.0/10
17. [AICon Beijing Talk on Digital Employee Agent Architecture](#item-tech-news-17) ⭐️ 4.0/10

**Financial News**
1. [Kraken parent offered $2 billion for FalconX](#item-finance-news-1) ⭐️ 7.0/10
2. [Netflix to pay $3.5 billion for U.S. World Cup rights](#item-finance-news-2) ⭐️ 7.0/10
3. [US lawmaker seeks to overturn CFTC event contracts rule](#item-finance-news-3) ⭐️ 5.0/10
4. [Ledger expands security patches to seven more apps after Bitcoin Taproot vulnerability](#item-finance-news-4) ⭐️ 5.0/10
5. [Goldman Sachs withdraws Bitcoin income ETF filing after NEOS acquisition](#item-finance-news-5) ⭐️ 5.0/10
6. [Ledger confirms Bitcoin app flaw; BitGo CEO sees quick recovery from Satoshi dump](#item-finance-news-6) ⭐️ 5.0/10
7. [Congress averts shutdown, but budget battles loom next year](#item-finance-news-7) ⭐️ 5.0/10
8. [Waller: Tokenized assets still need trust, CBDCs &\#x27;a solution searching for a problem&\#x27;](#item-finance-news-8) ⭐️ 4.0/10
9. [TD Cowen cuts end-2027 bitcoin forecast to $104,000](#item-finance-news-9) ⭐️ 4.0/10
10. [MarketWatch: Three Market Areas Holding Up During Tech Selloff](#item-finance-news-10) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI releases GPT-6.3 Astra with 24-hour persistent reasoning and 3x usage](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 8.0/10

OpenAI released GPT-6.3 Astra, its new flagship model, now available to ChatGPT Plus, Pro, and Business users with 3x the usage allowance of GPT-6.2 Astra and 25% faster API serving in standard and fast modes. The model adds direct audio input, a tool-based video understanding feature, and a persistent reasoning mode that can run up to 24 hours toward a goal. OpenAI claims GPT-6.3 Astra beats Gemini 4 Neon and Claude Fable 5.2 on Terminal-Bench 4.1 at one-tenth of Fable&\#x27;s cost per task, though Artificial Analysis still rates Fable 5.2 Max one point ahead; the 2-point gain over GPT-6.2 Astra costs only about 4k extra output tokens per task, versus Fable&\#x27;s ~230k for its 1-point lead. The persistent mode is expensive and not always better, and video understanding requires either uploading video to OpenAI or implementing the video\_read\_call tool client-side.

hackernews · sfkgtbor · Dec 11, 18:57 · [Discussion](https://news.ycombinator.com/item?id=50857431)

**「The Astra line」** GPT-6.3 Astra is the successor to GPT-6.2 Astra, OpenAI&\#x27;s previous flagship in the same model line. The new release is described as a 2-point gain over GPT-6.2 Astra on Artificial Analysis&\#x27;s coding benchmark, and OpenAI is tripling its usage allowance for ChatGPT Plus, Pro, and Business subscribers relative to that predecessor.

**「Impact」** For developers using the Responses API, the new video understanding capability is tool-based: they must either upload video to OpenAI first or implement the video\_read\_call tool client-side, which requests 2fps 768x432 frames from 1-3s and expects four base64-encoded frame images plus encoded audio/wav data. ChatGPT Plus, Pro, and Business subscribers get 3x the usage of GPT-6.2 Astra, putting the frontier model within reach for more work.

**「Community Discussion」** Early users report a big leap in usability over GPT-6.2 Astra, with improved writing clarity, audiovisual generation, and intent understanding, though one commenter notes the persistent effort mode is &quot;fairly expensive and not always better&quot; and should be reserved for problems that benefit. Another user calls the absence of visible reasoning traces a &quot;dealbreaker,&quot; saying the model&\#x27;s 3-word reasoning titles every 40 seconds don&\#x27;t reveal why it&\#x27;s going in the wrong direction, unlike Anthropic&\#x27;s side where they can steer within seconds.

**Tags**: `#AI`, `#OpenAI`, `#GPT-6.3`, `#language models`, `#machine learning`

---

<a id="item-tech-news-2"></a>
### [Discord begins early-access rollout of Rust-based Phoenix client](https://arstechnica.com/gadgets/2026/12/discord-is-ditching-electron-for-a-new-rust-based-client/) ⭐️ 7.0/10

Discord has started a gradual early-access rollout of Discord Phoenix, a Rust-based replacement for its Electron client, to Nitro subscribers on Windows, macOS, iOS, Android, and Linux. The company says Phoenix will deliver faster startup, better parity across operating systems, and reduced RAM and CPU usage, but these are vendor claims rather than independently measured results, and no general-availability date has been set. Test users can switch between the old and new clients without affecting settings or messages, and Discord says it will also test Phoenix with a small percentage of non-Nitro users through A/B testing. Nitro Basic subscribers are excluded for now, and Phoenix is planned to eventually replace the existing application as a free update across desktop and mobile.

rss · Ars Technica · Dec 11, 22:24

**「Background」** Discord&\#x27;s move to Rust is not new: in 2020 the company explained it was switching its Read States service from Go to Rust because Go&\#x27;s garbage collector periodically scanned the entire cache, causing latency and CPU spikes, and it was already using Rust for Go Live video capture, its game SDK, and backend services. Phoenix extends that Rust adoption to the client itself, replacing Electron.

**「Impact on users」** Discord Phoenix is now available to Nitro subscribers on Windows, macOS, iOS, Android, and Linux, but Nitro Basic and non-Nitro users are excluded from the early-access test; Discord says the Rust client will eventually replace the current Electron app as a free update, though no general-availability date has been announced. Users who opt in can switch between Phoenix and the old client without affecting settings or messages. Discord&\#x27;s own demo shows roughly 290 MB of RAM on Windows 11 with two accounts, but that figure is vendor-provided and not independently verified.

<details><summary>References</summary>
<ul>
<li><a href="https://tldrdailynews.com/news/technology/technology/discord-begins-early-access-rollout-of-rust-based-phoenix-client-to-nitro-subscribers-ajdbsoye0t">Discord Begins Early Access Rollout of Rust -Based Phoenix</a></li>
<li><a href="https://support.discord.com/hc/en-us/articles/45653406599575-How-to-Try-Discord-Phoenix-with-Nitro-Early-Access">How to Try Discord Phoenix with Nitro Early Access – Discord</a></li>
<li><a href="https://iaqaba.com/discord-phoenix-rust-gpui-electron-rebuild/">Discord Phoenix Rust Client Uses 290 MB RAM</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Electron`, `#Discord`, `#cross-platform development`, `#application architecture`

---

<a id="item-tech-news-3"></a>
### [Sponsored MIT Tech Review piece proposes &\#x27;dim software factories&\#x27;](https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/) ⭐️ 7.0/10

In a sponsored article in MIT Technology Review, Sonar&\#x27;s Tariq Shaukat argues that teams adopting autonomous coding agents should build what he calls a &quot;dim&quot; software factory: a middle path between a &quot;light&quot; factory where humans review everything and a &quot;dark&quot; factory where agents ship unread code. He proposes engineering quality in up front, with humans deciding what the software must do and what an agent may change, deterministic checks that can halt the line, and an audit trail for reviewers. The piece cites an NBER study finding lines of code rose 2,450% while releases rose just 30% after developers adopted autonomous agents, and Wharton research finding participants followed AI advice 93% of the time when it was right and 80% when it was wrong. It also reports that only 5% of developers and engineering managers use agentic software factories today, while 34% expect their teams to adopt them within a year.

rss · AI News \(MIT Tech Review\) · Dec 11, 18:23

**「Why the analogy」** The argument borrows from Toyota&\#x27;s 1980s quality revolution, which shifted from building for volume and fixing defects at the end of the line to getting it right the first time, including the practice of letting any worker stop the line when a defect appeared. Shaukat applies that to software, contending that agents, which do not hesitate or tire, compound small errors across successive steps rather than catching them at a single station.

**「What teams should weigh」** For engineering and compliance leaders, the piece&\#x27;s practical guidance is to keep quality checks outside the agent&\#x27;s reach, since an agent that can edit its own tests can pass them without fixing the underlying problem, and to reserve agentic review for judgment calls rules cannot evaluate. Readers should note this is paid content produced by Sonar rather than MIT Technology Review editorial staff, so its framing and cited figures are vendor claims rather than independently verified findings.

**Tags**: `#software engineering`, `#software factories`, `#quality assurance`, `#manufacturing analogy`, `#process improvement`

---

<a id="item-tech-news-4"></a>
### [datasette-graphql 3.2a0 adds Datasette Agent integration](https://simonwillison.net/2026/Dec/11/datasette-graphql/) ⭐️ 6.0/10

datasette-graphql 3.2a0, an alpha release, adds optional integration with Datasette Agent, giving the agent tools to compose and test GraphQL queries when the plugin is installed alongside it. The plugin adds a GraphQL endpoint to Datasette, allowing users to run GraphQL queries against their SQLite data. The integration is demonstrated in Simon Willison&\#x27;s Advent Day 11 video, which shows the agent assembling queries, including a moment where GPT-6.3 Astra devises a workaround for mistakenly denormalized pelican data.

rss · Simon Willison · Dec 11, 21:16

**「Background」** datasette-graphql is a Datasette plugin that adds a GraphQL endpoint, letting users run GraphQL queries against their SQLite data. Datasette Agent is an AI assistant for Datasette that helps with query construction. This alpha release connects the two, giving the agent tools to work with the GraphQL endpoint.

**「Impact」** Users who install datasette-graphql alongside Datasette Agent gain AI assistance for composing and testing GraphQL queries, as demonstrated in the release video.

**Tags**: `#datasette`, `#graphql`, `#ai-agents`, `#release`, `#integration`

---

<a id="item-tech-news-5"></a>
### [Karman raises $320M for data center heat pump cooling](https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/) ⭐️ 6.0/10

Karman, a heat pump startup described as SpaceX-inspired, raised $320M to cool data centers. The company claims its heat pump unit \(HPU\) can move 10 megawatts of heat and replace five conventional chillers while using 10% less power. These figures are vendor claims from the funding announcement, not independently measured results, and the available reporting does not detail deployment status, customer commitments, or third-party validation.

rss · TechCrunch · Dec 11, 16:10

**「Heat pump basics」** Data centers generate large amounts of waste heat, which is typically removed by chillers that consume electricity to run compressors. Heat pumps can move heat from one place to another, and Karman&\#x27;s HPU is designed to move 10 MW of heat as an alternative to multiple conventional chillers.

**「What this means for data center operators」** Karman&\#x27;s $320 million raise at a $1.6 billion post-money valuation gives a heat-pump alternative to conventional chiller-based cooling enough capital to pursue real deployments, which matters for operators weighing water-free cooling for AI workloads. However, the 10 MW heat-movement capacity, the claim of replacing five chillers, and the 10% power savings are all company assertions without independent validation, so buyers should require third-party testing and reference-site data before committing to the system.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/">SpaceX -inspired heat pump startup raises $ 320 M to cool data centers</a></li>
<li><a href="https://aglena.com/karman-industries-hpu-data-center-cooling-320-million/">Karman Industries Raises $ 320 M for Water-Free AI Cooling</a></li>
<li><a href="https://siliconangle.com/2026/12/11/data-center-cooling-startup-karman-industries-closes-320m-round-backed-by-google-microsoft/">Data center cooling startup Karman Industries closes $ 320 M round...</a></li>

</ul>
</details>

**Tags**: `#data center cooling`, `#heat pump`, `#energy efficiency`, `#startup funding`, `#AI infrastructure`

---

<a id="item-tech-news-6"></a>
### [Security clearance rules complicate U.S. &\#x27;soft nationalization&\#x27; of AI](https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai/) ⭐️ 6.0/10

U.S. officials are exploring a &\#x27;soft nationalization&\#x27; of AI, but security clearance requirements around citizenship, drug use, and lifestyle could exclude some of Silicon Valley&\#x27;s most sought-after frontier AI researchers. The effort is still under exploration rather than a finalized policy, and the reported complication is that the very people the strategy aims to retain may not qualify for clearances needed for government AI work.

rss · TechCrunch · Dec 11, 16:05

**「Background」** U.S. security clearances generally require citizenship and can disqualify applicants based on drug use or personal conduct, while &\#x27;soft nationalization&\#x27; refers to government efforts to keep or attract critical AI talent without outright state ownership. The current report highlights that these clearance rules may conflict with the profile of frontier AI researchers the policy is meant to reach.

**「Impact」** For frontier AI researchers who are foreign nationals, have used drugs, or have unconventional lifestyles, the practical consequence is that a &\#x27;soft nationalization&\#x27; strategy may not reach them, because clearance rules could bar them from roles involving classified or government AI systems. Researchers should not assume that government AI positions are open to them regardless of citizenship or personal history.

**Tags**: `#AI policy`, `#security clearances`, `#AI talent`, `#government regulation`, `#national AI strategy`

---

<a id="item-tech-news-7"></a>
### [myQ revises terms after seeking irrevocable rights to user camera footage](https://arstechnica.com/gadgets/2026/12/myq-revises-terms-of-service-after-seeking-irrevocable-rights-to-users-footage/) ⭐️ 6.0/10

Smart garage door opener and camera maker myQ has revised terms of service it had proposed earlier, which would have taken effect January 6. The original draft said that using a myQ device meant granting parent company The Chamberlain Group a &quot;worldwide royalty-free, perpetual, irrevocable, freely sublicensable, and freely transferable&quot; license to store, process, and use all user content &quot;for any purpose and in any and all media,&quot; including to improve, train, maintain, and develop its AI processing features and other machine learning technologies. The revised terms are now live, and the superseded draft remains viewable through the Internet Archive&\#x27;s Wayback Machine.

rss · Ars Technica · Dec 11, 18:41

**「Context」** myQ sells connected garage door openers and cameras, so its devices capture footage of users&\#x27; homes and driveways. Terms of service are the contract that defines what a company may do with that data, and a license that is perpetual and irrevocable would survive a user canceling or deleting their account.

**「What users should check」** myQ customers should read the revised terms directly rather than assume the earlier draft still applies, since the source does not state what the new language permits. Anyone who accepted the original terms before the revision should confirm whether their footage was already collected and whether the revised terms apply retroactively.

**Tags**: `#privacy`, `#terms of service`, `#AI training`, `#smart home`, `#consumer rights`

---

<a id="item-tech-news-8"></a>
### [Detecting unreported random number generation in scientific papers](https://moreisdifferent.blog/p/detecting-random-number-generator) ⭐️ 5.0/10

A blog post by RachelF describes a forensic technique for detecting fabricated data in scientific papers by identifying patterns of unreported random number generation. The method flags papers that appear to use random numbers in analyses without disclosing the generator or seed, a practice that can indicate data fabrication. The post is a demonstration of the approach rather than a peer-reviewed validation, and it relies on AI assistance for some analysis steps.

hackernews · RachelF · Dec 11, 21:40 · [Discussion](https://news.ycombinator.com/item?id=50859662)

**「Why RNG disclosure matters」** Many computational studies use random number generators for simulations, resampling, or stochastic modeling, and the seed or generator choice can determine the reported results. When that step is not disclosed, readers cannot reproduce the analysis, and the resulting data may contain statistical regularities that can be examined forensically. This is distinct from broader numerical-fraud tests such as Benford&\#x27;s Law, which examine digit distributions rather than the generation process.

**「Impact」** For journal editors and research integrity officers, the technique offers a new screening tool, but its practical value depends on access to underlying data and code, which many papers do not provide.

**「Community Discussion」** Commenters debated the method&\#x27;s reliability: one argued that asking Claude for opinions undermines the scholarly tone, while another cautioned that detected patterns could come from legitimate Monte Carlo analyses rather than fraud. A third compared the approach to Benford&\#x27;s Law for detecting faked numbers.

**Tags**: `#research-integrity`, `#data-forensics`, `#scientific-fraud`, `#open-science`, `#computational-analysis`

---

<a id="item-tech-news-9"></a>
### [Hyprlabs shape-shifting delivery robot aims to eliminate delivery fees](https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/) ⭐️ 5.0/10

Hyprlabs, co-founded by former Zoox co-founder Tim Kentley-Klay, is developing a shape-shifting delivery robot, according to the report. The company says it is committed to a business model that eliminates delivery fees for customers. The announcement provides no technical specifications, availability, or performance data, so the robot&\#x27;s feasibility and timeline remain unverified.

rss · TechCrunch · Dec 12, 00:11

**「Background」** Tim Kentley-Klay, who co-founded Zoox in 2014 and was removed as CEO in 2018, is now behind Hyprlabs, which has unveiled Roobot, a delivery robot that can travel up to 25 mph, climb curbs, enter buildings, and fold into a compact mode; the company&\#x27;s model charges restaurants a flat 10% platform fee while customers pay no delivery fee. HyprLabs had earlier said it planned to build and operate its own robots, which Kentley-Klay described as a cross between &quot;R2-D2 and Sonic the Hedgehog.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://newsgather.com/news/zoox-co-founder-s-newest-project-is-a-shape-shifting-delivery-robot-e9dd9fdd6876ff8e950670caf843448a">Zoox co - founder ’s newest project is a shape - shifting delivery robot</a></li>
<li><a href="https://www.pressgaze.com/2026/01/21/hyprlabs-ai-race-build-autonomous-vehicles-faster">HyprLabs and the AI Race to Build Autonomous Vehicles Faster</a></li>
<li><a href="https://profile.lessie.ai/tim-kentley-klay">Tim Kentley - Klay : CEO at HYPR | Profile</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#autonomous delivery`, `#startup`, `#Zoox`, `#hardware`

---

<a id="item-tech-news-10"></a>
### [Jensen Huang faces congressional criticism over AI chip exports](https://techcrunch.com/2026/12/11/jensen-huang-had-another-bad-day-in-congress/) ⭐️ 5.0/10

NVIDIA CEO Jensen Huang faced renewed congressional criticism on December 11, with Rep. Pat Fallon telling reporters he did not know whether the company&\#x27;s actions amounted to &quot;criminal activity or just incredible negligence.&quot; The remarks came during a congressional hearing focused on AI chip exports, extending scrutiny of NVIDIA&\#x27;s export controls. Fallon offered no specific evidence or charges, and the quote does not establish any finding of wrongdoing.

rss · TechCrunch · Dec 11, 15:59

**「Background」** NVIDIA&\#x27;s AI chips have been a recurring subject of U.S. national-security scrutiny because of export-control concerns over China. Huang&\#x27;s latest appearance before the House Intelligence Committee was a classified hearing that ran nearly four hours, and lawmakers leaving it questioned his leadership and criticized the Trump administration&\#x27;s efforts to downplay the matter. This follows earlier congressional attention to Nvidia&\#x27;s China chip sales, which is why the TechCrunch report describes it as &quot;another bad day.&quot;

**「Impact」** The Nvidia scandal is already reshaping the chipmaker&\#x27;s business model. The broader US chip-control strategy is also drawing criticism from allies for alienating them rather than containing China.

<details><summary>References</summary>
<ul>
<li><a href="https://www.newsweek.com/jensen-huang-nvidia-testimony-pat-fallon-house-intelligence-12814571">Nvidia CEO Jensen Huang ’s Testimony Leaves Republican Pat ...</a></li>
<li><a href="https://techcrunch.com/2026/12/11/jensen-huang-had-another-bad-day-in-congress/">Jensen Huang had another bad day in Congress | TechCrunch</a></li>
<li><a href="https://www.wired.com/story/jensen-huangs-classified-testimony-enrages-members-of-house-intel-committee/">Jensen Huang ’s Classified Testimony Enrages Members of... | WIRED</a></li>
<li><a href="https://www.wired.com/story/the-nvidia-scandal-is-reshaping-the-chipmakers-business-model/">The Nvidia Scandal Is Reshaping the Chipmaker’s Business... | WIRED</a></li>
<li><a href="https://www.aljazeera.com/opinions/2026/12/11/us-chip-controls-are-alienating-allies-rather-than-containing-china">US chip controls are alienating allies rather than... | Al Jazeera</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#AI policy`, `#export controls`, `#Congressional hearing`, `#semiconductors`

---

<a id="item-tech-news-11"></a>
### [FAA reports record drone noise complaints as delivery drones expand](https://arstechnica.com/gadgets/2026/12/rise-of-us-delivery-drones-spurs-record-noise-complaints-diy-flight-trackers/) ⭐️ 5.0/10

The Federal Aviation Administration received a record number of drone noise complaints in 2026, according to FAA data cited by Ars Technica, as delivery drones from Amazon and Walmart drop off thousands of packages daily in a growing number of US neighborhoods. Residents describe the sound as comparable to flying lawnmowers or leaf blowers. In response, some people have begun building their own drone detectors and joining a crowdsourced effort to track drone flights, with DroneAware founder Daniel Taylor saying that delivery drones starting service in a neighborhood is likely driving the motivation to build a sensor in some communities. The article does not specify complaint counts or the number of affected cities.

rss · Ars Technica · Dec 11, 19:25

**「Background」** Commercial drone delivery has expanded across US cities, with Amazon and Walmart now dropping off thousands of packages daily in a growing number of neighborhoods. The FAA&\#x27;s noise-complaint data tracks the impact of these operations, and some residents have begun building their own drone detectors and contributing to DroneAware, a crowdsourced flight-tracking service.

**「Community monitoring response」** Residents facing new delivery-drone service now have a practical option beyond filing FAA complaints: building a sensor and contributing to DroneAware&\#x27;s crowdsourced flight tracking, which can document when and where drones operate in a neighborhood. This is a community-built monitoring effort rather than an FAA or regulatory tool, so its findings are not an official record of drone activity.

**Tags**: `#delivery drones`, `#FAA data`, `#noise complaints`, `#DIY drone tracking`, `#urban logistics`

---

<a id="item-tech-news-12"></a>
### [Kuaishou&\#x27;s Vision Design Agent: Multi-Agent and Human-AI Collaboration](https://www.infoq.cn/article/PdR8vDsy5Y5CFo6zMa53?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

At AICon Beijing, Kuaishou presented its Vision design agent, detailing a multi-agent architecture and human-AI collaboration practices. The talk describes how the agent coordinates multiple specialized sub-agents and integrates human feedback into the design workflow. No specific version, performance metrics, or availability were disclosed in the available source.

rss · InfoQ 人工智能 · Dec 12, 15:00

**「Background」** Multi-agent systems decompose complex tasks among specialized agents, while human-AI collaboration keeps a person in the loop for design decisions. Kuaishou&\#x27;s talk applies both patterns to its Vision design agent.

**Tags**: `#multi-agent systems`, `#human-AI collaboration`, `#AI agents`, `#design tools`, `#Kuaishou`

---

<a id="item-tech-news-13"></a>
### [InfoQ analysis: AI output evaluation needs domain knowledge](https://www.infoq.cn/article/H5K2ZsqZHIyT2mKm2E8C?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

An InfoQ analysis by Ben Linders argues that evaluating AI-generated output requires the evaluator to possess sufficient domain knowledge, rather than accepting results that merely &quot;look fine&quot; at a glance. The supplied item contains only the article&\#x27;s title and link, so the specific examples, evidence, and practical implications discussed in the full text cannot be verified from this source.

rss · InfoQ 人工智能 · Dec 12, 11:00

**「Context」** Ben Linders is an independent consultant focused on agile, lean, and continuous improvement practices for software development and AI platforms. Recent InfoQ coverage has raised the accountability question as AI writes code, noting that humans remain responsible for AI output even as roles such as PM, architect, and tester blur in small teams. This article addresses the verification side of that debate, asking whether a reviewer can judge AI-generated output without equivalent domain knowledge.

<details><summary>References</summary>
<ul>
<li><a href="https://proomt.com/s/infoq">InfoQ · proomt</a></li>
<li><a href="https://www.intelligentrelations.com/journalist/ben-linders/">Ben Linders - Journalist Profile - Intelligent Relations</a></li>

</ul>
</details>

**Tags**: `#AI evaluation`, `#LLM outputs`, `#software engineering`, `#human expertise`, `#InfoQ analysis`

---

<a id="item-tech-news-14"></a>
### [AICon Beijing Talk: Sandbox Runtime for Enterprise AI Agents](https://www.infoq.cn/article/5175ki1D34fEiKI2DBkY?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

AICon Beijing will host a conference talk on sandbox runtime for enterprise AI agents, covering deployment, state management, and cost governance. The article provides only a link to the talk and no technical details, so the specific runtime, version, or measured outcomes are not disclosed.

rss · InfoQ 人工智能 · Dec 12, 10:00

**「Background」** Sandboxed runtimes isolate AI agent execution from the host environment, but enterprise-scale use adds requirements for fast startup, persistent state, and cost control. The AICon Beijing talk frames the runtime kernel bottleneck behind hundred-millisecond delivery as the key deployment constraint, and the broader conference focus is on digital employee agents that must run stably in long-term, changing work scenarios.

<details><summary>References</summary>
<ul>
<li><a href="https://aicon.infoq.cn/2026/beijing/speaker/10969">汪翼－ AICon 北 京 2026 讲师</a></li>
<li><a href="https://infoai.cn/">infoAI · 每天3分钟，多视角看懂AI</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#sandboxing`, `#runtime`, `#enterprise`, `#cost governance`

---

<a id="item-tech-news-15"></a>
### [Tech Teams&\#x27; Role When Business Units Build AI Agents](https://www.infoq.cn/article/xPe4iaMpK3USmh5iTu0b?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

The article discusses what technology teams should do when business units build their own AI agents, based on a Quick co-creation experiment. However, the provided source content contains no substantive details, so the specific recommendations, experiment design, and outcomes are not available.

rss · InfoQ 人工智能 · Dec 11, 15:37

**「Background」** The article discusses a situation in which business units are building their own AI agents, and examines what the technical team should do in response, based on a Quick co-creation experiment.

**Tags**: `#AI agents`, `#organizational strategy`, `#software engineering`, `#InfoQ`

---

<a id="item-tech-news-16"></a>
### [NASA restores Voyager 1 data link after month-long silence](https://arstechnica.com/space/2026/12/voyager-1-stopped-communicating-so-nasa-tried-turning-it-off-and-on-again/) ⭐️ 4.0/10

NASA restored communications with Voyager 1 on December 10, 2026, after the spacecraft stopped transmitting science and engineering data on November 14. The probe continued to send a carrier signal during the outage, but the data link was silent for nearly a month. The mission team has now begun gathering information about the health of the 1977-launched spacecraft, which is the farthest human-made object from Earth. This is not the first such interruption, and the spacecraft&\#x27;s age makes any technical issue a concern.

rss · Ars Technica · Dec 11, 20:07

**「Background」** Voyager 1, launched in September 1977, communicates with Earth via radio signals received by large ground-based dishes. The spacecraft is the farthest human-made object from Earth, which makes its data link the only way engineers can monitor its health.

**Tags**: `#space exploration`, `#NASA`, `#Voyager 1`, `#spacecraft`, `#hardware`

---

<a id="item-tech-news-17"></a>
### [AICon Beijing Talk on Digital Employee Agent Architecture](https://www.infoq.cn/article/EL2XLV18hFXzxo9WIqo2?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

This item is a conference-related article from AICon Beijing \(AICon 全球人工智能开发与应用大会\) on the architecture design and deployment practice of &quot;digital employee&quot; AI agents built for long-running work that keeps changing over time. The supplied content consists only of a link to the original InfoQ article, with no technical details, component names, versions, or measured results included. As a result, the specific architectural decisions, implementation approach, and any claimed outcomes cannot be verified from what was provided.

rss · InfoQ 人工智能 · Dec 12, 12:00

**「Background」** A related AICon 北京 session has recently focused on Context Gateway and long-running digital employees, exploring next steps in agent memory and context engineering. This conference item addresses the architecture and deployment of digital employee agents for evolving, long-term work, building on that ongoing discussion.

<details><summary>References</summary>
<ul>
<li><a href="https://www.infoq.cn/article/YTGHxcabs0RI3btLIUxm">火山引擎 Agent -Native 团队的上下文管理 实 践 ｜ AICon 北 京 - InfoQ</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#software architecture`, `#enterprise automation`, `#LLM systems`, `#AICon`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Kraken parent offered $2 billion for FalconX](https://www.coindesk.com/business/2026/12/07/kraken-owner-payward-offered-to-buy-falconx-for-around-usd2-billion-last-year) ⭐️ 7.0/10

Kraken&\#x27;s parent company Payward offered to acquire crypto prime broker FalconX for about $2 billion last year, according to CoinDesk.

rss · CoinDesk · Dec 11, 16:03

**「Background」** Payward, Kraken&\#x27;s parent company, approached crypto prime broker FalconX in late 2025 with an initial bid of about $2 billion, which FalconX rejected as too low before pursuing a higher valuation.

**「Impact on institutional crypto trading」** If completed, the deal would combine Kraken&\#x27;s exchange with FalconX&\#x27;s prime brokerage, potentially reshaping institutional crypto trading infrastructure for hedge funds and asset managers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/12/07/kraken-owner-payward-offered-to-buy-falconx-for-around-usd2-billion-last-year">Kraken owner Payward offered to buy FalconX for around $ 2 billion ...</a></li>
<li><a href="https://www.tokenpost.com/news/business/73475">FalconX Rejected Payward ’s About $ 2 Billion Takeover... | TokenPost</a></li>
<li><a href="https://www.falconx.io/">FalconX : Largest Institutional Crypto Prime Brokerage</a></li>
<li><a href="https://bravenewcoin.com/insights/falconx-acquires-21shares-in-major-crypto-industry-deal">FalconX Acquires 21Shares in Major Crypto ... - Brave New Coin</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#M&amp;A`, `#Kraken`, `#FalconX`, `#prime brokerage`

---

<a id="item-finance-news-2"></a>
### [Netflix to pay $3.5 billion for U.S. World Cup rights](https://www.marketwatch.com/story/netflixs-world-cup-deal-shows-its-getting-serious-about-sports-but-analysts-question-the-payoff-7070ba76?mod=mw_rss_topstories) ⭐️ 7.0/10

Netflix has agreed to pay at least $3.5 billion for U.S. broadcast rights to upcoming men&\#x27;s World Cup tournaments, according to reports, a move that some analysts question as potentially too costly.

rss · MarketWatch · Dec 12, 14:22

**「Background」** The reported deal would give Netflix exclusive U.S. rights to the 2030 and 2034 men&\#x27;s World Cups in English and Spanish, after it outbid Fox Sports in an auction for a price estimated at $3.5 billion to $4 billion.

**「Impact on sports broadcasters and Netflix investors」** Netflix&\#x27;s reported $3.5 billion-plus outlay for U.S. World Cup rights moves two tournaments from traditional broadcasters to a streaming platform, squeezing rival bidders Amazon, Fox and Univision and raising the bar for Netflix to turn live sports into subscriber growth.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/11/business/netflix-fifa-world-cup-media-rights.html">Netflix Is Said to Pay More Than $ 3 . 5 Billion for U.S. World Cup ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-11/netflix-wins-rights-to-fifa-men-s-world-cup-outbidding-fox">Netflix Secures FIFA Men’s World Cup Streaming Rights ... - Bloomberg</a></li>
<li><a href="https://btw.co/node/13321514/netflix-world-cup/">Netflix World Cup Trending #37 - Break The Web</a></li>
<li><a href="https://www.cnbc.com/2026/12/11/netflix-outbids-amazon-fox-univision-for-us-rights-to-2030-2034-world-cups.html">Netflix outbids Amazon, Fox for U.S. rights to 2030, 2034 World Cups</a></li>

</ul>
</details>

**Tags**: `#Netflix`, `#World Cup`, `#sports broadcasting`, `#media rights`, `#streaming`

---

<a id="item-finance-news-3"></a>
### [US lawmaker seeks to overturn CFTC event contracts rule](https://cointelegraph.com/news/us-lawmaker-seeks-overturn-cftcs-new-prediction-market-rule?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Rep. Dina Titus is seeking to overturn the CFTC&\#x27;s entire event contracts rule, arguing it undermines state and tribal authority over sports betting.

rss · Cointelegraph · Dec 11, 21:52

**「Background」** The CFTC finalized its event contracts rule on Dec. 4, setting a framework that allows prediction market platforms such as Kalshi and Polymarket to list certain sports event contracts. Rep. Titus&\#x27;s resolution would overturn that rule, arguing it lets prediction markets bypass state and tribal gambling laws.

**「Potential impact」** If the joint resolution passes, it would void the CFTC&\#x27;s event contracts rule, affecting prediction market operators and state and tribal sports betting regulators.

<details><summary>References</summary>
<ul>
<li><a href="https://lustich.com/en/news/nevada-rep-dina-titus-to-file-resolution-to-overturn-ctfc-sports-event-rulemakin">US Representative Titus Fights Sports Betting on Prediction Markets</a></li>
<li><a href="https://newisty.com/blog/us-lawmaker-seeks-to-overturn-cftcs-prediction-market-rule">US lawmaker seeks to overturn CFTC &#x27;s prediction market rule</a></li>
<li>Congresswoman Titus Seeks to Overturn New CFTC Rule ...</li>
<li>CFTC Finalizes Public Interest Framework for Prediction Markets</li>
<li><a href="https://newisty.com/blog/us-lawmaker-seeks-to-overturn-cftcs-prediction-market-rule">US lawmaker seeks to overturn CFTC &#x27;s prediction market rule - Newisty</a></li>

</ul>
</details>

**Tags**: `#CFTC`, `#prediction markets`, `#regulation`, `#sports betting`, `#policy`

---

<a id="item-finance-news-4"></a>
### [Ledger expands security patches to seven more apps after Bitcoin Taproot vulnerability](https://cointelegraph.com/news/ledger-finds-seven-apps-affected-private-key-vulnerability-bitcoin?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Ledger has expanded its security updates to seven more applications, including Kaspa and Qtum, following the disclosure of a Bitcoin Taproot private key vulnerability.

rss · Cointelegraph · Dec 11, 19:59

**「Background」** The update follows the earlier disclosure of a private key vulnerability affecting Bitcoin&\#x27;s Taproot feature, an upgrade that enables more complex transaction types.

**Tags**: `#crypto-security`, `#hardware-wallet`, `#vulnerability-disclosure`, `#Ledger`, `#Bitcoin`

---

<a id="item-finance-news-5"></a>
### [Goldman Sachs withdraws Bitcoin income ETF filing after NEOS acquisition](https://cointelegraph.com/news/goldman-sachs-withdraws-bitcoin-income-etf-after-acquisitions?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

Goldman Sachs asked the SEC to withdraw its Bitcoin Premium Income ETF filing, eight days after completing its acquisition of NEOS Investments, as the newly acquired Bitcoin funds face shrinking assets and payouts.

rss · Cointelegraph · Dec 11, 17:05

**「Background」** Goldman Sachs withdrew the filing eight days after completing its acquisition of NEOS Investments, which already offers competing crypto income funds, and after seven prior delays.

**「Impact on investors」** The withdrawal leaves Goldman&\#x27;s roughly $1 billion NEOS Bitcoin covered-call fund as its sole Bitcoin income vehicle, consolidating investor exposure under the bank&\#x27;s management instead of launching a competing product.

<details><summary>References</summary>
<ul>
<li><a href="https://news.bitcoin.com/finance/goldman-sachs-abandons-plans-launch-bitcoin-premium-income-etf/">Goldman Sachs Abandons Plans to Launch Bitcoin Premium ...</a></li>
<li><a href="https://www.salalatimes.com/article/goldman-sachs-withdraws-bitcoin-income-etf-filing-after-neos-deal">Goldman Sachs Withdraws Bitcoin Income ETF Filing After NEOS ...</a></li>
<li><a href="https://mycryptoparadise.com/goldman-sachs-neos-deal-validates-bitcoin-s-trajectory/">Goldman Sachs &#x27; NEOS Deal Validates Bitcoin &#x27;s Trajectory</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#ETF`, `#Goldman Sachs`, `#institutional investment`, `#M&amp;A`

---

<a id="item-finance-news-6"></a>
### [Ledger confirms Bitcoin app flaw; BitGo CEO sees quick recovery from Satoshi dump](https://www.theblock.co/newsletters/the-daily/2026-12-12-ledger-confirms-bitcoin-app-flaw-bitgo-ceo-a-satoshi-coin-dump-more-crypto-news-455016) ⭐️ 5.0/10

Ledger confirmed a flaw in its Bitcoin app, and BitGo&\#x27;s CEO said bitcoin would likely recover &\#x27;pretty fast&\#x27; from a hypothetical sale of Satoshi Nakamoto&\#x27;s coins.

rss · The Block · Dec 12, 05:40

**「Background」** Ledger&\#x27;s flaw affects older versions of its Bitcoin app, where a signing error could expose the secret keys of heavily used Taproot addresses — Taproot being a bitcoin upgrade that lets users hide transaction details — while recovery phrases and non-Taproot addresses are not affected. Galaxy put the exposure at 1,211 BTC.

<details><summary>References</summary>
<ul>
<li><a href="https://decrypt.co/384994/ledger-users-urged-to-move-taproot-bitcoin-after-researcher-flags-key-exposure-flaw">Ledger Confirms Taproot Flaw in Older Bitcoin App , Urges... - Decrypt</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#digital assets`, `#security`, `#market commentary`, `#newsletter`

---

<a id="item-finance-news-7"></a>
### [Congress averts shutdown, but budget battles loom next year](https://www.marketwatch.com/story/congress-looks-poised-to-avert-a-government-shutdown-but-get-ready-for-more-budget-battles-next-year-d05192e5?mod=mw_rss_topstories) ⭐️ 5.0/10

Congress avoided a government shutdown, but budget battles are expected next year as Democrats take control of Congress and prepare to spar with President Donald Trump.

rss · MarketWatch · Dec 12, 14:23

**「Background」** Congress averted the shutdown by passing a stopgap spending bill, or continuing resolution, before the December 11 funding deadline, keeping agencies funded at current levels. Democrats&\#x27; takeover of Congress next year will create a divided government with President Trump, setting up the new budget fights.

**「Impact」** Democrats&\#x27; plans to challenge Trump&\#x27;s spending agenda and repeal his tariffs after taking control of Congress in January could affect federal agencies and importers.

<details><summary>References</summary>
<ul>
<li><a href="https://nypost.com/2026/12/11/us-news/government-shutdown-2026-live-updates/">Government shutdown 2026 : Live updates</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/11/will-the-us-government-shut-down-heres-what-to-know">Will the US government shut down ? Here’s what to know | Al Jazeera</a></li>
<li><a href="https://www.nytimes.com/2026/12/11/business/trump-tariffs-democrats.html">Democrats Eye Ways to Repeal Trump ’s Tariffs and Restrict Trade War</a></li>
<li><a href="https://www.yahoo.com/news/politics/live/government-shutdown-live-updates-congress-struggles-to-reach-a-deal-with-2-days-left-before-funding-lapses-170327490.html">Government shutdown live updates: Congress on track to avoid...</a></li>

</ul>
</details>

**Tags**: `#fiscal policy`, `#government shutdown`, `#budget`, `#Congress`, `#politics`

---

<a id="item-finance-news-8"></a>
### [Waller: Tokenized assets still need trust, CBDCs &\#x27;a solution searching for a problem&\#x27;](https://www.theblock.co/news/defi/2026-12-11-feds-waller-says-defi-crypto-bros-cant-escape-the-need-for-trust-454916) ⭐️ 4.0/10

Fed Governor Christopher Waller said tokenized assets still depend on trust, laws, and governance, and called central bank digital currencies &\#x27;a solution searching for a problem.&\#x27;

rss · The Block · Dec 11, 20:16

**「Background」** Waller, speaking at the Atlantic Council&\#x27;s 2026 Transatlantic Geoeconomics Forum, reiterated concerns he raised in a November 2026 speech on payments, where he asked who bears responsibility when fraudsters exploit smart contracts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/fed-governor-waller-defi-can-t-avoid-trust-tokenization-requires-trust">Fed Governor Waller : DeFi Cannot Avoid Trust ... | KuCoin</a></li>
<li><a href="https://www.federalreserve.gov/newsevents/speech/waller20261117a.htm">Speech by Governor Waller on payments - Federal Reserve Board</a></li>

</ul>
</details>

**Tags**: `#Fed policy`, `#DeFi`, `#CBDC`, `#crypto regulation`, `#tokenized assets`

---

<a id="item-finance-news-9"></a>
### [TD Cowen cuts end-2027 bitcoin forecast to $104,000](https://www.theblock.co/news/markets/2026-12-11-td-cowen-cuts-year-end-2027-bitcoin-forecast-to-104000-lowers-crypto-treasury-stock-targets-after-quantum-selloff-454733) ⭐️ 4.0/10

TD Cowen, a brokerage, cut its end-2027 bitcoin forecast to about $104,000 and lowered price targets on five crypto treasury stocks, following a quantum-related selloff.

rss · The Block · Dec 11, 15:39

**「Background」** TD Cowen&\#x27;s earlier end-2027 bitcoin target was $132,750, so the new $104,000 figure represents a cut of roughly a third. The revision follows a selloff in which bitcoin fell toward the low $40,000s on fears that quantum computers could break the cryptography securing it, leaving the coin near a record losing streak.

<details><summary>References</summary>
<ul>
<li><a href="https://en.coinotag.com/td-cowen-cuts-bitcoin-btc-2027-target-to-104038">TD Cowen Cuts Bitcoin (BTC) 2027 Target to $104,038 - COINOTAG</a></li>
<li><a href="https://www.itechguides.com/td-cowens-lance-vitanza-bitcoin-target-of-132750-for-2027-and-mstr-outlook/">TD Cowen Bitcoin Forecast : $132,750 by 2027 ; MSTR Target ...</a></li>
<li><a href="https://www.coindesk.com/markets/2026/12/11/bitcoin-nears-record-losing-streak-as-quantum-computing-ai-selloff-weigh-on-crypto">Bitcoin is close to setting a record 10th straight weekly loss</a></li>
<li><a href="https://coincodex.com/article/96723/will-bitcoin-recover-quantum-computing-scare/">Will Bitcoin Recover from Its Crash? Understanding the Quantum ...</a></li>

</ul>
</details>

**Tags**: `#bitcoin`, `#cryptocurrency`, `#forecast`, `#TD Cowen`, `#crypto treasury stocks`

---

<a id="item-finance-news-10"></a>
### [MarketWatch: Three Market Areas Holding Up During Tech Selloff](https://www.marketwatch.com/story/the-next-stock-market-winners-are-already-revealing-themselves-heres-where-to-look-4246d8f4?mod=mw_rss_topstories) ⭐️ 4.0/10

MarketWatch analyst Robert Ross argues that three areas of the market are showing surprising strength during a technology selloff, pointing to potential future winners. The article is an opinion piece that does not name specific companies or provide concrete figures, so it offers a directional view rather than verifiable data.

rss · MarketWatch · Dec 12, 13:30

**「Background」** Technology stocks have been selling off after disappointing earnings from major tech companies raised concerns about the pace of AI spending, while small-cap and value stocks have recently absorbed some of that selling pressure.

**「Impact」** Investors rotating out of technology and chip stocks are shifting capital into energy, defensive sectors, and small caps, which could cushion portfolios that were heavily weighted toward tech but offers no guarantee of a lasting trend.

<details><summary>References</summary>
<ul>
<li><a href="https://www.marketwatch.com/story/the-selloff-in-tech-stocks-is-shifting-into-overdrive-afb50975">The selloff in tech stocks is shifting into overdrive - MarketWatch</a></li>
<li><a href="https://andramarkets.com/reports/2026-10-29/">Mega-cap tech sells off , small caps and value pick up the slack: Andra...</a></li>
<li><a href="https://www.interactivecrypto.com/spy-slides-as-tech-stocks-falter-amid-sector-rotation-to-energy-and-defensive-plays-jul-2026">SPY Slides as Tech Stocks Falter Amid Sector Rotation to Energy...</a></li>
<li><a href="https://nbot.ai/curator/o0h8bpi2/highlights/sector-rotation-banks-energy-2026">Monday’s breadth improves, but durable sector rotation is... | nbot.ai</a></li>
<li><a href="https://www.stl.news/u-s-stocks-finish-mixed-as-technology-selloff-weighs/">U.S. Stocks Finish Mixed as Technology Selloff Weighs on Markets ...</a></li>

</ul>
</details>

**Tags**: `#stock market`, `#technology selloff`, `#sector rotation`, `#market analysis`, `#investment strategy`

---