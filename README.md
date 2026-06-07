# IPL Data Analysis (2008–2024)

[![GitHub](https://img.shields.io/badge/GitHub-Jamesranglong-black?logo=github)](https://github.com/Jamesranglong)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jameshalam-blue?logo=linkedin)](https://www.linkedin.com/in/jameshalam/)

An end-to-end data analysis project on IPL cricket data using Python.

## Tools Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
- Source: [IPL Complete Dataset (2008–2024) on Kaggle](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)
- matches.csv — 1095 matches, 20 columns
- deliveries.csv — 260920 deliveries, 17 columns

> Note: Data files are not included in this repository due to size. Please download them from the Kaggle link above and place them inside a `data/` folder in the project root.

## Project Structure
```
ipl-data-analysis/
│
├── data/
│   ├── matches.csv
│   ├── deliveries.csv
│   ├── matches_cleaned.csv
│   └── deliveries_cleaned.csv
│
├── ipl_analysis.ipynb
└── README.md
```

## What I Did
1. Loaded and explored both datasets
2. Cleaned the data — fixed date formats, standardized team names, city and venue names, handled missing values
3. Performed EDA to answer 11 questions about IPL teams, players and match trends
4. Exported cleaned CSVs for further analysis in Power BI or Tableau

## EDA Questions Answered
1. How many matches were played each season?
2. Which team has won the most matches?
3. Does winning the toss help win the match?
4. Who are the top 10 Player of the Match winners?
5. Which venues hosted the most matches?
6. Who are the top 10 run scorers in IPL history?
7. Who are the top 10 wicket takers in IPL history?
8. Has IPL become more high scoring over the seasons?
9. Which batsmen have the best strike rate? (min 500 balls faced)
10. Which bowlers have the best economy rate? (min 200 balls bowled)
11. Does batting first or chasing give a better chance of winning?

## Key Insights
- Mumbai Indians are the most successful IPL team with 144 wins
- Virat Kohli is the all time leading run scorer with 8014 runs
- Yuzvendra Chahal is the all time leading wicket taker with 213 wickets
- Winning the toss has minimal impact — almost a 50/50 split
- IPL has become more high scoring — average score rose from 154 in 2008 to 182 in 2024
- Chasing teams win slightly more often (52.6%) than batting first teams
