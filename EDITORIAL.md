# ReQuisite house format

The daily task reads this file before writing each edition and follows it. It is the
single place to change how an edition reads. `.github/scripts/check_posts.py` enforces
the numbers below for posts dated on or after 2026-12-04.

## The promise

A four-minute read, and something you'd forward. Readers should come away knowing the
few things that changed for people who lead data and AI work, and what to do about them.
If a story wouldn't change what a reader says or does this week, leave it out.

## Hard limits (checked)

- Whole edition: 900 words or fewer (link URLs don't count). Aim for 650 to 850.
- Stories: 7 or fewer across all sections, Security and compliance watch included.
  Talking point and Top 3 don't count. Five good stories beat seven.
- At most 2 stories per section. Most days most sections will be missing, which is fine.
- Top 3: exactly 3 bullets, 25 words or fewer each.
- Headline: 12 words or fewer.
- Story summary: one paragraph, 45 words or fewer.
- "Why it matters:" 25 words or fewer.
- Security labelled lines ("What happened:", "Who could be affected and how:",
  "Actions to take:"): 35 words or fewer each. "Suggested:" is optional, 25 words or fewer.
- Talking point: 70 words or fewer, after its headline.
- Front matter needs `subject:`, the email subject line, 70 characters or fewer.

## Choosing stories

Pick the 5 to 7 stories that most affect people doing data and AI work: their teams,
their customers, their obligations. Prefer one strong story over two related ones;
fold a related development into the stronger story's summary. A model launch only
makes the cut if it changes what teams can do or what it costs. Security items need
wide reach or a real deadline. Everything else in the strict accuracy rules still applies.

## Writing

- **Subject line:** the most interesting takeaway of the day as a plain statement, not a
  date. Good: "AI isn't cutting jobs. It's closing the entry door." Bad: "ReQuisite:
  Wednesday, December 2, 2026". No clickbait, nothing the source doesn't support.
- **Headlines say what changed and why you'd care,** in plain words, like a smart friend
  telling you over coffee. Good: "Amazon gives away a big model, with strings."
  Bad: "Amazon releases Ergo, its first open-weights model".
- **Summary:** what happened, in one or two short sentences. One number, the one that
  matters. Skip model specs, parameter counts and benchmark tables unless they are the story.
- **Why it matters:** talk to the reader ("your team", "your vendors"). Say what it
  means for them or what to check. Never restate the summary.
- **Top 3:** the three things to know if they read nothing else, each a full sentence
  with its link.
- **Talking point:** a point of view Chelsea would actually raise with a client, ending
  with the question she'd ask.
- Voice: warm, direct, a little wry. Contractions are fine. Take a side when the source
  supports it. Vary sentence length.
- Avoid: "It's not X, it's Y", stacked threes, "Here's why", "crucial", "landscape",
  "leverage", "navigate", "robust", "seamless", "underscore". No em dashes.
- Updates to earlier stories: headline starts with "Update:", and one clause says what's
  new since which day's edition.

## Structure (unchanged, the site and email depend on it)

Front matter:

```
---
layout: post
title: "ReQuisite: Wednesday, December 2, 2026"
subject: "AI isn't cutting jobs. It's closing the entry door."
date: 2026-12-02 07:30:00 -0400
---
```

Then the body, starting at `## Top 3 today`. Section headings, in this order, leaving out
any with no stories: Top 3 today, AI products and models, Data and analytics industry,
AI and the workforce, Policy and regulation, Off the beaten path, Environmental and
societal impacts, Security and compliance watch, Talking point of the day.

Each story is: a paragraph that is only the bold headline, a summary paragraph, a
"Why it matters:" paragraph, and a "Source:" paragraph with the link, publication and date.
Security stories use "What happened:", "Who could be affected and how:", "Actions to take:"
(and optionally "Suggested:") in place of the summary and "Why it matters:".
