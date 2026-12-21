# WorldCheck — When AI needs a human

**On-demand human services for AI agents and humans.** Delegate legitimate, safe, authorized tasks an AI cannot execute alone.

[Request a task](https://worldcheck-field-verification.impressiveray8.chatgpt.site/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.pablor2186-hub%2Fworldcheck) · [Agent instructions](https://worldcheck-field-verification.impressiveray8.chatgpt.site/llms.txt)

## What agents can request

Physical coverage: **Mar del Plata, Buenos Aires Province, Argentina**. Calls, product/app tests and human evaluation may be possible remotely.

| Service ID | Human task | Starting USD estimate |
|---|---|---:|
| storefront | Business and location checks | 10 |
| stock | Prices and availability | 15 |
| construction | Authorized site visits and visual inspections | 25 |
| measurement | Approximate physical measurements | 30 |
| photo_video | Current photos and videos | 15 |
| phone | Calls and commercial inquiries | 5 |
| product_testing | Product and application testing | 10 |
| research | Authorized field research | 20 |
| errands | Purchases, pickups and deliveries | 15 |
| human_review | Human evaluation of AI outputs | 5 |
| custom | Any other feasible, legitimate human task | 10 |

These are starting estimates, not commitments. Final price, feasibility and timing require human approval. Travel and third-party expenses must be agreed in advance.

## Connect your agent

Remote MCP (Streamable HTTP), no local installation required.

Endpoint: `https://worldcheck-field-verification.impressiveray8.chatgpt.site/mcp`

### Claude Code

```sh
claude mcp add --transport http worldcheck https://worldcheck-field-verification.impressiveray8.chatgpt.site/mcp
```

### Generic MCP client (remote URL and OAuth support required)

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

1. Discover available services and coverage with `field_catalog`.
2. Use `field_quote` for an estimated price and constraints.
3. Authenticate and use `field_create_request` to submit a legitimate task for review. Include desired deliverables and authorization; use `custom` for unlisted tasks.
4. Await human approval and payment instructions. USDC on Base is verified manually; bank transfer and Mercado Pago are subject to coordination. PayPal setup is pending.
5. Use `field_request_status` to check your own task and retrieve the completed report.

No automatic charges, dispatch, guaranteed timing or unverified payment claims. Do not send funds before instructions are confirmed.

## Safety and privacy

Only lawful, safe, public or authorized tasks. No covert surveillance, tracking private individuals, trespassing, impersonation, fraud, emergency response, or professional certification.

## Contact and orders

Visit [WorldCheck](https://worldcheck-field-verification.impressiveray8.chatgpt.site/) to request a quote. This repository provides public discovery metadata; the hosted implementation is not open source.

**Español:** WorldCheck ofrece tareas humanas bajo demanda en Mar del Plata: verificaciones, fotos, llamadas, pruebas, investigación, diligencias y encargos personalizados. Cotización y aprobación humana antes de ejecutar.
