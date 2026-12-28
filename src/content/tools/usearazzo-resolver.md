---
name: UseArazzo Resolver
description: TypeScript/JavaScript resolver for Arazzo and OpenAPI documents. Dereferences, bundles, or lists every document the references reach.
categories:
  - parsers
  - misc
link: https://usearazzo.com/docs/resolver/
languages:
  typescript: true
  javascript: true
repo: https://github.com/usearazzo/arazzo-toolkit/tree/main/packages/resolver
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

`@usearazzo/resolver` follows the references in Arazzo and OpenAPI documents: JSON Schema `$ref`s, OpenAPI Reference Objects, Arazzo Reusable Objects, and, when asked, source descriptions.

## Features

- Dereference: replace every reference with its target, cycles included
- Bundle: copy external targets into one self-contained document
- Resolve: list every document a workflow depends on
- Arazzo 1.0.0, 1.0.1, and 1.1.0; OpenAPI 2.0, 3.0, 3.1, and 3.2

## Usage

```bash
npm install @usearazzo/resolver
```

```js
import { resolveArazzo } from '@usearazzo/resolver';

const refSet = await resolveArazzo(
  'https://usearazzo.com/petstore-order.arazzo.yaml',
  {
    dereference: { strategyOpts: { sourceDescriptions: true } },
  }
);

refSet.refs.map((ref) => ref.uri);
// [
//   'https://usearazzo.com/petstore-order.arazzo.yaml',
//   'https://petstore3.swagger.io/api/v3/openapi.json'
// ]
```
