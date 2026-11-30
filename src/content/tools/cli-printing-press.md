---
name: CLI Printing Press
description: Generates agent-first Go CLIs, Claude Code skills, and MCP servers for any API, from an OpenAPI description, official docs, or a website's undocumented API. Generated CLIs sync to local SQLite for offline search and compound queries.
categories:
  - sdk-generators
  - code-generators
  - mcp
link: https://printingpress.dev
languages:
  cli: true
  golang: true
repo: https://github.com/mvanhorn/cli-printing-press
oaiSpecs:
  oas: true
oasVersions:
  v2: true
  v3: true
  v3_1: true
  v3_2: false
---

## Overview

CLI Printing Press reads an API's OpenAPI description (Swagger 2.0 descriptions are converted to OpenAPI 3 on load), or its official docs, and generates a Go CLI for it, along with a Claude Code skill and an MCP server that expose the same operations to AI agents. It can also capture a website's undocumented API from browser traffic when no OpenAPI description exists.

## Features

- `--json` output on every command
- Local SQLite sync of API data for offline search and compound queries
- MCP server and Claude Code skill generated alongside the CLI
- Studies existing community CLIs and MCP servers for the API before generating
- MIT licensed

## Usage

Install the generator and its skills:

```bash
curl -fsSL https://raw.githubusercontent.com/mvanhorn/cli-printing-press/main/scripts/install.sh | bash
```

Then run `/printing-press <api>` in Claude Code (or Codex) and point it at an OpenAPI description or the API's docs.
