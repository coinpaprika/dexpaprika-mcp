# DexPaprika MCPサーバー：ClaudeやGrok BuildでDEXデータを取得

[English](../../README.md) | 日本語 | [한국어](README.ko.md) | [简体中文](README.zh.md) | [Español](README.es.md) | [Português](README.pt.md) | [Français](README.fr.md)

DexPaprikaのMCPサーバーを接続すると、ClaudeやGrok Build（旧Cursor）などのMCPクライアントから、数多くのブロックチェーンのトークン価格、プールの流動性、OHLCV、テクニカル指標を取得できます。日本語で質問すれば、アシスタントが日本語で答えます。

```bash
claude mcp add --transport http dexpaprika https://mcp.dexpaprika.com/streamable-http
```

![DexPaprika MCP, Claude Code](https://raw.githubusercontent.com/coinpaprika/dexpaprika-mcp/main/assets/demo.gif)

## 接続方法

**Claude Desktop**

Settings → Connectors → Add custom connector を開き、次のURLを貼り付けます。

```text
https://mcp.dexpaprika.com/sse
```

その他のMCPクライアントでは、設定ファイルに次の内容を追加します。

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

自分のマシンで動かす場合（Node.js）：

```bash
npx dexpaprika-mcp@latest
```

## 質問の例

- SolanaのJUPトークンの価格と、取引量が最も多いプールを教えてください。
- BaseのWETH/USDCプールの流動性と一日の取引量を、表で比較してください。
- EthereumでWETHの取引量が最も多いプールの、一時間足のRSIを教えてください。

## 料金とAPIキー

アカウントを作成しなくても使い始められます。トークン単位のOHLCVと指標、個別のスワップ履歴など、一部の機能には有料プランのご自身のAPIキーが必要です。キーは接続設定の Authorization ヘッダーに、キーの文字列だけを指定します。

## リンク

- [日本語の案内ページ](https://mcp.dexpaprika.com/ja)
- [全ツールの一覧（英語）](../../README.md#available-tools-20)
- [ドキュメント（英語）](https://docs.dexpaprika.com/ai-integration/mcp)
- [無料キーを取得](https://console.dexpaprika.com)
- [料金（英語）](https://dexpaprika.com/api/pricing)
