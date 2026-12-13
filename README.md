# Rajasekhar Tech

A free tech article blog built with Jekyll for GitHub Pages.

## Publish an article

1. In the GitHub repository, click **Add file → Create new file**.
2. Name it `_posts/2026-12-14-your-topic.md` (use the actual publication date).
3. Paste this template:

```markdown
---
title: "My new article"
date: 2026-12-14 12:00:00 +0530
category: Technology
description: "A short summary of the article."
lang: en
---

Write your article here using **Markdown**.
```

4. Click **Commit changes**. The site will update after GitHub Pages builds it.

For Telugu articles set `lang: te`. To insert an image, upload it to `assets/images/` and use Markdown: `![Image description]({{ '/assets/images/example.jpg' | relative_url }})`.

## Publish the site

Go to **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, then **main** and **/(root)**, and click **Save**.

Expected URL: https://buddharajasekhar.github.io/rajasekhar-tech/

Features: responsive layout, dark/light mode, article search, categories, RSS and sitemap.
