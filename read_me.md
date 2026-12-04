
# Beyond the Peak: What Determines a Song's Longevity on the Billboard Hot 100?

## Project Overview

This project investigates whether a song's peak position on the Billboard Hot 100 predicts how many chart appearances it accumulates. While reaching the top of the rankings is often associated with commercial success, songs can achieve chart success in different ways. Some reach high positions quickly, while others maintain a presence on the chart over an extended period.

The project examines this relationship using historical Billboard Hot 100 data from **January 2, 2016 through December 5, 2026**. Through data collection, cleaning, exploratory analysis, and visualization, the project identifies overall patterns in chart longevity and examines individual songs that demonstrate exceptions to those patterns.

**Research Question:** Does a song's peak position on the Billboard Hot 100 predict how many chart appearances it accumulates?

**Hypothesis:** Songs that achieve higher peak chart positions tend to accumulate more chart appearances. 

## Project Structure

The project is organized into four main folders, each representing a different stage of the research and presentation process.

### 1. Data

The `data/` folder contains the original dataset and the cleaned dataset used throughout the project.

- **RAW:** Contains the original Billboard Hot 100 weekly chart data obtained from the UT Data historical Billboard dataset.
- **CLEAN:** Contains the processed song-level dataset, created by filtering the original records to the study period and consolidating weekly entries by song title and performer.

The original dataset contains **57,100 weekly chart entries**. After cleaning and aggregation, the final dataset contains **6,528 unique songs**.

### 2. Data Analysis

The `data_analysis/` folder contains the Jupyter notebooks used to prepare, explore, and analyze the dataset.

- `01_Data_Cleaning.ipynb`: Documents the data collection, filtering, cleaning, and transformation process used to create the final song-level dataset.
- `02_Exploratory_Analysis.ipynb`: Contains the exploratory data analysis, statistical calculations, comparisons, and visualizations used to investigate the relationship between peak chart position and chart appearances.
- `figures/`: Stores the graphs and visualizations generated during the analysis.

### 3. Data Story

The `data_story/` folder presents the project's findings in a more accessible and visual format.

- `README.md`: Provides an overview of the data story materials.
- `blog_post.md`: Presents the research question, methodology, analysis, and findings in a written narrative.
- `figures/`: Contains the visualizations used in the written data story.
- `creative_output/`: Contains the final infographic and supporting visual assets, including album cover images used to illustrate individual song examples.

The infographic summarizes the project's central findings and highlights the relationship between peak chart position and chart longevity.

### 4. Presentations

The `presentations/` folder contains the initial and final presentations created for the project.

- **Initial Presentation:** Introduces the research question, hypothesis, data source, collection process, and planned analyses.
- **Final Presentation:** Summarizes the completed project, including the dataset, analytical approach, key findings, conclusions, and remaining steps.

## Key Findings

The analysis identifies a negative correlation between peak chart position and total chart appearances. Because lower Billboard rank numbers represent better positions, this indicates that songs with better peak positions generally accumulate more chart appearances.

- **Pearson correlation:** -0.595
- **Spearman correlation:** -0.666
- **Average chart appearances for Top 10 songs:** 26.36
- **Average chart appearances for songs peaking between 76 and 100:** 1.93

Although the overall relationship supports the hypothesis, individual song comparisons demonstrate that peak position does not fully determine chart longevity. Some songs achieve extended chart runs without reaching the Top 10, while others reach high peak positions but accumulate relatively few chart appearances.

## Project Workflow

The project follows a sequence from raw data to final presentation:

1. **Data Collection:** Acquire historical Billboard Hot 100 weekly chart records.
2. **Data Cleaning:** Filter the dataset to the study period and consolidate weekly records into song-level observations.
3. **Data Analysis:** Explore chart patterns, calculate statistical relationships, and compare songs across peak-position groups.
4. **Data Storytelling:** Communicate the findings through a written blog post and infographic.
5. **Presentation:** Summarize the research process, methodology, and conclusions in the final presentation.

## Conclusion

Overall, the project finds that peak chart position is a useful indicator of a song's longevity on the Billboard Hot 100, but it does not tell the entire story. Examining both peak position and total chart appearances provides a broader understanding of how songs experience success on the chart.

The project demonstrates how historical music industry data can be used to identify patterns, investigate relationships, and communicate insights about popular music.
