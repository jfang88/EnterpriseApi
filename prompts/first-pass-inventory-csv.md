# First-pass inventory CSV agent prompt

Supply this task prompt with the workbook and approved source/configuration exports.

```text
Populate only the Inventory tab using the supplied evidence. Use one row per application, environment, listener base URL, endpoint path and method. Repeat shared values so each row is standalone. Include server-rendered pages, forms, APIs, static and system/monitoring interfaces. Do not infer missing methods, schemas, authentication or reachability. Use Unknown and explain gaps. Treat intended exposure as proposed until an owner confirms it. Record source references if available. Do not generate OpenAPI, run tests or configure protections in this pass. Return the workbook and a short list of unresolved questions. If spreadsheet editing is unavailable, return CSV with the exact Inventory headers.

Use exactly one Authentication dropdown value per endpoint: Unknown; None / anonymous; SSO + session cookie; OAuth 2.0 bearer token; Other bearer token; API key; mTLS / client certificate; Basic authentication; Multiple methods; Other. Use Unknown when evidence is absent or conflicting; never guess None / anonymous. Copy the application default only when evidence shows it applies to that endpoint. For Multiple methods, list mechanisms and whether AND (all required), OR (alternatives), or unknown in Notes / gaps. Use Other for a known unlisted mechanism and explain it. JWT alone does not establish OAuth; use Other bearer token only when bearer-token authentication is evidenced. Keep roles/scopes, network restrictions and exposure separate. Do not put secrets in the workbook.

For this task return UTF-8 CSV even if workbook editing is available. Use these exact headers in this order:
"System ID (CMDB)","System name","Owner / team","Environment","Should be accessible from","Exposure decision","System endpoint review","Notes / gaps","Listener base URL","Endpoint path","HTTP method","Purpose / description","Authentication","Interface type","Language / runtime","Framework / platform","Submission package link","Row ID","Spec / source reference","Record type"

Use the workbook source labels: prioritise manual identity/ownership/exposure fields; extract the blue fields from supplied OpenAPI where supported. Resolve server and security overrides. Missing evidence remains Unknown. Preserve reviewed manual values and flag conflicts. No automatic import is implemented by the workbook itself.

Quote CSV fields containing commas, quotes or newlines. Repeat shared values on every row. Preserve CMDB IDs as text, including leading zeros. Use a unique PENDING-team-number if the system is not registered. Use the CMDB display name where known. Set Record type to Actual and exclude synthetic examples. Do not invent package links or source references. Report unresolved questions separately.
```

CSV does not preserve dropdowns or column types. Import System ID as text and map columns to the Inventory table. Check formula-like input before spreadsheet import.
