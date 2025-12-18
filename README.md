# Car Market Segmentation & Data Warehouse Project

## Overview
This project demonstrates an end-to-end data engineering and data science pipeline designed to analyze the US car market. The system encompasses data extraction, transformation, and loading (ETL) using Pentaho, data warehousing with a Star Schema design, and advanced machine learning modeling to uncover market insights and predict pricing trends.

The project analyzes a dataset of approximately **900,000 car records**, exploring features such as Price, Mileage, Engine Size, Car Age, Make, Model, and State.

## Project Structure

The repository is organized into the following key modules:

*   **`all process/`**: Contains the ETL pipeline scripts managed by **Pentaho Data Integration (Kettle)**.
    *   Includes `.kjb` jobs and `.ktr` transformations for data extraction and cleaning.
*   **`K-means/`**: Unsupervised learning analysis using K-Means Clustering.
    *   Segments the market into 4 distinct clusters (e.g., Economy/High-Mileage, Premium/Low-Mileage).
    *   Includes detailed reports and visualizations (3D plots, state buying patterns).
*   **`Linear regression/`**: Predictive modeling for car prices.
    *   Analyzes the correlation between features (like mileage and engine size) and price.
    *   Includes error analysis and model performance metrics.
*   **`PCA_Complete_Analysis/` & `PCA SECOND/`**: Principal Component Analysis.
    *   Used for dimensionality reduction and understanding variance in the dataset.
*   **`Random forest/`**: Ensemble learning methods for robust prediction/classification.
*   **`Logistic regression/`**: Classification analysis (likely for categorical target variables).
*   **`ER Diagram(Star Schema-uscar).png`**: The architectural blueprint of the Data Warehouse.

## Key Features & Insights

### 1. Data Warehousing
*   **Star Schema**: Designed to optimize query performance for analytics, separating facts (sales data) from dimensions (vehicle attributes, location, time).
*   **ETL Pipeline**: Automated workflows to ingest raw data and prepare it for analysis.

### 2. Market Segmentation (K-Means)
*   Identified **4 distinct market segments**.
*   **Cluster 1 (Dominant)**: ~36.6% of market, represeting the standard market segment.
*   **Premium Segment**: High price (~$52k avg), larger engines, lower age.
*   **Economy Segment**: Lower price (~$11k avg), higher mileage.
*   **Geographic Insights**: Detailed analysis of state-level preferences (e.g., Top State: NC, Top Make: Ford).

### 3. Price Prediction
*   **Linear Regression**: Quantifies the negative impact of mileage and age on price, and the positive correlation with engine size.

## Technologies Used
*   **Data Engineering**: Pentaho Data Integration (Kettle)
*   **Data Science/ML**: Python, Scikit-Learn, Pandas, NumPy
*   **Visualization**: Matplotlib, Seaborn
*   **Database**: SQL (Star Schema design)

## Getting Started
1.  **Data**: Access the dataset via the link in `Dataset LInk.txt`.
2.  **ETL**: Open `.kjb` and `.ktr` files in Pentaho Data Integration to view or run the pipeline.
3.  **Analysis**: Jupyter Notebooks (`.ipynb`) in each algorithm folder can be executed to reproduce the analysis and visualizations.

## Visualizations
The project generates comprehensive visualizations including:
*   Correlation Heatmaps
*   3D Cluster Plots
*   Feature Distribution Charts
*   State-wise Buying Pattern Maps
