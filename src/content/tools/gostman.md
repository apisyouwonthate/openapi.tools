---
name: Gostman
description: Gostman is a free API client for desktop, web and the command line. It imports OpenAPI descriptions, and its CLI lints them, compares two versions, mocks them and checks real responses against them.
categories:
  - http-clients
  - testing
link: https://gostman.com
repo: https://github.com/kunalgoesbyken/gostman
languages: { 'Go': true }
oasVersions:
  v2: true
  v3: true
  v3_1: true
  v3_2: false
---

Gostman is an API client for REST, GraphQL, gRPC and WebSocket. It runs as a desktop app, in the browser and as a CLI, with no account, and keeps collections as files you can commit to Git.

## With an OpenAPI description

- `gostman import openapi.yaml --out api` turns it into a collection.
- `gostman lint openapi.yaml` checks it for problems such as broken `$ref`s, missing error responses and undeclared path parameters.
- `gostman diff old.yaml new.yaml --fail-on breaking` lists breaking changes and can fail a CI job.
- `gostman mock --openapi openapi.yaml` serves it locally.
- `gostman run api --contract openapi.yaml` checks every response of a run against it.
- `gostman fuzz openapi.yaml` sends inputs built from its schemas and reports 5xx answers and contract violations.
