# <p align="center">Netflix SQL Analysis Project</p>
<p align="center">
  <img src="https://i.ibb.co/Q81WwRN/92399716.jpg" alt="Netflix Banner"/>
</p>

## Tools Used  
- Excel  
- MySQL  
- Tableau  

## Dataset  
The dataset used contains details of Netflix shows and movies, including title, release year, genre, IMDB score, and age certification.  

## Problem Statement  
Netflix has a huge collection of movies and shows. With thousands of records, it becomes challenging to extract useful insights directly. This project aims to analyze the dataset using SQL and visualize findings in Tableau to uncover patterns and trends.  

## Approach  
1. **Data Cleaning & Preparation** – The dataset was first cleaned and loaded into MySQL.  
2. **SQL Analysis** – Queries were written to analyze content based on ratings, genres, age certifications, and release years.  
3. **Visualization** – The results were visualized in Tableau for better understanding and presentation.  

## Key Insights  
- **Top & Bottom Ranked Titles:** Analysis of highest and lowest-rated shows/movies based on IMDB scores.  
- **Content by Decade:** Distribution of shows and movies across different decades, showing a strong increase after the 2000s.  
- **Age Certifications:** Impact of age certifications on ratings and distribution of content.  
- **Popular Genres:** Comedy, Drama, and Documentary emerged as the most common genres overall.  

## Example SQL Queries  
```sql
-- Top 10 Movies based on IMDB Score
SELECT title, type, imdb_score
FROM titles
WHERE type = 'MOVIE'
ORDER BY imdb_score DESC
LIMIT 10;

-- Count of Movies/Shows by Decade
SELECT CONCAT(FLOOR(release_year/10)*10, 's') AS decade,
       COUNT(*) AS count
FROM titles
WHERE release_year >= 1940
GROUP BY decade
ORDER BY decade;
