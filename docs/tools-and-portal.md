# Tools and internal publishing

## Open-source options

| Tool | Purpose | Adoption consideration |
|---|---|---|
| springdoc-openapi | Extract OpenAPI from Spring Boot | Match the release to the application framework |
| Swashbuckle.WebApi | Generate Swagger 2.0 for older ASP.NET Web API | Legacy project with limited maintenance |
| mitmproxy and mitmproxy2swagger | Draft a definition from HTTP captures or HAR | Review inferred schemas and missing workflows |
| Spectral | Lint OpenAPI and apply documentation rules | Define a ruleset and supported OpenAPI version |
| Schemathesis | Generate API tests from a specification | Use a controlled environment and disposable test data |
| Scalar API Reference | Render an interactive API reference | Self-host the renderer and configure internal access |
| Forgejo | Host Git repositories and code review | Useful if an existing private Git service is unavailable |
| Backstage | Catalogue APIs, systems and owners | Requires configuration, hosting and maintenance |

## Recommended pilot architecture

Store OpenAPI, Markdown guidance and ownership metadata in an approved private Git service. Use CI to lint definitions and build a static internal documentation site. Render API references with Scalar and publish behind the organisation's access controls. Host the renderer assets internally where required.

A practical first site needs an API index, owner and purpose, environment information, authentication instructions, sample calls, error guidance, known consumers and a last-verification date. Interactive requests should target an explicitly selected test environment.

The open-source Scalar API Reference renderer can be self-hosted. Its hosted commercial products have separate terms and capabilities.

## When to adopt Backstage

Use the Software Catalog to associate APIs with systems and owners, the API Docs plugin to render definitions, and TechDocs for supporting Markdown documentation. Model known provided and consumed APIs to make dependencies discoverable.

Plan Git integration, identity and access configuration, database hosting, documentation storage, search and operational ownership. Access restrictions for sensitive documentation require explicit configuration and verification.

Open-source software still requires hosting and maintenance. Choose the pilot approach based on the platform already operated by the organisation.

## Primary references

- [springdoc-openapi](https://github.com/springdoc/springdoc-openapi)
- [Swashbuckle.WebApi](https://github.com/domaindrivendev/Swashbuckle.WebApi)
- [mitmproxy2swagger](https://github.com/alufers/mitmproxy2swagger)
- [Spectral](https://github.com/stoplightio/spectral)
- [Schemathesis](https://github.com/schemathesis/schemathesis)
- [Scalar](https://github.com/scalar/scalar)
- [Forgejo](https://forgejo.org/)
- [Backstage Software Catalog](https://backstage.io/docs/features/software-catalog/)
- [Backstage API Docs](https://github.com/backstage/backstage/blob/master/plugins/api-docs/README.md)
- [Backstage TechDocs](https://backstage.io/docs/features/techdocs/)
