# DexPaprika MCP 服务端：在 Claude 和 Grok Build 中查询 DEX 数据

[English](../../README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | 简体中文 | [Español](README.es.md) | [Português](README.pt.md) | [Français](README.fr.md)

连接 DexPaprika 的 MCP 服务端后，Claude、Grok Build（原 Cursor）等 MCP 客户端就能查询多条区块链上的代币价格、流动性池、OHLCV K 线和技术指标。用中文提问，助手会用中文回答。

```bash
claude mcp add --transport http dexpaprika https://mcp.dexpaprika.com/streamable-http
```

![DexPaprika MCP, Claude Code](https://raw.githubusercontent.com/coinpaprika/dexpaprika-mcp/main/assets/demo.gif)

## 连接方法

**Claude Desktop**

打开 Settings → Connectors → Add custom connector，粘贴以下地址：

```text
https://mcp.dexpaprika.com/sse
```

其他 MCP 客户端请在配置文件中添加以下内容：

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

在自己的电脑上运行（Node.js）：

```bash
npx dexpaprika-mcp@latest
```

## 提问示例

- Solana 上 JUP 代币现在的价格是多少？成交量最大的池子是哪个？
- 用表格对比 Base 上各个 WETH/USDC 池子的流动性和日成交量。
- 以太坊上 WETH 成交量最大的池子，小时级别的 RSI 是多少？

## 套餐与 API Key

无需注册账号即可开始。部分功能（代币级别的 OHLCV 和指标、逐笔兑换记录）需要您自己的付费套餐 API Key。在连接设置的 Authorization 请求头中只填写 Key 本身即可。

## 链接

- [中文介绍页](https://mcp.dexpaprika.com/zh)
- [完整工具列表（英文）](../../README.md#available-tools-20)
- [文档（英文）](https://docs.dexpaprika.com/ai-integration/mcp)
- [获取免费 Key](https://console.dexpaprika.com)
- [价格（英文）](https://dexpaprika.com/api/pricing)
