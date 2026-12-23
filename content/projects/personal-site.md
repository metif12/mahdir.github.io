---
title: Personal site
summary: This site — Markdown content in git, rendered to static HTML by a small V program and deployed to GitHub Pages.
problem: >-
  A portfolio site usually forces a choice: a static site that a
  non-developer cannot update, or a CMS that adds a database, a vendor and a
  monthly bill. I wanted neither. The requirement was simple and slightly
  unusual — write content in the same editor I already use, and never lose a
  version of it.
order: 2
status: live
featured: true
stack:
  - V
  - veb
  - GitHub Pages
  - Markdown
repo: https://github.com/metif12/mahdir.github.io
demo: https://mahdir.ir
tags:
  - frontend
  - fullstack
---

## Git is the database

Content is Markdown with a small frontmatter block, one file per project, plus
`skills.md`. A database would have to reimplement what git already does for
free:

- version history and a readable `git diff` on every change
- real rollback via `git revert`, not a soft-delete flag
- reviewable content in a pull request before it goes live
- `grep` across every word written so far

## Markdown in, HTML out

`main.v` is the whole build: `v run . build dist` writes one directory per
route (`/`, `/projects`, `/projects/:slug`, `/skills`, `/contact`, a sitemap and
a 404), and `v run . serve` previews the same pages with veb. `content.v` loads
the Markdown files and parses their frontmatter; `pages.v` holds the HTML shell
and one renderer per route. `static/` is copied verbatim: `style.css`, photos,
favicons, `robots.txt`, `manifest.json`.

The Markdown renderer is a small subset written for this site rather than a
stdlib import: headings, paragraphs, fenced code, blockquotes, lists, pipe
tables, thematic breaks, and inline code, bold, italic, links and images. The
`markdown` module is not in every V release, and rendering has to work on the
pinned CI compiler, not just the machine that wrote the content.

Frontmatter is parsed by a purpose-built reader too: flat `key: value` pairs,
folded scalars and indented lists. `md_test.v` covers the renderer and the
frontmatter edge cases, so a malformed project file fails the build instead of
shipping a broken page.

## No database, no admin, no framework

- **No database.** Content is files.
- **No admin panel.** Editing a Markdown file and committing is barely slower
  than filling in a form, and it is the same thing I was already doing.
- **No JavaScript framework.** The output is static HTML and CSS; the only
  runtime is the reader's browser.

Each was available and each was left out. The interesting decisions in a build
are the exclusions, and those are the ones nobody writes down.

## The deploy is the build

`.github/workflows/deploy.yml` installs the V 0.5.2 release, runs
`v run . build dist`, uploads the result as a Pages artifact and deploys it to
GitHub Pages at [mahdir.ir](https://mahdir.ir). A push to `main` is the entire
publishing workflow.
