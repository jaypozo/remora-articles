# Remora articles

Source files for the articles at https://app.remora.cx/articles.

PostSprout writes, updates and deletes the Markdown files in `content/articles/`.
Do not edit them by hand; the next sync overwrites the change.

The Remora app reads this public repository and shows each file at
`app.remora.cx/articles/<slug>`.

## File

- One file per article: `content/articles/<slug>.md`. The file name is the default slug and the URL.
- `slug` in the frontmatter overrides the file name. Use lowercase letters, numbers and hyphens.

## Frontmatter

```yaml
---
title: "Gorgias Alternatives for Small Shopify Stores"   # required
description: "Answer-first meta description, about 150 characters."  # required
date: "2026-12-01T00:00:00.000Z"   # published date, ISO
updated: "2026-12-05"              # optional, ISO
slug: "gorgias-alternatives"       # optional
author: "Remora"                   # optional
tags: ["customer service"]         # optional
focusKeyword: "gorgias alternatives"  # optional, not rendered
image: "https://.../cover.png"     # optional, absolute URL; hero image + og:image
imageAlt: "Short description of the image"  # optional
draft: false                       # optional; true keeps it off the site and sitemap
faq:                               # optional
  - q: "Question?"
    a: "Answer."
howto:                             # optional
  name: "How to ..."
  steps:
    - name: "Step"
      text: "What to do."
---
```

Everything below the frontmatter is the Markdown body. Start the body at `##`;
the page renders the title as H1.
