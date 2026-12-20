# Code for: Asset Pricing with Expectation Shocks

This repository contains the MATLAB code and stored simulation output for:

> Elias, Christopher J. (2016). "Asset Pricing with Expectation Shocks." *Journal of Economic Dynamics and Control*, 65, 68–82. https://doi.org/10.1016/j.jedc.2016.02.005

The paper adds persistent expectation shocks to the adaptive learning process in the production and endowment asset pricing economies of a stochastic growth model. It estimates the expectation shock parameters and the learning gain with the method of simulated moments (MSM), and compares simulations of four model variants with U.S. stylized facts: rational expectations without and with expectation shocks (RE1, RE2), and adaptive learning without and with expectation shocks (AL, ALE).

## Requirements

- MATLAB with the Statistics and Machine Learning Toolbox.
- The Optimization Toolbox, for `msm.m` only.

## Contents

There are two folders, `Production Economy` and `Endowment Economy`. Each is self-contained, and its scripts are run from inside it. Files with the same name in the two folders do the same job for the two economies.

| File | Purpose |
|---|---|
| `economy_production.m`, `economy_endowment.m` | Main simulation script. Simulates one model variant (Tables 3–6). |
| `msm.m` | MSM estimation of the expectation shock parameters and the learning gain (Table 2). |
| `Graphs.m` | Draws figures from the stored CSV files. Its first section draws Figure 1 (production) or Figure 2 (endowment). |
| `msm_cf.m`, `msm_calculate_moments.m`, `msm_weightmatrix.m`, `msm_g_st.m` | Criterion function, moments and weighting matrix for the MSM. |
| `msm_numderiv.m`, `msm_model.m` | Called only from blocks of `msm.m` that are commented out. |
| `lom_ree.m`, `lom_learn_cg.m` | Law of motion under rational expectations and under constant gain learning. |
| `lom_learn_ls.m` | Least squares learning with a decreasing gain. Not used in the paper. |
| `get_ree.m`, `get_steadystates.m`, `get_gammas.m`, `get_vmap.m`, `get_levels.m` | Rational expectations solution, steady state values, coefficients of the other variables, initial equity price, and conversion to levels. |
| `get_returns.m`, `get_returns_cumulative.m` | Equity and risk free returns. |
| `statistics_returns.m`, `statistics_pdratio.m`, `statistics_predictability.m`, `statistics_macro.m` | Statistics of one replication for Tables 3, 4, 5 and 6. |
| `statistics_predictions.m`, `statistics_simulation.m` | Forecast errors of one replication, and medians across replications. |
| `nwest.m`, `covnw.m` | Newey–West regressions and covariance matrices, by James P. LeSage and Kevin Sheppard. |
| `gammas_pe.txt` | Coefficients that give the other endogenous variables as functions of the equity price. |
| `NW.csv` | Moment series from the U.S. data, read by `msm_weightmatrix.m`. |
| `equityprice.csv`, `pdratio.csv`, `forecast.csv`, `beliefs.csv` | Stored simulation output read by `Graphs.m`. Only `equityprice.csv` is used for figures in the paper. |

## How to run

Run all scripts from inside the folder of the economy concerned.

**Simulations (Tables 3–6).** One run of `economy_production.m` or `economy_endowment.m` gives the statistics for one model variant. The scripts are stored with other settings (one long simulation, with most of the statistics switched off), so make these changes first:

1. Set `n = 2000`.
2. Replace the two lines that set `T` and `burn` with the two commented-out lines below them: `T = 256*5` and `burn = T-256`.
3. Set the model variant:

   | Variant | `lom_type` | `eshock_1_on` |
   |---|---|---|
   | RE1 | 1 | 0 |
   | RE2 | 1 | 1 |
   | AL | 3 | 0 |
   | ALE | 3 | 1 |

4. Uncomment the lines under `%Get Statistics` inside the simulation loop, and the `statistics_simulation` line after the loop.

Leave everything else as it is, including `ahoc`, which sets the starting values of the learning coefficients. A run takes about 1 second for RE1 and RE2 and about 10 seconds for AL and ALE. After a run, the results are in the workspace variables `stats_returns` (Table 3), `stats_pdratio` (Table 4), `stats_predictability` (Table 5) and `stats_macro` (Table 6).

**Estimation (Table 2).** Run `msm.m` with its settings as they are. The estimates are in `theta_hat`, in the order: standard deviation of the expectation shock innovation, AR coefficient of the expectation shock, learning gain. A run takes several minutes or more.

**Figures 1 and 2.** Run the first section of `Graphs.m` (`Equity Price Graph`) in the `Production Economy` folder for Figure 1 and in the `Endowment Economy` folder for Figure 2. Run `Graphs.m` one section at a time (in the MATLAB editor, *Run Section*); the later sections show stored output that is not in the paper.

## Notes

- The raw data are not in the repository. Appendix A of the paper describes the series and their sources (CRSP and FRED).
- Results for the variants with learning (AL, ALE) in the production economy depend on the MATLAB release and can differ from the published tables. The same holds for the estimates from `msm.m`.
- The tag `v1.0.0` is the code as it was when the paper was published. Since then, one call in three files was updated so that the code runs in current MATLAB releases (`RandStream.setGlobalStream`), `GAMMAS_pe.txt` in the `Endowment Economy` folder was renamed `gammas_pe.txt`, the name the code loads, and files that the code does not use were removed.

## Citation and license

If you use this code, please cite the paper above; the details are in `CITATION.cff`. The author's code is released under the MIT License; see `LICENSE`. The license does not cover `nwest.m` and `covnw.m`, whose rights remain with their authors.
