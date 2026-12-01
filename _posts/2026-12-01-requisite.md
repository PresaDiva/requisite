---
layout: post
title: "ReQuisite: Tuesday, December 1, 2026"
date: 2026-12-01 07:30:00 -0400
---

## Top 3 today

- Anthropic is pausing broad releases of new frontier models and delaying its next pretraining run by at least six weeks, moving more than 100 staff onto safety work. ([The Decoder](https://the-decoder.com/anthropic-pauses-frontier-model-releases-and-shifts-over-100-staff-to-safety-as-amodei-pushes-for-ai-legislation/))
- UK ministers say an attack that took the Department for Work and Pensions' public online services offline was "enabled by AI tools", and three reviews are now under way. ([The Register](https://www.theregister.com/public-sector/2026/12/01/uk-ministers-blame-ai-assisted-hackers-for-benefits-system-meltdown/5313605))
- AWS Glue Data Catalog can now add Snowflake Horizon and Databricks Unity Catalog as catalogs, with combined lineage and search by meaning. ([AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-third-party-catalog-integrations/))

## AI products and models

**Anthropic hits pause on frontier releases and moves 100+ staff to safety**

Anthropic has pushed back pretraining of its next model generation from November to January (at least six weeks), paused broad releases of new frontier models and several planned launches, and is testing a 14-day hold before using a newly trained model to help build future ones. CEO Dario Amodei also set out five principles for binding rules on frontier developers, including government testing with the power to halt releases and embedded evaluators modeled on bank supervision; Al Jazeera reports the company says it found and fixed more than 18,000 security issues in its internal systems.

Why it matters: Teams planning around Anthropic's next model should expect a later date, and the source does not say whether currently available products change.

Source: [The Decoder, November 30, 2026](https://the-decoder.com/anthropic-pauses-frontier-model-releases-and-shifts-over-100-staff-to-safety-as-amodei-pushes-for-ai-legislation/); [Al Jazeera, November 30, 2026](https://www.aljazeera.com/economy/2026/11/30/anthropic-delays-ai-model-release-to-focus-on-safer-technology)

**OpenAI's Codex can now drive a browser and desktop in the cloud**

Codex Cloud can now control a browser and desktop on an OpenAI virtual machine to build and test web apps or reproduce bugs, and tasks keep running after the user closes their laptop. Plus, Pro and Business customers can start a standard environment without a repository; OpenAI's documentation says browser and desktop access is not available for every cloud task.

Why it matters: Support and engineering teams can hand an agent a customer's reproduction steps and review a live preview of the result, which shifts the human role toward checking the agent's work.

Source: [The Decoder, December 1, 2026](https://the-decoder.com/codex-gains-browser-and-desktop-control-letting-it-build-and-test-web-apps-autonomously/)

## Data and analytics industry

**AWS Glue Data Catalog now pulls in Snowflake Horizon and Databricks Unity Catalog**

Users can add either catalog to Glue Data Catalog from the AWS console, query its datasets with AWS analytics engines, annotate them with business context and search them by meaning. Lineage from the source catalogs is merged with AWS lineage into one graph, refreshes run on a schedule you choose, and read-only system tables expose the metadata for SQL queries.

Why it matters: Organizations running more than one data platform get a single place to search and trace data across them, though the announcement does not say whether the feature is in preview or generally available.

Source: [AWS What's New, November 29, 2026](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-third-party-catalog-integrations/)

**S3 buckets can now default to Intelligent-Tiering**

Amazon S3 general purpose buckets can now be set to use S3 Intelligent-Tiering as their default storage class, so any upload without a storage class header lands there instead of S3 Standard. It is available in all AWS Regions at no extra charge beyond Intelligent-Tiering pricing, and requests that name a storage class work as before.

Why it matters: Data teams can cut storage costs on lakes with unpredictable access patterns by changing one bucket setting rather than every pipeline.

Source: [AWS What's New, November 29, 2026](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-intelligent-tiering-default-storage-class/)

## AI and the workforce

**AWS adds agent-first Docs, Sheets and Slides to its Quick assistant**

AWS is adding Quick Docs (preview in December), with Quick Sheets and Quick Slides following in January 2027, where AI agents work inside files with their own cursor and suggest edits users accept or reject. The apps are included in the existing $20 and $40 per-user monthly plans and import and export Word, Excel and PowerPoint files.

Why it matters: The Decoder says AWS is betting agents will create and maintain most documents, which changes what knowledge workers spend their time on and what managers need to review.

Source: [The Decoder, November 30, 2026](https://the-decoder.com/amazon-starts-rolling-out-ai-office-tools-in-december-betting-ai-will-take-over-most-document-work/)

**An AI agent on every managed desktop, with the user's permissions**

In preview, each Amazon WorkSpaces user can get an AI agent configured for their role and bound by company policy, with admins choosing models per persona and approving tools such as GitHub and Asana. Agents acting on a user's behalf inherit that user's permissions, and the preview's usage logs record token counts but not prompts, responses or connector calls.

Why it matters: The analysis notes IT should review entitlements before pairing agents with roles, because any over-broad access a person has becomes the agent's access too.

Source: [SiliconANGLE, November 30, 2026](https://siliconangle.com/2026/11/30/aws-reinvent-2026-the-cloud-desktop-becomes-the-control-point-for-ai-agents/)

**AI is burying open source maintainers in work**

A Register column gathers evidence that AI is overloading the small group of people who maintain open source software: a GitHub and Microsoft pilot turned 9,791 raw AI findings across six projects into 99 reviewed reports, of which maintainers had fixed 55 by November 15. VideoLAN's CEO says merge requests from contributors new to the codebase are of very poor quality, and Chainguard says it now relies mostly on agents for code reviews.

Why it matters: Most data stacks depend on open source, and the column argues the companies profiting from AI need to give maintainers more money and help.

Source: [The Register, December 1, 2026](https://www.theregister.com/columnists/2026/12/01/ai-wont-kill-open-source-itll-just-work-the-maintainers-into-the-ground/5313261)

## Policy and regulation

**Nvidia will require non-US neoclouds to run its GPU tracking service**

Nvidia says non-US "neocloud" providers buying its top products must deploy its Fleet Intelligence service, which it describes as a way to verify GPU identity and location for US Bureau of Industry and Security audits. Nvidia declined to say whether the rule is retroactive, whether customers pay, or whether older Hopper GPUs are covered.

Why it matters: Organizations renting AI compute outside the US may see new compliance checks from their providers, and key terms are still unanswered.

Source: [The Register, November 30, 2026](https://www.theregister.com/public-sector/2026/11/30/nvidia-cracks-down-on-chinese-chip-smuggling-with-new-gpu-tracking-mandate/5313464)

## Off the beaten path

**Generative AI is still a sliver of mobile traffic, but its shape is different**

Ericsson's November Mobility Report found generative AI's share of mobile data traffic on one operator's network rose fivefold in 18 months, from 0.06% to 0.31%. AI traffic is more upload-heavy than typical mobile traffic (70:30 download to upload versus about 90:10), and ChatGPT accounts for about 70% of AI traffic.

Why it matters: The figures come from a single operator's network, but they give a rare measured view of how people actually use AI on the move rather than a survey estimate.

Source: [The Register, November 30, 2026](https://www.theregister.com/networks/2026/11/30/ai-barely-dents-mobile-traffic-as-ericsson-warns-of-heavier-demands-ahead/5313321)

## Environmental and societal impacts

**Washington's governor pitches "the most comprehensive data center regulations in the country"**

Gov. Bob Ferguson will propose ending the state's last tax exemption for new data center facilities (projected at about $25 million a year) and wants developers to pay for the power they use, meet strict water standards, contribute to clean energy goals and disclose their water and energy use. He also wants to bar state and local agencies from signing nondisclosure agreements on data center projects.

Why it matters: Disclosure rules and power-cost requirements like these would change the cost and transparency of the infrastructure behind AI services, though the plan still has to pass the legislature.

Source: [Office of the Governor of Washington, November 30, 2026](https://governor.wa.gov/news/2026/governor-ferguson-announces-plan-end-data-center-tax-breaks-establish-most-comprehensive-regulations)

**Opposition to AI data centers is spreading across Europe, including Ireland**

AFP reports protests and legal challenges in Ireland, Finland, Belgium, France, Germany and Britain, with campaigners in several countries calling for moratoriums. In Ireland, data centers used 23% of metered electricity last year, up from 5% in 2015, and residents in Naas are opposing two large projects.

Why it matters: Local resistance and grid strain can delay the capacity that European AI and data plans depend on.

Source: [France 24 (AFP), November 30, 2026](https://france24.com/en/live-news/20261130-european-opposition-mounts-to-ai-data-centre-boom)

**A prize-winning author wrongly flagged by an AI detector had to prove his innocence**

Caine Prize winner Simbarashe Kundizeza was accused of using AI after the detector Pangram labeled nearly all of his story as AI-generated. The prize committee cleared him on November 12 without using detectors, reviewing draft timestamps, metadata and emails and interviewing his editor.

Why it matters: Any organization using AI detectors on people's work should expect false positives and have an evidence-based review process before acting.

Source: [The Decoder, November 30, 2026](https://the-decoder.com/clearing-an-accused-author-took-early-drafts-emails-and-interviews-after-an-ai-detector-got-it-wrong/)

## Security and compliance watch

**UK blames an AI-enabled attack for the DWP online services outage**

What happened: The Department for Work and Pensions took its online services offline after its monitoring flagged suspicious activity, and on Monday Work and Pensions Secretary Pat McFadden told MPs "we believe that this was a deliberate and malicious attack enabled by AI tools", without saying how. DWP reports no evidence of customer data loss, has notified the Information Commissioner, and public-facing services have no restoration date.

Who could be affected and how: Benefit and pension claimants in the UK, who are being directed to phone helplines or Jobcentres; DWP says regular payments are continuing. Government services may also be brought under the Cyber Security and Resilience Bill through a planned amendment.

Actions to take: The government has ordered a review by its chief information security officer, an expert-led review of DWP's digital resilience and a review of how to speed up cyber defenses across Whitehall. Suggested: if you work with public-sector clients or rely on DWP data feeds, check your manual fallback for an extended outage.

Source: [The Register, December 1, 2026](https://www.theregister.com/public-sector/2026/12/01/uk-ministers-blame-ai-assisted-hackers-for-benefits-system-meltdown/5313605)

**Canada's export permit system breached in a suspected AI-assisted attack**

What happened: Global Affairs Canada took its New Export Controls Online (NEXCOL) system offline after a breach and restored it on Saturday. The foreign minister said the activity "appears to be" the work of attackers using AI-enabled tools, but neither government statement says what evidence points to AI, and it is not yet known whether data was accessed.

Who could be affected and how: NEXCOL account holders, mainly exporters of military and strategic goods, whom officials are contacting; anyone whose information is found to be affected will be notified.

Actions to take: The investigation is ongoing and the government says it may temporarily take some public-facing services offline while patches are applied. Suggested: if your organization holds a NEXCOL account, confirm who would receive the government's notice and review what information you have submitted.

Source: [The Hacker News, December 1, 2026](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html)

**Claude finds a theoretical quantum attack on post-quantum encryption math, but no practical threat**

What happened: Anthropic reported that its unreleased Claude models found a quantum algorithm that could in theory attack some math behind the NIST standards ML-KEM and ML-DSA faster than previously known methods. An independent group of 21 cryptographers found it needs vastly more computation than existing attacks, calling its scale "galactic", and Anthropic says today's systems are not affected.

Who could be affected and how: Organizations planning or running post-quantum cryptography migrations; there is no immediate exposure, but Anthropic says it has less confidence that structured lattices will hold up over the long term.

Actions to take: Both Anthropic and the review group say post-quantum migration should continue; the group recommends using the highest security level each application supports, hybrid schemes with different mathematical foundations, and systems that can swap schemes quickly. Suggested: confirm your encryption roadmap allows algorithms to be changed without a rebuild.

Source: [The Hacker News, December 1, 2026](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html)

## Talking point of the day

**An agent with your access is only as safe as your access**

AWS's new desktop agents act with the signed-in user's permissions, and the preview logs count tokens but do not record prompts, responses or tool calls. That makes a quiet governance problem urgent: years of over-broad entitlements become agent entitlements on day one. A good client question is whether anyone has reviewed role access, and agreed what agent activity gets logged and who reads it, before agents arrive on staff desktops.

Source: [SiliconANGLE, November 30, 2026](https://siliconangle.com/2026/11/30/aws-reinvent-2026-the-cloud-desktop-becomes-the-control-point-for-ai-agents/)
