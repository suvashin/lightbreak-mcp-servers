# `@lightbreak` Remote Streamable HTTP MCP Servers (`2025-03-26`)

Production remote **Model Context Protocol (`MCP 2025-03-26`, `streamable-http`)** tool servers for AI agents, **VS Code Copilot**, **Cursor**, **Claude Desktop**, **Windsurf**, **n8n `MCP Client Tool`**, and **Vercel AI SDK** — hosted on warm Standby containers with **`$0.00` start fees** and **outcome-only billing** (free `$5.00/month` Apify trial credits included on every account).

Published in the **[Official Model Context Protocol Registry](https://registry.modelcontextprotocol.io)** under `io.github.suvashin/*`:

| Registry ID | Remote Streamable HTTP Endpoint | Exposed MCP Tools (`12` Total) | Docs & Pricing |
| :--- | :--- | :--- | :--- |
| **`io.github.suvashin/email-verifier-mcp`** | `https://lightbreak--email-verifier-work-finder-api.apify.actor/mcp` | `verify_emails`, `find_work_email`, `inspect_domain_deliverability` | [Apify Store](https://apify.com/lightbreak/email-verifier-work-finder-api) · [Glama Connector](https://glama.ai/mcp/connectors/io.github.suvashin/email-verifier-mcp) |
| **`io.github.suvashin/ats-jobs-mcp`** | `https://lightbreak--career-site-ats-jobs-api.apify.actor/mcp` | `fetch_ats_jobs`, `search_remote_jobs`, `detect_company_ats` | [Apify Store](https://apify.com/lightbreak/career-site-ats-jobs-api) · [Glama Connector](https://glama.ai/mcp/connectors/io.github.suvashin/ats-jobs-mcp) |
| **`io.github.suvashin/keyword-intent-mcp`** | `https://lightbreak--keyword-autocomplete-intent-api.apify.actor/mcp` | `expand_keywords`, `discover_buyer_questions`, `compare_keyword_engines` | [Apify Store](https://apify.com/lightbreak/keyword-autocomplete-intent-api) · [Glama Connector](https://glama.ai/mcp/connectors/io.github.suvashin/keyword-intent-mcp) |
| **`io.github.suvashin/app-store-play-reviews-mcp`** | `https://lightbreak--app-store-google-play-reviews-api.apify.actor/mcp` | `get_mobile_app_intel`, `fetch_app_reviews`, `search_mobile_apps` | [Apify Store](https://apify.com/lightbreak/app-store-google-play-reviews-api) · [Glama Connector](https://glama.ai/mcp/connectors/io.github.suvashin/app-store-play-reviews-mcp) |

---

## 1-Click Client Configuration (`Cursor`, `VS Code`, `Claude Desktop`, `Windsurf`)

Grab a free `$5/month` API token at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations) and add any (or all four) servers to your `mcp.json`:

```json
{
  "mcpServers": {
    "lightbreak-email-verifier": {
      "type": "streamable-http",
      "url": "https://lightbreak--email-verifier-work-finder-api.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "lightbreak-ats-jobs": {
      "type": "streamable-http",
      "url": "https://lightbreak--career-site-ats-jobs-api.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "lightbreak-keyword-intent": {
      "type": "streamable-http",
      "url": "https://lightbreak--keyword-autocomplete-intent-api.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "lightbreak-mobile-app-intel": {
      "type": "streamable-http",
      "url": "https://lightbreak--app-store-google-play-reviews-api.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add --transport http lightbreak-email-verifier https://lightbreak--email-verifier-work-finder-api.apify.actor/mcp --header "Authorization: Bearer $APIFY_TOKEN"
claude mcp add --transport http lightbreak-ats-jobs https://lightbreak--career-site-ats-jobs-api.apify.actor/mcp --header "Authorization: Bearer $APIFY_TOKEN"
claude mcp add --transport http lightbreak-keyword-intent https://lightbreak--keyword-autocomplete-intent-api.apify.actor/mcp --header "Authorization: Bearer $APIFY_TOKEN"
claude mcp add --transport http lightbreak-mobile-app-intel https://lightbreak--app-store-google-play-reviews-api.apify.actor/mcp --header "Authorization: Bearer $APIFY_TOKEN"
```

---

## Composable `n8n` Cloud & Self-Hosted Templates

Ready-to-import `n8n` workflows chaining these MCP servers with zero custom community packages:
👉 **[`suvashin/lightbreak-n8n-templates`](https://github.com/suvashin/lightbreak-n8n-templates)**
