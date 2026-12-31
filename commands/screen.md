---
description: "Run a global quantitative stock screen across 25,000+ equities using Delta Duck strategies (Buffett Magic Formula, Owner Earnings TTM, AICT IV15 Value Map, Inflection Forensics, Asset Bargains, Turnover Exhaustion, etc.)."
argument-hint: "[strategy and optional filters, e.g. \"buffett Technology min 1B USD\" or \"aict_value_map\"]"
---

Run a global quantitative stock screen via the Delta Duck MCP server for: **$ARGUMENTS**

1. Map the user's request to the best `run_screener` mode:
   - `buffett` (Buffett Magic Formula: high RONTA + low EV/SBC-Adjusted Owner Earnings)
   - `owner_earnings` (Dual-Gate Owner Earnings TTM audit)
   - `aict_value_map` (Burry AICT / IV15 cheap compounders)
   - `inflection` (Earnings inflection + organic deleveraging + forensic safety)
   - `bargains` (Asset bargains / low EV-to-TBV / net-cash cushions)
   - `turnover` (Share turnover exhaustion / beaten-down stocks below peak & AVWAP)
   - `super` / `greenblatt` / `lynch` / `quality` / `deep_value`
2. Apply any requested `sector`, `country`, `min_mcap_m`, and `limit` filters cleanly.
3. Present the ranked results table with key metrics and offer to run `/scorecard`, `/buffett`, `/lynch`, or `/burry-aict` on the top 2–3 standout candidates.
