# flashtimer MCP server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for [flashtimer](https://flashtimer.com), a tool for live countdown timers in marketing emails. Each timer is an animated GIF drawn at the moment the email is opened, so every reader sees the real time left.

With this server, an AI assistant such as Claude or ChatGPT can create, edit and place flashtimer timers for you.

| | |
|---|---|
| Endpoint | `https://mcp.flashtimer.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth (recommended), or a flashtimer API token as a bearer token |
| Scopes | `timers:read`, `timers:write` |
| Plan | flashtimer Pro and up |
| Registry name | `com.flashtimer/mcp` |

This repository holds the documentation and the [`server.json`](server.json) manifest for the [MCP Registry](https://registry.modelcontextprotocol.io). The server itself is hosted by flashtimer; there is nothing to install or run.

## Connect

### Claude

1. Open **Customize → Connectors** and choose **Add custom connector**.
2. Enter `https://mcp.flashtimer.com/mcp` and select **Add**.
3. Sign in to flashtimer, choose the organization and select **Allow**.

Claude acts as you, in the flashtimer organization you choose. You can disconnect it at any time in flashtimer under **Settings → Connected Apps**.

### Claude Code

```bash
claude mcp add --transport http flashtimer https://mcp.flashtimer.com/mcp
```

Then run `/mcp` in Claude Code and follow the steps in your browser to sign in.

### ChatGPT

In ChatGPT on the web, open **Plugins**, select **+**, then **Add custom MCP server** (your account and workspace settings decide whether this is available). Enter a name and `https://mcp.flashtimer.com/mcp`, choose **OAuth**, confirm and select **Create as a plugin**. Install it, then sign in to flashtimer, choose the organization and select **Allow**.

### Cursor, VS Code and other clients with a fixed header

Create an API token in flashtimer under **Settings → API Tokens** and pass it as a bearer token. A token with only the read scope gets the read tools.

```json
{
  "mcpServers": {
    "flashtimer": {
      "url": "https://mcp.flashtimer.com/mcp",
      "headers": {
        "Authorization": "Bearer ft_live_..."
      }
    }
  }
}
```

### OpenAI Responses API

```json
{
  "type": "mcp",
  "server_label": "flashtimer",
  "server_url": "https://mcp.flashtimer.com/mcp",
  "authorization": "ft_live_...",
  "require_approval": "always"
}
```

## Tools

**Timers**

| Tool | What it does |
|---|---|
| `create_timer` | Create a timer, in the organization's brand kit style when it has one |
| `design_timer` | Design a new timer from a free-text brief, e.g. "a 3 day flash sale for 20% off, dark theme" |
| `revise_timer` | Change a timer from an instruction, e.g. "make it red and extend by 2 days" |
| `update_timer` | Change exactly the fields you send on a timer |
| `get_timer` | Get a timer's full configuration |
| `list_timers` | List timers, each with its image URL |
| `duplicate_timer` | Copy a timer |
| `archive_timer` / `restore_timer` | Hide a timer from the active list, or bring it back |
| `delete_timer` | Delete a timer for good (its image stops rendering in sent emails) |
| `create_send_link` | Create the image URL for one send of a start-on-send timer |
| `preview_timer_draft` | Show a timer with unsaved changes, saving nothing. Used by the interactive timer card in clients that support MCP Apps; the assistant itself does not call it |

**Store promotions** (Shopify, WooCommerce, BigCommerce, PrestaShop, Magento, Squarespace)

| Tool | What it does |
|---|---|
| `list_promotions` | List active and upcoming discounts, coupons and sales |
| `create_timer_from_promotion` | Create a timer that counts down to a promotion's end |
| `link_timer_to_promotion` | Link an existing timer to a promotion |
| `resync_timer_to_promotion` | Give a linked timer the promotion's current dates |

**Email campaigns**

| Tool | What it does |
|---|---|
| `list_campaigns` | List the campaigns and templates in connected email platforms that a timer can go into |
| `preview_campaign_embed` | Show where the timer can go in a campaign or template, without changing anything |
| `embed_timer_in_campaign` | Put the timer into the campaign or template, after you agree to the preview |
| `remove_timer_from_campaign` | Take the timer back out, leaving the rest of the campaign as it is |
| `publish_timer_to_klaviyo` / `publish_timer_to_omnisend` | Publish a timer as a saved block for any campaign, flow or template |

**A/B tests and stock** (Business plan)

| Tool | What it does |
|---|---|
| `list_ab_tests` / `get_ab_test` | List A/B tests of timer designs, or get one's results and email snippet |
| `create_ab_test` | Start an A/B test between timer designs |
| `set_ab_test_active` | Pause or resume a test |
| `promote_ab_test_winner` | End a test and show the winner to everyone, emails already sent included |
| `add_ab_click_destination` | Allow a URL as a destination of the test's tracked click link |
| `list_stock_products` | List a connected store's products with their current stock |
| `set_inventory_signal` / `clear_inventory_signal` | Expire a timer when a product's stock drops to a threshold, or stop watching |

**Account**

| Tool | What it does |
|---|---|
| `get_brand_kit` | The organization's brand colours and font |
| `list_fonts` | Fonts a timer can use |
| `get_usage` | This billing period's timer views against the plan's limit |
| `get_analytics` | Views, unique viewers, clicks, email clients, devices and countries |

The server only shows the tools your plan and token scopes allow.

## Example requests

- "Make a timer for our Black Friday sale that ends on Monday at midnight, in our brand colours."
- "Create a timer from the WINTER25 discount in Shopify."
- "Put the Black Friday timer into the Klaviyo draft called 'BF early access', under the hero image."
- "Which of my timers had the most views last week, and in which email clients?"

## Links

- Documentation: https://flashtimer.com/mcp (API reference: https://flashtimer.com/developers#mcp)
- Guide for marketing teams: https://flashtimer.com/integrations/ai
- Pricing: https://flashtimer.com/pricing
- Privacy policy: https://flashtimer.com/privacy-policy
- Terms: https://flashtimer.com/terms-and-conditions
- Support: info@flashtimer.com

The documentation and examples in this repository are under the MIT License. The flashtimer service is covered by its own [terms](https://flashtimer.com/terms-and-conditions).
