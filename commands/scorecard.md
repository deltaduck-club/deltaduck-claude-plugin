---
description: "Run a one-call reconciled quantitative equity scorecard with data-quality warnings, Owner Earnings/DCF/IV15 reconciliation, 5-year trajectory, and top peers."
argument-hint: "<TICKER> (e.g. AAPL, UBER, TSM, MHA.L)"
---

Run a concise, high-rigor quantitative scorecard for **$ARGUMENTS** using the Delta Duck MCP server:

1. If `$ARGUMENTS` is a company name rather than a ticker symbol, resolve it first with `search_tickers`.
2. Call `run_scorecard` for the resolved ticker symbol.
3. Present:
   - Any **Data Quality & Divergence Warnings** upfront and explain what drives them.
   - The reconciled valuation, return quality (ROIC/RONTA), growth (preserving exact YoY basis and CAGR date spans), balance-sheet, and forensic metrics.
   - Side-by-side Owner Earnings (`Dual-Gate OE`, `Base / Standard SBC-Adj OE`, `Pre-SBC OE`, `Clean FCF`, `IV15 Model OE`, `10Y DCF Base CF`) with clear period and unit labels.
   - Top peer comparison and 2–3 concrete follow-up questions (pointing to the available SEC filings and earnings transcripts listed in the scorecard).

Never invent financial figures; cite exact numbers from Delta Duck MCP tool outputs.
