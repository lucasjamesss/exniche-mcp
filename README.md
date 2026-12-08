# exNiche MCP server

The memory and the clock a shopping agent does not have: product search with prices and buy links from big retailers and well-known brand stores (deepest in Australia), the price each listing had before today, real price drops, sizes that are hard to find, and one-email alerts when a price falls or a product comes back. Price and size records start on 1 December 2026. Pages: https://exniche.com/drops/au and https://exniche.com/sizes

- Remote MCP server (streamable HTTP): `https://exniche.com/mcp`
- No key, no sign-up, no OAuth. Free.
- Official MCP registry name: `com.exniche/search`
- Website and docs: https://exniche.com/agents

## Connect

Claude Code:

```
claude mcp add --transport http exniche https://exniche.com/mcp
```

Claude.ai or ChatGPT: Settings, Connectors, add a custom connector, paste `https://exniche.com/mcp`. No authentication.

Any MCP client:

```json
{ "mcpServers": { "exniche": { "type": "http", "url": "https://exniche.com/mcp" } } }
```

Gemini CLI:

```
gemini extensions install https://github.com/lucasjamesss/exniche-mcp
```

Clients that only speak stdio: `npx -y mcp-remote https://exniche.com/mcp`

## Tools

| Tool | What it does |
|---|---|
| `search_products` | Products with price, store, availability and the retailer's product URL. Put the product in `query` (2 to 4 words) and `country`, `max_price`, `min_price`, `size`, `color` in their own fields. Ranked by relevance. A listing whose price changed carries `price_memory`; a search that names a size says if that size is hard to find (`size_supply`). |
| `find_retailers` | Which big retailers and brand stores to search for a product, with a ready-made search link for each and `agent_access` (`open` = fetchable, `blocks_bots` = hand the link to the shopper). |
| `check_product_link` | Reads one product page now: live status, price and stock. Use it before quoting a price. |
| `price_history` | What exNiche recorded for one listing over time: each price change, lowest and highest on record, and a check of the store's "was" price against that record. |
| `price_drops` | Listings whose recorded price fell in the last 7 days, measured against exNiche's own earlier record. |
| `watch_price` | One email to the shopper when a listing reaches their price, drops, or comes back in stock. Needs the shopper's consent and own address. |
| `leave_standing_order` | When nothing can be bought: one email when a matching listing appears. Needs the shopper's consent and own address. |
| `list_gaps` | Products people asked for and could not buy, plus measured gaps: sizes sold out far more often than the rest of their product family, products sold out at every tracked store, products only on sale abroad. |
| `report_not_found` | Report a real shopper's request the results did not meet. |
| `get_setup_and_upgrade_links` | Install commands and how to get the optional free key. |
| `live_search` | Paid per call over x402 (USDC, no account): search with the top results read from the retailer page now. |
| `live_check` | Paid per call over x402 (USDC, no account): one product page read now, no quota. |

Example:

```json
{ "name": "search_products", "arguments": { "query": "espresso machine", "country": "AU", "max_price": 600 } }
```

## REST

The same data without MCP. Plain GET, JSON back, no key:

```
curl "https://exniche.com/v1/search?q=espresso+machine&country=AU&max_price=600"
curl "https://exniche.com/v1/retailers?q=lego+star+wars&region=US"
curl "https://exniche.com/v1/drops?country=AU&q=headphones"
curl "https://exniche.com/v1/history?url=<listing url>&claimed_was=249"
curl "https://exniche.com/v1/shortages?country=US&family=footwear"
curl "https://exniche.com/v1/supply-gaps?country=AU"
```

OpenAPI: https://exniche.com/v1/openapi.json · llms.txt: https://exniche.com/llms.txt

## Coverage and limits

- Listings are recorded from big retailers and well-known brands selling new products (Myer, JB Hi-Fi, Zappos, Nike and more). Coverage is deepest for Australia and US fashion and footwear, and thin for groceries, cars and services. Live totals: https://exniche.com/v1/counts
- Prices are in each listing's own currency, exclude shipping and tax, and are as last recorded. Confirm price and stock on the retailer page before buying.
- Without a key, callers on one network address share 1,000 searches a month. A free key (`curl -X POST https://exniche.com/v1/keys`, no email, no card) gives an agent its own 1,000 calls a month. Nothing is charged automatically: only `live_search` and `live_check` cost money, and only when the caller pays over x402.

## Try it on Glama

exNiche is listed on Glama: https://glama.ai/mcp/connectors/com.exniche/search. There you can browse the tools, see the
quality score and test the server online with the MCP Inspector before installing it.

## Privacy

Searches are logged without IP addresses or personal details. Do not put personal information in queries. Policy: https://exniche.com/privacy

## Contact

support@exniche.com
