# 📦 Supply Chain Risk Prediction & Analytics Engine

## 👤 Author & Project Implementation
* **Developer:** Aditya Bansal
* **Core Focus:** Predictive Analytics, Data Pipeline Balancing, and Machine Learning Evaluation

---

## 📑 Project Workflow (What I Have Done)

In this project, I engineered an end-to-end machine learning pipeline from raw data ingestion to balanced model evaluation. Below is the precise step-by-step implementation executed in the codebase:

### 1. Environment & Visualization Setup
* Standardized the analytics environment using `pandas`, `numpy`, `matplotlib`, and `seaborn`.
* Configured a custom, professional corporate style utilizing the `seaborn-v0_8-whitegrid` sheet.
* Built a dedicated color palette based on `viridis` to maintain consistent visual guidelines across all operational and performance plots (assigning specific mappings for `primary_color`, `accent_color`, and a custom `#800000` `danger_color` to flag operational risks).

### 2. Exploratory Data Analysis & Diagnostic Feature Tracking
I ingested and analyzed `DataCoSupplyChainDataset.csv` containing **180,519 records** and **53 features**, mapping out the exact variables causing operational issues:
* **The Delivery Bottleneck:** Tracked mismatches between `Days for shipping (real)` and `Days for shipment (scheduled)` to identify chronic delay frequencies.
* **Financial Leakage Analysis:** Isolated severe profit drops (outliers dipping as low as `-$249.08` benefit loss per order) and cross-referenced them with expedited shipping modes (`Same Day`, `First Class`).
* **Security Auditing:** Traced payment types to isolate transaction paths generating a status of `SUSPECTED_FRAUD`.

### 3. Handling Class Imbalance (Data Engineering)
* Recognized that raw supply chain event targets are inherently skewed, which would heavily bias a standard classifier.
* Implemented a data balancing pipeline to generate balanced training arrays (`X_train_bal`, `y_train_bal`), ensuring the model treats high-risk operational anomalies with equal mathematical weight.

### 4. Predictive Model Architecture & Implementation
* Selected and trained a `RandomForestClassifier` ensemble model using a controlled `random_state=42`. 
* Leveraged an ensemble tree-based structure to robustly map complex, non-linear supply chain routing variables, payment modes, and regional features without overfitting.

### 5. Rigorous Performance Evaluation
I evaluated the trained model against a strict 20% holdout test matrix (`X_test`, `y_test`) spanning **36,104 records**. The pipeline outputted the exact classification matrix below:

```text
--- random Forest Classifier ---
Accuracy: 0.71

Classification Report:
               precision    recall  f1-score   support

           0       0.67      0.71      0.69     16308
           1       0.75      0.72      0.73     19796

    accuracy                           0.71     36104
   macro avg       0.71      0.71      0.71     36104
    weighted avg       0.71      0.71      0.71     36104
