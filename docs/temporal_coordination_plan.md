# Plan: Temporal Coordination Analysis & Time-Shuffled Null Model

**Owner:** Otis
**Status:** implemented in `notebooks/temporal.ipynb` (sections 1–7). This is the outside-the-curriculum method; open for comments.

## 1. Why we need this

So far our edges link tweets whose **text** is similar (MinHash + LSH, J ≥ 0.8). But our research question is about accounts posting near-identical content **within short timeframes**, and about telling **coordination** (e.g. bot networks, copy-paste campaigns) apart from **organic virality**.

Text similarity alone can't separate the two. During an election, thousands of unrelated users share the same viral post, so "A and B posted the same thing" is not evidence of coordination. What gives coordination away is that the **same accounts post the same content at nearly the same time, again and again, far more often than chance would explain**.

This work adds the time dimension and a statistical test for "more than chance".

## 2. What I will do

### Step 1: Recover all co-posting events (including exact copies)

`similarity_edges.csv` only contains pairs of **distinct** texts, because exact duplicates were collapsed to one representative before LSH. Exact copy-paste is the strongest coordination signal, so I'll bring those copies back:

- Group tweets into **content groups**: tweets with identical cleaned text, plus near-duplicate pairs from `similarity_edges.csv`.
- For every pair of tweets in the same content group posted by **different accounts**, record `(user_a, user_b, |Δt|)` using `created_at`.

To avoid a quadratic blow-up in huge viral groups, I'll sort each group by time and only pair tweets within the largest window considered (sliding window).

### Step 2: Time windows

- Plot the distribution of `|Δt|` between co-posts. Coordinated activity typically shows a spike at very small Δt.
- Use a few windows, e.g. **Δt ∈ {1 min, 10 min, 60 min}**, and report how the results change. The main window will be chosen from the observed distribution, not arbitrarily.
- For each account pair, compute `n_sync(Δt)`, the number of content groups both accounts posted in within Δt.

### Step 3: Time-shuffled null model (permutation test), the outside method

**Question:** is `n_sync` for an account pair higher than we'd expect if the accounts posted the same content independently of each other?

**Procedure:**
1. Keep **what** each account posted and **how much**. Destroy only the fine **timing alignment** between accounts: move each account's whole timeline by its own random offset drawn from **[-6 h, +6 h]** (wrapping around the data period). This keeps each account's own posting rhythm and keeps its posts in the same news cycle.
2. Recompute `n_sync` for every candidate account pair under the shifted times.
3. Repeat K = 1000 times.
4. Empirical p-value per pair: `p = (1 + #{null ≥ observed}) / (K + 1)`.

**Why a bounded shift (tested on the data):**
- Shifting over the whole ~3-week period made almost every pair significant, because two ordinary users sharing a viral post at its peak never line up again. Organic virality was not controlled for.
- Permuting posting times inside each content cluster made almost nothing significant, because many clusters contain only the two accounts being tested, so swapping their times changes nothing.
- The ±6 h shift sits between the two. Sensitivity to 1 h / 24 h shifts is reported.

**Limitation:** the alignment survives when two accounts get offsets less than Δt apart (probability ≈ Δt / shift), so the test is only used for Δt = 1 min (main) and 10 min. The 60-minute window is descriptive only.

**Multiple testing:** we test thousands of account pairs, so some will look significant by luck. I'll control the false discovery rate with **Benjamini–Hochberg** (q = 0.05).

**Scope / speed:** only pairs with `n_sync ≥ 2` are tested, since a single co-post can't be distinguished from chance. The null loop is vectorised with NumPy.

This builds on existing work on detecting coordinated sharing on social media (e.g. "coordinated link sharing behaviour", Giglietto et al.), which uses data-driven time thresholds. I'll check the exact references before citing them in the report.

### Step 4: Account features for interpreting clusters

For every account in a significant pair: number of synced posts, median Δt, account join date (new accounts are suspicious), follower count, posting client (`source`), share of Trump/Biden hashtag, and posting volume.

## 3. How it fits with the rest of the pipeline

```
MinHash + LSH (done)  →  temporal filter + permutation test (this)  →  account graph + Louvain (Rasmus)  →  cluster analysis & evaluation
   similarity_edges.csv        account_edges.csv                          communities                         features / labels
```

- **Graph clustering:** Louvain runs on the account graph built from **significant** pairs only, so communities reflect coordination rather than "everyone retweeted the same viral post". The non-filtered graph can serve as a comparison.
- **Cluster analysis:** each community gets a coordination score (share of significant edges, median Δt, average account age…). This helps argue which communities look coordinated and which look organic.

## 4. Deliverables

| # | Deliverable | Location |
|---|---|---|
| 1 | Code: content groups, Δt pairs, permutation test, BH correction, account features (documented functions, defined in the notebook so the appendix is self-contained) | `notebooks/temporal.ipynb`, merged into `main_notebook.ipynb` before submission |
| 2 | Notebook section "Temporal coordination analysis" with explanations and run instructions (can start from `similarity_edges.csv` + `tweets_combined.csv`, skipping LSH) | `notebooks/main_notebook.ipynb` |
| 3 | `account_edges_{1min,10min}.csv`: `user_a, user_b, n_sync, n_pairs, median_dt, null_mean, p_value, q_value, significant`; `account_edges_60min_untested.csv` (no p-values) | `data/processed/` |
| 4 | `account_features.csv`: per-account features listed above | `data/processed/` |
| 5 | Figures: Δt distribution; observed vs. null `n_sync`; sensitivity to Δt | `results/` |
| 6 | Report text: **3.2 Temporal coordination analysis** (incl. a short explanation of the permutation test as our outside method), the matching **Results** subsection and part of **Discussion** (limitations: window choice, fast organic retweets, one-month data window) | report |

## 5. Timeline (deadline 4 Dec)

| When | Goal |
|---|---|
| by 16 Nov | Content groups + Δt pairs + Δt distribution plot |
| by 21 Nov | Permutation test + BH; hand `account_edges.csv` to Rasmus |
| by 25 Nov | Account features; figures |
| by 30 Nov | Report sections written |

## 6. Open questions for the group

- **Rasmus:** does the `account_edges.csv` format above work for building the graph? Any columns you'd like added?
- **Extra method:** if someone already planned another outside method, great. Two outside methods only strengthen the project.
