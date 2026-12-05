# alextramiel.com

Portfolio and blog, built with [Astro](https://astro.build). Content is Markdown; pushing to `main` deploys the site.

## Add a blog post

Create `src/content/posts/my-post.md`:

```md
---
title: My post
description: One line that shows in the post list.
date: 2026-12-01
tags: [robots]
---

Write here in Markdown.
```

The file name becomes the address: `/writing/my-post/`. Add `draft: true` to keep a post off the site.

## Add a project

Create `src/content/projects/my-project.md`:

```md
---
title: My project
summary: One sentence that shows in the work index.
group: Robots          # Companies, Robots, or Home and shop
years: "2026"           # optional
role: Builder          # optional
tools: [Onshape]       # optional
highlights:            # optional, shown when the panel is opened
  - One line about what you did
links:                 # optional
  - label: Source
    url: https://github.com/example/repo
order: 35              # lower numbers list first
---
```

## Photos

Put images next to the Markdown file (or in a folder beside it) and reference them with a relative path:

```md
![Robot on the bench](./robot-bench.jpg)
```

For a large image at the top of a project or post, add to the frontmatter:

```yaml
cover: ./robot-bench.jpg
coverAlt: Robot on the bench
```

Astro resizes and compresses them during the build.

## Run it locally

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # output in dist/
```

## Where things are

- `src/site.ts`: name, description, footer links
- `src/content/`: projects and posts
- `src/pages/`: home, work, writing, about
- `src/styles/global.css`: colors and type
- `.github/workflows/deploy.yml`: GitHub Pages deploy
- `public/CNAME`: custom domain for GitHub Pages

## Secrets

All of the interactive code is in `src/scripts/board.ts`. Five things are hidden:

| Secret | How to find it |
| --- | --- |
| Bot Hockey | Click the gold test point (TP1) near the bottom edge, use the Konami code (up up down down left right left right B A), or type `hockey` |
| Route the trace (snake) | Click the chip (U13), or type `snake` |
| Magic smoke | Click the capacitor (C1) five times |
| Weapon test | Type `fight` |
| Power switch | Flip SW1 to power the board down (this also stops the background animation) |

## The board

The page is drawn as a circuit board: a board outline with mounting holes, traces and vias in the background, work entries as chip footprints with reference designators, and an edge connector at the bottom. The picker in the header changes the solder mask colour. Colours are CSS variables at the top of `src/styles/global.css`; add a mask there and to the `MASKS` list in `src/layouts/Base.astro`.
