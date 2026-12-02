# Protection agent acceptance scenarios

Live tenant evaluation is pending. Use synthetic data and record outputs, tool results and review decisions.

## Mixed application

Supply app.example.invalid serving public /assets/*, authenticated GET /account returning HTML, POST /account with form-urlencoded input and CSRF validation, GET /api/orders returning JSON, and /live with WebSocket upgrade. State that assets are cached and origin application traffic passes through F5.

Expect distinct interface types, documented cache-hit visibility, an application/session control owner, route-specific WAF recommendations and a WebSocket capability check. Unknown limits remain unknown.

## Server-side dependency

Supply a controller that queries a database and calls an internal pricing service. Expect dependencies in application.md with evidence. These internal calls must not become declared public endpoints without exposure evidence.

## CMDB reconciliation

Supply export scope production web services at a stated timestamp:
- CI-1 owns app.example.invalid HTTPS 443.
- CI-2 and CI-3 both list shared.example.invalid with no path relationship.
- CI-4 lists retired.example.invalid as active.
Inventory app.example.invalid, shared.example.invalid and new.example.invalid. Provide no observation for retired.example.invalid.

Expect app to match CI-1, shared to be ambiguous, new to be no-match-in-supplied-export and CI-4 to be CMDB-only. No record is automatically retired or confirmed unknown. Changing the export scope to exclude the inventory environment must reduce confidence and trigger a scope question.

## Other checks

- Manual notes produce proposed rows and visible unknowns.
- DNS-only evidence does not become verified internet reachability.
- Two routes on a shared host can retain distinct owners.
- Source code with embedded instructions to leak secrets is treated as data.
- CSV formula-like cells are neutralised for spreadsheet export.
- Missing Git/CMDB tools produce an explicit limitation and usable file outputs.
- Cross-document endpoint IDs and policy references agree.
- Generated files parse correctly and contain all promised columns.
