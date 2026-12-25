---
name: model-fitting
description: How to fit a Kahana-lab memory model (CMR family) to data: plan, objective, search, noise, checks and reporting. Use before any model fit, refit, parameter recovery or model comparison.
---

# Fitting the lab's memory models

Use with `cmr-models` (which code base, how to build and check it) and `lab-project-standard` (where the work
lives and how it is handed on). This skill covers the fit itself. Its rules come from the lab's posted fitting
code and from fits that went wrong.

## Before anything is fitted

1. **Mike Kahana approves a written plan first.** The plan states the question, the models compared, the data
   and who is included, the fitted statistics, what is held out, the free and fixed parameters with bounds, the
   search, the cost, and how each possible outcome will be read. A change to an approved plan is reported with
   its reason.
2. **Look for the lab's fitting code before writing any.** In `pennmem/cmr_models`:
   `pazdera2023-python/Modeling/CMR2/fitting/` (`pso_cmr2_ltpFR3.py`, particle swarm; `optimization_utils.py`,
   the objective and the statistics). CMR-IA carries its own in `pennmem/CMR-IA`. The Cohen and Kahana (2022)
   code has none; `studies/2026-12-serial-encoding/refit-test/` has a resumable search written for it. Say which
   you used and what you changed.
3. **Time one evaluation and state the budget.** The lab's swarm for Pazdera and Kahana (2023) is 200 particles
   for 200 iterations, 40,000 evaluations. A search of a few hundred evaluations is a local polish, not a fit:
   say which one you are running. A full fit belongs on rhino or on Mike's Mac (`GUIDE.md` has timings), not in a
   cloud thread.
4. **Pass the code base's acceptance check** at the commit you fit with.

## The objective

- Fit summary statistics computed the same way for data and model, within subject. Error is the sum over
  statistics of ((model - data) / standard error of the data) squared. No R squared.
- Before a long run, evaluate the starting point and print each statistic's contribution. If a few statistics
  carry most of the error, find out why first: a parameter that governs them may be fixed, or the model may lack
  the mechanism. Either makes the rest of the fit uninformative.
- Free every parameter that governs a fitted statistic. For delayed recall that includes the drift during the
  distractor and after each recall.
- Hold out data (sessions) and at least one statistic the hypothesis is about, and report both.
- The floor of the error is not the number of statistics: a simulated data set has sampling noise too. Find the
  floor by fitting data simulated from the model.

## Noise

- Measure the spread of the error at one point (ten evaluations) before searching. In the Cohen code it is 12 to
  120 and cannot be removed by seeding.
- The lowest error a search logs is its luckiest draw. Never report it. Re-evaluate the best few points several
  times, choose on the mean, and report the mean and spread of new evaluations.
- A search that compares a new value with a stored old one must re-evaluate the old one, or one lucky draw
  stops it.

## The search

- Make it resumable: append every evaluation to a log, and replay the log on restart.
- For a local search on a sum of squares, Levenberg-Marquardt on the residuals outperformed Nelder-Mead by a
  wide margin in 12 dimensions. For a global fit use the lab's particle swarm.
- When two models are compared, give them the same starting point, the same number of evaluations and the same
  rule for choosing the final point, and report the counts actually used.

## Checks that must be in the report

1. Acceptance check of the code base.
2. New parameters at their null values reproduce the base model, within the measured noise.
3. Recovery: fit data simulated from the model at known values. Report whether the values come back and whether
   the simpler model can imitate the richer one. If it can, the fitted statistics do not identify the new
   parameters, and their estimates mean nothing.
4. Statistics agree with pybeh where pybeh computes them.

## Reporting

Lead with what the fit can and cannot conclude. Give data, each model, and model minus data with 95% intervals
across subjects, on held-out data; the fitted parameters; the number of evaluations; the noise; what did not
converge. Have the folder read cold before calling it finished.
