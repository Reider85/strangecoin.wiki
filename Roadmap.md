## Roadmap

### Stage 2 — Network maturity: DONE (`v2.0.0-stage2`)
- [x] Noise XX transport, Ed25519 node identity, HELLO capabilities
- [x] Peer discovery, gossip, BIP-152 compact blocks, Erlay reconciliation
- [x] Rate limiting, peer scoring, 4 network fuzz targets

### Stage 3 — Storage and scalability: DONE (`v3.0.0-stage3`)
- [x] RocksDB storage engine, schema versioning, LevelDB migration removal
- [x] Indices (txid / height / contract), stateless validation witnesses
- [x] State pruning + archival mode, snapshot sync with commitments

### Stage 4 — Dev-experience + AI agents: DONE (`v4.0.0-stage4`)
- [x] JSON-RPC (`eth_*`, `sc_*`, `agent_*`), MCP server, ACP transport
- [x] HD wallet, Rust/TS/Python SDK, `cargo strangecoin`, one-command devnet
- [x] Explorer backend, testnet faucet, indexer + GraphQL, Prometheus metrics
- [x] Professional UI: 5 screens, design system, WCAG AA, i18n en/ru/zh
- [x] Residual + verification tracks: `S4-res-P01…P04`, `S4-VER-P01/P02`, `AI-P07…P09`, web UI (`S4-ui-P01…P04`) — DoD 20/20, tag `v4.0.0-stage4`

### Stage 5 — Advanced features
- [ ] Paymaster full implementation (real `agent_sponsorTx`), EIP-1559-style fee market
- [ ] Account abstraction (SCIP-0002), threshold-encrypted mempool

### Stage 6+ — Research and production
- [ ] TLA+ formal verification, ZK-VM integration
- [ ] Mainnet launch (gated behind [SCIP-0001](https://github.com/Reider85/strangecoin/blob/master/docs/SCIP/scip-0001-genesis-key-replacement.md))
