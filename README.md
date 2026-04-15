# Netflix Recommendation System

## Overview
This project focuses on building a recommendation system for Netflix content using user and item-based approaches. The goal is to suggest relevant movies or shows based on viewing patterns and similarities between users or content.

## Objective
- Analyze Netflix dataset to understand user preferences and content distribution  
- Build a recommendation system using similarity-based methods  
- Suggest relevant titles to users based on historical interactions  

## Dataset
The dataset used is: https://drive.google.com/drive/folders/19tPXeahHeEbEeLtuZxrXNyK2R-_4-XYq?usp=sharing

## Data Preprocessing
- Handled missing values in key columns  
- Converted categorical features into usable formats  
- Cleaned and standardized text data  
- Extracted relevant features for similarity computation  

## Approach

### Content-Based Filtering
- Recommendations based on similarity between content  
- Used features such as genre, description, and cast  
- Applied text vectorization techniques (e.g., TF-IDF)  
- Computed similarity using cosine similarity  

### Similarity Computation
- Created feature vectors for each title  
- Calculated similarity scores between items  
- Recommended top similar titles  

## Results
- Successfully generated relevant recommendations based on content similarity  
- Similar titles share common genres, themes, or cast members  
- Model performs well for content discovery use cases  

## Business Insights
- Content-based recommendations help improve user engagement  
- Personalized suggestions can increase watch time  
- Similarity-based systems are effective when user interaction data is limited  

## Tech Stack
- Python  
- Pandas, NumPy  
- Scikit-learn  
- NLP techniques (TF-IDF)  
