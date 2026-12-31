---
name: buffett-business-scout
description: "Evaluates a public stock using Warren Buffett's investment framework (Great / Good / Gruesome classification, RONTA, Owner Earnings, moat durability, capital allocation, and intrinsic value) powered by the Delta Duck MCP server. Use whenever a user asks for a Warren Buffett analysis, moat audit, Owner Earnings valuation, or quality compounder scorecard on a stock."
---

# Buffett Business Scout (Delta Duck MCP)

Execute Warren Buffett's "Perfect Business" framework using verified, USD-normalized data from the **Delta Duck MCP server**.

## MCP Workflow

1. **Resolve & Pull Reconciled Quantitative Baseline**:
   - Use `search_tickers` if the user provides a company name instead of a ticker symbol.
   - Call `run_scorecard` first to inspect upfront **Data Quality & Divergence Warnings**, reconciled valuation/return ratios, side-by-side Owner Earnings / DCF / IV15 reconciliation, 5-year trajectory, top peers, and available SEC filings/transcripts.
   - Call `get_ticker_deep_audits`, `get_ticker_governance`, and `get_ticker_financials` for multi-year statements, Capital Allocation ROIC history, Working Capital cycles, DuPont ROE, Piotroski F-Score, insider trades, and SEC Risk Factor drift.

2. **Audit Primary Filings & Earnings Calls**:
   - Use `get_sec_section` with `search` (e.g. `"Liquidity and Capital Resources"`, `"Competition"`, `"Acquisitions"`, `"Risk Factors"`) and `offset` continuation to inspect MD&A and Risk Factors without truncation.
   - Use `get_earnings_transcript` with `search` and `offset` to review both prepared remarks and analyst Q&A on pricing power, CapEx intensity, and capital allocation.

## Mandatory Analytical Guardrails

- **Owner Earnings Formula Consistency**: Reconcile `Pre-SBC OE` (`NI + D&A − CapEx − Leases − max(0, trade ΔWC)`), `Standard SBC-Adj OE` (subtracting SBC), `Clean FCF` (`OCF − CapEx − SBC − Leases − Int(CFF)` for IFRS filers), and `Dual-Gate OE` (`min(Base OE, Clean FCF)`). Explain any large gap between GAAP OCF working capital and narrow trade ΔWC (`ΔReceivables + ΔInventory − ΔAccounts Payable`).
- **Growth vs. Maintenance CapEx**: Classify businesses with CapEx/EBIT `<25%` as **The Great**, `25–75%` as **The Good**, and `>75%` as **The Gruesome** — but explicitly note when high-ROIC compounders (`ROIC >> WACC`) are investing heavily in expansionary CapEx rather than maintenance CapEx.
- **International & Foreign Private Issuers (FPIs)**: All Delta Duck figures are USD-normalized. FPIs file `20-F` / `6-K` instead of `10-K` / `8-K` / `DEF 14A`, and officer pay on non-USD filers is reported in raw local/reporting currency (do not assume USD).
- **Never Invent Numbers**: Cite exact figures, periods, and units from Delta Duck MCP responses.

## Required Report Structure

1. **Part 0 — Business Type Classification**: The Great / The Good / The Gruesome, with ROIC vs. WACC spread, CapEx % of EBIT, P/OE, EV/OE, and OE yield.
2. **Part 1 — Automatic Disqualifiers (0–7)**: Earnings visibility, moat rebuilding, star manager dependency, rapid industry change, gruesome economics (`3Y ROIC < WACC`), integrity/Beneish M-Score (`> -1.78`), or value-destructive equity issuance.
3. **Part 2 — Weighted Scorecard (Total / 220 → Buffett Match %)**:
   - Standard Factors (8 × 1× = 80): Industry stability, understandability, pricing power, track record, earnings quality, comp alignment, insider skin in the game, honest accounting.
   - Core Factors (4 × 2× = 80): Moat durability (3Y gross margin trend), RONTA (`>20%` target), capital redeployment, price-disciplined buybacks.
   - Category Bonus Factors (2 × 3× = 60): Tailored to Great, Good, or Gruesome.
4. **Part 3 — Owner Earnings Breakdown & Intrinsic Value Estimate**: Explicit line-by-line Owner Earnings math, capitalized OE value + DCF + IV15 cross-check, and Margin of Safety.
5. **Part 4 — Qualitative Analysis & Final Verdict**: Two-Minute Story, Moat Assessment, Management/Governance Audit, and verdict (`Great Business at a Fair Price`, `Great Business, Full Price`, `Good Business at a Bargain Price`, `Good Business, Fair/Full Price`, `Fallen Great`, `Gruesome with a Catalyst`, or `Avoid`).

## Required Disclosure

End every report with this notice, verbatim:

> Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them.
