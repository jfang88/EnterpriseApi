# Framework, monitoring and management endpoints

## Inventory coverage

System interfaces can be registered by frameworks, middleware, web servers, libraries, sidecars or infrastructure. They may use a separate port or hostname and can have a platform owner independent of the business application.

| Category | Illustrative candidates to investigate | Evidence |
|---|---|---|
| Health/readiness/liveness | /health, /ready, /live, framework health routes | Middleware, runtime route and probe configuration |
| Metrics/exporters | /metrics, Prometheus-compatible exporters | Monitoring scrape targets, exporters and listeners |
| Framework management | Spring Boot Actuator, custom management paths | Framework settings, endpoint registration and management listener |
| Diagnostics | Mappings, environment, traces, logs, heap/thread diagnostics | Enabled features, access rules and deployed routes |
| Documentation | Swagger UI, OpenAPI JSON/YAML, API consoles | Documentation registration and gateway rules |
| Web server/runtime administration | Status pages and management consoles | Server modules, virtual hosts, listener configuration |
| Infrastructure dashboards | Proxy/ingress administration, monitoring dashboards | Platform services and public routing |
| Identity/callback interfaces | Login, SSO callbacks, logout and webhooks | Identity middleware and route configuration |

Paths are examples. Actual paths and availability depend on product, version and configuration. Assign a service/platform owner when no business application owns the interface.

## Spring Boot example

Spring Boot allows a management listener and configurable management base path. Endpoint availability, HTTP exposure and access controls must all be examined for the deployed version. A business API specification can omit management routes.

springdoc provides a show-actuator option and management-port integration, which require deliberate configuration. Inspect what was actually exported. Collect any existing authorised runtime mappings plus management port/address/base-path, endpoint exposure and security configuration.

Do not enable additional management exposure on an internet-facing production listener to generate documentation. Teams can export evidence through existing approved management access or reproduce configuration in a controlled environment.

## Other frameworks

ASP.NET Core health-check middleware can map health paths independently of business controllers. Inspect endpoint routing and middleware configuration alongside generated OpenAPI. Apply the same principle to framework/vendor routes, exporters and proxy administration across stacks.

## Capture and reconciliation

For each candidate record origin_component, endpoint_category, platform_owner, listener_ref, intended_audience, declared_exposure, observed_reachability, source/date and endpoint identity. Keep platform CI relationships even when application_id is unknown or not applicable.

Distinguish registered, configured-for-exposure, externally-reachable and authenticated states. Record internal-only controls as evidence, then compare published listeners and approved external observations. Alternate ports, IPv6, wildcard routing and direct origins need explicit scope.

Crawlers can miss unlinked operational interfaces. Specs can omit middleware. External checks can be blocked by filtering. Reconcile these observations and preserve uncertainty.

## Verification scenarios

- Business OpenAPI lists /api/orders but management configuration lists a separate port and /manage/health. Inventory both listeners, keeping external reachability unknown until evidenced.
- A platform exporter has no application CMDB CI. Associate the platform service or mark ownership unresolved.
- A health route returns 401 externally. Record reachability and the authentication challenge with response provenance.
- A mappings endpoint is unavailable. Record missing route evidence and request configuration/runtime exports through existing access.
- A scanner returns generic 200 for every path. Keep candidates unconfirmed until route or response evidence distinguishes them.

## References

- [Spring Boot management over HTTP](https://docs.spring.io/spring-boot/reference/actuator/monitoring.html)
- [Spring Boot endpoint exposure](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
- [springdoc modules and Actuator](https://springdoc.org/modules.html)
- [ASP.NET Core health checks](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks?view=aspnetcore-8.0)
