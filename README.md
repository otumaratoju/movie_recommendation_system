# movie_recommendation_system
# Movie Recommendation System

This project explores different approaches to building a **Movie Recommendation System** using the **MovieLens 100k dataset**.  


##  Project Overview
Recommendation systems are widely used in platforms like Netflix, Amazon, and Spotify.  
They work by analyzing patterns in user behavior to suggest items that the user is most likely to enjoy.

In this project, I implemented three different collaborative filtering methods:

1. **User-Based Collaborative Filtering**  
   - Finds users with similar tastes.  
   - Recommends movies that those similar users have enjoyed.

2. **Item-Based Collaborative Filtering**  
   - Finds movies that are similar to the ones a user already liked.  
   - Recommends those similar movies.  

3. **Matrix Factorization (SVD)**  
   - Decomposes the user-item rating matrix into hidden "latent factors."  
   - Captures patterns like genre preferences to make predictions.  


##  Tech Stack
- **Python**
- **Pandas** – for data manipulation  
- **NumPy** – for numerical operations  
- **Scikit-learn** – for similarity metrics and SVD  
- **Jupyter Notebook** – for implementation and experimentation  

## Dataset
The project uses the **MovieLens 100k dataset** (`u.data`, `u.item`).  
- Ratings file: `u.data` → contains user IDs, movie IDs, ratings, and timestamps.  
- Movies file: `u.item` → contains movie titles, release dates, and genres.  

Dataset source: [MovieLens 100k](https://grouplens.org/datasets/movielens/100k/)


##  How It Works
1. Load and preprocess the dataset.  
2. Build a **User-Item Matrix** (users as rows, movies as columns, ratings as values).  
3. Apply different recommendation strategies:  
   - User-based similarity (cosine similarity between users).  
   - Item-based similarity (cosine similarity between items).  
   - Matrix factorization (Truncated SVD).  
4. Generate movie recommendations for a given user.  
5. Evaluate recommendation quality using **Precision@K** (for selected users).  





