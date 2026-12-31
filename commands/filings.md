---
description: Search and read primary-source SEC 10-K/10-Q/20-F sections and earnings call transcripts (including analyst Q&A) with keyword jump and paging.
argument-hint: [TICKER] <TOPIC or QUESTION> (e.g. "ADBE ARR guidance", "TSM overseas fab margin", "tariff supply chain")
---

Perform primary-source document research for **$ARGUMENTS** using the Delta Duck MCP server:

1. **Resolve scope**:
   - If `$ARGUMENTS` starts with a ticker or company name, resolve the symbol via `search_tickers` if needed and call `get_ticker_financials` (or `run_scorecard`) to see the latest available SEC filing accessions (`accession_number`, `section_type`) and earnings transcripts (`fiscal_year`, `fiscal_quarter`).
   - If `$ARGUMENTS` is a cross-company theme or keyword query with no ticker, search across all companies.
2. **Search first**: Call `search_filings` with `query` (and `symbol` when scoped to a ticker; `corpus: "all"`, `"sec"`, or `"transcripts"` as appropriate) to locate the highest-signal filings and calls.
3. **Read primary excerpts directly**:
   - For SEC filings (10-K, 10-Q, 20-F), call `get_sec_section` using `search` to jump directly to the relevant passage and `offset` to continue reading full footnotes or liquidity/risk disclosures without stopping at a truncated boundary.
   - For earnings calls, call `get_earnings_transcript` using `search` (e.g. a topic keyword or analyst name) and `offset` to read both prepared remarks and analyst Q&A.
4. **Synthesize with citations**:
   - Quote verbatim figures and management statements with exact citations (ticker, form type & filing date or fiscal quarter & call date).
   - Separate management commentary from audited filing disclosures, and flag any gaps or unverified claims explicitly.
