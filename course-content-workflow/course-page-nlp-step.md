---
name: course-page-nlp-step
description: "From 2026-11-29: extra step before the ChatGPT outline prompt, using competitor content in Google's Natural Language demo to get NLP entities"
metadata:
  node_type: memory
  type: feedback
---

Farhan (2026-11-29) added an extra step to course content, done before sending the outline prompt (Tab 11) to ChatGPT in [[chatgpt-course-page-workflow]]:

1. While checking competitors, copy each competitor's whole page content. If a page is not copyable, ignore it (do not work around copy protection).
2. Open https://cloud.google.com/natural-language, go to "Natural Language API demo" > "Try the API", paste the content in the text box and click Analyze.
3. An "I'm not a robot" check may appear. Farhan said to click it, but Claude must not complete CAPTCHAs. Pause, ask Farhan to tick it, then continue.
4. Copy the listed entities from all categories except Number.
5. Add them after the end of the outline prompt, and ask ChatGPT to optimise the content with these NLP terms: not all are required, use as many as fit naturally.

**Coverage target (Farhan, 2026-11-29):** NLP optimisation must reach at least 50%, and Claude decides which terms are must-have. Farhan confirmed on 2026-11-29 that the 50% is counted on the relevant terms, not on every term Google returns. How applied (the split is my method): drop shopping, website, other-provider and out-of-curriculum terms, merge variants, split the rest into must-have (core topic, law, process and role terms, about 45; aim for all that are accurate) and supporting (about 80; with must-have, at least 50% overall). Measure on the finished doc export, then recheck the 1050-word limit and the 20-repeat limit ("safeguarding" jumps easily). Report both counts and any term left out. Give ChatGPT the must-have list separately in the outline prompt.

**Bold and report (Farhan, 2026-11-30, from now on):** ask ChatGPT in the outline prompt to bold the NLP terms it uses in the content. Also give a report before the content showing the percentage of NLP terms used. After my edits, check that the bolding still matches the terms really in the final doc. Measure the report on the final doc, not on ChatGPT's own claim: percentage and counts for must-have, supporting and total relevant terms, plus any must-have left out. Farhan answered on 2026-11-30: the report goes at the top of the course doc, before the content. This is an exception to [[no-editor-section]] for the NLP report only. Keep it short, clearly separate from the page copy, and leave it out of the page word count and the coverage count.

**One run (Farhan, 2026-11-29):** collect all competitors' content first, then put it all into the demo at once and Analyze a single time (one "not a robot" tick).

**What worked:** the demo box is in a cross-origin frame, so open https://www.gstatic.com/cloud-site-ux/natural_language/natural_language.min.html directly. From each competitor page send the text there in a #p= hash, clear the hash, and append it to localStorage "cc_nlp". The textarea is inside the nl-app shadow root. Remove cc_nlp and cc_e afterwards.

**Second run (2026-11-30, Psychology Level 4):** 6 competitors, 24,676 characters, 407 unique non-number entities, one CAPTCHA tick. Doc: <id> (must-have 41/41, total 93/126). Entities can be read by putting them in an article element and using get_page_text. A #p= hash does not survive on a new Google Doc, so build the HTML and paste it from JS on the new doc itself. digital.nhs.uk shows a bot check; NatCen's press release carries the APMS figure.

**Why:** Farhan wants the course page optimised with the terms Google finds in competitor content.

**How to apply:** every course page from now on. The clipboard ban in the workflow note still applies, so move text without the clipboard. First run 2026-11-29 (DSL page): 4 competitors, 27,889 characters accepted; each Analyze showed the CAPTCHA. 425 terms sent after also dropping prices, phone number, dates, competitor brands and a consultant's name (reviews were cut before analysis); the prompt told ChatGPT to skip shopping words and other providers' accreditations. The long prompt attaches as "Pasted text", so add a one-line covering note and send.
