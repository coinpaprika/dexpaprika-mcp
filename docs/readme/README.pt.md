# Servidor MCP da DexPaprika: dados de DEX no Claude e no Grok Build

[English](../../README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [简体中文](README.zh.md) | [Español](README.es.md) | Português | [Français](README.fr.md)

Conecte o servidor MCP da DexPaprika e consulte no Claude, no Grok Build (antigo Cursor) ou em outro cliente MCP preços de tokens, liquidez de pools, candles OHLCV e indicadores técnicos de muitas blockchains. Pergunte em português e o assistente responde em português.

```bash
claude mcp add --transport http dexpaprika https://mcp.dexpaprika.com/streamable-http
```

![DexPaprika MCP, Claude Code](https://raw.githubusercontent.com/coinpaprika/dexpaprika-mcp/main/assets/demo.gif)

## Como conectar

**Claude Desktop**

Abra Settings → Connectors → Add custom connector e cole este endereço:

```text
https://mcp.dexpaprika.com/sse
```

Em outros clientes MCP, adicione isto ao arquivo de configuração:

```json
{
  "mcpServers": {
    "dexpaprika": {
      "type": "streamable-http",
      "url": "https://mcp.dexpaprika.com/streamable-http"
    }
  }
}
```

Para executar na sua própria máquina (Node.js):

```bash
npx dexpaprika-mcp@latest
```

## O que você pode perguntar

- Qual é o preço do JUP na Solana e qual pool tem o maior volume?
- Compare em uma tabela a liquidez e o volume diário dos pools WETH/USDC na Base.
- Qual é o RSI horário do pool de WETH com maior volume na Ethereum?

## Planos e chave de API

Você pode começar sem criar uma conta. Algumas funções, como candles e indicadores por token e o detalhe de cada swap, exigem a sua própria chave de API de um plano pago. Coloque-a no cabeçalho Authorization da conexão, apenas a chave.

## Links

- [Página em português](https://mcp.dexpaprika.com/pt)
- [Lista completa de ferramentas (em inglês)](../../README.md#available-tools-20)
- [Documentação (em inglês)](https://docs.dexpaprika.com/ai-integration/mcp)
- [Obter uma chave gratuita](https://console.dexpaprika.com)
- [Preços (em inglês)](https://dexpaprika.com/api/pricing)
