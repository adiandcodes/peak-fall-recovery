# The Power BI data model

This report is built on a **star schema**. That means one fact table in the middle and three dimension tables around it. It is the standard pattern professional BI teams use. It keeps slicers fast and measures simple.

## Why a star schema at all?

The raw CSVs are one flat table per country. Loading them as-is would have been easy. But then every slicer would scan a huge table, country and sector names would repeat on every row, and adding future data (a fifth country, a new sector group) would mean rebuilding visuals. Splitting "things we measure" (the fact) from "things we describe" (the dimensions) fixes all three problems.

```
 Dim Country ──┐
 Dim Sector  ──┼──►  Fact Postings  ◄── Dim Date
```

| Table | Role | One row means |
|---|---|---|
| **Fact Postings** | The numbers | one sector, in one country, on one date |
| **Dim Country** | Who | one country (US, GB, CA, AU) |
| **Dim Sector** | What | one of the 44 job sectors |
| **Dim Date** | When | one calendar date, Feb 2020 to Aug 2026 |

All relationships are **one-to-many**, single direction, from each dimension into `Fact Postings`.

The model holds **446,369 fact rows**. That is the four raw files filtered to `variable = "total postings"`. The raw files also carry a second series called `new postings`, which is left out on purpose. The README's method section explains why.

## The DAX measures

Five custom measures drive the report. For each one: the formula, and the question it answers in plain words.

> These formulas are written to match what the published report does. If your local copy differs a little, the .pbix file is the source of truth.

### 1. `Fall from Peak %`

**The question:** "From the highest point postings ever reached, how far down are we now?"

```dax
Fall from Peak % =
VAR PeakValue =
    MAXX (
        VALUES ( 'Dim Date'[Date] ),
        CALCULATE ( AVERAGE ( 'Fact Postings'[index_value] ) )
    )
VAR CurrentValue =
    CALCULATE (
        AVERAGE ( 'Fact Postings'[index_value] ),
        LASTNONBLANK ( 'Dim Date'[Date], CALCULATE ( AVERAGE ( 'Fact Postings'[index_value] ) ) )
    )
RETURN
    DIVIDE ( CurrentValue - PeakValue, PeakValue )
```

`DIVIDE` is used instead of the `/` sign because it returns BLANK instead of an error when the bottom number is zero. A small habit that stops report cards from breaking.

### 2. `Months Peak to ChatGPT`

**The question:** "How many months before ChatGPT's launch (30 Nov 2022) did postings peak?" This is the single number the whole analysis rests on.

```dax
Months Peak to ChatGPT =
VAR PeakDate =
    MAXX (
        TOPN (
            1,
            ADDCOLUMNS (
                VALUES ( 'Dim Date'[Date] ),
                "@idx", CALCULATE ( AVERAGE ( 'Fact Postings'[index_value] ) )
            ),
            [@idx], DESC
        ),
        'Dim Date'[Date]
    )
RETURN
    DATEDIFF ( PeakDate, DATE ( 2022, 11, 30 ), MONTH )
```

### 3. `Index Today`

**The question:** "Where does each sector stand right now?" This drives both the Weakest and Strongest sector bar charts.

```dax
Index Today =
CALCULATE (
    AVERAGE ( 'Fact Postings'[index_value] ),
    LASTDATE ( 'Dim Date'[Date] )
)
```

The measure anchors on the last date in the model, not a typed-in date. So when newer data is loaded, "today" moves with it and no visual needs fixing.

### 4. `Sectors Above` and 5. `Sectors Below`

**The question:** "How many of the 44 sectors are above or below their pre-pandemic level?" This pair of numbers stops one dramatic sector from telling a misleading story about the whole market.

```dax
Sectors Above =
COUNTROWS (
    FILTER (
        VALUES ( 'Dim Sector'[sector] ),
        [Index Today] > 100
    )
)

Sectors Below =
COUNTROWS (
    FILTER (
        VALUES ( 'Dim Sector'[sector] ),
        [Index Today] < 100
    )
)
```

The `> 100` and `< 100` checks work because the whole dataset is indexed to **Feb 2020 = 100**. Above 100 means a sector has more postings than before the pandemic. Below 100 means fewer.

## Report pages

**Page 1, Global Job Market.** The headline view: postings index by country over time (line chart), the total index card, `Fall from Peak %`, `Months Peak to ChatGPT`, the weakest-sectors bar, and slicers for country and sector. A viewer can replay the story for any slice.

**Page 2, Where the jobs went.** The spread view: weakest sectors and strongest sectors side by side (both ranked by `Index Today`), with the `Sectors Above` and `Sectors Below` cards summing up the whole market in two numbers.

## Data quality notes

- The Australia raw file writes dates as `DD-MM-YYYY` while US, GB and CA use `YYYY-MM-DD`. The date column is parsed per file so all four line up in `Dim Date`. This is exactly the kind of silent trap that makes keeping a raw-data snapshot in the repo worth it.
- The `new postings` series is left out everywhere (see the README, method step 2).
- Snapshot date for all published numbers: **14 August 2026**.
