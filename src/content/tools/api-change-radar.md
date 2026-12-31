---
name: 'API Change Radar'
description: 'Free online OpenAPI 3.x diff & Markdown changelog generator powered by oasdiff, plus continuous breaking-change monitoring and public RSS/JSON archives for 60+ major APIs.'
categories:
  - breaking-changes
  - monitoring
languages:
  saas: true
  typescript: true
link: 'https://radar.poorops.com/tools/openapi-diff'
oaiSpecs:
  oas: true
  overlays: false
  arazzo: false
oasVersions:
  v2: false
  v3: true
  v3_1: true
  v3_2: false
---

API Change Radar provides a no-signup web UI and JSON endpoint (`POST /api/v1/tools/openapi-diff`) to compare two OpenAPI YAML/JSON specs or public HTTPS URLs via deterministic `oasdiff` AST diffing and export Keep-a-Changelog Markdown.

It also continuously monitors 60+ public third-party API specs and vendor changelogs (OpenAI, Stripe, GitHub, Cloudflare, Vercel, Anthropic, Supabase, etc.) with SHA-256 snapshot archives, 90-day stability grades, embeddable SVG badges, per-API RSS feeds, and an `/llms.txt` index.
