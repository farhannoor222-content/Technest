---
name: blog-writing-workflow
description: "Farhan's 2026-11-25 steps for a Royal Open College blog: Faru Blog 1/2 prompt tabs, UK SERP research, ChatGPT project, Drive doc, ROC related courses"
metadata:
  node_type: memory
  type: project
---

Taught by Farhan on 2026-11-25. Input from Farhan: a primary keyword.

1. Prompt doc, Tab 17 "Faru Blog 1". Put the keyword under the red-highlighted "Primary Keyword:" near the bottom.
2. Google the keyword with UK results (add "UK" after it if needed). Copy the AI Overview under "AI Overview". Open the first 5 SERP links, choose the 3 most resourceful (no thin content), paste their links as Competitor 1, 2, 3 (template placeholder says "Paste content", Farhan said links).
3. Paste the full Tab 17 prompt into ChatGPT project <chatgpt-project-url>
4. New doc in Drive folder <drive-folder-link> named with the main keyword.
5. Copy Tab 18 "Faru Blog 2" into the new doc.
6. From the long ChatGPT answer, copy only the H1/H2/H3 outline near the bottom. In the new doc fill the 3 fields under the pasted prompt:
   - Blog title (main keyword)
   - Blog Outline and Section-Specific Instructions: the outline; every H2 must be a question, rewrite any that is not.
   - Relevant ROC Course: use SEARCH on https://royalopencollege.org/ with the keyword's main terms (e.g. children, sexual). Only truly relevant courses: child topic means child courses only, not adult ones even on the same subject; health topic means directly health-related. Open 2-3 courses, paste name and link.
7. Paste the full filled prompt into the same ChatGPT chat.
8. Paste the result into the doc.

**Editing and length (Farhan, 2026-12-01):** ChatGPT may break the writing style in places, so edit its draft myself before it goes into the doc. Keep the blog within 2,500 words, not counting the FAQs and the excerpt. Check every style rule in the Tab 17 and Tab 18 prompts against the finished doc, count the words there, and report the count in the reply.

**Readability (Farhan, 2026-12-01):** check the blog's grade at https://hemingwayapp.com/ and try to keep it below 10, without making sentences abrupt, clipped or unprofessional. Check after editing, then check again if the text changes, and report the grade in the reply.

**Added by Farhan on 2026-12-01:** also give links to 1-2 related blogs in each blog whenever possible. Farhan confirmed these are their own blogs, for internal linking. My method: use relevant, live posts from the same brand's site (royalopencollege.org for ROC). Open each one to check it is on topic, and leave it out if nothing truly relevant exists. Add them alongside the related course links and say in the reply which were used.

**External links (Farhan, 2026-12-01, "from next", typos tidied):** "don't give external links to one domain only and don't give any credit to any marketing team." On the first part: spread the external links across different domains; I count GOV.UK and its subdomains as one domain. On the second part, my unconfirmed reading: do not link to or credit marketing teams, agencies, marketing content or commercial and competitor sites; cite only official, regulator, charity or other non-commercial authoritative sources. This overrides the Tab 17/18 prompts where they differ, so add it to the extra instructions sent to ChatGPT and check it on the finished doc.

First run 2026-11-25 ("Online safety and schools in UK"): done in Chrome "Browser 2", prompt doc "Promptu" (tabs named "Faru Blog 1" / "Faru blog 2"). In Docs, ctrl+f, type placeholder, Esc leaves it selected, then type or paste. A long paste in the ChatGPT chat becomes an attachment: click "Show in text field". A plain copy of the ChatGPT answer pastes a dark background into Docs: rebuild clean HTML (keep headings, p, lists, bold, links, tables) and put it on the clipboard with ClipboardItem. Leave ChatGPT's notes to the editor (e.g. "Verification note") out of the doc and report them in the reply. Result pasted below the prompt (Farhan had not yet said otherwise).

Second run 2026-12-01 ("Case reviews"): used no clipboard. ChatGPT's draft was Hemingway grade 14; rewriting in short, plain words brought it to grade 7, so write plainly from the start of the edit. The Hemingway editor held a 47-word passage already in the browser: save it, paste the draft, read the grade, then put it back. Google Docs drops a #p= hash, but performance.getEntriesByType('navigation')[0].name still holds it. The 2026 Working Together PDF text can be read with Python from the file the web-fetch agent saves.

Browser and Docs tips: see [[chatgpt-course-page-workflow]]. Related: [[royal-open-college-content]], [[no-editor-section]].

Third run 2026-12-04 ("protecting children from bullying"):
- Prompt doc "Promptu": <google-document-link> . Tab ids: Faru Blog 1 = t.29patxblv5y4, Faru blog 2 = t.t6tudei12op5 (read via /export?format=txt&tab=<id> in the Docs tab).
- Tab 17 has TWO stages: the research part (before "Primary Keyword:") and a "5. Primary Blog Outline" part AFTER the competitor fields. Send the whole tab text, not only the part up to the competitors, or ChatGPT stops at research and says no outline was created.
- ChatGPT Instant/Medium typing: a 17 KB paste via execCommand freezes the tab for ~60 s but works; send with the Send button. Page text for reading the answer: get_page_text. Transfer data between origins via URL hash (window.name is cleared).
- ChatGPT's draft was 3,134 words (limit 2,500), had utm_source=chatgpt.com on links, and the CTA had no course links. I rewrote it myself: cut to 2,494 incl. headings and tables, FK grade about 9 by my own script (not Hemingway), stripped utm.
- Doc creation: Drive folder New > Google Docs (a "Create in shared folder" dialog appears, confirm), then upload the article HTML to a temporary file input on the Doc page (file_upload), put it on the clipboard with ClipboardItem, ctrl+v, rename.
- Doc starts with Meta Description, Excerpt, then H1 (no prompt inside the doc).

**8 Dec 2026 gotchas:** Farhan may have an unsent draft in the ChatGPT project composer: read and clear the composer before inserting, and tell Farhan if one was there. GMC pages block automated access (security check): do not bypass, use CQC, NHS or legislation.gov.uk. To check Hemingway, back up the editor HTML to localStorage, paste the draft with ctrl+v, then paste the backup back.

**From Farhan's edits to the Gillick doc (seen 8 Dec 2026), apply to new drafts:** use the heading "Quick Overview", not "TL;DR"; where a section lists several things, give a lead-in ("such as:") and bullets; tell real-life examples as a short story ("Imagine...", "Suppose...").

**9 Dec gotchas ("Why is health and social care important"):** ChatGPT project composer held Farhan's unsent draft (service-page tone guide). Check composer is empty first; if not, save text to localStorage, clear, send mine, then restore draft after. Skills for Care figures are only in the PDF report (landing page has no numbers): read the PDF with pymupdf (`python -I`). post.parliament.uk returns 403 to fetchers, so do not cite its claims unless opened. Hemingway grade 8 on main text was accepted.

**9 Dec "Standard infection control precautions":** england.nhs.uk blocks fetchers (HTTP 202 empty) but opens in Chrome; its chapter pages hit a bot challenge ("Max challenge attempts exceeded"): do not bypass, use nipcm.scot.nhs.uk (works) and gov.uk instead and flag English-list items as unverified. ChatGPT's project composer keeps leftover prompts: before restoring Farhan's draft, check what is in it. Drive "New" menu: Blank document click can hang the renderer on the "Create and share" dialog; find ref and click it, doc opens in a new tab.

**10 Dec 2026 ("Disability assessor"):** Hemingway's editor does not replace text on execCommand selectAll + paste (it appends): select the editor node with a Range, delete, then paste; grade 7 reached. The log sheet's Brand column is validated: type each cell and press Tab as separate actions. Doc images: base64 img tags in synthetic text/html paste into Docs worked.

- 10 Dec 2026: ChatGPT project page span forever and image chats would not reopen (root page loaded fine). I asked; Farhan chose "write it yourself". If it happens again, ask before skipping ChatGPT. Do not read the ChatGPT session token to diagnose.

- Adding images to an existing doc: ctrl+f the sentence before the spot, Escape, then **End** (Right did not collapse the selection once and Return overwrote it), Return, paste. Compare export txt before and after.

**17 Dec 2026 ("Domestic abuse and children UK"):** Farhan gave an NSPCC URL as the topic; I asked and used keyword "Domestic abuse and children UK", full workflow, one course. Stage 1 research ran in ChatGPT (~10 min). Stage 2 draft hit "Error in message stream" mid-way when the same chat was open in two tabs, so I wrote the article myself from verified sources (Hemingway not run, own FK 7.4). Unverifiable ChatGPT claims dropped: DfE one-third figure, "1 in 15", NI 2021 Act, Operation Encompass statutory status. ROC site search shows live related blogs. Doc images: upload html to a temp file input via file_upload (file must be under D:\Technest), then synthetic paste worked with base64 JPEGs. Not done: Chrome Notes EX page.

**17 Dec 2026, second run ("Safer recruitment UK", NSPCC URL given, I asked keyword and scope):** ChatGPT stage 1 returned only the outline after ~16 s (no research output), and its stage 2 draft stopped mid-stream again (only one tab open this time), so I wrote the article from verified sources: NSPCC page, KCSIE 2026 Part 3 (read from the PDF with pymupdf: the saved WebFetch PDF opens fine), GOV.UK regulated-activity pages, mygov.scot PVG. Doc written with the 17 Dec first-run layout (meta, excerpt, feature image, H1, 3-para intro, Quick Overview, FAQs under 'What else should you know', final course H2 with link). Intro names the course without a link. Related blogs used: child grooming, case reviews. Composer held Farhan's unsent 4,722-char draft: I saved it to localStorage, cleared, sent mine, restored it afterwards (verified identical) and told Farhan. Farhan said yes to downloading the ChatGPT image. Not done: Chrome Notes EX page, Hemingway check, publishing.
