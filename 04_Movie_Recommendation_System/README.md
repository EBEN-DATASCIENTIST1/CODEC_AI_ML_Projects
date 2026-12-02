# Movie Recommendation System

## Project Overview

This project implements a Movie Recommendation System using the MovieLens Latest Small dataset. It uses two recommendation techniques: Content-Based Filtering and Collaborative Filtering to suggest movies to users.

## Dataset

**Source:** [MovieLens Latest Small Dataset](https://grouplens.org/datasets/movielens/latest/)

- 9,742 movies
- 100,836 ratings
- 610 users
- Movie genres and user rating information

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow

1. Data Loading and Exploration
2. Exploratory Data Analysis (EDA)
3. Data Preparation
4. Content-Based Recommendation System
5. Collaborative Filtering Recommendation System
6. Testing Recommendations
7. Model Comparison
8. Saving Model Artifacts

## Recommendation Techniques

### 1. Content-Based Filtering

This technique recommends movies based on similarities in their genres.

- Used TF-IDF Vectorization to convert movie genres into numerical features.
- Used Cosine Similarity to measure similarities between movies.
- Generated recommendations based on a selected movie.

**Example:** Given _Toy Story (1995)_, the system recommends movies such as _Antz (1998)_, _Toy Story 2 (1999)_, and _Monsters, Inc. (2001)_.

### 2. Collaborative Filtering

This technique recommends movies based on the preferences of users with similar rating patterns.

- Created a User-Item Rating Matrix.
- Calculated user similarities using Cosine Similarity.
- Selected the 10 most similar users.
- Generated recommendations using similarity-weighted ratings.
- Excluded movies already rated by the selected user.

**Example:** Generated five personalized movie recommendations for User 1.

## Model Comparison

| Method                  | Recommendation Basis     |
| ----------------------- | ------------------------ |
| Content-Based Filtering | Movie genres and content |
| Collaborative Filtering | Similar users' ratings   |

### Advantages and Limitations

**Content-Based Filtering**

- Advantage: Works without requiring other users' ratings.
- Limitation: May recommend similar types of movies repeatedly.

**Collaborative Filtering**

- Advantage: Provides personalized recommendations based on user preferences.
- Limitation: Requires sufficient user rating data.

## Saved Model Artifacts

The following artifacts were saved using Joblib:

- `tfidf_vectorizer.pkl`
- `movie_similarity.pkl`
- `user_similarity.pkl`
- `user_item_matrix.pkl`
- `movies.csv`

## Conclusion

This project demonstrates how recommendation systems can use movie content and user preferences to generate relevant movie suggestions. Both content-based filtering and collaborative filtering were implemented and tested successfully.

The project provided practical experience in data preprocessing, exploratory data analysis, TF-IDF vectorization, cosine similarity, and recommendation system development.
