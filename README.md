# Building Product Recommendation Systems Using Real-World Retail and Gaming Data

#E-Commerce & Gaming Analytics Pipeline

An end-to-end data science project that uses Amazon product reviews, Steam user interactions, and video game sales data to analyze customer engagement patterns, build predictive machine learning models, and explore the factors associated with product success.

##Project Overview
This project develops an end-to-end data science pipeline using real-world e-commerce and gaming datasets. It includes data quality assessment, data preprocessing, exploratory data analysis (EDA), feature engineering, predictive modeling, and model evaluation.
The objective is to turn raw data into insights and to show how machine learning can identify factors associated with product success and user engagement.
The project was adapted from a general e-commerce recommendation framework to focus on predictive analytics in the gaming industry. It analyzes Steam user engagement data, Amazon review information, and global video game sales data to investigate which signals are associated with ratings and commercial performance.

#Datasets
The raw and cleaned data are not included in this repository because of their size. Download the raw files from these sources (please check each page for its license):
Dataset	Source
Amazon product reviews	Amazon Product Reviews Dataset (Kaggle): https://www.kaggle.com/datasets/yasserh/amazon-product-reviews-dataset
Game Recommendations on Steam (41 million+ reviews)	https://www.kaggle.com/datasets/antonkozyriev/game-recommendations-on-steam
Video Games Sales 2019 (~56,000 records)	https://www.kaggle.com/datasets/ashaheedq/video-games-sales-2019

##Notebooks and how to run them
1. preprocessing notebook file.ipynb: loads the raw files, assesses data quality, handles missing values, and saves cleaned Parquet files. The Steam file (about 41 million rows) is processed in chunks.
2. EDA_and_Predictive_Modeling_p.ipynb: exploratory analysis, regression and classification models, and K-Means clustering.

Run them in this order in Google Colab. Copy the cleaned files to a Google Drive folder and set DATA_DIR in the modeling notebook to that folder. For memory reasons, the modeling notebook uses a random 5% sample (about 2 million rows) of the Steam reviews.

##Models
Ridge, Lasso, Elastic Net, Random Forest, Gradient Boosting, and Logistic Regression, plus K-Means clustering.

##Project Workflow

1. Data quality assessment and preprocessing
2. Exploratory data analysis
3. Feature engineering and model pipelines
4. Evaluation with train/test splits grouped by game or product, compared against baselines
5. Clustering

##Results
Global Sales (log scale) is moderately predictable. Random Forest and Ridge reach R² of about 0.45 on held-out games, against about 0 for a mean baseline.
Steam ratings are only modestly predictable. The best models reach R² of roughly 0.1 to 0.16 (grouped 5-fold mean about 0.10). Splitting by game matters: a random row split put the same games in both training and test sets and gave much higher scores, so the final analysis splits by game.
Amazon ratings are not well predicted from product metadata, and classifying Steam rating categories is close to the baseline (macro F1 about 0.31 against 0.30).
Clusters are descriptive. Steam clusters mainly reflect game popularity and platform support, and the Global Sales clusters separate low sellers, Western bestsellers, and Japan-focused titles.

##Limitations and next steps
The modeling notebook uses a 5% sample of the Steam reviews.
Clusters are descriptive and are not validated segments.
Linking the sales data to Steam by game title is a possible extension, but the match rate is low.
Next steps: add the review text (for example, TF-IDF features) to the Amazon models.

## Author
Yande Ndiaye
