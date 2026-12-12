# IMDb ratings across Netflix movies and shows

I wanted to see how the ratings for movies and TV shows compared once I separated the score a title received from the number of people who rated it. In this sample, shows scored higher on average and movies drew more votes.

[View the analysis and charts](Netflix-IMBD%20Scores.ipynb)

| Average per entry | Movies | TV shows |
| --- | ---: | ---: |
| IMDb score | 6.27 | 7.02 |
| IMDb votes | 26,578 | 17,486 |
| Runtime in minutes | 101.5 | 38.6 |

The notebook covers **5,283 entries** with 5,237 distinct title strings. I’d start with the overlapping score distributions in question 15, then look at the log-scale vote counts in question 21. A few titles have far more votes than the rest.

IMDb votes measure participation on IMDb. The data doesn’t include Netflix viewing hours. I’d also treat the certification charts as exploratory because 2,285 entries were missing a certification and the notebook filled gaps using the preceding row.

## Reproduce the analysis locally

The saved charts are visible on GitHub. To rerun the notebook, use Python 3.11 and the original Kaggle dataset, `netflix-imdb-scores` (dataset ID `4101777`, version ID `7113152`).

```bash
python3.11 -m venv .venv
. .venv/bin/activate
python -m pip install jupyterlab "pandas>=2,<3" matplotlib "seaborn>=0.12"
jupyter lab "Netflix-IMBD Scores.ipynb"
```

1. Check that [Netflix TV Shows and Movies.csv](Netflix%20TV%20Shows%20and%20Movies.csv) contains data. If it’s empty, place the original CSV beside the notebook under that filename.
2. Replace the Kaggle path in the first `pd.read_csv` call with `"Netflix TV Shows and Movies.csv"`.
3. In question 4, use `sort_values(by="imdb_score", ascending=False)` to match the lowercase column name.

For counts by release year, use question 14. The chart in question 10 mixes row indices with year labels. To compare formats by year directly, run this in a new cell.

```python
df.groupby(["release_year", "type"]).size().unstack(fill_value=0).plot(
    ylabel="Titles", xlabel="Release year"
)
```
