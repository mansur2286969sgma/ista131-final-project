# ISTA 131 FA26 16W Final Project: Video Game Sales

**Name:** Mansur Kazhekov  
**Section Leader:** TingTing Thompson  
**Date:** 2026-12-05

**Question:** Which video game publishers and genres sell the most, how has that changed over the years, and do games with higher critic scores sell more?

**Dataset:** [vgsales-12-4-2019-short.csv](https://raw.githubusercontent.com/SmilodonCub/DATA607/master/vgsales-12-4-2019-short.csv). Each row is one game on one platform (genre, publisher, critic score, sales in millions of units, release year). Only about a third of the rows have `Global_Sales`, so every chart states how many games it is based on.

## Files

- `final_project.ipynb`: full workflow (loading, cleaning, summary tables, 4 visualizations plus one data-coverage check, conclusions)
- `visuals.pdf`: the visualizations with captions

## How to run

1. Install the libraries: `pip install pandas numpy matplotlib seaborn jupyter`
2. Open `final_project.ipynb` in Jupyter and choose **Kernel > Restart & Run All**.

The notebook loads the data directly from the URL above, so no local files are needed (an internet connection is required).

## Main findings

- A small group of publishers dominates: the top 10 of 744 publishers account for about 56% of sales (Activision, Electronic Arts, EA Sports, and Ubisoft lead).
- Higher critic scores go with higher sales, but only moderately (Spearman correlation about 0.34).
- The drop in genre sales after 2011 is mostly explained by missing sales data for newer games, not by weaker sales.
