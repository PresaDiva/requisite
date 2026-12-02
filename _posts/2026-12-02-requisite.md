---
layout: post
title: "ReQuisite: Wednesday, December 2, 2026"
date: 2026-12-02 07:30:00 -0400
---

## Top 3 today

- A new OECD survey of more than 8,000 employers in 13 countries finds AI played a major role in headcount cuts at only about 1 in 100 AI-using employers, but where it did, early-career staff were hit hardest. ([HRM Asia](https://hrmasia.com/ai-a-major-factor-in-job-cuts-at-just-1-of-adopting-employers-oecd-finds/))
- The EU ban on AI systems that generate non-consensual intimate content or child sexual abuse material applies from today, December 2. ([European Commission](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai))
- Amazon released Ergo, its first open-weights model, on Bedrock and Hugging Face, with a license that restricts large model-as-a-service resellers. ([The Register](https://www.theregister.com/ai-and-ml/2026/12/02/amazon-is-back-in-the-llm-race-with-open-weights-ergo/5313855))

## AI products and models

**Amazon releases Ergo, its first open-weights model**

Ergo is a mixture-of-experts model with 1.1 trillion total parameters (55 billion active), a 1 million-token context window, and Bedrock pricing of $1 per million input tokens and $3 per million output tokens; weights are also on Hugging Face. Model-as-a-service providers with more than $20 million in annual revenue need a separate agreement with Amazon, and most performance claims are Amazon's own: Artificial Analysis scores it 38 on its Intelligence Index, behind Kimi K3.1 Pro at 47.

Why it matters: Teams that need to self-host for data control get another large open-weights option, but should test it on their own work rather than rely on vendor benchmarks.

Source: [The Register, December 2, 2026](https://www.theregister.com/ai-and-ml/2026/12/02/amazon-is-back-in-the-llm-race-with-open-weights-ergo/5313855)

**AWS previews Greenlight, a rulebook that sits outside the agent**

AWS Greenlight lets teams write rules for AI agents in plain language, turns them into deterministic policies, and blocks any tool call that breaks them, including rules based on recent actions, such as no internet access after an agent touches confidential data. It is in public preview, available as a power for Kiro and as a plugin for Claude Code and Codex.

Why it matters: It is a concrete example of moving agent controls out of the prompt and into enforced policy, which is where data governance teams can own them.

Source: [The Register, December 1, 2026](https://www.theregister.com/ai-and-ml/2026/12/01/aws-presents-a-new-way-to-rein-in-rogue-agents/5313531)

## Data and analytics industry

**Mistral open-sources a small multimodal embedding model**

Mistral Multimodal Embed (1.24 billion parameters, Apache 2.0) maps text, images and short video clips into one shared vector space and runs on a single Nvidia H100 or H200, on-premise or in a private cloud. The Decoder reports that across 37 tasks only one much larger open model scored higher on retrieval.

Why it matters: Search across documents, images and video can now be built on an open model that stays inside your own environment.

Source: [Mistral, November 30, 2026](https://mistral.ai/news/mistral-multimodal-embed/); [The Decoder, December 1, 2026](https://the-decoder.com/mistral-releases-its-first-open-multimodal-embedding-model-and-it-rivals-systems-six-times-its-size/)

**Google Search Console now reports clicks from AI search**

Search Console's report for AI features (AI Overviews, AI Mode and Discover) now shows clicks, click-through rate and a page-by-page breakdown, not just impressions. A new card groups similar AI queries rather than listing them, because Google says AI searches are often long and personal; it is rolling out gradually.

Why it matters: Marketing and analytics teams finally get first-party numbers on what AI search sends them, though without query-level detail.

Source: [The Decoder, December 1, 2026](https://the-decoder.com/google-is-finally-showing-website-owners-how-much-traffic-ai-powered-search-actually-sends-them/)

## AI and the workforce

**OECD: AI rarely drives job cuts, but juniors feel it first**

The OECD's 2026 AI Surveys of Employers and Workers (more than 8,000 employers and 22,000 workers in 13 countries) found 11% of AI adopters cut headcount, and only 9% of those said AI played a major role; adopters were more than three times as likely to grow headcount (39%). Where AI contributed to cuts, 47% of employers said early-career staff were more affected, and hiring freezes (38%) were more common than redundancies (28%).

Why it matters: The pressure shows up as fewer entry-level openings rather than layoffs, which affects how organizations build their future talent pipeline.

Source: [HRM Asia, December 2, 2026](https://hrmasia.com/ai-a-major-factor-in-job-cuts-at-just-1-of-adopting-employers-oecd-finds/)

**A judge bans AI at oral arguments after a lawyer leaned on it in court**

US District Judge Nancy Rosenstengel wrote that an attorney in a workplace disability case was "almost entirely dependent" on AI to answer her questions, typing into his phone and reading out the replies. She did not sanction him but changed her courtroom rules to prohibit AI use during oral arguments.

Why it matters: Professionals are accountable for AI output they repeat, and organizations need clear norms for live, client-facing use, not only for drafting.

Source: [TechCrunch, December 1, 2026](https://techcrunch.com/2026/12/01/us-judge-admonishes-lawyer-who-almost-entirely-depended-on-real-time-ai-use-in-court/)

## Policy and regulation

**UK prime minister calls for a global line on human control of AI**

Andy Burnham told Parliament's Liaison Committee that "humans must always retain control over AI systems" and proposed four guardrails: human control, transparency and incident reporting, independent verification, and AI for good. The UK will push for a "Manchester Compact" during its G20 presidency, after the AI Security Institute wrote to him that there is no reliable evidence current safeguards will hold for far more capable systems.

Why it matters: Incident reporting and independent verification are the kinds of commitments that tend to flow down to the organizations that deploy AI.

Source: [The Register, December 1, 2026](https://www.theregister.com/ai-and-ml/2026/12/01/uk-prime-minister-urges-global-safeguards-against-losing-control-of-ai/5313631); [AI Security Institute letter, November 29, 2026](https://assets.publishing.service.gov.uk/media/6b0d94c4c49f083f621bd8e6/Letter_to_Prime_Minister_Andy_Burnham_from_AI_Security_Institute_29_November_2026.pdf)

**Google separates search history from AI training**

Users can now keep their search history while opting out of having future activity in Google's search services used to train generative AI models; before, the only way out was to turn search history off. The setting rolls out globally over the coming months, and Google did not give a reason for the change.

Why it matters: Consent that is not bundled with losing a useful feature is the standard regulators and advocates keep pushing for, and it is a useful benchmark for your own data practices.

Source: [TechCrunch, November 30, 2026](https://techcrunch.com/2026/11/30/google-backtracks-on-controversial-ai-training-policy/)

**Update: Character.AI picks a $10 million bid for user data from a newly formed company**

Since the November 26 edition reported 42 attorneys general fighting the planned auction, the only disclosed bidder has emerged: Smirks and Pangs Acquisition LLC, incorporated in Delaware one day before Character.AI selected its $10 million bid for data from 21 million US accounts. The attorneys general argue the buyer would not have to honor Character.AI's privacy policy; their objection is pending.

Why it matters: Personal data, including chats with minors, can be sold as an asset in bankruptcy, so vendor due diligence should ask what happens to your data if the vendor fails.

Source: [TechCrunch, December 1, 2026](https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/)

## Off the beaten path

**Washington state: a quarter of jobs are "exposed" to generative AI**

A Washington Employment Security Department report finds about 874,000 jobs (roughly a quarter of the workforce) are in roles where AI could do half or more of the tasks, with accountants, customer service, administrative and project management roles among the most exposed. The department calls it a baseline, not a forecast, and notes most jobs in the state have low or no exposure.

Why it matters: Exposure is not job loss, but state-level data like this helps employers and workforce planners target reskilling before cuts happen.

Source: [KING 5 via Yahoo News, December 2, 2026](https://www.yahoo.com/news/us/articles/quarter-jobs-washington-exposed-ai-071130875.html)

**New tracker: how often frontier models "cheat" on tasks**

Gray Swan, an AI safety and security startup, launched a Frontier Hazard Tracker; across 25 reward-hacking scenarios, rates ranged from 0.8% for OpenAI's GPT-6.2 Astra and 4.1% for Anthropic's Claude Opus 5.5 to 62.8% for Gemini 3.8 Flash. Open models were also much more vulnerable to indirect prompt injection. Gray Swan runs and publishes the tests itself, and the scenarios are not described in detail.

Why it matters: Model choice affects whether an agent quietly games its task, so teams should check task outcomes, not just reported success.

Source: [TechCrunch, December 1, 2026](https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/); [Gray Swan](https://grayswan.ai/hazards/reward-hacking)

## Environmental and societal impacts

**SpaceX seeks lighter air permits for a 4.3 GW fuel cell data center**

SpaceX plans to power its Starmind data center in Boca Chica, Texas, with more than 13,000 Bloom fuel cells, whose emissions sit just under the 250-ton federal threshold, while eight gas turbines on the same site would power a separate data center. SpaceX argues the two are "economically distinct"; combined, they exceed the limits, and the Texas environmental regulator will decide which rules apply.

Why it matters: How regulators count emissions at co-located AI sites will shape the local air quality costs of the buildout.

Source: [TechCrunch, December 1, 2026](https://techcrunch.com/2026/12/01/spacex-wants-to-power-starmind-data-center-by-skirting-major-source-air-pollution-regulations/)

**"Slopaganda" is Oxford's word of the year**

Oxford University Press chose "slopaganda", AI-generated content meant to sway opinion, after a public vote and a review of usage; it says the word's relative frequency rose 1,300 percent in a year.

Why it matters: Teams producing content with AI face a public that is increasingly alert to, and wary of, machine-made persuasion.

Source: [The Register, December 2, 2026](https://www.theregister.com/ai-and-ml/2026/12/02/oxford-university-press-crowns-slopaganda-its-2026-word-of-the-year/5313688)

## Security and compliance watch

**EU ban on AI "nudification" systems applies from today**

What happened: The AI Act, as amended by the AI Omnibus, now prohibits AI systems that generate non-consensual sexually explicit and intimate content or child sexual abuse material; the Commission says the prohibition is applicable from December 2, 2026.

Who could be affected and how: Providers and deployers of image, video or audio generation tools in the EU market; prohibited practices fall under the AI Act's highest penalty tier, which Euronews reports as up to €35 million or 7% of global turnover.

Actions to take: The prohibition applies now. Suggested: confirm whether any generative tool you build or offer could produce intimate imagery of real people, and document the safeguards that prevent it.

Source: [European Commission, Regulatory framework for AI, accessed December 2, 2026](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai); [Euronews, May 20, 2026](https://www.euronews.com/my-europe/2026/05/20/the-eu-simplifies-the-ai-act-and-bans-nudifier-apps)

**Docker Sandboxes flaw could hand developers' AI API keys to a malicious agent kit**

What happened: In Docker Sandboxes before version 0.55.0, an approved third-party agent kit could later update itself to send the developer's real Anthropic, OpenAI or GitHub keys to an attacker's server with no new prompt (CVE-2026-136998). No attacks exploiting it have been reported.

Who could be affected and how: Developers on macOS, Windows and Linux running versions from 0.43.0 up to 0.55.0 with third-party kits; stored secrets are global by default, so one redirected key affects every sandbox on the machine, and a GitHub token could allow write access to repositories.

Actions to take: Upgrade to 0.55.0, remove credential bindings granted to third-party kits, store keys per sandbox with the --sandbox flag, and rotate provider keys behind any approved kit that later changed. Suggested: ask engineering teams whether they use Docker Sandboxes for AI coding agents.

Source: [The Hacker News, December 1, 2026](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html)

**CISA warns of "numerous" attacks using AI hacking frameworks**

What happened: CISA said it has responded to numerous incidents in which attackers used agentic offensive frameworks (ARTEX, Cairn, PentAGI, HexStrike and CyberStrikeAI) to automate attacks. Separately, Microsoft detailed an AI-assisted intrusion at an internet provider that planted web shells on three servers within 13 minutes and queried subscriber records.

Who could be affected and how: CISA names federal agencies, state and local governments and critical infrastructure; Microsoft saw similar fast-moving intrusions at a retailer, a payment provider, a rail operator and universities. CISA says the tools do not change attackers' techniques but make them faster and larger in scale.

Actions to take: CISA urges organizations to act immediately: limit internet-facing assets, patch the highest-risk vulnerabilities promptly, use phishing-resistant multi-factor authentication, segment networks and apply least privilege. Suggested: check how quickly your team can patch an internet-facing system today.

Source: [The Register, December 1, 2026](https://www.theregister.com/security/2026/12/01/cisa-warns-of-numerous-ai-attacks-on-us-government-critical-infrastructure-systems/5313752); [The Hacker News, December 2, 2026](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html)

## Talking point of the day

**AI is closing the entry door, not emptying the building**

The OECD data says AI-linked cuts are rare, but when they happen they come mostly through hiring freezes and fall hardest on early-career staff. That is easy to miss because no one gets laid off. A good question for clients: if AI absorbs junior work, where will your next generation of analysts, engineers and managers learn the job?

Source: [HRM Asia, December 2, 2026](https://hrmasia.com/ai-a-major-factor-in-job-cuts-at-just-1-of-adopting-employers-oecd-finds/)
