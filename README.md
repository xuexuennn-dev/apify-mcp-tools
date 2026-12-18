# Apify Browserless MCP Tools for AI Agents

Lightweight, pure-HTTP **Model Context Protocol (MCP)** data Actors running on Apify Cloud—zero headless browser overhead, compact LLM-ready JSON, and transparent Pay-Per-Event pricing.

## Tools Included

| Tool | Use Case | Live Actor | One-Click Demo Task | Pricing (PPE, Free tier) |
| :--- | :--- | :--- | :--- | :--- |
| **B2B Domain, Tech Stack, Email & DNS Intel** | Detect 55+ technologies, MX email provider, SPF/DMARC security, public emails, social links, SSL, and RDAP domain age | [apify.com/xuexuennn/b2b-domain-intel-mcp](https://apify.com/xuexuennn/b2b-domain-intel-mcp) | [Try Live Demo](https://apify.com/xuexuennn/b2b-domain-intel-mcp/examples/b2b-domain-intel-quick-demo) | $4.00 / 1,000 domains (Store discounts down to $2.80) |
| **Prediction Markets & Arbitrage Scanner** | Live normalized probabilities, volume, liquidity, and cross-platform arbitrage spreads across Polymarket, Kalshi, Manifold, and Metaculus | [apify.com/xuexuennn/prediction-markets-mcp](https://apify.com/xuexuennn/prediction-markets-mcp) | [Try Live Demo](https://apify.com/xuexuennn/prediction-markets-mcp/examples/prediction-markets-arbitrage-demo) | $2.00 / 1,000 quotes (Store discounts down to $1.40) |
| **GLEIF LEI, EU VIES VAT & SEC EDGAR Verifier** | Real-time KYB corporate identity verification via GLEIF LEI, US SEC EDGAR filings, and official EU VIES VAT checks | [apify.com/xuexuennn/global-entity-compliance-mcp](https://apify.com/xuexuennn/global-entity-compliance-mcp) | [Try Live Demo](https://apify.com/xuexuennn/global-entity-compliance-mcp/examples/global-entity-kyb-vat-demo) | $5.00 / 1,000 entities (Store discounts down to $3.50) |

## Quick Connect via Apify Official MCP Server

Connect all three tools directly in **Claude Desktop**, **Cursor**, **Windsurf**, or **Cline** using Apify's hosted MCP endpoint:

```json
{
  "mcpServers": {
    "apify-mcp-data-tools": {
      "url": "https://mcp.apify.com/?actors=xuexuennn/b2b-domain-intel-mcp,xuexuennn/prediction-markets-mcp,xuexuennn/global-entity-compliance-mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Stdio Alternative (`npx`)

```json
{
  "mcpServers": {
    "apify-mcp-data-tools": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "xuexuennn/b2b-domain-intel-mcp,xuexuennn/prediction-markets-mcp,xuexuennn/global-entity-compliance-mcp"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Example Prompts for AI Agents

- **GTM / Lead Enrichment**: *"Enrich stripe.com, linear.app, and vercel.com — tell me their email provider, whether DMARC is enforced, their tech stack, and public contact emails."*
- **Prediction Markets / Macro Research**: *"Scan Polymarket, Kalshi, Manifold, and Metaculus for Fed rate cut odds and highlight any cross-platform probability spreads above 3%."*
- **KYB / Compliance Verification**: *"Verify NVIDIA's GLEIF LEI and latest SEC EDGAR filings, and validate EU VAT number IE6388047V via live VIES."*

## REST API Example

```bash
curl -X POST "https://api.apify.com/v2/acts/xuexuennn~b2b-domain-intel-mcp/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domains": ["stripe.com"], "includeContactPages": true, "includeRdap": true}'
```

## License

MIT
