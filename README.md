# Delta Duck Financial Research — Claude Plugin

Global fundamental equity research for Claude powered by the [Delta Duck](https://deltaduck.club) Remote MCP server (`https://deltaduck.club/mcp`).

Analyze 25,000+ global equities with USD-normalized financials, automatic data-quality divergence warnings, paged SEC 10-K/10-Q/20-F sections, paged earnings call transcripts, quantitative screeners, and five structured investor frameworks — with **zero API key or account setup required**.

## Included Slash Commands

| Command | Purpose |
| --- | --- |
| `/scorecard <TICKER>` | One-call reconciled quantitative scorecard with automatic data-quality warnings, Owner Earnings / DCF / IV15 reconciliation, 5-year trajectory, and top peers |
| `/scout <TICKER> [FRAMEWORK \| SCOUT_ID]` | Run one of the 5 bundled frameworks immediately, or browse/inspect other Delta Duck & community rubrics via `list_scouts` + `get_scout_rubric` (shown verbatim for your approval before saving to `skills/` or following) |
| `/buffett <TICKER>` | Full Warren Buffett "Perfect Business" scorecard (Great / Good / Gruesome classification, RONTA, Owner Earnings, moat durability, intrinsic value) |
| `/lynch <TICKER>` | Full Peter Lynch "Perfect Stock" scorecard (6 growth categories, Forward/Trailing PEG, working capital & inventory audit, scuttlebutt) |
| `/burry-aict <TICKER>` | Dr. Michael Burry Three-Pillar Audit (Tragic Algebra `ΔE` ⊥ AI & Competitive Threat moat spectrum → Hybrid `IV15` valuation) |
| `/burry-value <TICKER>` | Scion deep-value & forensic special-situations audit (NCAV/NTA downside floor, Beneish M-Score, DSO/DIO bloat, debt maturity, hard catalysts) |
| `/deep-value <TICKER>` | Hated-but-sound deep-value screen (`EV/Owner Earnings`, growth-adjusted valuation, selloff root-cause check) |
| `/screen <STRATEGY>` | Run quantitative screens across 25,000+ global equities (Buffett Magic Formula, Owner Earnings TTM, AICT Value Map, Inflection Forensics, Asset Bargains, Share Turnover Exhaustion, etc.) |
| `/filings [TICKER] <TOPIC>` | Primary-source search & paged reading across SEC 10-K/10-Q/20-F sections and earnings call analyst Q&A |
| `/report <TICKER> [SCOUT]` | Fetch published Delta Duck scout reports and cross-check them against the latest live scorecard data |

## Included Agent Skills

Claude automatically activates these skills when you ask for investment research in plain English:

- `buffett-business-scout` — Warren Buffett Great/Good/Gruesome framework
- `lynch-value-scout` — Peter Lynch GARP & scuttlebutt framework
- `burry-aict-scout` — Three-pillar Tragic Algebra + AICT + IV15 framework
- `burry-value-scout` — Scion deep-value & forensic accounting framework
- `deep-value-scout` — Cheap, unloved, mispriced business framework

## Remote MCP Tools (13 Public Read-Only Tools)

Connected automatically via `.mcp.json` (`https://deltaduck.club/mcp`, Streamable HTTP):

- `run_scorecard` — One-call reconciled quantitative scorecard + automatic divergence warnings
- `search_tickers` — Search global tickers across US, European, Asian, and ADR listings
- `get_ticker_financials` — Full USD-normalized multi-year & quarterly financial statements
- `get_ticker_deep_audits` — Owner Earnings TTM, 10Y DCF, AICT/IV15 sensitivity, DuPont ROE, Working Capital cycles, Capital Allocation ROIC, Piotroski F-Score, Turnover Exhaustion
- `get_ticker_governance` — Executive compensation, institutional holders, Form 4 insider trades, earnings surprises, segment revenue breakdown, SEC Risk Factor drift
- `get_ticker_prices` — Historical USD-normalized daily OHLCV prices
- `run_screener` — Quantitative multi-strategy global stock screener
- `search_filings` — Full-text BM25 search across SEC filings and earnings call transcripts
- `get_sec_section` — Paged SEC filing sections (10-K/10-Q/20-F MD&A & Risk Factors) with `search` jump and `offset` continuation
- `get_earnings_transcript` — Paged earnings call transcripts with `search` jump and `offset` continuation for analyst Q&A
- `list_scouts` / `get_scout_rubric` / `get_published_scout_report` — Browse available rubrics (remote/community rubrics are always displayed verbatim for user inspection and explicit approval before saving to `skills/` or following) and read published Delta Duck reports

## Example Prompts

- *"Run `/scorecard UBER` and explain why Dual-Gate OE differs from FY25 DCF Base CF."*
- *"Use `/buffett TSM` to evaluate TSMC's moat, CapEx intensity, and valuation."*
- *"Run `/scout MELI` to compare available frameworks or inspect a community scout before approving it."*
- *"Run `/filings ADBE ARR guidance` to pull the Q4 earnings call Q&A on AI monetization."*
- *"Use `/screen` to find high-RONTA global compounders with low EV/SBC-Adjusted Owner Earnings."*

## Data Sent to Remote Server & Privacy

This plugin runs **no code on your machine** (no local binaries, no `npx`/`uvx` launchers, no hooks, and no mods). It connects exclusively over HTTPS to Delta Duck's public, read-only remote MCP endpoint (`https://deltaduck.club/mcp`).

- **What is sent:** Only the read-only parameters you ask Claude to query — ticker symbols, company search keywords, stock-screener filters, SEC filing accession numbers / section names, earnings call fiscal quarters, and scout rubric IDs.
- **What is NOT sent:** No local files, no source code, no environment variables, and no credentials or API keys (the public `/mcp` endpoint requires no authentication).
- **Privacy Policy:** https://deltaduck.club/privacy
- **Terms of Service:** https://deltaduck.club/terms

## Links & Policies

- Website: https://deltaduck.club
- Repository: https://github.com/deltaduck-club/deltaduck-claude-plugin
- Privacy Policy: https://deltaduck.club/privacy
- Terms of Service: https://deltaduck.club/terms
- Disclaimer: For informational and educational research purposes only; not investment advice.
