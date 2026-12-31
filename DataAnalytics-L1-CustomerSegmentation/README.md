# Level 1 · Task 2 — Customer Segmentation Analysis

**Oasis Infobyte Data Analytics Internship**
**Ibrahim Megahed**

| | |
|---|---|
| **Notebook** | [`OIBSIP_DA_Task2_Customer_Segmentation_IbrahimMegahed.ipynb`](OIBSIP_DA_Task2_Customer_Segmentation_IbrahimMegahed.ipynb) |
| **Language / tools** | Python 3, pandas, numpy, matplotlib, seaborn |
| **Runtime** | about 13 seconds end to end |
| **Charts** | 6 PNG files in this folder |

## What this task is

Split a real customer base into groups that mean something, and say what to do about each group. I use RFM analysis — recency, frequency, monetary value — and k-means clustering, check the number of clusters with both an elbow curve and a silhouette score, profile the segments, and then cross-check the whole thing against a completely different method (quintile RFM scoring) so the result is not one algorithm's opinion.

Both the k-means and the silhouette calculation are implemented in plain numpy inside the notebook rather than imported, so the method is visible instead of being a black box.

## The dataset

| | |
|---|---|
| **Name** | Online Retail |
| **Source** | UCI Machine Learning Repository, dataset 352 — <https://archive.ics.uci.edu/dataset/352/online+retail> |
| **DOI** | 10.24432/C5BW33 |
| **Licence** | CC BY 4.0 |
| **Citation** | Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33 |

**Why this dataset for this task.** RFM needs one row per customer with a purchase history, so it needs real transaction data with a customer identifier and a timestamp. Most public "customer segmentation" datasets are synthetic — a few hundred invented customers with an income column — and clustering invented data proves nothing. This one is a real UK wholesaler, it has 4,334 identifiable customers with a full year of invoices, and it was collected specifically to study RFM segmentation: the paper behind it is *Data mining for the online retail industry: a case study of RFM model-based customer segmentation* (Chen, Sain & Guo, 2012).

This is the same source file as Task 1. Task 1 works at the level of products and sales; this task works at the level of customers. They share a dataset and no analysis.

**Where the data file is.** `../data/online_retail.csv` at the repo root. It is not in this repository: the file is 48 MB and GitHub's browser upload caps a single file at 25 MB. The README in Task 1 has the UCI link and the three lines to rebuild it from the original file.

## How to run it

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook OIBSIP_DA_Task2_Customer_Segmentation_IbrahimMegahed.ipynb
```

Then **Run All**. All randomness is seeded (`RANDOM_SEED = 42`), so every run produces exactly the same clusters and the same numbers. Charts are written into this folder.

## What the analysis found

**Choosing k.** The silhouette peaks at k = 2 (0.435) and then sits in a flat band around 0.34 down to 0.32, while the elbow bends around k = 3 with diminishing returns after it. Two clusters is statistically tidiest and commercially useless — it separates a few whales from everybody else, with lapsed one-offs and active regulars in the same bucket. I chose **k = 4** on interpretability within the band the data supports, and say so openly in the notebook rather than pretending the diagnostics agreed.

**The four segments** (4,334 customers, £8,737,228 — 85.3% of the product revenue in the file):

| Segment | Customers | % of customers | Revenue | % of revenue | Average recency | Average orders | Average spend |
|---|---:|---:|---:|---:|---:|---:|---:|
| Champions | 689 | 15.9% | £5,602,666 | 64.1% | 11 days | 13.9 | £8,132 |
| Loyal regulars | 1,190 | 27.5% | £2,132,441 | 24.4% | 68 days | 4.2 | £1,792 |
| New / promising | 820 | 18.9% | £432,562 | 5.0% | 18 days | 2.1 | £528 |
| Lapsed one-offs | 1,635 | 37.7% | £569,559 | 6.5% | 182 days | 1.3 | £348 |

**The finding that matters:** 15.9% of customers carry 64.1% of revenue, and the largest group by headcount (37.7% of the list) carries 6.5%. Any budget spread evenly across the customer base is mostly spent on people who will not respond.

**Recommendations per segment**

- **Champions** — do not discount at them, they are already buying. Reliability and attention: stock on the lines they order, a named contact, early access to new ranges.
- **Loyal regulars** — the best return on a modest nudge, because the group is big enough for small per-customer changes to move the total. Bundles, category prompts, a reason to order slightly more often.
- **New / promising** — recent but only two orders each. They are at the start, not drifting away. Onboarding: a second-purchase prompt and a check that the first order landed.
- **Lapsed one-offs** — largest group, smallest contribution. A single cheap win-back attempt is proportionate; a campaign is not. The real signal is upstream, in why so many customers buy once and stop.

**Cross-check.** Quintile RFM scoring, which uses no clustering at all, agrees: 96% of the k-means Champions are also Champions under quintile scoring, and both methods put the same group at the top and the same group at the bottom.

**The honest limit.** This segmentation covers 85.3% of revenue. The remaining 14.7% comes from orders with no customer ID, and Task 1 shows those orders average £1,102 — more than twice the size of an identified customer's order. The unnamed slice is the *larger* trade orders, and no customer-level model on this file can see them. That is stated in the notebook rather than hidden.

## Charts

| File | What it shows |
|---|---|
| `fig01_rfm_distributions.png` | the shape of recency, frequency and monetary value |
| `fig02_elbow_and_silhouette.png` | choosing k, both diagnostics side by side |
| `fig03_segment_profiles.png` | each segment relative to the average customer |
| `fig04_segment_scatter.png` | where the segments sit in the customer base |
| `fig05_segment_size_vs_revenue.png` | customers vs revenue share by segment |
| `fig06_rfm_quintile_segments.png` | the independent quintile cross-check |

## What I would do next

- Attach the 1,371 orders with no customer ID to an account. That single data-engineering fix would bring the larger trade orders into the model, and it is worth more than any further tuning here.
- Try a Gaussian mixture instead of k-means, so a borderline customer can sit 60% in one segment instead of being forced into one.
- Add a margin dimension. Revenue is not profit; a big customer who is expensive to serve is not the same as a big customer who is profitable.
- Test the treatment, not just the segment: a holdout group on the "Lapsed one-offs" win-back is the cheapest way to find out whether the segment responds at all.
- Rebuild monthly on a rolling twelve-month window, so customer migration between segments becomes the early-warning signal.
