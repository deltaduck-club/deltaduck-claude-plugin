# Delta Duck Financial Research

Global fundamental equity research for Claude powered by [Delta Duck](https://deltaduck.club).

Research over 25,000 global equities with USD-normalized multi-year financials, automatic data-quality divergence warnings, paged SEC 10-K/10-Q/20-F sections, paged earnings call transcripts, quantitative stock screeners, and five structured investor frameworks.

## Important Disclosures

**Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them.** For informational and educational research purposes only.

## Slash Commands

| Command | Description |
| --- | --- |
| `/scorecard <TICKER>` | Reconciled quantitative scorecard with data-quality warnings, Owner Earnings, DCF, IV15, 5-year history, and peers |
| `/scout <TICKER> [FRAMEWORK]` | Choose among the five included frameworks (`buffett`, `lynch`, `burry-aict`, `burry-value`, `deep-value`) for a ticker |
| `/buffett <TICKER>` | Warren Buffett business scorecard (Great, Good, or Gruesome classification, RONTA, Owner Earnings, moat durability, intrinsic value) |
| `/lynch <TICKER>` | Peter Lynch stock scorecard (six growth categories, Forward and Trailing PEG, working capital and inventory review) |
| `/burry-aict <TICKER>` | Three-pillar audit: Tragic Algebra (`ΔE`), AI and competitive threat moat tier, and Hybrid `IV15` valuation |
| `/burry-value <TICKER>` | Deep-value and forensic special-situations audit (NCAV/NTA downside floor, Beneish M-Score, DSO/DIO trends, debt maturity, catalysts) |
| `/deep-value <TICKER>` | Deep-value valuation review (`EV/Owner Earnings`, growth-adjusted multiples, and selloff root-cause check) |
| `/screen <CRITERIA>` | Quantitative screens across 25,000+ global equities on any mix of 130+ metrics |
| `/filings [TICKER] <TOPIC>` | Search and read SEC 10-K/10-Q/20-F sections and earnings call analyst Q&A |
| `/report <TICKER> [SCOUT]` | Read published Delta Duck research reports and compare them against current scorecard figures |

## Included Frameworks

- `buffett-business-scout` — Warren Buffett Great/Good/Gruesome framework
- `lynch-value-scout` — Peter Lynch GARP and scuttlebutt framework
- `burry-aict-scout` — Three-pillar Tragic Algebra, AICT moat spectrum, and IV15 framework
- `burry-value-scout` — Deep-value and forensic accounting framework
- `deep-value-scout` — Cheap, unloved, mispriced business valuation framework

## Read-Only Financial Data Tools

- `run_scorecard` — Reconciled quantitative scorecard with divergence warnings
- `search_tickers` — Ticker lookup across US, European, Asian, and ADR exchanges
- `get_ticker_financials` — USD-normalized multi-year and quarterly financial statements
- `get_ticker_deep_audits` — Owner Earnings TTM, 10Y DCF, AICT/IV15 sensitivity, DuPont ROE, working capital cycles, ROIC, Piotroski F-Score, and turnover exhaustion
- `get_ticker_governance` — Executive compensation, institutional holders, Form 4 insider trades, earnings surprises, segment revenue, and SEC risk drift
- `get_ticker_prices` — Historical USD-normalized daily price history
- `run_screener` — Global stock screener with filter expressions on 130+ metrics
- `get_market_macro` — US Treasury yields, market breadth, daily movers, news, and insider buying
- `search_filings` — Full-text search across SEC filings and earnings call transcripts
- `get_sec_section` — Paged SEC filing sections (MD&A and Risk Factors)
- `get_earnings_transcript` — Paged earnings call transcripts including analyst Q&A
- `get_published_scout_report` — Published Delta Duck equity research reports

## Example Questions

- "Analyze UBER with `/scorecard UBER` and explain why Dual-Gate OE differs from FY25 DCF Base CF."
- "Evaluate TSMC's moat, CapEx intensity, and valuation using `/buffett TSM`."
- "Compare the five frameworks for MELI using `/scout MELI`."
- "Review Adobe's latest earnings call Q&A on AI monetization using `/filings ADBE ARR guidance`."
- "Find high-RONTA global compounders with low EV/Owner Earnings using `/screen`."

## Data Sent to Delta Duck

This plugin sends only the read-only financial query parameters you ask Claude to look up — ticker symbols, company search terms, stock-screener filters, SEC filing accession numbers or section names, and earnings call fiscal quarters — to Delta Duck's public, read-only financial data service. No local files or personal account data are sent.

## Policies & Links

- [Delta Duck](https://deltaduck.club)
- [Privacy Policy](https://deltaduck.club/privacy)
- [Terms of Service](https://deltaduck.club/terms)

See [Important Disclosures](#important-disclosures).
