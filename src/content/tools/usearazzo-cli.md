---
name: UseArazzo CLI
description: Command-line interface to the UseArazzo Validator and Runner. Validates Arazzo documents and runs their workflows from the terminal or CI, with JSON output and exit codes.
categories:
  - testing
  - schema-validators
link: https://usearazzo.com/docs/cli/
languages:
  cli: true
repo: https://github.com/usearazzo/arazzo-toolkit/tree/main/packages/cli
oaiSpecs:
  oas: true
  overlays: false
  arazzo: true
oasVersions:
  v2: true
  v3: true
  v3_1: true
  v3_2: false
---

## Overview

`@usearazzo/cli` puts the UseArazzo Validator and Runner behind one command, `usearazzo`. `validate` checks an Arazzo document and `run-workflow` runs one of its workflows against the APIs it describes.

## Features

- `validate`: semantic validation and linting, with opt-in JSON Schema validation
- `run-workflow`: inputs as JSON or from a file, a server override per API, secrets masked in the output
- Stylish or JSON output for both commands
- Exit codes for CI: a failed workflow or an error-level problem exits non-zero

## Usage

```bash
npx @usearazzo/cli validate https://usearazzo.com/petstore-order-broken.arazzo.yaml

npx @usearazzo/cli run-workflow https://usearazzo.com/petstore-order.arazzo.yaml \
  -w authenticateAndOrderPet \
  --inputs '{"username":"theUser","password":"12345"}'
```
