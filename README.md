# Amazon Prime Video — Content & Business Analytics

**Exploratory Data Analysis | Python | Business Intelligence | Content Strategy**

## Project Overview

This project explores an Amazon Prime Video content dataset using exploratory data analysis (EDA) to identify catalogue trends, genre performance, content quality, popularity and relationships between talent and content performance.

The objective is to translate raw entertainment data into meaningful insights that can support data-driven content strategy.

## Business Objectives

- Analyze content distribution and historical growth.
- Evaluate content quality using IMDb ratings.
- Examine the relationship between popularity and ratings.
- Identify prominent genres, actors and directors.
- Discover highly rated content with limited visibility.
- Develop a content segmentation framework.

## Tools & Technologies

| Category | Technologies |
| --- | --- |
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn, Plotly |
| Development Environment | Jupyter Notebook, Google Colab |
| Version Control | GitHub |

## Project Structure

```text
amazon-prime-analysis/
├── Notebook/       # Exploratory analysis notebook
├── data/
│   └── raw/        # Original dataset
├── reports/        # Analytical reports
├── .gitignore
└── README.md
```

## Dataset and Reproducibility

The saved notebook starts with **9,871 title records and 15 columns** and identifies three duplicate rows before preprocessing. Drama and comedy have 4,762 and 2,987 genre assignments respectively in the saved output; a title can belong to multiple genres.

Open the notebook in Jupyter or Colab and run the cells in order. It reads the two CSV files directly from this repository. Install pandas, NumPy, Matplotlib, Seaborn and Plotly if needed. Saved outputs were inspected; the notebook was not rerun during documentation review.

## Analytical Methodology

1. Data loading and initial exploration
2. Data quality assessment and preprocessing
3. Content distribution and trend analysis
4. Genre and talent analysis
5. IMDb rating and popularity analysis
6. Relationship and correlation analysis
7. Content performance segmentation
8. Business insights and recommendations

## Key Findings

| Analysis Area | Observation |
| --- | --- |
| Content Growth | Content volume increased over the period analyzed. |
| Genre Distribution | Drama and Comedy were prominent genres in the dataset. |
| Content Quality | Ratings remained relatively stable despite content growth. |
| Popularity | Popularity and IMDb ratings exhibited a weak relationship. |
| Talent Performance | Frequent appearances by actors or directors did not necessarily correspond to higher ratings. |
| Discovery Opportunities | Some highly rated titles had relatively low popularity. |

## Content Performance Segmentation

The notebook uses IMDb score and vote count as a popularity proxy. High rating means a score above 7; high popularity means more than 10,000 votes. Values at or below either threshold are classified as low for that dimension.

| Segment | Rating | Popularity | Potential Strategy |
| --- | --- | --- | --- |
| Premium | High | High | Maintain visibility and engagement |
| Hidden Gems | High | Low | Improve discovery and recommendations |
| Overhyped | Low | High | Investigate audience expectations |
| Low Impact | Low | Low | Review promotional priorities |

## Business Recommendations

- Improve the discoverability of highly rated, low-popularity content.
- Evaluate content performance using multiple indicators rather than popularity alone.
- Use genre-level insights to inform content planning.
- Assess talent performance alongside content quality and audience engagement.
- Apply content segmentation to support targeted promotional strategies.

## Limitations

- Findings are specific to the dataset analyzed.
- IMDb ratings represent an external indicator of audience reception.
- Popularity does not necessarily represent revenue or profitability.
- Observed correlations do not establish causation.
- Missing IMDb and TMDB scores are filled with their means; missing IMDb votes are replaced with zero. These choices can affect distributions and segment assignments.
- The saved notebook shows pandas chained-assignment warnings; newer pandas versions may require maintenance.

## View the Complete Analysis

[Open the analysis notebook on GitHub](Notebook/amazon_prime_eda_project.ipynb) · [View via NBViewer](https://nbviewer.org/github/SumittRajputt/amazon-prime-analysis/blob/main/Notebook/amazon_prime_eda_project.ipynb)

[Read the final analysis report](reports/final_report.md)

[Explore the project repository](https://github.com/SumittRajputt/amazon-prime-analysis)

## Skills Demonstrated

- Exploratory Data Analysis
- Python Programming
- Data Preprocessing
- Statistical Analysis
- Data Visualization
- Business Analytics
- Content Segmentation
- Analytical Storytelling

## Author

**Sumit Kumar**

[GitHub Profile](https://github.com/SumittRajputt)

---

*Transforming raw data into actionable business insights.*
