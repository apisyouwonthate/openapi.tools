---
name: OpenAPI-GUI
description: A browser-based GUI for creating and editing OpenAPI 3.0.x JSON and YAML definitions.
categories:
  - ides
languages:
  javascript: true
  web: true
link: https://mermade.github.io/openapi-gui/
repo: https://github.com/Mermade/openapi-gui
oaiSpecs:
  oas: true
  overlays: false
  arazzo: false
oasVersions:
  v2: false
  v3: true
  v3_1: false
  v3_2: false
---

## Overview

OpenAPI-GUI is a client-side editor for starting and editing simple OpenAPI definitions. It can create a new definition, import an OpenAPI 3.0.x document, or convert an OpenAPI 2.0 document to OpenAPI 3.0 on import.

## Features

- Edit paths, operations, parameters, request bodies, responses, examples, and schemas through forms.
- Inspect the current definition as JSON or YAML.
- Export the edited definition for saving or use with other OpenAPI tooling.
- Run entirely in the browser; a hosted version is available without a local installation.

## Usage

Open the [hosted GUI](https://mermade.github.io/openapi-gui/), import an existing definition or start a new one, and use the export tabs to download the result. The application stores the current definition in browser local storage, so exported files should be saved separately. See the [project documentation](https://github.com/Mermade/openapi-gui#readme) for local hosting and command-line options.
