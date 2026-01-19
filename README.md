# 🎬 Recommendation System Project

## 📌 Project Overview
This project implements a **Content-Based Recommendation System** to recommend items based on similarity between item features.  
The system analyzes textual information such as **genre, plot, and actors** to generate personalized recommendations.

The main goal of this project is to demonstrate:
- Data preprocessing for text-based features
- Feature extraction using TF-IDF
- Similarity calculation using cosine similarity
- Practical application of recommendation systems

---

## 🎯 Business Objective
To help users discover relevant items efficiently by recommending similar content based on their preferences, without requiring historical user interaction data.

---

## 🧠 Recommendation Approach
This project uses a **Content-Based Filtering** approach:

1. **Text Preprocessing**
   - Cleaning text (removing punctuation, numbers, symbols)
   - Case folding
   - Stopword removal
   - Tokenization
   - Stemming

2. **Feature Extraction**
   - TF-IDF Vectorization is applied to textual features such as:
     - Genre
     - Plot / Description
     - Actors

3. **Similarity Measurement**
   - Cosine Similarity is used to calculate similarity between items.

4. **Recommendation Output**
   - Items with the highest similarity scores are returned as recommendations.

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Sastrawi
- Streamlit (for demo application)

---
