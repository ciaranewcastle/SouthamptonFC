# Do Southampton FC Score More Goals at Home or Away? (2025/26)

## Project Overview

This project investigates whether Southampton FC scored more goals at home or away during the 2025/26 English Championship season. The analysis compares the average number of goals scored per match and the distribution of goals scored across home and away fixtures.

## Data Source

The original dataset was obtained from [Football-Data.co.uk](https://www.football-data.co.uk/).

The data was cleaned and filtered to include only Southampton FC's 46 league matches, consisting of 23 home matches and 23 away matches.

## Project Structure

- **RawData:** Contains the original, unprocessed dataset.
- **ProcessedData:** Contains the cleaned Southampton FC dataset.
- **index.qmd:** Contains the data preparation, analysis, interactive visualisations, and summary of findings.
- **README.md:** Provides an overview of the project and instructions for reproducing the analysis.

## R Packages

This project was developed using R (version 4.6.1) and the following packages:

- tidyverse (version 2.0.0) – data cleaning, manipulation, and visualisation.
- here (version 1.0.2 ) – managing file paths to improve reproducibility.
- plotly (version 4.12.1) – creating interactive visualisations.

The R and package versions are documented to support the reproducibility of the analysis.
## Reproducing the Analysis

To reproduce this analysis, download the GitHub repository, open the project in RStudio, install the required R packages and render the Quarto document.

## Key Findings

Southampton FC scored more goals away than at home during the 2025/26 season, averaging 1.91 goals per away match compared to 1.65 goals per home match.