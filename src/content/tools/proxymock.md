---
name: proxymock
description: Generate a local HTTP mock server from an OpenAPI description. Edit the responses in Markdown and run the mock without an account or API key.
categories:
  - mocking
link: https://docs.speedscale.com/proxymock/guides/openapi/
languages:
  cli: true
oaiSpecs:
  oas: true
oasVersions:
  v3: true
  v3_1: true
---

## Try a mock locally

[Install the proxymock CLI](https://docs.speedscale.com/proxymock/getting-started/installation/) and save this OpenAPI description as `api-spec.yaml` in an empty directory.

```yaml
openapi: 3.1.0
info: { title: Demo, version: '1' }
servers: [{ url: 'http://127.0.0.1:9098' }]
paths:
  /hello:
    get:
      responses:
        '200':
          description: Greeting
          content:
            application/json:
              schema:
                type: object
                required: [message]
                properties:
                  message: { type: string }
              example: { message: hello }
```

Generate the response and start the server on port 19173. The port mapping points to the server URL in the description. With `--no-passthrough`, unmatched requests stay local.

```sh
proxymock generate api-spec.yaml
proxymock mock --no-passthrough --map 19173=http://127.0.0.1:9098 --proxy-out-port 19174
```

In another terminal, run `curl -i http://127.0.0.1:19173/hello`. Expect HTTP 200 with `{"message":"hello"}`. A request to `/missing` returns HTTP 404.
