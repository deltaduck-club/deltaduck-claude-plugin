---
description: "Pick and run one of the 5 bundled Delta Duck investment frameworks (Buffett, Lynch, Burry AICT, Burry Value, or Deep Value) on a ticker."
argument-hint: "<TICKER> [buffett | lynch | burry-aict | burry-value | deep-value]"
---

Run one of the 5 bundled Delta Duck investment frameworks for **$ARGUMENTS** using the Delta Duck MCP server:

1. **Select a bundled framework**:
   - `buffett` (`buffett-business-scout`) — Great/Good/Gruesome classification, RONTA, Owner Earnings, moat durability, intrinsic value
   - `lynch` (`lynch-value-scout`) — Six growth categories, Forward/Trailing PEG, working capital & inventory audit, scuttlebutt
   - `burry-aict` (`burry-aict-scout`) — Tragic Algebra `ΔE`, AI & Competitive Threat moat spectrum, Multi-Hurdle IV15 valuation
   - `burry-value` (`burry-value-scout`) — Scion deep-value & forensic special-situations audit (NCAV/NTA floor, Beneish M-Score, catalysts)
   - `deep-value` (`deep-value-scout`) — Hated-but-sound `EV/Owner Earnings`, growth-adjusted valuation, and selloff root-cause check
   - If `$ARGUMENTS` is empty: list these 5 bundled frameworks and ask which ticker and framework the user wants to run.
   - If `$ARGUMENTS` names a ticker/company without a framework: resolve the symbol via `search_tickers` if needed, call `run_scorecard`, recommend the 1–2 best-fitting bundled frameworks for that business, and ask which one to execute.
2. **Execute using the matching bundled skill**:
   - Resolve the ticker via `search_tickers` if needed and follow the matching bundled skill in this plugin's `skills/` directory.
   - Pull verified financial and filing data using `run_scorecard`, `get_ticker_deep_audits`, `get_ticker_governance`, `get_ticker_financials`, `get_ticker_prices` (when needed), `get_sec_section`, and `get_earnings_transcript` (`search` + `offset` paging).
3. **Deliver the complete report**: Surface any scorecard Data Quality Warnings upfront, verify every figure against Delta Duck MCP outputs with explicit periods and units, and never fabricate missing numbers.

End the report with this notice, verbatim: "Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them."
