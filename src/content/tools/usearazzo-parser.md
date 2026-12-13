---
name: UseArazzo Parser
description: TypeScript/JavaScript parser for Arazzo 1.0.0, 1.0.1, and 1.1.0 documents and their OpenAPI source descriptions, with source maps and a tolerant mode.
categories:
  - parsers
link: https://usearazzo.com/docs/parser/
languages:
  typescript: true
  javascript: true
repo: https://github.com/usearazzo/arazzo-toolkit/tree/main/packages/parser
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

`@usearazzo/parser` reads an Arazzo document from a file, a URL, a string, or an object and returns a typed tree. It also parses OpenAPI 2.0, 3.0, 3.1, and 3.2 documents, Arazzo runtime expressions, and criterion conditions.

## Features

- Arazzo 1.0.0, 1.0.1, and 1.1.0
- OpenAPI 2.0, 3.0, 3.1, and 3.2 source descriptions, parsed in the same call when asked
- Source maps: a line and column for every element
- Tolerant mode that keeps parsing a broken document and reports what went wrong
- Parsers for runtime expressions and criterion conditions, with a syntax tree for each

## Usage

```bash
npm install @usearazzo/parser
```

```js
import { toValue } from '@speclynx/apidom-core';
import { parseArazzo } from '@usearazzo/parser';

const parseResult = await parseArazzo(
  'https://usearazzo.com/petstore-order.arazzo.yaml'
);
const workflow = parseResult.api.workflows.get(0);

toValue(workflow.workflowId); // 'authenticateAndOrderPet'
workflow.steps.length; // 5
```
