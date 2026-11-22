# Temporal coordination: what I did and what comes next

**Code:** [`notebooks/temporal.ipynb`](../notebooks/temporal.ipynb) (branch `otis/temporal-coordination-plan`)
**First plan:** [`temporal_coordination_plan.md`](temporal_coordination_plan.md)

## Short summary

- LSH finds tweets with similar text. But it does not use time.
- Many normal people share the same viral tweet. So similar text alone does not show coordination.
- I added time. For each pair of accounts, I count how often they posted the same content within a short time (`n_sync`).
- Then I test if this count is higher than chance. This is our extra method (a permutation test).
- **Result:** 752 pairs of accounts (708 accounts) post the same content within 1 minute much more often than chance.
- Most of them are **not** new bot accounts. They often use **tools that post automatically** (TweetDeck, Hootsuite, WordPress …). Some look like **one person with several accounts**.
- **How the next steps use this:** Louvain finds groups of accounts. My results then show which groups are coordinated and which are normal viral sharing. See section 6.

## 1. How to run

You need two files in `data/processed/`:

- `tweets_combined.csv`. Run the "Collect the two datasets" cell in `main_notebook.ipynb`. It takes a few minutes.
- `similarity_edges.csv`. This is the output of the LSH step (shared in the group chat).

Then open `notebooks/temporal.ipynb` and click *Run All*. It takes about 3 minutes. You do **not** need to run MinHash or LSH again.

## 2. The steps

**Step 1: Group tweets by content.**
Tweets with the same or similar text go into one cluster. I use the LSH edges for this. These are the same steps as in `main_notebook`.
→ 112,017 tweets are in clusters with 2 or more tweets. That is 27,624 clusters from 22,854 accounts.

**Step 2: Find co-posts.**
In each cluster, I look for two tweets from **different** accounts. They must be posted within 60 minutes of each other. For each pair, I save the two accounts and the time gap Δt.
I sort the tweets by time and only compare close tweets. This is much faster than comparing all pairs.
→ 95,876 tweet pairs from 24,685 account pairs.

**Step 3: Look at the time gaps.**
I plot how big the time gaps are ([figure](../results/dt_distribution.png)).
Small gaps are much more common than large gaps:

| Time gap | Pairs per second |
|---|---|
| 0–1 s | about 570 |
| 2–10 s | about 210 |
| 11–60 s | about 100 |
| 1–10 min | about 47 |
| 10–60 min | about 21 |

About 1,100 pairs were posted in the same second. That is very unusual for real people.

**Step 4: Count repeated co-posts.**
For each pair of accounts, `n_sync` = the number of different clusters where they co-posted within the time window. I use three windows: 1, 10 and 60 minutes.
One co-post can easily be chance. So I only test pairs with `n_sync` of 2 or more.

**Step 5: Test against chance.** See section 3.

**Step 6: Describe the accounts.** Followers, account age, posting app, and so on. This helps to explain *why* two accounts are in sync.

**Step 7: Save the results** as CSV files. See section 5.

## 3. The test against chance (our extra method)

**The question:** do two accounts post together more often than chance?

**How it works:**

1. Take each account's posts.
2. Move all its posts by the same random amount of time, between −6 and +6 hours. Each account gets its own random amount.
3. Now count `n_sync` again.
4. Repeat this 1000 times.
5. If the real `n_sync` is higher than almost all of the 1000 random ones, it is not chance.

This keeps *what* each account posted and *how much*. It only breaks the exact timing between accounts.

We test many pairs at the same time, so some pairs will look special just by luck. I correct for this with the Benjamini–Hochberg method (false discovery rate 5%).

**I tried three versions. The first two did not work:**

| Version | Result | Problem |
|---|---|---|
| Move posts by any amount in the 3 weeks (first plan) | Almost every pair is "significant" | Too easy. Two normal people who share a viral tweet at the same time will never match after a move of days. |
| Swap post times inside each cluster | Almost no pair is "significant" | Too hard. Many clusters have only the two tested accounts. Swapping two times changes nothing. |
| **Move each account by up to ±6 hours** | In between | Posts stay in the same day. But the exact minute is broken. |

**Limit:** sometimes two accounts get almost the same random move. Then they still match. This happens more often when the time window is large. So the test only works well for **1 minute (main result)** and 10 minutes. The 60-minute window is **not tested**. I only use it to describe the data.

**Does the ±6 hours matter?** Number of significant pairs:

| Random move | 1 min (752 tested) | 10 min (1,151 tested) |
|---|---|---|
| ±1 hour | 743 | 0 |
| **±6 hours (main)** | **752** | **about 1,105** |
| ±24 hours | 752 | 1,151 |

The 1-minute result stays the same. The 10-minute result changes. With ±1 hour, the move is too close to 10 minutes. So the report should focus on 1 minute.

## 4. Results

**Significant pairs** ([figure](../results/observed_vs_null.png)):
- With 1 minute, all 752 tested pairs are significant.
- In the random versions, these pairs almost never match (on average less than 0.1 times).
- So: two accounts that post the same content within 1 minute, two or more times, is almost never chance.
- The top pair did this **227 times**. The typical gap was 7 seconds.

**What are these 708 accounts like?**

| | Significant accounts | All accounts |
|---|---|---|
| Tweets in the data (median) | 6 | 1 |
| Followers (median) | 1,107 | 199 |
| Created in 2020 | 13.7% | 18.8% |
| Share of their tweets that are copies (median) | **98%** | 0% |

**Which app do they post from?**

| App | Significant accounts | All accounts |
|---|---|---|
| TweetDeck | **15.6%** | 0.7% |
| WordPress | 6.0% | 0.1% |
| Sprout Social, Hootsuite, Bitly, Echobox, TweetCaster | about 12% | less than 0.5% |
| Official iPhone and Android apps | 25% | 70% |

**Examples from the top pairs:**
- Almost the same names: `Rurik_Rorik` and `Rurik_Rorik862`, `mstytz` and `mrstytz`. Probably **one person, two accounts**.
- Big accounts with TweetDeck: `portaluai` (100k followers) and `em_com` (540k). Probably **an organisation posting to several accounts**.
- `crypticvalentin` and `jetboy24`: 227 co-posts, one uses Hootsuite. Probably **scheduled posts**.

**What this means:**
- The coordination we find comes mostly from **posting tools** and **people with several accounts**.
- It does not come from new bot accounts.
- "Significant" means "not chance". It does **not** mean "bad" or "fake". We should keep this in mind in the cluster analysis.

## 5. Output files

The files are in `data/processed/`. They are not in git, so they are shared in the group chat.

| File | Rows | What is in it |
|---|---|---|
| `account_edges_1min.csv` | 752 | Pairs of accounts with `n_sync`, time gap, p-value, q-value and `significant`. **Main result.** |
| `account_edges_10min.csv` | 1,151 | The same for 10 minutes. Used as a check. |
| `account_edges_60min_untested.csv` | 24,685 | All pairs that co-posted within 60 minutes. No p-values. |
| `account_features.csv` | 708 | One row per account from the 1-minute result, with the features from section 4. |

Columns in the edge files: `user_a, user_b, n_sync, n_pairs, median_dt, null_mean, p_value, q_value, significant`.

## 6. Next steps

### How my results fit in

```
Big account graph (who posted similar content)
        │
        ▼  Louvain: does NOT need my results
   Many communities
        │
        ▼  Coordination score per community: USES my results
   Community A: 70% significant edges, mostly TweetDeck  → looks coordinated
   Community B:  1% significant edges, mostly iPhone app → looks like normal viral sharing
```

- Louvain can only say "these accounts are a group". It cannot say if the group is coordinated.
- My results answer that question. They are the main way to tell coordination from normal viral sharing.

### Graph clustering

**This can start now.** Louvain does not need to wait for my results. Two options for the graph:

- **Text only:** connect two accounts if they posted similar tweets (from `similarity_edges.csv`). Weight = how many times. This was our first plan.
- **Text + time:** use `account_edges_60min_untested.csv`. It connects accounts that posted similar content within 60 minutes (24k edges, weight = `n_sync`).

**Use the same account ID as in my results:** the whole number from `tweet_key`, not the `user_id` column. The `user_id` column is saved as a decimal number, and very long IDs can lose digits that way. Otherwise the communities cannot be matched with my results.

```python
df["user_id"] = df["tweet_key"].str.rsplit("_", n=1).str[1].astype("int64")
```

**Why not run Louvain on only my 752 significant pairs?** I tried it:

| Window | Accounts | Edges | Separate groups | Louvain communities | Modularity |
|---|---|---|---|---|---|
| 1 min | 708 | 752 | 278 | 278 | 0.983 |
| 10 min | 1,067 | 1,106 | 400 | 400 | 0.987 |

- These pairs are already split into small, separate groups. 213 groups have only 2 accounts.
- So Louvain just gives back the same groups. It has nothing to split.
- The high modularity only shows that the graph is split up. It does not show good clustering.
- This is not a problem with the result. It means the result is already very clear. These 278 groups can be described directly in the report as "detected coordinated groups" (the biggest has 11 accounts).

### Coordination score

For **each Louvain community**, compute:

| Measure | How | File | Higher means |
|---|---|---|---|
| **Share of significant edges** (main score) | Of the account pairs inside the community, the share that is significant in the 1-minute test | `account_edges_1min.csv` | more coordinated |
| Share of significant accounts | Share of accounts that are in at least one significant pair | `account_features.csv` | more coordinated |
| Typical time gap | Median `median_dt` of the pairs inside the community | `account_edges_*.csv` | **smaller** = more coordinated |
| Share using posting tools | Share of accounts whose `top_source` is TweetDeck, Hootsuite, WordPress, … | `account_features.csv` | more coordinated |
| Share of copied tweets | Median `share_duplicated` | `account_features.csv` | more coordinated |

**Example:**

| | Community A | Community B |
|---|---|---|
| Accounts | 30 | 500 |
| Share of significant edges | **70%** | **1%** |
| Typical time gap | 5 s | 25 min |
| Use posting tools | 60% | 2% |
| **Label** | **coordinated** | **normal viral sharing** |

Both are groups for Louvain. Only the time test shows that they are very different.

**Code idea:**

```python
# communities: {user_id: community_id} from Louvain
sig = pd.read_csv("account_edges_1min.csv")
sig = sig[sig["significant"]]
sig["comm_a"] = sig["user_a"].map(communities)
sig["comm_b"] = sig["user_b"].map(communities)
inside = sig[sig["comm_a"] == sig["comm_b"]]
# significant edges per community / all edges per community in the Louvain graph
#   = share of significant edges
```

**Why this helps the report:**
1. It answers our research question: which groups are coordinated, which are normal viral sharing.
2. It checks Louvain. If some communities have a high score and others are close to 0, Louvain really separated different kinds of groups. This is the "did our method work?" part of the report.

### Other remaining work

- Report: Methods 3.2 (time analysis and the test), the Results for it, and the limits in the Discussion.
- Move `temporal.ipynb` into `main_notebook.ipynb` when the other parts are ready. We must hand in one notebook.
