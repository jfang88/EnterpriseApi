# Team endpoint submission

For the initial collection, prefer the [flattened workbook](Application-Endpoint-Inventory-First-Pass.xlsx) and [short instructions](../docs/first-pass-instructions.md). This form remains a detailed follow-up option. Submit contracts in a dated `SYSTEM_ID_YYYYMMDD_v1.zip` package with a manifest and gaps document, linked from the inventory. See the [synthetic example](../examples/EXAMPLE-SYS-001/).

## Submission metadata

| Field | Value |
|---|---|
| Application/service name and ID | |
| Technical owner and support team | |
| CMDB CI/service IDs, or unknown | |
| Environment | |
| Release/build/commit identifier | |
| Extraction date and submitter | |
| Published hostnames/base paths | |
| Backend paths and gateway rewrites | |
| Intended audience | |

## Submitted artefacts

| File or approved internal link | Type/version | Generator/version/options | Coverage and omissions |
|---|---|---|---|
| | OpenAPI, Swagger, Postman, route export or manual inventory | | |

Preserve original source artefacts and provide reusable references needed to resolve the contract. Use sanitised environment values for collections. Record feature flags and configuration that affect registered routes.

## Additional interfaces and lifecycle

List HTML pages/forms, uploads/downloads, authentication callbacks, WebSockets, administrative interfaces, non-HTTP services, deprecated versions and supported older clients. Link related API definitions and route inventories.

## Evidence and review

| Evidence | Location/revision/time | Scope or limitation |
|---|---|---|
| Deployed configuration | | |
| Route export | | |
| Observed traffic | | |
| Existing protection policy | | |
| Owner review | | |

## Open questions

List missing ownership, incomplete schemas, unverified publication, stale references and required follow-up.

Provide real submissions through approved private storage. Remove secrets and sensitive payload examples before submission.

## Mandatory system-interface review

Report health/readiness, metrics, framework management, diagnostics, API documentation and platform/admin interfaces. Include separate management hostnames/ports, sidecars and vendor/framework routes. Record the platform owner if application ownership does not apply.

| Category/component | Host/listener/path | Intended audience | Exposure evidence | Owner | Unknowns |
|---|---|---|---|---|---|
| | | | | | |

Record review status as reviewed, partial or not reviewed. An empty list requires an evidence-backed explanation. Existing WAF and full-schema information can be completed in later phases.
