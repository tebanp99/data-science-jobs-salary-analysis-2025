# Data Science Jobs Salary Analysis (2025)

An exploratory data analysis of 944 2025 data-science job postings. The project examines salary patterns, employer size and revenue, in-demand technical skills, and relationships among numeric job-market attributes.

## Portfolio highlights

- Cleaned salary ranges, company size, revenue, locations, and skills.
- Found an average annual salary of **€131,779** and median salary of **€134,724** in the analyzed sample.
- Identified Python, machine learning, and SQL as the most frequently requested skills.
- Compared compensation across company-size bands and examined correlations with employer revenue and size.

## Repository layout

```text
data/       Original and cleaned datasets, plus dataset notes
notebooks/  Reproducible exploratory analysis
src/        Reusable feature-engineering utility
```

## Getting started

1. Create and activate a Python 3.10+ virtual environment.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open and run `notebooks/data_science_jobs_salary_analysis.ipynb` from the repository root. It uses the included dataset at `data/data_science_job_posts_2025.csv` and writes `data/cleaned_data_science_jobs.csv`.

## Data source and usage

The source dataset is [Data Science Job Postings with Salaries (2025)](https://www.kaggle.com/datasets/elahehgolrokh/data-science-job-postings-with-salaries-2025), published on Kaggle by Elaheh Golrokh. The dataset documentation states that it is a processed version of scraped data intended for educational and research use, with no commercial use. This repository retains that restriction: do not treat the data files as covered by the code license or use them commercially.

The source includes anonymized company identifiers. Results are descriptive of this dataset and should not be generalized to the whole labor market.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, and Jupyter Notebook.

## License

The repository code is available under the [MIT License](LICENSE). Dataset-specific terms are described above and in [`data/README.md`](data/README.md).
