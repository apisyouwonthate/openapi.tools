---
name: api-ref-bundler
description: |
  Bundle every external $ref of a multi-file OpenAPI, AsyncAPI or JSON Schema
  description into one document, or dereference it, in Node.js or the browser.
categories:
  - parsers
  - converters
  - misc
link: https://www.npmjs.com/package/api-ref-bundler
languages:
  typescript: true
  javascript: true
repo: https://github.com/udamir/api-ref-bundler
oaiSpecs:
  oas: true
  overlays: false
  arazzo: false
oasVersions:
  v2: true
  v3: true
  v3_1: true
  v3_2: true
---

## Overview

`api-ref-bundler` loads an API description split over many files and resolves its external `$ref`s: it either bundles them into a single document (external targets hoisted into `#/components/schemas`, `#/definitions` or `#/$defs`, with stable, de-duplicated names) or dereferences the document completely. You give it a resolver, so sources can be files, URLs or anything else.

## Features

- OpenAPI 2.0 and 3.x, AsyncAPI 2.x / 3.x and JSON Schema documents
- `bundle` and `dereference` (also sync, and a reusable `createBundler`), with options for cycles and `$ref` siblings
- Values that are data (`enum`, `const`, Example `value`, Link `parameters`, OAuth `scopes`) are kept as they are
- Does not mutate the input documents; works in Node.js and browsers (CDN build), no dependencies apart from `json-crawl`

## Usage

```bash
npm install api-ref-bundler
```

```ts
import { bundle, dereference } from 'api-ref-bundler';

// the resolver returns the parsed document of a source (a file path, a URL, …)
const resolver = async (source: string) =>
  parseYaml(await fs.readFile(source, 'utf8'));

const bundled = await bundle('openapi.yaml', resolver);
const dereferenced = await dereference('openapi.yaml', resolver);
```
