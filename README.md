<div align="center">

# FX Macro Edge Finder v2.1

**Multi-Horizon Cross-Sectional Macro Engine for G8 / G10 Foreign Exchange**

*Pure Point-in-Time data governance, orthogonal Strategic vs. Tactical pillars, walk-forward Ridge shrinkage with embargo, and autocorrelation-preserving placebo verification.*

[![Python](https://img.shields.io/badge/Python-3.10%2B-0F172A?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Tests](https://img.shields.io/badge/pytest-3%20passed-0F766E?style=flat-square)](#quickstart-synthetic-environment)
[![Leakage](https://img.shields.io/badge/Perturbation%20Leak-%E2%89%A4%202.93e--14-1D4ED8?style=flat-square)](#pure-pit-integrity--empirical-validation)
[![Sharpe](https://img.shields.io/badge/Confluence%20Sharpe-1.146%20(SQN%203.89)-334155?style=flat-square)](#pure-pit-integrity--empirical-validation)
[![Mode](https://img.shields.io/badge/Code-Sanitized%20Synthetic%20Demo-B45309?style=flat-square)](DISCLAIMER.md)

[Architecture](#pipeline-architecture) · [Empirical Results](#pure-pit-integrity--empirical-validation) · [v2.0 → v2.1 Innovations](#key-methodological-innovations-v20--v21) · [Synthetic Demo](#synthetic-demo-output) · [Quickstart](#quickstart-synthetic-environment) · [Whitepaper](docs/Edge_Finder_v2_1_Technical_Documentation.pdf)

</div>

---

> **IP & ANTI-REVERSE-ENGINEERING NOTICE**
>
> This repository showcases the conceptual architecture, Point-in-Time (PIT) governance, walk-forward shrinkage framework, and anti-overfitting statistical validation of Edge Finder v2.1. Exact pillar definitions, lag schedules, shrinkage priors, risk-budgeting caps, nonlinear conviction mappings, and production block selections are intentionally redacted. Executable scripts run strictly on **stylized synthetic multi-currency factor panels** using generic textbook placeholders. See [`DISCLAIMER.md`](DISCLAIMER.md).

---

<p align="center">
  <img src="docs/assets/ef_architecture.png" alt="FX Edge Finder v2.1 5-stage Pure-PIT cross-sectional architecture diagram" width="100%" />
</p>

---

## Executive Highlights

| Evaluation Layer (Anonymized G8 / G10 Research) | Key Metric | Value |
|---|---|---|
| **21d Combined Signal** *(Window A / Window B OOS)* | Mean Non-Overlap Spearman IC | **`+0.160`** / **`+0.144`** |
| **21d Official Benchmark Breadth** | Pairs with `IC > 0` | **`13 / 14`** (A) · **`12 / 14`** (B) |
| **Daily Cross-Sectional Rank IC (`h = 21d`)** | Mean IC (Newey-West HAC t-stat) | **`+0.136` (`t = +4.66`)** |
| **5d Combined Signal (21d model evaluated at 5d)** | Pairs `IC > 0` · XS IC (NW t) | **`14 / 14`** · `+0.075` (`t = +4.98`) |
| **Look-Ahead Perturbation Audit** *(+35% FX / +250 bps shock)* | Max pre-cutoff signal deviation | **`≤ 2.93e-14`** *(bit-exact)* |
| **Pure-PIT + Confluence + ELSM Filter (Core, 28 pairs)** | Sharpe · Profit Factor · MaxDD · SQN | **`1.146`** · `1.53` · `-9.63 R` · **`3.89`** |

> Full horizon tables (`h = 1d`, `5d`, `21d`), benchmark comparisons, R-multiple variants, and bootstrap p-values are reported in [`RESULTS.md`](RESULTS.md).

---

## 1. Conceptual & Macroeconomic Rationale

Systematic FX models routinely fail out-of-sample due to three avoidable engineering errors:

| Failure Mode | Why Naive Models Break OOS | Edge Finder v2.1 Solution |
|---|---|---|
| **Factor Double-Counting & Collinearity** | Mixing nominal policy rates, Taylor gaps, inflation prints, and macro composites causes unstable OLS weight flips. | Strict orthogonalization of **Strategic** vs. **Tactical** pillars, decoupling policy rates from inflation under independent risk budgets. |
| **Data Revision & Publication Bias** | Final-revised GDP/CPI/labor series inject phantom predictability unavailable in real time. | **Pure-PIT** audit stripping all revisable national-account series and enforcing strict publication lags + cross-sectional scale anchors. |
| **Unconstrained Overfitting** | Unregularized factor timing chases noise and inflates in-sample t-stats under autocorrelated FX signals. | Expanding walk-forward **L2 Ridge shrinkage** toward an economic prior with mandatory embargo, Newey-West HAC errors, and circular-shift placebo testing. |

---

## 2. Pipeline Architecture

1. **Pure-PIT Data Alignment** — Separates non-revisable real-time release prints from lagged macro series across the G10 estimation panel (mapped to G8 tradable currencies), standardized cross-sectionally rather than against arbitrary rolling windows.
2. **Orthogonal Pillar Construction** — Splits inputs into **Strategic** (Monetary Policy, Real Value, Macro Pillars) and **Tactical** (Rate-FX Gap, Positioning, Calendar Seasonality, Risk Fragility) families *(exact definitions redacted)*.
3. **Walk-Forward Ridge Shrinkage with Embargo** — Fits expanding-window regularized weights on non-overlapping multi-step excess returns (spot + lagged carry), enforcing a mandatory `embargo_steps` gap, non-negativity, and covariance risk caps *(production priors redacted)*.
4. **Multi-Horizon Signal & Conviction Scaling** — Converts currency expected excess returns into pair differentials (`Base - Quote`), volatility-normalized conviction scores, and Strategic/Tactical agreement flags.
5. **Protocol Verification Suite** — Audits every output using non-overlapping Spearman IC/ICIR, daily cross-sectional rank IC with Newey-West HAC t-statistics, circular-shift placebo permutation testing, and VaR-based R-multiple simulation.

---

## 3. Key Methodological Innovations (v2.0 → v2.1)

- **Decoupling Monetary Policy from Inflation**: Policy-rate expectations and inflation pressure are isolated into separate pillars instead of merged inside a composite Taylor gap, eliminating hidden collinearity while preserving both signals under independent risk budgets.
- **Cross-Sectional Common Scale vs. Time-Series Z-Scores**: Currency fundamentals are scored relative to the G10 cross-section per step, removing non-stationary rolling-window distortion.
- **Pure-PIT vs. Revised Series Audit**: Stripping revisable national-account series actually **improved** cumulative R-multiple expectancy (`+83.68 R` vs. `+73.62 R`), proving real-time release discipline beats backward-revised data.
- **Removal of Dilutive Trend Overlays**: Diagnostic isolation showed legacy technical momentum/trend overlays carried negative out-of-sample IC (`-0.111` / `-0.108`). Removing them eliminated ~45% signal dilution.
- **Autocorrelation-Preserving Circular Placebo Test**: Shifting each pair's signal circularly by random phase offsets destroys true economic alignment while preserving autocorrelation structure — preventing false discoveries from overstated naïve t-stats.

---

## 4. Pure-PIT Integrity & Empirical Validation

<p align="center">
  <img src="docs/assets/ef_empirical_validation.png" alt="Edge Finder v2.1 anonymized empirical validation: 21d signal layers vs benchmarks and 28-pair R-multiple simulation progression" width="100%" />
  <br />
  <em>Left: 21-day non-overlapping Spearman IC across Window A (extended) and Window B (recent OOS), showing sustained advantage over Walk-Forward IC and Ridge benchmarks. Right: R-multiple risk-adjusted simulation progression across 28 G8 crosses (causal 5d Historical VaR stops, carry, and 1–3 bps round-trip spreads).</em>
</p>

### Governance & Multiple-Testing Caveats

- Because architectural choices (such as separating policy rates from inflation in v2.1) were informed by prior research diagnostics, **Deflated Sharpe Ratios (`DSR`)** and forward out-of-sample paper-trading tracking are enforced before allocating live risk capital.
- Full transparency on sample construction, caveats, and all 4 R-multiple variants (`Pure-PIT Base` through `Pure-PIT + Confluence + ELSM Filter Core`) is maintained in [`RESULTS.md`](RESULTS.md).

---

## 5. Synthetic Demo Output

Running `python -m edge_finder_v2.demo` executes the sanitized pipeline on a synthetic 2,400-step G10/G8 panel (`seed = 101`), evaluating cross-sectional IC, 14 official benchmark pairs, and the circular-shift placebo permutation test:

<p align="center">
  <img src="docs/assets/ef_synthetic_demo.png" alt="Edge Finder v2.1 synthetic architecture demo: circular-shift placebo permutation test and 14 synthetic benchmark pair ICs" width="100%" />
  <br />
  <em><strong>Illustrative synthetic data only</strong> — demonstrates the autocorrelation-preserving circular-shift placebo test (250 draws) and non-overlapping pair IC diagnostics. Does not represent live or historical production performance.</em>
</p>

---

## 6. Repository Structure

```text
fx-macro-edge-finder/
├── edge_finder_v2/
│   ├── model.py              # Sanitized cross-sectional z-score, WF Ridge, NW-HAC & placebo suite
│   ├── synthetic_data.py     # Stylized G10/G8 multi-currency factor & carry panel generator
│   ├── demo.py               # Executable end-to-end architecture walkthrough
│   ├── config.example.yaml   # Placeholder configuration schema
│   └── tests/
│       └── test_ef_demo.py   # Causal invariance & smoke tests
├── docs/
│   ├── Edge_Finder_v2_1_Technical_Documentation.pdf  # Full institutional whitepaper
│   └── assets/                                       # Architecture diagram & validation charts
├── RESULTS.md                # Full anonymized IS/OOS, Grinold & R-multiple tables
├── DISCLAIMER.md             # IP & anti-reverse-engineering terms
├── pyproject.toml
└── requirements.txt
```

---

## 7. Quickstart (Synthetic Environment)

```bash
git clone https://github.com/OptiWealthSolutions/fx-macro-edge-finder.git
cd fx-macro-edge-finder

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Run the sanitized synthetic demo
python -m edge_finder_v2.demo

# Run unit & causal-invariance tests
pytest -v
```

Sample output:

```text
=== Edge Finder v2.1 Synthetic Architecture Demo (Sanitized Placeholder Mode) ===
Steps simulated: 2400 | Official pairs evaluated: 14
Cross-Sectional Rank IC: +0.1177 (Newey-West t = +4.54) | Pairs IC > 0: 13/14
Circular Placebo Test -> Real Mean IC: +0.1156 vs. Placebo Mean: -0.0071 (p = 0.000)
3 passed in 0.75s
```

---

## 8. Documentation & Related Work

- **Technical Whitepaper (PDF)**: [`docs/Edge_Finder_v2_1_Technical_Documentation.pdf`](docs/Edge_Finder_v2_1_Technical_Documentation.pdf)
- **Full Anonymized Validation Tables**: [`RESULTS.md`](RESULTS.md)
- **IP & Redaction Terms**: [`DISCLAIMER.md`](DISCLAIMER.md)
- **Companion Event-Driven Surprise Engine**: [`elsm-macro-surprise-engine`](https://github.com/OptiWealthSolutions/elsm-macro-surprise-engine) (ELSM)
- **Local Macro Research Terminal**: [`Research-Platform`](https://github.com/OptiWealthSolutions/Research-Platform)
