# NerdyTips Data

Public archive of the AI football predictions published on [NerdyTips](https://nerdytips.com).
It holds every predicted match with its final score and how each tip ended. It also holds the
daily track record since 19 May 2021. Losing tips stay in and nothing is removed.

The files are rebuilt every morning (UK time) from the same database that powers
[nerdytips.com/progress](https://nerdytips.com/progress), then committed here. The commit history
is a dated record of every version of the data.

## Files

| File | What it contains | Best for |
|---|---|---|
| `allMatches.xlsx` | Every predicted match, one sheet per year | Browsing and filtering matches |
| `progress.xlsx` | The daily track record: overview, months, days | Reading the record |
| `progress.csv` | The same daily record, one line per day | Scripts and analysis |

### allMatches.xlsx

- **Overview:** one row per year with matches, tips won, tips lost and hit rate, for every best tip and for bankers. It also explains how to read the year sheets.
- **One sheet per year,** newest first. Matches are listed one by one from 16 January 2022. 2021 appears in the overview as yearly totals.
- **Columns of a year sheet:**
  - **Match:** Date, Kick-off (UK time), Country, League, Home team, Away team.
  - **Score:** Home, Away. This is the final score after 90 minutes.
  - **Odds:** 1, X, 2. These are decimal odds when the prediction was published.
  - **Best tip:** Tip, Confidence, Odd, Banker, Result.
  - **Over / Under, 1X2, Both teams to score:** Tip, Confidence, Odd, Result.
  - **Correct score:** the predicted score at full time and at half time, in green when it was exact.
- **How to read it:**
  - Confidence is how sure the model was, from 0 to 10, the same figure shown on nerdytips.com.
  - A banker (★) is a best tip with confidence 9.0 or more.
  - Tips are settled on the score after 90 minutes. A tip that won is green and one that lost is red.

### progress.xlsx

- **Overview:** all-time figures, year by year, and highlights.
- **Months:** month by month, newest first.
- **Days:** day by day since 19 May 2021, newest first.

Every period shows matches, won, lost and hit rate, for all best tips and for bankers.
Hit rate = tips won ÷ tips settled.

### progress.csv

One line per day since 19 May 2021, in date order. The file is comma separated and UTF-8 encoded.

| Column | Meaning |
|---|---|
| `Date` | The day, as YYYY-MM-DD |
| `Bankers Counter` | Bankers settled that day |
| `Bankers Percent` | Share of them that won, from 0 to 100. Empty on days without bankers |
| `All matches counter` | Best tips settled that day |
| `All matches percent` | Share of them that won, from 0 to 100 |

The record is counted day by day, as each day was recorded. A yearly total can therefore differ
from `allMatches.xlsx` by a few matches.

## License

All data is provided for **educational and analytical purposes**.
If you use or reference this repository, please credit [NerdyTips](https://nerdytips.com).

## About NerdyTips

[NerdyTips](https://nerdytips.com) publishes daily AI football predictions for 700+ leagues.
They are made by NT Apex, our own prediction engine. Every result is public on the
[Progress page](https://nerdytips.com/progress), losses included.
