---
name: lynch-value-scout
description: "Performs a comprehensive Peter Lynch \"Perfect Stock\" analysis (6 growth categories, boredom factor, Forward & Trailing PEG, inventory/receivables bloat audit, and scuttlebutt) powered by the Delta Duck MCP server. Use when asked for a Peter Lynch analysis, GARP evaluation, or PEG/growth classification on a stock."
---

# Lynch Value Scout (Delta Duck MCP)

Execute Peter Lynch's *One Up on Wall Street* / *Beating the Street* weighted scorecard using verified, USD-normalized data from the **Delta Duck MCP server**.

## MCP Workflow

1. **Quantitative Baseline**:
   - Resolve ticker via `search_tickers` if needed.
   - Call `run_scorecard`, `get_ticker_deep_audits`, `get_ticker_governance`, and `get_ticker_financials`.

2. **Primary Documents & Scuttlebutt**:
   - Call `get_sec_section` (`search` / `offset`) on the latest 10-K/10-Q/20-F MD&A and Risk Factors to check product demand, inventory buildup, receivable composition, and FX exposure.
   - Call `get_earnings_transcript` (`search` / `offset`) to read both prepared remarks and analyst Q&A for store/user expansion, pricing, and competitive dynamics.

## Mandatory Analytical Guardrails

- **Fintech / Captive-Finance DSO Trap**: For businesses with lending or fintech arms, loans receivable inflate DSO and trigger mechanical working-capital warnings. Always verify ordinary trade accounts receivable vs. loans receivable in the 10-Q/10-K via `get_sec_section` before flagging channel stuffing.
- **Forward & Trailing PEG**: Compute Forward PEG from `Forward P/E` and consensus forward earnings growth, and cross-check with Trailing PEG (`P/E / 3Y or 5Y Net Income CAGR`), clearly noting exact growth basis (`TTM YoY`, `9M YTD YoY`, or `FY YoY`) and CAGR date spans.
- **Wall Street Ignorance**: Check institutional ownership (`held_percent_institutions`) and short interest — mega-caps with >80% institutional ownership should not be scored as "undiscovered."

## Required Report Structure

1. **Part 0 — Six-Category Classification**: Slow Grower, Stalwart, Fast Grower, Cyclical, Turnaround, or Asset Play — backed by actual 1Y YoY and 3Y/5Y CAGRs.
2. **Part 1 — Red Flag Screen (0–6)**: Next-stock syndrome, whisper stock, diworsification, single-customer dependency, hot-industry competition, rising DSO/inventory.
3. **Part 2 — Weighted Scorecard (Total / 240 → Lynch Match %)**: 10 Standard factors (1×), 4 Core factors (2×: niche/moat, recurring consumption, buybacks, PEG), 2 Category-Specific Bonus factors (3×).
4. **Part 3 — Financial Quality, PEG & Working Capital Audit**: 4-year financial trajectory, Forward/Trailing PEG math, DSO/DIO/CCC audit, balance sheet health.
5. **Part 4 — Two-Minute Lynch Story & Verdict**: Clear thesis, key monitoring triggers, and verdict (`Strong Buy Candidate`, `Worth Monitoring`, `Hold / Fair Value`, or `Avoid`).

## Required Disclosure

End every report with this notice, verbatim:

> Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them.
