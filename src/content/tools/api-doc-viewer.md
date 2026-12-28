---
name: api-doc-viewer
description: |
  Light, framework-free viewer for API descriptions and their changes: OpenAPI 3.0–3.2,
  AsyncAPI, GraphQL, Protocol Buffers and JSON Schema, as documentation of one version
  or the classified changes between two, side by side or inline.
categories:
  - docs
  - breaking-changes
link: https://udamir.github.io/api-doc-viewer/
languages:
  typescript: true
  javascript: true
repo: https://github.com/udamir/api-doc-viewer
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

`api-doc-viewer` renders API descriptions in the browser as readable documentation: operations, requests and responses, schemas with their types, rules and examples, choices and recursion. Given two versions it shows the changes between them, classified by [api-smart-diff](https://github.com/udamir/api-smart-diff), marked word by word, with navigation from any change to its line.

## Features

- OpenAPI 3.0 / 3.1 / 3.2, AsyncAPI 2.x / 3.0, GraphQL (SDL), Protocol Buffers and JSON Schema in one reading vocabulary
- Documentation and changes views; changes side by side or inline; single entry or all entries stacked
- Navigation sidebar (by tags, paths or flat) with search and change filters, and an overview table of every endpoint
- Specifications split over many files (`$ref` across files, Protobuf imports) loaded as one file set
- Generated request, response and message examples, including gRPC requests and responses
- Parsing and comparison in a Web Worker; only the lines in view are drawn, so large descriptions stay fast
- Full viewer, an embeddable view of one operation or schema by JSON pointer, and an `<api-viewer>` custom element; no framework, light and dark themes

## Usage

```bash
npm install api-doc-viewer
```

```ts
import { createViewer } from 'api-doc-viewer';
import 'api-doc-viewer/style.css';

createViewer(document.querySelector('#viewer'), {
  compare: { before: { url: '/v1.yaml' }, after: { url: '/v2.yaml' } },
});
```

Documentation, examples and a live demo: https://udamir.github.io/api-doc-viewer/
