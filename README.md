# E-Commerce & Gaming Analytics Pipeline

An end-to-end data science project that uses Amazon product reviews, Steam user interactions, and video game sales data to analyze customer engagement patterns, build predictive machine learning models, and explore the factors associated with product success.

## Project Overview

This project develops an end-to-end data science pipeline using real-world e-commerce and gaming datasets. It includes:

- Data quality assessment
- Data preprocessing
- Exploratory data analysis (EDA)
- Feature engineering
- Predictive modeling
- Model evaluation
- Customer and product segmentation using K-Means clustering

The objective is to turn raw data into insights and to show how machine learning can identify factors associated with product success and user engagement.

The project was adapted from a general e-commerce recommendation framework to focus on predictive analytics in the gaming industry. It analyzes Steam user engagement data, Amazon review information, and global video game sales data to investigate which signals are associated with ratings and commercial performance.

## Datasets

The raw and cleaned data are not included in this repository because of their size. Download the raw files from these sources (please check each page for its license):

## Datasets

The raw and cleaned data are not included in this repository because of their size. Download the raw files from these sources (please check each page for its license).

| Dataset | Source |
|---|---|
| Amazon Product Reviews | [Kaggle Dataset](https://www.kaggle.com/datasets/yasserh/amazon-product-reviews-dataset) |
| Game Recommendations on Steam (41 million+ reviews) | [Kaggle Dataset](https://www.kaggle.com/datasets/antonkozyriev/game-recommendations-on-steam) |
| Video Games Sales 2019 (~56,000 records) | [Kaggle Dataset](https://www.kaggle.com/datasets/ashaheedq/video-games-sales-2019) |

## Notebooks and How to Run Them

1. **`[preprocessing notebook file name].ipynb`**
   - Loads the raw files.
   - Assesses data quality.
   - Handles missing values.
   - Saves cleaned Parquet files.
   - Processes the Steam dataset (about 41 million rows) in chunks.

2. **`EDA_and_Predictive_Modeling_p.ipynb`**
   - Performs exploratory data analysis.
   - Builds regression and classification models.
   - Applies K-Means clustering.
   - Evaluates model performance.

Run the notebooks in this order using Google Colab.

Copy the cleaned files to a Google Drive folder and set `DATA_DIR` in the modeling notebook to that folder.

For memory efficiency, the modeling notebook uses a random 5% sample (about 2 million rows) of the Steam reviews.

## Models

The project explores the following machine learning algorithms:

- Ridge Regression
- Lasso Regression
- Elastic Net
- Random Forest
- Gradient Boosting
- Logistic Regression
- K-Means Clustering

## Project Workflow

1. Data quality assessment and preprocessing
2. Exploratory data analysis (EDA)
3. Feature engineering and model pipelines
4. Model evaluation using train/test splits grouped by game or product, compared against baselines
5. Clustering and segmentation

## Results

- **Global Sales:** Moderately predictable on a log scale. Random Forest and Ridge reach an R² of approximately 0.45 on held-out games, compared with approximately 0 for a mean baseline.
- **Steam Ratings:** Only modestly predictable. The best models reach an R² of roughly 0.10–0.16 (grouped 5-fold mean of about 0.10). Splitting by game matters because a random row split places the same games in both training and test sets, resulting in much higher scores.
- **Amazon Ratings:** Product metadata alone does not predict ratings well.
- **Steam Rating Classification:** Performance is close to the baseline, with a macro F1 score of approximately 0.31 versus 0.30.
- **Clustering:** The clusters are descriptive. Steam clusters mainly reflect game popularity and platform support, while Global Sales clusters distinguish low-selling games, Western bestsellers, and Japan-focused titles.

## Limitations and Next Steps

- The modeling notebook uses a 5% sample of the Steam reviews.
- Clusters are descriptive and have not been validated as distinct market segments.
- Linking the sales data to Steam by game title is a possible extension, although the current match rate is low.
- Future work could incorporate review text (for example, TF-IDF features) into the Amazon prediction models.
  
## Author
Yande Ndiaye
