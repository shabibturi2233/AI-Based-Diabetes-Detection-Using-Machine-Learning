# 🩺 AI-Based Diabetes Detection Using Machine Learning

A machine learning-based diabetes classification project using Python, Scikit-learn, Git and DVC.

## 👨‍💻 Project Information

| Detail | Information |
|---|---|
| **Submitted By** | Shabib Hussain |
| **Registration Number** | 04162313009 |
| **Course** | MLOps |
| **Instructor** | Tehreem Qasim |
| **Department** | Institute of Information Technology |
| **University** | Quaid-i-Azam University, Islamabad |

---

## 📌 Project Overview

This project focuses on predicting diabetes using supervised machine learning algorithms. Three classification models are implemented and evaluated to compare their predictive performance.

The project also demonstrates the use of Git for source code version control and DVC (Data Version Control) for managing datasets and trained machine learning models.

## 🎯 Project Objectives

- Prepare and preprocess the diabetes dataset.
- Split data into training and testing subsets.
- Apply feature scaling and handle class imbalance.
- Train multiple machine learning classifiers.
- Compare model performance using evaluation metrics.
- Track datasets and trained models using DVC.
- Maintain project history using Git and GitHub.

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Class Balancing | SMOTE |
| Model Serialization | Joblib |
| Version Control | Git, GitHub |
| Data Version Control | DVC |

## 📂 Project Structure

```text
AI-Based-Diabetes-Detection-Using-Machine-Learning/
│
├── data/
│   ├── X_train.csv
│   ├── X_test.csv
│   ├── y_train.csv
│   └── y_test.csv
│
├── models/
│   ├── Decision_Tree.pkl
│   ├── KNN.pkl
│   └── Random_Forest.pkl
│
├── results/
│   ├── final_model_comparison.txt
│   └── model_comparison.csv
│
├── screenshots/
│   ├── dvc status.png
│   ├── dvc tracked files.png
│   └── model comp.png
│
├── src/
│   ├── preprocessing.py
│   └── train_models.py
│
├── synthetic_diabetes.csv
├── synthetic_diabetes.csv.dvc
├── data.dvc
├── models.dvc
├── .dvc/
├── .dvcignore
├── .gitignore
├── requirements.txt
└── README.md
```

## ⚙️ Implementation Workflow

1. Dataset preparation and exploration.
2. Data preprocessing and feature scaling.
3. Splitting data into training and testing sets.
4. Handling class imbalance using SMOTE.
5. Training three classification algorithms:
   - Decision Tree
   - K-Nearest Neighbors (KNN)
   - Random Forest
6. Evaluating models using accuracy, precision, recall and confusion matrices.
7. Saving trained models using Joblib.
8. Tracking original and processed datasets using DVC.
9. Tracking trained models using DVC.
10. Managing source code and project history through Git and GitHub.

## 📊 Model Performance Comparison

Three machine learning models were developed to compare their classification performance.

**Model Comparison Screenshot**

![Model Comparison](screenshots/model%20comp.png)

Detailed performance results are available in:

- `results/model_comparison.csv`
- `results/final_model_comparison.txt`

## 🔄 Data Version Control (DVC)

DVC is used to track large machine learning assets separately from Git source code.

The following assets are tracked:

| DVC Tracking File | Description |
|---|---|
| `synthetic_diabetes.csv.dvc` | Original dataset |
| `data.dvc` | Processed training and testing datasets |
| `models.dvc` | Trained machine learning models |

### 1. DVC Status

This screenshot demonstrates the DVC status of the project.

![DVC Status](screenshots/dvc%20status.png)

### 2. DVC Tracked Files

This screenshot demonstrates the datasets and models tracked through DVC.

![DVC Tracked Files](screenshots/dvc%20tracked%20files.png)

## 📸 Practical Evidence

The `screenshots/` directory contains practical evidence of:

- DVC status verification.
- DVC dataset and model tracking.
- Machine learning model comparison.

## 🚀 Installation and Execution

### 1. Clone Repository

```bash
git clone https://github.com/shabibturi2233/AI-Based-Diabetes-Detection-Using-Machine-Learning.git
```

### 2. Navigate to Project

```bash
cd AI-Based-Diabetes-Detection-Using-Machine-Learning
```

### 3. Create Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Pull DVC Data

```bash
dvc pull
```

*Note: `dvc pull` requires a configured DVC remote containing the tracked data and model objects.*

### 6. Run Preprocessing

```bash
python src/preprocessing.py
```

### 7. Train Machine Learning Models

```bash
python src/train_models.py
```

### 8. Verify DVC Tracking

```bash
dvc status
```

## 🔧 Git and DVC Commands Used

```bash
git init
dvc init

dvc add synthetic_diabetes.csv
dvc add data/
dvc add models/

git add .
git commit -m "Add Git and DVC tracking"
git push
```

## 📚 Learning Outcomes

Through this project, practical experience was gained in:

- Machine learning model development.
- Dataset preprocessing and feature engineering.
- Model evaluation and comparison.
- Git-based version control.
- DVC-based dataset and model tracking.
- Organizing and maintaining an ML project repository.

## 🔗 GitHub Repository

**AI-Based Diabetes Detection Using Machine Learning**

https://github.com/shabibturi2233/AI-Based-Diabetes-Detection-Using-Machine-Learning

---

**Developed by Shabib Hussain**  
Institute of Information Technology  
Quaid-i-Azam University, Islamabad