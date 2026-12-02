# First-pass inventory — simplified submission

Complete only the **Inventory** tab in Application-Endpoint-Inventory-First-Pass.xlsx. Evidence and test planning are deferred. Submit existing specifications when available; OpenAPI Guide explains how to generate missing ones. The earlier detailed collection guide remains a later-phase reference. Its separate Applications, Listeners and Endpoints entry instructions are superseded by this flattened layout.

## One row per operation

Each row combines application + environment + listener base URL + endpoint path + HTTP method. Repeat the application and listener details on every row. Copy an existing row to reduce typing, then change whatever differs. Do not merge cells or leave repeated values blank, because filtering and consolidation need complete rows.

A listener is a network entry point such as https://shop.example.com or http://monitor.example.com:8081. An endpoint is a route and operation beneath it, such as GET /orders/{id}. One listener serves many endpoints. The same operation deployed on another listener or environment gets another row.

Include a mount prefix in the base URL only once. For base URL https://shop.example.com/api and path /orders, the target is https://shop.example.com/api/orders. Keep template parameters unresolved until testing data is supplied.

## What to fill now

Amber B:I contains priority manual fields: CMDB system ID/name, owner, environment, intended exposure, decision status, system review and notes. Blue J:N contains OpenAPI-capable fields: listener URL, path, method, description and authentication. Row 5 flags where review or optional source content is required. Purple O is interface classification, which requires interpretation. Amber P:R contains runtime, platform and submission link. Grey S:U contains row ID, source reference and record type.

The colours indicate potential sources, not completed automation or verified facts. No importer is built into this workbook. If a specification is unavailable or incomplete, fill the blue fields manually or use Unknown. System name/contact hints from a spec do not replace confirmed CMDB identity and ownership. Preserve manual decisions on re-import and flag conflicts.

Include APIs, pages/forms, static content, callbacks, WebSockets, health/readiness, metrics, administration, diagnostics and documentation interfaces. Include shared platform, proxy and sidecar interfaces even where they are not created by application code. Create another row for a separate management port or hostname.

## Exposure

“Should be accessible from” is intended exposure, not an assertion that someone tested reachability. Choose Public internet, Restricted external, Internal network, Management network, Disabled or Unknown. Record Proposed, Owner confirmed or Unknown in Exposure decision. A login-protected internet interface remains externally exposed.

## Later phases

1. Central team deduplicates rows, checks repeated application/listener facts for conflicts, assigns stable Row IDs and reconciles CMDB records.
2. Evidence.record_id and ReviewTests.record_id refer to the Inventory Row ID. Multiple observations or tests can refer to one row. Shared evidence can be referenced from several records.
3. Collect detailed schemas and generate/review OpenAPI where appropriate. The inventory does not require an OpenAPI contract to be useful.
4. Confirm scope, authorization, exact targets, roles, safe input data and limits before launching testing tools.
5. Plan protections using the verified inventory and testing results.

The template does not automatically deduplicate, reconcile CMDB, generate specifications or run scans. Keep populated files in approved private storage and omit secrets.

## Optional agent prompt

Populate only the Inventory tab using the supplied evidence. Use one row per application, environment, listener base URL, endpoint path and method. Repeat shared values so each row is standalone. Include server-rendered pages, forms, APIs, static and system/monitoring interfaces. Do not infer missing methods, schemas, authentication or reachability. Use Unknown and explain gaps. Treat intended exposure as proposed until an owner confirms it. Record source references if available. Do not generate OpenAPI, run tests or configure protections in this pass. Return the workbook and a short list of unresolved questions. If spreadsheet editing is unavailable, return CSV with the exact Inventory headers.

Use exactly one Authentication dropdown value per endpoint: Unknown; None / anonymous; SSO + session cookie; OAuth 2.0 bearer token; Other bearer token; API key; mTLS / client certificate; Basic authentication; Multiple methods; Other. Use Unknown when evidence is absent or conflicting; never guess None / anonymous. Copy the application default only when evidence shows it applies to that endpoint. For Multiple methods, list mechanisms and whether AND (all required), OR (alternatives), or unknown in Notes / gaps. Use Other for a known unlisted mechanism and explain it. JWT alone does not establish OAuth; use Other bearer token only when bearer-token authentication is evidenced. Keep roles/scopes, network restrictions and exposure separate. Do not put secrets in the workbook.


## System identity, examples and submission

Use System ID (CMDB) and System name at the front of every row. Preserve the ID as text. If not registered, use a unique PENDING-team-number and resolve it centrally. Inventory rows 7–27 are synthetic examples. Remove them or filter Record type = Example before consolidation or testing. Set real records to Actual.

Use the Submission tab for SharePoint handoff. Prefer SYSTEM_ID_YYYYMMDD_v1.zip under Submissions/SYSTEM_ID/. Paste the exact archive link into Submission package link and the relative contract filename into Spec / source reference. Include manifest.json, README.md, specs and coverage-and-gaps.md. Keep separate contracts per service/version/listener where needed. The manifest maps each contract to inventory Row IDs, environment, listener and generation/validation details.

The workbook OpenAPI Guide contains methods, sample commands/code, prerequisites, omissions and review steps. The companion EXAMPLE-SYS-001_20261202_v1.zip is illustrative only and must not be submitted as a real system or used as scan input. No SharePoint upload has been performed.


## Authentication dropdown

Unknown is explicitly acceptable for the first pass. Choose one of the following values.

- Unknown
- None / anonymous
- SSO + session cookie
- OAuth 2.0 bearer token
- Other bearer token
- API key
- mTLS / client certificate
- Basic authentication
- Multiple methods
- Other

For multiple mechanisms, put the details and AND/OR relationship in Notes / gaps. Select Other for a known unlisted mechanism, then name it in the notes. Do not treat missing evidence as anonymous access. Extend the dropdown validation when adding rows beyond the template.


## Clone common endpoint combinations

START.HERE is the first tab and opens by default. Inventory rows 7–27 show synthetic combinations including pages/forms, static files, OAuth APIs, API keys, callbacks with HMAC, mTLS services, combined authentication, legacy admin, WebSocket, GraphQL, SOAP, health/metrics and disabled diagnostics. Clone matching rows, replace system identity, ownership, environment, listener, path, auth and intended exposure. Assign a real unique Row ID, clear example spec/package references and set Record type to Actual. Delete unused examples. Examples are not recommended exposure policies or proof of reachability. Unknown remains valid. The sample ZIP covers only its two original example operations.
