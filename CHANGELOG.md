# Changelog

## 1.0.2

- README opens with what the server checks and where: Secretary of State registries in 50 states and D.C., UCC liens in 35 states and D.C. (by lender in 5), with the docs link. Published from GitHub Actions with npm provenance. No code changes.

## 1.0.1 (2026-11-27)

- README and package description: Secretary of State business registration checks and UCC lien search; Glama badges; links to the API, UCC search API, MCP setup, business monitoring and the Zapier and n8n guide. No code changes.

## 1.0.0 (2026-11-10)

- First release: `verify_business`, `search_liens` and `get_coverage` tools over stdio, backed by the Clerkfield REST API.
- Tool descriptions list the states covered at start-up (from the public `/v1/coverage` endpoint).
- Dockerfile, Smithery configuration and MCP Registry `server.json` (package and remote `https://clerkfield.com/mcp`).
