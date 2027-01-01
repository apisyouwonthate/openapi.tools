---
name: 'json-schema-rs'
description: 'Validator and Rust code generator for OpenAPI and JSON Schema, with a CLI.'
categories:
  - code-generators
  - data-validators
languages:
  rust: true
link: 'https://www.jsonschemars.com'
repo: 'https://github.com/goddtriffin/json-schema-rs'
oasVersions:
  v2: false
  v3: true
  v3_1: true
  v3_2: true
---

## Overview

json-schema-rs is a JSON Schema validator, code generator and schema generator for Rust, with a CLI (`jsonschemars`). An OpenAPI 3.0, 3.1 or 3.2 document can be the input for validation and code generation.

## Features

- Each schema in `components/schemas` becomes a Rust type named by its key.
- Generated types are self-validating: they check the whole schema, not just its shape.
- Schema generation from Rust types, including OpenAPI 3.0 and 3.1 output.

## Usage

    cargo install --locked jsonschemars
    jsonschemars generate rust -o src/generated petstore.yaml --jss-input-format openapi
    jsonschemars validate -s petstore.yaml -p pet.json --jss-input-format openapi --jss-openapi-schema Pet
