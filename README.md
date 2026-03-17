# Data Science & Machine Learning Portfolio

Welcome to my Data Science portfolio repository. This collection contains a series of data science projects demonstrating end-to-end analytical pipelines—from data ingestion and cleaning to complex machine learning modeling and object-oriented software design.

These projects showcase my ability to solve diverse problems using Network Analysis, Natural Language Processing (NLP), Supervised Learning, and Unsupervised Learning.

## Tech Stack & Key Libraries
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (AdaBoost, K-Means, LDA), FactorAnalyzer
* **Network Analysis:** NetworkX
* **NLP:** NLTK, TextBlob
* **Visualization:** Matplotlib, Seaborn, SciPy (Gaussian Smoothing)

---

## Project Overview

### Lab 03: Global Migration Network Analysis
**Domain:** Graph Theory & Network Analysis
* **Objective:** Analyzed international migration flows by constructing temporal directed graphs.
* **Key Achievements:** * Calculated **PageRank** to identify persistent structural destination hubs.
  * Computed **Betweenness Centrality** to pinpoint critical corridor countries bridging different regions.
  * Measured network centralization trends over time.
* **Engineering Highlight:** Refactored the core logic into an Object-Oriented (OOP) architecture with a highly optimized, single-pass calculation engine utilizing lazy evaluation and caching.

### Lab 04: NLP & Speech Analysis
**Domain:** Natural Language Processing (NLP)
* **Objective:** Conducted a comprehensive text analysis of Steve Jobs' Stanford Commencement Speech.
* **Key Achievements:**
  * Automated text downloading and tokenization (handling SSL contexts for robust web scraping).
  * Performed **Sentiment and Subjectivity Analysis**, applying Gaussian filtering (1D) to extract macro-level emotional trends and filter out noise.
  * Applied **Latent Dirichlet Allocation (LDA)** and Document-Term Matrices (CountVectorizer) to extract underlying themes/topics dynamically.
* **Engineering Highlight:** Strictly decoupled the architecture into three specialized classes (`Reader`, `Analyzer`, and `Visualizer`) to enforce the Separation of Concerns principle.

### Lab 05: Renewable Energy Prediction (Supervised Learning)
**Domain:** Regression Modeling & Predictive Analytics
* **Objective:** Predicted the renewable electricity output percentage of various countries using World Bank macroeconomic data.
* **Key Achievements:**
  * Conducted extensive data preprocessing: pivot transformations, missing value imputation, and automated removal of highly multicollinear features (Pearson correlation > 0.9).
  * Trained and evaluated an **AdaBoost Regressor**, achieving robust predictive performance evaluated via R-squared, RMSE, and MAE.
  * Extracted and interpreted feature importances to drive business/economic insights.

### Lab 06: Macroeconomic Structural Patterns (Unsupervised Learning)
**Domain:** Dimensionality Reduction & Clustering
* **Objective:** Uncovered hidden structural patterns and development paths of nations over decades.
* **Key Achievements:**
  * Applied **Factor Analysis** to reduce dozens of correlated global indicators into core latent dimensions (e.g., Demographic/Economic Development, Climate).
  * Utilized **K-Means Clustering** on factor scores to segment countries into distinct structural profiles.
  * Built a transition matrix to track cluster evolution over time, successfully identifying countries that underwent significant macroeconomic structural shifts.

## Software Engineering Principles Applied
Across all projects in this repository, I prioritize writing production-ready code. Key practices include:
1. **Object-Oriented Programming (OOP):** Encapsulating logic into modular, reusable classes.
2. **Robustness:** Graceful error handling and dynamic data loading directly from URLs (bypassing local file dependencies).
3. **Performance Optimization:** Replacing inefficient iteration methods (e.g., using `itertuples` instead of `iterrows`) and consolidating redundant loops.
4. **Data Storytelling:** Translating raw math and model outputs into clear, business-facing visual insights and discussions.

## Environment Configuration
Each lab is contained within its own Jupyter Notebook (`.ipynb`). All datasets are dynamically loaded via remote URLs, meaning you can clone this repository and run the notebooks top-to-bottom without needing to configure local CSV/Excel files.
