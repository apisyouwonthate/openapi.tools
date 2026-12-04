---
name: allof-merge
description: |
  Merge allOf in OpenAPI, AsyncAPI and JSON Schema descriptions into equivalent,
  easier to read schemas without allOf, safely: contradictions, $ref siblings,
  nullable and cycles are handled per specification.
categories:
  - converters
  - parsers
  - misc
link: https://www.npmjs.com/package/allof-merge
languages:
  typescript: true
  javascript: true
repo: https://github.com/udamir/allof-merge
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

`allof-merge` turns schemas composed with `allOf` into equivalent schemas without it, so that documentation, code generators and diff tools see one flat schema instead of a composition. It works on whole OpenAPI descriptions (and AsyncAPI, GraphApi and JSON Schema documents) and picks the merge rules from the document automatically.

## Features

- Whole documents: OpenAPI 3.0 / 3.1 (later 3.x documents use the 3.1 rules), AsyncAPI 2.x / 3.x and JSON Schema draft-04 to 2020-12
- Contradictions become `false` instead of an invalid merge; OpenAPI formats narrow (`int32 ∧ int64` → `int32`)
- `$ref` siblings, OpenAPI 3.0 `nullable` and cycles handled; the output is always JSON-serializable
- Works in Node.js and browsers, TypeScript types included, one small dependency

## Usage

```bash
npm install allof-merge
```

```ts
import { merge } from 'allof-merge';

const merged = merge(openApiDescription);
```
