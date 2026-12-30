---
name: OpenAPI Modifier
description: A Node.js CLI and library for filtering operations, patching schemas, and merging OpenAPI descriptions with a configurable sequence of rules.
categories:
  - converters
languages:
  nodejs: true
  javascript: true
  typescript: true
link: https://www.npmjs.com/package/openapi-modifier
repo: https://github.com/itwillwork/openapi-modifier
oaiSpecs:
  oas: true
  overlays: false
  arazzo: false
oasVersions:
  v2: false
  v3: true
  v3_1: true
  v3_2: false
---

## Overview

OpenAPI Modifier lets you adapt an OpenAPI description before generating a client or publishing documentation. Save the rules in a configuration file and rerun them whenever the upstream description changes.

## Features

- Filter operations by path or HTTP method and remove unused components.
- Patch parameters, request bodies, response schemas, and reusable components.
- Read and write JSON or YAML and inspect each rule's changes with `--verbose`.

## Usage

To remove operation IDs except for `getPets`, save this as `openapi-modifier.config.json`:

```json
{
  "pipeline": [
    {
      "rule": "remove-operation-id",
      "config": { "ignore": ["getPets"] }
    }
  ]
}
```

```sh
npx openapi-modifier --input=openapi.yaml --output=client.json --config=openapi-modifier.config.json
```
