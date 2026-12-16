# Football Database: Databricks Data Pipeline

A portfolio project that builds a data pipeline in Databricks (PySpark and Delta Lake) on the Kaggle dataset [football-database](https://www.kaggle.com/datasets/technika148/football-database). The goals are to learn the Databricks platform, to clean and analyse the data, and later to build prediction models on top of it.

**Status:** work in progress. The Bronze layer and the data quality checks are done. The Silver layer is next.

## Dataset

Seven CSV files covering five top European leagues across seven seasons, 2014/15 to 2020/21 (12,680 matches). In the data a season is labelled by its start year (2014 = 2014/15).

| Table | Rows | Columns | Content |
|---|---|---|---|
| `games` | 12,680 | 36 | One row per match: teams, goals, win probabilities, bookmaker odds |
| `teamstats` | 25,360 | 18 | Two rows per match (home and away): xG, shots, corners, cards, result |
| `appearances` | 356,513 | 21 | One row per player per match: goals, assists, xG, minutes, cards |
| `shots` | 324,543 | 13 | One row per shot: shooter, assister, situation, xG, pitch position |
| `players` | 7,659 | 4 | Player names and IDs |
| `teams` | 146 | 4 | Team names and IDs |
| `leagues` | 5 | 5 | League names and IDs |

Row and column counts are from the Bronze tables and include two metadata columns added during ingestion (`_ingested_at`, `_source_file`).

A full season has 1,826 matches across the five leagues. Two league seasons are incomplete:

- **Ligue 1, season 2019 (2019/20):** 279 of 380 matches (101 missing). This matches the season that was ended early, most likely because of COVID-19.
- **Ligue 1, season 2016 (2016/17):** 379 of 380 matches. One match is missing and the reason is not yet known.

All other league seasons are complete.

## Architecture

The project follows the medallion architecture:

- **Bronze (done):** each CSV is loaded as-is into its own Delta table (`bronze_<name>`) with minimal transformation. Only ingestion metadata is added. The load skips tables that already exist, so the first notebook cell can be run at the start of every session without reloading the files (`FORCE_RELOAD = True` rebuilds them).
- **Silver (next):** type casting, `NA` handling, flags for the findings below, and joins between tables.
- **Gold (planned):** analysis-ready tables, such as team season statistics and xG versus actual goals.

Environment: Databricks Free Edition, serverless compute, Unity Catalog. Raw files are stored in a Volume (`/Volumes/workspace/default/football_database`).

## Data quality findings

Profiling of the Bronze tables showed no SQL NULLs, but missing values are encoded as the text `NA`, which is why some numeric columns were read as strings.

### Missing and non-applicable values

- **Bookmaker odds (21 columns in `games`):** `NA` marks missing odds. Each bookmaker's home, draw and away columns have identical `NA` counts, so a missing quote is missing for the whole match. At most 20 matches out of 12,680 are affected (under 0.2%). Silver: `TRY_CAST(... AS DOUBLE)`.
- **`teamstats.yellowCards`:** one `NA` row (game 4888), a genuine missing value. Silver: `TRY_CAST(... AS INT)`, left as NULL rather than imputed.
- **`shots.assisterID`:** `NA` on 84,344 of 324,543 shots (26%). The share is 100% for penalties and direct free kicks, so `NA` means "not applicable" here, not missing data. Silver: cast to INT and add a `hasAssist` flag.

### Substitutions

- **`appearances.substituteIn` and `substituteOut`** are identifiers, not substitution minutes. The value 0 means no substitution, and every other value appears once (77,559 substitutions in each column). Players substituted off and players who came on could not be paired through these identifiers (329 accidental matches out of 77,559, with minutes that did not add up), so the two sides do not share a key. Silver: replace the columns with flags.
- For starters `time` is the minute they left the pitch. For substitutes it appears to be minutes played (observed in the first rows, not tested on the whole data), which would make the arrival minute 90 minus `time`.
- Substitutes who did not play are not in `appearances` (no rows with `time = 0`).

### Card counts

Team yellow card totals match between `teamstats` and `appearances` in about 92% of matches. The differences concentrate in matches with a red-only player (96% of the matches with a +2 difference). This supports the hypothesis that `teamstats` counts a second-yellow dismissal as two yellows while `appearances` records only a red. Silver: use `teamstats` for team-level yellow cards, and do not use `appearances.yellowCard` for player discipline statistics without caution.

### Value ranges and consistency

No invalid values were found:

- Goals are non-negative, half-time goals never exceed the final score, and win probabilities sum to 1 in every match.
- Minutes played are within 0 to 120, shot minutes within 0 to 104, and xG within 0 to 1. Pitch coordinates are normalised to 0 to 1.
- Shots on target never exceed shots, and every match has exactly two `teamstats` rows (home and away).
- Goals in `games` match goals in `teamstats` in all 12,680 matches.
- Every foreign key resolves (players, teams, leagues and games). `games.date` is a proper timestamp.

### Extreme values

The most extreme rows were inspected and cross-checked against `games`. They are consistent, so they are genuine and are kept:

- **`ppda`** has a maximum of 152 (game 10616), while the next largest value is 22.9. The team made two shots in that match. Silver: add an outlier flag (`ppda_outlier`) rather than removing the row.
- **Goals:** ten team rows have 9 or 10 goals, all with matching shots and xG (for example Leicester's 9-0 away win at Southampton in game 11740).
- **Cards:** game 14200 (PSG v Marseille, 2020-09-13) has five red cards in total, and both teams' rows agree with `games`.

## Open questions

- One match in `games` has no rows in `shots`, and it has not been identified yet.
- The match missing from Ligue 1, season 2016, is not identified yet, and the reason is unknown.
- About 1.5% of matches without red cards still show a one-card yellow difference between `teamstats` and `appearances`, unexplained.

## Silver layer plan

1. Odds columns: `NA` to NULL, type `DOUBLE`.
2. `teamstats.yellowCards`: `NA` to NULL, type `INT`.
3. `shots.assisterID`: `NA` to NULL, type `INT`, plus a `hasAssist` flag.
4. `appearances`: replace `substituteIn` and `substituteOut` with flags and add the arrival minute for substitutes.
5. `teamstats.ppda`: add `ppda_outlier`.
6. Joins: a match-level table (`games`, `teamstats`, `teams`, `leagues`) and a player-level table (`appearances`, `players`).

Notes for later analyses: Ligue 1 2019/20 is incomplete, so seasons should be compared with points per match, not points totals.

## Planned work

1. Identify the match without shots and the missing Ligue 1 2016 match.
2. Build the Silver layer with explicit schemas, `NA` handling and joins.
3. Build Gold tables and exploratory analyses (home advantage, xG versus goals, team and player comparisons).
4. Prediction models for match outcome and goals, tracked with MLflow, and possibly a custom xG model from the shots table.
5. Dashboard and write-up of the process.

## Repository structure

To be filled in as the project grows. Currently:

- `notebooks/`: Databricks notebooks (Bronze ingestion, data profiling and quality checks)

## How to reproduce

1. Download the dataset from Kaggle.
2. Create a Unity Catalog Volume in Databricks and upload the seven CSV files.
3. Set `raw_path` in the Bronze notebook to the Volume path.
4. Run the notebook top to bottom.

## Data source

Dataset: [football-database](https://www.kaggle.com/datasets/technika148/football-database) by technika148 on Kaggle. Check the dataset page for its license and terms before reuse.