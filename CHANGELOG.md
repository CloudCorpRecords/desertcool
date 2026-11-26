# Changelog

## 0.1.0 (2026-10-28)

- First release: a forwarding client for the hosted El Paso Air referral MCP server. The 2 served tools of the labelled subset are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `get_service_info`, `check_service_area`. Each tool's `title` is served exactly as captured. The upstream's `request_service` booking tool is not part of this package.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `desertcool error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The upstream endpoint can be overridden via `DESERTCOOL_MCP_URL`. The upstream record declares no headers and the capture was taken keyless, so no auth header is ever sent.
