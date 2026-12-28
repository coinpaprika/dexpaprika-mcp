# DexPaprika MCP 서버: Claude와 Grok Build에서 DEX 데이터 조회

[English](../../README.md) | [日本語](README.ja.md) | 한국어 | [简体中文](README.zh.md) | [Español](README.es.md) | [Português](README.pt.md) | [Français](README.fr.md)

DexPaprika MCP 서버를 연결하면 Claude, Grok Build(구 Cursor) 등 MCP 클라이언트에서 여러 블록체인의 토큰 가격, 풀 유동성, OHLCV, 기술적 지표를 조회할 수 있습니다. 한국어로 질문하면 어시스턴트가 한국어로 답합니다.

```bash
claude mcp add --transport http dexpaprika https://mcp.dexpaprika.com/streamable-http
```

![DexPaprika MCP, Claude Code](https://raw.githubusercontent.com/coinpaprika/dexpaprika-mcp/main/assets/demo.gif)

## 연결 방법

**Claude Desktop**

Settings → Connectors → Add custom connector를 열고 다음 주소를 붙여 넣으세요.

```text
https://mcp.dexpaprika.com/sse
```

다른 MCP 클라이언트에서는 설정 파일에 다음 내용을 추가하세요.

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

내 컴퓨터에서 직접 실행하려면 (Node.js):

```bash
npx dexpaprika-mcp@latest
```

## 질문 예시

- 솔라나의 JUP 토큰 가격과 거래량이 가장 많은 풀을 알려 주세요.
- Base의 WETH/USDC 풀들의 유동성과 일일 거래량을 표로 비교해 주세요.
- 이더리움에서 WETH 거래량이 가장 많은 풀의 한 시간 봉 RSI를 알려 주세요.

## 요금제와 API 키

계정을 만들지 않아도 시작할 수 있습니다. 토큰 단위 OHLCV와 지표, 개별 스왑 내역 등 일부 기능에는 유료 플랜의 본인 API 키가 필요합니다. 키는 연결 설정의 Authorization 헤더에 키 값만 넣으면 됩니다.

## 링크

- [한국어 안내 페이지](https://mcp.dexpaprika.com/ko)
- [전체 도구 목록 (영어)](../../README.md#available-tools-20)
- [문서 (영어)](https://docs.dexpaprika.com/ai-integration/mcp)
- [무료 키 받기](https://console.dexpaprika.com)
- [요금제 (영어)](https://dexpaprika.com/api/pricing)
