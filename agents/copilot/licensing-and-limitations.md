# Licensing, capabilities and limitations

Documentation checked on 2 December 2026. Confirm assigned service plans, tenant policy and selected features with the Microsoft 365 administrator before rollout.

## Feasibility with E5

Microsoft 365 E5 and Office 365 E5 are eligible prerequisite subscriptions for the paid Microsoft Copilot offering. Copilot Chat is available with eligible subscriptions. E5 alone does not establish that the paid Copilot add-on has been assigned.

A basic instruction-based agent is feasible through Copilot Chat and Agent Builder where enabled. The pilot relies on user-supplied excerpts and file generation. Shared tenant knowledge and additional tools have separate access and billing considerations.

| Requirement | Pilot approach | Additional dependency or limitation |
|---|---|---|
| Reason over source/config excerpts | Paste bounded extracts into the conversation | Input coverage and model context limit completeness |
| Reuse agent instructions | Agent Builder | Tenant authoring and publishing controls apply |
| Generate .md and .yaml files | Code interpreter file creation | Verify file creation in the tenant; use full code blocks if unavailable |
| Read an entire private Git repository | Supply a curated evidence bundle initially | Automatic access requires a configured connector/tool; a URL alone grants no access |
| Retrieve shared SharePoint/OneDrive knowledge | Optional configured knowledge sources | Microsoft 365 Copilot entitlement or metered usage, plus source permissions |
| Attach permanent embedded knowledge | Optional Agent Builder feature | Supported file types, access behaviour and licensing differ from conversation attachments |
| Compile or execute legacy application code | External build/test environment | Sandbox file generation does not provide the application's runtime or dependencies |
| Validate an OpenAPI definition | External pinned validator in developer workstation or CI | Copilot sandbox parser/package availability varies |
| Call private APIs and run contract tests | Authorised test runner in a suitable network | Needs credentials, network reachability and controlled test data |
| Commit outputs or open a pull request | Manual save and review initially | Automated action requires configured integration and permissions |
| Deploy F5/Akamai policies | Separate controlled deployment workflow | Vendor tools, compatible versions, licences and enforcement testing required |

Microsoft documents instruction/public-data agents as included in Copilot Chat. Shared tenant data access for basic users can require pay-as-you-go configuration. Paid Copilot licensing covers relevant agent use under its terms, while external services and some advanced scenarios can add costs. The exact entitlement of this tenant has not been inspected.

## File generation and evidence coverage

Code interpreter can generate downloadable files. Microsoft documents these as temporary session outputs. Save them into approved storage while available.

Conversation attachments, permanent embedded knowledge, SharePoint retrieval and repository tools are different input mechanisms. Their formats and limits differ. If a source extension is rejected, paste selected excerpts or export them into a supported text-bearing format with original filenames and revision markers. Verify content read before claiming coverage.

Retrieval may supply excerpts. Maintain an explicit input inventory and unresolved-reference list, then process one route group at a time. Owner review and runtime checks remain necessary for generated contracts.

## Optional automation architecture

A future Copilot Studio implementation can orchestrate four narrowly scoped tools:

1. Read repository evidence at an explicit commit and return files with truncation indicators.
2. Validate the generated spec with a pinned OpenAPI validator and return structured diagnostics.
3. Store a versioned draft in the approved internal destination.
4. Open a review pull request against an explicit branch.

Those tools require implementation, authentication, appropriate connector permissions and network access. Add mutation actions only after a user requests publication. Keep runtime contract tests on an authorised test runner. Capture tool results so the agent can report checks accurately.

## Microsoft references

- [Copilot licence options](https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options)
- [Manage agents in Copilot Chat](https://learn.microsoft.com/en-us/copilot/manage/manage-agents-copilot-chat)
- [Build with Agent Builder](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-build-agents)
- [Code interpreter and generated files](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/code-interpreter)
- [Knowledge capabilities and licensing](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/knowledge-sources)
- [Cost considerations](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/cost-considerations)
