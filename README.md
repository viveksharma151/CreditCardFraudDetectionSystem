# CreditCardFraudDetectionSystem
Credit Card Fraud Detection using SVM and Isolation Forest on 500K+ transactions to detect anomalies and prevent fraudulent activity.

# 💳 Credit Card Fraud Detection System using SVM and Isolation Forest  

## 📘 Overview  
This project focuses on detecting **fraudulent credit card transactions** using machine learning techniques.  
The model leverages both **supervised** and **unsupervised** approaches —  
**Support Vector Machine (SVM)** for classification and **Isolation Forest** for anomaly detection —  
to effectively identify suspicious patterns within a highly imbalanced dataset of over **500,000+ transactions**.  

The system aims to **minimize false positives** while **maximizing fraud detection accuracy**,  
ensuring a balanced trade-off between **precision** and **recall**.  

---

## 🚀 Key Features  
- 🔗 **Hybrid Model**: Combines SVM (supervised) and Isolation Forest (unsupervised) for robust fraud detection.  
- 📊 **Large Dataset**: Trained on 500K+ real-world transaction data points.  
- ⚖️ **Imbalanced Data Handling**: Applied resampling, scaling, and feature normalization to improve fairness and accuracy.  
- 🧩 **Performance Evaluation**: Used ROC-AUC, Precision, Recall, F1-score, and Confusion Matrix for evaluation.  
- 🔧 **Cross-Validation & Grid Search**: Performed hyperparameter tuning to enhance model generalization.  

---

## 🧠 Algorithms Used  
- **Support Vector Machine (SVM)** – Supervised learning algorithm for classifying transactions as legitimate or fraudulent.  
- **Isolation Forest** – Unsupervised anomaly detection model to identify rare and suspicious transaction patterns.  

---

## 📊 Dataset  
- **Source**: [Kaggle Credit Card Fraud Detection Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud) 
- **Size**: 500,000+ transactions  
- **Features**: 30 anonymized numerical variables including transaction amount and time  
- **Target**: Binary label — `0` for genuine, `1` for fraud  

---

## ⚙️ Tech Stack  
- **Language**: Python 🐍  
- **Libraries**:  
  - `pandas`, `numpy` – Data preprocessing  
  - `scikit-learn` – Machine learning models, scaling, and evaluation  
  - `matplotlib`, `seaborn` – Visualization  
  - `imbalanced-learn` – Handling class imbalance  

---

## 🔍 Model Workflow  

### 🧹 Data Preprocessing  
- Handle missing values  
- Feature scaling using `StandardScaler`  
- Split into train-test sets  

### 🧠 Model Training  
- Train **SVM** on balanced training data  
- Apply **Isolation Forest** for anomaly detection  

### 📈 Model Evaluation  
- Compare models using metrics: **ROC-AUC**, **Precision**, **Recall**, **F1-score**  
- Visualize **confusion matrix** and **ROC curve**  

### ⚙️ Hyperparameter Tuning  
- Used **Grid Search** with **Cross-Validation**  

---

## 📈 Results  
- ✅ Achieved **high ROC-AUC score (>0.95)**  
- ⚖️ Balanced **precision and recall** on imbalanced data  
- 🚀 Improved **fraud detection accuracy** with minimal false alarms  

---

## 🧾 Future Improvements  
- Integrate **deep learning (Autoencoders)** for improved anomaly detection  
- Deploy model using **Flask / FastAPI**  
- Build a **real-time fraud alert dashboard**  

---


