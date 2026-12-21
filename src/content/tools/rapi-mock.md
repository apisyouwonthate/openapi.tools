---
name: RapiMock
description: Mock server that answers every operation of an OpenAPI description from its examples or generated data, validates requests, checks tokens and scopes, and with --stateful remembers what clients create, change and delete.
categories:
  - mocking
  - data-validators
  - testing
link: https://mock.rapidocui.com/
languages:
  nodejs: true
  cli: true
repo: https://github.com/rapi-doc/RapiDoc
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

RapiMock serves an API from its OpenAPI description, so a frontend, a test suite or another service can call the API before it exists. It is the `rapidoc mock` command of the RapiDoc CLI, backed by the `@rapidoc/mock` package, which also runs in-process as a library.

## Features

- **Responses** from the description's examples, or generated from its schemas; the `Prefer` header picks which documented response is returned.
- **Request validation**: a request that doesn't match the description gets a `400` that lists the problems.
- **Tokens and scopes**: OAuth and bearer tokens are verified against your issuer, with each operation's scopes.
- **Stateful mode** (`--stateful`): works out the resources in the description, starts with generated records, and remembers what is created, changed and deleted. `X-Mock-Session` gives each test its own copy of the data.
- **Mock UI**: lists the records the mock holds and what it does for each operation, and how sure it is.
- **Control API** (`/__mock/...`): reset, read, load, snapshot and restore the data from tests in any language.
- **Lint for mocking**: `rapidoc lint --stateful` reports what the mock had to assume about the description; `mock.config.yaml` states what it could not work out.
- Several APIs at once, each under its own path, from a RapiDoc Portal config.

## Usage

```bash
npx @rapidoc/cli mock openapi.yaml
npx @rapidoc/cli mock openapi.yaml --stateful   # served at http://localhost:4010/openapi, Mock UI at /__mock/ui
```

See the [Quickstart](https://mock.rapidocui.com/docs/getting-started/quickstart/).
