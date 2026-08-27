# ravikiranjois1.github.io

Personal site and blog, built with [Astro](https://astro.build) and deployed to GitHub Pages.

Posts live in `src/content/blog/` as Markdown. Adding one means dropping in a file with
frontmatter - no other step:

```markdown
---
title: 'Post title'
description: 'Shown on the index page and in the RSS feed.'
pubDate: '2026-08-26'
tags: ['testing']
---
```

## Local development

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # output to ./dist
```

Pushing to `main` builds and deploys automatically.
