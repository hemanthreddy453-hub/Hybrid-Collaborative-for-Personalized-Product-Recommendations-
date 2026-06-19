# Hybrid Collaborative Filtering for Personalized Product Recommendations

## 📌 Overview

This project implements a Hybrid Recommendation System that combines Collaborative Filtering and Content-Based Filtering techniques to provide personalized product/movie recommendations.

The system analyzes user preferences, movie genres, and user-item interactions to generate accurate recommendations while overcoming common recommendation challenges such as the cold-start problem and limited personalization.

---

## 🚀 Features

- Hybrid Recommendation Engine
- Collaborative Filtering using Cosine Similarity
- Content-Based Filtering using Genre Similarity
- Exploratory Data Analysis (EDA)
- Automated PDF Report Generation
- CSV Export of Recommendations
- Data Visualization using Matplotlib and Seaborn
- User-Specific Recommendation Reports

---

## 🏗️ System Architecture

Dataset (IMDb Movies CSV)
        ↓
Data Preprocessing
        ↓
+-----------------------+
| Recommendation Engine |
+-----------------------+
     ↓             ↓
Collaborative   Content-Based
Filtering       Filtering
     ↓             ↓
      Hybrid Recommendations
                ↓
     PDF & CSV Report Generation

---

## 🛠️ Technologies Used

### Programming Language
- Python

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- ReportLab

### Machine Learning Concepts
- Collaborative Filtering
- Content-Based Filtering
- Cosine Similarity
- Feature Engineering

---

## 📂 Project Structure

```
Hybrid-Recommendation-System/
│
├── imdb_movie_data_2023.csv
├── final.py
├── plots/
│   ├── top_genres.png
│   ├── scatter_duration_rating.png
│   ├── hist_rating.png
│   ├── hist_duration.png
│   ├── heatmap.png
│   └── movies_decade.png
│
├── EDA_Report.pdf
├── collaborative_recommendations.csv
├── content_based_recommendations.csv
├── Recommendation_Report.pdf
└── README.md
```

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Load IMDb movie dataset
- Remove duplicate records
- Handle missing values
- Generate additional features:
  - IMDb Rating
  - Duration
  - Decade

### 2. Exploratory Data Analysis
- Genre Distribution
- Rating Distribution
- Duration Analysis
- Correlation Heatmap
- Movies per Decade

### 3. Collaborative Filtering
- Create User-Item Matrix
- Calculate Similarity Matrix
- Generate Top-N Recommendations

### 4. Content-Based Filtering
- Genre Encoding
- User Profile Creation
- Similarity Calculation
- Personalized Recommendations

### 5. Hybrid Recommendation
- Combine results from both models
- Improve recommendation accuracy
- Generate final recommendation list

---

## 📊 Sample Outputs

### EDA Visualizations
- Top Genres
- Rating Histogram
- Duration Histogram
- Correlation Heatmap
- Movies by Decade

### Recommendations
- Top 5 Collaborative Recommendations
- Top 5 Content-Based Recommendations
- User-Specific PDF Report

---

## 🎯 Objectives

- Build a personalized recommendation system
- Improve recommendation accuracy
- Solve cold-start limitations
- Generate automated reports
- Understand user preferences through analytics

---

## 📈 Future Enhancements

- Deep Learning Based Recommendations
- Real-Time User Feedback Integration
- Demographic-Based Recommendations
- Web Application Deployment
- Recommendation API Development
- E-commerce Product Recommendation Extension

---

## 📚 Applications

- E-Commerce Platforms
- Movie Recommendation Systems
- OTT Platforms
- Music Streaming Services
- E-Learning Platforms
- Personalized Digital Assistants

---

## 👨‍💻 Team Members

- Ponnuru Nithin
- Rathnesh Mena
- Karri Tanishq
- Gatti Nata Surya Sai VaraPrasad
- Hemanth Reddy Baddam

---

## 🎓 Academic Information

Project developed as part of:

**AI/ML Summer Training Internship (PETV86)**

School of Computer Science and Engineering

Lovely Professional University (LPU)

---

## ⭐ Conclusion

The Hybrid Collaborative Filtering Recommendation System successfully combines collaborative and content-based recommendation techniques to provide more accurate and personalized recommendations. The project demonstrates practical applications of Machine Learning, Data Analysis, and Recommendation Systems while generating useful analytical insights and automated reports.
