# Semantic similarity matrices and classic free-recall datasets

Do not report that a similarity matrix or one of these datasets is missing before looking here.

## Similarity matrices of the PEERS word pool (LSA, word2vec, WAS)

All three are in the lab's private repository `pennmem/cmr_models`. Read `similarity/README.md` there first: it
is the index. Every matrix is 1,638 x 1,638 in the order of
`pazdera2023-python/Modeling/CMR2/wordpools/PEERS_wordpool.txt`.

| Measure | File in `pennmem/cmr_models` | Diagonal |
|---|---|---|
| LSA | `healey2016-data/PEERS_LSA.mat`, variable `LSA` (a few pairs missing) | 1 |
| word2vec | `pazdera2023-python/Modeling/CMR2/wordpools/PEERS_w2v.txt` | 1 |
| WAS | `similarity/PEERS_WAS.txt` (vectors and word frequency in `similarity/PEERS_WAS_vectors_freq.mat`) | 0 |

`similarity/load_similarity.py` returns all three in pool order with the diagonals set to missing; run as a
script it repeats its checks. The WAS files came unedited from `pennmem/ltpFR2`, `exp/pools/`
(`wasnorm_was.txt`, `wpWASfreq.mat`). If `similarity/` is not on the main branch of `pennmem/cmr_models`, pull
request 2 there has not been merged yet; the folder is on that pull request's branch.

## Other word pools

- The 300-word pool of the intracranial experiments: LSA and WAS in `RAM_FR_WORDS.mat` (`pennmem/RAM_FR`,
  `wordpool_generation/`).
- The ltpFR3 pool: word2vec scores in `pennmem/RecallInitiation2026`, `data/wordpool/`.

## Classic datasets

- Murdock (1962), free recall at six list lengths and presentation rates (1,200 trials each; recalls coded as
  serial positions, 88 for an intrusion; no subject labels): `pennmem/RecallInitiation2026`,
  `data/murdock1962/`.
- MATLAB analyses of Murdock (1962) and of Murdock and Okada (1970): `pennmem/paper-serial_cmr`, `fr/M62` and
  `fr/MO70`.
