---
name: api-diff-viewer
description: |
  Framework-free CodeMirror component that shows the changes between two
  versions of an API description, side by side or inline, with every change
  classified as breaking, risky, non-breaking, deprecated or annotation.
categories:
  - breaking-changes
  - docs
link: https://udamir.github.io/api-diff-viewer/
languages:
  typescript: true
  javascript: true
repo: https://github.com/udamir/api-diff-viewer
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

`api-diff-viewer` renders the difference between two versions of an API description as a CodeMirror 6 editor view: the document text with added, removed and changed parts highlighted and classified by [api-smart-diff](https://github.com/udamir/api-smart-diff). It works in any framework or none.

## Features

- OpenAPI 3.0 / 3.1 / 3.2, AsyncAPI 2.x / 3.0, JSON Schema, GraphQL (GraphApi) and Protocol Buffers (ProtoApi)
- Side-by-side and inline layouts, navigation between changes, folding of unchanged parts
- Web Worker support for large documents, theming, CodeMirror extensions
- Plain DOM component with a UMD build; no stylesheet to import

## Usage

```bash
npm install api-diff-viewer
```

Documentation and a live demo: https://udamir.github.io/api-diff-viewer/
