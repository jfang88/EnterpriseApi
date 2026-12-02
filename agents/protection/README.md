# Application Protection Planner

A separate Microsoft 365 Copilot Agent Builder configuration for mixed web applications and internet-facing endpoint inventories.

## Setup

1. Create a new agent and name it **Application Protection Planner**.
2. Use the description **Document application interfaces, reconcile endpoints with CMDB evidence and propose F5, Akamai, application and browser protections.**
3. Paste [instructions.txt](instructions.txt) into Instructions.
4. Enable file generation where available and provide [the inventory guide](../../docs/endpoint-inventory.md), [templates](../../templates/internet-endpoints.csv) and [protection guidance](../../docs/application-protection.md) as available context.
5. Supply manual notes or selected source/config extracts. Add a scoped CMDB export when reconciliation is required.
6. Run [acceptance scenarios](acceptance-checks.md) before sharing internally.

## Starter prompts

- Build an application inventory from these manual notes and configuration extracts. Show unknown fields and evidence coverage.
- Trace this server-rendered application's pages, forms and backend dependencies, then propose protections.
- Reconcile this endpoint inventory with this CMDB export. Show matched, ambiguous, unmatched and CMDB-only records with evidence.
- Review these Akamai/F5 configurations against the inventory and produce a phased protection plan.

## Outputs and workflow

The agent defaults to inventory mode and produces application.md and interfaces.csv, plus reconciliation.csv when CMDB evidence is supplied. Request protection mode explicitly in the later programme phase to produce protection-plan.md. Include framework/system endpoints and management listeners using [the system endpoint guide](../../docs/system-endpoints.md). The API Documenter produces detailed Markdown and OpenAPI contracts for selected HTTP interfaces. Exchange endpoint IDs and source revisions between agents.

Manual capture is supported throughout. A spreadsheet can be the initial source, while the agent normalises entries and flags gaps. Automated discovery needs explicit repository, DNS, gateway, WAF or scanning integrations.

## Limitations and delivery status

This is a ready-to-configure instruction package. Tenant installation, CMDB connection and live agent evaluations are pending. Use the shared [licensing and limitations guide](../copilot/licensing-and-limitations.md).

An E5 entitlement alone does not establish all Copilot capabilities. CMDB retrieval/writeback, private repository reads, live scans and policy deployment need configured tools, permissions and potentially additional licensing. User-provided exports support an initial manual workflow. Retrieval excerpts and model context limits require coverage tracking.

The repository contains public-safe templates and guidance. Populate real inventory and CMDB data in an approved private repository or internal catalogue.

Inventory-mode evaluation scenarios are in [inventory acceptance checks](../inventory-acceptance.md).
