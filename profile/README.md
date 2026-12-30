# Reach Dog

Reach Dog is a product-data API. Send a product title and get JSON back with what the product is (product type, categories, attributes), who buys it and why (audiences, seasons, occasions, use cases), and how shoppers look for it (search phrases with volume and cost per click, buyer questions, synonyms). Send up to 500 titles to group a whole catalog.

- Developer guides: https://reach.dog/developers
- API reference: https://api.reach.dog/openapi.json
- Get an API key: https://platform.reach.dog/keys
- Plain-text summary for AI assistants: https://reach.dog/llms.txt

## Use it from your tools

| Where | Repository |
|---|---|
| Claude, ChatGPT, Cursor, VS Code (MCP) | [reachdog-mcp](https://github.com/reachdog/reachdog-mcp) -- or add the connector https://mcp.reach.dog/mcp |
| npm package `@reachdognpm/mcp` | [reachdog-npm](https://github.com/reachdog/reachdog-npm) |
| LangChain | [langchain-reachdog](https://github.com/reachdog/langchain-reachdog) |
| n8n | [reachdog-n8n-templates](https://github.com/reachdog/reachdog-n8n-templates) |
| Python and JavaScript examples | [title-cluster-api-examples](https://github.com/reachdog/title-cluster-api-examples) |

## Guides

- [Product categorization API](https://reach.dog/developers/product-categorization-api)
- [Attribute extraction from product titles](https://reach.dog/developers/product-attribute-extraction-api)
- [Keywords and buyer questions for a product](https://reach.dog/developers/product-keywords-and-buyer-questions-api)
- [Catalog enrichment, up to 500 products per call](https://reach.dog/developers/catalog-enrichment-api)
- [Reach Dog inside Claude and ChatGPT](https://reach.dog/developers/claude-and-chatgpt)
