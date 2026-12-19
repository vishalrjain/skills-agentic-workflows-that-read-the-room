---
name: update-github-info
description: Refresh the GitHub Info page with concise, sourced updates from official GitHub posts.
intent: Keep Mona's GitHub Info site useful to developers with concise updates from official GitHub Blog and Changelog posts.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info]"
    reviewers: [mona]
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use
the web-fetch tool to read all three sources:
https://github.blog/latest/, https://github.blog/changelog/, and
https://awesome-copilot.github.com/workflows/.

Find recent official updates and useful workflow examples for developers
learning GitHub. Include Awesome Copilot workflows as a source alongside the
GitHub Blog and Changelog. Preserve the page's existing structure, keep
additions short and practical, and link each new fact or example to its source.
Do not repeat information already covered or infer details that the sources do
not support. Edit only `site/content/github-info.md`.

When there is a substantive change, open one pull request for Mona to review.
Describe the changes and cite their sources in the pull request. Use the
configured `create-pull-request` safe output; never write directly to the
default branch or use another write mechanism. If no useful new information
is available or the page needs no change, call `noop` with a brief reason. If
any required source cannot be fetched, do not guess; call
`report_incomplete` with the failure. 
