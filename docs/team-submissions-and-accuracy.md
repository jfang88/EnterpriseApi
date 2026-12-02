# Team submissions and inventory accuracy

## Programme order

Start with [inventory collection and reconciliation](inventory-programme.md). Use [team collection tools](collection-tools.md) and require a [system endpoint pass](system-endpoints.md) alongside API exports. Later phases prepare test scope and protection changes.

## Objective

Create an accurate, evidence-backed endpoint inventory by reconciling team submissions, deployed configuration, observed traffic and CMDB relationships. Accept existing artefacts and framework-generated output so teams can contribute using their current tools.

## Submission options

| Available evidence | Team submission | Central checks |
|---|---|---|
| Maintained OpenAPI/Swagger | Original YAML/JSON plus deployment metadata | Deployed release, operation coverage and external paths |
| Framework API metadata | Generated specification and generator/version details | Hidden routes, feature flags, middleware and rewrites |
| Postman collection | Exported collection, examples and sanitised variables | Missing operations, environment/base URLs, optional fields and error responses |
| Server-rendered application | Route export, page/form inventory and deployment metadata | Form handlers, redirects, uploads and admin interfaces |
| Limited documentation | Inventory spreadsheet and owner walkthrough | Evidence, ownership and scope |
| Difficult legacy code | Selected source/configuration and assisted extraction | Missing dependencies, inferred behaviour and runtime differences |

Existing specifications should be the first request. Accept Swagger 2.0 and supported OpenAPI versions as source artefacts and preserve originals when producing a normalised representation. Record conversion losses and unresolved references.

Detailed payload schemas can be enriched after initial endpoint identity, ownership and publication evidence are established. Collect available protection metadata without making it a prerequisite for inventory submission.

## Submission package

Use [the team submission template](../templates/team-submission.md).

Include the specification, collection or route inventory together with application/service ID, technical owner, CMDB CI/service ID where known, environment, published hostname/base path, release/build/commit, extraction date and known omissions. Include deprecated versions, supported older clients and interfaces outside the submitted contract.

Reference gateway rewrites explicitly. A backend base path can differ from the path exposed to clients. Resolve relative servers, reusable references and collection variables using the declared environment. Preserve all relevant environments and versions.

Store real submissions in approved private storage. Remove credentials, tokens and sensitive examples. Teams can submit through a private Git pull request, an approved internal upload location or an existing service-management process. Retain source files, checksum/version, receipt date and reviewer.

## Framework generation options

| Stack/source | Option | Scope and limitation |
|---|---|---|
| Spring Boot | springdoc-openapi | Examines application configuration and types at runtime; match framework versions and enabled configuration |
| ASP.NET Core | NSwag or applicable framework OpenAPI tooling | Uses API metadata; inspect excluded routes and non-API handlers |
| Node.js with Express-style routing | swagger-autogen | Automatic recognition expects Express-style patterns; annotations may be needed for routes and schemas |
| Postman | Generate OpenAPI from a collection | Coverage inherits collection completeness and supplied types/examples |
| Other frameworks or server-rendered apps | Framework route listing/export and owner-reviewed route inventory | Select a supported framework mechanism and record coverage |

Teams run generation within their own development or CI environment against the deployed revision and applicable configuration. The central team receives output and provenance. Record generator version and options so the result can be reproduced.

An individual generator's scope depends on the framework, annotations, dynamic registration and execution mode. Compare generated operations with registered routes and published configuration. Record omissions rather than declaring full coverage from a successful generation command.

Primary tool references:

- [springdoc runtime generation](https://springdoc.org/intro.html)
- [NSwag ASP.NET Core generator](https://github.com/RicoSuter/NSwag/wiki/AspNetCoreOpenApiDocumentGenerator)
- [swagger-autogen recognition patterns](https://swagger-autogen.github.io/docs/getting-started/advanced-usage/)
- [Postman specification generation](https://learning.postman.com/docs/design-apis/collections/generate-specifications/)

## Independent accuracy dimensions

Track each dimension with evidence source, revision/environment, date, coverage and reviewer. Use explicit unknown or conflicting states when evidence is incomplete.

| Dimension | Evidence |
|---|---|
| Documented | Submitted contract or owner-approved inventory |
| Implemented | Framework route export or source evidence |
| Published | Akamai, gateway, ingress or load-balancer configuration |
| Observed | Access logs or authorised runtime checks |
| Owned | Validated CMDB relationship and accountable team |
| Protected | Matching policy, scope, enforcement mode and verification evidence |

A syntactically valid specification can be incomplete or stale. A published route can be inaccessible externally. A request log can contain arbitrary scanner paths. Correlate route configuration, responses and owner evidence before declaring a new endpoint. A successful response may still be a generic fallback page, so check route semantics as well as status.

Preserve log collection intervals, sampling, filters and retention. Rare workflows and scheduled jobs can fall outside an observation window.

## Reconciliation workflow

1. Receive and retain the original package with provenance.
2. Parse specifications/collections deterministically and extract candidate host, path and method records.
3. Normalise identities using the [endpoint inventory rules](endpoint-inventory.md), retaining source values and transformations.
4. Compare with deployed configuration and route exports, including environment and release differences.
5. Add traffic evidence and investigate unmatched requests.
6. Match to CMDB services/CIs using scoped exports and documented relationships.
7. Record available existing protection references and defer detailed protection assessment to the later phase.
8. Send discrepancies to the accountable owner and retain resolution evidence.

| Discrepancy | Investigation |
|---|---|
| Observed but undocumented | Missing route, stale contract, invalid/scanner request or fallback handler |
| Published but unowned | Missing CI relationship, incomplete CMDB export or unknown service |
| Documented but unpublished | Internal, planned, obsolete or differently deployed operation |
| Published but unobserved | Rare workflow, dormant route or incomplete telemetry |
| Owned but protection unverified | Matching precedence, bypass path, policy scope or enforcement mode |
| Generated route absent from specification | Excluded metadata, dynamic route or generator limitation |

Use the established CMDB statuses. No match in one export requires scope and owner review before confirmed-unknown classification. Keep endpoint IDs stable and preserve ambiguity.

## Role of the LLM

Use deterministic parsers for contract extraction, field validation, exact matching and duplicate detection. Use the agent to map unfamiliar submission formats, explain discrepancies, propose CMDB candidates, extract legacy evidence and draft review questions. Record inferred fields and require evidence for publication and enforcement claims.

The [API Documenter](../agents/copilot/README.md) supports contract reconstruction. The [Application Protection Planner](../agents/protection/README.md) supports mixed-interface inventories, CMDB reconciliation and control planning. Automated ingestion and reconciliation integrations remain future implementation work.

## Maintain accuracy

Publish a versioned endpoint/specification export with each release. Compare additions, changes and removals with the previous approved submission. Reconcile periodically with actual deployed configuration and traffic to identify changes outside the release process.

Owner-review removals and dormant records before retirement. Refresh evidence after changes to DNS, gateways, WAF policy, origins or routing.

Measure coverage against a stated scope, such as known public hostnames, gateway properties or applications. Track owner coverage, stale evidence, unresolved discrepancies and verified protection coverage. Report the denominator and its limitations alongside percentages.
