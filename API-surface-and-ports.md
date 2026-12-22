## API surface and ports

| Surface | Default port | Config | Notes |
|---|---|---|---|
| JSON-RPC HTTP (`eth_*`, `sc_*`) | 8545 | `[rpc] http_port` | axum, `docs/spec/rpc_api.md` |
| JSON-RPC WebSocket subscriptions | 8546 | `[rpc] ws_port` | EventBus-driven |
| Agent RPC (`agent_*`, 14 methods) | 9002 | `[rpc] agent_port` | loopback, challenge/signature auth, opt-in `agent_enabled` |
| Explorer REST (`/api/v1/…`) | 8547 | `[explorer]` | read-only, OpenAPI in `docs/spec/explorer_api.yaml` |
| Indexer GraphQL | 8550 | `[indexer]` | queries + WS subscriptions |
| Metrics (Prometheus `/metrics`) | 9595 | `[metrics]` | opt-in, `enabled=false` by default |
| MCP | stdio | `--mcp-stdio` | HTTP+SSE variant via Noise-XX |
| Faucet | loopback | `tools/faucet/` | `POST /fund`, `GET /status` |
