---
name: RapiDoc Integrations
description: Serve a RapiDoc API reference from your web framework (Express, Fastify, Hono, NestJS, FastAPI, Starlette, Django, ASP.NET Core, Spring Boot, Go net/http), or add API reference pages to a Starlight, VitePress or Docusaurus site.
categories:
  - docs
link: https://rapidocui.com/docs/integrations/
languages:
  nodejs: true
  typescript: true
  python: true
  csharp: true
  java: true
  golang: true
repo: https://github.com/rapi-doc/RapiDoc
oaiSpecs:
  oas: true
  overlays: false
  arazzo: false
oasVersions:
  v2: true
  v3: true
  v3_1: true
  v3_2: true
---

## Overview

Packages that put [RapiDoc](https://rapidocui.com/) into an existing app or documentation site, with one line of setup. The server integrations serve the OpenAPI description your framework already produces, the RapiDoc bundle (or a pinned CDN copy with an SRI hash) and an OAuth receiver page for the reference's sign-in. All of them follow one contract, `@rapidoc/embed`, with shared conformance fixtures, so they produce the same page in every language.

## Server frameworks

- **Node.js**: `@rapidoc/express`, `@rapidoc/fastify`, `@rapidoc/hono` (also on edge runtimes) and `@rapidoc/nestjs` (`RapidocModule.setup`, shaped like `SwaggerModule.setup`).
- **Python**: `rapidoc` on PyPI, for FastAPI, Starlette and Django.
- **.NET**: `RapiDoc.AspNetCore` on NuGet (`app.MapRapiDoc()`).
- **Java**: `com.rapidocui:rapidoc-spring-boot-starter` on Maven Central, for Spring MVC and WebFlux.
- **Go**: `github.com/rapi-doc/rapidoc-go`, a `net/http` handler with no dependencies.

## Documentation sites

`@rapidoc/starlight`, `@rapidoc/vitepress` and `@rapidoc/docusaurus` add one API reference page per API in the site's own layout, and put the API's tags and operations in the site's sidebar.

## Usage

```js
import { rapidoc } from '@rapidoc/express';
import express from 'express';

const app = express();
app.get('/openapi.json', (req, res) => res.json(openApiDocument));
app.use(rapidoc({ specUrl: '/openapi.json' })); // the reference is at /docs
```

See [which integration to use](https://rapidocui.com/docs/integrations/).
