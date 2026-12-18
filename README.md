# Replication package: Asset Pricing with Expectation Shocks

This repository contains the code and stored simulation output for:

> Elias, Christopher J. (2016). "Asset Pricing with Expectation Shocks." *Journal of Economic Dynamics and Control*, 65, 68–82. https://doi.org/10.1016/j.jedc.2016.02.005

The paper adds persistent expectation shocks to the adaptive learning process in the production and endowment asset pricing economies of a stochastic growth model. It estimates the expectation shock parameters and the learning gain with the method of simulated moments (MSM), and compares simulations of four model variants with U.S. stylized facts: rational expectations without and with expectation shocks (RE1, RE2), and adaptive learning without and with expectation shocks (AL, ALE).

## Requirements

- MATLAB with the Statistics and Machine Learning Toolbox (`corr`) and the Optimization Toolbox (`fmincon`, needed only for `msm.m`).
- No other toolboxes are needed. Two third-party functions are included; see [Third-party code](#third-party-code).

The results in the paper were most likely produced with MATLAB R2014b on Mac OS X. This package was tested with MATLAB R2025a on Windows 11. See [Verification](#verification) for what was tested.

## Contents

There are two folders, `Production Economy` and `Endowment Economy`. Each is self-contained, and its scripts are run from inside it. Files with the same name in the two folders do the same job for the two economies.

| File | Purpose |
|---|---|
| `economy_production.m`, `economy_endowment.m` | Main simulation script. Simulates one model variant and, with the settings given below, computes the statistics in Tables 3–6. |
| `msm.m` | MSM estimation of the expectation shock standard deviation, the expectation shock AR coefficient and the learning gain (Table 2). |
| `Graphs.m` | Draws figures from the stored CSV files. Its first section draws Figure 1 (production) or Figure 2 (endowment). |
| `msm_cf.m` | MSM criterion function: simulates the model and returns the weighted distance between simulated and empirical moments. |
| `msm_calculate_moments.m` | Moments of one simulated series for the MSM. |
| `msm_weightmatrix.m` | Weighting matrix. The published estimates use the identity matrix. |
| `lom_ree.m` | Law of motion under rational expectations. |
| `lom_learn_cg.m` | Law of motion under constant gain learning. |
| `get_ree.m`, `get_steadystates.m`, `get_gammas.m`, `get_vmap.m`, `get_levels.m` | Rational expectations solution, steady state values, coefficients of the other endogenous variables, initial equity price, and conversion from log deviations to levels. |
| `get_returns.m`, `get_returns_cumulative.m` | Equity and risk free returns, and cumulative returns over one, two and four years. |
| `statistics_returns.m`, `statistics_pdratio.m`, `statistics_predictability.m`, `statistics_macro.m` | Statistics of one replication for Tables 3, 4, 5 and 6. |
| `statistics_predictions.m`, `statistics_simulation.m` | Forecast errors of one replication, and medians across replications. |
| `nwest.m`, `covnw.m` | Third-party functions for Newey-West regressions and covariance matrices. |
| `msm_g_st.m` | Differences between simulated and empirical moments at given parameter values. |
| `msm_numderiv.m`, `msm_model.m` | Numerical derivatives for standard errors, and simulation at the estimates. Called only from blocks of `msm.m` that are commented out; the paper reports no standard errors. |
| `lom_learn_ls.m` | Law of motion under least squares learning with a decreasing gain (`lom_type = 2`). Not used in the paper; this option stops with an error with the current versions of the other files. |
| `gammas_pe.txt` | Coefficients of the other endogenous variables; see [Data](#data). |
| `NW.csv` | Moment series from the U.S. data; see [Data](#data). |
| `equityprice.csv`, `pdratio.csv`, `forecast.csv`, `beliefs.csv` | Stored simulation output read by `Graphs.m`; see [Data](#data). |

## Data

### Empirical data

The repository contains no raw data. The stylized facts in Table 1 are computed from quarterly U.S. data for 1947:1–2010:4; Appendix A of the paper describes the series, their sources (CRSP and FRED) and the calculations. The data set and the calculations behind Table 1 are not included here.

The empirical data enter the code in two places:

- Three moments from Table 1 are typed into `msm.m` as targets: the equity return mean (2.0145), and the mean (34.1853) and variance (257.1409, the square of the standard deviation 16.0356) of the price-dividend ratio.
- `NW.csv` (255 rows, 1947:2–2010:4, the same file in both folders) holds, by column: the quarterly equity return in percent, its squared deviation from the sample mean, the price-dividend ratio, its squared deviation from the sample mean, and the product of the deviations of the current and the previous quarter's price-dividend ratio. `msm_weightmatrix.m` reads it to compute a Newey-West covariance matrix of the moments. This matrix does not affect the published estimates, which use an identity weighting matrix.

### Model coefficients

`gammas_pe.txt` has seven rows in each folder, one each for output, consumption, dividends, the bond price, capital, investment and gross profit. Each row holds the coefficients that give the variable as a linear function of the equity price and the other terms in equation (B.3) of the paper. How these coefficients were computed is not documented in the code. A comment in the scripts says that the deep parameters and reduced form coefficients typed into them come from a Mathematica notebook, which is not included. The reduced form coefficients of the production economy (`a1`, `a2`, `b1`) agree with the formulas in Appendix B of the paper.

### Stored simulation output

These files are read by `Graphs.m`. The first column is the period. Only `equityprice.csv` is used for figures in the published paper.

| File | Columns after the period | Used for |
|---|---|---|
| `equityprice.csv` (10,000 rows) | Equity price under RE1 and under ALE | Figure 1 (production), Figure 2 (endowment) |
| `pdratio.csv` (1,997 rows production, 10,000 rows endowment) | Price-dividend ratio under RE1 and under ALE | Not in the published paper |
| `forecast.csv` (256 rows) | Two forecast series and the equity price under RE1 | Not in the published paper |
| `beliefs.csv` (3,001 rows) | Learning coefficient estimates under ALE | Not in the published paper (the supplementary figures show 10,000 periods; see below) |

The settings that regenerate `equityprice.csv` are given under [Figures 1 and 2](#figures-1-and-2). For the other files, the settings found to reproduce them are listed under [Verification](#verification). What the two forecast series in `forecast.csv` are, and how they were generated, is not documented in the code.

## How to replicate

Run all scripts from inside the folder of the economy concerned. The random number seed is 11 in the main scripts and in `msm.m`.

### Table 2 (MSM estimates)

Run `msm.m` in each folder with its settings as they are: 256 periods of data, simulations of 5 × 256 periods of which the first 1,024 are dropped, 2,000 replications, an identity weighting matrix and the interior point algorithm of `fmincon`. The estimates are in `theta_hat`, in the order: standard deviation of the expectation shock innovation, AR coefficient of the expectation shock, learning gain. See [Verification](#verification) for how far this reproduces Table 2 in a current MATLAB release.

### Tables 3–6 (simulation statistics)

One run of `economy_production.m` or `economy_endowment.m` gives one row of each table. The scripts are stored with other settings (one or two long simulations, with most of the statistics switched off), so make these changes first:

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

Leave everything else as it is. The parameter values in the scripts are the estimates in Table 2; `economy_production.m` uses 0.00097 for the expectation shock standard deviation, which Table 2 reports as 0.0010.

Starting values of the learning coefficients are set by `ahoc`, as a multiple of the rational expectations values. The paper gives 0.9 as the starting value for its figures. `economy_production.m` and the `msm_*.m` files in both folders use `ahoc = .9`, but `economy_endowment.m` uses `ahoc = .01`. Leave it at `.01`: the published endowment results are reproduced with that value. With `.9`, the ALE price-dividend ratio has a mean of 29.8156 and a standard deviation of 16.0841, against the published 29.8134 and 16.0873.

After a run, the results are in these workspace variables:

| Table | Variable | Fields |
|---|---|---|
| 3. Asset returns | `stats_returns` | `ER_` equity return, `RF_` risk free rate, `EP_` equity premium; `_mean`, `_std` |
| 4. Price-dividend ratio and dividend growth | `stats_pdratio` | `PD_mean`, `PD_std`, `PD_corr`, `Div_std`, `Div_corr` |
| 5. Equity premium predictability | `stats_predictability` | For horizons of 1, 2 and 4 years: `beta_` median slope, `t_` percent of replications with a *t*-statistic of −1.96 or below, `R_` median adjusted R-squared |
| 6. Macro aggregates | `stats_macro` | `C_` consumption, `Y_` output, `I_` investment; `_std`, `_corr` |

### Figures 1 and 2

Run the first section of `Graphs.m` (`Equity Price Graph`) in the `Production Economy` folder for Figure 1 and in the `Endowment Economy` folder for Figure 2. It reads `equityprice.csv`. Run `Graphs.m` one section at a time (in the MATLAB editor, *Run Section*): some later sections draw over the previous plot, and they show stored output that is not in the published paper.

To regenerate `equityprice.csv`, run the main script with the settings below; the equity price is the first column of `allvariables_levels`. The script keeps only the last of its `n` simulations.

| Economy | `T` | `n` | Column 2 (RE1) | Column 3 (ALE) |
|---|---|---|---|---|
| Production | 11000 | 1 | `lom_type = 1`, `eshock_1_on = 0` | `lom_type = 3`, `eshock_1_on = 1` |
| Endowment | 11000 | 4 | `lom_type = 1`, `eshock_1_on = 0` | `lom_type = 3`, `eshock_1_on = 1` |

### Supplementary appendix figures (learning coefficient estimates)

Set `T = 11000`, `n = 1`, `lom_type = 3` and `eshock_1_on = 1` in the main script, run it, and then run the commented-out plotting block at the end of the script.

### Run time

On a 2020s desktop, one run of a main script with the settings for Tables 3–6 takes about 1 second for RE1 and RE2 and about 10 seconds for AL and ALE. A run for the figures takes less than a second. In `msm.m`, one evaluation of the criterion function takes 5 to 8 seconds. The production estimation took about 7 minutes (60 evaluations in `fmincon`); the endowment estimation had not finished after 9.5 minutes (73 evaluations). Both were timed while running at the same time on one machine.

## Verification

Checked on 18 December 2026 with MATLAB R2025a on Windows 11. The tests were run on a copy of the code, with the settings changes described in this file.

**Tables 3–6, endowment economy.** All four variants reproduce every published number exactly.

**Tables 3–6, production economy.** RE1 reproduces every published number exactly. RE2 does too, except that the median one-year slope in Table 5 is −0.0001 (−0.000052 before rounding) against a published 0.0000. AL and ALE are close to the published numbers but do not match them exactly:

| Statistic | AL published | AL R2025a | ALE published | ALE R2025a |
|---|---|---|---|---|
| Equity return, mean | 1.0201 | 1.0195 | 1.3408 | 1.3408 |
| Equity return, std dev | 0.0935 | 0.0936 | 0.5817 | 0.6039 |
| Risk free rate, mean | 1.0099 | 1.0101 | 1.0739 | 1.0613 |
| Risk free rate, std dev | 0.0885 | 0.0888 | 0.3502 | 0.3491 |
| Equity premium, mean | 0.0086 | 0.0086 | 0.6208 | 0.6031 |
| Equity premium, std dev | 0.0268 | 0.0269 | 0.4822 | 0.5012 |
| Price-dividend ratio, mean | 24.9804 | 24.9759 | 28.7838 | 29.4759 |
| Price-dividend ratio, std dev | 2.4138 | 2.4384 | 15.8277 | 15.5078 |
| Price-dividend ratio, autocorrelation | 0.9918 | 0.9918 | 0.9889 | 0.9885 |
| Dividend growth, std dev | 5.1745 | 5.2456 | 25.6550 | 26.1731 |
| Dividend growth, autocorrelation | −0.0143 | −0.0153 | −0.0018 | −0.0027 |
| Slope, 1 year (median; % significant) | 0.0000; 38.7 | 0.0000; 38.2 | −0.0040; 51.3 | −0.0045; 51.5 |
| Slope, 2 years (median; % significant) | −0.0001; 41.9 | −0.0001; 41.2 | −0.0079; 50.4 | −0.0089; 50.05 |
| Slope, 4 years (median; % significant) | −0.0002; 44.6 | −0.0002; 43.95 | −0.0160; 49.9 | −0.0165; 49.45 |
| Adjusted R-squared, 1, 2, 4 years | 0.1074, 0.1507, 0.1724 | 0.1088, 0.1491, 0.1672 | 0.6476, 0.5734, 0.4507 | 0.6498, 0.5757, 0.4524 |
| Consumption growth, std dev | 0.7014 | 0.7059 | 3.8617 | 3.8525 |
| Consumption growth, autocorrelation | 0.0612 | 0.0623 | −0.0031 | −0.0033 |
| Output growth, std dev | 1.4308 | 1.4311 | 1.4791 | 1.4802 |
| Output growth, autocorrelation | −0.0149 | −0.0151 | 0.0292 | 0.0298 |
| Investment growth, std dev | 4.0136 | 4.0406 | 10.4254 | 10.5616 |
| Investment growth, autocorrelation | −0.0295 | −0.0295 | 0.0014 | 0.0022 |

The cause of these differences has not been established. The simulations under learning in the production economy appear to be sensitive to floating-point rounding, which can differ between MATLAB releases. The projection facility is active in a large share of periods (31% of all simulated periods in the AL runs, 46% in the ALE runs), and the first step of the learning recursion inverts a singular matrix. R2025a returns very large finite values for that inverse. The first 148 rows of the stored production `beliefs.csv` are reproduced when the inverse is set to infinity instead, and only the first row when it is not.

The figure files for Figures 1 and 2 submitted with the paper record MATLAB R2014b on Mac OS X as the program that wrote them, in September 2015. The release used for the tables was not recorded at the time; the author's recollection is that it was most likely the same one.

**Figures 1 and 2.** The first section of `Graphs.m` runs in both folders and draws the published figures from `equityprice.csv` (compared by eye). Regenerating `equityprice.csv` with the settings above reproduces both columns of the endowment file and the RE1 column of the production file to the precision of the stored files. The ALE column of the production file is not reproduced exactly: the regenerated series has a correlation of 0.976 with the stored one.

**Supplementary appendix figures.** With the settings above, the plotting block gives the published endowment figure and a production figure that is similar to the published one but not identical (both compared by eye).

**Table 2.** `msm.m` was run with its stored settings in both folders.

- Production: the run finished and stopped at (0.000974, 0.9400, 0.4706), with a criterion value of 165.0. This does not reproduce the published estimates (0.0010, 0.9548, 0.1607): the AR coefficient is at its lower bound and the gain is much larger. In R2025a the criterion function changes sharply with small changes in the parameters: it is 299.8 at (0.00097, 0.9548, 0.1607), the values in `economy_production.m`, and 20.8 at (0.000971, 0.9548, 0.1607), which also rounds to the published estimates.
- Endowment: the run was stopped after 9.5 minutes, before `fmincon` had finished. After 10 iterations the estimate was (0.01647, 0.9501, 0.3217), with a criterion value of 20.2. The published estimates are (0.0166, 0.9500, 0.3196), at which the criterion value is 21.5. A complete run was not made.
- With `n` reduced to 20, `msm.m` runs to the end without error in both folders.

**Other stored output.** With `T = 11003`, `n = 1`, `economy_endowment.m` as stored reproduces the RE1 column of the endowment `pdratio.csv` (variable `pdratio`), and with `lom_type = 3`, `eshock_1_on = 1` the ALE column, both to the precision of the stored file. With `T = 3000`, `n = 1`, `lom_type = 3`, `eshock_1_on = 1`, the transpose of `Phi` reproduces the endowment `beliefs.csv` to six decimals in all but 2 of its 3,001 rows (largest difference 0.0025). The RE1 column of the production `pdratio.csv` is reproduced with `T = 3000`, `n = 1` (after uncommenting the `statistics_pdratio` line), and the equity price column of `forecast.csv` in both folders with `T = 256*5`, `burn = T-256`, `n = 1`, in each case with `lom_type = 1`, `eshock_1_on = 0`. The ALE column of the production `pdratio.csv`, the production `beliefs.csv` and the two forecast columns of `forecast.csv` were not reproduced.

**Not tested.** Table 1 (no data or code in this repository). The code on macOS or Linux.

## Third-party code

Two files in each folder were written by others and are included because the code calls them:

- `nwest.m`, by James P. LeSage, from his Econometrics Toolbox for MATLAB. Called by `statistics_predictability.m`.
- `covnw.m`, by Kevin Sheppard (copyright notice in the file). Called by `msm_weightmatrix.m`.

The MIT License of this repository covers only the author's own code, not these two files.

## Versions

- **v1.0.0** is the code as it was when the paper was published.
- Changes since v1.0.0:
  - `RandStream.setDefaultStream` was replaced with `RandStream.setGlobalStream` in `msm_g_st.m` and `msm_model.m` in the `Endowment Economy` folder and in `msm_model.m` in the `Production Economy` folder. The original call was removed from MATLAB and stops the code in current releases. The seed and generator are unchanged. The main scripts and `msm_cf.m` already used `RandStream.setGlobalStream`.
  - Editor backup files (`*.m~`) were removed.
  - Third-party files that the code does not call were removed from the `Production Economy` folder: `maxNvalues.m` and `NeweyWestPanelStata.m`.
  - Files that no script calls were removed: `g_st.m`, `numderiv.m` and `simulatemoments.m` from the `Production Economy` folder, which do not run with the current versions of the other files, and `vmap.m` from the `Endowment Economy` folder, which is the same function as `get_vmap.m`.
  - `GAMMAS_pe.txt` in the `Endowment Economy` folder was renamed `gammas_pe.txt`, the name that `get_gammas.m` loads, so that the code also finds the file on systems where file names are case-sensitive.
  - Everything removed is still available in v1.0.0.
  - This README, a license and a citation file were added.

## Citation

If you use this code, please cite the paper above. Citation metadata is in `CITATION.cff`.

## License

The author's code is released under the MIT License; see `LICENSE`. See [Third-party code](#third-party-code) for the files it does not cover.
