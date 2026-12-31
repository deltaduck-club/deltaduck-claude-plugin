---
name: burry-aict-scout
description: "Evaluates a stock across Dr. Michael Burry's three independent pillars — Tragic Algebra (ΔE earnings retention & TT/NEAR-TT/NOT-TT), AI & Competitive Threat (AICT) moat spectrum (Fortress, Castle, Chapel, Stone, Wood), and Multi-Hurdle IV15 valuation — powered by the Delta Duck MCP server. Use when analyzing AI disruption risk, SBC dilution, or 15%-hurdle intrinsic value."
---

# Burry AICT Scout — Three-Pillar Audit (Delta Duck MCP)

Execute the three-pillar **Tragic Algebra ⊥ AICT Moat Tier → Multi-Hurdle IV15** framework using verified, USD-normalized data from the **Delta Duck MCP server**.

## MCP Workflow

1. **Pull Reconciled Quantitative & IV15 Baseline**:
   - Resolve ticker via `search_tickers` if needed.
   - Call `run_scorecard` for upfront divergence warnings, reconciled ratios, and baseline AICT/IV15 metrics.
   - Call `get_ticker_deep_audits` to inspect the full **AICT / IV15 Deep Model Inputs** (`ΔE` earnings retention, R&D capitalization, 3Y growth share, earned on new money, debt capacity, excess debt PV15, Hybrid IV15, CIP-adjusted IV15, and the complete **AICT Tier Sensitivity Matrix** JSON).
   - Call `get_ticker_governance` and `get_ticker_financials` for multi-year SBC/buyback dilution trends, revenue segments, and SEC Risk Factor drift.

2. **Audit AI & Competitive Threat in Primary Documents**:
   - Call `get_sec_section` with `search` (`"AI"`, `"artificial intelligence"`, `"competition"`, `"pricing"`, `"Liquidity"`, `"acquisitions"`) and `offset` on the latest 10-K/10-Q/20-F MD&A and Risk Factors.
   - Call `get_earnings_transcript` with `search` and `offset` to read analyst Q&A on AI monetization, pricing power, seat/volume pressure, and CapEx/R&D reinvestment.

## Three Independent Pillars

1. **Pillar 1 — Tragic Algebra (TA)**:
   - Does economic Owner Earnings survive Stock-Based Compensation and dilution?
   - Evaluate `ΔE` (earnings retention ratio), SBC as % of OCF, net share retirement vs. buyback absorption, and classify `TT` (Tragic Trap), `NEAR-TT`, or `NOT-TT`.
2. **Pillar 2 — AI & Competitive Threat (AICT) — Strictly Independent of TA**:
   - Assign an evidence-backed moat tier across the 5-tier spectrum: **FORTRESS** (structural AI beneficiary / irreplicable moat), **CASTLE** (durable moat with manageable AI adaptation), **CHAPEL** (contested moat / pricing pressure), **STONE** (commoditizing / high disruption risk), or **WOOD** (acute structural AI/competitive threat).
   - Explicitly state whether you **confirm or override** Delta Duck's quantitative baseline tier and show the corresponding IV15 from the AICT Tier Sensitivity Matrix.
3. **Pillar 3 — Multi-Hurdle IV15 Valuation**:
   - Present the full per-share spectrum (`IV8`, `IV10`, `IV12`, **IV15**, `IV18`, `P/IV15`, implied 15Y IRR), compare against `10Y DCF` and `Dual-Gate OE`, account for excess debt/M&A commitments uncovered in SEC filings, and treat IV15 as a valuation band rather than a single-point price target.

## Required Output

Lead with a crisp executive verdict table (TA tier, AICT tier, Current Price vs. IV15 & IV10, Implied 15Y IRR, Valuation Zone), followed by Pillar 1, Pillar 2 (with primary-document quotes), Pillar 3 valuation reconciliation, peer comparison, and key thesis-breakers.

## Required Disclosure

End every report with this notice, verbatim:

> Delta Duck's ratings, verdicts and reports are the same for every user and are not personal investment advice. Delta Duck is not paid by any company or third party to promote the securities it covers. Its operator may hold positions in them.
