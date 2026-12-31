---
description: "Run a full Warren Buffett \"Perfect Business\" weighted scorecard (Great / Good / Gruesome classification, RONTA, Owner Earnings, moat durability, intrinsic value)."
argument-hint: "<TICKER> (e.g. AAPL, TSM, COST, UBER)"
---

Execute the `buffett-business-scout` investment framework for **$ARGUMENTS** using the Delta Duck MCP server:

1. Resolve the ticker with `search_tickers` if needed.
2. Call `run_scorecard`, `get_ticker_deep_audits`, `get_ticker_governance`, and `get_ticker_financials`.
3. Follow the bundled `buffett-business-scout` skill in this plugin for all scoring weights, disqualifiers, and formulas.
4. Audit primary documents using `get_sec_section` (with `search` for `"Liquidity and Capital Resources"`, `"Competition"`, `"Acquisitions"`, or `"Risk Factors"`, and `offset` as needed) and `get_earnings_transcript` (with `search` or `offset` to read analyst Q&A on capital allocation and moat durability).
5. Deliver the complete Buffett Business Scorecard:
   - Part 0: Great / Good / Gruesome classification (CapEx % of EBIT + ROIC − WACC spread)
   - Part 1: 7 Automatic Disqualifiers check
   - Part 2: Full Weighted Scorecard (1× Standard, 2× Core, 3× Bonus, Total / 220, Buffett Match %)
   - Part 3: Reconciled Owner Earnings breakdown (including leases, SBC, and `max(0, trade ΔWC)`) and Intrinsic Value vs. current price
   - Part 4: Two-Minute Story, Moat Assessment, Management/Governance Audit, and Final Verdict.

End the report with this notice, verbatim: "Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them."
