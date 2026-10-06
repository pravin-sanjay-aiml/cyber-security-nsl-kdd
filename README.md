# cyber-security-nsl-kdd

An end-to-end Machine Learning project that classifies network traffic into normal or attack categories using the NSL-KDD dataset.

---

## Project Overview & Phases

This project is structured into 5 major phases to ensure robust performance:
1. **Phase 1: Data Ingestion, Preprocessing & Safe Encoding**[cite: 1]
   - Automatic dataset downloading from repository source[cite: 1].
   - Target simplification for binary classification (Normal vs. Attack)[cite: 1].
   - Categorical feature encoding via One-Hot Encoding (`pd.get_dummies`)[cite: 1].
   - Stratified train-test split and outlier handling using `RobustScaler`[cite: 1].
2. **Phase 2: Handling Class Imbalance with SMOTE & Baseline Training**[cite: 2]
   - Applying SMOTE strictly on the training data to balance minority attack classes[cite: 2].
   - Training a baseline `RandomForestClassifier`[cite: 2].
3. **Phase 3: Feature Selection & Dimensionality Reduction**[cite: 3]
   - Extracting feature importance rankings and reducing dimensionality using `SelectFromModel`[cite: 3].
4. **Phase 4: Hyperparameter Tuning**[cite: 4]
   - Optimizing model parameters (`n_estimators`, `max_depth`, `min_samples_split`, etc.) via `RandomizedSearchCV`[cite: 4].
5. **Phase 5: Model Saving & Deployment Readiness**[cite: 5]
   - Serializing the final tuned model using `joblib` (`nsl_kdd_best_random_forest_model.pkl`)[cite: 5].

---

## Tech Stack & Libraries
- **Language:** Python 3.12[cite: 6]
- **Data Manipulation:** Pandas, NumPy[cite: 1]
- **Machine Learning:** Scikit-Learn (`RandomForestClassifier`, `RobustScaler`, `SelectFromModel`, `RandomizedSearchCV`)[cite: 1, 3, 4]
- **Handling Imbalance:** Imbalanced-learn (`SMOTE`)[cite: 2]
- **Visualization:** Matplotlib, Seaborn[cite: 2, 3]
- **Model Serialization:** Joblib[cite: 5]

---

##  Results & Performance
- **Final Test Accuracy:** ~99.90%[cite: 5]
- **Evaluation Metrics:** Precision, Recall, F1-Score, and Confusion Matrix[cite: 2].

---

## ⚙️ How to Run
1. Clone the repository.
2. Install dependencies: `pip install imbalanced-learn scikit-learn pandas numpy seaborn matplotlib joblib`
3. Run the pipeline phases sequentially from the Jupyter Notebooks or Python scripts provided.
