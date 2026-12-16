# What Makes a Streaming Hit?

A one-page Power BI report that explores what goes with success in a synthetic dataset of 6,000 streaming titles, with release years from 2015 to 2025.

**Dataset:** [What Makes a Netflix Show a Hit? 6,000 Titles](https://www.kaggle.com/datasets/vedauv/what-makes-a-netflix-show-a-hit-6000-titles) by Ved on Kaggle (CC0: Public Domain)


## Main finding

**Shows with bigger stars usually get more early views.** The median rises from 2.29 million views in the lowest star power group to 11.46 million in the highest, about 5 times more.

## Questions and answers

### 1. Does star power go with more early views?

Yes. Both views and hit rate rise with star power.

| Star power score | Titles | Median views, first 28 days (millions) |
| --- | ---: | ---: |
| 0–2 | 1,114 | 2.29 |
| 2–4 | 2,053 | 3.62 |
| 4–6 | 1,751 | 5.24 |
| 6–8 | 925 | 8.52 |
| 8–10 | 157 | 11.46 |

The hit rate rises from 13% in the lowest group to 53% in the highest.

### 2. Which titles had the most early views?

Hidden Dawn (2023) had 346.58 million views in its first 28 days. Dark Outpost (2024) came second with 277.00 million.

### 3. Which genre has the highest hit rate?

Crime, with 30.5%. Reality has the lowest, with 22.2%. The gaps between genres are small, and some could be chance.

### 4. Do bigger marketing budgets go with better ratings?

No. There is almost no link between marketing budget and rating. The title with the biggest marketing budget, Hidden Echo ($58 million), has a rating of only 4.9.

Bigger budgets do go with more views. The median is 3.11 million views for budgets up to $1 million, and 7.83 million for budgets above $8 million.

I also added three slicers, so you can filter the whole report by release year, content type, and whether the title is based on a book.

## Key numbers

| Measure | Value |
| --- | ---: |
| Total titles | 6,000 |
| Total production budget | $91.29B |
| Total marketing budget | $18.34B |
| Top 10 hits | 1,574 (26.2%) |

A **hit** is a title that spent 4 or more weeks in the top 10.

## Dataset

| Detail | Value |
| --- | --- |
| Name | [What Makes a Netflix Show a Hit? 6,000 Titles](https://www.kaggle.com/datasets/vedauv/what-makes-a-netflix-show-a-hit-6000-titles) |
| Author | [Ved](https://www.kaggle.com/vedauv) on Kaggle |
| File | `streaming_show_hits.csv` |
| Size | 6,000 rows, 21 columns |
| Release years | 2015 to 2025 |
| License | [CC0: Public Domain](https://creativecommons.org/publicdomain/zero/1.0/) |

The data is **synthetic**. The author generated every row with Python, so the titles are not real shows.

Main columns used:

| Column | Meaning |
| --- | --- |
| `title_id` | Unique code for each title |
| `star_power` | Cast fame score, from 0 to 10 |
| `budget_musd` | Production budget, in millions of US dollars |
| `marketing_musd` | Marketing budget, in millions of US dollars |
| `views_28d_m` | Views in the first 28 days, in millions |
| `imdb_rating` | Audience rating |
| `top10_hit` | 1 if the title spent 4 or more weeks in the top 10 |

## Problems I found and fixed

- **Wrong budget scale.** The budget columns are in millions, so the card first showed $91.29K instead of $91.29B.
- **Repeated titles.** The 6,000 titles share only 484 names. Grouping by name added different shows together, so I used the unique `title_id`.
- **Giant hits distorting the results.** The average is 7.68 million views, but the median is 4.28 million. I used the median to compare groups.
- **Charts without a clear message.** Ratings were almost the same for every genre (6.27 to 6.36), so I compared hit rates instead.

## DAX used

```dax
Hit Rate =
DIVIDE(
    SUM(streaming_show_hits[top10_hit]),
    DISTINCTCOUNT(streaming_show_hits[title_id])
)
```

```dax
Production Budget in Billion =
FORMAT(SUM(streaming_show_hits[budget_musd]) / 1000, "$#,0.00") & "B"
```

```dax
Star Tier = SWITCH(TRUE(),
    streaming_show_hits[star_power] <= 2, "0–2",
    streaming_show_hits[star_power] <= 4, "2–4",
    streaming_show_hits[star_power] <= 6, "4–6",
    streaming_show_hits[star_power] <= 8, "6–8",
    "8–10")
```

`Star Tier` is a calculated column. The other two are measures.

## Limits

- The data is synthetic. The patterns come from how the author built it, so they do not show the real results of Netflix or any other service.
- The report shows which things go together. It does not prove that one causes the other.
- The dataset does not explain how the star power score was calculated.

## Tools

Power BI Desktop and DAX

## How to open the report

1. Download the `.pbix` file from this repository.
2. Open it in Power BI Desktop, which runs on Windows.
3. Use the slicers to filter by release year, content type, or whether the title is based on a book.
