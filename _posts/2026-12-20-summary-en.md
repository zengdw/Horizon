---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 43 items, 20 important content pieces were selected

---

**Technology News**
1. [MITNC-1.0: MIT license variant that bars Claude from using the code](#item-tech-news-1) ⭐️ 7.0/10
2. [Researchers report Claude Opus 5.5 refusing biology-adjacent coding tasks](#item-tech-news-2) ⭐️ 7.0/10
3. [How datasette.io and its Advent calendar are built on Datasette](#item-tech-news-3) ⭐️ 7.0/10
4. [A Blind Programmer&\#x27;s Account of How Code Feels to Read](#item-tech-news-4) ⭐️ 6.0/10
5. [Avoid Claude API rates with cheaper models and subscription juggling](#item-tech-news-5) ⭐️ 6.0/10
6. [Uber Rebuilds Advertising Marketplace on Modular Architecture and Isolated Clusters](#item-tech-news-6) ⭐️ 6.0/10
7. [New Diné weaving depicts LM100 voltage regulator chip](#item-tech-news-7) ⭐️ 5.0/10
8. [Cegłowski: AI coding users and text-only users split on AI&\#x27;s value](#item-tech-news-8) ⭐️ 5.0/10
9. [FAA whistleblower says SMART AI rollout confuses air traffic controllers](#item-tech-news-9) ⭐️ 5.0/10
10. [Xteink X4 Classic review: capable $59 mini e-reader, but app store adds distraction](#item-tech-news-10) ⭐️ 5.0/10
11. [Mobile AI Cost and Latency: Local vs. Paid Inference](#item-tech-news-11) ⭐️ 5.0/10
12. [Building a Reliable Telematics Pipeline with Smartphone Sensors](#item-tech-news-12) ⭐️ 5.0/10
13. [Claudnt: A novelty chatbot that refuses every request](#item-tech-news-13) ⭐️ 4.0/10
14. [AI claimed to solve BSD rank conjecture, but proof unverified](#item-tech-news-14) ⭐️ 4.0/10

**Financial News**
1. [Hylo depositors lose $9.9 million after auditor&\#x27;s pricing flaw warning](#item-finance-news-1) ⭐️ 6.0/10
2. [Bitcoin rises 6% to $47,000](#item-finance-news-2) ⭐️ 6.0/10
3. [Tether says it can increase USDT backing amid reserve scrutiny](#item-finance-news-3) ⭐️ 5.0/10
4. [Audited DeFi Protocols Panoptic and EVAA Lose Over $1.5 Million in Exploits](#item-finance-news-4) ⭐️ 5.0/10
5. [Gala Games loses $4.5 million in exploit linked to Fusionist attack](#item-finance-news-5) ⭐️ 5.0/10
6. [Canton Network Activates Post-Quantum Signatures](#item-finance-news-6) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [MITNC-1.0: MIT license variant that bars Claude from using the code](https://github.com/the-shop/mitnc) ⭐️ 7.0/10

The MITNC-1.0 license is a new MIT-derived license that adds an explicit restriction on Claude&\#x27;s use of the code, published as a community response to Anthropic&\#x27;s AI refusing to work on biology-adjacent code. It is framed as a statement of intent rather than a legally tested instrument, and the source material does not establish that it has been adopted by any project or that it carries enforceable effect. The license is hosted at github.com/the-shop/mitnc and was discussed on Hacker News.

hackernews · grej · Dec 19, 16:14 · [Discussion](https://news.ycombinator.com/item?id=50966598)

**「Background」** Anthropic&\#x27;s Claude models have been reported to refuse &quot;biology-adjacent&quot; code, prompting community criticism and related discussions on Hacker News. The MLQ.ai article notes the license was published after Anthropic&\#x27;s research block.

**「Impact on developers and compatibility」** Developers who adopt MITNC-1.0 will make their code off-limits to Anthropic&\#x27;s Claude, a deliberate compatibility restriction that follows Claude Opus 5.5&\#x27;s \[bio\] safety flags on benign biology-adjacent code \(tool-3-1, tool-3-2, tool-3-3\). Projects that rely on Claude for code generation or analysis cannot incorporate MITNC-1.0-licensed code without violating the license terms, so teams should verify license compatibility before mixing it with Claude-dependent tooling. The restriction is a direct response to reports that Claude Opus 5.5 refused healthy-donor blood-cell analysis and other benign bioinformatics tasks, which Anthropic says it is working to reduce \(tool-3-1, tool-3-2, tool-3-3\).

**「Community discussion」** Commenters split on whether the license is useful: one likens it to Douglas Crockford&\#x27;s &quot;used for Good, not Evil&quot; clause and argues such licenses exist as statements rather than legal tools, while another criticizes the MIT base and urges copyleft instead. Others draw parallels to Stuart Semple&\#x27;s anti-Anish Kapoor black paint and note AGPL&\#x27;s advantage in preventing unilateral corporate consumption of open source work.

<details><summary>References</summary>
<ul>
<li>Developers publish &#x27;MIT + No Claude&#x27; license after Anthropic research block | MLQ.ai</li>
<li>Tell HN: Opus 5.5 refuses to work on any &quot;biology-adjacent&quot; code | Hacker News</li>
<li>2 months fine, then [bio]: Claude flagged blood-cell code — wpnews</li>
<li>Claude Opus 5.5 Flags Benign Biology Code With &#x27;[bio]&#x27; Safety Error — TechNewsReel</li>

</ul>
</details>

**Tags**: `#license`, `#AI ethics`, `#Anthropic`, `#open source`, `#MIT license`

---

<a id="item-tech-news-2"></a>
### [Researchers report Claude Opus 5.5 refusing biology-adjacent coding tasks](https://news.ycombinator.com/item?id=50968353) ⭐️ 7.0/10

A biomedical postdoc reports that Claude Opus 5.5 began refusing to work on their machine-learning-for-biology code, returning only a message that safeguards flagged the session with a &quot;\[bio\]&quot; detail, even though the work involved steady-state data from healthy donors. The same user says the refusal also blocked a generic bioinformatics grant-proposal task, while Fable 5.2 continued to work. This is a single anecdotal account from a Hacker News post; Anthropic has not confirmed the cause or scope of the behavior, and the reporter notes the quality decline appeared within a few days after roughly two months of use under a discounted &quot;Claude For Science&quot; subscription.

hackernews · f6v · Dec 19, 18:29

**「Background」** Anthropic&\#x27;s Claude For Science program offers scientific teams a heavily discounted Pro subscription, which the user&\#x27;s biomedical research group adopted after previously using OpenAI and OpenCode. The user reports the service worked well for about two months before Opus 5.5 began flagging biology-adjacent coding and research tasks with a &\#x27;\[bio\]&\#x27; safeguard message.

**「Impact」** Researchers using Opus 5.5 for biology-adjacent coding may find their sessions flagged and downgraded, as Anthropic documents that Opus 5.5 applies the same biology safeguards as Fable 5.1. The reported experience suggests even routine analysis of healthy donor data can trigger the safeguard, disrupting scientific workflows.

**「Community discussion」** Commenters offer competing explanations rather than a settled cause: one argues Anthropic is gating valuable capabilities such as biopharma deep-learning training behind enterprise contracts, while an AI-IT staffer at an R1 university describes Claude as intermittently unusable for bio and chemistry work since Fable 5, calling the unreliability the real problem and saying a &quot;certified researcher&quot; option that should lift bio/chem safeguards is effectively a black hole. Others report Claude blocking even requests to check Anthropic&\#x27;s own published research conjectures, but these remain unverified user reports rather than confirmed policy.

<details><summary>References</summary>
<ul>
<li>Introducing Claude Opus 5.5 \ Anthropic</li>
<li>Claude Opus \ Anthropic</li>

</ul>
</details>

**Tags**: `#AI coding assistants`, `#model safety safeguards`, `#scientific computing`, `#Anthropic Claude`, `#research workflows`

---

<a id="item-tech-news-3"></a>
### [How datasette.io and its Advent calendar are built on Datasette](https://simonwillison.net/2026/Dec/19/datasette-io/) ⭐️ 7.0/10

Simon Willison&\#x27;s Advent Day 19 video and post explain how datasette.io is built on Datasette, including the new Advent calendar and video transcript pages. The post describes the Baked Data pattern as the architectural approach and explains that transcript pages are generated using MacWhisper for speech-to-text and Claude Code for processing. The simonw/datasette.io repository is available on GitHub for reference.

rss · Simon Willison · Dec 19, 23:56

**「The Baked Data pattern」** Datasette is an open-source tool for exploring and publishing SQLite databases as a web interface, and datasette.io is the site that hosts and documents it. The post builds on the &quot;Baked Data&quot; architectural pattern, in which a site&\#x27;s content is generated ahead of time into static files rather than queried live, so that pages can be served quickly and cheaply while still being backed by a real database.

**Tags**: `#datasette`, `#web architecture`, `#open source`, `#AI tooling`, `#baked data`

---

<a id="item-tech-news-4"></a>
### [A Blind Programmer&\#x27;s Account of How Code Feels to Read](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 6.0/10

A first-person essay by mwcampbell describes how blind programmers perceive code, drawing on the author&\#x27;s own experience rather than presenting a new tool, benchmark, or product release. The piece is accompanied by community discussion of assistive technologies such as Emacspeak, JAWS, and NVDA, and by anecdotes from other blind engineers about their daily coding setups. It is a personal account and accessibility commentary, not a technical breakthrough or independently measured result.

hackernews · mwcampbell · Dec 19, 14:10 · [Discussion](https://news.ycombinator.com/item?id=50965110)

**「Background」** Blind developers typically read code through screen readers that convert text into speech or braille, and they often rely heavily on the command line and plain-text editors. Emacspeak, a screen-reader mode for Emacs, is a well-known example of tooling built specifically for this workflow.

**「Community discussion」** Commenters shared their own experiences rather than evaluating the essay: one recalled T. V. Raman&\#x27;s Emacspeak setup at Google, another described pair programming with a blind Amish sysadmin, and a blind AI researcher noted he prefers JAWS over NVDA because switching screen readers costs him efficiency. One reader asked for higher-fidelity audio of the essay&\#x27;s voice-over clips, saying the sampling-rate distortion made them hard to understand.

**Tags**: `#accessibility`, `#screen readers`, `#programming`, `#blind developers`, `#assistive technology`

---

<a id="item-tech-news-5"></a>
### [Avoid Claude API rates with cheaper models and subscription juggling](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) ⭐️ 6.0/10

The blog post advises developers to avoid Claude&\#x27;s usage-based API rates by routing work to cheaper models and juggling multiple monthly subscriptions. Commenters report that maintaining several monthly plans costs far less than usage pricing, keeps spend predictable, and that switching accounts mid-session works seamlessly. The analysis uses Artificial Analysis cost-per-task scores, a metric commenters caution may not reflect real-world usage.

hackernews · lukasschwab · Dec 19, 22:47 · [Discussion](https://news.ycombinator.com/item?id=50971112)

**「Background」** Claude&\#x27;s API usage-based pricing charges per token, and Claude models typically use many more tokens than cheaper alternatives to complete the same work, making them more expensive per unit of work. Cheaper model configurations can match or exceed Claude&\#x27;s Intelligence Index score at a fraction of the cost.

**「Impact」** Developers who use Claude heavily can cut costs by maintaining multiple monthly subscriptions and switching accounts instead of paying usage-based rates, a strategy commenters report as both cheaper and more predictable.

**「Community Discussion」** Commenters report that juggling multiple monthly plans costs far less than usage pricing and that switching accounts mid-session works seamlessly. One commenter argues the analysis&\#x27;s cost-per-task metric does not reflect real-world usage, since models may behave differently on benchmark questions.

<details><summary>References</summary>
<ul>
<li>Don’t Pay Claude API Rates</li>

</ul>
</details>

**Tags**: `#LLM`, `#API pricing`, `#cost optimization`, `#OpenRouter`, `#Claude`

---

<a id="item-tech-news-6"></a>
### [Uber Rebuilds Advertising Marketplace on Modular Architecture and Isolated Clusters](https://www.infoq.cn/article/7QwoNFONhuBDGP4amrPW?utm_source=rss&amp;utm_medium=article) ⭐️ 6.0/10

InfoQ&\#x27;s Chinese edition reports that Uber rebuilt its advertising marketplace around a modular architecture and isolated clusters, according to a case study by Leela Kumili published 20 December 2026. The supplied RSS feed contains only a link to the article and no body text, so the specific design decisions, component boundaries, and any measured outcomes cannot be verified from this source. The report is presented as a systems-engineering case study rather than an announced product release or independently measured result.

rss · InfoQ 人工智能 · Dec 20, 11:00

**「Context」** In a distributed system, a modular architecture partitions functionality into independently owned and deployable units, while isolated clusters run separate groups of services on dedicated infrastructure so that load or failure in one area does not propagate to another. Advertising marketplaces are a common candidate for this pattern because bidding, serving, and billing traffic can spike independently and must not take down shared services.

**Tags**: `#distributed-systems`, `#microservices`, `#advertising-platforms`, `#Uber`, `#architecture`

---

<a id="item-tech-news-7"></a>
### [New Diné weaving depicts LM100 voltage regulator chip](http://www.righto.com/2026/12/navajo-chip-weaving-lm100.html) ⭐️ 5.0/10

A new blog post by Ken Shirriff documents a Diné weaving by Marilou Schultz that depicts the LM100 voltage regulator chip, the latest in her series of computer-chip textiles that includes earlier Pentium and 555 timer weavings. The post presents the weaving as an intersection of traditional Diné art and semiconductor technology, but it is a cultural documentation rather than a technical development or product release.

hackernews · todsacerdoti · Dec 19, 17:58 · [Discussion](https://news.ycombinator.com/item?id=50967977)

**「Background」** Marilou Schultz has been weaving Diné textiles that reproduce the patterns of integrated circuits, including earlier works depicting a 555 timer and a Pentium processor. Her practice connects traditional Navajo weaving to semiconductor technology, and the historical link is concrete: in the 1960s, Fairchild employed Navajo workers to assemble chips in Shiprock, New Mexico. This new LM100 weaving continues that series.

**「Community Discussion」** Commenters pointed to Schultz&\#x27;s earlier chip weavings \(Pentium, 555 timer\) as context for the new LM100 piece, and several shared experiences seeing her work in person at the National Gallery and documenta 14. The blog&\#x27;s author was also present in the thread to answer questions about the weaving and chips.

<details><summary>References</summary>
<ul>
<li><a href="https://www.thisiscolossal.com/2024/11/marilou-schultz-replica-of-a-chip/">Marilou Schultz Weaves Computer Processor Patterns in Traditional...</a></li>
<li><a href="https://www.artnews.com/art-in-america/features/marilou-schultz-candice-hopkins-hessel-museum-dine-weaving-1234790145/">Marilou Schultz Has Merged Diné Weaving &amp; Digital Worlds Since the...</a></li>
<li><a href="https://www.righto.com/2025/09/marilou-schultz-navajo-555-weaving.html">A Navajo weaving of an integrated circuit: the 555 timer</a></li>

</ul>
</details>

**Tags**: `#art`, `#computer chips`, `#weaving`, `#technology`, `#culture`

---

<a id="item-tech-news-8"></a>
### [Cegłowski: AI coding users and text-only users split on AI&\#x27;s value](https://simonwillison.net/2026/Dec/19/maciej-ceglowski/) ⭐️ 5.0/10

Simon Willison shares a passage from Maciej Cegłowski&\#x27;s account of an AI summit describing a sharp divide between participants who used AI coding assistants in their work and those who had only interacted with AI in text. Cegłowski reports that anyone who wrote code or massaged data with AI help was &quot;completely persuaded&quot; AI was a transformative technology, while participants in the humanities and social sciences were more inclined to dismiss it as an overhyped engine for turning mass copyright violations into bad student writing. He adds that it was hard to argue across this code/text divide without sounding condescending or like a cult member. The post is a quotation and personal observation rather than a measured finding, so the divide reflects Cegłowski&\#x27;s account of one event rather than independently verified evidence.

rss · Simon Willison · Dec 19, 21:53

**「Background」** Maciej Cegłowski&\#x27;s &\#x27;Notes From Atop the AI Summit&\#x27; describes a divide between summit participants who used AI coding assistants in their work and those who had only interacted with them in text, with the former viewing AI as transformative and the latter more skeptical.

**Tags**: `#AI coding assistants`, `#software engineering`, `#AI industry commentary`, `#human-AI interaction`

---

<a id="item-tech-news-9"></a>
### [FAA whistleblower says SMART AI rollout confuses air traffic controllers](https://techcrunch.com/2026/12/19/faa-whistleblower-says-ai-rollout-is-leaving-air-traffic-controllers-confused-and-frustrated/) ⭐️ 5.0/10

An FAA air traffic controller alleged that the &quot;hasty integration&quot; of an AI tool called the SMART system has left colleagues &quot;confused and frustrated.&quot; The complaint, reported by TechCrunch, provides no technical details, system description, or evidence, so the claim remains an unverified allegation rather than an independently confirmed outcome.

rss · TechCrunch · Dec 19, 20:43

**「Background」** The FAA&\#x27;s SMART system is an AI-enhanced tool introduced to cut flight delays and offset air traffic controller staffing shortages, according to reports. The whistleblower went public in a letter to Congress, and the complaint follows the agency&\#x27;s rapid rollout of the system.

<details><summary>References</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/18/nx-s1-6082261/faa-whistleblower-ai-safety-risk">Whistleblower warns FAA ’s ‘hasty’ rollout of AI tool puts flying... : NPR</a></li>
<li><a href="https://gizmodo.com/whistleblower-says-faas-ai-tools-are-making-flying-more-dangerous-2000854394">Whistleblower Says FAA &#x27;s AI Tools Are Making Flying More Dangerous</a></li>
<li><a href="https://www.haiai123.com/en/hot/14634">Air traffic controller testifies FAA &#x27;s new AI tool... - HaiAi123</a></li>

</ul>
</details>

**Tags**: `#AI`, `#air traffic control`, `#FAA`, `#safety-critical systems`, `#whistleblower`

---

<a id="item-tech-news-10"></a>
### [Xteink X4 Classic review: capable $59 mini e-reader, but app store adds distraction](https://techcrunch.com/2026/12/19/the-xteink-x4-classic-is-a-great-mini-reader-but-its-not-really-distraction-free/) ⭐️ 5.0/10

TechCrunch&\#x27;s Ram Iyer reviews the Xteink X4 Classic, a mini e-reader selling for $59, and calls it a capable device at that price. The review&\#x27;s main caveat is that the built-in app store undermines the distraction-free reading experience that e-ink readers are usually bought for.

rss · TechCrunch · Dec 19, 18:00

**「Mini e-readers and the distraction-free tradeoff」** Mini e-ink readers prioritize pocketability and low-power, glare-free reading over large screens, and many are valued for limiting users to reading rather than general-purpose browsing. The Xteink X4 Classic&\#x27;s app store is the relevant departure here: it gives the device more flexibility but weakens the single-purpose, distraction-free experience that defines much of the category.

**「Buyer consideration」** For readers choosing a low-cost e-ink device, the review suggests weighing the X4 Classic&\#x27;s $59 price and compact size against the temptation of its app store, which can pull users away from reading.

**Tags**: `#hardware`, `#e-readers`, `#product-review`, `#consumer-tech`

---

<a id="item-tech-news-11"></a>
### [Mobile AI Cost and Latency: Local vs. Paid Inference](https://www.infoq.cn/article/OIzG06fr92lwmOs2L2lR?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

The article addresses the cost and latency trade-offs mobile developers face when choosing between on-device AI inference and paid cloud API calls. The supplied content contains only the title and link, so the specific benchmarks, model comparisons, or budget recommendations in the full article could not be verified. The original article should be consulted for concrete figures and conclusions.

rss · InfoQ 人工智能 · Dec 19, 11:00

**「Background」** Mobile AI inference can be split between on-device models and paid cloud APIs, with the tradeoff centered on cost per interaction versus latency. Earlier cost comparisons found a ChatGPT Plus subscription at $20/month and GPT-4o API usage around $1.9, while local hardware amortization came to about $19/month \(tool-1-1\). The article&\#x27;s own analysis reports that moving classification on-device cut heavy-user per-interaction cost to $0.0012, still above a $0.00075 budget \(tool-1-3\).

<details><summary>References</summary>
<ul>
<li>本地跑AI和云端API每月差多少钱算完这笔账你就懂了本地跑AI和云端API每月差多少钱算完这笔账你就懂了 每天用AI 3 - 掘金</li>
<li>移动端 AI 的成本与延迟预算：哪些在本地运行，哪些需要付费调用 - InfoQ</li>

</ul>
</details>

**Tags**: `#mobile-ai`, `#cost-optimization`, `#latency`, `#on-device-inference`, `#api-costs`

---

<a id="item-tech-news-12"></a>
### [Building a Reliable Telematics Pipeline with Smartphone Sensors](https://www.infoq.cn/article/iwxvzQG1drcwU9A9Nk3o?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

InfoQ published this technical article by Praveen Kumar Gopalakrishnan on building a reliable telematics pipeline using smartphone sensors, aimed at mobile software engineering and data processing practitioners. The supplied content is limited to a link, so the specific sensor types, pipeline architecture, and performance results are not available from the source material. Readers should consult the original article for the complete technical details.

rss · InfoQ 人工智能 · Dec 19, 10:00

**「Background」** Smartphone-based telematics relies on built-in sensors to capture movement data, but raw measurements are noisy and depend on when and in which coordinate system they were recorded. The article describes a six-stage architecture that separates observation from interpretation: it keeps the measured data, establishes the capture time and coordinate frame, and only then lets business logic act on the result.

<details><summary>References</summary>
<ul>
<li>利用智能手机传感器构建可靠的远程信息处理管道 - InfoQ</li>
<li>Engineering Reliable Telematics from Smartphone Sensors - InfoQ</li>

</ul>
</details>

**Tags**: `#telematics`, `#smartphone sensors`, `#data pipeline`, `#mobile computing`

---

<a id="item-tech-news-13"></a>
### [Claudnt: A novelty chatbot that refuses every request](https://www.daniellitt.com/research-preview/) ⭐️ 4.0/10

Claudnt is a novelty chatbot built to refuse every user request, presented as a research preview on daniellitt.com. It gained moderate attention on Hacker News, where commenters treated it as a lighthearted curiosity rather than a substantive technical development. The available evidence shows limited engineering depth: it demonstrates refusal behavior and is vulnerable to simple jailbreaks, but offers little practical value beyond that.

hackernews · brian-bfz · Dec 20, 02:16 · [Discussion](https://news.ycombinator.com/item?id=50972693)

**「Context」** The project sits in a long-running line of chatbots designed to be unhelpful, from pre-LLM sites that returned hard-coded lines like &quot;What?&quot; to small fine-tuned models whose system prompt is simply to always say no. Claudnt extends that joke into the large-language-model era, where refusal is a learned behavior rather than a fixed script.

**「Discussion」** Commenters framed the project as a joke rather than a technical contribution, with one noting it is &quot;wrong done right.&quot; Others pointed out the logical wrinkle that the bot complies when asked to refuse, and that simple jailbreaks work against it. One commenter recalled building a similar always-refuse model on a small 0.7B model last summer, and another compared it to an older hard-coded &quot;Awkward Chatbot.&quot; These are personal opinions and anecdotes, not verified findings.

**Tags**: `#AI chatbots`, `#LLM behavior`, `#novelty project`, `#prompt jailbreaks`, `#Hacker News`

---

<a id="item-tech-news-14"></a>
### [AI claimed to solve BSD rank conjecture, but proof unverified](https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 4.0/10

A claim posted on alphaxiv.org asserts that AI has solved the Birch and Swinnerton-Dyer rank conjecture, linking to an OpenAI math repository. However, no proof or verifiable evidence is provided, and the source is not authoritative. The claim remains unverified, and the mathematical community has no concrete result to evaluate.

hackernews · aghuang · Dec 20, 00:59 · [Discussion](https://news.ycombinator.com/item?id=50972208)

**「Background」** The Birch and Swinnerton-Dyer conjecture relates the rank of an elliptic curve&\#x27;s group of rational points to the order of vanishing of its L-function at s=1; the rank conjecture asserts these two quantities are equal. It is a long-standing open problem in number theory.

**「Community discussion」** One commenter \(yyyk\) noted that the discussion focused on AI hype rather than the mathematics itself, and that the conjecture is beyond their understanding. Another \(matteoraso\) speculated that AI is now powerful enough to make solving major math problems mundane.

**Tags**: `#mathematics`, `#AI`, `#number theory`, `#conjecture`, `#OpenAI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Hylo depositors lose $9.9 million after auditor&\#x27;s pricing flaw warning](https://www.coindesk.com/business/2026/12/19/auditor-downgraded-pricing-flaw-5-months-before-it-cost-hylo-depositors-usd9-9-million) ⭐️ 6.0/10

A pricing flaw at crypto platform Hylo cost its depositors $9.9 million, five months after an auditor had downgraded the flaw, according to a report published December 19, 2026.

rss · CoinDesk · Dec 19, 15:00

**「Background」** The auditor&\#x27;s downgrade, issued about five months earlier, had flagged the pricing flaw as a risk before it led to the loss.

**Tags**: `#crypto`, `#auditor`, `#risk management`, `#depositor loss`, `#pricing flaw`

---

<a id="item-finance-news-2"></a>
### [Bitcoin rises 6% to $47,000](https://www.coindesk.com/markets/2026/12/19/bitcoin-tops-usd47-000-in-6-jump-as-crypto-rally-wipes-out-usd313m-in-btc-eth-shorts) ⭐️ 6.0/10

Bitcoin rose 6% to top $47,000, according to CoinDesk. The move forced traders betting on lower prices to close about $313 million in short positions in Bitcoin and Ethereum.

rss · CoinDesk · Dec 19, 12:39

**「Background」** A short position is a bet that a price will fall, and a liquidation is when a trader loses enough that the position is automatically closed. Bitcoin had been trading near $44,300 before this jump.

**Tags**: `#Bitcoin`, `#cryptocurrency`, `#market rally`, `#short liquidations`, `#CoinDesk`

---

<a id="item-finance-news-3"></a>
### [Tether says it can increase USDT backing amid reserve scrutiny](https://www.coindesk.com/business/2026/12/19/tether-says-it-can-put-more-money-behind-usdt-after-risky-bitcoin-gold-bets-revive-scrutiny) ⭐️ 5.0/10

Tether said it can increase backing for its USDT stablecoin after renewed scrutiny over its bitcoin and gold reserve bets.

rss · CoinDesk · Dec 19, 13:00

**「Background」** Tether issues USDT, a stablecoin designed to track the US dollar, and backs it with reserves that include cash, Treasury bills, bitcoin and gold; those bitcoin and gold holdings have drawn scrutiny as riskier than traditional stablecoin reserves.

**「Impact」** USDT holders and crypto market participants face renewed uncertainty over the stablecoin&\#x27;s backing after Tether reported a $6 billion loss on its bitcoin and gold bets, though the company says it has $6 billion in excess reserves.

<details><summary>References</summary>
<ul>
<li>Tether&#x27;s $6 billion loss on gold, bitcoin bets renew USDT reserve concerns</li>
<li>Tether Faces Reserves Concerns Amid Plunging Bitcoin and Gold Prices… “Capital Increase Possible if Necessary” - EDAILY</li>
<li>Tether&#x27;s $6 Billion Loss on Gold and Bitcoin Bets Sparks Reserve Concerns | KuCoin</li>

</ul>
</details>

**Tags**: `#stablecoin`, `#Tether`, `#cryptocurrency`, `#reserves`, `#risk`

---

<a id="item-finance-news-4"></a>
### [Audited DeFi Protocols Panoptic and EVAA Lose Over $1.5 Million in Exploits](https://www.theblock.co/news/defi/2026-12-19-audited-defi-protocols-panoptic-and-evaa-lose-over-1-5-million-in-separate-exploits-456225) ⭐️ 5.0/10

Two audited decentralized finance protocols, Panoptic and EVAA, lost more than $1.5 million in separate exploits reported on Dec. 19, 2026, according to The Block. The incidents illustrate that security audits do not guarantee protection against novel smart-contract vulnerabilities.

rss · The Block · Dec 19, 21:47

**「Background」** Both protocols had undergone security audits — third-party reviews meant to catch flaws in smart contract code before launch — but such audits can miss novel vulnerabilities. EVAA is a lending protocol on the TON blockchain with over $16 million in total value locked, while Panoptic&\#x27;s total value locked peaked at about $3.97 million.

<details><summary>References</summary>
<ul>
<li><a href="https://defillama.com/protocol/panoptic-protocol">Panoptic protocol TVL, Revenue &amp; Fees - DefiLlama</a></li>
<li><a href="https://ton-adoption.xyz/en/blog/evaa-protocol-lending-on-ton-2026/">EVAA Protocol : lending on TON, 2026 review — TON Adoption</a></li>

</ul>
</details>

**Tags**: `#DeFi security`, `#cryptocurrency`, `#smart contract exploits`, `#protocol vulnerabilities`, `#cybersecurity`

---

<a id="item-finance-news-5"></a>
### [Gala Games loses $4.5 million in exploit linked to Fusionist attack](https://www.theblock.co/news/defi/2026-12-19-gala-games-hacker-nets-4-5-million-in-exploit-that-researcher-links-to-recent-fusionist-attack-456215) ⭐️ 5.0/10

Gala Games lost $4.5 million in a crypto exploit after an attacker switched back on the company&\#x27;s Ethereum bridge, which Gala had paused in an attempt to stop the attack. A security researcher linked the exploit to a recent attack on Fusionist, though that connection is the researcher&\#x27;s assessment rather than a confirmed finding.

rss · The Block · Dec 19, 18:32

**「Background」** Researchers suspect the same attacker behind the recent Fusionist bridge attack, which also exploited a cross-chain bridge vulnerability on a gaming platform and shared downstream wallets.

**「Who is affected」** The $4.5 million loss falls on Gala Games, the blockchain gaming company, and its users who held funds on the drained bridge.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/gala-bridge-hacked-for-5-8m-suspected-same-attacker-behind-fusionist-bridge-attack">Gala Bridge Hacked for $5.8M, Suspected Same Attacker ... | KuCoin</a></li>

</ul>
</details>

**Tags**: `#crypto`, `#DeFi`, `#security breach`, `#Gala Games`, `#exploit`

---

<a id="item-finance-news-6"></a>
### [Canton Network Activates Post-Quantum Signatures](https://www.theblock.co/news/ecosystems/2026-12-19-canton-network-activates-post-quantum-signatures-11-days-after-fast-tracking-rollout-456221) ⭐️ 4.0/10

Canton Network activated post-quantum digital signatures—signatures designed to resist future quantum-computer attacks—11 days after fast-tracking the rollout. Holders are not protected yet and must move their assets to compatible wallets.

rss · The Block · Dec 19, 23:08

**「Background」** Canton Network is a blockchain built for institutional finance, and it fast-tracked an upgrade that switched its main network to ML-DSA post-quantum signatures — a type of digital signature designed to resist attacks from future quantum computers — on December 19, 2026, without requiring a hard fork \(a disruptive network reset\).

**「Impact on holders」** Canton holders must move their assets to a compatible wallet to benefit from the new post-quantum signatures, leaving them unprotected until they do.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=GTQCjIgFWFk">Canton Goes Post - Quantum in 10 Days. Most Chains Are... - YouTube</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Canton Network`, `#blockchain security`, `#institutional finance`, `#cybersecurity`

---