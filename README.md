# IMDb vs Netflix Data Analysis

A comprehensive data analysis project comparing IMDb movie/TV show data with Netflix content, featuring genre analysis, rating distributions, and comparative visualizations.

## 🎯 Project Overview

This project analyzes and compares entertainment content from two major sources:
- **IMDb Database**: Movie and TV show ratings, genres, and metadata
- **Netflix Catalog**: Content types, genres, and release information

## 📊 Key Features

- **Genre Analysis**: Top 10 most popular genres on both platforms
- **Rating Distribution**: IMDb rating patterns and statistics
- **Content Type Comparison**: Movies vs TV Shows breakdown
- **Platform Comparison**: Side-by-side genre popularity analysis
- **Interactive Visualizations**: Clean, professional charts and plots

## 🗂️ Project Structure

```
imdb-netflix-analysis/
├── data/
│   ├── IMDb/
│   │   ├── title.basics.tsv       # IMDb title information
│   │   ├── title.ratings.tsv      # IMDb ratings data
│   │   ├── title.principals.tsv   # IMDb cast/crew data
│   │   └── name.basics.tsv        # IMDb name information
│   └── netflix/
│       └── netflix_titles.csv     # Netflix catalog data
├── notebooks/
│   └── analysis.ipynb             # Main analysis notebook
├── images/                        # Generated visualizations
├── requirements.txt               # Python dependencies
├── .gitignore                    # Git ignore rules
└── README.md                     # This file
```

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8 or higher
- Git

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/imdb-netflix-analysis.git
cd imdb-netflix-analysis
```

### 2. Create Virtual Environment
```bash
python -m venv .venv
```

### 3. Activate Virtual Environment
**Windows:**
```bash
.venv\Scripts\Activate.ps1
```
**macOS/Linux:**
```bash
source .venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

## 📈 Data Sources

### IMDb Dataset
- **Source**: [IMDb Non-Commercial Datasets](https://datasets.imdbws.com/)
- **Files Used**: 
  - `title.basics.tsv` - Basic title information
  - `title.ratings.tsv` - Rating information
  - `title.principals.tsv` - Cast and crew information
  - `name.basics.tsv` - Name information
- **License**: Available for personal and non-commercial use

### Netflix Dataset
- **Source**: Kaggle or similar data repositories
- **File**: `netflix_titles.csv`
- **Content**: Netflix catalog information including titles, genres, release dates

## 🚀 Usage

### Running the Analysis

1. **Start Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

2. **Open the analysis notebook**:
   Navigate to `notebooks/analysis.ipynb`

3. **Run all cells**:
   Execute cells in order to perform the complete analysis

### Key Analysis Steps

1. **Data Loading**: Import IMDb TSV files and Netflix CSV data
2. **Data Preprocessing**: Clean data, handle missing values, convert data types
3. **Genre Analysis**: Extract and analyze genre popularity
4. **Visualization**: Generate comparative charts and distributions
5. **Export Results**: Save visualizations to the `images/` folder

## 📋 Analysis Results

### Visualizations Generated
- **Top 10 IMDb Genres**: Horizontal bar chart
- **IMDb Rating Distribution**: Histogram with KDE curve
- **Netflix Content Types**: Movies vs TV Shows pie chart
- **Top 10 Netflix Genres**: Horizontal bar chart
- **Platform Comparison**: Side-by-side genre comparison

### Key Insights
- Genre popularity differences between platforms
- Rating distribution patterns on IMDb
- Content type preferences (Movies vs TV Shows)
- Platform-specific content strategies

## 🔧 Memory Optimization

The project includes memory-efficient data loading:
- **Chunked loading** for large files (>1GB)
- **Selective loading** of essential columns
- **Memory monitoring** and progress tracking

For systems with limited RAM, the notebook automatically:
- Loads data in manageable chunks
- Limits dataset size to prevent crashes
- Provides progress feedback during loading

## 📊 Dependencies

```
pandas>=1.5.0          # Data manipulation and analysis
numpy>=1.24.0          # Numerical computing
matplotlib>=3.6.0      # Basic plotting
seaborn>=0.12.0        # Statistical visualizations
jupyter>=1.0.0         # Notebook environment
wordcloud>=1.9.0       # Word cloud generation (optional)
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## ⚠️ Data Usage Notes

- **IMDb Data**: For personal and non-commercial use only
- **Netflix Data**: Check original data source licensing
- **Respect Terms**: Always comply with data source terms of service

## 🐛 Troubleshooting

### Common Issues

**Memory Errors:**
- Reduce chunk size in data loading functions
- Close other applications to free up RAM
- Use the provided memory-efficient loading options

**File Not Found:**
- Ensure data files are in the correct directories
- Check file paths in the notebook
- Verify data files were downloaded completely

**Package Installation:**
- Update pip: `pip install --upgrade pip`
- Use virtual environment to avoid conflicts
- Check Python version compatibility

## 📧 Contact

- **Author**: Divyakumar
- **Email**: pateldivyakumar889@gmail.com
- **Project Link**: [https://github.com/yourusername/imdb-netflix-analysis](https://github.com/yourusername/imdb-netflix-analysis)


## 🙏 Acknowledgments

- IMDb for providing open datasets
- Netflix data contributors
- Python data science community
- Matplotlib and Seaborn developers

---

⭐ **Star this repository if you find it helpful!**