# Project data

All data needed to reproduce the analysis is committed in this directory.

# Sources

## Player statistics (`player_stats_2020.csv` to `player_stats_2026.csv`)

- **Original provider:** College Basketball Data API, https://api.collegebasketballdata.com/
- **Date and method of access:** We downloaded the files as a zip file using CLI on September 20th. We then converted these files from JSON to CSV files to make it simpler to look through the data.
- **Files used:** One file per season, where the season is the year it ends (for example, `player_stats_2026.csv` is the 2025-26 season). Each row is one player's statistics for one team in one season, with columns such as `athleteId`, `teamId`, `team`, `conference`, `position`, points, minutes, assists, rebounds, and games started.
- **How they are used:** `player_stats_2020.csv` is only used to supply the prior-season statistics for players who transferred before the 2021 season. The notebook combines all seven files, identifies transfers by comparing each player's team across consecutive seasons, and keeps transfers whose new school lists a conference (our definition of Division I).
- **Recreating the analytic data:** Download the files as a zip file using CLI from the website, then convert the files from JSON to CSV to make it simpler to look through the data. Add the files with the corresponding name above, using the correct season year, to your 'data' folder.

## ESPN preseason transfer rankings (`espn_preseason_rankings.csv`)

Rankings were entered manually from ESPN's yearly preseason transfer ranking articles, one per class:

- **Original provider:** ESPN
    - 2021-22: https://www.espn.com/mens-college-basketball/insider/story/_/id/30820857/college-basketball-transfer-rankings-2021-22
    - 2022-23: https://www.espn.com/mens-college-basketball/insider/story/_/id/32884345/college-basketball-transfer-rankings-2022-23-season
    - 2023-24: https://www.espn.com/mens-college-basketball/insider/story/_/id/35426192/men-college-basketball-transfer-rankings-2023-24-season
    - 2024-25: https://www.espn.com/mens-college-basketball/insider/story/_/id/39762970/mens-college-basketball-transfer-rankings-2024-25-season
    - 2025-26: https://www.espn.com/mens-college-basketball/story/_/id/44394258/mens-college-basketball-transfer-portal-player-rankings-2025-26
    - 2026-27: https://www.espn.com/mens-college-basketball/story/_/id/48424179/mens-college-basketball-transfer-portal-player-rankings-commitments-2026
- **Date and method of access:** We entered manually from each article on October 26th, 2026.
- **Files used:** `espn_preseason_rankings.csv`, with one row per ranked player. The 2026-27 class is in the file but is not used, because those players have not played their entire first season at their new schools yet (season is in progress).
- **How they are used:** The notebook cleans the player names and matches each ranked player to his transfer row, which adds the `espn_preseason_rank` column.
- **Recreating the analytic data:** Click the link of each ESPN article and log in using your ESPN account (the articles are behind a paywall).  Manually copy all of the rankings data into a csv file with the following column headings: `season`, `year`, `espn_preseason_rank`, `player`, `player_key`, `espn_player_id`, `height_in`, `position`, `class_prev_season`, `prev_school`, and `new_school`. `season` is the class (for example, 2021-22) and `year` is the year that season ends (2022). `player_key` is the player's name in lowercase, and `espn_player_id` is the player's ESPN ID, which you can find by clicking each player's hyperlink. Add the file with the corresponding name above to your 'data' folder.
