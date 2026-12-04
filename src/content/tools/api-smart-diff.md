---
name: api-smart-diff
description: |
  Compare two API descriptions and classify every change as breaking, risky,
  non-breaking, deprecated or annotation. OpenAPI 3.0–3.2, AsyncAPI 2.x/3.0,
  JSON Schema, GraphQL and Protocol Buffers, in Node.js or the browser.
categories:
  - breaking-changes
  - misc
link: https://udamir.github.io/api-smart-diff/
languages:
  typescript: true
  javascript: true
repo: https://github.com/udamir/api-smart-diff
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

`api-smart-diff` compares two versions of an API description and returns every change with its classification and a human-readable description, plus a merged document annotated with the changes. Rules know the semantics of each specification (direction of requests and responses, component usage, renames), and can be customised.

## Features

- OpenAPI 3.0, 3.1 and 3.2 (documents of different 3.x versions can be compared), AsyncAPI 2.x and 3.0, JSON Schema draft-04 to 2020-12, GraphQL (via GraphApi) and Protocol Buffers (via ProtoApi)
- Classification: breaking, risky, non-breaking, deprecated, annotation, unclassified
- Merged document with diff metadata, for review tools and viewers
- Fast on large descriptions (the GitHub REST description in about 0.1 s); Node.js and browsers

## Usage

```bash
npm install api-smart-diff
```

```ts
import { apiCompare } from 'api-smart-diff';

const { diffs, merged } = apiCompare(before, after);
for (const diff of diffs) console.log(diff.type, diff.description);
```

Documentation and an online demo: https://udamir.github.io/api-smart-diff/
