# Internet-facing web interface inventory

**First-pass template version: 1.0.0** · **Released: 2026-12-02**

The matching version appears at the top of the workbook’s **START.HERE** tab. This is the first numbered baseline of the current workbook and accompanying guidance, including the 21 examples, authentication dropdowns, manual/OpenAPI field labels, CSV prompt and non-AI JSON/YAML generation steps. It is separate from application, API specification and submission versions.

For future template releases, update the workbook version/date and this README together. Use patch versions for corrections, minor versions for compatible additions, and major versions for breaking inventory-column or submission-format changes.

Build a maintained inventory of internet-facing web interfaces, including application pages, APIs, framework endpoints and infrastructure management interfaces. Use that inventory to scope security testing and later protection improvements.

## Delivery order

| Phase | Outcome | Main guide |
|---|---|---|
| 1. Establish scope and collect evidence | Candidate hosts, listeners and routes from teams and platform owners | [Inventory programme](docs/inventory-programme.md) |
| 2. Reconcile and validate exposure | Owned records, CMDB matches, discrepancies and evidence of reachability | [Inventory and reconciliation](docs/endpoint-inventory.md) |
| 3. Prepare and run security testing | Reviewed target sets, authenticated journeys and tracked coverage | [Testing handoff](docs/inventory-programme.md#phase-3--prepare-security-testing) |
| 4. Plan and improve protection | Route-specific application, F5 and Akamai controls | [Application protection](docs/application-protection.md) |
| 5. Maintain coverage | Release diffs, periodic discovery and retesting | [Inventory programme](docs/inventory-programme.md) |

The immediate deliverable is an inventory with evidence and visible gaps. Detailed schemas and protection design can follow. Existing protections remain part of operational evidence. Urgent exposures discovered during inventory go through the normal incident/remediation process.

## Start the inventory

For the first team submission, use the **flattened workbook**. Each row combines the CMDB system ID/name, listener and endpoint. Unknown authentication and incomplete route discovery are valid first-pass entries.

- [First-pass workbook with synthetic examples](templates/Application-Endpoint-Inventory-First-Pass.xlsx)
- [First-pass instructions and optional agent prompt](docs/first-pass-instructions.md)
- [Generate OpenAPI JSON/YAML without AI — exact steps](docs/generate-openapi-first-pass.md)
- [Standalone agent prompt for inventory CSV](prompts/first-pass-inventory-csv.md)
- [Matching blank CSV header](templates/first-pass-inventory.csv)
- [Synthetic system submission ZIP](examples/EXAMPLE-SYS-001_20261202_v1.zip) and [readable package files](examples/EXAMPLE-SYS-001/)

The workbook includes OpenAPI generation examples, limitations and SharePoint submission guidance. Fill the inventory first, submit existing contracts when available, and generate missing contracts later. Evidence and test-planning tabs remain optional at this stage. Exclude rows marked **Example** from real inventory and scanner inputs.

Use `SYSTEM_ID_YYYYMMDD_v1.zip` for each submission and paste its private SharePoint link into the inventory. Include a manifest mapping specifications to inventory row IDs, listeners and environments. These are handoff templates; no SharePoint site, tenant agent or scanner is deployed by this repository.

1. Agree domains, cloud accounts, address ranges, environments, tenants and third-party ownership boundaries.
2. Collect team submissions and infrastructure publication exports.
3. Include system/management listeners and endpoints explicitly.
4. Reconcile sources and CMDB records, then validate public exposure within authorised scope.
5. Publish the reviewed inventory and unresolved gaps for test planning.

- [Programme phases and acceptance criteria](docs/inventory-programme.md)
- [Practical collection tools for teams](docs/collection-tools.md)
- [Framework and system endpoint coverage](docs/system-endpoints.md)
- [Team submissions and accuracy](docs/team-submissions-and-accuracy.md)
- [Team submission form](templates/team-submission.md)
- [Endpoint CSV](templates/internet-endpoints.csv)
- [CMDB reconciliation CSV](templates/cmdb-reconciliation.csv)

## Agent-assisted work

Both agents support inventory mode. Manual notes and deterministic exports are valid inputs.

- [API Documenter](agents/copilot/README.md) extracts HTTP interfaces and can later enrich OpenAPI contracts.
- [Application Protection Planner](agents/protection/README.md) consolidates mixed interfaces and CMDB evidence in inventory mode. Protection mode is used in phase 4.

Agent instructions and evaluation scenarios are supplied. Tenant installation, live evaluation and automated discovery integrations remain pending.

## Later reference material

- [Detailed collection and contract instructions](docs/detailed-collection-instructions.md)
- [Original normalized workbook](templates/reference/Application-Endpoint-Inventory.xlsx) — optional later-stage reference; teams should start with the flattened workbook above.

- [API discovery and contract validation](docs/discovery-workflow.md)
- [Open-source documentation tools and portal options](docs/tools-and-portal.md)
- [LLM reconstruction prompt](prompts/reconstruct-api.md)
- [API record template](templates/api-record.md)
- [F5 and Akamai enforcement](docs/waf-enforcement.md)

## Information handling

This repository contains public-safe guidance and blank templates. Store real endpoints, origins, CMDB exports and security findings in approved private storage. Preserve evidence references and source revisions while removing secrets and sensitive payload examples.
