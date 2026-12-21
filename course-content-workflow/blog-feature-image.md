---
name: blog-feature-image
description: Every ROC blog writing job includes a ready feature image; layout rules and template script
metadata:
  node_type: memory
  type: feedback
---

From 10 Dec 2026, when Farhan gives a blog to write, also make the feature image and add it with the blog (without being asked).

Approved layout (Farhan, 10 Dec): 1200x800 (3:2); title band and top-left logo as on current ROC feature images; band slightly see-through on every feature image (now alpha .78); two styles both liked: photo of people, or icons. Nothing may run off the canvas or be clipped (an icon cover's circle was cut at the top).

Template: `D:\Technest\Blog-design\template\make_cover.py` (usage in its docstring, logo beside it). Approved examples in `D:\Technest\Blog-design\test-v3`.

**Why:** Farhan wants the blog delivered complete with its image.
**How to apply:** after writing the doc, render the cover, view it to check clipping, and put it in the blog's image folder / with the doc. Publishing still waits for Farhan's "publish" ([[blog-publishing-workflow]], featured image step).

**Farhan, 10 Dec 2026:** flat icon covers look "dead" to them; they want the Learnera look (bright, clear, premium photo-real or 3D scene), keeping our title band at the bottom and logo. Generate the scene with ChatGPT in the ROC project (3:2, faces and props in the upper two thirds, plain top-left, no text), then `make_cover.py --photo`. Downloading the generated PNG needs Farhan's yes.
