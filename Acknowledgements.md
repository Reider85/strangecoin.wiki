## Acknowledgements

Strangecoin stands on the shoulders of many open-source projects:

- **[Rust](https://www.rust-lang.org/)** & **[tokio](https://tokio.rs)** async runtime
- **[egui / eframe](https://github.com/emilk/egui)** — the GUI framework behind the professional UI
- **[snow](https://github.com/mcgoo/snow)** (Noise Protocol) & **[minisketch](https://github.com/sipa/minisketch)** (Erlay set reconciliation)
- **[wasmi](https://github.com/wasmi-labs/wasmi)** — in-protocol WASM VM
- **[RocksDB](https://rocksdb.org/)** via rust-rocksdb — storage engine
- secp256k1, blake3, aes-gcm, pbkdf2 — cryptographic primitives
- Bitcoin's P2P protocol design and BIP-style improvement proposals

Protocol design decisions are recorded as ADRs under [`docs/ADR/`](https://github.com/Reider85/strangecoin/tree/master/docs/ADR) and as SCIPs under [`docs/SCIP/`](https://github.com/Reider85/strangecoin/tree/master/docs/SCIP).

---

*Built with Rust, blake3, secp256k1, wasmi, Noise, MCP, ACP, and a refusal to ship "almost."*

**Star it · Fork it · Try to break it · Point your agents at it.**

If Strangecoin helped you learn or build, please [star the repo](https://github.com/Reider85/strangecoin/stargazers) — it really helps.
