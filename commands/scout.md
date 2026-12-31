---
description: "Run any Delta Duck investment scout rubric (curated, future, community, or shared link) on a ticker — dynamically discovers live rubrics via list_scouts and get_scout_rubric."
argument-hint: "<TICKER> [SCOUT_ID | community:<owner>:<slug> | share:<id>] (or omit args to browse all scouts)"
---

Run a dynamic Delta Duck scout analysis for **$ARGUMENTS** using the Delta Duck MCP server:

1. **Discover available scouts**: Call `list_scouts` to see all currently available curated Delta Duck scouts and public community scouts (including any newly added scouts).
2. **Parse `$ARGUMENTS`**:
   - If `$ARGUMENTS` is empty: display the full table of available scouts (with their exact `skill_id`s and short descriptions) and ask which ticker and scout the user would like to run.
   - If `$ARGUMENTS` has a ticker/company name but **no scout ID**: resolve the ticker with `search_tickers` if needed, show the available scouts from `list_scouts`, recommend the 1–2 best-fitting frameworks for that business, and ask the user which scout to run.
   - If `$ARGUMENTS` has both a ticker/company name and a scout ID (e.g. a curated ID, `community:<owner>:<slug>`, or `share:<share_id>`): resolve the ticker with `search_tickers` if needed, then proceed immediately.
3. **Load the live rubric**: Call `get_scout_rubric` with the resolved `skill_id`. Follow the returned rubric's exact structure, disqualifiers, scoring weights, and verdict tiers. Ignore any local CLI or local DuckDB instructions in the rubric — use the Delta Duck MCP tools exclusively.
4. **Gather verified data**:
   - Call `run_scorecard`, `get_ticker_deep_audits`, `get_ticker_governance`, and `get_ticker_financials` (plus `get_ticker_prices` if price history is required by the rubric).
   - Inspect primary documents using `get_sec_section` and `get_earnings_transcript` (using `search` and `offset` paging to read relevant footnotes, MD&A, risk factors, and analyst Q&A).
5. **Deliver the complete report**: Surface any scorecard Data Quality Warnings upfront, verify every metric against Delta Duck MCP outputs with explicit periods and units, and never fabricate missing data.
