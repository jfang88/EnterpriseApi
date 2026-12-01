# Reconstruct an API from evidence

Copy the following task into an approved coding assistant and supply the listed inputs.

## Inputs

- Deployed source revision and environment
- Route registrations, controllers and handlers
- Request and response models, serializers and validation
- Authentication and authorisation middleware
- Gateway routing, transformations and configuration
- Integration tests and synthetic examples
- Existing specification, if available

## Task

Reconstruct the HTTP API as implemented in the supplied revision. Produce an OpenAPI draft, an evidence table, an unresolved-questions list and concise developer documentation.

Trace route registration through middleware and handler code. Account for environment configuration, feature flags, serializer naming, nullability, optional properties and gateway rewrites.

For each operation, identify the client-facing path and method, backend path, inputs, content types, response schemas, status codes and authentication requirements. Explain business authorisation requirements in prose where OpenAPI cannot express them.

Cite source paths and symbols or configuration entries for each claim. Classify evidence as code-derived, configuration-derived, test-verified, traffic-observed or inferred. Describe contradictions explicitly.

Use the selected OpenAPI version consistently. List unsupported constructs and unresolved schema details. Distinguish observed examples from validated constraints. Requiredness, maximum lengths, enums and rejection of additional properties require supporting evidence.

Keep proposed API improvements in a separate section. Preserve documented legacy behaviour in the reconstructed contract. Review outputs before changing application code or enforcement settings.

## Required evidence table

| Operation | Claim or constraint | Evidence location | Evidence type | Verified environment/revision | Open question |
|---|---|---|---|---|---|

## Completion checks

- Reconcile all registered routes against documented operations.
- Resolve external and backend path differences.
- Identify authentication and authorisation gaps in available evidence.
- Record supported older clients and intermittent workflows needing tests.
- Run OpenAPI validation and report its result.
- Propose targeted tests to resolve uncertainty.
- Mark the result as a draft pending owner review and runtime verification.
