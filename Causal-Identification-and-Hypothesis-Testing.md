# Causal Identification & Hypothesis Testing

## The core identification problem

Romania's administrative reform is **hypothetical** — proposed for 2023–2025, not yet enacted. There is no post-treatment outcome data for Romania. Every "treatment effect" in this project is therefore one of two things, and the project is explicit about which:

1. A **placebo/specification test** run entirely on Romania's own pre-reform data (Stages 05, 08, 10), used to validate the identification strategy before trusting any transferred estimate.
2. A **transferred counterfactual** — Poland's *observed* 1999 reform effect (from [PL-Capital-Reform-DiD](https://github.com/andrm101/pl-capital-reform-did)), applied to Romania via cross-country generalized synthetic control (Stage 11), used as a prior for what Romania's reform *might* do.

Every output derived from (2) carries `provisional=true` until an out-of-sample calibration gate passes against real Romanian post-reform data — which, as of this writing, it has not.

## Stage 05 — TWFE event study (H0: pre-trends are flat)

**H0:** Demoted and control counties follow parallel trends before the (hypothetical) reform — a necessary condition for standard two-way fixed-effects DiD to be valid.

**Design:** Event-study coefficients around a hypothetical 2025 treatment date, horizons k=−20…+0 (no post-period exists).

**Result — H0 rejected:**

| Outcome | Significant coefficients | Pattern |
|---|---|---|
| ln_population | 11/many | Monotonic downward drift, k=−13 to −0.17 log-pts at k=−4 |
| nat_change_rate | 17 | Persistent negative wedge, up to −2.8/1k across entire window |
| net_migration_rate | 13 | Anomalous spike at k=−4 (+26.8/1k), likely census-year reclassification artefact |
| ln_gva_per_empl | 16 | Negative wedge at k=−20, partly narrows near k=−1 (structural catch-up) |

**Interpretation:** the TWFE parallel-trends assumption fails — expected, since control counties (future regional capitals: Cluj, Iași, Timișoara) are structurally larger and more dynamic than demoted counties. This failure is reported as a **finding that motivates method choice**, not swept aside: it justifies moving to estimators that explicitly model heterogeneous trends (gsynth's interactive fixed-effects model, Stage 11; SDiD, Stage 10).

## Stage 08 — Local projections (specification test)

**H0:** Cross-sectional differences between treated and control counties do not grow with horizon h (parallel-trends, tested dynamically).

**Design:** Jordà (2005) cross-sectional local projections, ΔY_i(h) = Y_{i,2000+h} − Y_{i,2000} ~ treated_i, OLS + HC3 robust SEs, horizons h=0…24 (all pre-reform, since the reform is hypothetical).

**Result:**
- h=0 coefficient = 0.000 for all outcomes (correct by construction).
- h=1…15: confidence intervals span zero for all outcomes — parallel trends supported at short-to-medium horizons.
- h=20…24: modest negative drift emerges (ln_pop: −0.19; nat_change: −2.52/1k), but 90% CIs still overlap zero for population and GVA/employment.

**Interpretation:** divergence is a *slow-building structural drift over 25 years*, not a sharp discontinuity — consistent with gsynth (which explicitly fits pre-treatment trajectories) being the appropriate estimator rather than TWFE.

## Stage 10 — Placebo Synthetic Difference-in-Differences (the key falsification test)

**H0:** A placebo "reform" assigned to a year when nothing happened produces no detectable treatment effect.

**Design:** Arkhangelsky et al. (2021) SDiD. Pseudo-treatment year = 2015 (T0: 1995–2014 pre; T1: 2015–2024 placebo-post). Bootstrap SE (B=200) — the analytic placebo-SE method requires N0 > N1, which is violated here (9 < 33).

**Result — H0 not rejected (placebo passes):**

| Outcome | ATT | SE | 95% CI |
|---|---|---|---|
| ln_population | −0.019 | 0.016 | [−0.051, +0.013] |
| nat_change_rate | −0.228 | 0.400 | [−1.012, +0.557] |
| net_migration_rate | +1.537 | 0.829 | [−0.088, +3.161] |

All three CIs include zero. **This is the desired result** — a placebo test that instead found a significant "effect" would indicate the identification strategy is contaminated by some other pre-existing divergence. GVA and unemployment outcomes were excluded from this test (unbalanced pre-period / NUTS2-broadcast respectively).

## Stage 11 — Cross-country generalized synthetic control (the transferred estimate)

**Design:** gsynth interactive fixed-effects model, donor pool = 383 units total (350 Polish counties + Romanian counties), factor rank r*=1 selected by cross-validation, RMSE range 0.010–0.051 across outcomes.

**Use:** Poland's *observed* reform-cost distribution (mean ATT ≈ −0.015 ln-population, range −0.05 to +0.02) is applied as a prior to Romania's counterfactual trajectory. Three reform-cost scenarios are derived directly from the Polish ATT distribution:

| Scenario | ATT prior | Source |
|---|---|---|
| Pessimistic | −0.045 | Polish SDiD ATT (worst case) |
| Central | −0.015 | Polish GSC average ATT |
| Optimistic | (upper bound of Polish range) | Polish GSC distribution |

**Why this is honestly `provisional`:** this is a *transfer* of an effect estimated on a different country's actual post-reform data, not an estimate of Romania's own post-reform response. The out-of-sample calibration gate — which would validate that Poland's reform-cost distribution actually predicts Romania's eventual outcome — cannot be evaluated until Romania's reform occurs and real post-treatment data exists. The project reports this gate as **not currently passing**, rather than treating the transferred estimate as validated.

---

**Software:** Python (ingestion, event study, local projections), R (`gsynth`, `synthdid`/SDiD via `10_sdid.R`, `11_gsynth.R`). Full stage-by-stage run log and parameter choices: `PROGRESS.md`.
