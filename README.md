# Vesper by SypherScore (Open Tools, MCP & Perp DEX Benchmarks)

Non-custodial hosted trading bots, cross-venue delta-neutral execution, and open-source Cost per $1M Volume (CPM) auditing tools for perpetual DEXs.

- **Website:** https://sypherscore.com/vesper ([中文](https://sypherscore.com/zh/vesper) | [한국어](https://sypherscore.com/ko/vesper) | [日本語](https://github.com/sdsaw3/vesper-by-sypherscore/blob/main/README_JA.md))
- **DeFiLlama Interface Ranking:** [#19 globally among 122 perp interfaces ($1.26B+ verified cumulative volume)](https://defillama.com/protocol/vesper-by-sypherscore)
- **Public Read-Only MCP Server:** `https://sypherscore.com/mcp` (Official MCP Registry ID: `com.sypherscore/vesper`, zero auth, zero keys)
- **Pricing & Custody:** $0/month subscription, 0% profit share, trade-only API or session keys (zero withdrawal permissions), 100% of exchange points stay on your wallet.

## Open-Source Repositories

| Repository | Purpose |
|---|---|
| [vesper-by-sypherscore](https://github.com/sdsaw3/vesper-by-sypherscore) | Architecture docs, live venue guides (EN / ZH / KO), and non-custodial security model across 10 perp DEXs |
| [vesper-sypherscore-mcp](https://github.com/sdsaw3/vesper-sypherscore-mcp) | Zero-dependency Python read-only MCP server (29-exchange funding spreads, QFEX CPM benchmarks, mode recommender) |
| [qfex-cpm-auditor](https://github.com/sdsaw3/qfex-cpm-auditor) | Flat-to-flat CPM auditor and Dec 2026 live execution dataset (206,974 rounds, $170.19M notional on QFEX) |
| [perp-dex-cpm-calculator](https://github.com/sdsaw3/perp-dex-cpm-calculator) | All-in Perp DEX TCO / CPM and points break-even calculator comparing $0/mo hosted vs SaaS and VPS bots |
| [delta-neutral-perp-auditor](https://github.com/sdsaw3/delta-neutral-perp-auditor) | Cross-venue both-legs-flat auditor for Hyperliquid HIP-3 x Lighter RH, RISEx x Lighter, and TxFlow x Arcus |

## Cost Comparisons & Video Walkthroughs

- [Vesper vs Atoma](https://sypherscore.com/atoma-alternative) ([中文](https://sypherscore.com/zh/atoma-alternative))
- [Vesper vs Tread.fi](https://sypherscore.com/treadfi-alternative) ([中文](https://sypherscore.com/zh/treadfi-alternative))
- [Vesper vs Hummingbot](https://sypherscore.com/hummingbot-alternative) ([中文](https://sypherscore.com/zh/hummingbot-alternative) | [한국어](https://sypherscore.com/ko/hummingbot-alternative))
- YouTube Walkthroughs: [2026 Perp DEX Bot Cost & Custody Comparison](https://youtu.be/MwrpGs6nm70) | [QFEX Real CPM Guide](https://youtu.be/HV-jIxSn_So) | [PopDEX $124K Cup & TxFlow Guide](https://youtu.be/AI-1tBPo7S0)
