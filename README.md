# Amazon Reviews Sentiment Analysis (End-to-End MLOps & GenAI)

## Project Overview
Built an end-to-end NLP pipeline on Databricks to classify 568,000 Amazon customer reviews. The pipeline includes Medallion Architecture (Bronze/Silver/Gold), TF-IDF feature engineering, model training, MLflow tracking, and real-time API deployment.

## Medallion Architecture
- **Bronze:** `reviews_raw` (568,454 rows)
- **Silver:** `reviews_clean` (567,249 rows - removed HTML tags, duplicates)
- **Gold:** `train_features` & `test_features` (TF-IDF 262,144 dimensions)

## Model Comparison & Evaluation
I compared Logistic Regression, Random Forest, and Naive Bayes using MLflow. Logistic Regression performed best with an **AUC of 0.931**.

![MLflow Comparison](images/mlflow_comparison.png)

## Model Serving (REST API)
Deployed the model as a REST API using Databricks Model Serving and validated it with a successful prediction.

![Serving Endpoint](images/serving_ready.png)
![API Response](images/api__response.png)

## GenAI Integration
Added GenAI using Databricks SQL `ai_query()` to generate natural language summaries of customer reviews for deep business insights.

![GenAI Summary](images/genai_summary.png)

## Tech Stack
Databricks, PySpark, Delta Lake, MLflow, Unity Catalog, Model Serving, GenAI (Llama-3).# amazon-reviews-sentiment-pipeline
# amazon-reviews-sentiment-pipeline
# amazon-reviews-sentiment-pipeline
# amazon-reviews-sentiment-pipeline
