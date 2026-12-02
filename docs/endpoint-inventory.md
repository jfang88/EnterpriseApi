# Internet-facing endpoint repository and CMDB reconciliation

## Programme priority

Follow [the inventory programme](inventory-programme.md). Current work collects and reconciles endpoints, including [system interfaces](system-endpoints.md). Capture existing protection metadata when available and use unknown for gaps. Protection design and security testing follow reviewed scope. Include listener-level records even when route details are incomplete.

## Purpose and storage

Build a versioned inventory of intended and observed internet-facing services, then reconcile it with CMDB records. Support manual capture first and agent-assisted extraction from supplied evidence. Store real inventory, origins, CMDB exports and findings in approved private storage.

Use [internet-endpoints.csv](../templates/internet-endpoints.csv) for an initial spreadsheet, and [cmdb-reconciliation.csv](../templates/cmdb-reconciliation.csv) for results. The header-only templates contain no actual assets. Unknown values should be explicit and accompanied by a follow-up action.

## Record identity

Use a stable endpoint_id independent of IP changes. For HTTP, distinguish environment, scheme, hostname, port, path template and method. Each method gets its own row when controls differ. Retain aliases and rewrites as relationships. Record shared applications behind one hostname without assuming common ownership.

For non-HTTP internet services, use protocol, hostname/address, port and service identity with path/method set to not-applicable. Standard HTTP WAF controls require an applicable HTTP path; identify network/protocol controls for other services.

Maintain host/service-level records and route-level children as the estate grows. Avoid copying every TLS or DNS observation into every route indefinitely. Relate services to CMDB CIs, applications, origins, certificates, policies and dependencies by stable IDs. The flat CSV is an initial exchange format.

## Required initial fields

Start with endpoint_id, protocol, hostname, port, environment, path_template/method or explicit unknown, endpoint_category, origin_component, technical_owner/platform_owner or unassigned, evidence_ref, collection_time, intended_audience and observed_reachability. Other fields enrich the inventory as evidence arrives. WAF policy and full-schema fields can remain unknown during collection.

## What to capture

| Group | Fields and purpose |
|---|---|
| Identity and ownership | Stable ID, app/service ID, system, tenant, technical/business owner, support team, environment, purpose and criticality |
| Exposure and lifecycle | Intended audience, declared exposure, observed reachability, first/last seen, current lifecycle and planned retirement |
| Network and TLS | Scheme/protocol, host, aliases, port, IPv4/IPv6 evidence, DNS chain, TLS termination, certificate reference/issuer/expiry and renewal owner |
| HTTP contract | Path template, method, interface type, content types, auth/session mechanism, role/object requirements, schema/spec revision and redirects |
| Data and usage | Data classification, sensitivity, known consumers, usage evidence and scheduled/rare workflows |
| Delivery and origins | CDN/property reference, gateway/VIP/origin relationship, site/region, rewrites, dependencies and origin access/authentication controls |
| Protection | Akamai/F5 policy IDs and versions, match scope, actual mode, coverage evidence, rate/bot controls, cache treatment, exceptions and expiry |
| Operations | Health check, availability requirements, logging/SIEM reference, incident contact, owner review date and vulnerability/test evidence |
| Provenance and CMDB | Evidence reference, source revision, collector, collection date, declared/observed/inferred status, CI IDs, reconciliation status and reviewer |

Capture credentials as references to an approved secret store only. Avoid raw tokens, cookies, passwords and sensitive payloads. Exact origins and findings deserve restricted access.

## Team submissions

Accept existing OpenAPI/Swagger files, framework-generated definitions, Postman collections and manual route inventories. Use the [submission and accuracy workflow](team-submissions-and-accuracy.md) and [team submission template](../templates/team-submission.md) to retain provenance and compare documented, implemented, published, observed, owned and protected endpoints.

## Manual and agent-assisted capture

1. Ask owners to enter known endpoints and attach evidence references.
2. Provide the agent with bounded route/configuration extracts or exports. Preserve original source IDs, timestamps and environment.
3. Have it extract proposed rows, identify missing fields and distinguish facts from inference.
4. Review and approve changes in Git or the internal catalogue.
5. Reconcile against a dated CMDB export covering the relevant classes and environments.
6. Investigate discrepancies with owners and obtain authorised reachability evidence where needed.

Useful evidence includes DNS and certificate inventories, CDN/WAF/gateway configuration, load-balancer listeners, cloud public endpoints, deployment manifests, source routes, access logs and controlled scans. DNS/certificate presence or a configured route alone does not prove current public exposure. Absence from a short traffic capture does not prove an endpoint is unused.

## CMDB export contract

Request CI ID, class, application/service IDs, owner, environment, hostnames/aliases, service protocol/port, lifecycle, relationships and last update. Retain export time, filters, completeness and access scope. CIs may describe servers or services rather than routes, so document the level at which matching is possible.

## Matching rules

1. Prefer a verified explicit CI/service mapping with consistent environment.
2. Otherwise compare normalised hostname/alias, environment and service/protocol/port. Resolve path-specific service ownership using relationship evidence.
3. Treat shared IP/CDN addresses, naming similarity and wildcard hostnames as candidate evidence requiring review.
4. Permit one CI to support many endpoints and record multiple dependencies explicitly.

Lowercase DNS names and remove a terminal DNS dot. Normalise explicit/default ports for identity. Preserve path case, encoded-path semantics and routing-significant trailing slashes. Use route evidence to parameterise IDs. Keep original values beside normalised keys where transformation affects interpretation.

## Results and adjudication

| Status | Meaning | Follow-up |
|---|---|---|
| matched | Supplied evidence supports the endpoint-to-CI relationship | Record rule and reviewer |
| no-match-in-supplied-export | No supported match within this export's scope | Check scope, aliases and relationships with owner |
| ambiguous | Several plausible matches or conflicting identifiers | Resolve candidates using authoritative evidence |
| insufficient-evidence | Identity, environment or export scope is inadequate | Obtain missing information |
| CMDB-only | CMDB record has no corresponding supplied endpoint evidence | Check whether service is internal, inactive or missed |
| confirmed-unknown | Reviewer confirmed exposure and absence from the relevant authoritative records | Assign owner and investigate/onboard under normal process |

Record confidence as high/medium/low with a reason. Confidence does not replace adjudication. Preserve endpoint_id, candidate CI IDs, snapshot timestamp, rule, evidence, reviewer, date and resolution. Keep one row per candidate relationship if needed. Mark the winning relationship explicitly.

Never automatically delete an endpoint or retire a CI because it was absent from one observation. Route CMDB additions/corrections through owner review. A match with an active CI still requires verification of actual WAF coverage.

## Quality checks and reporting

Validate required identity fields, unique endpoint identities, valid CI references, environment agreement and duplicate aliases. Check every inventory row has a reconciliation result and every CMDB-only record retains its CI ID. Report scope and denominator with counts of matched, unmatched, ambiguous and unverified exposure. Track stale records and protection gaps separately.

CSV intended for spreadsheet use must neutralise formula-like cell prefixes and record the export convention. Keep original raw evidence in restricted storage. Reconcile on change and at an agreed review interval, retaining snapshots and approved corrections.

## Reference

OWASP recommends recording API hosts, environments, audience and versions and keeping inventory current. This design extends that approach to mixed web applications and other internet-facing services.

[OWASP API9 inventory management](https://api-security.owasp.org/editions/2023/en/0xa9-improper-inventory-management/)
