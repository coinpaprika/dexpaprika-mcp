# Serveur MCP DexPaprika : les données des DEX dans Claude et Grok Build

[English](../../README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [简体中文](README.zh.md) | [Español](README.es.md) | [Português](README.pt.md) | Français

Connectez le serveur MCP DexPaprika et consultez depuis Claude, Grok Build (ex-Cursor) ou un autre client MCP les prix des tokens, la liquidité des pools, les bougies OHLCV et les indicateurs techniques de nombreuses blockchains. Posez vos questions en français, l'assistant répond en français.

```bash
claude mcp add --transport http dexpaprika https://mcp.dexpaprika.com/streamable-http
```

![DexPaprika MCP, Claude Code](https://raw.githubusercontent.com/coinpaprika/dexpaprika-mcp/main/assets/demo.gif)

## Connexion

**Claude Desktop**

Ouvrez Settings → Connectors → Add custom connector et collez cette adresse :

```text
https://mcp.dexpaprika.com/sse
```

Pour les autres clients MCP, ajoutez ceci au fichier de configuration :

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

Pour l'exécuter sur votre machine (Node.js) :

```bash
npx dexpaprika-mcp@latest
```

## Exemples de questions

- Quel est le prix du JUP sur Solana et quel pool a le plus gros volume ?
- Compare dans un tableau la liquidité et le volume quotidien des pools WETH/USDC sur Base.
- Quel est le RSI horaire du pool WETH avec le plus gros volume sur Ethereum ?

## Forfaits et clé d'API

Vous pouvez commencer sans créer de compte. Certaines fonctions, comme les bougies et indicateurs par token et le détail de chaque swap, nécessitent votre propre clé d'API d'un forfait payant. Placez-la dans l'en-tête Authorization de la connexion, la clé seule.

## Liens

- [Page en français](https://mcp.dexpaprika.com/fr)
- [Liste complète des outils (en anglais)](../../README.md#available-tools-20)
- [Documentation (en anglais)](https://docs.dexpaprika.com/ai-integration/mcp)
- [Obtenir une clé gratuite](https://console.dexpaprika.com)
- [Tarifs (en anglais)](https://dexpaprika.com/api/pricing)
