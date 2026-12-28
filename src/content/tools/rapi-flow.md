---
name: RapiFlow
description: Draws the workflows of an Arazzo document as a diagram, runs them in the browser against the API or a mock, and runs them as API tests in CI.
categories:
  - docs
  - testing
  - schema-validators
link: https://flow.rapidocui.com/
languages:
  web component: true
  javascript: true
  typescript: true
  cli: true
repo: https://github.com/rapi-doc/RapiDoc
oaiSpecs:
  oas: true
  overlays: false
  arazzo: true
oasVersions:
  v2: true
  v3: true
  v3_1: true
  v3_2: true
badges:
  - arazzo-support
---

## Overview

RapiFlow is the Arazzo part of the [RapiDoc](https://rapidocui.com/) family. The `<rapi-flow>` web component draws each workflow of an Arazzo document as a diagram: one box per step, linked to the OpenAPI operation it calls, with the values each step passes on and its success and failure branches. Readers can run a workflow from the page and watch each step answer. `rapidoc flow run` runs the same document from a terminal or a CI job.

## Features

- **Diagram**: one box per step, with its operation, outputs and success and failure branches; a picker switches between the document's workflows.
- **Paired with an API reference**: next to a `<rapi-doc>` element, it uses that element's OpenAPI description, selected server and credentials, and clicking a step scrolls the reference to its operation. A workflow that calls several APIs can be paired with one element per API.
- **Run in the browser**: against the real API, RapiDoc's in-browser mock, or a mock server.
- **Run in CI**: `rapidoc flow run` checks each response against the OpenAPI description and writes CTRF, JUnit XML, HAR and an HTML report that shows the failed step on the diagram. `--mock` starts a stateful mock for the run, and a GitHub Action ([rapiflow-action](https://github.com/rapi-doc/rapiflow-action)) wraps the command.
- **Validation**: `rapidoc validate` checks an Arazzo document against the specification's schema, its runtime expressions, the operations it references and the rules stated in the specification's text, before a request is sent.
- **Versions**: Arazzo 1.0 and 1.1; source descriptions in OpenAPI 2.0, 3.0, 3.1 and 3.2.
- **In a developer portal**: RapiDoc Portal draws workflows in docs pages as static SVG at build time and turns each workflow into an MCP tool.

## Usage

In a page, standalone (the element loads the OpenAPI descriptions the Arazzo document names):

```html
<script
  type="module"
  src="https://unpkg.com/rapidoc/dist/rapidoc-flow-min.js"
></script>

<rapi-flow
  arazzo-url="https://rapidocui.com/specs/petstore.arazzo.yaml"
></rapi-flow>
```

With a bundler: `npm install rapidoc`, then `import "rapidoc/flow"`.

In CI:

```bash
npx @rapidoc/cli flow run checkout.arazzo.yaml --server api=https://staging.example.com
```

See the [Quickstart](https://flow.rapidocui.com/docs/quickstart/) and [Running in CI](https://flow.rapidocui.com/docs/ci/).
