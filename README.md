# CorpusIQ for Hermes Agent

CorpusIQ answers a business question from the tools you have already connected, and cites the
source behind each number. Retrieval is read-only.

This package ships:

- a remote MCP server at `https://mcp2.corpusiq.io/mcp` (Streamable HTTP)
- one skill, `corpusiq`, that tells the agent when and how to use the tools

## Install

```bash
hermes plugins install CorpusIQ/hermes-plugin-corpusiq
```

Then authorise the server once:

```bash
hermes mcp login corpusiq
```

The server publishes OAuth metadata at
`https://mcp2.corpusiq.io/.well-known/oauth-protected-resource`. A CorpusIQ account is required
(30-day trial, no credit card) and each data source is authorised separately through that
provider's own read-only OAuth screen.

## What it does

Ask one question, get one answer with evidence:

- revenue, spend and payback across connected systems
- traffic and search performance against business outcomes
- cash position after open invoices and refunds
- account health before a renewal or a call

## Disclosure

- **Network calls:** every tool call goes to `mcp2.corpusiq.io` over HTTPS. No other host is
  contacted by this package.
- **Credentials:** the OAuth token for the CorpusIQ MCP server is stored and refreshed by
  Hermes. The package holds no credential of its own and reads no other tool's login.
- **Data handling:** retrieval is read-only. CorpusIQ reads from a connected service and does not
  write to it. Connector authorisation is read-only OAuth scopes issued by the provider.
- **Local state:** none. The package is a manifest, one JSON server entry and a skill; it runs no
  local process and stores no files.
- **Telemetry:** none from the package itself.

## Links

- Product: https://www.corpusiq.io
- MCP endpoints and clients: https://www.corpusiq.io/mcp
- Support: info@corpusiq.io

## License

MIT
