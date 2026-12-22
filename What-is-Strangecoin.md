## What is Strangecoin?

Strangecoin is a **full cryptocurrency written from scratch in Rust** — and **a cryptocurrency for AI agents**. It is not a fork of any existing coin: the address format (`rsc1` bech32), chain IDs, genesis block, consensus parameters, network protocol and improvement process are all native to this project.

The workspace is now **11 crates, ~95,000 lines of Rust, 1,355+ tests** spanning six delivered stages: PoW consensus, a WASM virtual machine, Noise-encrypted P2P networking with Erlay, a RocksDB storage engine with stateless witnesses and snapshot sync — and, as of Stage 4, the complete developer and AI-agent surface: MCP server, ACP transport, `eth_*`/`sc_*`/`agent_*` JSON-RPC, Rust/TypeScript/Python SDK, one-command devnet, block explorer backend, testnet faucet, indexer with GraphQL, Prometheus metrics, and a professional 5-screen desktop UI.
