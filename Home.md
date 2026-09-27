# RO-Administrative-Reform

**Causal impact analysis of Romania's proposed administrative reform, transferring Poland reform-cost priors via cross-country synthetic control.**
42 NUTS3 counties · provisional=true honestly enforced · Phase 2 of a three-project research programme.

## Abstract

Romania's 2023–2025 proposed administrative reform would strip ~33 county seats (județe) of capital status — a shock structurally near-identical to Poland's 1999 reform, which demoted several voivodeship capitals. This project applies the causal-inference framework validated in [PL-Capital-Reform-DiD](https://github.com/andrm101/pl-capital-reform-did) to Romania, but with a critical honesty constraint: **Romania's reform has not occurred yet.** There is no post-treatment data. Every treatment-effect estimate in this project is therefore a *transferred/counterfactual* estimate — built by applying Polish reform-cost priors (via cross-country generalized synthetic control, gsynth) to Romania's pre-reform panel — not an observed causal effect. The project enforces `provisional=true` on every output until an out-of-sample calibration gate passes against real post-reform data, and that gate is currently reported as **not yet passing** rather than glossed over.

See [Causal Identification & Hypothesis Testing](Causal-Identification-and-Hypothesis-Testing) for the full placebo-test and identification-strategy writeup.

## Key findings

- **`provisional=true`** across every estimate — transferred/counterfactual, not observed causal effects
- Placebo Synthetic Difference-in-Differences (SDiD): ATT ≈ 0 on all 3 outcomes, all 95% CIs include zero — exactly what an honest identification strategy should show pre-treatment
- TWFE event-study pre-trends are **not flat** (11–17 significant coefficients per outcome) — this failure is expected and *motivates* the switch to gsynth's interactive fixed-effects model, not a flaw glossed over
- Cross-country generalized synthetic control: 383 units (350 Polish donors), r*=1 factor, RMSE 0.010–0.051
- NUTS3 suitability scoring: 42 Romanian counties, 17 Tier-1, linking into the [EU-MegaCampus-Siting](https://github.com/andrm101/eu-megacampus-siting) programme
- Mixed-Group Panel VAR forecasts 2025–2040 across status-quo / counterfactual / innovation-hub scenario paths
- Out-of-sample calibration gate does **not yet pass** — flagged honestly, pending real post-reform data

## What it delivers

1. Historical pre-reform panel (1995–2024) at NUTS3 level for all 42 Romanian counties
2. Cross-country generalized synthetic control estimates using Poland as donor pool (383 units, 350 Polish donors)
3. Mixed-Group Panel VAR forecasts across status-quo / counterfactual / innovation-hub scenarios
4. NUTS3 suitability scoring (42 counties, 17 Tier-1)
5. Policy Lab interface (React dashboard) for exploring scenario trade-offs

## Figures

![Parallel trends check](images/f02_parallel_trends.png)
*Pre-reform trend comparison, demoted vs. control counties.*

![Event study — ln(population)](images/f05_eventstudy_ln_population.png)
*TWFE event-study coefficients — pre-trends not flat, motivating gsynth.*

![Placebo SDiD trend](images/f10_sdid_trend.png)
*Synthetic Difference-in-Differences placebo test — 2015 pseudo-treatment, ATT≈0.*

![Cross-country generalized synthetic control (aggregate)](images/f11_gsynth_aggregate.png)
*Aggregate treated-vs-counterfactual trajectory, Polish donor pool.*

![Mixed-group Panel VAR impulse response](images/f09_pvar_irf.png)
*MG-VAR forecast impulse responses across 3 scenario paths.*

## Architecture

```mermaid
flowchart TD
    Eurostat["Eurostat NUTS3 data"] --> Ingest["01_ingest.py"]
    Ingest --> Treatment["02_build_treatment.py — 33 at-risk counties"]
    Treatment --> Merge["03_merge_panel.py — Gold: 1258 rows x 27 cols"]
    Merge --> EDA["04_eda.py"]
    Merge --> DiD["05_did_eventstudy.py — pre-trends not flat -> motivates gsynth"]
    PLDonors["Poland donor pool (350 units, PL-Capital-Reform-DiD)"] --> Gsynth["11_gsynth.R — cross-country transfer"]
    Merge --> Gsynth
    Merge --> SDiD["10_sdid.R — placebo: ATT ~ 0"]
    Merge --> LP["08_local_projections.py"]
    Merge --> Suitability["build_nuts3_suitability.py — 42 counties, 17 Tier-1"]
    Merge --> PVAR["09_pvar_forecast.py — MG-VAR, 3 scenario paths"]
    PVAR --> ROI["13_innovation_roi.R + innovation_hub path"]
    ROI --> Dashboard["dashboard/ — React Policy Lab"]
    Suitability --> Dashboard
```

## Pages

- [Causal Identification & Hypothesis Testing](Causal-Identification-and-Hypothesis-Testing)
