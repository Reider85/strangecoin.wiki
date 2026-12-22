## Stage 4 — what shipped

Stage 4 (dev-experience + AI agents) core and extension tracks are **implemented and closed** (Changelog 4.0.0, unreleased — no `v4.0.0-stage4` tag until all DoD criteria pass). Highlights:

| Component | Crate / path | Details |
|---|---|---|
| JSON-RPC server | `crates/strangecoin-api/` | `eth_*` + `sc_*` on axum, HTTP `:8545` + WS `:8546`, `ChainBackend` over `BlockchainFacade`, EventBus-driven WS subscriptions, opt-in `[rpc]` config |
| Agent RPC | `crates/strangecoin-api/` | 14 live `agent_*` methods, loopback `:9002`, challenge/signature sessions, `ActivityIndex` (typed error `-32017` without indexer) |
| MCP server | `crates/strangecoin-mcp/` | 7 tools, 4 resources, Ed25519-signed responses, stdio + HTTP/SSE, `--mcp-stdio` |
| ACP transport | `crates/strangecoin-net/src/protocol/acp.rs` | Messages `0x0E`–`0x11`, escrow calldata codec, replay protection, `NoopEscrowVault` stub until AI-P08 |
| HD wallet | `crates/strangecoin-wallet/` | BIP-39 (en + ru), BIP-44 `m/44'/1234'/…`, xpub watch-only, AES-GCM/PBKDF2 keystore, offline CLI signing, feature-gated Ledger |
| SDK + CLI | `crates/strangecoin-sdk/`, `crates/strangecoin-cli/` | `cargo strangecoin new\|test\|deploy\|verify\|fuzz`, async `RpcClient`, `Wallet`/`InMemorySigner`, `ContractFactory`, `contract_abi!`, `devnet_core` |
| Devnet | `sc devnet start\|mine\|fork` | Isolated regtest node (network_id 3), loopback-only RPC, 10 deterministic accounts × 1000 SC, instant mining, commitment-verified fork-from-snapshot |
| Explorer backend | `crates/strangecoin-api/src/explorer/` | Read-only REST `:8547`, `/api/v1/{blocks,txs,addresses,contracts,events,search}`, cursor pagination, rate limiting, CORS allowlist, OpenAPI contract |
| Testnet faucet | `src/faucet/`, `tools/faucet/` | Dedicated HD hot wallet, `POST /fund` / `GET /status`, per-IP/per-address daily quotas in RocksDB, server-side captcha, `faucet fund-agent --count N`; mainnet config fails closed |
| Indexer + GraphQL | `crates/strangecoin-indexer/` | Separate RocksDB (node schema untouched), EventBus ingestion with idempotent reindex and reorg rollback, real ACP/batch/faucet activity, GraphQL `:8550` (`async-graphql 7.0.17`), TOML subgraph mapping |
| Metrics | `src/metrics_otel.rs` | Opt-in `[metrics]` Prometheus `/metrics` `:9595`, peer/mempool/chain/storage/RPC/MCP/ACP series, EventBus counters, `metrics-otel` tracing bridge, Grafana stub |
| Professional UI | `crates/strangecoin-ui/` | 5 screens, design tokens, 14 components, i18n en/ru/zh (254 keys), deterministic WCAG AA gate, headless backend seams |
| Agent SDK | `crates/strangecoin-sdk/`, `sdk/typescript/`, `sdk/python/` | `AgentWallet` / `McpClient` / `AcpClient` / `AgentClient`; TS via `ts-rs` types; Python with LangChain/AutoGen/CrewAI wrappers; agent cookbook + 3-agent e2e |

**Honest limitations** (recorded, never fabricated): receipts/logs are tip-only; historical calls are typed as unsupported; `agent_sponsorTx` is a Stage 5 stub; ACP production settlement waits for AI-P08; the TS SDK is not verified locally (CI-only); the WAT contract template stands in for an unverified Rust→wasm32 binary path.
