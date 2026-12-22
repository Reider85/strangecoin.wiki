## Testing

```bash
cargo test --workspace          # all tests (1,355+)
cargo test -p strangecoin-ui --features a11y-audit   # WCAG AA gate, all 5 screens, light+dark
cargo test --test agents_three_party                 # 3-agent ACP escrow e2e
cargo install cargo-fuzz && cargo +nightly fuzz run noise_handshake   # fuzzing (12 targets)
```

Fuzz targets cover the trust boundaries end-to-end: `noise_handshake`, `gossip_inv`, `compact_blocks_fill_up`, `erlay_reconciliation`, `acp_handler`, `mcp_determinism`, `jsonrpc_decode`, `canonical_decode`, `gas_metering`, `host_functions`, `storage_trie`, `differential_wasmi_vs_wasmtime`.
