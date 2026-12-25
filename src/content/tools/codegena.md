---
name: Codegena
description: 'Open-source TypeScript type generator for OpenAPI and JSON Schema, built for complex schemas and extensible with custom plugins.'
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

Codegena generates TypeScript types from OpenAPI 3.0, 3.1, and 3.2 and
standalone JSON Schema. Run it from the CLI, integrate it as a library,
or try it in the [browser Playground](https://codegena.dev/playground).

The [side-by-side generator comparison](https://codegena.dev/docs/overview/comparisons)
shows what Codegena and other tools generate from the same schemas, including
recursive references, unions, and patterned property names.

## Custom plugins

You can [write your own plugins](https://codegena.dev/docs/guide/extend-and-contributing/create-own-plugin)
to modify the generated TypeScript or generate additional files.

## Roadmap

Typed HTTP client generation for Axios, Ky, and Undici is in development,
along with TanStack Query helpers for frameworks such as React.
[See the Codegena roadmap](https://codegena.dev/docs/roadmap-and-status).

## Usage

Generate TypeScript types from the Swagger Petstore example. Requires
Node.js 22+ and npm 11+.

```sh
npx --yes @codegena/oas3-typescript@v4-latest convert https://petstore3.swagger.io/api/v3/openapi.json --mode=singleFile -o ./generated
```

The command writes `./generated/types.ts`.
[CLI documentation](https://codegena.dev/docs/guide/cli)
