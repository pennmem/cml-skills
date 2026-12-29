---
name: "lab-project-standard"
description: "How analysis, simulation, model-fit and figure projects for Mike Kahana's lab are set up, documented and handed off so a lab member can continue them unaided. Use at the start of such work, before finishing it, and when asked to organize, document or hand off lab work."
---

# Lab project standard

Mike Kahana's rule (December 2026): everything we make must be readable by a person.

> **The test.** Could Beige, Jessica, Riley or a new student open the folder, with no access to our
> conversations, and within half an hour say what was asked, what was found, what Mike decided, and rerun it?

## When this applies

- **In full:** any work whose numbers, figures or code Mike may reuse, cite or hand to someone. That means
  every fit, simulation study, audit, and analysis that takes more than about an hour.
- **Not at all:** a quick lookup or a single number answered in the conversation. Say which code and data
  produced it and stop.
- If a quick question grows into a project, start the folder then and say so.

## 1. Where things live

| Kind of thing | Home |
|---|---|
| Model code | `pennmem/cmr_models`, one folder per code base (`cmr-models` skill) |
| A study that uses a model | `pennmem/cmr_models/studies/<year-month-subject>/` |
| Analyses of behavioral data | the lab's analysis repository (`pennmem/peers-recall-visualization` until renamed), one folder per subject |
| Data loader, experiment methods | `pennmem/cml-skills/peers/` (`peers` skill) |
| Shared reference data (similarity matrices, word pools, classic datasets) | `pennmem/cmr_models/similarity/` and the places its README lists |
| Large files | Under about 50 MB: in the repository. Larger: attached to a release of the same repository; the README of the code that made each gives its name, size and SHA-256. Never only on a personal computer, in Box or in a chat |
| The project's page in Notion | Five minutes to read, where `nia-notion-map` says: the question, what is known with one figure, the next decision with what speaks for and against it, and how to continue, with a line to paste into a new chat. The evidence stays in the repository |

If a home does not exist yet, create it in the project's pull request and say so. Write each fact in one
place and point to it from the others.

## 2. The README of every folder

Same headings, same order, two minutes to read (about 450 words). What does not fit goes beside it in `DETAILS.md`. It
states what is true now; the order of events goes in `HISTORY.md`. A study of several steps also has a front page with one
line for each step, a `DECISIONS.md` with what is open at its top, and one command that runs every check.

1. **Question and answer.** One paragraph, the answer first, with numbers and units.
2. **Status.** Finished, in progress or set aside; the date; that the work is Claude's and unchecked until
   someone in the lab has checked it; whether it is safe to use in a paper; the next step and what it waits on.
3. **Results.** A table with units and uncertainty, and the figure.
4. **Decisions.** Dated list of what Mike chose and why, in his words where he gave them.
5. **Data.** Dataset and version, who is included and by what rule.
6. **How to rerun.** Exact commands from an empty machine, and how long they take.
7. **Files.** One line each.
8. **Cautions.** What is wrong, untested or assumed, including traps in the code or data and errors found in
   earlier versions of this work.

## 3. While working

- Read the repository's index and any earlier folder on the subject before writing anything new.
- Start the folder, its README and one draft pull request on the first day.
- Mike approves a written specification before any fit, or any analysis whose choices could change the answer.
  Otherwise act on your own recommendation and report it. Ask only what he must judge himself, one question at a
  time, with your recommendation (Mike, December 2026).
- A decision of Mike's, a trap, or a corrected error goes into the README the day it happens. When a result
  overturns an earlier statement, search the repository for that statement and correct every copy.
- Ask Mike to merge each finished piece. A new conversation and a lab member see only `main`.
- A result is not recorded until it is in the Results table. Tables are CSV, figures PDF.
- Names say what a thing does: `fit_time_of_day_model.py`, never `ana.py` or `fig2.py`.
- Nothing in the folder may rest on a conversation, project memory or a link only Mike can open. Copy an
  approved Claude Doc in as a PDF.

## 4. Before calling the work finished

Do each, then tell Mike which are done and which are not and why. Never skip one quietly.

- [ ] README complete, reread once as a stranger would read it.
- [ ] The folder's check rerun and passing after any rename.
- [ ] The repository's index has a row for the folder: question, one-line answer, status.
- [ ] Pull request ready for review, and Mike asked to merge it. The Notion page says what is true now.
- [ ] If a fact about a code base or the data changed, the repository's README says so, and an edit to
      `cmr-models` or `peers` is proposed only if one of their rules or pointers changed.
- [ ] **Cold read.** Give a fresh agent the folder and nothing else (this skill is the request to use one
      agent for it). It must state the question, the answer, the decisions and the open items, and rerun the
      quickest check from the README alone. Fix what it could not do; record the date under Status.
- [ ] **Before anyone builds on a result** (another fit, a paper), offer Mike a second fresh agent that gets the main
      numbers from the raw data with its own code.