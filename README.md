# Hard to Fool in Gold: Auditing 52 Systematic Hypotheses Across 17 Years and 309 Million Ticks

**Author:** Muhammad Nizar, Independent Quantitative Researcher  
**Version:** 1.0 (December 27, 2026) · **JEL:** G11, G14, G17, C52, C58  
**Links:** [LinkedIn](https://www.linkedin.com/in/muhammad-nizar-dev/) · [GitHub](https://github.com/stim-blip)

> **[Full 15-Page Monograph (PDF) + `five_gate_audit.py` Validation Toolkit on Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-gold)** · **[Read Free 2-Page Sample Excerpt (PDF)](MHGS_Free_Sample_2Pages.pdf)**

---

## Research Scope and Pipeline

Public summary and exhibits from an independent empirical study of false discoveries, intraday microstructure falsification, and multi-horizon validation in spot gold.

| Dimension | Specification |
|---|---|
| Daily Point-in-Time Data | 17 years (`2010–2026`, `4,269` days, `0` NaN, explicit macro publication lags) |
| Raw Tick Archive | 7 years (`2020–2026`, `309.4M` raw bid-ask ticks across 84 monthly binary archives) |
| Simulation Stack | Custom Rust tick parser + Python/Numba tick simulator (gap-SL, 200ms latency, news blackout) |
| Core Engine | 5-module separation (Alpha, Cost, Risk, Portfolio, Execution) + `10/10` bit-for-bit causality tests |
| Statistical Governance | 52 pre-registered trials (JSONL ledger) + 5-Gate Overfitting Seal + 17,000-path Monte Carlo |

---

## Abstract

This study audits 52 pre-registered systematic trading hypotheses in spot gold across 17 years of Point-in-Time daily cross-asset data (2010–2026) and 309.4 million real bid-ask ticks (2020–2026). First, 5 of 5 intraday breakout architectures fail out-of-sample after tick-level spreads and gap slippage, showing that 15-minute gold microstructure exhibits post-compression mean reversion rather than breakout continuation. Second, across a five-year purged and embargoed walk-forward test (2022–2026, 20 quarters), regularized machine learning meta-labeling (`L2 Ridge` +0.76 Sharpe; `Random Forest` +0.60) loses to a single dimensionless liquidity-ratio filter (+0.99). Third, a five-gate overfitting audit exposes a clear horizon split in our sanitized Multi-Horizon Gold Systematic (MHGS) composite: the 17-year low-frequency core clears all five gates (Sharpe +0.97, MaxDD 13.2%, CSCV PBO 16.1%, Hansen SPA p = 0.002, t = +3.94), whereas the 7-year hybrid posts higher headline efficiency (Sharpe +1.25, MaxDD 4.8%, true 2x cost Sharpe +1.12) but triggers a PBO flag (52.6%).

---

## Selected Exhibits

### Figure 1. Intraday Breakout Falsification and ML Showdown (309M Ticks)
![Breakout Falsification and ML Showdown](assets/fig1_graveyard_and_ml.png)

### Figure 2. 17-Year MHGS Low-Frequency Core vs. Passive Gold (2010–2026)
![17-Year Risk-Adjusted Performance](assets/fig2_17y_equity_dd.png)

### Figure 4. Five-Gate Overfitting Self-Audit (CSCV PBO Across 924 Splits)
![CSCV PBO Diagnostic](assets/fig4_cscv_pbo_diagnostics.png)

---

## Contents of the Full Monograph (15 Pages)
1. Introduction and Four Empirical Findings
2. Related Literature (Bailey and López de Prado, Hansen, Harvey–Liu–Zhu, Gençay, Santoni et al., Zhang, Sculley, Zarattini et al., Mesfin)
3. Data Integrity, Execution Costs, and Zero-Skew 5-Module Architecture
4. Empirical Falsification: The 52-Trial Graveyard
5. Financial Machine Learning vs. One-Line Mechanical Rules (5-Year Purged Walk-Forward)
6. Multi-Horizon Orthogonal Synthesis: Sanitized MHGS Case Study and Sub-Period Splits
7. Five-Gate Overfitting Self-Audit and 17,000-Path 4-Type Monte Carlo Suite
8. Scope, Limitations, Forward Reconciliation Protocol, and Conclusion
- Appendix A: Usage Guide for `five_gate_audit.py`

> **[Get the Full Monograph PDF + `five_gate_audit.py` on Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-gold)**

---

## The *Hard to Fool* Quantitative Research Trilogy
1. **Monograph No. 1 (Gold):** [stim-blip/mhgs-research](https://github.com/stim-blip/mhgs-research) *(this repository)* · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-gold)
2. **Monograph No. 2 (Crypto):** [stim-blip/mpcs-research](https://github.com/stim-blip/mpcs-research) · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-crypto)
3. **Monograph No. 3 (Multi-Asset + Dynamic MM):** [stim-blip/mabc-research](https://github.com/stim-blip/mabc-research) · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-multi-asset)

---

## Citation (BibTeX)
```bibtex
@techreport{nizar2026hardtofool,
  author      = {Muhammad Nizar},
  title       = {Hard to Fool in Gold: Auditing 52 Systematic Hypotheses Across 17 Years and 309 Million Ticks},
  year        = {2026},
  month       = {December},
  institution = {Independent Quantitative Research},
  note        = {Version 1.0, Multi-Horizon Gold Systematic (MHGS) Monograph}
}
```

---
*Disclaimer: This repository holds research summaries and exhibits for educational and quantitative research purposes only. Proprietary trading parameters and live execution code are withheld. Nothing here is investment advice.*
