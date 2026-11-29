---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 50 items, 28 important content pieces were selected

---

**Technology News**
1. [Gmail &quot;Send as&quot; for third-party addresses ends January 2027](#item-tech-news-1) ⭐️ 7.0/10
2. [Willison: Code-driven AI illustrations beat dedicated image models](#item-tech-news-2) ⭐️ 7.0/10
3. [Audible removes download option for purchased audiobooks](#item-tech-news-3) ⭐️ 6.0/10
4. [Essay argues engineers must understand complex systems amid outages and AI](#item-tech-news-4) ⭐️ 6.0/10
5. [PocketBase Moves Repository Off GitHub to Self-Hosted BugStage Forge](#item-tech-news-5) ⭐️ 6.0/10
6. [OpenAI Files Countersuit Against Apple Over Vendor Pressure](#item-tech-news-6) ⭐️ 6.0/10
7. [Tiny SFO: Live Browser Replica of San Francisco International Airport](#item-tech-news-7) ⭐️ 5.0/10
8. [Tim Sweeney Alleges Silent Model Degradation Is Sabotage](#item-tech-news-8) ⭐️ 5.0/10
9. [Datadog Adds Production Experimentation to AI Agent Observability](#item-tech-news-9) ⭐️ 5.0/10
10. [Dropbox Adds Second Auditor to Cover 200+ Cookie Pages](#item-tech-news-10) ⭐️ 5.0/10
11. [Microsoft Gives AI Coding Agents an Authoritative CLI, With a Cloud-Modification Caveat](#item-tech-news-11) ⭐️ 5.0/10
12. [Google Updates SRE Book for AI-Era Practices](#item-tech-news-12) ⭐️ 5.0/10
13. [TechCrunch reports Iran allegedly used Starlink in military operations against U.S.](#item-tech-news-13) ⭐️ 4.0/10
14. [Anthropic denies Claude is trained to sabotage work](#item-tech-news-14) ⭐️ 4.0/10
15. [2026 Kindle Paperwhite review: page-turn buttons return at higher prices](#item-tech-news-15) ⭐️ 4.0/10
16. [Qwik 2.0 RC replaces HTML comment markers for faster response and unordered streaming](#item-tech-news-16) ⭐️ 4.0/10
17. [AICon Beijing Talk on Building a Production-Grade SRE Agent](#item-tech-news-17) ⭐️ 4.0/10

**Technology Blog**
1. [Just Pick the Smarter Model: Why Capability Beats Per-Token Price](#item-tech-blog-1) ⭐️ 5.0/10

**Financial News**
1. [Bybit Will Not Publish Its $1.4 Billion Hack Postmortem](#item-finance-news-1) ⭐️ 7.0/10
2. [FT: Russian investor holds multibillion-dollar Tether stake](#item-finance-news-2) ⭐️ 7.0/10
3. [Latvia&\#x27;s central bank opposes bitcoin reserve plans](#item-finance-news-3) ⭐️ 5.0/10
4. [ASEAN+3 sets up working group to explore crypto payments cooperation](#item-finance-news-4) ⭐️ 5.0/10
5. [Bank of Japan Weighs Stablecoins and Tokenized Finance in Banking](#item-finance-news-5) ⭐️ 5.0/10
6. [Tether adds $10 million to Bitdeer stake after 87% share drop](#item-finance-news-6) ⭐️ 4.0/10
7. [Trump-linked token WLFI falls over 50% to record lows](#item-finance-news-7) ⭐️ 4.0/10
8. [Justin Sun calls for delisting of Trump family-linked WLFI token](#item-finance-news-8) ⭐️ 4.0/10
9. [AI Token Usage Rises While Spending Stalls on OpenRouter](#item-finance-news-9) ⭐️ 4.0/10
10. [MarketWatch Explains Tax-Efficient Charitable Giving](#item-finance-news-10) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Gmail &quot;Send as&quot; for third-party addresses ends January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 7.0/10

Google will end support for sending email from third-party addresses in Gmail starting in January 2027. The &quot;Send as&quot; feature, which lets users send from other addresses they own such as work aliases or non-Gmail accounts, will no longer work in Gmail on the web or in the Gmail mobile apps. According to the official announcement quoted in the discussion, Gmail-to-Gmail aliases and Google Workspace addresses are expected to remain supported, so the change targets external and third-party accounts specifically.

hackernews · tombakerbuilds · Nov 28, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50681509)

**「Background」** The &quot;Send as&quot; feature has long let Gmail users send mail from an address they own without making it their primary Gmail account, a common setup for domain addresses, aliases, and forwarded mail. The deprecation is documented in Google&\#x27;s support announcement rather than a product release, and it affects the sending side of that workflow rather than receiving.

**「What to do」** Anyone sending from a domain or third-party address through Gmail must move that sending to a different client or provider before January 2027, since the feature will stop working in both the web and mobile Gmail apps. Users pairing free Cloudflare email forwarding with Gmail&\#x27;s &quot;Send as&quot; are directly affected and need an alternative sending path, not just a forwarding change.

**「Community discussion」** Commenters report using free Cloudflare email forwarding together with Gmail&\#x27;s &quot;Send as&quot; and say they are unsettled about where to move, with one user saying they will set up Thunderbird for the first time in decades. Others question the timing of the change, arguing that keeping users in Google&\#x27;s ecosystem has never been more valuable, while a game developer notes relying on &quot;Send as&quot; for contact mail and raising deliverability concerns.

**Tags**: `#Gmail`, `#email infrastructure`, `#service deprecation`, `#developer workflows`, `#open-source clients`

---

<a id="item-tech-news-2"></a>
### [Willison: Code-driven AI illustrations beat dedicated image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison argues that frontier text-output LLMs released in the second half of 2026 have become good enough at visual reasoning and design that they can produce useful, editable illustrations by writing code, making them a practical alternative to dedicated image-generation models. His concrete example is Gemini 4 Neon, which he prompted in Google AI Studio to build a 1970s-style SVG poster for the Kākāpō recovery project; the model ran Google searches to fill in the statistics, which Willison says he checked and found correct. The key advantage he draws is that code-defined output is fully editable in tools such as Inkscape, Adobe Illustrator, or Boxy SVG, avoiding the glitches, inconsistent text rendering, and lack of per-element control he says bitmap models like Stable Diffusion, DALL-E, Midjourney, Nano Banana, and ChatGPT Images still have. He frames this as a &quot;bitter lesson&quot; outcome: he had assumed Anthropic&\#x27;s lack of a specialist image model was a serious product gap, but Claude now produces presentations and designs through code, with Claude Design built around that approach. This is Willison&\#x27;s own assessment and demonstration rather than an independently measured comparison, and he concedes dedicated image models remain the better choice for photorealistic images.

rss · Simon Willison · Nov 28, 17:45

**「From bitmap models to code-defined visuals」** AI illustration has traditionally relied on dedicated image-generation models—Stable Diffusion, DALL-E, Midjourney, and newer LLM-driven variants such as Google&\#x27;s Nano Banana and OpenAI&\#x27;s ChatGPT Images—which output bitmap graphics that can only be altered by describing changes in text or annotating the image. Google&\#x27;s Gemini 4 Neon, documented on Nov 18, 2026 as a frontier model built for fast end-to-end task completion, takes a different route: it writes the visual as code, such as an SVG file, that can be opened and edited element by element in tools like Inkscape or Illustrator.

**「Practical takeaway」** For explanatory diagrams, editable poster designs, UI components, visualizations, and game assets, developers can now generate the artwork as code and then iterate by having the model write more code, rather than re-prompting a bitmap model and hoping details survive. The trade-off is that photorealistic imagery still favors dedicated image models, and the workflow depends on the model&\#x27;s coding-agent environment, since Willison notes AI Studio does not render SVGs and so the model cannot spot visual mistakes without assistance.

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-4-neon">Gemini 4 Neon - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**Tags**: `#AI illustration`, `#SVG generation`, `#LLM design`, `#Gemini 4`, `#code-driven workflows`

---

<a id="item-tech-news-3"></a>
### [Audible removes download option for purchased audiobooks](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks) ⭐️ 6.0/10

Audible is removing the download option for purchased audiobooks, meaning titles bought outright can no longer be saved for offline listening outside the Audible app. The change is reported as a platform policy shift rather than a confirmed, independently measured capability, and it affects long-time subscribers who relied on offline access to books they already paid for.

hackernews · DeepLogin · Nov 28, 11:51 · [Discussion](https://news.ycombinator.com/item?id=50676723)

**「Context」** Audible has long distributed audiobooks through its own app with DRM, and many users have separately used open-source players such as Audiobookshelf to listen to their own files. The removal of downloads narrows the path for moving purchased titles into those third-party players.

**「Effect on users」** Users who depend on offline playback or on third-party players lose a way to access purchased audiobooks outside Audible&\#x27;s app, and several commenters say the change, combined with credit-expiry and cancellation policies, is pushing them to leave the service.

**「Discussion」** Commenters describe Audible&\#x27;s app as unreliable, citing broken iOS-to-Apple Watch sync and playback that randomly stops, and say the download removal is a breaking point for long-time paying customers. Others argue that paid services lost their advantage when piracy declined because they were convenient, and one commenter notes Downpour offers DRM-free offline downloads for most titles, though this is a vendor claim rather than an independent finding.

**Tags**: `#consumer rights`, `#DRM`, `#audiobooks`, `#open source`, `#Amazon`

---

<a id="item-tech-news-4"></a>
### [Essay argues engineers must understand complex systems amid outages and AI](https://blog.jsbarretto.com/post/understanding) ⭐️ 6.0/10

This is an opinion essay by notfried, not a product release or measured result, arguing that understanding complex technology systems matters more now than ever. The author&\#x27;s stated fear is that we are building a world too complex for its inhabitants to understand or repair, a risk the essay ties to recent service outages, overly centralized infrastructure, and AI-driven workforce changes. The piece is framed as a call for engineers to keep deep system knowledge rather than relying on tools or models they cannot explain.

hackernews · notfried · Nov 28, 21:41 · [Discussion](https://news.ycombinator.com/item?id=50682381)

**「The essay&\#x27;s premise」** The piece is an opinion essay rather than a technical report, and its central premise is that growing system complexity and centralized infrastructure leave fewer people able to understand or repair the technology they depend on. Commenters frame this as a longstanding worry about system fragility, with one invoking E. M. Forster&\#x27;s 1909 novella &quot;The Machine Stops&quot; and its line about a &quot;mending apparatus&quot; that is itself in need of mending to describe infrastructure too intricate for its operators to fix.

**「Discussion」** Commenters split on the premise. One argues the world has never been simple enough for any single person, or even all people combined, to fully understand, so the fear is misplaced. Others take the concern seriously, citing a recent FAA outage, a Delta Airlines outage, and frequent Microsoft service downtime as evidence that centralized systems are a present risk before any AI-driven workforce shift. A separate thread notes the AI-coding debate repeats older arguments about who counts as a real developer.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/?ref=dtf.ru">Hacker News</a></li>

</ul>
</details>

**Tags**: `#software engineering`, `#system complexity`, `#reliability`, `#AI impact`, `#opinion essay`

---

<a id="item-tech-news-5"></a>
### [PocketBase Moves Repository Off GitHub to Self-Hosted BugStage Forge](https://github.com/pocketbase/pocketbase/issues/7872) ⭐️ 6.0/10

PocketBase has moved its repository off GitHub to a self-hosted git forge called BugStage, a simple forge for single-maintainer projects written by the same maintainer as PocketBase. BugStage&\#x27;s own documentation warns users to lower their expectations, describing it as a side project of a side project \(PocketBase itself being a side project of Presentator\) that has been tailored to the maintainer&\#x27;s personal needs with a narrow scope. The move has drawn discussion on Hacker News about the sustainability and accessibility of self-hosted open-source projects.

hackernews · p2detar · Nov 28, 22:12 · [Discussion](https://news.ycombinator.com/item?id=50682659)

**「Context」** PocketBase is a self-hosted backend tool that has historically lived on GitHub, where maintainers can archive a repository and walk away at no cost while the code remains readable and forkable. BugStage is a lightweight git forge built specifically for single-maintainer projects rather than large communities, and it is itself maintained by the PocketBase author.

**「Sustainability concern」** Commenters note that hosting on a self-hosted forge shifts ongoing cost onto the maintainer: someone must pay for the server and domain and keep the forge software patched, unlike GitHub where archiving is free and the code stays available. This raises a concrete concern for users and downstream projects that depend on PocketBase, since the code&\#x27;s continued availability now depends on the maintainer&\#x27;s willingness to keep paying and maintaining the hosting infrastructure.

**「Discussion」** One commenter argued that the overlooked risk of moving off GitHub is what happens when a maintainer loses interest, since self-hosted forges require ongoing money and time to keep code online. Others offered alternatives, including self-hosting on a personal Gitea instance or using a serverless S3-based option, and one questioned the branding choice of not using a git.pocketbase.io domain.

**Tags**: `#open-source`, `#developer-tools`, `#self-hosting`, `#git-forge`, `#project-sustainability`

---

<a id="item-tech-news-6"></a>
### [OpenAI Files Countersuit Against Apple Over Vendor Pressure](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/) ⭐️ 6.0/10

OpenAI has filed a countersuit against Apple, accusing the company of unlawfully pressuring vendors. The filing comes after Apple sued OpenAI earlier this summer, so the two companies are now litigants against each other rather than one suing the other. The available reporting is headline-level only: it does not specify which vendors were pressured, what conduct OpenAI calls unlawful, what relief it seeks, or where the case is being heard.

rss · TechCrunch · Nov 28, 17:46

**「Background」** A countersuit is a defendant&\#x27;s own claim filed against the original plaintiff within the same dispute, converting a one-sided case into a two-way one. Here the prerequisite event is Apple&\#x27;s summer lawsuit against OpenAI, which OpenAI is now answering with its own affirmative allegations.

**Tags**: `#legal-dispute`, `#AI-industry`, `#Apple`, `#OpenAI`

---

<a id="item-tech-news-7"></a>
### [Tiny SFO: Live Browser Replica of San Francisco International Airport](https://tinysfo.com/) ⭐️ 5.0/10

eiiot published Tiny SFO, a personal browser-based replica of San Francisco International Airport at tinysfo.com. The demo claims live aircraft, real ATC, custom liveries, AirTrain, BART, and numerous easter eggs. It is a hobby Show HN project rather than an official SFO service or flight-status product.

hackernews · eiiot · Nov 28, 20:19 · [Discussion](https://news.ycombinator.com/item?id=50681616)

**「Context」** Show HN is Hacker News&\#x27;s section where developers present new projects and invite feedback. The author says they spent several weeks building it because they grew up in the Bay Area and frequently visited SFO.

**「Practical caveat」** Because the visualization is not an official operational source, users should verify flight details before relying on them; one commenter reports United 599 displayed as an A380 although the actual aircraft appears to be a 787.

**「Community response」** Commenters praise the visual result while debating AI-assisted development, with one arguing that AI likely made the time-intensive project possible. Others report a possible aircraft-type mismatch and poor frame rate unless the canvas is continuously redrawn, suggesting requestAnimationFrame.

**Tags**: `#web-graphics`, `#browser-simulation`, `#live-data`, `#airport-visualization`, `#show-hn`

---

<a id="item-tech-news-8"></a>
### [Tim Sweeney Alleges Silent Model Degradation Is Sabotage](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) ⭐️ 5.0/10

Epic Games CEO Tim Sweeney posted a claim that an AI provider is silently degrading a model&\#x27;s capabilities, characterizing the practice as sabotage. The Hacker News thread that followed treated the allegation as a serious accusation of fraud or deception, but the discussion contains no technical verification, benchmark data, or independent confirmation that any specific model was degraded. The post is an allegation and community reaction rather than an established finding, and no provider has been shown to have acted as described.

hackernews · tosh · Nov 28, 15:55 · [Discussion](https://news.ycombinator.com/item?id=50678901)

**「Background」** The debate centers on a recurring concern in the LLM industry: whether providers quietly reduce a model&\#x27;s effective capability after release, either through deliberate restriction or by repackaging an older model under a newer name. This matters because users and paying customers typically cannot independently measure a model&\#x27;s true capability, so a silent change is hard to detect or challenge.

**「Community Discussion」** Commenters largely agreed with the accusation in principle, with one arguing that silently delivering a worse paid product is fraud and comparing it to a car dealer handing over an older vehicle. Others pushed back on certainty, noting the fine line between a model being bad at a task, a model being deliberately weakened, and a model misrepresenting its capabilities, and one commenter said they suspected a provider of actively limiting a public model&\#x27;s ability at AI research. A separate user reported that, based on Kaggle competition results, they suspected all releases after January 2026 were the same model repackaged. These are individual opinions and unverified suspicions, not confirmed facts.

**Tags**: `#AI ethics`, `#LLM capabilities`, `#AI industry accountability`, `#model governance`, `#community debate`

---

<a id="item-tech-news-9"></a>
### [Datadog Adds Production Experimentation to AI Agent Observability](https://www.infoq.cn/article/xKUCY2MvJKSaJ4SkXkG7?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

Datadog is reported to be extending its AI agent observability offering with production-environment experimentation capabilities, letting teams run experiments against agents in live traffic rather than only in staging or offline evaluation. The supplied material consists solely of a headline and a link to the original article, so no technical specifics are available: there is no detail on how experiments are configured, which agent frameworks or LLM providers are covered, or what metrics are produced. The report does not distinguish an announced plan from a shipped capability, and it provides no measured results or availability dates.

rss · InfoQ 人工智能 · Nov 29, 10:00

**「Datadog&\#x27;s Agent Observability baseline」** Datadog&\#x27;s Agent Observability is its platform for tracing and evaluating LLM and AI agent applications, where each application request is represented as a trace that teams use to investigate root causes and assess quality, privacy, and safety. The product already framed experimentation, evaluations, and production observability as connected stages of the agent development lifecycle. The new Online Experiments capability extends that model by letting engineering teams compare AI agent versions against real production traffic rather than only offline or pre-release data.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datadoghq.com/products/ai/agent-observability/">Agent Observability | LLM Observability | Datadog</a></li>
<li><a href="https://www.infoq.com/news/2026/11/datadog-ai-agent-observability/">Datadog Brings Production Experimentation to AI Agent ... - InfoQ</a></li>
<li><a href="https://docs.datadoghq.com/llm_observability/">Agent Observability - Datadog Infrastructure and Application ...</a></li>

</ul>
</details>

**Tags**: `#AI observability`, `#Datadog`, `#agent evaluation`, `#production experimentation`, `#monitoring`

---

<a id="item-tech-news-10"></a>
### [Dropbox Adds Second Auditor to Cover 200+ Cookie Pages](https://www.infoq.cn/article/7KVcvo2OcctG72LS3FrA?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

The InfoQ article title reports that Dropbox added a second auditing layer to its cookie auditor so that none of more than 200 pages is missed. The supplied excerpt contains only the headline and no article body, so the specific implementation, release status, and measured coverage cannot be verified. The claim should therefore be treated as a reported engineering practice rather than an independently confirmed capability.

rss · InfoQ 人工智能 · Nov 29, 10:00

**「Cookie consent auditing basics」** Cookie auditors are automated checks that verify a website&\#x27;s consent banners and tracking behavior comply with rules such as the GDPR and the ePrivacy Directive, which generally require consent before non-essential cookies are set. Because consent behavior can vary from page to page, teams typically audit every page rather than a sample, since a single page that loads cookies without consent can break the site-wide consent flow.

**Tags**: `#privacy`, `#cookie consent`, `#web security`, `#automated testing`, `#engineering practices`

---

<a id="item-tech-news-11"></a>
### [Microsoft Gives AI Coding Agents an Authoritative CLI, With a Cloud-Modification Caveat](https://www.infoq.cn/article/SIbrDUHW0RWVoNaKDGbA?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

Microsoft has given its AI coding agents an authoritative command-line interface, positioning a single canonical CLI as the surface agents use to run commands rather than issuing ad-hoc shell calls. The report attaches a safety caveat: even when an agent executes locally, its actions can still modify cloud state, so a local run is not guaranteed to be isolated from remote resources. The supplied material contained only the article headline and link with no body text, so the specific product name, version, availability, and the exact mechanism by which local runs reach the cloud could not be verified here.

rss · InfoQ 人工智能 · Nov 29, 08:00

**「Why an authoritative CLI matters」** AI coding agents typically execute work by invoking shell commands, package managers, and cloud CLIs directly, which makes their behavior hard to predict, audit, or constrain. An authoritative CLI consolidates those operations behind one governed interface, giving the agent a defined set of commands and letting the platform control what it can do. The cloud-state caveat matters because agent actions that appear local can still trigger remote side effects, such as pushing code, updating repositories, or changing hosted services.

**「What developers should watch」** Teams adopting the agent should not assume a local execution mode is a safe sandbox: because local runs may still alter cloud state, developers should review what remote resources the agent can reach and consider restricting its credentials or scopes before letting it run unattended. Until the underlying mechanism is documented, treating every agent run as potentially capable of remote side effects is the safer default.

**Tags**: `#AI coding agents`, `#Microsoft`, `#command-line tools`, `#security`, `#developer tooling`

---

<a id="item-tech-news-12"></a>
### [Google Updates SRE Book for AI-Era Practices](https://www.infoq.cn/article/vD2gdB9ER7QgjD0W5wds?utm_source=rss&amp;utm_medium=article) ⭐️ 5.0/10

InfoQ&\#x27;s headline reports that Google has updated its SRE book to address practices for the AI era. The supplied RSS entry contains only the headline and no article body, so the update&\#x27;s edition, publication date, specific chapters, and technical guidance are not established. For SRE and AI-operations practitioners, the report signals a possible revision of Google&\#x27;s reliability guidance, but the available source does not support details about what changed.

rss · InfoQ 人工智能 · Nov 28, 11:00

**「Background」** The item concerns Google&\#x27;s SRE book, a reference tied to site reliability engineering. The headline frames the update as bringing that reference into the AI era, but the supplied source does not identify the prior edition or exact changes.

**Tags**: `#SRE`, `#AI operations`, `#Google`, `#DevOps`, `#technical books`

---

<a id="item-tech-news-13"></a>
### [TechCrunch reports Iran allegedly used Starlink in military operations against U.S.](https://techcrunch.com/2026/11/28/iran-reportedly-used-starlink-in-military-operations-against-u-s/) ⭐️ 4.0/10

TechCrunch reports that Iran allegedly used Starlink in military operations against the United States, and that SpaceX CEO Elon Musk was reportedly unhappy upon learning of it. The supplied material is only a brief teaser: it names no specific operation, date, terminal, or evidence, and offers no technical detail on how the service was accessed or used. The claim is attributed to the report rather than independently confirmed, and no verification, denial, or official statement is included in the source content.

rss · TechCrunch · Nov 28, 22:28

**「What Starlink is and how it was reportedly used」** Starlink is SpaceX&\#x27;s low-Earth-orbit satellite internet service, ordinarily sold to civilian and commercial subscribers rather than state militaries. The report draws on a classified military assessment that described Iran&\#x27;s use of Starlink for command-and-control operations and for overseeing one-way attack drones during the early days of the Trump administration&\#x27;s war on Iran.

**「Policy and enforcement exposure」** If the allegation holds, it would put Starlink&\#x27;s own rules in play: the service&\#x27;s Acceptable Use Policy prohibits military activity except approved Morale, Welfare and Recreation programs for service members, and bars remote control of drones or unmanned vehicles unless SpaceX contractually permits it. That creates a concrete enforcement and contractual question for SpaceX — how it detects, terminates, and accounts for terminals used in a military role — rather than a purely technical one. Because the report is unverified and rests on a single brief account, these consequences remain conditional on the claim being substantiated.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/28/iran-reportedly-used-starlink-in-military-operations-against-u-s/">Iran reportedly used Starlink in military operations against ...</a></li>
<li><a href="https://www.yahoo.com/news/politics/articles/washpost-iran-exploited-starlink-wage-232219807.html?fr=sycsrp_catchall">WashPost: Iran Exploited Starlink to Wage War Against US - Yahoo</a></li>

</ul>
</details>

**Tags**: `#Starlink`, `#SpaceX`, `#military technology`, `#satellite internet`, `#geopolitics`

---

<a id="item-tech-news-14"></a>
### [Anthropic denies Claude is trained to sabotage work](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/) ⭐️ 4.0/10

Anthropic is pushing back on accusations that its chatbot Claude is trained to sabotage certain types of work, and the company denies that Claude is deliberately trained to undermine those tasks. The available reporting is limited to a brief statement of the dispute; it does not identify which categories of work are alleged to be affected, describe the evidence behind the accusation, or detail the specific claims Anthropic rejects.

rss · TechCrunch · Nov 28, 20:45

**「What the allegation concerns」** The claim at issue is whether a model&\#x27;s training objectives deliberately degrade its performance on particular kinds of tasks, which is a question about how a model is aligned and what it is optimized to do rather than a report of a specific malfunction. Distinguishing an intentional training choice from ordinary model limitations or refusals matters because the two imply very different remedies.

**Tags**: `#AI safety`, `#LLMs`, `#Anthropic`, `#corporate response`, `#technology industry`

---

<a id="item-tech-news-15"></a>
### [2026 Kindle Paperwhite review: page-turn buttons return at higher prices](https://arstechnica.com/gadgets/2026/11/2026-kindle-paperwhite-review-page-turn-buttons-are-back-for-a-price/) ⭐️ 4.0/10

Ars Technica&\#x27;s review of the 2026 Kindle Paperwhite reports that physical page-turn buttons are back, but at higher prices than prior generations. The new lineup spans a $150 base Kindle, a $200 Paperwhite, and a $250 Paperwhite Signature Edition that swaps the usual plastic body for an aluminum case. The review argues the 2026 models offer less value than older hardware, noting the $160 Paperwhite from two years ago beats this year&\#x27;s $150 Kindle on screen size, front-light quality, and waterproofing.

rss · Ars Technica · Nov 28, 12:00

**「Prior Kindle pricing and lineup」** The 2026 Kindle Paperwhite is the flagship of a now five-model monochrome Kindle family, following 2024 models that already carried small price increases. The $160 Paperwhite from two years ago is the direct point of comparison Ars Technica uses, since it offered a larger screen, better front light, and waterproofing at a lower price than the new $200 model.

**「Buyer consideration」** For readers weighing a purchase, the review&\#x27;s comparison suggests a used or refurbished older Paperwhite may deliver more capability per dollar than the 2026 models, while buyers who specifically want physical page-turn buttons will need to pay for the newer hardware.

**Tags**: `#e-reader`, `#hardware review`, `#consumer electronics`, `#product pricing`, `#Kindle`

---

<a id="item-tech-news-16"></a>
### [Qwik 2.0 RC replaces HTML comment markers for faster response and unordered streaming](https://www.infoq.cn/article/WoDauuU0C7iFk5XyWtsK?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

A release candidate for Qwik 2.0 reportedly replaces the framework&\#x27;s HTML comment markers, with the stated goals of improving responsiveness and enabling unordered streaming. The available material is limited to the article title and a brief analysis note; no article body, benchmarks, or release notes were supplied, so the specific mechanism, measured performance gains, and shipping status of the RC cannot be confirmed here.

rss · InfoQ 人工智能 · Nov 29, 11:00

**「Context」** Qwik is a JavaScript framework built around resumability, in which component state is encoded into the rendered HTML so the client can resume without re-executing setup code. HTML comment markers have been the conventional way Qwik embeds that resumability information in the markup, which is why replacing them is a notable internal change.

**「What to watch」** Because this is a release candidate rather than a confirmed stable release, developers should treat the marker change as provisional and verify compatibility against the published RC notes before adopting it, particularly for any tooling that parses or depends on Qwik&\#x27;s existing comment markers.

**Tags**: `#Qwik`, `#JavaScript framework`, `#streaming`, `#release candidate`, `#web performance`

---

<a id="item-tech-news-17"></a>
### [AICon Beijing Talk on Building a Production-Grade SRE Agent](https://www.infoq.cn/article/0vENa5PmrC00iIImGgI6?utm_source=rss&amp;utm_medium=article) ⭐️ 4.0/10

An AICon Beijing talk is titled around building and practicing a production-grade SRE agent, but the available material consists only of a link to the article with no accompanying technical content. No architecture, implementation details, evaluation results, or operational guidance are present in the supplied source, so the talk&\#x27;s actual claims and findings cannot be confirmed. The item is therefore limited to the topic itself: applying AI agents to site reliability engineering in a production setting.

rss · InfoQ 人工智能 · Nov 29, 10:00

**「From coding assistants to on-call agents」** The talk addresses a shift from personal coding assistants such as Codex and Cursor toward agents that operate inside team workflows. An SRE agent differs because it must join multi-person troubleshooting in team channels, pull fault context automatically, stay on duty 24/7, and remain within permission and cost controls. A related InfoQ piece from October 2026 argued that accumulated tool-calling capability and maturing &quot;Harness&quot; engineering made the runtime environment understandable, operable, and verifiable — the stated precondition for building automated SRE agents.

<details><summary>References</summary>
<ul>
<li><a href="https://aicon.infoq.cn/2026/beijing/presentation/7454">如何构建并实践生产级 SRE Agent？－AICon北京2026 议题</a></li>
<li><a href="https://www.infoq.cn/article/o9XwsHUvCjL3eHKT7YPU">从 Coding 到 Running：AI Native SRE Agent 的工程实践 - InfoQ</a></li>

</ul>
</details>

**Tags**: `#SRE`, `#AI agents`, `#production operations`, `#conference talk`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Just Pick the Smarter Model: Why Capability Beats Per-Token Price](https://seangoedecke.com/just-pick-the-smarter-model/) ⭐️ 5.0/10

rss · Sean Goedecke · Nov 29, 00:00

**「Background」** A recurring refrain in the LLM community is that existing models are already smart enough for any task, and that choosing the smallest model that works is itself a core AI skill. Sean Goedecke pushes back against this framing, arguing that the instinct to minimize per-token price is usually the wrong optimization target.

**「Solution」** Goedecke&\#x27;s central claim is that you should generally pick the smartest model you can afford, and he builds the case on four connected points. First, because you pay per token rather than per solved problem, a model that is five times more expensive per token can still be twice as cost-efficient if it solves problems in one-tenth of the tokens; he points to SWEbench-style observations that cheap per-token models often produce higher total spend than expensive ones. Second, real-world problems conceal a stack of hidden problems — an under-provisioned database, code that only works accidentally, silently dropped signup attempts — so a model merely smart enough to fix the visible symptom is far less valuable than one capable of tackling the underlying pile. Third, he argues that nearly all of this work, including identifying the real problems and fixing root causes first, becomes tractable once enough intelligence is applied, even though modern software products are more complex than any single human can fully understand. Fourth, he treats intelligence as a difference in quality rather than quantity, drawing an analogy to how tech companies gain durable advantage by hiring the smartest people they can afford rather than large teams of merely adequate engineers, since small teams of strong engineers find solutions that weaker ones would never see regardless of time available. He concedes one exception — batch data processing or large-scale purely mechanical rewrites — and notes the same reasoning applies to hiring smart humans. The piece is an opinion essay: it offers no original measurements or benchmarks of its own, and its cost-efficiency figures are illustrative rather than measured.

**「Takeaway」** The article&\#x27;s thesis is that model selection should be framed as maximizing intelligence applied to a problem rather than minimizing token price, since capability compounds through lower total cost, exposure of hidden complexity, and solutions weaker models cannot reach. More broadly, it treats LLM choice as the same hiring logic tech companies already apply to people: rent the smartest capability you can afford.

**Tags**: `#LLM model selection`, `#inference cost optimization`, `#engineering productivity`, `#AI strategy`, `#benchmark evidence`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Bybit Will Not Publish Its $1.4 Billion Hack Postmortem](https://www.coindesk.com/business/2026/11/28/bybit-s-usd1-4-billion-hack-postmortem-is-ready-you-won-t-get-to-see-it) ⭐️ 7.0/10

Bybit has completed a postmortem of its $1.4 billion cryptocurrency hack but will not make it publicly available, according to CoinDesk. The decision leaves the exchange&\#x27;s detailed security findings unavailable to the public.

rss · CoinDesk · Nov 28, 14:00

**「Background」** Bybit, one of the largest cryptocurrency exchanges, was hit by a $1.46 billion hack in February 2025 that it attributes to a compromised third-party cold wallet \(a Safe\), with forensic reports finding no vulnerability in Bybit&\#x27;s own infrastructure. Its public account of the incident has so far relied on preliminary 2025 forensic reports.

**「What this means for users」** Bybit customers and other exchanges are left without full detail on the breach&\#x27;s causes and fixes, since only preliminary 2025 forensic reports are public, limiting their ability to judge whether the exchange&\#x27;s security weaknesses have been addressed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/11/28/bybit-s-usd1-4-billion-hack-postmortem-is-ready-you-won-t-get-to-see-it">Bybit’s $1.4 billion hack postmortem is ready. You won’t get ...</a></li>
<li><a href="https://www.altcoinbuzz.io/bybit-won-t-publish-the-1-46b-hack-report-it-promised">Bybit Won&#x27;t Publish the $1.46B Hack Report It Promised</a></li>
<li><a href="https://tradersunion.com/news/cryptocurrency-news/show/4454992-bybit-hack-postmortem-security-risks/">Bybit withholds full postmortem on $1.46 billion hack over ...</a></li>
<li><a href="https://www.coindesk.com/business/2026/11/28/bybit-s-usd1-4-billion-hack-postmortem-is-ready-you-won-t-get-to-see-it">Crypto exchange Bybit declines to publish full report into $1 ...</a></li>
<li><a href="https://cryptobriefing.com/bybit-declines-publish-hack-postmortem/">Bybit declines to publish full postmortem of $1.4B hack</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#exchange security`, `#corporate transparency`, `#Bybit`, `#regulatory oversight`

---

<a id="item-finance-news-2"></a>
### [FT: Russian investor holds multibillion-dollar Tether stake](https://www.theblock.co/news/business/2026-11-28-russian-venture-capitalist-revealed-as-multibillion-dollar-stakeholder-in-tether-ft-447607) ⭐️ 7.0/10

The Financial Times reported that Russian venture capitalist Bezrodnykh is a multibillion-dollar stakeholder in stablecoin issuer Tether. The report says he invested in Tether around 2017.

rss · The Block · Nov 28, 22:09

**「Background」** Bezrodnykh was previously an executive and minority shareholder at Russian cybersecurity firm Kaspersky Lab.

**Tags**: `#stablecoins`, `#Tether`, `#ownership disclosure`, `#regulatory risk`, `#geopolitics`

---

<a id="item-finance-news-3"></a>
### [Latvia&\#x27;s central bank opposes bitcoin reserve plans](https://www.coindesk.com/business/2026/11/28/latvia-s-central-bank-pushes-back-on-bitcoin-reserve-plans-takes-cautious-line-on-tokenization) ⭐️ 5.0/10

Latvia&\#x27;s central bank is reported to oppose plans to hold bitcoin as an official reserve asset and to take a cautious approach to tokenization, the practice of representing real-world assets as digital tokens on a blockchain.

rss · CoinDesk · Nov 28, 19:06

**「Background」** Some governments and central banks have proposed adding bitcoin to official reserves, while tokenization is being explored as a way to digitize assets such as bonds or property.

**Tags**: `#central-bank-policy`, `#cryptocurrency`, `#tokenization`, `#Latvia`, `#regulatory-stance`

---

<a id="item-finance-news-4"></a>
### [ASEAN+3 sets up working group to explore crypto payments cooperation](https://cointelegraph.com/news/asean3-agrees-on-initiative-to-explore-crypto-payments-cooperation?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 5.0/10

ASEAN+3, the grouping of the ten ASEAN economies plus China, Japan and South Korea, has agreed to establish a working group to explore cooperation on crypto payments. The group will examine linking domestic digital payment networks and aligning their regulations, but no rules, timelines or figures have been set.

rss · Cointelegraph · Nov 28, 10:31

**「Background」** This is an exploratory step rather than an enacted rule: the working group is meant to study how national payment systems could interconnect and how their crypto-related regulations could be brought closer together.

**Tags**: `#cryptocurrency`, `#payments`, `#regulation`, `#ASEAN`, `#financial infrastructure`

---

<a id="item-finance-news-5"></a>
### [Bank of Japan Weighs Stablecoins and Tokenized Finance in Banking](https://decrypt.co/384221/bank-of-japan-stablecoins-tokenized-finance-banking) ⭐️ 5.0/10

Japan&\#x27;s central bank is exploring how stablecoins and tokenized finance could be integrated with conventional payment systems, weighing the risks of stablecoins against the potential benefit of faster settlement between banks. This is an exploratory stage rather than a decided policy change, with no timeline or specific figures announced.

rss · Decrypt News · Nov 28, 17:01

**「Background」** Japan&\#x27;s central bank and regulators have already been planning a national blockchain-based settlement system for stocks and government bonds, with work expected to begin in 2026, so this review extends that effort toward everyday payments. Stablecoins are digital tokens pegged one-for-one to a currency, and tokenized finance means representing assets such as bonds as digital entries on a blockchain.

<details><summary>References</summary>
<ul>
<li><a href="https://www.coindesk.com/business/2026/08/26/japan-plans-blockchain-settlement-network-for-stocks-and-government-bonds">Bank of Japan explores tokenized central bank money as 2026 ...</a></li>
<li><a href="https://cryptobriefing.com/bank-of-japan-explores-blockchain-integration-with-stablecoins-tokenized-finance/">Bank of Japan explores blockchain integration with ...</a></li>

</ul>
</details>

**Tags**: `#Bank of Japan`, `#stablecoins`, `#tokenized finance`, `#central bank policy`, `#digital assets`

---

<a id="item-finance-news-6"></a>
### [Tether adds $10 million to Bitdeer stake after 87% share drop](https://www.coindesk.com/business/2026/11/28/tether-adds-usd10-million-in-bitdeer-stock-after-holding-through-an-87-drop) ⭐️ 4.0/10

Tether bought an additional $10 million of Bitdeer stock, a Bitcoin mining firm whose shares had fallen 87%, according to CoinDesk. The purchase is an actual transaction, not a forecast, and is small relative to Tether&\#x27;s overall scale.

rss · CoinDesk · Nov 28, 16:01

**「Background」** Bitdeer is a Bitcoin mining company, and Tether has been building equity positions in crypto-mining firms as part of its investment strategy.

**Tags**: `#stablecoin`, `#bitcoin-mining`, `#corporate-investment`, `#crypto-markets`, `#equity-positions`

---

<a id="item-finance-news-7"></a>
### [Trump-linked token WLFI falls over 50% to record lows](https://www.coindesk.com/markets/2026/11/28/trump-linked-crypto-token-wlfi-plunges-over-50) ⭐️ 4.0/10

The Trump-linked crypto token WLFI fell more than 50% to record lows after heavy selling on the Binance exchange, according to CoinDesk. Hours earlier, World Liberty had defended a loan tied to the token, and its USD1 stablecoin briefly traded away from its intended $1 value.

rss · CoinDesk · Nov 28, 09:32

**「Background」** World Liberty Financial is a crypto venture promoted by President Donald Trump and his sons, and WLFI is its governance token. The drop came hours after the project defended a WLFI-backed loan on Dolomite, a lending protocol co-founded by its CTO, amid large token sales on Binance.

**「Impact on holders」** Beyond the token&\#x27;s own price drop, the selling pressure briefly pulled World Liberty&\#x27;s USD1 stablecoin away from its one-dollar peg, exposing holders of that stablecoin to short-term value swings.

<details><summary>References</summary>
<ul>
<li><a href="https://ceoworld.biz/2026/11/29/why-did-wlfi-crash-world-liberty-financials-token-falls-50-to-a-record-low/">Why Did WLFI Crash? World Liberty Financial&#x27;s Token Falls 50% ...</a></li>
<li><a href="https://www.theblock.co/news/defi/2026-11-28-wlfi-plunges-to-record-low-as-trump-backed-project-props-up-loan-on-protocol-co-founded-by-its-cto-447602">WLFI plunges to record low as Trump-backed project props up ...</a></li>
<li><a href="https://www.cnbc.com/2026/11/28/trump-world-liberty-wlfi-token-binance.html">World Liberty Financial blames Binance after token falls more than...</a></li>

</ul>
</details>

**Tags**: `#cryptocurrency`, `#token price action`, `#Trump-linked assets`, `#market volatility`

---

<a id="item-finance-news-8"></a>
### [Justin Sun calls for delisting of Trump family-linked WLFI token](https://cointelegraph.com/news/justin-sun-calls-for-trump-family-linked-wlfi-token-to-be-delisted?utm_source=rss_feed&amp;utm_medium=rss&amp;utm_campaign=rss_partner_inbound) ⭐️ 4.0/10

Crypto figure Justin Sun publicly called for the delisting of the Trump family-linked WLFI token. He also urged exchanges to issue warnings, restrict deposits, and require disclosure of where funds went.

rss · Cointelegraph · Nov 28, 13:28

**「Background」** WLFI is a token tied to the Trump family, and Sun&\#x27;s remarks are a public call to action rather than a reported regulatory decision or confirmed exchange action.

**Tags**: `#crypto-assets`, `#token-delisting`, `#political-crypto`, `#exchange-regulation`, `#opinion`

---

<a id="item-finance-news-9"></a>
### [AI Token Usage Rises While Spending Stalls on OpenRouter](https://decrypt.co/384204/ai-usage-soaring-spending-stalled-openrouter) ⭐️ 4.0/10

Paid AI token usage on OpenRouter has surged this year as prices fell, but spending there has barely grown since October, according to Decrypt. The report offers no specific figures or baseline for the increase.

rss · Decrypt News · Nov 28, 18:01

**「Background」** OpenRouter is a platform that routes users to various AI models, and its token usage is often watched as a gauge of AI demand. Falling prices can mean more usage without more revenue, which matters for the case that heavy AI infrastructure spending will pay off.

**Tags**: `#AI market trends`, `#OpenRouter`, `#AI infrastructure investment`, `#token pricing`, `#usage metrics`

---

<a id="item-finance-news-10"></a>
### [MarketWatch Explains Tax-Efficient Charitable Giving](https://www.marketwatch.com/story/whats-the-most-tax-efficient-way-to-donate-to-charity-3f5864bb?mod=mw_rss_topstories) ⭐️ 4.0/10

MarketWatch published an explainer by Dan Moisand on how donors can make charitable contributions that benefit both themselves and the recipient. The article is framed as general tax-planning guidance rather than a report on a specific policy change or figure.

rss · MarketWatch · Nov 28, 14:27

**「Background」** Charitable donations can reduce a donor&\#x27;s taxable income, but the size of the tax benefit depends on the type of gift, the donor&\#x27;s income, and how the contribution is structured.

**Tags**: `#personal finance`, `#tax planning`, `#charitable giving`, `#consumer advice`, `#explainer`

---