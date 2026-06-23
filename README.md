# Prompt: generate OpenAPI + Postman collection for SavvyCal REST API

Use this prompt with an agent that has web access and can write files.

```text
You are an expert API documentation engineer. Generate a complete, valid OpenAPI 3.1 specification and a Postman v2.1 collection for SavvyCal's public REST API from the official documentation.

Source of truth:
- REST API index: https://developers.savvycal.com/category/rest-api
- Events: https://developers.savvycal.com/api/events
- Scheduling Links: https://developers.savvycal.com/api/scheduling-links
- Current User: https://developers.savvycal.com/api/current-user
- Time Zones: https://developers.savvycal.com/api/time-zones
- Webhooks: https://developers.savvycal.com/api/webhooks
- Workflows: https://developers.savvycal.com/api/workflows
- Schemas, including CancelEventRequest: https://developers.savvycal.com/api/schemas/canceleventrequest

Deliverables:
1. `savvycal.openapi.yaml` — OpenAPI 3.1 spec.
2. `savvycal.postman_collection.json` — Postman Collection v2.1 generated from the OpenAPI spec or manually equivalent.
3. `README.md` — short usage notes, authentication setup, known gaps/assumptions, and source URLs.

Rules:
- Treat SavvyCal's docs as the only source of truth. Do not invent endpoints, fields, enum values, response shapes, or authentication behavior.
- If the docs are ambiguous, preserve the uncertainty in `description` fields and list it under `README.md > Known gaps / assumptions`.
- Crawl every page linked from the REST API category, including schema pages and any nested endpoint/schema links.
- Capture every documented endpoint with:
  - HTTP method
  - path
  - summary and description
  - path/query/header parameters
  - request body schemas and examples
  - response status codes, schemas, and examples
  - error responses if documented
  - pagination/filter/sort parameters if documented
- Model reusable schemas under `components.schemas`.
- Model authentication under `components.securitySchemes` exactly as documented by SavvyCal, then apply `security` at the operation or global level as appropriate.
- Include `servers` with the documented API base URL only. If the base URL is not explicitly documented, infer the minimal likely base URL from examples, mark that inference in the README, and do not add extra environments.
- Use stable `operationId`s like `listEvents`, `getCurrentUser`, etc.
- Include vendor-neutral examples from the docs where present.
- Keep descriptions concise but useful; include source-page URLs in operation descriptions or as `externalDocs`.

Validation requirements:
- Validate `savvycal.openapi.yaml` with at least one OpenAPI validator, e.g. `npx @redocly/cli lint savvycal.openapi.yaml` or `npx swagger-cli validate savvycal.openapi.yaml`.
- Validate the Postman collection JSON syntax and confirm it conforms to Postman Collection v2.1 shape.
- Fix all structural validation errors before finalizing.
- If warnings remain because the source docs lack details, leave them only when unavoidable and document them in README.

Output format:
- Write the three files.
- Then report:
  - number of paths and operations in the OpenAPI spec
  - list of documented endpoints covered
  - validation command(s) run and their exact results
  - remaining assumptions/gaps, if any
```

Suggested follow-up command after files are generated:

```bash
npx @redocly/cli lint savvycal.openapi.yaml
npx openapi-to-postmanv2 -s savvycal.openapi.yaml -o savvycal.postman_collection.json -p
```
