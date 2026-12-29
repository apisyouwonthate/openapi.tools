---
name: Azu
description: Crystal web framework that builds an OpenAPI 3.1 document from typed request and response contracts, so the document is generated from the same types the handler uses.
categories:
  - openapi-aware-frameworks
link: https://azutoolkit.org/
repo: https://github.com/azutoolkit/azu
languages:
  crystal: true
oaiSpecs:
  oas: true
  overlays: false
  arazzo: false
oasVersions:
  v2: false
  v3: false
  v3_1: true
  v3_2: false
---

## Overview

Azu is a web framework for the Crystal language. Each endpoint declares the request it accepts and the response it returns as Crystal types. Azu validates the request before the handler runs, and `Azu::OpenAPI` builds the OpenAPI 3.1 document from those same types.

## Features

- Paths, parameters, request bodies and responses come from `Endpoint(Request, Response)` contracts.
- Validation rules (`size`, `gt`, `match`, ...) appear as schema constraints.
- `Azu::OpenAPI::Handler` serves the document, with an optional reference page.

## Usage

```crystal
info = Azu::OpenAPI::Info.new("Shop API", "1.0.0")
puts Azu::OpenAPI.document(app, info).to_json(pretty: true)
```

Docs: https://azutoolkit.org/docs/azu/reference/api/openapi
