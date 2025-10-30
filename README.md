This research analyzes the realtionship of:

- Emissions produced by Fires
- Land Change as a result of Fires
- Monthly Temperature (from 187 countries)

-It is part of Dissertation for Masters in AI and Data Science-

Title: Forecasting Monthly Temperature from Fire induced Emissions and Land Change using Regression Machine Learning Models

Abstract: 
" Climate change remains a persistent and pervasive ongoing global issue that affects 
livelihood, economy, ecosystems, and other crucial spheres. Lengthening the need for 
research on the subject that provides quantitative and qualitative analysis focusing on its 
causes, implications, and other aspects. This paper aims to study the relationship between 
emissions and land change caused by fires to monthly temperature variation by making use 
of a dataset that consists of 187 countries, containing records of different pollutants and land 
areas that are affected by fires between 2002 and 2023.  The study employs multiple 
regression-based machine learning models, including XGBoost, Random Forest, Support 
Vector Regression, bagged XGBoost, and stacking of the first two models. Results showed 
that fire emissions and land area changes were not sufficient to capture the complexities of 
monthly temperature variations, and therefore, more climate and atmospheric variables are 
required to increase prediction accuracy. The stacking of RF and XGBoost was the superior 
model in terms of performance, with R² = 0.45, MSE = 53.8, and MAE = 5.2, followed by 
XGBoost's R² = 0.44, MSE = 55.1, and MAE = 5.4, which was also the most efficient with 
low run-time and moderate computational power demands. Findings highlight the strengths 
of ensemble learning in climate forecasting while underlining the complex factors behind 
temperature variation. "


Key Files include:

Preprocessing and Exploratory Data Analysis: "preprocessing_and_eda.ipynb"
Most Efficient Model: "xgboost_model.ipynb"
Results Visualization: "results.ipynb"

NOTE: Datasets were removed as the push on remote would not work due to size
