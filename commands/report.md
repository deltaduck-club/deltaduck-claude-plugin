---
description: "Fetch published Delta Duck scout research report(s) for a ticker and optionally cross-check them against the latest live scorecard data."
argument-hint: "<TICKER> [SCOUT_ID] (e.g. \"NVDA\", \"TSM buffett\", \"ADBE aict\")"
---

Retrieve and review published Delta Duck research for **$ARGUMENTS** using the Delta Duck MCP server:

1. Resolve the ticker with `search_tickers` if needed.
2. Call `get_published_scout_report` for the resolved `symbol` (passing `skill_id` if the user specified a particular scout, otherwise omitting it to retrieve/list all published reports for the ticker).
3. Also call `run_scorecard` for the ticker so you can compare the published report's price, valuation multiples, and latest quarter/transcript against current live Delta Duck data.
4. Present:
   - The key findings, classification, score, and verdict from the published report(s) (noting publication date / version).
   - A concise **Freshness & Delta Check**: highlight what has changed since the report was published (price move, newer quarterly filing or earnings transcript, new data-quality warnings).
   - Offer to run a fresh `/scout <TICKER> <SCOUT_ID>` if newer financials or transcripts are available.
5. End with this notice, verbatim: "Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them."
