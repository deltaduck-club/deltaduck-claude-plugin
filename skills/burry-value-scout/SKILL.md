---
name: burry-value-scout
description: "Scores a stock using Dr. Michael Burry's Scion Asset Management deep-value, distressed, and special-situations framework (asymmetric NCAV/NTA downside floor, forensic accounting red flags, debt maturity walls, turnover exhaustion, governance, and hard catalysts) powered by the Delta Duck MCP server. Use when analyzing beaten-down, distressed, or special-situation value stocks."
---

# Burry Value Scout — Scion Forensic Framework (Delta Duck MCP)

Execute Dr. Michael Burry's deep-value and special-situations audit using verified, USD-normalized data from the **Delta Duck MCP server**.

## MCP Workflow

1. **Pull Reconciled Forensics & Downside Floor**:
   - Resolve ticker via `search_tickers` if needed.
   - Call `run_scorecard`, `get_ticker_deep_audits`, `get_ticker_governance`, `get_ticker_financials`, and `get_ticker_prices`.

2. **Forensic Footnote & Catalyst Audit**:
   - Call `get_sec_section` with `search` (`"debt"`, `"maturity"`, `"covenant"`, `"liquidity"`, `"impairment"`, `"contingencies"`, `"restructuring"`) and `offset` on the latest 10-K/10-Q/20-F.
   - Call `get_earnings_transcript` (`search` / `offset`) to evaluate management credibility, turnaround execution, and catalyst timelines.

## Core Analytical Focus

- **Asymmetric Downside Cushion**: Audit Cash/NCAV to Market Cap, Net Tangible Assets (P/TBV, EV/TBV), Net Cash / Debt, and **Share Turnover Exhaustion** (drawdown from peak, cumulative float turnover since peak, price vs. Anchored VWAP).
- **Forensic Red Flags**: Check Beneish M-Score (`> -1.78` flag), Piotroski F-Score, Altman Z-Score (`< 1.81` distress), Working Capital DSO/DIO bloat, and SEC Risk Factor Drift.
- **Currency & Unit Check**: All Delta Duck figures are USD-normalized; for non-US tickers, note listing currency context and verify `price × shares ≈ market_cap_usd`.
- **Hard Catalysts**: Distinguish true catalysts (asset sales, spin-offs, debt refinancing, insider buying, capital return inflection) from value traps.

## Required Output

Deliver a structured Scion Deep-Value Scorecard: Downside Asset Cushion, Forensic Red-Flag Audit, Governance & Insider Alignment, Price Suppression & Turnover Exhaustion, Hard Catalyst Map, and Final Verdict.

## Required Disclosure

End every report with this notice, verbatim:

> Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them.
