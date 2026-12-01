# API evidence input

## Context

- API name and purpose
- Technical owner
- Source revision and deployed environment
- Framework and version
- Requested OpenAPI version, default 3.0.3
- Intended consumers, including documentation portal and WAF products

## File inventory

| Original path | Revision | Complete file or excerpt | Purpose |
|---|---|---|---|
| Fill in | Fill in | Fill in | Routes, models, validators, middleware or tests |

## Evidence

Paste each extract in a labelled code block. Include route registration, model definitions, serializers, validation, authentication middleware, error handlers, gateway rewrites and relevant tests. Supply synthetic payload examples and distinguish observations from confirmed requirements.

## Coverage

List inaccessible dependencies, feature flags, supported older clients, scheduled workflows and known gaps.

## Requested output

Create <api-name>.md and <api-name>.openapi.yaml as downloadable UTF-8 files. Include an evidence table, source coverage and unresolved questions. Report parsing, structural OpenAPI validation, cross-document consistency and runtime testing separately. Where file generation is unavailable, return complete file contents with save filenames.
