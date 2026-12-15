# Lomax inference under block generalized progressive hybrid censoring

Course project for DA 2141 Statistics for Data Science (IIT Guwahati, instructor Dr. Amulya Mahto).

Life tests are often split across several test facilities and stopped before every unit fails. This project looks at
**block generalized progressive hybrid censoring (BGPHC)**: n units are split into k blocks, and each block is tested in
its own facility under a generalized progressive hybrid scheme (stop at time T or at the m-th failure, but always see at
least kappa failures, with units withdrawn along the way). Lifetimes follow a **Lomax** (Pareto II) distribution with a
facility-specific shape `alpha_i` and a common scale `lambda`.

## What's in it

- likelihood for the BGPHC Lomax model, and a sufficient condition for the MLE to exist
- **MLE** with asymptotic CIs (observed Fisher information + delta method)
- **order-restricted MLE** for `alpha_1 <= alpha_2 <= alpha_3`, via isotonic regression (PAVA)
- **generalized pivotal quantities**: the Lomax pivot for `lambda` turns out to be decreasing with a finite limit,
  so the usual pivotal algorithm needs a truncation step
- **Bayes estimators** with a joint Gamma-Dirichlet prior (and an ordered version), computed by importance sampling,
  under squared error and LINEX loss, with HPD intervals
- a Monte Carlo study (18 designs x 2,000 replications) and a real data example

## Main results

**Simulation** (3 facilities, true `alpha = (0.5, 0.75, 1.0)`, `lambda = 1`; 3 sample sizes x 2 time limits x 3 removal schemes):

- the MLE of the shape parameters is unstable when the test is small or short
- pivotal intervals stay close to the nominal 95% (93-97% coverage in every design), while the MLE intervals for `lambda`
  only cover 81-90% of the time
- the order-restricted Bayes estimator has the smallest errors overall (lowest median MSE)

**Real data:** excess fatalities in British coal-mining disasters, split into three 20-year periods. The Lomax model fits
every period, a common scale is supported (LRT p = 0.65), and the shape parameter increases over time.

Full details are in [report/Final_Report.pdf](report/Final_Report.pdf), slides in [presentation/Presentation.pdf](presentation/Presentation.pdf).

## Layout

```
code/
  lomax_bgphc/          the package
    model.py            Lomax pdf/cdf/reliability/hazard, random numbers
    censoring.py        generating block GPHC samples, applying a scheme to complete data
    likelihood.py       log-likelihood, profile likelihood, observed information
    mle.py              MLE, order-restricted MLE (PAVA), asymptotic CIs
    pivotal.py          pivots and the truncated generalized pivotal algorithm
    bayes.py            Gamma-Dirichlet / ordered priors, importance sampling, LINEX, HPD
    estimators.py       runs every method on one data set
    plotstyle.py        shared figure style
  run_simulation.py     simulation study (multiprocessing)
  make_sim_outputs.py   tables and figures from the simulation
  real_data_analysis.py coal-mining data
  make_schematic.py     censoring scheme figure
  make_slide_assets.py  figures for the slides
  build_report.py       builds the report from report/report_template.md
results/
  simulation/           summary csv, diagnostics, excel tables, raw estimates
  real_data/            estimates, tests, goodness of fit, prior sensitivity
  figures/
  report_tables/
report/                 report source (markdown) and final docx/pdf
presentation/           slides (pptx/pdf)
```

## Running it

Python 3.12.

```bash
pip install -r code/requirements.txt

python code/run_simulation.py          # full study, ~10 min on 22 cores (--reps 200 for a quick run)
python code/make_sim_outputs.py
python code/real_data_analysis.py
python code/make_schematic.py
python code/make_slide_assets.py
python code/build_report.py            # needs MS Word for the pdf step, use --no-pdf to skip
```

Seeds are fixed (simulation 20251005, real data 2025), so all the numbers can be reproduced.

## References

1. Kumari, R., Tripathi, Y. M., Lodhi, C., & Wang, L. (2025). Pivotal based reliability inference for Burr-XII distribution
   under block progressive type-II censoring. *Communications in Statistics - Simulation and Computation*, 55(8), 3122-3143.
   https://doi.org/10.1080/03610918.2025.2483437
2. Lodhi, C., Gangopadhyay, A. K., & Bhattacharya, P. (2025). Likelihood and pivotal-based reliability inference for inverse
   exponentiated Rayleigh distribution under block progressive censoring. *Quality Technology & Quantitative Management*, 22(4), 779-804.
   https://doi.org/10.1080/16843703.2024.2400435
3. Sultana, F., Cetinkaya, C., Raqab, M. Z., & Kundu, D. (2026). Inference for block Type-I hybrid censored Weibull populations.
   *Communications in Statistics - Theory and Methods*, 55(11), 3436-3459. https://doi.org/10.1080/03610926.2025.2579720
4. Cho, Y., Sun, H., & Lee, K. (2015). Exact likelihood inference for an exponential parameter under generalized progressive
   hybrid censoring scheme. *Statistical Methodology*, 23, 18-34. https://doi.org/10.1016/j.stamet.2014.09.002

Papers 1-3 were given with the project; 4 is the one extra reference (it defines the generalized progressive hybrid scheme).
