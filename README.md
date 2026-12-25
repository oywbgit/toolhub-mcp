# WebSwiftKit ToolHub — MCP Server

[![WebSwiftKit ToolHub MCP connector](https://glama.ai/mcp/connectors/com.webswiftkit/toolhub/badges/score.svg)](https://glama.ai/mcp/connectors/com.webswiftkit/toolhub)

Remote MCP server for [WebSwiftKit 迅网工具箱](https://webswiftkit.com). 17 free text and developer
tools behind a single Streamable HTTP endpoint — no API key, no sign-up, no side effects.

- **Endpoint:** `https://webswiftkit.com/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0, `application/json` responses)
- **Auth:** none
- **Registry name:** `com.webswiftkit/toolhub`
- **Landing page:** https://webswiftkit.com/zh/mcp · [EN](https://webswiftkit.com/en/mcp)

## Add it to a client

Claude Desktop (`claude_desktop_config.json`) / any client that reads the same shape:

```json
{
  "mcpServers": {
    "webswiftkit": {
      "type": "http",
      "url": "https://webswiftkit.com/mcp"
    }
  }
}
```

Claude Code:

```bash
claude mcp add --transport http webswiftkit https://webswiftkit.com/mcp
```

Cursor (`.cursor/mcp.json`):

```json
{ "mcpServers": { "webswiftkit": { "url": "https://webswiftkit.com/mcp" } } }
```

Cline: Remote Servers → URL above, transport `Streamable HTTP`.
Continue (`config.json`): `{ "mcpServers": [{ "name": "webswiftkit", "type": "streamable-http", "url": "https://webswiftkit.com/mcp" }] }`
stdio-only clients: `npx -y mcp-remote https://webswiftkit.com/mcp`

## Tools (17)

| Tool | Purpose |
| --- | --- |
| `url_codec` | URL percent-encoding / decoding |
| `base64_codec` | Base64 encode / decode (URL-safe and unpadded accepted) |
| `base32_codec` | RFC 4648 Base32 encode / decode |
| `hash_text` | md5, sha1, sha256, sha512, crc32 |
| `uuid_generate` | Random UUID v4, batch, upper-case, braces |
| `json_format` | JSON pretty-print / minify / validate |
| `time_convert` | Unix seconds or millis ↔ ISO 8601 in any IANA timezone |
| `text_stats` | Characters, UTF-8 bytes, words, lines, substring count |
| `text_dedupe` | Line dedupe, order preserved |
| `text_sort` | Line sort: numeric, case-insensitive, dedupe |
| `text_cleanup` | Drop blank lines, collapse to one line, trim lines |
| `text_case` | camel / snake / kebab / pascal / CONSTANT / title |
| `morse_codec` | Morse code encode / decode |
| `password_generate` | Strong passwords, per-character-set guarantees |
| `serial_generate` | Incremental serials with zero padding and prefix/suffix |
| `text_reverse` | Reverse characters or lines (UTF-8 safe) |
| `list_site_tools` | Site tool catalogue with clickable page URLs |

Full JSON Schemas: `POST /mcp` with `{"jsonrpc":"2.0","id":1,"method":"tools/list"}`, or read
[`.well-known/mcp/server-card.json`](https://webswiftkit.com/.well-known/mcp/server-card.json).

## Behaviour and limits

- Every tool is pure computation on the input text: nothing is written to disk, nothing is fetched
  from a third party, and results come back as `text` content blocks.
- Stateless: no `Mcp-Session-Id` is issued, so requests may land on any worker.
- `GET /mcp` answers 405 by design — the server never opens a server-initiated SSE stream.
- Budget: 120 requests/minute per IP, 512 KB request body. Over budget returns JSON `429` with
  `Retry-After`.
- Access logs keep IP, path and status only; the text you send is not logged.

## Quick check

```bash
curl -sS -X POST https://webswiftkit.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## 中文简介

迅网工具箱的 MCP 服务：一个 Streamable HTTP 端点，把站内 17 个免费工具（URL/Base64/Base32 编解码、
哈希、UUID、JSON 格式化、时间戳转换、文本统计/去重/排序/整理/命名风格、摩斯电码、密码与流水号生成、
站内工具目录）交给 Claude、Cursor、Cline 等 AI 客户端直接调用。无需密钥、无状态、零副作用。

## License

Server implementation is closed-source; this repository documents the public interface. The tools
themselves are free to use through the endpoint above.
