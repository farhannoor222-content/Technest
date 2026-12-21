---
name: blog-direct-answers-leadins
description: "Farhan's writing rules for every blog - direct answers first, two-line list lead-ins, full forms at first use"
metadata:
  node_type: memory
  type: feedback
---

Farhan, 11 Dec 2026, reviewing the published Disability Assessor post. Apply to every blog from now on:

- **Lead-in before every bullet list or table:** at least two lines, with real information. Not "For PIP work, you need:" or "The good points can include:". A list directly under a heading (Quick Overview) gets a lead-in too.
- **Say what words refer to:** no bare "Both look at function"; name the two things.
- **Full form at first use** of every abbreviation, e.g. Personal Independence Payment (PIP), Department for Work and Pensions (DWP), Disclosure and Barring Service (DBS).
- **Direct, never poetic or slogan-like**, especially the first sentence of a section. Rejected: "A good move starts before the job advert."

Added by Farhan later the same day, "from next" (new blogs onward; published posts were not asked to change):

- **No questions in the meta description or excerpt.** Statements only.
- **First paragraph of the intro: a direct answer in 3 sentences, 40-50 words in total**, saying exactly what the reader came to know. Count the words before it goes into the Doc.

- **First paragraph: never name another brand or organisation** (not even the NHS; say "public health service").
- **No external links anywhere in the intro.**

**Why:** AI Overviews pick up direct answers, not slogans (Farhan's words). Vague short lead-ins read as unfinished.
**How to apply:** check these before the draft goes into the Doc, and again before publishing ([[blog-publishing-workflow]]). Put them in the writing prompt given to ChatGPT.

**Layout bug found the same day:** the rl- bullet CSS makes each li a flex row, so an li containing a link or bold text splits into columns. When building the post, wrap the content of such li elements in one span.

Farhan, 11 Dec 2026, on the box-grid list (rl-icons) in the live post: "write it as text bullet points, no HTML needed, it does not look good". Lists of sentence-length items get a plain ul with no styled class.

Farhan, 11 Dec 2026: changed heading "Which Professions Can Apply?" to "Can You Apply?", and was unhappy at having to correct the same post again and again. Headings speak to the reader as "you". Before publishing, read every heading, lead-in and list on the rendered page in one full pass and fix everything then.
