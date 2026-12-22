# Strangecoin

**Production-grade Layer-1 blockchain in Rust for AI agents — MCP-native, ACP-native, Noise-encrypted P2P, WASM smart contracts, Erlay, JSON-RPC, HD wallet, devnet, indexer, faucet, professional UI.**

> **Full documentation lives here.** The repository root [`README.md`](https://github.com/Reider85/strangecoin/blob/master/README.md) is a short landing page; this file is the complete, prompt-verified documentation.

![Strangecoin node session — professional UI (30 s demo)](https://raw.githubusercontent.com/Reider85/strangecoin/master/assets/strangecoin-demo.gif)

*30-second demo of the Stage 4 professional UI (`strangecoin-ui`): auth gate → node dashboard (live blocks, BIP-152 compact blocks, Erlay reconciliation) → wallet send → tx detail with witness proof → indexed ACP agent activity → settings with dark/light themes. A full-quality version: [`assets/strangecoin-demo.mp4`](https://github.com/Reider85/strangecoin/blob/master/assets/strangecoin-demo.mp4).*

[![CI](https://github.com/Reider85/strangecoin/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Reider85/strangecoin/actions/workflows/ci.yml)
[![Release](https://github.com/Reider85/strangecoin/actions/workflows/release.yml/badge.svg)](https://github.com/Reider85/strangecoin/actions/workflows/release.yml)
[![Nightly](https://github.com/Reider85/strangecoin/actions/workflows/nightly.yml/badge.svg?branch=master)](https://github.com/Reider85/strangecoin/actions/workflows/nightly.yml)
[![GitHub release](https://img.shields.io/github/v/release/Reider85/strangecoin?include_prereleases&label=version)](https://github.com/Reider85/strangecoin/releases)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/Reider85/strangecoin/blob/master/LICENSE)
[![Rust](https://img.shields.io/badge/rust-1.74%2B-orange.svg)](https://www.rust-lang.org)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-green.svg)](https://github.com/Reider85/strangecoin/wiki/Quick-start)
[![Testnet Only](https://img.shields.io/badge/status-testnet--only-FFB347)](https://github.com/Reider85/strangecoin/blob/master/docs/SCIP/scip-0001-genesis-key-replacement.md)
[![AI-Agent Ready](https://img.shields.io/badge/AI--agent-MCP%20%7C%20ACP%20%7C%20JSON--RPC-blueviolet)](https://github.com/Reider85/strangecoin/blob/master/docs/ADR/0028-strangecoin-as-cryptocurrency-for-ai-agents.md)
[![GitHub stars](https://img.shields.io/github/stars/Reider85/strangecoin?style=social)](https://github.com/Reider85/strangecoin/stargazers)
[![GitHub downloads](https://img.shields.io/github/downloads/Reider85/strangecoin/total?label=downloads)](https://github.com/Reider85/strangecoin/releases)

---

> **TESTNET-ONLY — BURNED GENESIS KEY** (`BUG-S0-015` / [SCIP-0001](https://github.com/Reider85/strangecoin/blob/master/docs/SCIP/scip-0001-genesis-key-replacement.md))
>
> Strangecoin is currently **testnet-only**. The genesis allocation was historically controlled by a key derived from a **public** seed string — that key is **burned**. Do not send real value. Mainnet is impossible until SCIP-0001 replaces the genesis key with an offline-generated one.

---

## Table of contents

1. [What is Strangecoin?](https://github.com/Reider85/strangecoin/wiki/What-is-Strangecoin)
2. [Built for AI agents](https://github.com/Reider85/strangecoin/wiki/Built-for-AI-agents)
3. [What makes it different](https://github.com/Reider85/strangecoin/wiki/What-makes-it-different)
4. [Stage 4 — what shipped](https://github.com/Reider85/strangecoin/wiki/Stage-4-what-shipped)
5. [Quick start](https://github.com/Reider85/strangecoin/wiki/Quick-start)
6. [API surface and ports](https://github.com/Reider85/strangecoin/wiki/API-surface-and-ports)
7. [Testing](https://github.com/Reider85/strangecoin/wiki/Testing)
8. [Architecture](https://github.com/Reider85/strangecoin/wiki/Architecture)
9. [Prompt-by-prompt implementation coverage](https://github.com/Reider85/strangecoin/wiki/Prompt-by-prompt-implementation-coverage)
10. [Roadmap](https://github.com/Reider85/strangecoin/wiki/Roadmap)
11. [Documentation map](https://github.com/Reider85/strangecoin/wiki/Documentation-map)
12. [Contributing](https://github.com/Reider85/strangecoin/wiki/Contributing)
13. [Star history](https://github.com/Reider85/strangecoin/wiki/Star-history)
14. [Support](https://github.com/Reider85/strangecoin/wiki/Support)
15. [License](https://github.com/Reider85/strangecoin/wiki/License)
16. [Acknowledgements](https://github.com/Reider85/strangecoin/wiki/Acknowledgements)

---
