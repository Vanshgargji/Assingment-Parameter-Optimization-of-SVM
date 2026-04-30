# 📊 Optimized SVM on Multi-Class Dataset

## 📌 Objective

This project focuses on optimizing a Support Vector Machine (SVM) model for a multi-class classification problem using multiple dataset samples and evaluating its performance.

---

## 📁 Dataset

- Dataset: Wine Dataset (multi-class classification)
- Total features: 13  
- Number of classes: 3  

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Applied feature scaling using `StandardScaler` to normalize the dataset.

### 2. Train-Test Split
- Split data into:
  - 70% training
  - 30% testing  
- Repeated the process for **10 different samples**.

### 3. Model Selection
- Used **Support Vector Machine (SVM)** for classification.

### 4. Hyperparameter Tuning
- Optimization performed using **Optuna**
- Total iterations: **100 per sample**
- Tuned parameters:
  - `C` (regularization strength)
  - `gamma`
  - `kernel` (linear, rbf, poly)

---

## 📊 Results Summary

| Sample | Accuracy | Kernel | C         | Gamma    |
|--------|----------|--------|-----------|----------|
| S1     | 1.0000   | rbf    | 85.981990 | 0.036984 |
| S2     | 1.0000   | linear | 68.746561 | 0.186704 |
| S3     | 0.9815   | linear | 15.105570 | 0.556020 |
| S4     | 0.9815   | linear | 79.383739 | 0.108295 |
| S5     | 0.9815   | linear | 88.052180 | 0.527690 |
| S6     | 0.9815   | rbf    | 1.408324  | 0.100763 |
| S7     | 1.0000   | poly   | 44.406228 | 0.893401 |
| S8     | 1.0000   | rbf    | 74.190742 | 0.186312 |
| S9     | 0.9815   | rbf    | 44.894347 | 0.002177 |
| S10    | 1.0000   | poly   | 19.662932 | 0.043765 |

---

## 📈 Convergence Graph

![Convergence Graph](convergence.png)

### 🔍 Observations

- Accuracy improves as iterations increase  
- Minor fluctuations occur due to parameter exploration  
- Model converges to near-optimal performance  

---

## ▶️ How to Run

```bash
pip install pandas numpy scikit-learn matplotlib optuna
python main.py

## 📂 Output Files

* `results.csv` → Performance comparison table
* `convergence.png` → Convergence graph

---

## 🧠 Conclusion

* SVM achieves high accuracy on this dataset
* Hyperparameter tuning improves performance significantly
* Different kernels perform well depending on sample
* RBF and Polynomial kernels often give best results

---

## 👨‍🎓 Student Details
* Name - Vansh Garg 
* Roll no - 102303137
