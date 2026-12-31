# Level 1 · Task 1 — Exploratory Data Analysis on Retail Sales Data

**Oasis Infobyte Data Analytics Internship**
**Ibrahim Megahed**

| | |
|---|---|
| **Notebook** | [`OIBSIP_DA_Task1_EDA_Retail_Sales_IbrahimMegahed.ipynb`](OIBSIP_DA_Task1_EDA_Retail_Sales_IbrahimMegahed.ipynb) |
| **Language / tools** | Python 3, pandas, numpy, matplotlib, seaborn |
| **Runtime** | about 10 seconds end to end |
| **Charts** | 9 PNG files in this folder |

## What this task is

Take a real retail transaction dataset, inspect and clean it, explore it from several angles with charts, and write down what the numbers actually say. The analysis covers revenue over time, which countries and products earn the money, how order values are distributed, when the business trades, and how much revenue sits outside the customer records.

## The dataset

| | |
|---|---|
| **Name** | Online Retail |
| **Source** | UCI Machine Learning Repository, dataset 352 — <https://archive.ics.uci.edu/dataset/352/online+retail> |
| **DOI** | 10.24432/C5BW33 |
| **Original collector** | Dr Daqing Chen, London South Bank University (donated 5 Nov 2015) |
| **Licence** | CC BY 4.0 — free to use with attribution |
| **Contents** | 541,909 invoice lines from a UK-based online giftware wholesaler, 1 Dec 2010 to 9 Dec 2011 |

**Citation**

> Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

**Where the data file is.** The notebook reads `../data/online_retail.csv` from the repo root. That file is not in this repository: it is 48 MB and GitHub's browser upload caps a single file at 25 MB. Download it from the UCI page above, or rebuild it with the three lines below, and save it to `data/` at the repo root before running.

**Rebuilding it from the original source.** Download `online_retail.zip` from the UCI page above, unzip it to get `Online Retail.xlsx`, then:

```python
import pandas as pd
df = pd.read_excel("Online Retail.xlsx")
df.to_csv("data/online_retail.csv", index=False)
```

The CSV is the same data, just converted so pandas can read it in half a second instead of half a minute.

## How to run it

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook OIBSIP_DA_Task1_EDA_Retail_Sales_IbrahimMegahed.ipynb
```

Then **Run All**. The notebook writes its nine charts into the folder it is run from, so running it regenerates every PNG in this directory. There is no randomness anywhere in this notebook, so the numbers are identical on every run.

## What the analysis found

Full detail is in the notebook. The short version:

1. **The business is seasonal, and the season is autumn.** November 2011 brought in £1,452,116 against a February floor of £507,867 — a 2.9x swing. December 2011 is not a collapse; the file simply stops on 9 December, which is why that bar is labelled in red on the chart.

2. **It is a UK business with a European tail.** The UK is 85.1% of revenue, the top five countries are 94.4%, and 19 of the 38 countries each contribute less than a tenth of a percent.

3. **Concentrated catalogue, no hero product.** The top 20% of product codes carry 78.8% of revenue, but the ten best sellers together are only 9.5%. The second-highest product by revenue is a single bulk order of 80,995 units, not a line that sells steadily.

4. **The average order value lies.** Median order is £302, mean is £518 — 72% higher, pulled up by a tail. The largest single invoice is £168,470, 1.6% of the whole year, and 160 orders above £5,000 carry 17.5% of revenue.

5. **They trade office hours, Monday to Friday.** 59.8% of lines fall between 10:00 and 14:59, and there are **zero** Saturday transactions in the entire year.

6. **15% of revenue has no customer attached, and it is the bigger money.** 1,371 orders worth £1,510,677 carry no customer ID, and they average £1,102 against £475 for identified customers.

7. **Cancellations are worth about £894,000** — roughly 8% of gross product revenue — and the rate is steady month to month rather than spiking at Christmas.

8. **Cleaning changed the answer.** Before stripping service codes, `DOTCOM POSTAGE` was the highest-revenue "product" in the file at £206,245, ahead of every real item. Any analysis that skipped that step would have reported a postage line as the best seller.

## Charts

| File | What it shows |
|---|---|
| `fig01_monthly_revenue.png` | monthly revenue across the year |
| `fig02_orders_vs_order_value.png` | order count against average order value |
| `fig03_country_revenue_share.png` | revenue share by country |
| `fig04_top_products.png` | top 15 products by revenue |
| `fig05_product_pareto.png` | revenue concentration across the catalogue |
| `fig06_order_value_distribution.png` | order value distribution and box plot |
| `fig07_weekday_hour_heatmap.png` | revenue by weekday and hour |
| `fig08_known_vs_guest_customers.png` | identified vs unidentified customers |
| `fig09_cancellations.png` | cancellations by month |

## What I would do next

- Attach the 1,371 guest orders to a customer record — that is 15% of revenue, and it is the largest slice of the money, not the smallest.
- Get a second and third year so seasonality can be separated from one particular Christmas.
- Compare realised unit price against list price per customer to find who is getting trade discounts, and whether the discount is buying volume.
- Find a cancellation-reason or backorder field: the 8% cancellation figure is currently a fact without a cause.
- Normalise `EIRE`, `RSA` and `Unspecified` to modern country names before this data reaches any geographic report.
