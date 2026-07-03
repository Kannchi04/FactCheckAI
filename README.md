# FactCheckAI - Automated Fact Verification using NLP & Machine Learning

## Project Overview

FactCheckAI is an automated fact verification system that classifies textual claims into **Supported**, **Refuted**, or **Not Enough Information (NEI)** using Natural Language Processing (NLP), transformer-based embeddings, and machine learning models.

The project utilizes the **HoVer (HoVering Claims)** dataset and combines semantic embeddings with handcrafted linguistic features to improve fact verification performance. Multiple Machine Learning and Deep Learning models were trained and evaluated to identify the most effective approach.

---

## Key Files

- **01_Data_Preprocessing.ipynb** – Data cleaning, preprocessing, and dataset preparation.
- **02_EDA_and_Feature_Engineering.ipynb** – Exploratory Data Analysis and handcrafted feature extraction.
- **03_Model_Training.ipynb** – Model training, hyperparameter tuning, and evaluation.
- **outputs/model_performance_comparison.xlsx** – Performance comparison of all evaluated models.
- **requirements.txt** – Python dependencies required to run the project.

---

## Project Workflow

### 1. Data Preprocessing

Includes:

- Loading the HoVer dataset
- Text preprocessing
- Data cleaning
- Handling missing values
- Dataset balancing using Easy Data Augmentation (EDA)
- Processed dataset generation

---

### 2. Exploratory Data Analysis & Feature Engineering

Performs:

- Claim and evidence analysis
- Text complexity analysis
- Statistical feature extraction
- Semantic similarity computation
- Linguistic feature engineering
- Correlation analysis

---

### 3. Model Training & Evaluation

Transformer embeddings explored:

- MiniLM
- BERT
- DistilBERT
- XLNet

Machine Learning models:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- XGBoost

Deep Learning models:

- CNN
- BiLSTM
- GRU
- CNN + BiLSTM
- RNN

Performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score

---

## Dataset

This project uses the **HoVer (HoVering Claims)** dataset.

The dataset is **not included** in this repository due to its size and public availability.

Download the dataset from the official HoVer source and place the extracted files inside the `data/` directory before running the notebooks.

---

## Tools & Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Transformers
- DistilBERT
- MiniLM
- XLNet
- TensorFlow / Keras
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Features

- End-to-end fact verification pipeline
- NLP-based feature engineering
- Transformer-generated semantic embeddings
- Comparison of multiple ML and DL models
- Hyperparameter optimization
- Performance evaluation using standard classification metrics
- Ensemble learning approach

---

## Model Performance

The project compares multiple Machine Learning and Deep Learning models across four transformer embedding techniques.

### Best Machine Learning Model

| Embedding | Model | Accuracy | F1-Score |
|-----------|----------------------|---------:|---------:|
| DistilBERT | Logistic Regression | **69.86%** | **71.43%** |

### Best Ensemble Model

| Model | Accuracy | Precision | Recall | F1-Score |
|------|---------:|----------:|-------:|----------:|
| Logistic Regression + CNN | **70.11%** | **69.34%** | **74.34%** | **71.75%** |

A complete comparison of all Machine Learning and Deep Learning models is available in:

```
outputs/model_performance_comparison.xlsx
```

---

## Repository Structure

```
FactCheckAI/
│
├── notebooks/
│   ├── 01_Data_Preprocessing.ipynb
│   ├── 02_EDA_and_Feature_Engineering.ipynb
│   └── 03_Model_Training.ipynb
│
├── outputs/
│   └── model_performance_comparison.xlsx
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## How to Use

1. Clone this repository.

```bash
git clone https://github.com/<your-username>/FactCheckAI.git
```

2. Install the required dependencies.

```bash
pip install -r requirements.txt
```

3. Download the HoVer dataset and place it inside the `data/` directory.

4. Run the notebooks in the following order:

- 01_Data_Preprocessing.ipynb
- 02_EDA_and_Feature_Engineering.ipynb
- 03_Model_Training.ipynb

---

## Future Improvements

- Streamlit-based web application
- Real-time fact verification
- Retrieval-Augmented Generation (RAG)
- Explainable AI (XAI) integration
- Larger transformer models
- REST API deployment
- Docker containerization

---

## Author

**Kannchi Maithil**

Integrated M.Tech, Computational & Data Science  
VIT Bhopal University