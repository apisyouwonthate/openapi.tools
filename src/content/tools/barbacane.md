---
name: Barbacane
description: Spec-driven API gateway built in Rust. Point it at your OpenAPI 3.x or AsyncAPI 3.x spec and it becomes your gateway, enforcing it on every request. Routing, request validation, authentication, rate limiting and a web application firewall are all declared in the spec, with no separate gateway DSL to maintain.
categories:
  - gateways
  - security
  - data-validators
link: https://barbacane.dev
repo: https://github.com/barbacane-dev/barbacane
languages:
  rust: true
  docker: true
  cli: true
oaiSpecs:
  oas: true
  overlays: false
  arazzo: false
oasVersions:
  v2: false
  v3: true
  v3_1: true
  v3_2: true
badges:
  - oas-v32-early
featuredArticles:
  - title: 'Beyond configuration drift: how Barbacane reimagines the API gateway with Rust and WASM'
    url: https://barbacane.dev/blog/beyond-configuration-drift/
    date: 2026-02-12
  - title: 'One gateway, many specs: how Barbacane unifies your API ecosystem'
    url: https://barbacane.dev/blog/one-gateway-many-specs/
    date: 2026-02-13
  - title: 'Authorization at the gateway: CEL and OPA for policy-driven access control'
    url: https://barbacane.dev/blog/authorization-at-the-gateway/
    date: 2026-02-14
---

## Overview

Barbacane is a spec-driven API gateway that compiles OpenAPI 3.x and AsyncAPI 3.x specifications into portable, signed `.bca` artifacts. Routing, validation, authentication, rate limiting and the web application firewall are declared inline via `x-barbacane-*` extensions, so the spec is the single source of truth for gateway behaviour: no separate gateway DSL, no drift between docs and infrastructure.

## Features

- **Spec-as-config**: OpenAPI / AsyncAPI compiled into a signed, sealed artifact that the data plane verifies before it serves; secrets resolved at runtime via `env://` and `file://` references.
- **Multi-spec compilation**: merge several OpenAPI / AsyncAPI files into one validated artifact for microservice gateways.
- **Validation**: requests validated against the spec's JSON Schemas (body, path, query, headers, cookies, forms), with RFC 9457 problem responses.
- **Plugin system**: 29 official middleware and dispatcher plugins (JWT, OIDC, OAuth2, API key, basic and LDAP auth, CEL and OPA authorization, caching, rate limiting, redirect, fire-and-forget, Kafka, NATS, Lambda and S3 dispatchers, …); custom plugins via the Rust SDK or the documented ABI, compiled to WebAssembly and sandboxed in Wasmtime, each limited to the host functions it declares.
- **Web application firewall**: ModSecurity/CRS-compatible engine inspecting requests and responses inline, including the libinjection SQLi and XSS classifiers, enabled per operation from the spec.
- **Edge-ready**: stateless data planes that keep serving without the control plane, which compiles, distributes and hot-reloads artifacts and detects drift; plugins fetched over HTTPS at compile time, optionally pinned by SHA-256.
- **Local DX**: `barbacane dev` watches your spec and hot-reloads on save; `barbacane init` scaffolds a project.
- **Observable**: Prometheus metrics, structured JSON logs, OpenTelemetry traces (W3C Trace Context, OTLP export).
- **Secure by default**: memory-safe Rust runtime, signed artifacts, TLS via Rustls (FIPS-ready via aws-lc-rs), sandboxed WASM plugins.

## Usage

```bash
# Scaffold a project (barbacane.yaml + specs/api.yaml)
barbacane init my-api --fetch-plugins
cd my-api

# Local dev with hot-reload
barbacane dev

# Production: sign at compile time, verify before serving
barbacane key generate --out signing.pk8
BARBACANE_SIGNING_KEY=signing.pk8 barbacane compile -m barbacane.yaml -o api.bca
BARBACANE_TRUSTED_PUBKEY="$(barbacane key public --key signing.pk8)" \
  barbacane serve --artifact api.bca --listen 0.0.0.0:8080
```
