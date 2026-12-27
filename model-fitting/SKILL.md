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
   code has none; `studies/2026-12-serial-encoding/` has resumable searches written for it (`restricted-fit-2/` for
   the group, `single-subject-test/` for one subject). Say which you used and what you changed.
   Start from the parameters of the lab's earlier papers, free few, and fit in stages as Healey and Kahana did
   (Mike's rule, December 2026). Check that the search box holds the stored fits you know of.
3. **Time one evaluation and state the budget.** The lab's swarm for Pazdera and Kahana (2023) is 200 particles
   for 200 iterations, 40,000 evaluations. A search of a few hundred evaluations is a local polish, not a fit:
   say which one you are running. A full fit belongs on rhino or on Mike's Mac (`GUIDE.md` has timings), not in a
   cloud thread.
4. **Pass the code base's acceptance check** at the commit you fit with.
5. **Try the whole run script first,** cut off before any search step, and delete the trial's files. A cloud command
   is stopped after two hours, so split a longer run into parts that resume from their logs.
6. **For single subjects,** choose them by a written rule from the data alone, and check that each behaves alike
   across sessions. A subject near the group's mean can be a mixture of sessions that differ.

## The objective

- Fit summary statistics computed the same way for data and model, within subject. Error is the sum over
  statistics of ((model - data) / standard error of the data) squared. No R squared.
- Before a long run, evaluate the starting point and print each statistic's contribution. If a few statistics
  carry most of the error, find out why first: a parameter that governs them may be fixed, or the model may lack
  the mechanism. Either makes the rest of the fit uninformative.
- Free every parameter that governs a fitted statistic. For delayed recall that includes the drift during the
  distractor and after each recall.
- Hold out data (sessions) and at least one statistic the hypothesis is about, and report both.
- If the question is about one pattern, judge the statistics of that pattern, with a pass rule in the units of the
  data, and choose the final point by the same rule. Redraw the data's own sessions to see how often a true
  account would pass.
- The floor of the error is not the number of statistics: a simulated data set has sampling noise too. Find the
  floor by fitting data simulated from the model.

## Noise

- Measure the spread of the error at one point (ten evaluations) before searching. In the Cohen code it is 12 to
  120 and cannot be removed by seeding.
- Give every simulated session its own seed. Workers of a forked pool otherwise draw the same noise.
- The lowest error a search logs is its luckiest draw. Never report it. Re-evaluate the best few points several
  times, choose on the mean, and report the mean and spread of new evaluations.
- A search that compares a new value with a stored old one must re-evaluate the old one, or one lucky draw
  stops it.

## The search

- Make it resumable: append every evaluation to a log, and replay the log on restart.
- For a local search on a sum of squares, Levenberg-Marquardt on the residuals outperformed Nelder-Mead by a
  wide margin in 12 dimensions, and DFO-LS, made for noisy functions, has served since. For a global fit use the
  lab's particle swarm.
- Search from at least two distant starts. One often fails where the other succeeds. Say which parameters ended on
  a bound.
- A search can show that a parameter set exists. It cannot show that none does.
- When two models are compared, give them the same starting point, the same number of evaluations and the same
  rule for choosing the final point, and report the counts actually used.

## Checks that must be in the report

1. Acceptance check of the code base.
2. New parameters at their null values reproduce the base model, within the measured noise.
3. Recovery: fit data simulated from the model at known values. Report whether the values come back and whether
   the simpler model can imitate the richer one. If it can, the fitted statistics do not identify the new
   parameters, and their estimates mean nothing.
4. Statistics agree with pybeh where pybeh computes them.
5. If a failed search would be read as evidence about the model, aim the same search first at data simulated from
   the model, from starts that are not near the true values.

## Reporting

Lead with what the fit can and cannot conclude. Give data, each model, and model minus data with 95% intervals
across subjects, on held-out data; the fitted parameters; the number of evaluations; the noise; what did not
converge. Before writing "every run" or "never", read every log of the study. A point that passes a test on a few
statistics is not a fit: show the other curves too. Have the folder read cold before Mike hears the result.
