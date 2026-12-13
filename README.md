Manufacturing Defect Prediction & Quality Analytics

End-to-end data cleaning, exploratory data analysis (EDA), and machine learning classification on steel manufacturing process data (3,000 production batches).

Project Overview

Analyzed steel manufacturing sensor and process parameters—such as furnace temperature, rolling speed, roller pressure, cooling rate, and chemical composition—to detect defective production batches early and improve quality control.

Tech Stack

• Programming Language: Python
• Data Analysis & Visualization: Pandas, NumPy, Matplotlib, Seaborn
• Machine Learning: Scikit-Learn (Logistic Regression, Decision Tree, Random Forest, StandardScaler)
• Environment: Jupyter Notebook / VS Code

Workflow & Key Highlights

• Data Cleaning: Handled missing sensor readings across 3,000 batch records using median imputation.
• Domain Feature Engineering: Engineered temp_deviation (deviation from optimal 1,150°C furnace temperature) and pressure_to_cooling_ratio to capture thermal-mechanical stress.
• Exploratory Data Analysis (EDA): Visualized defect class distributions, roller pressure variations across defect states, shift-wise defect rates, and feature correlations.
• Model Training & Evaluation: Scaled numerical features and compared Logistic Regression, Decision Tree, and Random Forest classifiers using accuracy score, classification report, confusion matrix, and feature importance metrics.

Files in This Repository

• Manufacturing_Defect_Prediction.ipynb – Complete Python notebook containing data preprocessing, visualizations, and model evaluation.
• steel_manufacturing_defects.csv – Dataset with 3,000 steel manufacturing batch records.
