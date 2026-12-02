# Protecting mixed and server-rendered applications

## Inventory the actual interfaces

Capture routes, forms, APIs, static assets, uploads, downloads, authentication callbacks, WebSockets and administrative endpoints. Record external and internal paths, rewrites, authentication, owners and deployment environment.

| Interface | Evidence | Controls to assess |
|---|---|---|
| Static assets | Asset manifests, delivery configuration, response headers | Expected methods, managed WAF protection, controlled caching and deployment integrity |
| Dynamic HTML/forms | Routes, controllers, templates, form handlers | Input validation, output encoding, session/CSRF protection, WAF rules and cache treatment |
| APIs | Routes, models, validators, tests and OpenAPI | Authentication/authorisation, verified schemas, size/rate limits |
| Login/recovery | Identity configuration and full journeys | Session lifecycle, credential-abuse controls and account recovery |
| Upload/download | Handlers and storage permissions | Object access checks, size/type handling, quarantine/scanning where applicable |
| WebSocket/streaming | Upgrade routes, message handlers and proxy settings | Authentication, origins, message checks and connection/reconnect behaviour |
| Browser scripts | Templates, script manifests and network captures | CSP, dependency integrity and browser-side monitoring |
| Server dependencies | Service calls, deployment configuration and traces | Service identity, least privilege, egress restrictions and SSRF controls |

## Server-rendered applications

Server rendering still exposes HTTP routes. Read framework routes, controllers, views/templates, form action/method/enctype, request validators, session middleware and access checks. For legacy ASP.NET WebForms or similar frameworks, include postback dispatch, event parameters, ViewState handling and generated routes. Distinguish internal helper methods from reachable handlers.

Document each user journey from page GET through form submission, validation, session checks, service calls and HTML/redirect/error response. Capture role and object ownership checks, transaction state, cookies and CSRF mechanisms. Link to database and service dependencies using internal IDs.

OpenAPI can express HTTP operations returning text/html, form-urlencoded and multipart input, cookies and redirects. Human-readable Markdown describes session lifecycle, rendering, multi-step workflow and business rules. A single dispatch URL needs one operation per HTTP method with documented action variants.

If source is unavailable, use manual owner walkthroughs, controlled browser HAR captures, route exports and access logs. Label coverage limits. A browser journey reveals only the exercised behaviour and cannot establish complete server-side validation.

## Layer ownership

Akamai protects the configured public entry points and supplies applicable delivery and edge controls. F5 protects configured origin/internal paths. Application controls enforce session, CSRF, object and workflow permissions. Server and network controls address patching, service identity, data access and egress.

Verify public origin restrictions and authentication, trusted proxy headers, TLS paths, cache behaviour and client-IP handling. Record internal and partner routes separately. An edge cache hit may avoid origin inspection. Personalised content needs explicit cache design and testing.

Use baseline hostname coverage and route-specific policies with verified match precedence. Unknown routes need a deliberate documented default policy. Proposed strict constraints require evidence and false-positive testing.

## Rollout and verification

Start with one application and its supported journeys. Compare declared configuration with observed behaviour. Stage changes, review alert results, test supported clients and business cycles, then enable approved controls with rollback. Correlate Akamai/F5/application logs. Track exceptions with owners and expiry.

WAF capability depends on product and version. Verify WebSocket frame/message inspection separately from upgrade routing. Akamai documents response-inspection limitations on WebSocket-enabled matches. F5 documents WebSocket profiles. Validate exact deployment behaviour.

## References

- [Akamai policy and match target concepts](https://techdocs.akamai.com/application-security/reference/api-concepts)
- [Akamai Site Shield and origin authentication](https://techdocs.akamai.com/site-shield/docs/welcome-site-shield)
- [Akamai WebSocket limitations](https://techdocs.akamai.com/property-mgr/docs/websockets-support)
- [F5 WebSocket protection](https://techdocs.f5.com/en-us/bigip-17-5-0/big-ip-asm-implementations/securing-applications-that-use-websocket.html)
- [OWASP session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP SSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
