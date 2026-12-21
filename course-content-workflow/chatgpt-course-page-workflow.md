---
name: chatgpt-course-page-workflow
description: "Farhan's 2026-11-19 workflow for a new course page using ChatGPT project, prompt Google Doc tabs, competitor research and a Drive folder doc"
metadata:
  node_type: memory
  type: project
---

Workflow Farhan gave on 2026-11-19 for a new course page ([[royal-open-college-content]]):

1. Competitor research in the browser; note unique, nice wording.
2. ChatGPT project "Farhan" (<chatgpt-project-url>). Prompt Google Doc "Promptu" (<id>): Tab 12 = tone prompt (send first), then the "avoid You, repeated words max 20" prompt, then ask 20 FAQ questions without answers, pick 6-8 that competitors also use, paste into Tab 11 FAQ section (replace leftover question), send Tab 11 with course name and curriculum.
**Added 2026-11-29:** before sending Tab 11, run the competitor NLP entity step ([[course-page-nlp-step]]) and add the entities after the end of the outline. The Tab 2 stats step is dropped.

3. Paste ChatGPT output into a new doc in the Drive folder "AI Free" (<id>), then edit in Farhan's style: intro from competitor research, nicer Overview ([[overview-section-style]]).

**Why:** Farhan wants ChatGPT's draft as the base, edited by me to match his own style.

**SERP research (Farhan, 2026-11-20):** do not forget it: Google the course keyword (gl=uk), note top results, competitors' intro hooks, job titles, FAQs and PAA, before writing. Career salaries: National Careers Service job profiles (page text "Average salary a year £X Starter to £Y Experienced"); use competitors' job names that match a profile.

**Browsers:** two Chrome browsers are connected. ChatGPT "Farhan" is logged in on "Browser 2" (select_browser <id>); Browser 1 is a different ChatGPT account. Typing "£" or an en dash with the type action crashed Docs; set the clipboard with navigator.clipboard.writeText and ctrl+v instead.

**No-ChatGPT mode (Farhan, 2026-11-20, Hairdressing Level 3):** when he says "don't use ChatGPT", write the whole page myself from the Tab 11 outline (same sections and word targets), after SERP research, following the Tab 12 tone rules (6-18 word sentences, no em dashes, no comma + ing, distinct sentence and H3 openings, no "you"). Build the page as HTML in the doc tab, put it on the clipboard with navigator.clipboard.write([new ClipboardItem({'text/html', 'text/plain'})]), check navigator.clipboard.readText shows the new text, then ctrl+v into a new Drive doc: headings, bullets, bold lead words and tables all arrive formatted. If the paste shows old text the clipboard write failed; redo it. Do not use ctrl+alt+1 (it typed a stray "1").

**Batch of 4 (Farhan, 2026-11-21):** folder "aa" (Drive <id>) held 4 curriculum docs (MS Office, Hormone Health, HACCP L5, Dog Training). Wrote all four myself, no ChatGPT, from SERP research (competitor hooks/roles/FAQs plus a content gap each), same Tab 11 outline, outputs in "AI Free". Career table: at least 6 roles taken from competitor lists, salaries from National Careers Service (search page /explore-careers/search-results?searchTerm=, profile /job-profiles/<slug>, many profiles show "Variable") and Prospects.ac.uk (starting salaries); Indeed is Cloudflare-blocked. New docs: Drive New > Google Docs > "Create and share" dialog (folder is shared); Docs blocks DOMParser (Trusted Types) so build plain text by regex for the clipboard; localhost fetch from Docs hangs.

**2026-11-25 run (Hairdressing Level 3 v2, with ChatGPT):** only one Chrome browser was connected, shown as "Browser 1" with id <browser-id> (the ChatGPT "Farhan" one), so pick by id, not name. Sending Tab 11 worked by inserting override notes (course name, curriculum, FAQs, salaries, newer rules) through a synthetic paste event on the contenteditable box, then ctrl+v of the copied Tab 11. Prompt tab text can be read with fetch of /document/d/ID/export?format=txt&tab=ID. The older "Hairdressing Level 3" doc was kept. The free course list for the Bonus section is not in Tab 11.

**2026-11-26 (Safeguarding Children L2):** Farhan's ChatGPT chat "Revise Course Content" (read, not told to me directly, so treat as a likely preference): he reworked Key Skills lead-in toward "Our well-structured curriculum ... skills for X settings. The knowledge gained can complement practical training and support further professional development. Key skills include:", and in Why Study said sentence 2 must connect to sentence 1. If ctrl+v pastes nothing into ChatGPT, copy the Docs tab again in a second tab (click away from comment highlights first, or ctrl+a types into the emoji box) and check the composer holds "Intro [40" before sending.

**Better prompt transfer (2026-11-26, Hygiene L4):** ctrl+c in Docs once failed and ctrl+v attached an unrelated clipboard image to ChatGPT (removed, not sent). Use instead: on the Docs page, click blank sidebar, JS fetch export?format=txt&tab=ID, prepend override notes, cut Tab 11 at "What does a clinical coder do?", navigator.clipboard.writeText, then ctrl+v in ChatGPT and check the text before sending. Check royalopencollege.org for a live page of the same course: it lists the Gift Courses for the free courses section (don't copy its wording).

**Faster doc creation (2026-11-26):** opening https://docs.google.com/document/u/0/create?folder=<FOLDER_ID> creates the doc straight in AI Free. Farhan may be using the clipboard while a run is going (once their copied page text landed in the ChatGPT box instead of the prompt), so always check the box text before sending and verify the doc export after pasting; on a mismatch, clear it and write the clipboard again.

**Use no clipboard at all (2026-11-26, worked):** (1) Tab 12: on the Docs page fetch the txt export, then set location.href to the ChatGPT project URL + '#p=' + encodeURIComponent(text); there read the hash, clear it with history.replaceState, and send by synthetic paste event on the contenteditable. (2) Tab 11: on a recent ChatGPT chat, take the text after "OUTLINE:" in the last user message into localStorage (remove after use). (3) Docs: dispatch a ClipboardEvent paste with text/html + text/plain on the contenteditable inside .docs-texteventtarget-iframe. This replaces navigator.clipboard and ctrl+v, which pulled Farhan's private clipboard text twice more.

**Standing rule (Farhan, 2026-11-26):** "Since I am also working on a separate project... Be careful when pasting information." Never read, write or use the clipboard (no ctrl+c, ctrl+v, navigator.clipboard) in course page runs, even where older notes below say to. Use only the no-clipboard methods, work only in tabs opened by the session, and check the target box or tab before inserting text.

**Shared composer (2026-12-09):** the ChatGPT project box can already hold an unsent prompt from Farhan's other work (a blog prompt that day). Read the box before inserting anything. If it is not empty, do not send or delete it; ask Farhan.

**How to apply:** Chrome (claude-in-chrome) works for Docs and ChatGPT. Reading Docs text: ctrl+a, ctrl+c, then navigator.clipboard.readText in the page. JS tool output truncates near 800 characters, so read in slices. ChatGPT's copy button is unreliable; select the response with a JS range and press ctrl+c. Pasting ChatGPT text into Docs makes all body text bold; undo with ctrl+a, ctrl+b and re-bold lead words.
