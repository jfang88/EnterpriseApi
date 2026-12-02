# Inventory programme and delivery phases

## Goal and scope

Establish an evidence-backed inventory of internet-facing HTTP/HTTPS interfaces so security testing and protection planning cover the known estate and actively investigate previously unknown exposure.

Include web pages, forms, APIs, static delivery, WebSocket upgrades, callbacks, uploads, monitoring, diagnostics and management interfaces. Capture adjacent non-HTTP exposures for referral to the appropriate network assessment. Record production, staging, test, disaster-recovery and abandoned deployment candidates.

Define scope using domains, cloud accounts/subscriptions, public address ranges, CDN properties, tenants and third-party service ownership. CMDB is one reconciliation source. Include discovered candidates that have no CMDB entry.

## Phase 1 — collect the inventory evidence

Run these workstreams together.

| Workstream | Owner | Evidence and output |
|---|---|---|
| Team submissions | Application teams | Existing specs, collections, all-route exports, forms and dependency notes with revision/owner |
| Published infrastructure | Platform/network/CDN teams | DNS, CDN properties, WAF host coverage, gateway routes, load-balancer listeners, ingress, public services and origins |
| System interfaces | Framework/platform owners | Management listeners, monitoring, health, metrics, admin/diagnostic endpoints and exposure settings |
| External observations | Authorised discovery/security team | Candidate DNS/TLS hosts and scoped HTTP/listener observations, with time and vantage |
| Ownership records | CMDB/service owners | Dated service/CI export with filters and relationships |

Begin with existing exports. Use the [collection tools guide](collection-tools.md) to fill gaps. Run code generation locally within team environments. An LLM can consolidate submissions and flag uncertainty.

Minimum viable records include stable ID, host, scheme/port, environment, path/method when known, interface category, owner or unassigned status, source/date, intended exposure and observed exposure or unknown. Keep host/listener records when paths are incomplete. Unknown methods are recorded as unknown rather than interpreted as allowed ANY.

Complete schemas, penetration tests and new WAF rules are later deliverables. Record any existing policy references when readily available.

Phase 1 acceptance means scoped source lists are recorded, each team/platform has supplied evidence or an explicit gap, and all candidate records retain provenance.

## Phase 2 — reconcile and validate

Normalise records, preserve originals, resolve aliases/rewrites and compare documented, implemented, published and observed interfaces. Reconcile CMDB relationships and assign owners to unresolved records.

Confirm exposure with approved external observations and relevant configuration. Record vantage, timestamp, response evidence, redirects, authentication challenge and IPv4/IPv6 coverage. A 401/403 can still indicate a reachable protected interface. A 404 or generic 200 alone cannot establish absence or a real application route. Distinguish WAF-generated responses from origin evidence.

Investigate differences and capture management ports independently. Mark discovered candidates, confirmed public interfaces, intentionally internal interfaces and unresolved exposure explicitly. Keep potentially exposed internal services visible until resolved.

Phase 2 acceptance is a reviewed snapshot with source scope, owner dispositions, confidence, last verified date and an actionable discrepancy backlog. Partial inventories can support bounded testing. Each release of test scope carries its known gaps.

## Phase 3 — prepare security testing

Produce a test handoff keyed by endpoint_id. Include:

- Exact approved hostnames, schemes, ports and paths, including non-default ports and host-header/SNI requirements.
- Environment, application/platform owner and approval reference.
- Authentication roles, credential-vault references, login and session-refresh procedures.
- API specifications, collections, sample inputs and browser journeys where available.
- Management-interface classification, safe discovery approach and operations that need explicit handling.
- Rate/concurrency limits, time window, exclusions, third-party boundaries and state-changing operations.
- Expected edge/origin path, test data and operational contact.
- Source inventory revision, prior findings and known coverage gaps.

Import supported OpenAPI definitions into tools such as ZAP, and supplement them with scoped browser crawling, manual journeys and system-endpoint checks. Schema imports and crawls can send requests, including potentially modifying ones. Review operation scope and test data first.

Track coverage per interface and role using planned, attempted, reached, tested, blocked, excluded and not-tested states with rationale. A scanner run alone does not establish endpoint coverage. Refer findings and newly discovered routes back into the inventory. Keep live scanning authorisation distinct from documentation preparation.

## Phase 4 — improve protection

Use verified interface and test evidence to plan application fixes, F5/Akamai policy, origin controls, authentication and operational exposure changes. Consult [application protection](application-protection.md) and [WAF enforcement](waf-enforcement.md). Record owner, change, test evidence and rollback.

## Phase 5 — maintain the inventory

Refresh on releases and DNS/gateway/listener changes and at an agreed discovery interval. Compare new evidence with the last reviewed snapshot. Track newly exposed hosts/ports, framework endpoints, ownership drift and stale observations. Review retirement with owners and verify removal.

Report source coverage and denominators, unresolved ownership, unmatched CMDB records, evidence age and testing coverage. Describe blind spots such as excluded accounts, unknown domains, authentication-only routes and third-party restrictions. Continuous reconciliation supports confidence in completeness within the stated scope.

## References

- [ZAP OpenAPI support](https://www.zaproxy.org/docs/desktop/addons/openapi-support/)
- [ZAP Client Spider](https://www.zaproxy.org/docs/desktop/addons/client-side-integration/spider/)
