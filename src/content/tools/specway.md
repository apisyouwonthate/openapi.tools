---
name: 'Specway'
description: 'Hosted API reference docs from an OpenAPI or Swagger 2.0 file, with a request playground, spec sync, a changelog, llms.txt and a read-only MCP server.'
categories:
  - docs
  - mcp
languages: { 'saas': true }
link: 'https://specway.com'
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

Specway hosts API reference docs generated from an OpenAPI 3.x or Swagger 2.0 file. Paste a spec URL, paste the JSON or YAML, or upload a file, and each endpoint gets its own page with parameters, request body, responses and a playground that sends real requests.

## Features

- **Spec sync:** re-reads the spec URL on demand, once a day, or from CI through a sync URL, and reports which endpoints were added, changed and removed.
- **Changelog:** every applied sync is listed automatically, with RSS. Teams can add their own posts.
- **Playground:** send a real request from the docs page, including to APIs that send no CORS headers.
- **Code samples:** cURL, Node, Python, Ruby and PHP.
- **For AI agents:** every docs site serves `/llms.txt` and `/mcp.json` and runs a read-only MCP server at its docs URL plus `/mcp`.
- **Versions, guides and recipes:** several versions per API, extra guide pages, and step-by-step recipes.
- **Docs assistant and private docs:** on the paid plan, a chat box that answers from the spec, and docs limited to a password, invited readers or team SSO.

## Usage

1. Sign up at [specway.com](https://specway.com)
2. Import your OpenAPI spec (URL, paste or upload)
3. Set your logo, colors and domain, then publish

Free for 1 API and 1,000 page views a month. Premium is $39/month for your own domain, unlimited APIs, private docs and team SSO.
