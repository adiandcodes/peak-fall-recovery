# Peak, Fall, Recovery - Tracking the Global Job Market

**Data & Analytics job postings started falling 6 to 9 months *before* ChatGPT existed. And it happened in four countries at the same time.**

This project studies **446,369 job posting records** from [Indeed Hiring Lab](https://www.hiringlab.org/). It covers the **US, UK, Canada and Australia**, from **February 2020 to August 2026**. Built with Python (pandas + matplotlib) and Power BI.

**[View the live interactive dashboard](https://adiandcodes.github.io/peak-fall-recovery/)**

---

## The main findings

| | United States | United Kingdom | Canada | Australia |
|---|---|---|---|---|
| **Peak (index)** | 200.3 | 187.4 | 244.6 | 233.4 |
| **Peak month** | Mar 2022 | Mar 2022 | May 2022 | Feb 2022 |
| **Today (Aug 2026)** | 60.5 | 51.5 | 94.5 | 79.8 |
| **Fall from peak** | -70% | -73% | -61% | -66% |
| **Months before ChatGPT** | 8 | 8 | 6 | 9 |

*(The index sets 1 February 2020 = 100. So 60 means 40% below the pre-pandemic level.)*

Three things the data shows:

1. **Data & Analytics is the weakest of all 44 US job sectors.** Its index is 61 as of 14 August 2026. That is lower than Software Development (74) and IT Infrastructure (71). At the other end, Physicians & Surgeons is at 183.
2. **The fall started before generative AI arrived.** All four countries peaked between February and May 2022. ChatGPT launched on 30 November 2022, which is 6 to 9 months later. So whatever started the fall, it was not ChatGPT.
3. **The pattern is global.** Four different countries show almost the same curve at the same time. That points to a shared cause, like the 2021-22 hiring boom cooling off and interest rates rising, rather than an AI-only story.

## The charts

![Data & Analytics is the weakest of all 44 US occupational sectors](docs/images/chart1_sector_ranking.png)

![The Data & Analytics collapse began before ChatGPT existed, in four countries at once](docs/images/chart2_four_countries.png)

## The Power BI report

The report file is `powerbi/job-market-analysis.pbix`. It has two pages:

- **Global Job Market** shows the postings index by country over time, the fall from peak, and the months from peak to ChatGPT. It has slicers for country and sector.
- **Where the jobs went** shows the strongest and weakest US sectors today, and how many sectors sit above or below their Feb 2020 level.

The model uses a **star schema** (`Fact Postings` plus `Dim Country`, `Dim Sector`, `Dim Date`) with custom DAX measures. The full model and every measure are explained in [`docs/data-model.md`](docs/data-model.md).

## The interactive page

`docs/index.html` is a hand-built interactive version of the analysis. It runs fully in the browser with no libraries. You can pick any sector and any mix of countries and test the finding yourself. It carries its own data snapshot (21 August 2026) inside the file, so it works offline too.

## What is in this repository

```
peak-fall-recovery/
├── README.md
├── LICENSE                    <- MIT (covers the code)
├── DATA_LICENSE.md            <- CC BY 4.0 credit for the Indeed data
├── powerbi/
│   └── job-market-analysis.pbix
├── notebooks/
│   └── job_posting_analysis.ipynb   <- download, clean, analyze, chart
├── data/
│   └── raw/                   <- notes on the 14 Aug 2026 data snapshot
│                                 (the 4 CSVs live on the Releases page)
└── docs/
    ├── index.html             <- the live interactive dashboard
    ├── data-model.md          <- star schema and DAX measures explained
    └── images/                <- the two main charts
```

## How it was built, step by step

**1. Download the raw data straight from the source.**
The notebook pulls the four country files directly from Indeed Hiring Lab's public GitHub. No hand-edited spreadsheets sit in between. Every number can be traced back to the publisher.

**2. Filter to `total postings`. This one step changes the answer.**
Each raw file mixes two different series for every sector: `new postings` and `total postings`. If you skip this filter, you average two different things without knowing it. For Data & Analytics the average comes out 99.2 unfiltered but 97.2 filtered. Catching traps like this is what working with raw industry data is about.

**3. Index everything to February 2020 = 100.**
Indeed publishes an index, not raw job counts. Keeping the index means every sector and country can be compared fairly, big or small.

**4. Turn daily data into monthly averages for the trend chart.**
Daily numbers are noisy. Monthly averages show the shape of the story clearly without hiding the turning points.

**5. Find each country's peak and measure the gap to 30 Nov 2022.**
This is the heart of the project. If every peak lands *before* ChatGPT's launch date, then timing alone rules out ChatGPT as the trigger of the fall.

**6. Model it in Power BI as a star schema.**
One fact table, three dimension tables. This keeps the slicers fast and the measures simple, and it is how real BI teams model data.

## How to reproduce this

1. Clone this repo
2. Open `notebooks/job_posting_analysis.ipynb` (Python 3, pandas 2.0 or newer, matplotlib) and run all cells. It downloads the latest data by itself. Or point it at `data/raw/` to use the exact snapshot from this analysis.
3. Open `powerbi/job-market-analysis.pbix` in Power BI Desktop (free)
4. Open `docs/index.html` in any browser for the interactive version

> **Note:** Hiring Lab updates its data all the time. The exact **14 August 2026 snapshot** this analysis used is saved on this repo's [Releases page](../../releases) (see `data/raw/README.md`). So the numbers above stay checkable even after the live source moves on.

## Honest limits of this analysis

- **Postings, not jobs.** This measures job *postings* on Indeed. It is not employment, headcount, or layoffs.
- **An index, not a count.** 100 = Feb 2020. It cannot be turned into a number of jobs.
- **Timing rules out, it does not prove.** The peak-before-ChatGPT timing rules AI out as the *trigger*. It does not prove what caused the fall, or what kept postings low after.
- **One job board.** Indeed is big but it is not the whole market, and its own share can shift.
- **Method change.** Hiring Lab revised its seasonal adjustment in Nov 2024. Older published figures may differ slightly.
- **India not covered.** Hiring Lab publishes 11 countries. India is not one of them.

## Data source and licence

Data: [Indeed Hiring Lab Job Postings Tracker](https://github.com/hiring-lab/job_postings_tracker), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [`DATA_LICENSE.md`](DATA_LICENSE.md). The code in this repository is MIT licensed.

## About

Built by **Aditya Sharma**, a technical recruiter turned talent-market analyst. Four years of US staffing experience, now combined with Python, SQL and Power BI, aimed at one question the industry keeps arguing about: *what actually happened to data jobs?*

- LinkedIn: *[add your link]*
- Email: *[add your email]*
