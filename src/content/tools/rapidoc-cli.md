---
name: RapiDoc CLI
description: The rapidoc command validates OpenAPI and Arazzo descriptions strictly, lints them for a good reference, bundles multi-file descriptions, previews them with live reload, writes them as PDFs, mocks them and turns them into MCP servers.
categories:
  - schema-validators
  - mcp
  - docs
  - misc
link: https://rapidocui.com/docs/cli/
languages:
  nodejs: true
  cli: true
repo: https://github.com/rapi-doc/RapiDoc
oaiSpecs:
  oas: true
  overlays: false
  arazzo: true
oasVersions:
  v2: true
  v3: true
  v3_1: true
  v3_2: true
---

## Overview

`@rapidoc/cli` gives you the `rapidoc` command. It builds and runs [RapiDoc Portal](https://portal.rapidocui.com/) sites, and its other commands work on any OpenAPI file, whatever renders it. Every command reports file, line and column, and its exit code fits CI: `0` success, `1` problems in the input, `2` a wrong command line.

## Features

- `validate`: checks an OpenAPI description strictly against the OpenAPI Specification (2.0, 3.0, 3.1 and 3.2), and an Arazzo document for mistyped runtime expressions, steps and operations.
- `lint`: checks what a valid description still needs to make a good reference, such as unique and URL-safe operationIds, summaries, parameter descriptions, examples and declared tags. Each rule can be set to `error`, `warn` or `off`.
- `bundle`: joins a description split over several files into one document, or dereferences it.
- `preview`: shows a description in RapiDoc and reloads it as you edit.
- `pdf`: writes the API reference as a PDF with [RapiPdf](https://rapidocui.com/rapipdf/).
- `mock`: serves the API with [RapiMock](https://mock.rapidocui.com/).
- `mcp export` / `mcp serve`: turns the description into an MCP server project, or serves it over stdio.
- `flow run`: runs Arazzo workflows as API tests with [RapiFlow](https://flow.rapidocui.com/).

## Usage

```bash
npx @rapidoc/cli validate openapi.yaml
npx @rapidoc/cli lint openapi.yaml --strict
npx @rapidoc/cli bundle openapi.yaml -o dist/openapi.yaml
```

See [all commands and options](https://rapidocui.com/docs/cli/reference/).
