---
name: deep-value-scout
description: "Evaluates cheap, unloved, or mispriced stocks on EV/Owner Earnings, Owner Earnings Yield, growth-adjusted multiples (PEG), and whether market hatred is temporary/irrational vs. structural impairment, powered by the Delta Duck MCP server. Use when hunting deep-value bargains or diagnosing a sharp selloff."
---

# Deep Value Scout — Hated-but-Sound Framework (Delta Duck MCP)

Identify companies that are **cheap on Owner Earnings, cheap for their growth, and hated for a temporary or already-priced-in reason** using the **Delta Duck MCP server** (`https://deltaduck.club/mcp`).

## MCP Workflow

1. Call `search_tickers` if needed, then `run_scorecard`, `get_ticker_deep_audits`, `get_ticker_governance`, and `get_ticker_financials`.
2. Call `get_scout_rubric` (`skill_id: "deepvalue"`) for complete scoring bands (ignore local CLI instructions).
3. Audit the cause of the selloff with `get_sec_section` (`search` / `offset`) and `get_earnings_transcript` (`search` / `offset`).

## Core Evaluation

1. **EV / Owner Earnings (Pre-SBC & SBC-Adjusted / Dual-Gate)**: `<8x` excellent, `8–12x` good, `12–18x` fair, `>18x` expensive. Reconcile any divergence between Dual-Gate OE, Clean FCF, and annual DCF Base CF.
2. **Owner Earnings Yield & Growth-Adjusted Multiples**: Compare OE Yield against risk-free hurdle rates; compute Forward and Trailing PEG with explicit growth periods.
3. **Sentiment & Selloff Diagnosis**: Review drawdown from peak, Anchored VWAP, short interest, institutional ownership, and insider Form 4 buying/selling.
4. **Temporary vs. Structural Test**: Cite primary-document evidence from MD&A, Risk Factors, and earnings Q&A to decide whether the business is genuinely impaired or irrationally mispriced, ending with a clear verdict.
