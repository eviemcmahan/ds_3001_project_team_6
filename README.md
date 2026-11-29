# DS 3001 Semester Project

## Project information

- **Project title:** Predicting Division I Men's Basketball Transfer Portal Starters
- **Team members:** Aurea McIntosh, Zoe Edelblum, Evie McMahan
- **Repository URL:** https://github.com/eviemcmahan/ds_3001_project_team_6

## Project summary

**Question:** Which performance statistics from a Division I men's basketball transfer's prior school best predict whether he starts more than half of his games at his new school, and do they predict it more accurately than ESPN's preseason transfer rankings?

**Data:** We downloaded the files utilized for our main dataset as a zip file from the College Basketball Data API website using CLI on September 20th. We then converted these files from JSON to CSV files to make it simpler to look through the data. We combined player season statistics for the 2019-20 through 2025-26 seasons into a dataset and ESPN's preseason transfer rankings for the 2021-22 through 2025-26 classes into another dataset. Each observation is one Division I transfer (2021 to 2026 seasons) who played at least 5 games at his new school.

**Approach:** We build the transfer dataset, create per-game prior-season features, select features with a lasso and bootstrap stability selection, and compare k-nearest neighbors, lasso logistic regression, and a random forest using grouped, stratified cross-validation. We held out the 2026 season as the test set.

## Repository structure

```text
.
├── README.md
├── notebook.ipynb
├── final_report.docx
└── data/
    ├── README.md
    ├── espn_preseason_rankings.csv
    └── player_stats_2020.csv ... player_stats_2026.csv
```

- `notebook.ipynb` is the primary notebook. It runs from beginning to end
  and reproduces the results reported in `final_report.docx`.
- `final_report.docx` is the project report.
- `data/` contains all of the data needed to reproduce the analysis. See
  `data/README.md` for the original sources and how the files were collected.

## How to run the notebook

1. Clone this repository and open the project folder.
2. Restart the kernel and run every cell from beginning to end.

**Please be patient!! The notebook takes a while to load and run.** The slowest steps are the random forest grid search and the lasso bootstrap resampling. Running all takes around 15 minutes or more. Becuase the random steps use a fixed seed, all full runs will give you the same results.
