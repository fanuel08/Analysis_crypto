# Crypto Market Analysis & Prediction 

## Overview
This project involves a comprehensive data science analysis of cryptocurrency market trends. It applies **Feature Engineering**, **Machine Learning Regression**, and **Natural Language Processing (NLP)** to analyze historical price data and classify text-based information.

## 📂 Project Structure
* **`crypto_analysis.ipynb`**: The main Jupyter Notebook containing all Python code, visualizations, and model training.
* **`crypto.xls`**: The source dataset containing historical market data (`coin_id`, `symbol`, `date`, `open`, `high`, `low`, `close`).
* **`engineered_crypto.csv`**: The processed dataset generated after feature scaling and binning.
* **`regression_results.png`**: Visualization comparing Actual vs. Predicted closing prices.

## 🛠️ Technologies Used
* **Python** (Pandas, NumPy)
* **Scikit-Learn** (Regression, Classification, Preprocessing)
* **Matplotlib** (Data Visualization)

## 📊 Key Analysis & Results

### 1. Data Analysis & Feature Engineering
* Performed data auditing to identify missing values and summary statistics.
* Applied **StandardScaler** to normalize `Open`, `High`, and `Low` prices.
* Used **KBinsDiscretizer** to categorize closing prices into quartiles.
* **Insight:** Correlation analysis confirmed that `High` and `Low` prices are the strongest predictors for the `Close` price ($R^2 > 0.99$).

### 2. Regression Model (Price Prediction)
* **Goal:** Predict the `Close` price based on `Open`, `High`, and `Low` values.
* **Models Compared:** Linear Regression vs. Random Forest Regressor.
* **Best Model:** Linear Regression achieved the highest accuracy ($R^2 \approx 0.997$) due to the strong linear relationship in OHLC data.

### 3. NLP Text Classification
* **Task:** Classify text documents into "Cryptography" vs. "Space" topics (using the 20 Newsgroups dataset as a proxy for crypto news).
* **Method:** TF-IDF Vectorization + Multinomial Naive Bayes.
* **Result:** Achieved **~99% accuracy** in distinguishing crypto-related discussions from other topics.

## 🚀 How to Run
1.  Clone the repository.
2.  Ensure `crypto.xls` is in the root folder.
3.  Open `crypto_analysis.ipynb` in Jupyter Notebook or Google Colab.
4.  Run all cells to reproduce the analysis and generate the plots.

---
*Created by Fanuel*
