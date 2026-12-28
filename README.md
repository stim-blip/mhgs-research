# Hard to Fool in Gold: Auditing 52 Systematic Hypotheses Across 17 Years and 394 Million Ticks (v1.1)

**Author:** Muhammad Nizar, Independent Quantitative Researcher  
**Version:** 1.1 (December 28, 2026) · **Series:** Monograph No. 1 (*Hard to Fool* Trilogy) · **JEL:** G11, G14, G17, C52, C58  
**Links:** [Portfolio](https://stim-blip.github.io/) · [LinkedIn](https://www.linkedin.com/in/muhammad-nizar-dev/) · [GitHub](https://github.com/stim-blip)

> **[Full 16-Page Monograph v1.1 (PDF) + `five_gate_audit.py` Validation Toolkit on Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-gold)** · **[Read Free 2-Page Sample Excerpt (PDF)](MHGS_Free_Sample_2Pages.pdf)**

---

## What Is New in Version 1.1 (11-Year Back-in-Time Out-of-Sample Audit)

Version 1.1 expands the raw bid-ask gold tick archive from 7 years (`309.4M` ticks, `2020–2026`) to **11 full years (`394.4M` ticks across 132 monthly archives, `2016–2026`)**, adding **85.0 million untouched out-of-sample ticks (`2016–2019`)** with zero parameter modification:
- **Untouched 2016–2019 Microstructure Proof:** Unfiltered intraday reversion loses **`−13.0%`** across `605` trades (`Exp −3.73p`, `PF 0.61`, `t = −4.08`) under wide legacy spreads (`1.74–3.90 bps`), whereas the frozen one-line dimensionless liquidity filter (`spread <= 1.5 bps` & `spread/ATR <= 0.08`) **blocks all 605 losing trades automatically (`0` fills)**.
- **5-Gate Overfitting Seal Cleared (`5/5` at `N_eff`):** Expanding the Hybrid audit to 11 years drops **CSCV PBO from `52.6%` (flagged) down to `17.5%` (PASS)** across 924 splits, with **Sharpe `+1.24`** (`2x MFT: +1.20`), **MaxDD `4.8%`**, **Calmar `1.36`**, **`t = +4.12`**, **`11/11` positive years (`100%`)**, and **SPA `p = 0.0020`**.
- **Honest Regime Caveat:** `373` of `391` realized intraday fills (`95%`) occur in the compressed-spread `2024–2026` liquidity regime (`0.47–0.70 bps`), confirming the intraday leg behaves as a conditional liquidity booster alongside the 17-year all-weather LFT core.

---

## Research Scope and Pipeline

| Dimension | Specification |
|---|---|
| Daily Point-in-Time Data | 17 years (`2010–2026`, `4,139` active days, `0` NaN, explicit macro publication lags) |
| Raw Tick Archive (v1.1) | **11 years (`2016–2026`, `394.4M` raw bid-ask ticks across 132 monthly binary archives)** |
| Simulation Stack | Custom Rust tick parser + Python/Numba tick simulator (gap-SL, 200ms latency, news blackout) |
| Core Engine | 5-module separation (Alpha, Cost, Risk, Portfolio, Execution) + `10/10` bit-for-bit causality tests |
| Statistical Governance | 52 pre-registered trials + 5-Gate Overfitting Seal (`5/5 PASS` LFT 17Y & Hybrid 11Y) + 17,000-path MC |

---

## Selected Exhibits

### Figure 1. Intraday Breakout Falsification and ML Showdown
![Breakout Falsification and ML Showdown](assets/fig1_graveyard_and_ml.png)

### Figure 2. 17-Year MHGS Low-Frequency Core vs. Passive Gold (2010–2026)
![17-Year Risk-Adjusted Performance](assets/fig2_17y_equity_dd.png)

### Figure 4. Five-Gate Overfitting Self-Audit (CSCV PBO Across 924 Splits: 17Y LFT vs. 7Y vs. 11Y Hybrid)
![CSCV PBO Diagnostic](assets/fig4_cscv_pbo_diagnostics.png)

---

## The *Hard to Fool* Quantitative Research Trilogy
1. **Monograph No. 1 (Gold, v1.1):** [stim-blip/mhgs-research](https://github.com/stim-blip/mhgs-research) *(this repository)* · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-gold)
2. **Monograph No. 2 (Crypto):** [stim-blip/mpcs-research](https://github.com/stim-blip/mpcs-research) · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-crypto)
3. **Monograph No. 3 (Multi-Asset + Dynamic MM):** [stim-blip/mabc-research](https://github.com/stim-blip/mabc-research) · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-multi-asset)

---

## Citation (BibTeX)
```bibtex
@techreport{nizar2026hardtofool,
  author      = {Muhammad Nizar},
  title       = {Hard to Fool in Gold: Auditing 52 Systematic Hypotheses Across 17 Years and 394 Million Ticks},
  year        = {2026},
  month       = {December},
  institution = {Independent Quantitative Research},
  note        = {Version 1.1, Multi-Horizon Gold Systematic (MHGS) Monograph, Series No. 1}
}
```

---
*Disclaimer: This repository holds research summaries and exhibits for educational and quantitative research purposes only. Proprietary trading parameters and live execution code are withheld. Nothing here is investment advice.*
