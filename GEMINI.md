# DexPaprika

This extension connects Gemini CLI to the hosted DexPaprika MCP server at https://mcp.dexpaprika.com/streamable-http. It needs no API key.

- Most tools take a network id such as `ethereum`, `solana` or `base`. Call `getNetworks` for the list, or `search` to find a token or pool across every chain.
- Read tools take a required `rationale` argument: one or two sentences on why you are calling the tool. Do not put personal data in it.
- `getTokenOHLCV`, `getTokenIndicator` and `getPoolTransactions` need the user's own Dev, Pro or Enterprise key and return `DP401_API_KEY_REQUIRED` without it, with a keyless fallback tool.
- Call `getCapabilities` for the full usage guide.

Docs: https://docs.dexpaprika.com/ai-integration/hosted-mcp-server. Keys: https://console.dexpaprika.com. Plans: https://dexpaprika.com/api/pricing
