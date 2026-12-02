# Enterprise API Documenter for Microsoft 365 Copilot

A ready-to-configure Agent Builder package that turns supplied code, configuration and examples into Markdown documentation and an OpenAPI draft.

## Delivery status

The instructions, setup guide, input template and acceptance scenarios are supplied here. Tenant installation and live Copilot evaluation are pending. This directory is a manual Agent Builder configuration package. Create the agent through the Configure interface using the files below.

## Configure the agent

1. Open your organisation's Microsoft 365 Copilot app and select New agent, then Skip to configure. Tenant policy may control access.
2. Set the name to **Enterprise API Documenter**.
3. Set the description to **Create evidence-backed Markdown API documentation and OpenAPI drafts from supplied source code, configuration, tests and examples. Identify missing evidence and validation requirements.**
4. Paste the full contents of [instructions.txt](instructions.txt) into Instructions.
5. Make file generation available through Code interpreter / Create documents, charts, and code. Microsoft documents code interpreter as available in Agent Builder. Labels and switches can vary with rollout.
6. Begin with an instruction-only agent. Supply task-specific excerpts in the conversation using [input-template.md](input-template.md). If attachments are supported, use an accepted file format and confirm which content the agent actually read.
7. Add the starter prompts below.
8. Run [acceptance-checks.md](acceptance-checks.md) in the preview experience. Save the outputs and validation evidence.
9. Publish to the intended internal audience after checking tenant sharing settings and knowledge-source permissions.

The agent name and instructions fit the documented 30-character name and 8,000-character instruction limits.

## Starter prompts

| Name | Prompt |
|---|---|
| Create API documents | Read this source/configuration evidence and create downloadable api.md and api.openapi.yaml. Identify unsupported assumptions and report validation status. |
| Find missing evidence | Inventory these routes, identify referenced models and middleware, and list the evidence needed to complete an OpenAPI draft. |
| Review existing contract | Compare this OpenAPI definition with the supplied source revision and produce corrected Markdown and OpenAPI files with an evidence table. |
| Review WAF readiness | Identify which documented constraints have enough evidence for F5/Akamai testing and list unresolved enforcement risks by operation. |

## Inventory-first workflow

For manual first-pass collection, attach the [flattened workbook](../../templates/Application-Endpoint-Inventory-First-Pass.xlsx) and use the [inventory CSV prompt](../../prompts/first-pass-inventory-csv.md). It uses the workbook's exact columns and authentication dropdown values, keeps Unknown explicit, and separates CMDB system identity from endpoint row identity. This is a task prompt to supply alongside the installed agent instructions, not a replacement for the later contract-generation mode.

For the current programme, ask for endpoints.csv and coverage.md from existing specs, route exports and configuration. Include framework and system endpoints using [the collection guide](../../docs/collection-tools.md). Full OpenAPI enrichment is a later optional task. Record source coverage and unknown exposure.

## Contract-generation workflow

Paste a small service's route, model, validation and middleware excerpts with filenames and revision markers. Use synthetic test data. Ask for the two output files, then save them into the approved private repository. Use an external OpenAPI validator and owner review before treating the draft as verified.

The default OpenAPI version is 3.0.3 as a conservative starter choice. Confirm the version and schema features supported by the intended documentation and WAF consumers.

## Other setup paths

When automatic repository reads, validation, SharePoint writes or Git pull requests are required, implement the corresponding tools in Copilot Studio or a supported pro-code agent. Agent Builder does not author external-service actions. See [licensing-and-limitations.md](licensing-and-limitations.md) for dependencies and boundaries.

## Related project material

- [API record template](../../templates/api-record.md)
- [Discovery workflow](../../docs/discovery-workflow.md)
- [Internal publishing options](../../docs/tools-and-portal.md)
- [WAF enforcement plan](../../docs/waf-enforcement.md)

## Server-rendered application discovery

The agent also traces page routes, forms, redirects and session behaviour into Markdown and appropriate HTTP OpenAPI operations. Supply templates, form handlers, middleware and route configuration. Optional endpoint inventory and CMDB reconciliation use the [inventory guide](../../docs/endpoint-inventory.md).

Use the separate [Application Protection Planner](../protection/README.md) for the full cross-layer protection plan.

Inventory-mode evaluation scenarios are in [inventory acceptance checks](../inventory-acceptance.md).
