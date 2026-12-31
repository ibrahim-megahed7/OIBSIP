# Submission checklist — Ibrahim

Everything in this folder is built and verified. What is left is the part only you can do: pushing to your account, recording the video, posting, and submitting the form. This is the list, in the order I would do it.

---

## 1. Push the repo

**Where:** a **public** GitHub repository named `OIBSIP` on your account `ibrahim-megahed7`.

```bash
cd OIBSIP
git init
git add .
git commit -m "Oasis Infobyte Data Analytics internship - Level 1, tasks 1 to 3"
git branch -M main
git remote add origin https://github.com/ibrahim-megahed7/OIBSIP.git
git push -u origin main
```

**Your 2FA matters here.** With two-factor enabled, GitHub will not accept your account password on the command line. Use one of these:

- **GitHub Desktop** (easiest) — sign in through the browser once, then publish the repository.
- **A personal access token** — GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → generate one with the `repo` scope, and paste it as the password when git asks.
- **SSH** — if you already have a key on this machine.

**One thing to know before you push:** `data/online_retail.csv` is 48 MB. That is under GitHub's 100 MB per-file limit, so it will push, but it will warn you above 50 MB and every future clone downloads it. If you would rather keep the repo light, delete that one file and the two notebooks will ask you to download it — the Task 1 README has the exact three lines to rebuild it. I kept it in because a reviewer being able to open the repo and press Run All is worth more than 48 MB.

**Check after pushing:** open the repo in a browser, click into each task folder, and confirm the `.ipynb` files render with their charts and outputs visible. If a notebook shows as raw JSON, that is a rendering glitch on GitHub's side, not a broken file.

---

## 2. Record the video

Oasis asks for a short demo video per task. You can record **one video covering all three** (about 5–6 minutes) or three short ones (about 2 minutes each). Three separate videos match the per-task submission format more closely; one combined video is faster to make and easier to watch. I would do three, one per task, and keep each under three minutes.

**What to show, in this order, for every task:**

1. Your face or voice for ten seconds saying which task it is and what the dataset is.
2. The GitHub folder open, showing the notebook, the README and the PNG files.
3. The notebook open in Jupyter, scrolled slowly through the **markdown** so the viewer sees you explained each step in words.
4. **Run All**, and let the charts appear. This is the moment that proves the work is real, so do not cut it.
5. Land on two or three charts and say what they show. Use the numbers from the notebook, not from memory.
6. End on the conclusions section and say the one finding you would tell a manager.

**Task-specific things to point at:**

- **Task 1** — the monthly revenue chart with the red note on December, the Saturday row that is empty in the heatmap, and the postage line that would have been the fake bestseller.
- **Task 2** — the elbow and silhouette chart, and the segment table with 15.9% of customers carrying 64.1% of revenue.
- **Task 3** — the before-and-after missing-values chart, and the decision log table with eleven rows.

**Recording tips:** 1080p, screen recording with your voice over it is fine, no need for a camera. Say the dataset name and where it came from out loud, because that is the plagiarism-check answer. Do not read the README word for word.

---

## 3. Post on LinkedIn

Tag **Oasis Infobyte** and use their hashtags. Three posts, one per task, or one post covering the set — one per task is what most interns do and it keeps each post short.

**Draft for Task 1 (edit it so it sounds like you):**

> Task 1 of my Data Analytics internship at Oasis Infobyte is done.
>
> I took a year of invoices from a UK giftware wholesaler — 541,909 rows — and did a full exploratory analysis in Python: cleaning, seasonality, country and product concentration, order value distribution, and trading hours.
>
> What surprised me: the business has zero Saturday transactions in an entire year, and the single highest-revenue "product" in the raw file was postage. It only stopped being the top seller once I stripped the service codes out of the product list.
>
> The finding I would actually take to a manager: 15% of revenue comes from orders with no customer record attached, and those orders average more than twice the size of an identified customer's order. The anonymous slice is the valuable one.
>
> Tools: Python, pandas, numpy, matplotlib, seaborn.
>
> Repo: github.com/ibrahim-megahed7/OIBSIP
>
> #oasisinfobyte #dataanalytics #python #datascience #internship #EDA

**Draft for Task 2:**

> Task 2 of my Data Analytics internship at Oasis Infobyte: customer segmentation.
>
> I built an RFM model and ran k-means on 4,334 real customers, choosing the number of clusters with both an elbow curve and a silhouette score, then cross-checked the result against quintile RFM scoring so it was not one algorithm's opinion.
>
> The result: 15.9% of customers carry 64.1% of revenue, while the largest group by headcount — 37.7% of the list — carries 6.5%. Two methods agreed on that.
>
> I wrote the k-means and the silhouette calculation from scratch in numpy rather than importing them, because the point was to show I understand what the algorithm does.
>
> Tools: Python, pandas, numpy, matplotlib, seaborn.
>
> Repo: github.com/ibrahim-megahed7/OIBSIP
>
> #oasisinfobyte #dataanalytics #python #customersegmentation #RFM #internship

**Draft for Task 3:**

> Task 3 of my Data Analytics internship at Oasis Infobyte: cleaning data.
>
> I cleaned a quarter of Chicago's public food-inspection data — 4,267 records — and documented every decision instead of just handing over a tidy file.
>
> The interesting part was the rows that *looked* like duplicates. 29 records share a licence number and an inspection date, but they are separate inspections of the same business on the same day. Dropping them would have deleted real failed inspections and kept the "Out of Business" records instead.
>
> Also: 1,150 rows have no violation text, and that empty cell means two different things — 604 are clean passes, 546 are inspections that never happened.
>
> 4,267 rows in, 4,267 rows out, eleven documented decisions.
>
> Tools: Python, pandas, numpy, matplotlib, seaborn.
>
> Repo: github.com/ibrahim-megahed7/OIBSIP
>
> #oasisinfobyte #dataanalytics #python #datacleaning #datascience #internship

Add your certificate or a screenshot of a chart to each post. A post with one chart in it gets read; a post with only text does not.

---

## 4. Submit the form

**Form:** <https://forms.gle/3qr9CvE4bg8X82f68>

Have these ready before you open it, because the form will time out on you if you go hunting for links halfway through:

- Your full name and the internship track (**Data Analytics**)
- The GitHub repository URL: `https://github.com/ibrahim-megahed7/OIBSIP`
- The LinkedIn post URL for each task (click the timestamp on the post, copy the link)
- The video links (YouTube unlisted or Google Drive with link sharing on — check the sharing setting, a private link is the most common submission failure)
- Which tasks and which level you completed: **Level 1, Tasks 1, 2 and 3**

**Before you hit submit, open every link you pasted in a private browser window.** If a video or a repo does not open for you while signed out, it will not open for them either.

---

## What is already done, so you do not redo it

- Three notebooks, each executed end to end with zero errors, outputs and charts embedded in the file
- 21 charts, all generated by the notebooks
- Three task READMEs with dataset, source, citation, run instructions, findings and next steps
- This top-level README
- Both datasets included, with a rebuild instruction if you ever delete them
- Every number quoted anywhere in the repo verified against an actual run

## The one thing to be careful about

Do not edit a number in a README to make it look better. Every figure in this repo came out of a notebook you can re-run in front of someone. If you change the data or the code, re-run the notebook and update the text to match what it actually prints — that is the difference between work that survives a question and work that does not.
