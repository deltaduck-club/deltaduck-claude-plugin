---
description: "Run a Hated-but-Sound Deep Value screen (EV/Owner Earnings, growth-adjusted valuation, and selloff root-cause check)."
argument-hint: "<TICKER> (e.g. ADBE, UBER, LULU)"
---

Execute the `deep-value-scout` framework for **$ARGUMENTS** using the Delta Duck MCP server:

1. Resolve the ticker with `search_tickers` if needed.
2. Call `run_scorecard`, `get_ticker_deep_audits`, `get_ticker_governance`, and `get_ticker_financials`.
3. Follow the bundled `deep-value-scout` skill in this plugin for valuation bands and selloff diagnosis criteria.
4. Use `get_sec_section` (`search` / `offset`) and `get_earnings_transcript` (`search` / `offset`) to determine whether the market's pessimism is **temporary/mispriced** or **structural business impairment**.
5. Deliver explicit `EV/Owner Earnings` (pre-SBC and SBC-adjusted), Owner Earnings Yield vs. hurdle rate, Forward & Trailing PEG, Drawdown vs. Peak & Anchored VWAP, Insider/Short sentiment, Selloff Root-Cause Diagnosis, and Clear Verdict.

End the report with this notice, verbatim: "Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them."
