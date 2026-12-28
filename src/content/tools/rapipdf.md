---
name: RapiPdf
description: Turns an OpenAPI description into a PDF reference, in the browser with the <rapi-pdf> web component, in Node with rapipdf/node, or on the command line with rapidoc pdf.
categories:
  - docs
link: https://rapidocui.com/rapipdf/
languages:
  web component: true
  javascript: true
  nodejs: true
  cli: true
repo: https://github.com/rapi-doc/RapiDoc
oaiSpecs:
  oas: true
  overlays: false
  arazzo: false
oasVersions:
  v2: true
  v3: true
  v3_1: true
  v3_2: false
---

## Overview

RapiPdf makes a PDF reference from an OpenAPI description: a cover page, a table of contents, the security schemes, and every operation with its parameters, request bodies and responses. Title, colors, fonts and labels can be set. It is part of the RapiDoc family and moved from `mrin9/RapiPdf` into the RapiDoc repository at version 2.2.1; version 3 reads schemas the same way RapiDoc does.

## Usage

In a page:

```html
<script src="https://unpkg.com/rapipdf/dist/rapipdf-min.js"></script>
<rapi-pdf spec-url="https://rapidocui.com/specs/petstore.yaml"></rapi-pdf>
```

In Node (`generatePdf` returns the PDF as a Buffer):

```js
import { generatePdf } from 'rapipdf/node';
```

On the command line:

```bash
npx @rapidoc/cli pdf openapi.yaml
```

See the [RapiPdf docs](https://rapidocui.com/docs/rapipdf/).
