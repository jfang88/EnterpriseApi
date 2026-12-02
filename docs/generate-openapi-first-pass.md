# Generate a first-pass OpenAPI JSON or YAML file without AI

This is the step-by-step companion to the workbook tab **Generate OpenAPI**. The framework, installed version and existing route/schema metadata determine how much can be generated. JSON and YAML are equally acceptable submissions. Commands are templates to run in your own approved development environment, not commands executed against your systems here. Replace all APPROVED_VERSION, ports, paths and package-name placeholders before running.

Follow steps 1–2, select ONE route A–J, then steps 3–7. Postman is an optional existing-collection route.

## 1. Choose the route

Start with an existing contract. Otherwise use ONE matching framework route below. JSON and YAML are both accepted. No AI is required.

```text
Identify framework/version, deployed build, environment and CMDB ID. Copy source to an approved development workspace.
```

A JSON response body or JSON Schema is not an OpenAPI document. Look for top-level openapi or swagger plus info and paths.

## 2. Prepare output

Commands below assume Windows PowerShell and run from the application root. On Linux/macOS use curl instead of curl.exe. Replace example ports, paths and versions.

```text
New-Item -ItemType Directory -Force ./api-submission/source, ./api-submission/specs | Out-Null
```

Install packages only in a development branch/environment. Use compatible, approved pinned versions. Do not enable public documentation endpoints to collect this inventory.

## A. Existing file

Copy the existing contract and all referenced schemas. Keep separate files for each API/group/version.

```text
Copy-Item ./docs/openapi.json ./api-submission/source/openapi.json
# For YAML, copy the .yaml file instead.
```

This is a file-copy example. Replace ./docs/openapi.json with its actual location. Preserve the source and build revision. Continue at step 3.

## B. Java / Spring Boot

Use open-source springdoc-openapi compatible with your Spring Boot version. Add the appropriate WebMVC/WebFlux starter through Maven/Gradle, build and start locally. If already configured, export directly.

```text
curl.exe --fail http://localhost:8080/v3/api-docs -o ./api-submission/source/openapi.json
# Optional direct YAML export:
curl.exe --fail http://localhost:8080/v3/api-docs.yaml -o ./api-submission/source/openapi.yaml
```

Default URLs shown; custom prefixes/groups/management ports differ. Actuator is not guaranteed to be included. Check dependencies and configuration separately. Source: https://springdoc.org/

## C. C# / ASP.NET Core

Use Microsoft.AspNetCore.OpenApi for supported ASP.NET Core versions. In a dev branch install the package matching the target framework. Register generation before builder.Build(), then map the document in Development.

```text
// Program.cs integration, not a complete application:
builder.Services.AddOpenApi();
// after var app = builder.Build():
if (app.Environment.IsDevelopment()) { app.MapOpenApi(); }
// Start with the project's Development launch profile.
// In a second PowerShell terminal, use its actual URL:
curl.exe --fail http://localhost:5000/openapi/v1.json -o ./api-submission/source/openapi.json
```

Older apps may already use Swashbuckle/NSwag, often at /swagger/v1/swagger.json. Reuse the existing generator. Middleware, excluded routes and health endpoints may be absent. Source: https://learn.microsoft.com/en-us/aspnet/core/fundamentals/openapi/overview?view=aspnetcore-10.0

## D1. Node.js / Express setup

Use open-source swagger-autogen. In the project dev branch, replace APPROVED_VERSION with a compatible release. Root routing file in the next step must match your application.

```text
npm install --save-dev --save-exact swagger-autogen@APPROVED_VERSION
```

This package/version placeholder must be replaced before running. Static inference can miss dynamic routes and needs annotations for schema/security details.

## D2. Node.js / Express export

Save the code below as generate-openapi.cjs in the project root, then run node generate-openapi.cjs. It produces OpenAPI JSON without AI.

```text
const gen = require("swagger-autogen")({openapi:"3.0.0"});
gen("./api-submission/source/openapi.json", ["./app.js"], {
  info: {title:"Replace with service name",version:"draft"},
  servers: [{url:"http://localhost:3000"}]
});
```

Replace app.js with the root route registration file and use the actual dev URL. Review output against registered routes and middleware. Source: https://swagger-autogen.github.io/docs/getting-started/quick-start/

## E. Python / FastAPI

FastAPI already generates OpenAPI from registered routes/models. Start the project locally using its normal launch process; no additional generator is needed.

```text
curl.exe --fail http://localhost:8000/openapi.json -o ./api-submission/source/openapi.json
```

Adjust for openapi_url changes or disabled docs. Excluded routes, untyped responses and infrastructure endpoints need review. Source: https://fastapi.tiangolo.com/tutorial/first-steps/

## F. Python / Django REST Framework

Install a compatible pinned drf-spectacular in the project virtual environment. Add drf_spectacular to INSTALLED_APPS. Merge DEFAULT_SCHEMA_CLASS into existing REST_FRAMEWORK settings; do not overwrite other settings.

```text
# settings.py, merge into REST_FRAMEWORK:
"DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema"
# Generate YAML from the configured project:
python manage.py spectacular --file ./api-submission/source/openapi.yaml --validate
```

Review warnings and annotate ambiguous serializers/views with extend_schema where required. Plain Django HTML routes are outside this generator's API coverage. Source: https://drf-spectacular.readthedocs.io/en/latest/readme.html

## G. PHP / Laravel

Use open-source Scramble in a compatible Laravel/PHP project. Add dedoc/scramble with an approved Composer version constraint. Check which route groups its configuration includes.

```text
php artisan scramble:export --path=api-submission/source/openapi.json
```

Exports OpenAPI JSON. Dynamic responses, non-API routes and platform interfaces can be missing. Source: https://scramble.dedoc.co/usage/export

## H. Go / annotated APIs

Use open-source swaggo/swag. Add the required general and operation comments before generation. Install a reviewed pinned release with go install; ensure the swag executable is on PATH.

```text
go install github.com/swaggo/swag/cmd/swag@APPROVED_VERSION
swag init -g main.go -o ./api-submission/source --outputTypes json,yaml
```

Replace version and main.go path. Standard swag output is Swagger 2.0, not OpenAPI 3.x. Submit it with its version recorded, or perform a separately reviewed version migration. Unannotated routes may be omitted. Source: https://github.com/swaggo/swag

## I. Ruby / Rails

Use open-source rswag with rspec-rails. Install/configure compatible gems, run rswag installers and write request specs describing the operations and schemas. Configure the output path/format in spec/swagger_helper.rb.

```text
bundle exec rake rswag:specs:swaggerize
```

Produces JSON or YAML according to configuration. Copy those output files into api-submission/source. Only described request specs are represented; inspect test/dry-run mode and never assume generation proves runtime coverage. Source: https://github.com/rswag/rswag

## J. Unsupported / older framework

No universal language-only generator can reconstruct a complete contract. Export registered routes and capture models, validation, auth and proxy config. Use an annotation/schema library supported by that framework or author the contract manually.

```text
Submit the inventory and coverage-and-gaps.md now. Record missing contract generation as a follow-up.
```

Flask, plain Django, older Java/.NET and custom servers may require extra integration or annotations. Do not install a tool intended for a different framework. AI is optional, not a prerequisite.

## 3. Keep native JSON or YAML

Both formats are valid. If the source is already suitable, retain it. Filename changes do not convert formats or upgrade Swagger/OpenAPI versions.

```text
Copy-Item ./api-submission/source/openapi.json ./api-submission/specs/service-test.openapi.json
# Or copy openapi.yaml to service-test.openapi.yaml.
```

Replace service-test with service/environment. For swaggo use its actual swagger.json/swagger.yaml filenames and identify the Swagger version.

## 4. Optional JSON → YAML

Use open-source Redocly CLI in a separate tooling folder with a supported Node.js version. Replace APPROVED_VERSION. Keep tooling dependencies outside the submission ZIP.

```text
npm install --save-dev --save-exact @redocly/cli@APPROVED_VERSION
npx --no-install redocly bundle ./api-submission/source/openapi.json --output ./api-submission/specs/service-test.openapi.yaml
```

Run paths from the application root or adjust paths to your tooling folder. Bundling follows references and writes YAML; it does not discover routes or upgrade the OpenAPI version. Review remote $ref sources before resolving. Source: https://redocly.com/docs/cli/commands/bundle

## 5. Validate the chosen file

With compatible Redocly CLI installed, lint the actual output filename. Use YAML or JSON. Record version, output, warnings and errors; resolve or explicitly track failures.

```text
npx --no-install redocly --version
npx --no-install redocly lint ./api-submission/specs/service-test.openapi.yaml
# Substitute .json if submitting JSON.
```

Lint checks document/rule conformance, not runtime truth or completeness. If the validator cannot run, record Not validated. Do not describe this workbook's examples as executed. Source: https://redocly.com/docs/cli/commands/lint

## 6. Reconcile missing interfaces

Compare generated methods/paths to the workbook, route exports and deployed config. Check separate management ports, health, metrics, diagnostics, admin, docs, proxy and sidecar interfaces.

```text
Record gaps in coverage-and-gaps.md. Confirm servers/base paths and effective auth. Keep owner exposure decisions separate.
```

Keep HTML/forms/static files and native GraphQL/WSDL/WebSocket contracts in the inventory even where OpenAPI is insufficient. Do not use log absence as proof an endpoint does not exist.

## 7. Package the submission

Create manifest.json, README.md and coverage-and-gaps.md under api-submission. Map spec files to System ID, environment, listener and Row IDs. Record generator/version, source build and validation status.

```text
Compress-Archive -Path ./api-submission/* -DestinationPath ./SYSTEM_ID_YYYYMMDD_v1.zip
```

Replace filename placeholders. Review contents first; no secrets, real payloads or node_modules. Upload to the approved private SharePoint location and paste its link into the workbook.

## 8. Optional collection route

Postman is a non-AI alternative if a collection already exists, but is not an open-source requirement for this workflow. Add known types/examples to the collection first.

```text
Collections → collection actions → More → Generate specification. Choose an OpenAPI version and YAML or JSON. Save/export the generated definition into api-submission/source, then perform steps 3–7.
```

UI/version/plan availability varies. Only represented requests are covered. Keep a sanitized original collection. Source: https://learning.postman.com/docs/design-apis/collections/generate-specifications

## Related instructions

- [Detailed collection and generation requirements](detailed-collection-instructions.md#generating-a-first-pass-openapi-document)
- [Discovery and validation process](discovery-workflow.md)
- [Optional AI reconstruction prompt](../prompts/reconstruct-api.md)
- [Inventory CSV prompt — a different output](../prompts/first-pass-inventory-csv.md)

Documentation checked 2026-12-02. Confirm compatibility with installed versions before adding dependencies.
