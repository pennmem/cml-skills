# FR1, catFR1 and other clinical free-recall datasets on OpenNeuro

The intracranial free-recall experiments are public: FR1 (unrelated nouns) is ds004789 and catFR1 (categorized
lists) is ds004809, both CC0. The PEERS loader of this skill does not read them.

**Code.** The folder `openneuro-clinical/` of the lab's private repository `pennmem/peers-recall-visualization`:
`fetch.py` downloads only the behavioral files (1,157 files, about 84 MB, about a minute, no sign-in), and
`build_lists.py` makes one row per list and one per study word. Read that folder's `README.md` first. It gives
the task parameters, the facts already measured (patients and lists per task, how often a list repeats across
patients, the list-to-list spread) and the earlier work on variability.

**Differences from PEERS that matter:**

- There is no `recalled` column. A study word counts as recalled if a REC_WORD of the same list has its name.
- Lists are 12 words. Practice lists are numbered -1 or 0. Drop lists without a recall period.
- FR1 lists repeat across patients (about 900 word sets were seen by 3 or more); every catFR1 list is unique.
- Patients contribute few sessions (about 3) and few lists, so an estimate for one patient is noisy.

The analysis rules of the skill apply here as well. For another clinical dataset on OpenNeuro, run
`fetch.py data dsXXXXXX` and check its task and event coding before pooling it with these.
