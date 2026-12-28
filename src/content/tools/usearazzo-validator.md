---
name: UseArazzo Validator
description: TypeScript/JavaScript validator and linter for Arazzo 1.0.0, 1.0.1, and 1.1.0 documents, with LSP-compatible diagnostics and opt-in JSON Schema validation.
categories:
  - schema-validators
link: https://usearazzo.com/docs/validator/
languages:
  typescript: true
  javascript: true
repo: https://github.com/usearazzo/arazzo-toolkit/tree/main/packages/validator
oaiSpecs:
  oas: false
  overlays: false
  arazzo: true
---

## Overview

`@usearazzo/validator` checks an Arazzo document against the rules of the specification and reports each problem as an LSP diagnostic, with a range, a severity, a code, and a message. The UseArazzo CLI runs it from the terminal.

## Features

- Semantic validation and linting of Arazzo 1.0.0, 1.0.1, and 1.1.0 documents
- Runtime expressions in parameters and outputs checked, and regular expressions in criteria
- Opt-in JSON Schema validation against the official schema
- Diagnostics in the Language Server Protocol format, ready for an editor

## Usage

```bash
npm install @usearazzo/validator
```

```js
import { validateURI } from '@usearazzo/validator';

const diagnostics = await validateURI(
  'https://usearazzo.com/petstore-order-broken.arazzo.yaml'
);
for (const d of diagnostics) {
  console.log(d.range.start.line + 1, d.severity, d.message);
}
// 126 2 stepId SHOULD match the pattern [A-Za-z0-9_\-]+
// 132 1 Parameter value starting with "$" must be a valid Arazzo Runtime Expression.
```
