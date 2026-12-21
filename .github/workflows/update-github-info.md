---
name: update-github-info
description: Keep the GitHub Info page current with practical updates from official GitHub sources.
intent: Keep the GitHub Info page accurate and useful with concise updates grounded in official GitHub Blog and Changelog sources.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:body "gh-aw-workflow-id: update-github-info"'
permissions:
  contents: read
  pull-requests: read
  copilot-requests: write
checkout: {}
engine:
  id: copilot
  copilot-sdk: true
strict: true
network:
  allowed:
    - defaults
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    base-branch: main
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Then use the web-fetch tool to read:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` only when those sources contain a timely, practical update that improves the page for developers. Keep summaries short, preserve the existing editorial angle, and link to the specific source for every update drawn from the GitHub Blog, Changelog, or Awesome Copilot workflows. Do not invent details or repeat information already on the page.

If a source or required repository file cannot be read, use `report_incomplete` rather than guessing. If there is no useful new information, or the page needs no change, use `noop` with a brief reason.

When making a meaningful update, edit only `site/content/github-info.md` and use the configured `create-pull-request` safe output to open a non-draft PR against `main`. Give the PR a concise title and summary, and address the review request to Mona. Never write directly to GitHub or to `main`.
