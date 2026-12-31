---
description: "Run Dr. Michael Burry's Three-Pillar Audit (Tragic Algebra ΔE ⊥ AI & Competitive Threat moat spectrum → Hybrid IV15 valuation)."
argument-hint: "<TICKER> (e.g. ADBE, UBER, MHA.L, GOOGL)"
---

Execute the `burry-aict-scout` three-pillar investment framework for **$ARGUMENTS** using the Delta Duck MCP server:

1. Resolve the ticker with `search_tickers` if needed.
2. Call `run_scorecard`, `get_ticker_deep_audits` (includes Tragic Algebra `ΔE`, AICT tier sensitivity matrix, Capital Allocation ROIC, Working Capital, and IV15 inputs), `get_ticker_governance`, and `get_ticker_financials`.
3. Follow the bundled `burry-aict-scout` skill in this plugin for the full three-pillar methodology and show explicit arithmetic from Delta Duck MCP outputs.
4. Audit AI and competitive threats in primary documents:
   - Use `get_sec_section` (`search="AI"`, `"competition"`, `"pricing"`, `"acquisitions"`, or `"Liquidity"`) on the latest 10-K/10-Q/20-F MD&A and Risk Factors.
   - Use `get_earnings_transcript` (`search` / `offset`) to read analyst Q&A on AI monetization, seat/usage pressure, pricing power, and reinvestment needs.
5. Deliver the complete Three-Pillar Audit:
   - Pillar 1: Tragic Algebra (`ΔE` earnings retention ratio, SBC dilution offset, `TT` / `NEAR-TT` / `NOT-TT`)
   - Pillar 2: Independent AICT Moat Tier (`FORTRESS | CASTLE | CHAPEL | STONE | WOOD`) — explain explicitly whether you confirm or override the baseline quantitative tier based on primary-document evidence
   - Pillar 3: Multi-Hurdle Valuation (`IV10`, `IV15`, `IV18`, implied 15Y IRR, `P/IV15`, excess debt & commitments, and No-Growth floor) with clear Final Verdict.

End the report with this notice, verbatim: "Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them."
