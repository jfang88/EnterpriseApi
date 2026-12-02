# Enterprise API documentation

A starter framework for discovering older APIs, reconstructing OpenAPI definitions, publishing internal documentation, and progressively validating API constraints for F5 and Akamai.

## Start here

1. [Discovery and validation workflow](docs/discovery-workflow.md)
2. [Open-source tools and internal portal plan](docs/tools-and-portal.md)
3. [LLM reconstruction prompt](prompts/reconstruct-api.md)
4. [API documentation template](templates/api-record.md)
5. [F5 and Akamai enforcement plan](docs/waf-enforcement.md)
6. [Microsoft 365 Copilot API agent](agents/copilot/README.md)
7. [Application protection agent](agents/protection/README.md)
8. [Mixed and server-rendered application protection](docs/application-protection.md)
9. [Internet endpoint inventory and CMDB reconciliation](docs/endpoint-inventory.md)
10. [Team submissions and inventory accuracy](docs/team-submissions-and-accuracy.md)

## Pilot

Choose one API with an available owner, source code and a test environment. Inventory its operations, draft the contract, record evidence, review with the owner, test representative workflows, and publish the reviewed documentation internally. Evaluate WAF constraints operation by operation after verification.

## Project status

This repository contains guidance and templates. An internal portal, API inventory, deployment pipeline and WAF integrations remain to be implemented.

Documentation can progress through draft, owner-reviewed and tested states. WAF enforcement approval is recorded separately for each operation, platform and environment.

## Information handling

Use synthetic examples in this repository. Store real internal API definitions, hostnames, source extracts and operational evidence in an organisation-approved private location. Remove credentials, tokens and sensitive payload values before processing captures with an LLM or publishing examples.

## Suggested next implementation tasks

- Select the pilot API and record its owner, runtime and deployed revision.
- Populate the API record and extract the initial definition.
- Add Spectral validation to the selected specification workflow.
- Publish reviewed definitions through an internal Scalar reference site.
- Evaluate Backstage when catalogue ownership, search and dependencies justify it.
- Validate platform-specific imports and alert behaviour before WAF enforcement.

Tool and vendor references are linked in the supporting documents. Check compatibility against installed versions and licensed features.
