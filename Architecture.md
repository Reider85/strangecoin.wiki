## Architecture

![Strangecoin layered architecture](https://raw.githubusercontent.com/Reider85/strangecoin/master/assets/architecture.png)

**Pure core, impure shell.** `strangecoin-core` has zero I/O — no `tokio`, no `std::net`, no `std::fs`, enforced by CI source-gates — so the consensus rules can be reasoned about, fuzzed, and embedded without dragging a runtime or a database with them. Every other crate is a thin shell that pulls from the core.

| Crate | Role |
|---|---|
| `strangecoin-core` | Pure consensus: PoW retargeting + MTP, fork choice, state trie, `StateWitness`, gas metering, WASM VM (wasmi, 13 host functions), blake3 / secp256k1 / bech32 |
| `strangecoin-net` | Noise XX (snow), ChaCha20-Poly1305 framing, Ed25519 `node_id`, HELLO capabilities, DNS seeds + ADDR gossip, INV announcements, BIP-152 compact blocks, Erlay (minisketch + mincut), token-bucket rate limiting, peer scoring + bans, ACP `0x0E`–`0x11` |
| `strangecoin-storage` | RocksDB column families, `KeyPrefix` schema + `SCHEMA_VERSION`, txid/height/contract indices, LevelDB→RocksDB migration, height-window pruning + archival mode, snapshot sync with commitment verification |
| `strangecoin-api` | JSON-RPC `eth_*`/`sc_*` + WS, `agent_*` server, Explorer REST |
| `strangecoin-mcp` | MCP server: 7 tools, 4 resources, signing, auth |
| `strangecoin-sdk` | Rust SDK: `RpcClient`, `Wallet`/`InMemorySigner`, `ContractFactory`, `AgentWallet`/`McpClient`/`AcpClient`, `devnet_core` |
| `strangecoin-cli` | `cargo strangecoin` CLI: `new` / `test` / `deploy` / `verify` / `fuzz` / `agent devnet` |
| `strangecoin-wallet` | HD wallet: BIP-39/44, keystore, xpub, offline signing, Ledger (feature) |
| `strangecoin-indexer` | EventBus-driven RocksDB index + GraphQL + TOML subgraphs |
| `strangecoin-ui` | Professional egui UI: 5 screens, tokens, 14 components, i18n, a11y gate |
| `strangecoin-vm-wasm` | WASM smart contracts (wasmi) |

`src/` hosts the binary and orchestration: `BlockchainFacade`, mempool, network interface, config, governance, faucet service, devnet core, metrics exporter, and the thin `GuiApp`/`StranglerLauncher`.
