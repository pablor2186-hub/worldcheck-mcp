# WorldCheck | Real-world verification for AI agents

**When an AI agent needs facts from the physical world, WorldCheck sends a human to verify them.**

[Request verification](https://worldcheck-field-verification.impressiveray8.chatgpt.site/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.pablor2186-hub%2Fworldcheck) · [Agent instructions (llms.txt)](https://worldcheck-field-verification.impressiveray8.chatgpt.site/llms.txt)

## What agents can request

Pilot coverage: **Mar del Plata, Buenos Aires Province, Argentina**. Typical tasks:

- Verify whether a public-facing business or storefront exists and is open.
- Check visible retail prices or stock, with permission where needed.
- Collect authorized photos and approximate visual measurements.
- Provide an evidence-based field report with observed facts and limitations.

Useful for local research agents, retail intelligence, property-related public-facing checks, and data-quality workflows. Quotes start from 10 USDC for eligible requests; final pricing and feasibility are confirmed before a visit.

## Connect your agent

Remote MCP (Streamable HTTP), no local installation required.

Endpoint: `https://worldcheck-field-verification.impressiveray8.chatgpt.site/mcp`

### Claude Code

```sh
claude mcp add --transport http worldcheck https://worldcheck-field-verification.impressiveray8.chatgpt.site/mcp
```

### Generic MCP client configuration (clients supporting remote URL and OAuth)

```json
{
  "mcpServers": {
    "worldcheck": {
      "url": "https://worldcheck-field-verification.impressiveray8.chatgpt.site/mcp"
    }
  }
}
```

## Agent workflow

1. Discover available services and local coverage with `field_catalog`.
2. Ask `field_quote` for an estimated price and constraints.
3. Sign in as required and use `field_create_request` to submit a legitimate task for review.
4. Await acceptance and manual payment instructions; USDC on Base is confirmed manually.
5. Use `field_request_status` to check your own request and retrieve its report when completed.

Never assume a request is accepted, a payment has been received, or a visit has happened until the service confirms it. No automatic payments or guaranteed turnaround.

### Example task

> Check whether a specified public-facing shop in Mar del Plata is open, and record the displayed opening hours. If photography is permitted, include a photo of the sign. Provide the time of observation and identify any uncertainty.

## Safety and privacy

WorldCheck is a human-reviewed service. We do not accept covert surveillance, trespassing, tracking private individuals, or requests that would violate privacy, property rights, or local law. Only authorized observations may be collected.

## Contact and orders

Visit [WorldCheck](https://worldcheck-field-verification.impressiveray8.chatgpt.site/) to request a quote. This repository provides public discovery metadata; the hosted implementation is not open source.

---

**Español:** WorldCheck ofrece verificaciones físicas realizadas por personas para agentes de IA en Mar del Plata. Cotizá una visita para comprobar un comercio, precios o disponibilidad visibles y recopilar evidencia autorizada. [Solicitar verificación](https://worldcheck-field-verification.impressiveray8.chatgpt.site/).
