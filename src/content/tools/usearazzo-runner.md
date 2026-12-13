---
name: UseArazzo Runner
description: TypeScript/JavaScript runner for Arazzo 1.0.0, 1.0.1, and 1.1.0 workflows against OpenAPI 2.0, 3.0, 3.1, and 3.2 APIs, with authentication per API and a typed event stream for tracing.
categories:
  - testing
link: https://usearazzo.com/docs/runner/
languages:
  typescript: true
  javascript: true
repo: https://github.com/usearazzo/arazzo-toolkit/tree/main/packages/runner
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

`@usearazzo/runner` loads an Arazzo document and runs its workflows against the APIs its source descriptions describe. The result records every step, every request, and every criterion it checked. The UseArazzo CLI runs it from the terminal.

## Features

- Control flow: success and failure actions, retries, goto, nested workflows, and workflows from other Arazzo documents
- Options per API: server, HTTP client, and credentials for each security scheme
- A typed event stream for logging and tracing, with an OpenTelemetry adapter
- Run a whole workflow, a single step, or a single OpenAPI operation

## Usage

```bash
npm install @usearazzo/runner
```

```js
import { ArazzoRunner } from '@usearazzo/runner';

const runner = await ArazzoRunner.load(
  'https://usearazzo.com/petstore-order.arazzo.yaml'
);
const result = await runner.execute('authenticateAndOrderPet', {
  inputs: { username: 'theUser', password: '12345' },
});

result.status; // 'completed'
result.steps.map((step) => step.stepId);
// ['loginUser', 'findAvailablePets', 'placeOrder', 'retrieveOrderedPetDetails', 'verifyOrderConfirmation']
```
