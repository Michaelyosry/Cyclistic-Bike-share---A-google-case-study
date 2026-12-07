# Cyclistic Bike-Share: A Google Data Analytics Case Study

**Original Kaggle project:** https://www.kaggle.com/code/michaelyosry/cyclistic-bike-share-a-google-case-study

## Project overview

This project analyzes Cyclistic bike-share trip data to understand how **annual members** and **casual riders** use the service differently.

The business task in the original notebook is to help the marketing team identify trends that could support strategies for converting casual riders into annual members.

## Dataset

- **Period covered:** April 2020 to March 2021 (12 months).
- **Dataset provider stated in the notebook:** Motivate International Inc.
- The original notebook loads the monthly CSV files from the Kaggle input directory named `cyclistic`.

The dataset files are not included in this repository. Please obtain them from the original authorized source and follow the applicable data-use terms.

## Tools and libraries

- R
- `tidyverse`
- `ggplot2`
- `lubridate`
- `dplyr`

## Analysis workflow

The notebook follows the original project structure:

1. **Introduction and business task** — define the Cyclistic context and the question being investigated.
2. **Prepare phase** — load the monthly trip-data files and combine them into one dataset.
3. **Cleaning phase** — inspect the data, remove rows with missing values, create date-related fields and ride length, and exclude the records described in the notebook.
4. **Analysis phase** — compare ride counts and average ride duration by rider type and weekday; calculate and visualize average ride duration by season.
5. **Findings** — present the original conclusions about casual riders and annual members.
6. **Recommendations** — present the original marketing recommendations.

## Original findings

The notebook reports that:

- Casual riders tend to use the service more in the summer months, on weekends, and for longer durations than annual members.
- Annual members tend to use the service more uniformly throughout the week and for shorter durations, likely for commuting.

## Original recommendations

The notebook recommends:

- Introducing summer-specific plans or promotions for casual riders.
- Making single rides more expensive for casual riders and/or lowering annual membership rates.
- Targeting marketing campaigns to casual riders during the winter months.

## Repository contents

```text
cyclistic-bike-share-case-study/
├── README.md
├── notebooks/
│   └── cyclistic-bike-share-a-google-case-study.ipynb
└── data/
    └── README.md
```

## How to run

The notebook currently uses Kaggle input paths such as `/kaggle/input/cyclistic/...`. To run it on Kaggle, attach the relevant dataset to the notebook with the expected input directory. If running outside Kaggle, update only the file paths to match your local dataset location; the analysis code itself has been preserved in this repository copy.

## Preservation note

The notebook in this repository is the original uploaded Kaggle notebook. Its code, analysis steps, findings, and recommendations have not been edited as part of this GitHub transfer preparation.
