# Customer_Shopping_Behaviour_Analysis
Customer Shopping Behaviour Analysis
🎯 Overview
This project analyzes customer transaction data to identify patterns in purchasing behavior. The goal is to move the needle on key business metrics like Retention (D1/D7/D30) and Customer Lifetime Value (LTV).

🏗️ High-Level Architecture
The system follows a modular design:

Ingestion: Raw transaction logs.

Processing: Data cleaning and feature engineering (Python/Pandas).

Analysis: Exploratory Data Analysis (EDA) and Segmenting customers.


Security: Handling sensitive user data using hashing for PII (Personally Identifiable Information).


🛠️ Technical Stack
Language: Python

Libraries: Pandas, NumPy, Scikit-learn, Matplotlib.


Security: Implementation of SHA-256 hashing for anonymizing customer IDs.

📈 Key Insights & Metrics

Metric Optimized: Optimization of marketing spend based on LTV.

Findings: Identified a 15% churn risk in the "Occasional Buyer" segment.

🛡️ Data Privacy & Security
Following security engineering fundamentals:


Anonymization: All customer identifiers are hashed using SHA-256.



Integrity: Data processing scripts include input validation to ensure auditability.
