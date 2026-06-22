# 📚 Document Classification with PySpark: TF-IDF vs Word2Vec

##  Project Overview

This project explores document classification using PySpark Machine Learning (MLlib). The objective is to compare two popular text feature extraction techniques:

1. TF-IDF (Term Frequency–Inverse Document Frequency)
2. Word2Vec Embeddings

Both approaches are combined with Logistic Regression to classify documents from the 20 Newsgroups dataset.

The project demonstrates a complete Natural Language Processing (NLP) workflow, including text preprocessing, feature engineering, model training, and performance evaluation.

---

##  Project Objectives

The main objectives of this project are:

- Perform document classification using PySpark
- Apply text preprocessing techniques
- Compare TF-IDF and Word2Vec feature representations
- Train Logistic Regression classifiers
- Evaluate model performance using classification accuracy
- Understand the impact of different text vectorization methods

---

##  Technologies Used

- Python
- PySpark
- Spark MLlib
- Scikit-Learn
- Pandas
- NumPy
- Google Colab

---

## Dataset

### 20 Newsgroups Dataset

The project uses the 20 Newsgroups dataset, a popular benchmark dataset for text classification tasks.

The dataset contains approximately 20,000 documents distributed across 20 different discussion categories.

Examples of categories include:

- Computer Technology
- Science
- Politics
- Religion
- Recreation
- Sports

To reduce computational complexity, 25% of documents from each category were sampled for model training and evaluation.

---

##  Project Workflow

### 1. Data Collection

- Loaded the 20 Newsgroups dataset using Scikit-Learn
- Converted the dataset into a Pandas DataFrame
- Created a Spark DataFrame for distributed processing

### 2. Data Sampling

- Sampled 25% of documents from each category
- Maintained balanced category representation

### 3. Data Splitting

- Training Set: 80%
- Testing Set: 20%

---

## 🤖 Model 1: TF-IDF + Logistic Regression

### Workflow

- Tokenization
- HashingTF Transformation
- IDF Calculation
- Label Encoding
- Logistic Regression Training

### Purpose

TF-IDF captures the importance of words within documents by considering both term frequency and document frequency.

---

## 🤖 Model 2: Word2Vec + Logistic Regression

### Workflow

- Tokenization
- Word2Vec Embedding Generation
- Label Encoding
- Logistic Regression Training

### Purpose

Word2Vec converts words into dense vector representations that capture semantic relationships between words.

---

## 📊 Model Evaluation

Both models were evaluated using:

- Classification Accuracy

Evaluation was performed using:

```python
MulticlassClassificationEvaluator
```

The results allow comparison of traditional TF-IDF features against distributed word embeddings.

---

##  Skills Demonstrated

This project demonstrates:

- Natural Language Processing (NLP)
- Text Classification
- Feature Engineering
- TF-IDF Vectorization
- Word Embeddings (Word2Vec)
- Logistic Regression
- PySpark Machine Learning Pipelines
- Distributed Data Processing

---

##  Running the Project

### Install Dependencies

```bash
pip install pyspark
pip install scikit-learn pandas numpy
```

### Run the Notebook

1. Open the notebook in Google Colab
2. Install dependencies
3. Run all cells sequentially
4. Compare the performance of both classification models

---

##  Repository Structure

```text
Document-Classification-PySpark/
│
├── WEEK6_GROUP10_OTERI_ORITSEJOLOMISAN.ipynb
├── README.md
```

---

##  Future Improvements

- Hyperparameter tuning
- Cross-validation
- Additional NLP models
- Deep learning text classification
- Transformer-based models (BERT)
- Advanced text preprocessing techniques

---



**Jolomi Oteri**

Petroleum Engineer | AI & Data Science Enthusiast

This project demonstrates document classification using PySpark Machine Learning and compares the effectiveness of TF-IDF and Word2Vec feature extraction techniques for text analytics.
