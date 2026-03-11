# Book Recommendation System (Collaborative Filtering)

This project builds a book recommendation system using collaborative filtering techniques based on user rating behavior.

The system identifies similar books by analyzing user interaction patterns and computing similarity using cosine similarity.

---

## Project Overview

- **Problem Type:** Recommendation System  
- **Approach:** Collaborative Filtering  
- **Technique Used:** Cosine Similarity  
- **Framework:** scikit-learn  
- **Deployment:** Streamlit  

---

## Dataset

The project uses the BX-Books dataset, which contains:

- Book metadata  
- User information  
- Book ratings  

Dataset size:

- Books: 271,360  
- Users: 278,858  
- Ratings: 1,149,780  

After preprocessing:

- Final dataset size: **58,586 ratings**

---

## Data Preprocessing

### Filtering Strategy

To improve recommendation quality:

- Only active users with **more than 200 ratings** were selected  
- Only books with **at least 50 ratings** were retained  

### Data Processing Steps

- Merged books and ratings datasets  
- Filtered active users  
- Filtered popular books  
- Built user-book interaction matrix  

These steps improved recommendation accuracy and reduced noise.

---

## Modeling

This project uses collaborative filtering based on user behavior.

### Pivot Table

A user-book matrix was created:

- Rows → Books  
- Columns → Users  
- Values → Ratings  

### Similarity Computation

Book similarity was calculated using:

- **Cosine Similarity**

The system recommends books based on similar rating patterns.

---

## Results

The recommendation engine generates meaningful suggestions.

Example:

Input: **Harry Potter and the Sorcerer's Stone**

Recommendations:

- Harry Potter and the Chamber of Secrets  
- Harry Potter and the Prisoner of Azkaban  
- Harry Potter and the Goblet of Fire  
- Harry Potter and the Order of the Phoenix  
- A Time to Kill  

This demonstrates effective collaborative filtering performance.

---

## Deployment

The pivot table and similarity matrix were saved using pickle.

The Streamlit application allows users to:

- Select a book  
- Receive 5 similar recommendations  

---

## Conclusion

This project demonstrates how collaborative filtering can be applied to large-scale recommendation systems.

It highlights the importance of user interaction data and similarity-based modeling in building real-world recommendation engines.

---

## How to Run Locally

git clone https://github.com/enesbayraktar61/book-recommendation-system-ml.git

cd book-recommendation-system-ml
pip install -r requirements.txt
streamlit run app.py

---

