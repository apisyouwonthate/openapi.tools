---
name: Monoscope
description: Open-source observability that learns an OpenAPI 3.1 description of every API you serve or call from live traffic, monitors each endpoint, and flags breaking changes in your APIs and the third-party APIs you depend on.
categories:
  - monitoring
  - misc
link: https://monoscopehq.com
repo: https://github.com/monoscope-tech/monoscope
oaiSpecs:
  oas: true
oasVersions:
  v2: false
  v3: false
  v3_1: true
  v3_2: false
---

## Overview

Monoscope is an open-source (AGPL-3.0), OpenTelemetry-native observability platform. It records every API request and response, for your own endpoints and the third-party APIs you call, and builds an API catalog from that traffic. For each host it learns an OpenAPI 3.1 description with every endpoint, its parameters and the schema of its request and response bodies, which you can view or download as `openapi.yaml`.

## Features

- OpenAPI 3.1 description learned from production traffic, downloadable as `openapi.yaml`
- Per-endpoint monitoring with full, unsampled request and response payloads
- Breaking-change detection for your APIs and the third-party APIs you call
- Logs, traces and metrics next to the API data, stored in your own S3-compatible bucket
- Self-hosted for free, or managed cloud with a free tier

## Usage

Instrument your service with a Monoscope SDK or any OpenTelemetry exporter, then open the API catalog and click **API docs** on a host to see or download the learned description. See the [API catalog docs](https://monoscopehq.com/docs/dashboard/dashboard-pages/api-catalog/).
