# Microglia–astrocyte–lactate crosstalk in amyloid pathology

Code and data for *A data-constrained model of microglia–astrocyte–lactate crosstalk in amyloid pathology*, submitted to **Mathematical Biosciences and Engineering**.

Kamila Larripa, Department of Mathematics and Data Science, Cal Poly Humboldt
<kamila.larripa@humboldt.edu>

## What this does

A four-variable ODE model of reactive microglia, reactive astrocytes, interstitial lactate and amyloid plaque. Sixteen parameters, almost none of them measured, are sampled over wide ranges and filtered against six constraints drawn from published mouse amyloid data (C1–C6). The parameter sets that pass all six are called **realistic**, and every result in the paper is reported across that whole set rather than for a single fitted parameter vector.

From 2,097,152 sampled sets, 13,135 are realistic (0.63%).

## Contents

| File | |
|---|---|
| `crosstalk_paper.ipynb` | the analyses and figures reported in the manuscript |
| `environment.yml` | the conda environment the results were produced in |

## Running it

```bash
conda env create -f environment.yml
conda activate crosstalk
jupyter lab crosstalk_paper.ipynb
```

Then run the notebook top to bottom.

`N_FILTER` in Section 2 sets the sample size. It is `2**21` as published; the cell also carries a smaller value for a laptop. `SEED = 2026` fixes the scrambling of the Sobol sequence, so a rerun at the same sample size reproduces the published numbers exactly.

`numbalsoda` compiles the ODE right-hand side through Numba, so the first solve of a session takes a few seconds longer than the rest. The imports cell prints the versions it is running under, and they are recorded in the saved output.

## Runtime

Most of the notebook is fast. On the National Research Platform the filtering of 2,097,152 parameter sets (two ODE solves each) takes about 22 seconds, the representative-set simulations about 5 seconds, and the knockouts about 8 seconds.


## What it produces

Data:

| File | |
|---|---|
| `GSA_crosstalk_realistic_sets.csv` | the 13,135 realistic parameter sets |
| `GSA_crosstalk_realistic_ranges.csv` | 5th–95th percentile ranges of each parameter within them |

Figures, saved as PDF by Section 19:

| File | Figure |
|---|---|
| `GSA_crosstalk_constraints.pdf` | the six constraints against the realistic trajectories |
| `GSA_crosstalk_KS_filtering.pdf` | which parameters decide realism (Kolmogorov–Smirnov) |
| `GSA_crosstalk_prcc_realistic.pdf` | sensitivity within the realistic sets (PRCC) |
| `GSA_crosstalk_representative_set.pdf` | the representative set, all four variables |
| `GSA_crosstalk_knockouts.pdf` | virtual knockouts of astrocyte induction and lactylation |
| `GSA_crosstalk_prcc_partial_residuals.pdf` | monotonicity check behind the PRCCs |
| `GSA_crosstalk_convergence.pdf` | convergence of the statistics with sample size |



## Notes

The filtering cell contains a commented-out `np.savez_compressed` call that caches the whole run. Nothing reads it back; it is there only to let a restarted session skip the filter, and the file is large, so it is off by default.

The data the constraints are built on come from published mouse studies and are cited in the notebook beside each constraint. No animal work was carried out for this paper.
