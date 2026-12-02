# Collection approaches and tools for teams

## Initial request

Send the [team submission form](../templates/team-submission.md) with existing artefacts. Ask for an endpoint list and deployment context first. Detailed schemas can follow.

| Team/source | Suggested approach | Submit | Known gap |
|---|---|---|---|
| Existing API documentation | Export OpenAPI/Swagger from the deployed build or maintained contract | Original spec, references, version and environment/base URL | May omit management and non-API routes |
| Spring Boot | springdoc-openapi plus registered-route and Actuator/configuration review | Spec, application routes, separate management routes/listeners | Actuator inclusion is configurable; inspect each relevant context |
| ASP.NET Core | NSwag/framework OpenAPI plus endpoint-routing metadata and middleware review | Spec, registered endpoints, MapHealthChecks and diagnostic/admin configuration | API Explorer-based output may omit middleware endpoints |
| Express-style Node.js | swagger-autogen plus router/middleware/configuration review | Generated spec and omitted routes | Dynamic registration and nonstandard patterns can need annotations |
| Flask | flask routes in the configured application environment | Route list, blueprint prefixes, host/static configuration | Runtime configuration and middleware may add behaviour |
| Laravel | php artisan route:list including relevant vendor routes | Complete route list with middleware/domain information | API-only filtering omits web/system routes |
| Postman users | Export collection and generate OpenAPI where available | Collection, examples and sanitised resolved variables | Collection completeness depends on maintained requests |
| Server-rendered/legacy teams | Framework route export plus forms/templates and owner walkthrough | Pages, forms, redirects, uploads and admin routes | Browser navigation can miss hidden or role-specific routes |
| DNS/CDN/gateway/load-balancer owners | Native console/API/IaC exports | Hostnames, aliases, listeners, routing and origins | Wildcards and rewrites need interpretation |
| Kubernetes/platform owners | Service, Ingress/Gateway and public load-balancer configuration review | Exposed services, listener ports, management/exporter/admin interfaces | Sidecars, NodePorts and external services may sit outside application routes |
| Security/discovery team | Approved DNS/TLS discovery, DNS resolution and scoped HTTP/port verification | Candidate assets and dated exposure evidence | DNS/TLS candidates can be stale; scope must include alternate ports and IPv6 |
| Browser-based applications | Controlled browser HAR or ZAP Client Spider/manual exploration | Observed URLs/methods and roles exercised | Unlinked, authenticated and operational paths can remain unseen |

Framework route commands can initialise application code. Teams should run them in a suitable controlled environment with the deployed configuration and record differences.

## System endpoints require their own pass

Read [system-endpoints.md](system-endpoints.md). Collect framework exposure configuration, listener configuration, middleware and platform interfaces. A successful OpenAPI generation command establishes no completeness guarantee for these classes.

For Spring Boot, collect configured management port/address/base path and enabled/exposed endpoint information. Use existing authorised mappings evidence where available. Keep diagnostic endpoints accessible through their intended management controls while collecting evidence.

## Central consolidation

Parse OpenAPI/collections using deterministic tooling, retain provenance and validate format. Compare endpoints against route, platform and external evidence. Use the LLM for column mapping, explanation, legacy extraction and unresolved questions. Persist original values and proposed corrections for review.

## Tool references

- [springdoc generation](https://springdoc.org/intro.html)
- [springdoc Actuator options](https://springdoc.org/modules.html)
- [NSwag generator](https://github.com/RicoSuter/NSwag/wiki/AspNetCoreOpenApiDocumentGenerator)
- [ASP.NET Core health checks](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks?view=aspnetcore-8.0)
- [swagger-autogen recognition](https://swagger-autogen.github.io/docs/getting-started/advanced-usage/)
- [Flask route mapping](https://flask.palletsprojects.com/en/stable/api/)
- [Flask route command](https://flask.palletsprojects.com/en/stable/changes/)
- [Laravel route listing](https://laravel.com/php/docs/12.x/routing)
- [Postman specification generation](https://learning.postman.com/docs/design-apis/collections/generate-specifications/)
- [ZAP Client Spider](https://www.zaproxy.org/docs/desktop/addons/client-side-integration/spider/)
