## Prompt-by-prompt implementation coverage

The stage prompts live in [`analytics/`](https://github.com/Reider85/strangecoin/tree/master/analytics). Status below is verified against the code (crate/file paths are real), not aspirational.

### Stage 2 — network maturity (`prompt-stage2.md`, S2-P01…S2-P24)

| Prompts | Scope | Status | Where |
|---|---|---|---|
| S2-P01–P04 | ADR-0020 Noise, ADR-0021 Erlay, ADR-0022 peer scoring, ADR-0023 rate limiting | Done | `docs/ADR/0020…0023`, `crates/strangecoin-net/` |
| S2-P05–P06 | `crates/strangecoin-net/` workspace + strangler migration of `network/*` | Done | `crates/strangecoin-net/` |
| S2-P07–P09 | Noise XX handshake (snow), ChaCha20-Poly1305 framing, Ed25519 `node_id` | Done | `crates/strangecoin-net/src/noise/` |
| S2-P10–P12 | HELLO capabilities, peer discovery (seeds + DNSSEC + ADDR gossip), peer_store / manager / pool split | Done | `crates/strangecoin-net/src/protocol/hello.rs`, `src/peer/` |
| S2-P13–P15 | Gossip INV, BIP-152 compact blocks, Erlay reconciliation (minisketch + mincut + fallback) | Done | `crates/strangecoin-net/src/gossip/` |
| S2-P16–P17 | Token-bucket rate limiting, peer scoring + ban expiry | Done | `crates/strangecoin-net/src/rate_limiter.rs`, `src/peer/` |
| S2-P18–P19 | Deprecated message cleanup, async migration to tokio | Done | `crates/strangecoin-net/src/` |
| S2-P20 | Shadow network replay tooling (optional) | Done (tooling) | `scripts/` |
| S2-P21–P24 | 4 new fuzz targets, Stage 2 e2e tests, invariant regression, tag `v2.0.0-stage2` | Done | `fuzz/`, `tests/`, release |

### Stage 3 — storage and scalability (`prompt-stage3.md`, S3-P01…S3-P15)

| Prompts | Scope | Status | Where |
|---|---|---|---|
| S3-P01–P03 | ADR-0024 storage schema, ADR-0025 state pruning, ADR-0026 snapshot sync | Done | `docs/ADR/0024…0026` |
| S3-P04–P06 | `crates/strangecoin-storage/`, `KeyPrefix` + schema versioning, `RocksDbEngine` | Done | `crates/strangecoin-storage/src/{schema,rocks}.rs` |
| S3-P07–P08 | Monolith migration to storage crate, LevelDB→RocksDB migration, rusty-leveldb removed | Done | `crates/strangecoin-storage/src/`, `examples/migrate_leveldb.rs` |
| S3-P09 | Indices: txid→(height,index), height→hash, contract→storage_root | Done | `crates/strangecoin-storage/src/schema.rs` |
| S3-P10 | Batch validation microbench + crash-recovery suite + cache hardening | Done | `crates/strangecoin-storage/` |
| S3-P11 | Stateless validation: `StateWitness` wire format + node light path + e2e | Done | `crates/strangecoin-core/src/state/witness.rs` |
| S3-P12 | State pruning: height-window + archival mode + expiry markers | Done | `crates/strangecoin-storage/src/pruning.rs` |
| S3-P13 | Snapshot sync: export/import CLI + commitment verification + new-node sync test | Done | `crates/strangecoin-storage/src/snapshot.rs` |
| S3-P14–P15 | Invariant regression, threat model, Changelog 3.0.0, tag `v3.0.0-stage3` | Done | release |

### Stage 4 — dev-experience + AI agents (`prompt-stage4.md`, S4-core-P01…P08, AI-P05/P06, UI-P01…P05)

| Prompts | Scope | Status | Where |
|---|---|---|---|
| S4-core-P01 | JSON-RPC 2.0 server (`eth_*` + `sc_*`) wired into the node | Done | `crates/strangecoin-api/`, `docs/spec/rpc_api.md` |
| S4-core-P02 | HD wallet BIP-39/44 + SLIP-44 coin type + CLI wallet commands + Ledger feature | Done | `crates/strangecoin-wallet/`, `docs/SLIP44-registration.md` |
| S4-core-P03 | `cargo-strangecoin` SDK + core lib | Done | `crates/strangecoin-sdk/`, `crates/strangecoin-cli/`, `docs/spec/sdk.md` |
| S4-core-P04 | Local devnet (anvil-analog) + instant mining + fork | Done | `sc devnet …`, `docs/spec/devnet.md`, `tools/devnet/` |
| S4-core-P05 | Block explorer backend (read API + events) | Done | `crates/strangecoin-api/src/explorer/`, `docs/spec/explorer_api.yaml` |
| S4-core-P06 | Testnet faucet (service + rate limit + captcha) | Done | `src/faucet/`, `docs/spec/faucet.md` |
| S4-core-P07 | Indexer + GraphQL + agent-activity indexing | Done | `crates/strangecoin-indexer/`, `docs/spec/indexer.md` |
| S4-core-P08 | Metrics (Prometheus) + OpenTelemetry tracing | Done | `src/metrics_otel.rs`, `docs/spec/metrics.md` |
| AI-P05 | Agent SDK (Rust + TS + Python) + agent devnet + 3-agent e2e | Done | `crates/strangecoin-sdk/`, `sdk/`, `tests/agents_three_party.rs` |
| AI-P06 | Live wiring of `agent_*` JSON-RPC into the node (honesty closeout) | Done | `crates/strangecoin-api/src/`, `tests/agent_rpc.rs` |
| UI-P01–P05 | ADR-0031 + design system + 5 egui screens + strangler closeout + a11y audit | Done | `crates/strangecoin-ui/`, `docs/spec/ui_professional.md` |

**Closed in `prompt-stage4.md`**: `AI-P07` MCP hardening, `AI-P08` real EscrowVault settlement, `AI-P09` ACP/MCP SDK bindings, `S4-ui-P01`…`P04` web explorer SPA / Agent Console / faucet web UI / design system 2.0, `S4-res-P01`…`P04` snapshot sync P2P wire / witness relay / stateless VM verification / ops packaging, `S4-VER-P01`/`P02` invariant regression + DoD verification for the `v4.0.0-stage4` tag. Evidence: [`docs/stage4/STAGE4_SUMMARY.md`](https://github.com/Reider85/strangecoin/blob/master/docs/stage4/STAGE4_SUMMARY.md), [`analytics/BACKLOG.md`](https://github.com/Reider85/strangecoin/blob/master/analytics/BACKLOG.md) §4 and the Changelog 4.0.0 section.
