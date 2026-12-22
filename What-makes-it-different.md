## What makes it different

Most "learn blockchain" tutorials end at a 200-line `Block` struct. Strangecoin goes further and ships, in a single Cargo workspace:

- a **PoW blockchain** with persistent RocksDB storage, state pruning and snapshot sync
- a **tokio-driven P2P layer** — Noise XX handshake, gossip, BIP-152 compact blocks, Erlay reconciliation, peer scoring, token-bucket rate limiting
- an **in-protocol WASM virtual machine** (wasmi) with gas metering and 13 host functions
- **stateless validation** — `StateWitness` wire format + node light path
- an **MCP server + ACP transport + agent SDK + explorer + faucet + indexer** — the full AI-agent-native surface
- a **professional desktop UI** with an accessibility gate, plus comprehensive **ADR + SCIP governance trail** — every non-trivial decision is recorded

---
