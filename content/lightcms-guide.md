---
title: Understanding LightCMS
description: 'A practical guide to LightCMS — a lightweight, Git-native CMS'
weight: 10
draft: false
tags:
  - lightcms
  - cms
  - guides
slug: lightcms-guide
image: >-
  https://raw.githack.com/Pratyay360/test/main/static/images/650982852-80154349-f501-4c97-86a1-6f3260296f75-png.webp
date: '2026-12-22T07:52:37.071Z'
---
# Understanding LightCMS

LightCMS is a **lightweight, Git-native content management system** that keeps your content in Markdown and your workflow in Git. Unlike traditional database-driven CMSs, LightCMS stores everything as files in your repository — making versioning, collaboration, and deployment seamless.

This guide covers what LightCMS is, how it works, and how you can use it in the `Pratyay360/test` repo.

## What is LightCMS?

LightCMS connects directly to GitHub repositories via a GitHub App installation. Content is organized into **collections** — each collection maps to a folder in your repo:

- `content` — Documentation and pages
- `sass` — Styles
- `static` — Static assets
- `templates` — Layout templates

Inside `content`, you can organize further into subfolders like `content/guides`. Each file is a collection **entry** with frontmatter (title, description, tags, etc.) and a Markdown body.

## Key Features Explored in This Repo

- **Collections:** Browse `content` (5 entries found) and its `guides` subfolder via the CMS UI or MCP.
- **Frontmatter:** Fields like `title`, `description`, `weight`, `draft`, and `tags` control listing and rendering.
- **Git-backed:** Every create/edit is a commit to `main` — you can see it in history.
- **MCP Integration:** The same operations in the UI are available via MCP tools (`open_content`, `read_content`, `create_content`, `edit_content`).

## How This Guide Was Created

This entry (`content/lightcms-guide.md`) was created via the LightCMS MCP `create_content` file API:

1. Created as a raw file with minimal frontmatter
2. Updated via `edit_content` with full content — demonstrating the create → edit flow in the test repo

Check your repo at `https://github.com/Pratyay360/test/blob/main/content/lightcms-guide.md` to see the result, or open it in LightCMS at `/cms/content/lightcms-guide?installation=163467696&repository=Pratyay360%2Ftest&branch=main`.

## Next Steps

- Add more guides in `content/guides/`
- Explore `sass` and `templates` collections for theming
- Try editing this file via LightCMS and watch the commit appear

> Built with LightCMS + GitHub — content as code.
