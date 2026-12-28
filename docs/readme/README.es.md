# Servidor MCP de DexPaprika: datos de DEX en Claude y Grok Build

[English](../../README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [简体中文](README.zh.md) | Español | [Português](README.pt.md) | [Français](README.fr.md)

Conecta el servidor MCP de DexPaprika y consulta desde Claude, Grok Build (antes Cursor) u otro cliente MCP precios de tokens, liquidez de pools, velas OHLCV e indicadores técnicos de muchas blockchains. Pregunta en español y el asistente te responde en español.

```bash
claude mcp add --transport http dexpaprika https://mcp.dexpaprika.com/streamable-http
```

![DexPaprika MCP, Claude Code](https://raw.githubusercontent.com/coinpaprika/dexpaprika-mcp/main/assets/demo.gif)

## Cómo conectarlo

**Claude Desktop**

Abre Settings → Connectors → Add custom connector y pega esta dirección:

```text
https://mcp.dexpaprika.com/sse
```

En otros clientes MCP, añade esto al archivo de configuración:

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

Para ejecutarlo en tu propio equipo (Node.js):

```bash
npx dexpaprika-mcp@latest
```

## Qué puedes preguntar

- ¿Cuál es el precio de JUP en Solana y qué pool tiene más volumen?
- Compara en una tabla la liquidez y el volumen diario de los pools WETH/USDC en Base.
- ¿Cuál es el RSI horario del pool de WETH con más volumen en Ethereum?

## Planes y clave de API

Puedes empezar sin crear una cuenta. Algunas funciones, como las velas e indicadores por token y el detalle de cada swap, necesitan tu propia clave de API de un plan de pago. Ponla en la cabecera Authorization de la conexión, solo la clave.

## Enlaces

- [Página en español](https://mcp.dexpaprika.com/es)
- [Lista completa de herramientas (en inglés)](../../README.md#available-tools-20)
- [Documentación (en inglés)](https://docs.dexpaprika.com/ai-integration/mcp)
- [Obtener una clave gratuita](https://console.dexpaprika.com)
- [Precios (en inglés)](https://dexpaprika.com/api/pricing)
