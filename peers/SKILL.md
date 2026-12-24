---
name: peers
description: Load, check and analyze the behavioral data of the PEERS experiments (1-5; ltpFR, ltpFR2, VFFR; OpenNeuro ds004395) with their methods, pybeh, and Michael Kahana's analysis and figure conventions; also points to the intracranial FR1 and catFR1 data (ds004789, ds004809), the similarity matrices and the recall films. Use whenever PEERS, ltpFR, ltpFR2, VFFR, FR1, catFR1 or RAM free recall comes up, or a free-recall analysis is wanted on those data.
---

# PEERS behavioral data

PEERS is five multi-session free-recall experiments run in the Kahana lab from 2010 to 2020. This skill covers
the behavioral data only. It gives the methods of each experiment, a loader that turns the public files into
events in the lab's conventions, the standard analyses, and the figure style. It does not handle the EEG.

## 1. Get the skill's files

The loader, the analysis code and the reference files live in the `peers/` directory of `pennmem/cml-skills`.
If `scripts/` and `references/` sit beside this file, set `PEERS_SKILL` to this directory and skip the first
three lines below. A question about methods alone needs only those three lines and the reference file of the
experiment (section 2): no data, no pybeh and no self-test.

```bash
SK=~/cml-skills
[ -d $SK/.git ] || git clone --depth 1 https://github.com/pennmem/cml-skills $SK
git -C $SK pull -q --ff-only 2>/dev/null || true           # bring an older clone up to date
export PEERS_SKILL=$SK/peers PEERS_DATA=~/peers-data       # repeat this line in every new shell
bash $PEERS_SKILL/scripts/fetch_peers.sh $PEERS_DATA       # behavioral files only: under a minute, about 1 GB
PKGS="git+https://github.com/pennmem/pybeh git+https://github.com/pennmem/pybeh_pd"
pip install -q $PKGS 2>/dev/null || pip install -q --break-system-packages $PKGS
python3 $PEERS_SKILL/scripts/selftest.py --quick           # must end with ALL STRUCTURE CHECKS PASSED
```

In Python:

```python
import os, sys
sys.path.insert(0, os.path.expanduser(os.environ.get('PEERS_SKILL', '~/cml-skills/peers')) + '/scripts')
import peers, peers_analysis as pa      # the data are found at $PEERS_DATA, ./peers-data or ~/peers-data
```

The first `load_events` call for a task reads its files (under a minute) and caches the result beside the data
(about 0.9 GB for the three tasks). Paths such as `references/data.md` are under `$PEERS_SKILL`.

If the self-test fails, stop: the dataset or the code has changed, and numbers from the loader cannot be
trusted until you know which. On rhino, prefer the lab's internal events (`references/data.md`, section 6) and
use the loader as a cross-check.

## 2. Which experiment

Read the reference file for the experiment in question before analyzing it. Session numbers below are the
0-based numbers in the file names; the paper counts from 1.

| Experiment | Lab name | Sessions | Design in one line | Read |
|---|---|---|---|---|
| 1 | ltpFR | 0-6 | Immediate free recall, 16 lists of 16 words; no-task, size, animacy and task-shift lists; younger and older adults | `references/experiments-1-3.md` |
| 2 | ltpFR | 7-13, or 7-15 for LTP210 and later | Arithmetic for 0, 8 or 16 s before every word and before recall; 12 lists (14 in session 7) | `references/experiments-1-3.md` |
| 3 | ltpFR | 14-19 (externalized recall), or 16-19 (standard recall) for LTP210 and later | As Experiment 1; one group says every word that comes to mind | `references/experiments-1-3.md` |
| 4 | ltpFR2 | 0-23 | Delayed free recall, 24 lists of 24 words, the same 576 words in sessions 0-22 | `references/experiment-4.md` |
| 5 | VFFR | 0-9 | Read each of the 576 words aloud; from session 5, ten minutes of recall at the start | `references/experiment-5.md` |

Experiments 1-3 are one cohort of 20 sessions. Each of their sessions ends with a recognition test, preceded in
about half the sessions by final free recall. If a request names no experiment, ask which, or say which you
chose and why.

Other references: `references/data.md` (files, columns, traps, how the public files differ from published
samples), `references/analysis.md` (rules, functions, recipes), `references/figures.md`,
`references/clinical-openneuro.md` (the intracranial FR1 and catFR1 data, which this loader does not read) and
`references/similarity-and-classic-data.md` (LSA, word2vec and WAS matrices; Murdock 1962).

## 3. Loading

```python
ev = peers.load_events(4)            # one row per studied word (WORD) and per recalled word (REC_WORD)
ev = ev[ev.session_complete]         # every subject and session is returned; select deliberately
rec = peers.load_recognition()       # Experiments 1-3, one row per probe
m = peers.to_pybeh(ev)               # recalls, times, intrusions ... as pybeh matrices
print(peers.CONDITION_COLUMNS)       # the condition columns of each experiment
```

The public files lack serial positions, recalled flags, intrusion codes and recall times. The loader derives
them: `serialpos`, `recalled`, `intrusion` (0 correct, k > 0 prior-list from k lists back, -1 extra-list),
`repeat`, `rectime` (ms), `outpos`. Conditions: `list_type`, `enc_task`, `distractor`, `final_distractor`,
`group`, `pre_distractor`, `novel`, `age_group`. `peers.session_table()` lists every session with its flags.

**Who is included (Michael Kahana's rule, December 2026).** Unless a request names another sample:

- Experiment 2: only subjects who completed all of its sessions (152 in the public files).
- Experiment 4: only subjects who completed at least 20 of the 24 sessions (97 in the public files). Session 23
  counts toward the 20 and is left out of pooled analyses.
- Other experiments: every subject and the complete sessions.

Say which sample you used and its N (`references/data.md`, section 5, has the counts).

## 4. Analysis rules

Full version with sources in `references/analysis.md`. The ones that are most often broken:

1. Compute within subject, then average subjects with equal weight. Report N, sessions and list types.
2. Inter-response times: one curve per number of words recalled (`pa.irt_family`), from the intervals between
   successive correct recalls. Never pool across the number recalled.
3. Lag-CRP over lags -5 to 5, excluding transitions to or from repetitions and intrusions (`pa.lag_crp`). Every
   output position counts unless you pass `skip_first`; say which. **Any** measure of recall transitions, in a
   table, a figure or a film, is conditioned on the transitions that were available: leave out words already
   recalled and positions outside the list.
4. No R². Give RMSD in the units of the data, beside the standard errors.
5. 95% confidence intervals: across subjects on a single curve, within subject for a contrast among conditions
   that every subject contributes to.
6. Quote a published N only after checking it against the public files (`selftest.py`, Part 2). They differ:
   for example the paper reports 98 completers of Experiment 4, and 83 subjects in the public files have 24
   complete sessions.
7. `pybeh.irt` was wrong until pull request 7 of `pennmem/pybeh` was merged (November 2026). `selftest.py` says
   whether the installed copy has the fix and how to reinstall if it does not (a plain `pip install` keeps an
   old copy). The other pybeh functions listed in `references/analysis.md` were checked by hand.

8. Check your numbers against pybeh, or compute them with pybeh. If they differ, say so and say why.

`pa.spc`, `pa.pfr`, `pa.lag_crp`, `pa.temporal_factor`, `pa.intrusions`, `pa.pli_by_lag`, `pa.irt_family` and
`pa.recognition_rates` each return one row per subject (and per level of the measure) and take `by=` for
conditions, sessions or lists. `pa.summarize(table, value, by)` averages across subjects.

## 5. Figures

`pa.set_style()`, `pa.plot_curve`, `pa.plot_lag_crp`, `pa.plot_irt_family`, and `pa.standard_figure(ev, title)`
for the four-panel summary. Arial or Liberation Sans, vector PDF, black filled symbols with error bars for data,
at most three condition colors. Details in `references/figures.md`. Render the figure and look at it before
sending it.

## 6. Traps

- Experiments 1 and 2 each open with a practice session (ltpFR sessions 0 and 7), which is in the data. Say
  whether you kept it. Experiment 4 has none.
- Experiment 3's externalized group: use sessions 15-19. The spacebar rejections are not in the public files.
- Experiment 4: leave session 23 out of pooled analyses (half its words are new). List 1 is preceded by a
  distractor in about half the sessions, although the paper says it never was. In 1.1% of lists no word was
  recalled (up to 18 of the 24 lists of a session); they count as lists with zero recall (`references/data.md`,
  trap 13).
- Experiment 5 has no study lists; serial-position and lag analyses do not apply to its read-aloud trials.
- Older adults are in Experiment 1 only. Age is missing for 35 subjects (`age_group == 'unknown'`); all of them
  took part in Experiment 4, which enrolled young adults.
- Words recur across sessions, so an extra-list intrusion may be a word from an earlier session.

## 7. Reporting

Lead with the result and keep the answer short: the result, N, the sessions and lists used, the choices that
could change it, and the definition of any measure that has more than one in the literature. The rest goes in
files. Mark each number as computed from the public files, quoted from a paper you opened, or taken from these
reference files. Prose that will go out under Michael Kahana's name goes through the `kahana-voice` skill, and
manuscript work through `memory-publications`.

An analysis or figure that will be reused, cited or handed on is a project under the `lab-project-standard`
skill, where that skill is installed: its code and README go in the lab's analysis repository, and its handoff
checklist is completed before the work is called finished.

## 8. Earlier work with these data

Recall films and figures (December 2026): a film in which every recalled word is a dot at its recall time and
serial position, clips of the serial position curve, contiguity and recency, and the studies behind them. The
code, notes and a picture index are in the lab's private repository `pennmem/peers-recall-visualization`. Read
its `README.md` before you build a film or figure of recall dynamics or continue that work; it says where the
rendered films are, how to rebuild them and which checks a new render must pass. In a cloud session, attach the
repository before you clone it. If you cannot reach it, ask for access rather than start over.
