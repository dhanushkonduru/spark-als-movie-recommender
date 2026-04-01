# 🎬 Movie Recommendation System using Apache Spark (ALS)

## 📌 Overview

This project implements a scalable movie recommendation system using **Apache Spark MLlib’s ALS (Alternating Least Squares)** algorithm on the MovieLens 1M dataset.

The system generates personalized recommendations and evaluates performance using both **RMSE** and **ranking-based metrics (Precision@K, MAP)**.

---

## 🚀 Features

* Distributed data processing with PySpark
* Collaborative filtering using ALS
* Evaluation using RMSE and ranking metrics
* Popularity-based baseline comparison
* Human-readable recommendations (movie titles)
* Output saved in Parquet and CSV formats

---

## 📂 Project Structure

```
movie-recommender/
│
├── data/
│   └── ml-1m/
├── notebook/
│   └── als_movie_recommender.ipynb
├── outputs/
├── README.md
├── requirements.txt
├── .gitignore
```

---

## ⚙️ Setup Instructions

### 1. Clone the Repository

```
git clone <your-repo-link>
cd movie-recommender
```

---

### 2. Create Virtual Environment

```
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
```

---

### 3. Install Dependencies

```
pip install -r requirements.txt
```

---

### 4. Download Dataset

Download MovieLens 1M dataset:
https://grouplens.org/datasets/movielens/1m/

Extract and place in:

```
data/ml-1m/
```

---

### 5. Run Notebook

```
jupyter notebook
```

Open:

```
notebook/als_movie_recommender.ipynb
```

Run all cells.

---

## 🧠 Methodology

* Load and preprocess MovieLens data
* Train ALS model for collaborative filtering
* Evaluate using RMSE and ranking metrics
* Compare with popularity-based baseline
* Generate top-N recommendations

---

## 📊 Evaluation Metrics

* RMSE (prediction accuracy)
* Precision@K
* Mean Average Precision (MAP)

---

## 🧩 Key Concepts

* Collaborative Filtering
* Matrix Factorization
* Distributed Computing
* Big Data Processing

---

## 🎯 Applications

* Netflix / Amazon recommendations
* E-commerce personalization
* Content streaming platforms

---

## 🏁 Conclusion

This project demonstrates how Apache Spark can be used to build scalable recommendation systems. ALS effectively captures user preferences, while ranking metrics provide a better measure of recommendation quality.

---
