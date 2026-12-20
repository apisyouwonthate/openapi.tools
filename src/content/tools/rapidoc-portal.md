---
name: RapiDoc Portal
description: Builds a static developer portal from OpenAPI descriptions, Arazzo workflows and Markdown guides, with search, pre-rendered API reference pages, and optional sign-in with per-page access rules.
categories:
  - docs
  - mcp
link: https://portal.rapidocui.com/
languages:
  nodejs: true
  cli: true
repo: https://github.com/rapi-doc/RapiDoc
oaiSpecs:
  oas: true
  arazzo: true
oasVersions:
  v2: true
  v3: true
  v3_1: true
  v3_2: true
---

A docs-as-code developer portal built around the [RapiDoc](https://rapidocui.com/) web component. `npm create rapidoc` or `rapidoc init` starts a portal from the OpenAPI descriptions already in a folder; `rapidoc dev` previews it and `rapidoc build` writes a static site.

- `@rapidoc/portal`: the portal engine, with Markdown and Markdoc guides, search, API reference pages pre-rendered at build time, and Arazzo workflows drawn in guides with [RapiFlow](https://flow.rapidocui.com/).
- `@rapidoc/server` (`rapidoc serve`): serves a built portal with OpenID Connect sign-in and per-page access rules.
- MCP: the build turns each API's operations and each Arazzo workflow into MCP tools; `rapidoc serve` hosts them at `/mcp`, with the reader's own access.
- `rapidoc migrate`: moves a Redocly or Zudoku project to RapiDoc Portal.

The [RapiDoc CLI](https://rapidocui.com/docs/cli/), [RapiMock](https://mock.rapidocui.com/) and the [framework integrations](https://rapidocui.com/docs/integrations/) work with a portal and have their own entries.
