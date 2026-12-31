---
description: "Run Dr. Michael Burry's Scion Deep-Value & Forensic Special-Situations audit (NCAV/NTA downside floor, Beneish M-Score, DSO/DIO bloat, debt maturity, catalysts)."
argument-hint: "<TICKER> (e.g. INTC, LULU, UNH)"
---

Execute the `burry-value-scout` Scion deep-value and forensic framework for **$ARGUMENTS** using the Delta Duck MCP server:

1. Resolve the ticker with `search_tickers` if needed.
2. Call `run_scorecard`, `get_ticker_deep_audits`, `get_ticker_governance`, `get_ticker_financials`, and `get_ticker_prices`.
3. Call `get_scout_rubric` with `skill_id: "burry"` to load the Scion weighted scorecard. Ignore any local DuckDB CLI instructions — use Delta Duck MCP tools exclusively.
4. Perform deep forensic checks on primary documents:
   - Use `get_sec_section` (`search` for `"debt"`, `"maturity"`, `"liquidity"`, `"contingencies"`, `"impairment"`, `"restructuring"`) on the latest 10-K/10-Q MD&A and Risk Factors.
   - Use `get_earnings_transcript` (`search` / `offset`) to check management's turnaround plan, capital allocation, and catalyst timeline.
5. Deliver the complete Scion Deep-Value Scorecard: Downside Asset Cushion (NCAV / Net Cash / NTA / Turnover Exhaustion & AVWAP), Forensic Red Flags (Beneish M, Piotroski F, Altman Z, DSO/DIO bloat, SEC Risk Drift), Governance & Insider Buying, Hard Catalysts, and Final Verdict.
