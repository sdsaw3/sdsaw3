# Vesper by SypherScore (Open Tools, MCP & Perp DEX Benchmarks)

Non-custodial hosted trading terminal, cross-venue delta-neutral execution, and open-source Cost per $1M Volume (CPM) auditing tools for 24/7 perpetual DEXs.

- **Website:** https://sypherscore.com/vesper ([中文](https://sypherscore.com/zh/vesper) | [한국어](https://sypherscore.com/ko/vesper) | [日本語](https://sypherscore.com/ja/vesper))
- **DeFiLlama Interface Ranking:** [#16 globally among perp interfaces ($39.43M 24h, $179.98M 7d, $804.91M DeFiLlama cumulative; $1.47B+ across tracked Vesper venues; 99% of Solana perp interface volume)](https://defillama.com/protocol/vesper-by-sypherscore)
- **Security & Trust Center:** [Security Whitepaper v2.0](https://sypherscore.com/whitepaper) ([Standalone PDF](https://sypherscore.com/static/SypherScore_Security_Whitepaper_v2.0.pdf)) | [Documentation v2.0](https://sypherscore.com/docs) | [security.txt](https://sypherscore.com/.well-known/security.txt)
- **Official Contacts:** `security@sypherscore.com` (security & wallet reviews) | `team@sypherscore.com` | [X @Vesper_mm](https://x.com/Vesper_mm) | [Telegram](https://t.me/sypherscore)
- **Public Read-Only MCP Server:** `https://sypherscore.com/mcp` (Official MCP Registry ID: `com.sypherscore/vesper`, v1.7.0, 10 tools, zero auth, zero keys)
- **Pricing & Custody:** $0/month subscription, 0% profit share, trade-only API or session keys (zero withdrawal permissions), 100% of exchange points stay on your wallet.

## Live Verified Telemetry (Dec 31, 2026)

- **Combined Verified Volume:** $1.47B+ across tracked Vesper venues ($804.91M DeFiLlama cumulative, #16 global perp interface) (public JSON: `https://sypherscore.com/static/data/vesper-live-metrics.json`)
- **QFEX (24/7 Stocks, Indices, Gold & Crude Oil):** $773.0M+ cumulative ($91.5M last 7 days), live 7d CPM: US500 ~$18/M, US100 ~$41/M, CL (WTI Oil) ~$64/M, SNDK ~$94/M (eligible 0% maker tiers; standard Tier 5 pays 0.02% indices/commodities or 0.05% stocks; 30% referral discount applies to manual UI trades only) ([QFEX V2 Desk](https://sypherscore.com/vesper/qfex) | [한국어](https://sypherscore.com/vesper/qfex?lang=ko) | [中文](https://sypherscore.com/vesper/qfex?lang=zh-Hans))
- **Imperial V2 (Solana):** $125.3M+ cumulative ($59.4M last 7 days, $10.42M yesterday UTC, 99% of Solana perp interface volume on DeFiLlama), 5 live pairs including Crude Oil (WTI / BRENTOIL), 7d fleet CPM $130.0/M ($100 fee + $30.0 net execution), Standard from $25 / Legatus from ~$410+ ([Imperial V2 Desk](https://sypherscore.com/vesper/imperial) | [한국어](https://sypherscore.com/vesper/imperial?lang=ko) | [中文](https://sypherscore.com/vesper/imperial?lang=zh-Hans))
- **PopDEX Trading Cup ($320K MegaPop):** $73.9M cumulative ($20.1M last 7 days), starts from $15 USDT with $0 gas, partner code `SYPHER` for 20% off fees ([PopDEX Cup Guide](https://sypherscore.com/vesper/guide/popdex-cup))
- **Vesper AXIS (Hyperliquid HIP-3 x Lighter RH):** 18 stock, index & metal perp pairs 24/7 from $50 ($25 USDC + $25 USDG), 0% Lighter taker ([Vesper AXIS](https://sypherscore.com/vesper-axis-trading-bot))

## Free Interactive Tools (EN / KO / ZH / JA)

- [Imperial Season 1 Airdrop & Jan 3 Emission Cut Calculator](https://sypherscore.com/imperial-season-1-airdrop-calculator) ([한국어](https://sypherscore.com/ko/imperial-season-1-airdrop-calculator) | [中文](https://sypherscore.com/zh/imperial-season-1-airdrop-calculator) | [日本語](https://sypherscore.com/ja/imperial-season-1-airdrop-calculator))
- [Deposit to Points & Cost Simulator (QFEX, Imperial, Ondo, AXIS, PopDEX)](https://sypherscore.com/perp-dex-deposit-simulator) ([한국어](https://sypherscore.com/ko/perp-dex-deposit-simulator) | [中文](https://sypherscore.com/zh/perp-dex-deposit-simulator) | [日本語](https://sypherscore.com/ja/perp-dex-deposit-simulator))
- [Live 24/7 Stock Perps Scanner (23 Markets + CSV/JSON Export)](https://sypherscore.com/best-stock-perps-trading-bot) ([한국어](https://sypherscore.com/ko/best-stock-perps-trading-bot) | [中文](https://sypherscore.com/zh/best-stock-perps-trading-bot) | [日本語](https://sypherscore.com/ja/best-stock-perps-trading-bot))
- [24/7 Stock Perps Exchange Comparison](https://sypherscore.com/stock-perps-exchange-comparison) | [Imperial vs Drift vs Jupiter Perps](https://sypherscore.com/imperial-vs-drift-vs-jupiter-perps) | [QFEX vs Hyperliquid Stock Perps](https://sypherscore.com/qfex-vs-hyperliquid-stock-perps)

## Open-Source Repositories

| Repository | Purpose |
|---|---|
| [perp-dex-analytics-toolkit](https://github.com/sdsaw3/perp-dex-analytics-toolkit) | Python CLI (`v0.3.0`), `imperial-s1` Season 1 CLI, `simulate`, 6 MCP client configs, and reproducible QFEX 206K-round notebook |
| [vesper-sypherscore-mcp](https://github.com/sdsaw3/vesper-sypherscore-mcp) | Zero-dependency Python read-only MCP server (29-exchange funding spreads, 24/7 stock perps scanner, QFEX CPM benchmarks) |
| [vesper-by-sypherscore](https://github.com/sdsaw3/vesper-by-sypherscore) | Architecture docs, live venue guides (EN / ZH / KO / JA), and non-custodial security model across 10 perp DEXs |
| [qfex-cpm-auditor](https://github.com/sdsaw3/qfex-cpm-auditor) | Flat-to-flat CPM auditor and Dec 2026 live execution dataset (206,974 rounds, $170.19M notional on QFEX) |
| [perp-dex-cpm-calculator](https://github.com/sdsaw3/perp-dex-cpm-calculator) | All-in Perp DEX TCO / CPM and points break-even calculator comparing $0/mo hosted vs SaaS and VPS bots |
| [delta-neutral-perp-auditor](https://github.com/sdsaw3/delta-neutral-perp-auditor) | Cross-venue both-legs-flat auditor for Hyperliquid HIP-3 x Lighter RH, RISEx x Lighter, and TxFlow x Arcus |

## Technical Research & Walkthroughs

- **English (Hashnode):** [Solana Hedged Pairs vs Zero-Gas Cups in Python ($1.38B+)](https://sypherscore.hashnode.dev/single-account-hedged-pairs-on-solana-vs-zero-gas-trading-cups) | [24/7 Stock Perps: US500 vs US100 Execution Gap](https://sypherscore.hashnode.dev/24-7-stock-perps-in-python-measuring-the-22-m-us500-and-49-m-us100-execution-gap) | [206,974 Live Fills Microstructure & MCP](https://sypherscore.hashnode.dev/24-7-stock-perps-execution-microstructure-mcp)
- **Korean (Velog):** [Imperial 시즌 1, Legatus L1 검산](https://velog.io/@vesper_mm/Imperial-%EC%8B%9C%EC%A6%8C-1-%ED%95%98%EB%A3%A8-25%EB%A7%8C-%EB%8B%AC%EB%9F%AC%EB%A5%BC-%EA%B1%B0%EB%9E%98%ED%95%98%EA%B3%A0%EB%8F%84-Legatus-L1%EC%9D%84-%EB%86%93%EC%B9%98%EB%8A%94-%EC%9D%B4%EC%9C%A0) | [미국 주식 무기한 선물 24시간 거래 비용 검산](https://velog.io/@vesper_mm/%EB%AF%B8%EA%B5%AD-%EC%A3%BC%EC%8B%9D-%EB%AC%B4%EA%B8%B0%ED%95%9C-%EC%84%A0%EB%AC%BC%EC%9D%98-24%EC%8B%9C%EA%B0%84-%EA%B1%B0%EB%9E%98-%EB%B9%84%EC%9A%A9%EC%9D%84-%ED%8C%8C%EC%9D%B4%EC%8D%AC%EC%9C%BC%EB%A1%9C-%EA%B2%80%EC%82%B0%ED%95%98%EA%B8%B0)
- **Japanese (Zenn / Qiita / Note):** [Qiita: Imperial残り32.5万ptの検算](https://qiita.com/vesper_mm/items/2b9d5715313c1d701603) | [Note: Imperial 5月15日確定と収支](https://note.com/vesper_mm/n/n026987922a94) | [Zenn: 米国株無期限先物24時間コスト](https://zenn.dev/vesper_mm/articles/ecbf74f14cf58b)
- **YouTube Walkthroughs:** [24/7 Stock Perps Comparison KO (QFEX vs Imperial V2 vs Ondo vs AXIS)](https://youtu.be/iQ0zGB3RUdg) | [Imperial Solana Airdrop & Legatus Bot](https://youtu.be/YLbYIbTf1CY) | [QFEX 24/7 Stocks & Oil Guide](https://youtu.be/MVoUPbzVgo4) | [Imperial V2 & 3 Reward Pools](https://youtu.be/twF_aEz7HDA) | [2026 Perp DEX Bot Comparison](https://youtu.be/MwrpGs6nm70) | [PopDEX $320K Cup & TxFlow](https://youtu.be/AI-1tBPo7S0)
