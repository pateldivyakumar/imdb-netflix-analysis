# Data Files

This directory contains the datasets used for the IMDb vs Netflix analysis. Due to GitHub's file size limitations, the actual data files are not included in this repository.

## How to Get the Data

### IMDb Dataset
1. **Visit**: [[IMDb Non-Commercial Datasets](https://datasets.imdbws.com/)](https://www.kaggle.com/datasets/ashirwadsangwan/imdb-dataset)
2. **Download these files** to `data/IMDb/`:
   - `title.basics.tsv.gz` → Extract to `title.basics.tsv`
   - `title.ratings.tsv.gz` → Extract to `title.ratings.tsv`
   - `title.principals.tsv.gz` → Extract to `title.principals.tsv`
   - `name.basics.tsv.gz` → Extract to `name.basics.tsv`
   - `title.akas.tsv.gz` → Extract to `title.akas.tsv`

### Netflix Dataset
1. **Source**: [Search for "Netflix Movies and TV Shows" dataset on Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows/data)
2. **Download**: `netflix_titles.csv`
3. **Place**: Save to `data/netflix/netflix_titles.csv`

## Expected Directory Structure

```
data/
├── IMDb/
│   ├── title.basics.tsv
│   ├── title.ratings.tsv
│   ├── title.principals.tsv
│   ├── name.basics.tsv
│   └── title.akas.tsv
└── netflix/
    └── netflix_titles.csv
```

## File Sizes (Approximate)
- `title.basics.tsv`: ~950 MB
- `title.ratings.tsv`: ~25 MB
- `title.principals.tsv`: ~4 GB
- `name.basics.tsv`: ~850 MB
- `title.akas.tsv`: ~2.5 GB
- `netflix_titles.csv`: ~3 MB

## Notes
- **Total size**: ~8.3 GB for all files
- **Minimum required**: For basic analysis, you only need `title.basics.tsv`, `title.ratings.tsv`, and `netflix_titles.csv`
- **Memory**: Large files are loaded in chunks to handle memory limitations
- **License**: IMDb data is for personal and non-commercial use only
