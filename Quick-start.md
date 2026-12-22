## Quick start

### Prerequisites

- Rust 1.74+ (edition 2021)
- Cargo (comes with Rust)
- OpenSSL development headers

### Build and run

```bash
git clone https://github.com/Reider85/strangecoin.git
cd strangecoin
cargo build --release

# Run the node (professional UI)
cargo run --release

# Run headless (server mode)
cargo run --release -- --headless

# Expose the node as an MCP server over stdio
cargo run --release -- --headless --mcp-stdio
```

### One-command devnet for agents

```bash
# regtest node, 10 pre-funded agent wallets, instant mining
cargo run --release --bin sc -- devnet start
cargo strangecoin agent devnet        # SDK shortcut with N funded agents
```

### Point an agent at the node

```bash
# Python (LangChain / AutoGen / CrewAI)
pip install ./sdk/python

# TypeScript (no Rust toolchain needed)
npm install ./sdk/typescript

# Rust
cargo add --path crates/strangecoin-sdk
```

Cookbook and runnable examples: [`examples/agent_cookbook/`](https://github.com/Reider85/strangecoin/tree/master/examples/agent_cookbook). Devnet curl snippets: [`tools/devnet/curl-examples.sh`](https://github.com/Reider85/strangecoin/blob/master/tools/devnet/curl-examples.sh). Faucet runbook: [`tools/faucet/`](https://github.com/Reider85/strangecoin/tree/master/tools/faucet).
