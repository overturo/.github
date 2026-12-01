# Overturo

Overturo is the trust conductor: it orchestrates trust between people, organisations and their data, and gives every decision a signed record anyone can verify.

These repositories are Overturo's open edges: the SDKs, the schemas and conformance fixtures every client is tested against, the API description, and the plugin that connects an assistant to an Overturo account. Each is a release mirror of Overturo's own source; issues and pull requests are welcome in each.

## Connect your assistant

The Overturo connector is a remote server at `https://overturo.com/mcp/v1/agent`; accounts in the United Kingdom, the European Union and Switzerland connect at `overturo.co.uk`, `overturo.eu` and `overturo.ch`. Documentation: <https://overturo.com/developers/mcp>.

- Claude Code, one plugin per host (install the one for the host your account lives on):
  - overturo.com: `/plugin install overturo --marketplace overturo/plugins`
  - overturo.co.uk: `/plugin install overturo-uk --marketplace overturo/plugins`
  - overturo.eu: `/plugin install overturo-eu --marketplace overturo/plugins`
  - overturo.ch: `/plugin install overturo-ch --marketplace overturo/plugins`
- Gemini CLI: `gemini extensions install https://github.com/overturo/gemini-cli-extension`
- Antigravity CLI: `agy plugin install https://github.com/overturo/plugins`

## Repositories

**SDKs**

- [sdk](https://github.com/overturo/sdk) — `@overturo/sdk`, the Node SDK.
- [js](https://github.com/overturo/js) — `@overturo/js`, consent flows in your own application; TypeScript-first, with no runtime dependencies.
- [verify](https://github.com/overturo/verify) — `@overturo/verify`, verify an Overturo record or receipt on your own, with no runtime dependencies.
- [mcp-authorize](https://github.com/overturo/mcp-authorize) — `@overturo/mcp-authorize`, authorization for MCP servers.
- [opa-adapter](https://github.com/overturo/opa-adapter) — a sidecar that turns Open Policy Agent decision logs into Overturo attestations.
- [sdk-ruby](https://github.com/overturo/sdk-ruby) — the Ruby SDK, the `overturo` gem.
- [sdk-python](https://github.com/overturo/sdk-python) — the Python SDK, `overturo-sdk`.

**Schemas, fixtures and the API**

- [schemas](https://github.com/overturo/schemas) — the JSON Schemas every Overturo SDK reads, the open record schema among them.
- [conformance](https://github.com/overturo/conformance) — the shared fixtures every Overturo client is tested against.
- [openapi](https://github.com/overturo/openapi) — the OpenAPI 3.1 description of the Overturo REST API.

**Assistants**

- [plugins](https://github.com/overturo/plugins) — the Overturo plugins for Claude Code, one per host, and the plugin for Antigravity CLI: nine skills and the connector.
- [gemini-cli-extension](https://github.com/overturo/gemini-cli-extension) — the same plugin as a Gemini CLI extension.

## Governance

The open record schema and these repositories are stewarded by the Overturo Geneva Association. To report a vulnerability, see [SECURITY.md](https://github.com/overturo/.github/blob/main/SECURITY.md).
