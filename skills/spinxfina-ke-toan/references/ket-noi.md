# Kết nối MCP SpinxFina

## Cần có

- Máy chủ SpinxFina có endpoint `/mcp`. API nghe ở `http://127.0.0.1:8010`. Agent trên cloud cần địa chỉ HTTPS qua reverse proxy, ví dụ `https://ketoan.example.vn/mcp`.
- Một **khóa truy cập** 64 ký tự do quản trị cấp. Nên dùng khóa riêng cho agent với vai trò `intake`, `reconcile`, `reporter` hoặc `auditor`. Đặt khóa trong biến môi trường, không dán vào cuộc trò chuyện.

```sh
export SPINXFINA_TOKEN=<khóa 64 ký tự>
```

## Claude Code

```sh
claude mcp add --transport http spinxfina https://ketoan.example.vn/mcp \
  --header "Authorization: Bearer $SPINXFINA_TOKEN"
```

## Claude Desktop

Thêm vào `claude_desktop_config.json` (cần Node.js):

```json
{
  "mcpServers": {
    "spinxfina": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://ketoan.example.vn/mcp", "--header", "Authorization:${SPINXFINA_AUTH}"],
      "env": { "SPINXFINA_AUTH": "Bearer <khóa 64 ký tự>" }
    }
  }
}
```

## Codex (CLI, IDE, ứng dụng)

Trong `~/.codex/config.toml`:

```toml
[mcp_servers.spinxfina]
url = "https://ketoan.example.vn/mcp"
bearer_token_env_var = "SPINXFINA_TOKEN"
```

## OpenAI Responses API, Agents SDK

```json
{
  "type": "mcp",
  "server_label": "spinxfina",
  "server_url": "https://ketoan.example.vn/mcp",
  "headers": { "Authorization": "Bearer <khóa>" },
  "require_approval": "always"
}
```

## ChatGPT web, Claude.ai web

Connector trên web hiện chỉ nhận máy chủ có OAuth hoặc không xác thực. SpinxFina dùng khóa Bearer nên chưa kết nối trực tiếp được. Không mở endpoint không xác thực. Dùng Claude Code, Claude Desktop, Codex hoặc API trong lúc chờ hỗ trợ OAuth.

## Kiểm tra kết nối

```sh
curl -s https://ketoan.example.vn/mcp -H "Authorization: Bearer $SPINXFINA_TOKEN" \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Kết quả liệt kê tool theo vai trò của khóa. HTTP 401 là khóa sai. HTTP 403 `origin_not_allowed` là request gửi từ trình duyệt.
