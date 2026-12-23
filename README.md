# Netflix Content Analysis

Exploratory analysis of a Netflix titles **practice dataset** (500 rows, 12 columns) using Python, with an Excel dashboard.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter, Excel

## Project structure
```
data/        raw and cleaned CSV
notebooks/   Netflix_Project.ipynb
dashboard/   Netflix_Analytics_Dashboard.xlsx
```

## What the analysis covers
- Data cleaning: duplicate check and missing values
- Movies vs TV Shows
- Country, genre and rating distribution
- Release year trends

## Key findings
- 330 Movies (66%) and 170 TV Shows (34%)
- Top country: Nigeria (47 titles)
- Top genre: Anime Series (43 titles)
- Most common rating: PG-13

These findings describe the practice dataset only, not the real Netflix catalogue.

## How to run
```
pip install -r requirements.txt
cd notebooks
jupyter notebook Netflix_Project.ipynb
```
