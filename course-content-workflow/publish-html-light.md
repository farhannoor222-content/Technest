---
name: publish-html-light
description: "HTML designs added during blog publishing must be simple and light, with no unnecessary tags"
metadata:
  node_type: memory
  type: feedback
---

When adding HTML design (tables, bullets, boxes) while publishing a blog, keep the markup simple and light. No unnecessary tags.

**Why:** Farhan asked for this on 10 Dec 2026.

**How to apply:** Use the fewest elements that give the design: no wrapper divs, no extra spans, no repeated inline styles; one shared style block with short classes. Strip pasted-from-Docs markup (spans, style attributes). Applies to [[blog-publishing-workflow]].
