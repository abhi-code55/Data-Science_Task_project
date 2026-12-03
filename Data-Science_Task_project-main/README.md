# Netflix Exploratory Data Analysis

This repository contains a small exploratory data analysis (EDA) notebook for a Netflix-style dataset.

## Files
- `exploratory_Data_analysis.ipynb` — Jupyter/Colab notebook that performs data inspection and visualization on the dataset.
- `Netflix_Dataset_CSV.csv` — CSV file with the dataset used by the notebook (not included in the repository if missing; add it to run the notebook locally).

## Project overview
The notebook loads a dataset of shows (movies and TV shows) and performs basic EDA: data shape, missing values, descriptive statistics, and visualizations using pandas, matplotlib and seaborn.

## Requirements
- Python 3.8+
- pandas
- numpy
- matplotlib
- seaborn
- jupyterlab or notebook (if running locally)

You can install the Python dependencies with:

pip install pandas numpy matplotlib seaborn

## How to run
Option 1 — Google Colab (recommended):
- Open the notebook in Colab to run it without installing dependencies.
- Colab link (notebook in this repo):
https://colab.research.google.com/github/abhishekCode7266/Synnet_technologies_Task/blob/main/exploratory_Data_analysis.ipynb

Option 2 — Locally:
1. Place `Netflix_Dataset_CSV.csv` in the same folder as the notebook (or update the path inside the notebook).
2. Install the requirements (see above).
3. Start Jupyter and open `exploratory_Data_analysis.ipynb`:

jupyter lab

or

jupyter notebook

## Notes
- The notebook expects the dataset path `/content/Netflix_Dataset_CSV.csv` when run in Google Colab. If you run locally, change the path to `Netflix_Dataset_CSV.csv` or place the CSV at the same path.
- The dataset used in the notebook contains columns such as `show_id`, `type`, `title`, `genre`, `country`, `release_year`, `rating`, `duration` and `date_added`.

## Contact
For questions, open an issue in this repository or contact the repository owner.
