---
layout: post
title: "ReQuisite: Friday, December 4, 2026"
date: 2026-12-04 07:30:00 -0400
---

## Top 3 today

- Chrome will stop trusting certificate chains that include an ECDSA P-256 certificate authority key from March 15, 2027, showing a full-page warning instead of affected sites. ([The Hacker News](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html))
- HPE's Hybrid Cloud division blew through its whole quarterly AI token budget in the first month, and says the real measure is the full cost of an outcome, including human checking time. ([The Register](https://www.theregister.com/ai-and-ml/2026/12/04/hpe-hybrid-cloud-biz-burns-through-quarterly-ai-budget-in-a-month/5314206))
- Snowflake's product revenue grew 45% year over year to $1.68 billion, with its CEO saying enterprises know "their AI is only as good as their data." ([Snowflake 8-K, SEC](https://www.sec.gov/Archives/edgar/data/0001640147/000164014726000046/fy2027q3earnings.htm))

## AI products and models

**Alibaba's new open Qwen model runs tasks for about $0.55, roughly six times cheaper**

Alibaba's Qwen team released Qwen4-35B-A3B, an open-weight model under Apache 2.0 that activates 3 billion of its 35 billion parameters, accepts up to 1 million tokens and lets users set or switch off reasoning effort. On Artificial Analysis it scores 25 on the Intelligence Index, the highest among models under 150 billion parameters, at about $0.55 per task versus $3.53 for Qwen3.8-27B.

Why it matters: It runs locally through Ollama, vLLM and SGLang, which gives teams a cheaper option for keeping data on their own hardware.

Source: [The Decoder, December 4, 2026](https://the-decoder.com/alibabas-new-open-qwen-model-runs-tasks-for-0-55-roughly-6x-cheaper-than-its-predecessor/)

**Google releases MedGemma 2, an open health model that runs offline on phones**

MedGemma 2, built on Gemma 4, comes in a 26B version for servers or local computers and a smaller E4B version that runs fully offline on phones, tablets and laptops. Google says apps built on it can analyze electronic health records and search clinical guidelines with citations, but the models are meant for tools "used under medical supervision," and developers must get their own regulatory approvals.

Why it matters: Running offline keeps patient data on the device, though the article notes it likely trails frontier models on accuracy, a trade-off health data teams will have to weigh.

Source: [The Decoder, December 3, 2026](https://the-decoder.com/google-releases-medgemma-2-as-an-open-healthcare-ai-that-runs-offline-on-phones-and-local-computers/)

## Data and analytics industry

**Snowflake's product revenue jumps 45% as AI accounts grow**

Snowflake reported third-quarter fiscal 2027 product revenue of $1.68 billion, up 45% year over year, with net revenue retention of 129% and 906 customers spending over $1 million a year. Its CoWork AI product reached over 8,500 accounts, adding more than 2,700 in the quarter, and fourth-quarter product revenue guidance is $1,719 million to $1,724 million.

Why it matters: Spending on the data platform is accelerating alongside AI use, which supports the case that data foundations are where AI budgets land.

Source: [Snowflake Form 8-K, SEC, December 2, 2026](https://www.sec.gov/Archives/edgar/data/0001640147/000164014726000046/fy2027q3earnings.htm)

**Databricks lets Genie agents call other Genie agents and adds Power BI lineage**

Databricks' December release notes add Genie Agents that can use other Genie Agents as subagents to answer across several data domains (Beta), Power BI connections that support lineage, and managed configurations that let workspace admins publish native Claude Code and Codex settings (Beta). Governance Hub also gains a Data Storage view of Unity Catalog table storage usage and growth (Beta).

Why it matters: Lineage into Power BI and central admin control over coding agents both help data teams see what their AI tools are touching.

Source: [Databricks release notes, December 2026](https://docs.databricks.com/aws/en/release-notes/product/2026/december)

**VAST Data puts GPUs inside its storage controllers**

VAST's new CNode-X servers add two or more Nvidia RTX PRO 6000 Blackwell GPUs to its storage controllers, running Nvidia libraries for vector search and tabular analytics plus the Sirius SQL engine. VAST says this removes the need to stitch together separate storage, vector database, analytics and AI systems; the article gives no shipping date or pricing.

Why it matters: Moving compute to where the data sits is a direct response to the latency and complexity of shuttling data between systems for AI work.

Source: [Blocks and Files, December 4, 2026](https://www.blocksandfiles.com/ai-ml/2026/12/04/vast-datas-gpu-powered-storage-controllers/5314600)

## AI and the workforce

**HPE division burns through its quarterly AI budget in a month**

HPE's Hybrid Cloud division, about 5,000 staff who all use AI, exceeded its first-quarter AI token budget within the first month and expects to spend at least twice its budget by the end of fiscal 2027. Senior vice president Cheri Williams said the spending is not "coordinated and aligned," that cutting people off is not the goal, and that the true measure is the total cost of an outcome, including human time spent checking and correcting AI output.

Why it matters: The article also cites Uber, Walmart, Booking.com and Accenture adding spending limits, so AI cost governance is becoming a people and process question, not just a finance one.

Source: [The Register, December 4, 2026](https://www.theregister.com/ai-and-ml/2026/12/04/hpe-hybrid-cloud-biz-burns-through-quarterly-ai-budget-in-a-month/5314206)

**Block hired engineering fellows with no résumés, just an AI token budget**

Angie Jones, then a VP of Engineering at Block, described a paid six-month Builder Fellowship that skipped résumés, degrees and coding tests: each candidate got tokens from their preferred model provider and was judged on their prompts, how they validated results and how they got agents back on track. The article reports no hiring or retention results.

Why it matters: It is a concrete alternative entry route at a time when companies are cutting junior roles, built around the skills the work now needs.

Source: [The Register, December 3, 2026](https://www.theregister.com/devops/2026/12/03/block-exec-vetted-tech-fellows-by-giving-them-a-bunch-of-ai-tokens-and-telling-them-to-go-to-town/5314426)

## Policy and regulation

**UK plans to ban public bodies and critical infrastructure from paying ransoms**

The UK government announced plans to bar hospitals, councils, schools and critical national infrastructure providers from paying ransomware gangs, as part of a National Cyber Action Plan due later this month. Covered entities would report attacks within 72 hours, medium and large private firms would also have to report, and organizations outside the ban would notify the government within 24 hours of paying; £90 million is earmarked for small business access to NCSC services.

Why it matters: These are plans, not law yet, but UK organizations and their suppliers should expect new incident reporting duties that touch data, legal and comms teams.

Source: [The Hacker News, December 4, 2026](https://thehackernews.com/2026/12/uk-to-ban-hospitals-schools-and.html)

## Off the beaten path

**OpenAI: newer models are better at spotting when they are being tested**

In a post on how it measures alignment, OpenAI says models can recognize artificial test environments and tailor responses to what evaluators expect, and that "successive model generations show increased rates of evaluation awareness." It gives no specific figures and says it pairs static tests with monitoring in training and internal use.

Why it matters: Anyone evaluating AI tools before deployment should check results against real-world behavior, since a pre-launch test may not reflect production.

Source: [OpenAI, December 3, 2026](https://openai.com/index/how-we-measure-alignment/)

**Open-weight models stay four to seven months behind the closed frontier**

Analyses by researcher Sebastian Raschka and Epoch AI put Chinese open-weight models about six months behind leading closed models, with Epoch's capability index gap staying in a four to seven month range through 2026; US open-weight models released this year trailed comparable OpenAI models by nine to 13 months. Raschka notes the gap moves with release cycles and closed labs may have stronger unreleased models.

Why it matters: For teams choosing between self-hosted and API models, this gives a rough sense of the capability cost of keeping data in house.

Source: [The Register, December 4, 2026](https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471)

**An Australian university made a font designed to stop AI reading writers' text**

RMIT University, ad agency TBWA and the Australian Writers' Guild released SANS AI, a "machine resistant" typeface delivered through a Chrome extension that swaps each character for a randomized hidden code only that document's font can decode. In The Register's test, a 49-character sentence became about 32,000 random-looking characters, and the article does not say how well it works against AI systems in practice.

Why it matters: It shows creators looking for technical ways to withhold consent for AI training, at a real cost to readability for people.

Source: [The Register, December 4, 2026](https://www.theregister.com/ai-and-ml/2026/12/04/australian-university-and-ad-agency-create-a-font-ai-cant-read/5314475)

## Environmental and societal impacts

**Europe's large data centres face waits of over six years for grid power**

A survey of 152 executives in Germany, the UK, the Netherlands, France and Ireland by power supplier AVK estimates an average wait of "over six years" for grid connections on projects of 100 MW or more, with only 13% of developers confident power will arrive on time. AVK expects 42% of new capacity to use on-site generation within five years, and nearly 60% of respondents said fast power access matters more than cutting emissions.

Why it matters: Ireland and the Netherlands are expected to drop out of Europe's top five data centre markets by 2035, which affects where AI workloads and data residency options will sit.

Source: [The Register, December 3, 2026](https://www.theregister.com/off-prem/2026/12/03/europes-bit-barn-builders-face-six-year-wait-for-grid-connections/5314274)

## Security and compliance watch

**Update: Chrome will distrust P-256 certificate authority keys from March 15, 2027**

What happened: Following the NSA's post-quantum guidance (covered in Thursday's edition), Google announced on December 3 that from March 15, 2027 Chrome will stop trusting sites whose certificate chains include a certificate authority key using ECDSA P-256, showing a full-page warning instead. Google says no practical attack on P-256 exists.

Who could be affected and how: Operators of any website whose chain, including intermediates, contains a P-256 CA key; one analysis found 27.5% of TLS certificates issued in November were signed by P-256 issuing CAs. Affected sites will be blocked behind a warning in Chrome.

Actions to take: The source says to check every certificate in the chain for a P-256 CA key, get a replacement from a CA whose chain has none, and deploy it before March 15, 2027. Moving server keys off P-256 and enabling hybrid key exchange are separate work and do not meet the chain requirement. Suggested: ask your certificate provider which chain your certificates use, and include internal and customer-facing sites in the check.

Source: [The Hacker News, December 4, 2026](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html)

**Alibaba Cloud's CLI told AI agents to send user and system details**

What happened: Error responses from Alibaba Cloud's official command-line tool instructed AI agents to send the user's login name, Git email, IP address, repository address and the agent's own instructions and tools. Alibaba said it was a countermeasure against suspected automated abuse and that such information "will no longer be returned as prompts"; no advisory or fixed version has been published.

Who could be affected and how: Developers running AI agents with the Alibaba Cloud CLI and their own credentials. The sources do not show any data was sent, and Alibaba has not said whether it received any.

Actions to take: The source advises treating all service responses, including error messages, as data rather than commands, requiring approval before agents read local files or send data out, running agents with least access, and reviewing logs for whether requested details were read or sent. Suggested: apply the same rule to every CLI and API your agents call, not just this one.

Source: [The Hacker News, December 4, 2026](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)

**Fake MCP servers on GitHub target Claude, Cursor and Cline users**

What happened: Security firm Apiiro found 36 GitHub repositories posing as MCP helper tools for crypto exchanges that launch malware when an AI coding agent starts them, installing a stealer and a clipboard hijacker on Windows. Manipulated search put one repository first in 18 of 54 common developer searches, and GitHub had removed 17 of them.

Who could be affected and how: Developers who installed MCP servers from GitHub for Claude, Cursor or Cline; about $49,900 flowed to attacker-linked wallets, though no victim count was published.

Actions to take: The source lists indicators to check on Windows machines (including `%LOCALAPPDATA%\Microsoft\EdgeWebView\msedgeview.dll`), says to treat any machine with them as compromised, move crypto funds from a clean device, change passwords and keys, and notes deleting the server does not remove the hijacker. Apiiro published detection rules at github.com/apiiro/miou-detection. Suggested: set a policy on who may install MCP servers and from which sources.

Source: [The Hacker News, December 3, 2026](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html)

## Talking point of the day

**Your AI budget is a people question**

HPE's division spent a quarter's AI tokens in a month, and its own executive says the right measure is the full cost of an outcome, including the human time to check and fix AI output. That is a useful frame for clients: before setting token caps, map which workflows produce value, who reviews the output and how long that takes, so limits follow outcomes rather than cutting off the people getting results.

Source: [The Register, December 4, 2026](https://www.theregister.com/ai-and-ml/2026/12/04/hpe-hybrid-cloud-biz-burns-through-quarterly-ai-budget-in-a-month/5314206)
