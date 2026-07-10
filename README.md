# TellCo Customer Satisfaction Analysis

## Project Overview

- This project analyzes TellCo telecom customer data to understand customer behavior, network experience, engagement, and satisfaction. The work follows a complete data science workflow from data understanding to model deployment.
- The final goal is to help answer a business question:

**Should an investor buy TellCo, and where are the best growth opportunities?**

The main notebook for the project is:
```text
Tellco_project.ipynb
```

## Business Objective

- The project helps TellCo understand how customers use the network and how service quality affects satisfaction. It also prepares a machine learning solution that can support future customer monitoring and business decisions.

Main objectives:
- Understand customer engagement behavior.
- Analyze network experience and service quality.
- Identify high-value and low-satisfaction customers.
- Create customer-level engagement, experience, and satisfaction scores.
- Train machine learning models to predict customer satisfaction.
- Export final customer scores into MySQL.
- Track and prepare the final model for deployment using MLflow.

## Dataset

- The dataset contains telecom usage and network quality information at session level. It includes customer identifiers, handset information, traffic volume, session duration, application usage, and network performance metrics.

Important feature groups include:
- Session duration and session frequency
- Download, upload, and total traffic
- TCP retransmission
- RTT latency
- Throughput
- Application traffic
- Handset type and manufacturer

- The column description file was used only to understand the meaning of the fields. The analysis itself is based on the actual dataset.

## Project Workflow

### 1. Data Understanding

- The notebook starts with basic inspection of the dataset. This includes checking the shape, columns, data types, first rows, last rows, missing values, duplicates, and summary statistics. This step is important because the dataset contains telecom-specific columns that should not be treated randomly.

### 2. Missing Value Analysis and Handling

Missing values were checked carefully before treatment. The approach was based on column meaning instead of filling everything with one common value.

- Missing handset values were treated as unknown device information.
- Network quality columns were handled carefully because missing values may represent unavailable measurements.
- Identifier columns were not filled with fake values.
- Columns with very high missing values were reviewed before deciding whether they should be used.

![Missing Values](README_assets/missing_values.png)

### 3. User Overview Analysis

- This section studies customer-level behavior, handset usage, and traffic patterns. It helps explain who the customers are and how they use the network.

Key checks include:

- Top handsets used by customers
- Top manufacturers
- Session frequency
- Session duration
- Total download and upload traffic

![Top Handsets](README_assets/top_handsets.png)

### 4. Application Traffic Analysis

- The notebook analyzes traffic across major application categories such as social media, Google, email, YouTube, Netflix, gaming, and other traffic. This helps identify which services create the highest network load.

![Application Traffic](README_assets/application_traffic.png)

### 5. Feature Engineering

- New customer-level features were created from the available columns. The purpose was to extract useful information instead of using raw columns only.

Important engineered features include:
- Total traffic
- Average traffic per session
- Session frequency
- Total session duration
- Average TCP retransmission
- Average RTT
- Average throughput
- Engagement score
- Experience score
- Satisfaction score

### 6. Exploratory Data Analysis

- The EDA covers univariate, bivariate, and multivariate analysis. The notebook uses charts to understand distributions, relationships, outliers, traffic patterns, and customer behavior without repeating the same visual information.

### 7. Outlier Analysis

- Outliers were reviewed for important telecom columns such as duration, RTT, throughput, TCP retransmission, activity duration, and volume-duration bucket columns. In telecom data, outliers are not always errors. Heavy users and unusual network behavior can be real and useful for business analysis, so outliers were analyzed carefully instead of being removed blindly.

### 8. Customer Engagement Analysis

Customer engagement was measured using:
- Session frequency
- Total session duration
- Total traffic
K-Means clustering was used to group customers into engagement segments.

![Customer Traffic Distribution](README_assets/customer_traffic_distribution.png)

### 9. Customer Experience Analysis

Customer experience was measured using network performance features:

- TCP retransmission
- RTT latency
- Throughput

These features help identify customers who may be facing poor network quality.

### 10. Satisfaction Analysis

The satisfaction score was created by combining engagement and experience information. This is an engineered analytical score, not a real customer survey score. It is useful for ranking customers and identifying possible risk groups.

Created outputs include:

- Engagement score
- Experience score
- Satisfaction score
- Satisfaction segment

### 11. Machine Learning

- Regression models were trained to predict the engineered satisfaction score.

Models evaluated:
- Linear Regression
- Ridge Regression
- Random Forest Regressor
- Gradient Boosting Regressor

Evaluation metrics:
- R2 Score
- MAE
- RMSE

- Feature importance was also saved to understand which variables had the strongest effect on the prediction.

![Feature Importance](README_assets/feature_importance.png)

### 12. SQL Export

- The final customer score table was exported to MySQL.

Database:
```text
tellco_project
```

Table:
```text
tellco_customer_scores
```

- The exported table includes customer-level scores, clusters, and satisfaction segments so the result can be reviewed in MySQL Workbench.
- The final customer score table is exported to MySQL database `tellco_project` as table `tellco_customer_scores`.

- The image below shows the exported table in MySQL Workbench.

![MySQL Table Screenshot](README_assets/mysql_table_screenshot.png)

### 13. Model Deployment and Experiment Tracking

- The deployment section prepares the final model for reuse and tracking. MLflow is used to log the model, metrics, parameters, and supporting artifacts.

Deployment artifacts created:
- `deployment_artifacts/best_model.joblib`
- `deployment_artifacts/model_features.json`
- `deployment_artifacts/model_metrics.csv`
- `deployment_artifacts/predictions.csv`
- `deployment_artifacts/sample_input.csv`
- `deployment_artifacts/monitoring_summary.csv`

MLflow is used to:
- track experiment runs
- log model parameters
- store model metrics
- save artifacts
- register the trained model output locally
- provide commands for MLflow UI and local model serving

## Key Results

- Customer engagement was successfully segmented using session frequency, duration, and traffic.
- Customer experience was analyzed using TCP retransmission, RTT, and throughput.
- Gaming and other traffic categories contributed strongly to total network load.
- A small group of customers used much more traffic than the average customer.
- Satisfaction scoring helped combine customer usage behavior with network quality.
- Machine learning models were trained to predict the satisfaction score.
- The final customer score table was exported to MySQL.
- MLflow tracking and deployment artifacts were created for the final model.

## Business Recommendations

- Improve network quality for customers with poor experience scores.
- Give special attention to highly engaged customers because they are valuable to the business.
- Monitor low-satisfaction customers for possible churn risk.
- Use traffic analysis to plan network capacity for high-load applications.
- Use handset and manufacturer insights for device-based marketing and partnerships.
- Retrain the model when new customer data becomes available.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- MySQL
- SQLAlchemy
- PyMySQL
- MLflow
- Joblib
- Jupyter Notebook

## Project Files

| File or Folder | Description |
|---|---|
| `Tellco_project.ipynb` | Main notebook with the complete project workflow. |
| `telcom_data.xlsx` | Main telecom dataset. |
| `Field Descriptions.xlsx` | Field description file used for understanding columns. |
| `Tellco_project.pdf` | Project instruction document. |
| `feature_importance.csv` | Saved model feature importance output. |
| `predictions.csv` | Saved model prediction output. |
| `deployment_artifacts/` | Saved model, features, metrics, predictions, sample input, and monitoring summary. |
| `mlruns/` | Local MLflow experiment tracking folder. |
| `mlflow.db` | Local MLflow tracking database. |
| `README_assets/` | Images used in this README. |

---

## How to Run the Project

1. Open `Tellco_project.ipynb`.
2. Run the notebook from top to bottom.
3. Run the MySQL export section to push the final customer score table into MySQL.
4. Run the deployment section to save artifacts and log the model with MLflow.
5. Open MySQL Workbench to check the exported table.
6. Use the MLflow command printed in the notebook to open the tracking UI.

## Conclusion

- This project builds a complete telecom customer analytics pipeline. It starts from raw data understanding, handles missing values carefully, creates useful business features, analyzes customer behavior, builds engagement and experience clusters, creates a satisfaction score, trains machine learning models, exports results to MySQL, and prepares the final model for deployment with MLflow.
- The project can support business decisions around customer retention, network improvement, capacity planning, and investment evaluation.
---

### Author
Manisha Nagda
