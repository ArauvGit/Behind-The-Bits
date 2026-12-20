# Behind The Bits — Jekyll site

This is the combined project folder. The homepage and article template are already merged into one structure.

## Run locally

1. Install Ruby and Bundler if you do not already have them.
2. Open this folder in VS Code.
3. In the VS Code terminal, run:

   ```sh
   bundle install
   bundle exec jekyll serve
   ```

4. Open the local address printed by Jekyll (usually http://127.0.0.1:4000).

## Add a post

Create a Markdown file inside `_posts` named with this format:

`YYYY-MM-DD-your-post-title.md`

Start it with front matter like:

```yaml
---
layout: article
title: "Your article title"
description: "A short summary of the article."
date: 2026-12-13
category: "GAME DEVELOPMENT"
toc:
  - title: "First section"
    id: first-section
---
```

Then write the article using Markdown headings, paragraphs, lists, images, and fenced code blocks. For table-of-contents links, give headings matching IDs, like:

`## First section {#first-section}`

The homepage automatically features the newest post in `_posts`. The example post is included so you can test the site; replace its content or delete it when you are ready.

## Project structure

- `index.html` — homepage
- `_layouts/default.html` — shared site header/footer
- `_layouts/article.html` — article page template
- `_posts/` — blog posts
- `assets/css/` — homepage and article styles
- `assets/images/` — site images

Do not create a second `assets` folder. Add future CSS and images to the existing one.
