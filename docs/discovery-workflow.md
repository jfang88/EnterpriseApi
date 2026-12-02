# Discover and document an older API

For framework-specific, non-AI export commands and JSON/YAML submission steps, use [Generate a first-pass OpenAPI file](generate-openapi-first-pass.md). The same steps are included in the workbook's **Generate OpenAPI** addendum.

## Collect evidence

Start with the deployed source revision, route registrations, request and response models, validation code, serializers, authentication middleware, gateway configuration and existing tests. Record environment and feature flags.

| Evidence | Useful for | Coverage limit |
|---|---|---|
| Application code and tests | Operations, payloads, validation and errors | Must match deployed behaviour |
| Gateway configuration | Published paths, rewrites and configured authentication | Usually incomplete for payload schemas |
| Access logs | Observed methods, paths, status codes and frequency | Often lack bodies and omit unused operations |
| WAF security events | Triggered rules and exceptions | May be sampled or limited to violations |
| Controlled captures | Concrete request and response examples | Describe exercised workflows only |

Logs are optional for the first draft. Reconcile observed traffic with the code inventory to identify missing or obsolete operations. Normalise dynamic path identifiers, such as order numbers, into path parameters.

## Reconstruct and verify

1. Generate a definition from a compatible framework tool where available.
2. Use the LLM prompt to reconcile code, configuration and tests with that definition.
3. Record evidence and uncertainty for every proposed enforcement constraint.
4. Ask the owner to review semantics, older clients, scheduled integrations and error behaviour.
5. Exercise success, failure, optional-field, null, boundary-value and authentication cases in a controlled environment.
6. Compare actual requests and responses with the contract and resolve disagreements.
7. Publish reviewed documentation with its coverage and verification date.

A field seen in every sample is only observed to be present. Establish requiredness through validation logic and tests that omit it. A maximum observed length also needs further evidence before becoming an enforced maximum.

A passing syntax check establishes document validity. Runtime tests and owner review establish confidence in behaviour. Record untested operations explicitly.

## Capture only what fills a gap

Prefer synthetic staging data. Cover older supported client versions and intermittent jobs. Preserve field names and types when redacting examples. Exclude credentials, session cookies, access tokens and sensitive personal data. Associate captures with the environment and deployed revision.

Source guidance on logging exclusions is available in the [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).

## Keep documentation current

Update the spec alongside API changes, review contract diffs, rerun relevant checks and refresh the portal. Track the source commit and spec revision so owners can identify stale documentation.
