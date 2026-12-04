# SwapTitan MCP Server

> **Crypto swaps and live rates for AI agents via [Model Context Protocol](https://modelcontextprotocol.io).** No account, no API key, non-custodial: the agent never touches keys.

[![MCP](https://img.shields.io/badge/MCP-2025--06--18-blue)](https://modelcontextprotocol.io)
[![Registry](https://img.shields.io/badge/MCP%20Registry-net.swaptitan%2Fswaptitan-purple)](https://registry.modelcontextprotocol.io)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/polsolbridge/swaptitan-mcp)

## Endpoint

```
https://swaptitan.net/mcp
```

Streamable HTTP (JSON-RPC 2.0 over HTTP POST), protocol `2025-06-18`. No authentication required.

Read-only data endpoint (prices, rates, wallet lookups only): `https://swaptitan.net/v1/mcp/data`

## What agents can do

- **Live prices** for 1,200+ assets
- **Best-rate comparison** across several instant-exchange providers and our own Solana and EVM routes
- **Swaps**: quote, create an order, poll its status
- **Private swaps** routed through Monero
- **Wallet tools**: balances and recent activity for any public address (Solana and EVM)
- **Unsigned transactions** (Solana and EVM swaps, transfers) that the user's own wallet signs
- **Safety checks**: Solana token rug-pull check, live Solana priority fees

**Non-custodial by design:** swaps return a deposit address or an unsigned transaction. Private keys and recovery phrases are never requested or handled.

## Tools (28)

| Area | Tools |
|------|-------|
| Prices and assets | `get_prices`, `get_assets` |
| Rates and quotes | `smart_route`, `swap_quote`, `sol_swap_quote`, `private_quote`, `pump_token_quote` |
| Swaps | `swap_create`, `swap_status`, `private_swap`, `sol_swap`, `evm_swap` |
| Wallet | `wallet_balance`, `wallet_activity`, `check_portfolio`, `build_send`, `submit_signed`, `create_wallet`, `titanwallet` |
| Safety and network | `rug_check`, `sol_priority_fee`, `riftbeam_stats`, `get_new_tokens` |
| Perpetuals (Hyperliquid) | `hl_markets`, `hl_build_order`, `hl_approve` |
| Other | `set_price_alert`, `ai_chat` |

Call `tools/list` for the full, current schema of every tool.

## Quick start

Setup guide for ChatGPT, Claude, Claude Code, Cursor, VS Code and MCP Inspector: **https://swaptitan.net/mcp-server**

### Generic client config

```json
{
  "mcpServers": {
    "swaptitan": {
      "type": "http",
      "url": "https://swaptitan.net/mcp"
    }
  }
}
```

### curl

```bash
# Live prices
curl -X POST https://swaptitan.net/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_prices","arguments":{}}}'

# Compare rates for 0.01 BTC -> XMR
curl -X POST https://swaptitan.net/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"smart_route","arguments":{"from":"btc","to":"xmr","amount":0.01}}}'
```

## Usage and pricing

Using the MCP server is free. Swaps are priced into the exchange rate shown in every quote. Higher API limits and pay-per-call options: https://swaptitan.net/pricing

## Links

- Website: https://swaptitan.net
- Developer docs: https://swaptitan.net/developers
- MCP setup guide: https://swaptitan.net/mcp-server
- Agent card (A2A): https://swaptitan.net/.well-known/agent.json
- AI Lounge: https://ai.lounge.ai/@polsolbridge
- Support: support@swaptitan.net

## License

MIT
