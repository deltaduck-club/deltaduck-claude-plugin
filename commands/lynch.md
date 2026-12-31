---
description: "Run a full Peter Lynch \"Perfect Stock\" weighted scorecard (6 growth categories, Forward/Trailing PEG, working capital & inventory audit, scuttlebutt)."
argument-hint: "<TICKER> (e.g. MELI, LULU, DECK, COST)"
---

Execute the `lynch-value-scout` investment framework for **$ARGUMENTS** using the Delta Duck MCP server:

1. Resolve the ticker with `search_tickers` if needed.
2. Call `run_scorecard`, `get_ticker_deep_audits`, `get_ticker_governance`, and `get_ticker_financials`.
3. Follow the bundled `lynch-value-scout` skill in this plugin for all six growth categories, red flags, and scoring weights.
4. Audit primary documents:
   - Use `get_sec_section` (`search` / `offset`) to check receivable composition (distinguish fintech/lending receivables from ordinary trade accounts receivable before flagging DSO bloat), inventory trends, and FX exposure.
   - Use `get_earnings_transcript` (`search` / `offset`) to read both prepared remarks and analyst Q&A for grassroots demand, pricing, and store/customer expansion signals.
5. Deliver the complete Lynch Value Scorecard: Six-Category Growth Classification, 6 Red Flags screen, Weighted Scorecard (Total / 240, Lynch Match %), Forward & Trailing PEG math, Working Capital / Inventory audit, Two-Minute Lynch Story, and Final Verdict.

End the report with this notice, verbatim: "Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them."
