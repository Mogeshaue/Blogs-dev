# Blogs-dev

My blog posts. Everything published here appears on my portfolio site ([Mogeshaue/mogesh-portfolio](https://github.com/Mogeshaue/mogesh-portfolio), live at https://mogesh-portfolio-livid.vercel.app) automatically. Write and edit posts here, not in the portfolio repo: the portfolio's copies are overwritten on every sync.

## How publishing works

1. Push to `main` here.
2. `.github/workflows/trigger-portfolio-sync.yml` tells the portfolio repo that posts changed.
3. The portfolio's **Sync blogs from Blogs-dev** workflow copies the posts and diagrams, commits them to its `main`, and Vercel deploys the site.

The sync also runs every day at midnight UTC, and you can run it by hand from the portfolio repo's Actions tab.

The portfolio is a mirror of this repo: deleting a post here deletes it from the site.

## Folders

| Path | What goes there |
| --- | --- |
| `src/content/blog/<slug>.md` | A published post. The file name is the URL: `/blog/<slug>`. |
| `src/content/blog/drafts/` | Unfinished posts. Never published. |
| `public/diagrams/<slug>/` | The post's diagram SVGs. |

## Writing a post

Start every post with this frontmatter. All five fields are required: the site build fails if one is missing.

```yaml
---
title: "One Request in Five: What a Flaky Database Taught Us About Azure Networking"
summary: "One sentence shown in the blog list."
date: "2026-08-18"
tags: ["azure", "networking", "dns"]
draft: false
---
```

- **tags:** lowercase, words joined by `-`. Reuse existing tags where they fit, so the tag filter groups posts.
- **draft: true** keeps a post off the site without moving it to `drafts/`.
- Don't start the body with a `# Heading`: the site already shows the title.
- Posts with four or more `##` sections get an "On this page" sidebar.

### Diagrams

Diagrams are Excalidraw SVGs, saved with **Embed scene** turned on so they can be dragged back into [excalidraw.com](https://excalidraw.com) and edited. Put them in `public/diagrams/<slug>/` and link them like this:

```markdown
[![Diagram: Hub and spoke](/diagrams/01-azure-networking-dns/02-1-3-hub-and-spoke.svg)](/diagrams/01-azure-networking-dns/02-1-3-hub-and-spoke.svg)
```

The site adds an expand button to every image and inverts diagrams in dark mode. A ` ```mermaid ` code block also works; the site draws it in the browser.

### Collapsible sections

```html
<details>
<summary>Hands-on lab</summary>

Markdown here, with a blank line after the summary.

</details>
```

## Previewing before you publish

In the portfolio folder, run `./sync-blogs.ps1`. It copies this repo's posts and diagrams into the site. Then run `npm run dev` and open `http://localhost:4321/blog/<slug>`. Publish by pushing here, not by committing the copies in the portfolio.
