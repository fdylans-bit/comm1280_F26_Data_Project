# Billboard Hot 100 Peak Position vs. Longevity: Data 

This folder contains the **raw and cleaned datasets** used for my project *Beyond the Peak: What Determines a Song's Longevity on the Billboard Hot 100?*

The data is used to examine the relationship between a song's **peak chart position** and its **total chart appearances** during the selected study period.

## 1. Data Source

The project uses weekly **Billboard Hot 100 chart data** from the UT Data Billboard archive.

- **Original dataset:** `hot-100-current.csv`
- **Source:** [UT Data – Billboard Data Archive](https://github.com/utdata/rwd-billboard-data)

*Each observation in the original dataset represents a song's position on a weekly Billboard Hot 100 chart.*

## 2. Raw Data (`RAW/`)

The `RAW` folder contains the **original, unmodified Billboard dataset** used as the starting point for my analysis.

Each row represents a song's weekly chart appearance. Relevant variables include:

| Variable | Description |
|---|---|
| `chart_week` | Date of the weekly Billboard chart |
| `current_week` | Song's position on the Billboard Hot 100 |
| `title` | Song title |
| `performer` | Credited artist or performers |
| `last_week` | Song's position on the previous week's chart |
| `peak_pos` | Historical peak position in the source dataset |
| `wks_on_chart` | Historical weeks on the chart in the source dataset |

*The original historical peak and weeks-on-chart variables may reflect chart activity outside the project's selected study period.*

## 3. Cleaned Data (`CLEAN/`)

The `CLEAN` folder contains the processed, song-level dataset:

**`billboard_songs_2016_2026.csv`**

This dataset was derived from the original weekly observations and contains the following variables:

| Variable | Description |
|---|---|
| `title` | Song title |
| `performer` | Credited artist or performers |
| `peak_position_period` | Highest chart position achieved during the study period |
| `weeks_on_chart_period` | Total weekly chart appearances during the study period |

*Unlike the original dataset, each row represents a song-performer combination rather than an individual weekly chart appearance.*

## 4. Data Processing

The original weekly dataset was processed through the following steps:

1. **Date filtering:** Weekly chart observations were restricted to the selected study period.
2. **Song grouping:** Observations were grouped by `title` and `performer`.
3. **Peak position calculation:** The minimum `current_week` value was used to identify each song's highest chart position during the study period.
4. **Longevity calculation:** The number of weekly chart observations was counted to determine each song's total chart appearances.
5. **Dataset export:** The resulting song-level dataset was exported as a CSV file for exploratory analysis.

**Important methodological distinction:** The analysis uses chart positions and appearances calculated directly from weekly observations rather than the source's historical `peak_pos` and `wks_on_chart` variables. This ensures that the measurements reflect the selected study period.

## 5. Data Limitations

Several limitations should be considered when interpreting the results:

- **Artist-credit inconsistencies:** Songs with changing performer credits may be represented as separate records when grouped by title and performer.
- **Chart interruptions:** Total chart appearances may include interruptions rather than consecutive weeks on the Billboard Hot 100.
- **Study-period limitations:** The dataset measures chart appearances within the selected study period, not necessarily a song's complete lifetime chart history.
- **Song identification:** Grouping by title and performer may not always distinguish different versions of songs or identify the same song when its credited performers change.

*These limitations are important when interpreting individual song comparisons and the overall relationship between peak chart position and chart longevity.*

    
    
