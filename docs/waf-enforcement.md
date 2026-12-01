# F5 and Akamai API enforcement

## Shared contract and platform policies

Use a reviewed API contract as shared input. Maintain platform-specific matching, actions, exceptions and deployment configuration. Verify exact OpenAPI versions, schema features, licensing and request inspection limits against installed products.

Map client-facing and backend paths at each inspection point. Account for gateway rewrites and transformations. Record which public, partner and internal traffic paths actually pass through each WAF.

## Progressive adoption

1. Establish managed attack protection and tune against representative traffic.
2. Inventory endpoints from application routes, gateway configuration and observed traffic.
3. Publish reviewed API documentation with explicit coverage.
4. Select individual operations and constraints supported by evidence.
5. Test imports and behaviour on each platform.
6. Observe alert results across supported clients and relevant business cycles.
7. Enable approved constraints incrementally with a recorded rollback procedure.

Do not assume that importing a partial API definition limits enforcement to documented operations. Verify handling of unknown paths, methods, properties and content types on each platform before activation.

## Verification record

For each constraint, record source evidence, environment, spec revision, platform version, expected allowed requests, expected rejected requests, test results, exceptions, owner decision and previous policy version.

Test optional and null fields, older clients, unusual valid inputs, scheduled jobs and error workflows. Check availability impact if an upstream WAF prevents traffic from reaching downstream inspection.

## Product-specific considerations

F5 documents using an OpenAPI file to create an API Security policy. In that policy mode, regular learning of expected API entities is disabled because the specification defines them. Review the behaviour of specification updates before replacing an existing policy.

Akamai API Discovery analyses sampled edge traffic where available. Registered API constraints can alert on or deny invalid requests. Discovery coverage is limited to traffic seen by that service.

OpenAPI describes authentication schemes and API structure. Object-level access decisions and business workflow permissions also require application-level verification.

## Primary references

- [F5 BIG-IP API Security](https://techdocs.f5.com/en-us/bigip-17-5-0/big-ip-asm-implementations/working-with-openapi.html)
- [Akamai API Discovery](https://techdocs.akamai.com/api-definitions/docs/api-discovery-ov)
- [Akamai API constraints](https://techdocs.akamai.com/api-definitions/docs/set-api-req-body-resource-constraints)
- [Akamai Application Security API](https://techdocs.akamai.com/application-security/reference/api)

Validate these capabilities against the specific versions and subscriptions used for the pilot.
