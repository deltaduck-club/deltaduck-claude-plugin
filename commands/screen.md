---
description: "Run a global quantitative stock screen across 25,000+ equities using filter expressions on any valuation, quality, growth, forensic, or capital-return metric."
argument-hint: "[criteria, e.g. \"Japanese industrials with ROIC > 15 and EV/OE < 12\" or \"cheap net-cash small caps\"]"
---

Run a global quantitative stock screen via the Delta Duck MCP server for: **$ARGUMENTS**

1. Translate the request into `run_screener` arguments. There are no preset modes: express every strategy as `filters` (column -> expression, all ANDed) plus `sort_by` / `sort_dir`. Starting points:
   - Buffett / owner earnings: `sbc_adjusted_ronta_pct` `>20`, `ev_to_sbc_adjusted_oe` `0..15`; sort by `ev_to_sbc_adjusted_oe` asc
   - Greenblatt magic formula: `magic_formula_rank` `>0`; sort by `magic_formula_rank` asc
   - AICT / IV15 value: `price_to_iv15` `0..1`; sort by `price_to_iv15` asc
   - Asset bargains: `ev_to_tbv` `0..1`, `net_cash_to_mkt_cap_pct` `>0`; sort by `ev_to_tbv` asc
   - Forensic red flags / shorts: `beneish_m_score` `>-1.78`, `altman_z_score` `<1.8`; sort by `screener_short_score` desc
2. Apply any requested `sector`, `country`, `min_mcap_m`, `max_mcap_m`, and `limit`. If a column name is rejected, pick the right one from the list in the error.
3. Present the ranked results table with key metrics and offer to run `/scorecard`, `/buffett`, `/lynch`, or `/burry-aict` on the top 2–3 standout candidates.
