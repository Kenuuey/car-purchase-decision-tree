# Tree-Based Machine Learning — Classification Project

📌 **Project Overview**  
This project explores **decision trees and ensemble methods** for supervised learning on tabular data.  
You will implement **Decision Trees, Random Forests, Extra Trees, and Gradient Boosting** from scratch, compare them with modern libraries, and evaluate model performance using the **Gini score**.

---

🎯 **Goals**

- Implement Decision Tree Classifier & Regressor from scratch  
- Understand CART, Gini impurity, and split criteria  
- Build Random Forest and Extra Trees for stable predictions  
- Implement Gradient Boosting Decision Trees (GBDT) incrementally  
- Compare custom implementations with **LightGBM, XGBoost, CatBoost**  
- Handle categorical features and avoid data leakage  
- Evaluate model performance on train, validation, and test sets  

---

📂 **Dataset**

- **Source:** Don’t Get Kicked dataset (Kaggle)  
- **Preprocessing Tasks:**  
  - Examine and clean data (missing values, duplicates)  
  - Time-based train/validation/test split  
  - Encode categorical variables using LabelEncoder / OneHotEncoder or alternatives  

---

🧠 **Concepts Covered**

- Decision Trees (CART) for classification and regression  
- Gini impurity and standard deviation as split criteria  
- Bagging and Random Forests  
- Extra Trees (fully randomized splits)  
- Gradient Boosting and additive modeling  
- Modern GBDT implementations: LightGBM, XGBoost, CatBoost  
- Model evaluation using Gini score  
- Overfitting, stability, and interpretability in tree-based models  

---

⚙️ **Tasks**

**Data Preparation**  
- Inspect dataset and handle missing values / duplicates  
- Time-based train/validation/test split  
- Encode categorical features without data leakage  

**Model Implementation**  
- Build DecisionTreeClassifier & Regressor from scratch  
- Implement functions for:  
  - Node splitting  
  - Gini impurity / standard deviation computation  
  - Predict & predict_proba methods  
- Test performance against `sklearn` implementations  

**Ensemble Methods**  
- Implement Random Forest and Extra Trees  
- Build GBDT with incremental tree training  
- Compare results to LightGBM, XGBoost, and CatBoost  

**Evaluation**  
- Compute Gini score on train, validation, and test sets  
- Analyze overfitting and feature importance  

---

🛠 **Tech Stack**

- Python 3  
- NumPy & Pandas  
- scikit-learn  
- LightGBM / XGBoost / CatBoost  
- Matplotlib / Seaborn  

---
