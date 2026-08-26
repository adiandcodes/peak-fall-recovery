# Raw data, saved 14 August 2026

The analysis uses four **unchanged** country files from the [Indeed Hiring Lab Job Postings Tracker](https://github.com/hiring-lab/job_postings_tracker) (CC BY 4.0, see [`../../DATA_LICENSE.md`](../../DATA_LICENSE.md)). They were saved on **14 August 2026**.

The files are too big to sit in the repo tree, so they are attached to this repo's **[Releases page](../../releases)** as one zip: `raw-data-snapshot-2026-08-14.zip`. Download it and unzip the four CSVs into this folder.

| File | Country | Rows |
|---|---|---|
| `job_postings_by_sector_US.csv` | United States | 210,056 |
| `job_postings_by_sector_GB.csv` | United Kingdom | 233,926 |
| `job_postings_by_sector_CA.csv` | Canada | 224,378 |
| `job_postings_by_sector_AU.csv` | Australia | 224,378 |

Each file carries two series per sector (`new postings` and `total postings`). The analysis uses **total postings only**, which is 446,369 rows across the four countries.

**Why save a copy at all?** Hiring Lab updates the live files all the time. Freezing the exact input means every number in the README and the Power BI report stays checkable forever, even after the live source moves on. To analyse *current* data instead, just run the notebook. Its first cell downloads fresh copies straight from the source.

**One thing to watch:** the Australia file writes dates as `DD-MM-YYYY` while the other three use `YYYY-MM-DD`. Parse dates per file.
