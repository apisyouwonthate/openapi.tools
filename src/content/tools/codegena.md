---
name: Codegena
description: Generate TypeScript types from OpenAPI and JSON Schema, with an optional plugin for precompiled Ajv validators.
categories:
  - code-generators
languages:
  typescript: true
link: https://codegena.dev/
repo: https://github.com/koshevy/codegena
oaiSpecs:
  oas: true
  overlays: false
  arazzo: false
oasVersions:
  v2: false
  v3: true
  v3_1: true
  v3_2: true
---

## Overview

Codegena is an open-source generator for OpenAPI 3.0, 3.1, and 3.2 and
standalone JSON Schema. It generates TypeScript declarations for schemas and
HTTP operations. Webhook and callback operations are outside the current
generation scope.

## Features

- Extend code generation with [custom plugins](https://codegena.dev/docs/guide/extend-and-contributing/create-own-plugin).
- Generate types for request bodies, parameters, response bodies, and headers.
- Output one TypeScript file or a tree of files grouped by API domain.
- Generate precompiled Ajv validators and type guards with the optional Ajv plugin.

## Usage

With Node.js 22 or later and npm 11 or later, run the published CLI against
the Swagger Petstore example.

```sh
npx --yes @codegena/oas3-typescript@v4-latest convert https://petstore3.swagger.io/api/v3/openapi.json --mode=singleFile -o ./generated
```

This writes `./generated/types.ts`. You can also pass a path to a local YAML
or JSON file. [CLI documentation](https://codegena.dev/docs/guide/cli) ·
[Browser Playground](https://codegena.dev/playground)

## Roadmap

Upcoming plugins include typed HTTP clients for Axios, Ky, and Undici, plus
TanStack Query helpers for frameworks such as React.
[Codegena roadmap](https://codegena.dev/docs/roadmap-and-status)
