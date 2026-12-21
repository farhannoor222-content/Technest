---
name: blog-publishing-workflow
description: "How Farhan publishes a blog post on royalopencollege.org WordPress from the Google Doc (being taught step by step, Nov 2026)"
metadata:
  node_type: memory
  type: project
---

Farhan is teaching the steps to publish a blog post on royalopencollege.org (WordPress). Use Claude in Chrome: Farhan is already signed in there; the built-in browser is not signed in to WordPress or Google.

Sources: wp-admin Posts list (https://royalopencollege.org/wp-admin/edit.php) and the post's Google Doc (has Tab 1/2/3). Blog post is written per [[blog-writing-workflow]].

Steps seen so far (26 Nov 2026, "When Is Black Friday" post):
- Posts > Add Post (post-new.php), classic editor with Elementor available. An older post (e.g. "Protecting Children from Sexual Abuse") was open in Elementor, probably as a layout reference.
- Permalink under /blog/<category>/<slug>/, e.g. /blog/business/when-is-black-friday-in-the-uk/.
- **Two categories per blog post.** Farhan names them in the Doc. Tick both; one is set as Primary (Business for Black Friday).
- Yoast SEO: focus keyphrase (e.g. "Black Friday in the UK"), SEO title (e.g. "When Is Black Friday in the UK? Dates, Deals & Shopping Tips"), meta description filled.
- Featured image: Set featured image > Media Library. **Always the file named 01 from the post's image folder** (e.g. "01-When-is-black-friday.png").
- Fill the Excerpt box too. Title, Yoast meta description and Excerpt must all be filled **before** Save Draft.
- Add the title, then Save Draft. Then click "Edit with Elementor" to build the content.
- In Elementor: copy the section from an already published blog post (open in another tab) and paste it into the new post **once**. Then, inside the new post's canvas, **duplicate** the existing widgets (text, image) for each new block instead of copying from the old post again.
- Copy text from the Google Doc and paste it into the **left-side panel's text box** (widget editor), not directly into the main canvas.
- Wherever the Doc has an image, add an Image widget at that spot. When adding the image, put the image title into the **alt text**. **Every image must always have alt text**; check none is empty before publishing.
- Images are prepared beforehand in the post's folder, numbered in order: 01 = featured image, 02 = course CTA banner, 03, 04... = in-body images placed where the Doc shows them (e.g. <id>, <id>, <id>).
- Seen in Black Friday post: a course promo banner image (e.g. Health & Social Care Level 3 Diploma, £19.99) with Link = Custom URL left empty. **No link is needed on images**, including the course CTA banner.

- When everything is ready, click Publish in Elementor. After it is published, open https://royalopencollege.org/blog/, open the just-published post from there, then click "Edit Post" in the top admin bar (goes to post.php?post=<id>&action=edit). On Edit Post: copy the Permalink and paste it into Yoast SEO > Advanced > Canonical URL (location confirmed by Farhan) (e.g. https://royalopencollege.org/blog/business/when-is-black-friday-in-the-uk/). Then click Update. Done; that is the last step.

Learned while publishing "What Is Cyber Monday" (26 Nov 2026, post 159684):
- Image folder: `D:\ROC\Blog\<NN Topic>` (e.g. `D:\ROC\Blog\05 Cyber Monday`). Images are NOT pre-uploaded; upload them to the Media Library during publishing. Copy them to the scratchpad first, since the Chrome upload tool can't read D:\ROC directly.
- Alt text = file title without the number (e.g. "02 Lifetime Access" becomes "Lifetime Access"). 02 is a course or lifetime-access CTA banner placed where the Doc shows it.
- Doc top lines give: Categories (first one = Primary), Meta Description, Excerpt, then H1 = post title (keep exact wording, curly apostrophes).
- Slug: shorten to the main question (e.g. what-is-cyber-monday). Focus keyphrase is not in the Doc, so the main topic was used ("Cyber Monday").
- Elementor layout of the reference post: one container per H2 (Heading widget, color #25559F, then Text Editor). H3s, lists and tables go inside the Text Editor HTML. The intro (before the first H2) is a Text Editor only. Each image sits in its own container.
- Chrome: if the user says "wrong browser", the session may be on another Chrome profile. Use the one signed in to WordPress as Mateo Spencer.

**New rules from 2026-12-01:**
- Farhan may send a PDF of the blog with the images added. Use the same images from the PDF, each reduced to no more than 100 KB. The Google Doc will not contain the images, so take the text from the Doc and the images and their positions from the PDF. This replaces the numbered image folder when a PDF is given. Which image is featured is not yet confirmed.
- **Every photo Claude uploads must be less than 100 KB** (stated again by Farhan on 2026-12-01 as a general rule, whatever the image's source, including featured images and course banners). Check each file's size before upload; aim for 95 KB or less.
- FAQs are published as an accordion.
- **Blog table design approved** by Farhan on 2026-12-01 ("Yes, it's OK"). Use the design in `D:\Technest\Blog-design\table-sample-v1.html` for tables in published blogs: inline-styled HTML with a #25559F header, alternating white and #f2f6fc rows, #dbe4f0 borders, bold first column, rounded wrapper with sideways scroll. It was checked only in a local preview, so check how it looks in the WordPress preview before publishing.

Learned while publishing "Online Safety in UK Schools" (2 Dec 2026, post 176564, source was a PDF in Downloads):
- Source can be a PDF (meta description, excerpt, H1, body). Categories may be missing: ask Farhan (he chose Childcare primary, Education second). PDF image captions are used as Elementor image captions.
- Images in a PDF only: extract with PyMuPDF (python -I, fitz) and name them 02, 03, 04 by topic. 01 feature image is in the `D:\ROC\Blog\<n Topic>` folder.
- Media Library API caution: after upload, find new files by exact id or filename, never "latest 4 by date". Once I overwrote alt text of 4 unrelated old media items this way and had to restore them from the saved query result. Save originals before any bulk alt edit.
- The Chrome upload tool's file input ref changes per page load; call find again before each upload.
- Chrome may block fetch to a local server (permission prompt hangs the tab). Send content straight in javascript_tool in chunks instead.
- Edit Post: navigating straight to post.php?post=<id>&action=edit works when the admin-bar click does not.

- Correction (2 Dec 2026): the Online Safety post was first built from a PDF, but the real source was a Google Doc ("v2"). Always ask for / use the Google Doc as the content source; a PDF may be an older draft. To redo content: keep the image containers, delete the rest and rebuild from the Doc; Doc has real links, bold and bullet lists, so convert those (drop empty nbsp links).
- Elementor save: clicking the top-right button can open a Preview tab instead; run `$e.run('document/save/publish')` in the editor tab and check `isChanged` is false.

- FAQs must be a collapsible accordion (taught 4 Dec 2026), like the reference post "The Role of a Nursing Assistant in Elderly Care" (post 161252): a heading container ("Frequently Asked Questions"), then a container with one `nested-accordion` widget (title_tag h3, one item container per question with a text-editor: align justify, Poppins 16px, weight 400, text_color global fb1d52e). Reference uses "Q:"/"A:" prefixes, but Farhan confirmed: no prefixes, keep the Doc's wording as is.

**Why:** Farhan wants Claude to learn and later repeat this workflow.
**How to apply:** Full workflow was taught on 26 Nov 2026. Follow these steps when asked to publish a post; ask before Publish/Update unless Farhan said to go ahead, and ask about anything unclear instead of guessing.

Learned while publishing "Case Reviews in Safeguarding" (4 Dec 2026, post 177215, Doc has images inline and no categories; Farhan chose Childcare primary, Healthcare):
- Doc HTML export (`/document/d/<id>/export?format=html`, fetch in the Doc tab) contains the images inline, so image positions come from the Doc; image files are in `D:\ROC\Blog\<n Topic>` (.avif is accepted by WP). Parse it with regex, strip base64 first.
- Moving data from the Doc tab to WP: window.name is cleared on cross-site navigation; put the JSON in the URL hash of the WP URL, then store it in WP's localStorage.
- Upload via media-new.php (file input is the hidden moxie-shim one), then find by slug via REST `/wp-json/wp/v2/media?slug=`, set alt_text and post featured_media via REST with wpApiSettings.nonce. Set slug via REST too.
- Build Elementor right after the editor has fully loaded (wait for children), or the created elements vanish. After Publish, set canonical on the classic Edit page and click Update.
- Farhan asked to switch the PC off after publishing (4 Dec 2026, one-off).

New split workflow (4 Dec 2026, Farhan):
- Step 1: I prepare the content only (draft post, Elementor from the Doc, no publish). Farhan edits the text and prepares the images himself.
- Step 2: when he says publish, first take the code.html from the Doc's 2nd tab (table/design HTML, e.g. the rich role-comparison table style of the Nursing Assistant post: HTML widget with scoped `.roc-...` CSS) and add it as an HTML widget where it belongs, then publish, canonical, Update, verify.
- Do not publish before he says so.

Learned while publishing "Protecting Children from Bullying" (5 Dec 2026, post 177639, Healthcare primary + Childcare by Farhan):
- Farhan's "code.html first" instruction: no code.html file or 2nd Doc tab existed (Promptu "CODE" tab is a course-page prompt). I built the Doc's tables as Elementor HTML widgets in a new scoped `.roc-tbl` style based on the Nursing Assistant article (navy #294968 header, bold first column with left bar, striped rows, scroll wrapper). Farhan has not yet confirmed this design; ask if he meant something else.
- Images folder may contain a zip of ready-compressed .avif files (under 100 KB); extract it and upload those, not the big png/jpg.
- Transfer chain that works: Doc tab parse (incl. tables, inline images as positions) -> URL hash to post-new.php -> localStorage -> fill form, Save Draft -> REST for slug, alt_text, featured_media -> Elementor build -> `document/save/publish` -> canonical + Update on classic edit page.

Bullet list styling (5 Dec 2026, Farhan: "use different styles for different bullet lists"): on post 177639 every ul got its own style (`rl-check`, `rl-icons`, `rl-warn`, `rl-chips`, `rl-line`, `rl-arrow`, `rl-tick2`, `rl-checkbox`). CSS lives in one HTML widget in a last container; a ul gets its class by editing the text-editor HTML via `$e.run('document/elements/settings')`. Sample file: `D:\Technest\Blog-design\bullets-sample-v1.html`. Reuse in future blogs, one style per list, no repeats within a post. Farhan has seen the live result only via my report so far.

Learned while publishing "Gillick Competency and Fraser Guidelines" (8 Dec 2026, post 181638, Healthcare primary + Childcare):
- "Make sure to add HTML designs" = `.roc-tbl` table widget plus one `rl-` style per bullet list. Done fastest by cloning post 177639: in the new post's editor, `elementorCommon.ajax.addRequest('get_document_config',{data:{id:177639}})` returns its elements (templates, table CSS, bullet CSS, FAQ accordion). Clone with new ids and create with `document/elements/create`.
- Category checkboxes: select by `#categorychecklist input[value="<id>"]` (Childcare 205, Healthcare 87); primary input name is `yoast_wpseo_primary_category_term`.
- Check infographic wording against the facts before upload.

Published "Social Care vs Health Care" (9 Dec 2026, post 182845, Healthcare primary + Health and Social Care, term id 194). Image folder had unnumbered .avif files named by topic; positions came from the Doc's inline images. Post 181638 works as the clone reference.

Published "Why Is Health and Social Care Important in the UK?" (10 Dec 2026, post 184751, Healthcare 87 primary + Health and Social Care 194, Farhan chose). Clone reference 182845 works (fetch with `get_document_config`). Light HTML: the CSS widget was filtered to only the `rl-` classes used ([[publish-html-light]]). Content wrapper on live page is `.elementor-<postid>`.

Published "How to Become a Disability Assessor" (11 Dec 2026, post 192068, Healthcare 87 primary + 194, Farhan chose; clone reference 184751 for layout, 177639 for the full bullet CSS). Farhan puts compressed .avif files in the post's folder before saying publish: use those. Elementor was built with one script from a block list parsed out of the Doc export (carried by URL hash).

Published "Standard Infection Control Precautions" (11 Dec 2026, post 192078, Healthcare primary + Health and Social Care, used without asking as for the previous two). Compressed the PNGs to AVIF myself with Pillow (quality 75, all under 100 KB).

Scheduling (11 Dec 2026, post 200581, Healthcare Assistant Salary): site timezone is UTC. Farhan said "tomorrow 7 AM" without a zone; I used 7 AM Bangladesh (01:00 site) and told them. Method: create draft via REST, Yoast fields on classic edit page, build Elementor, save/draft, then REST status future with date_gmt. Folder 12 blog is therefore scheduled, not unpublished.
