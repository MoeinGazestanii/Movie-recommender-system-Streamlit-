## 🚀 Live Demo
Streamlit App:
### https://movie-recommender-app-moein-gazestani.streamlit.app/

# 🎬 Movie Recommender System (Streamlit App with Live Demo)
#### You can watch a short video demonstration of the website in action below:
<p align="center">
  <video src="https://github.com/user-attachments/assets/d83ab611-f2ab-402e-a8aa-8fee7b052c82" width="100%" controls></video>
</p>


This project is an interactive Movie Recommender System built with Streamlit, combining:

###  Content-based filtering (genre similarity)

###  Popularity-based recommendations

###  Hybrid XGBoost model (experimental)

#### The app allows users to explore movies, get recommendations, and interact with different recommendation strategies.

## Run with Docker

```
docker build -t movie-recommender .
docker run -p 8501:8501 movie-recommender
```

Then open http://localhost:8501

![App screenshot](Screenshot.png)

docker run -p 8501:8501 YOURUSERNAME/movie-recommender


##  Features
### 🎞 Similar Movies

Select a movie you like

Get recommendations based on genre similarity

Optional YouTube trailer links


### 🔥 Popular Movies

Filter by genre

Sort by:

Most Rated

Newly Released


### 🤖 Hybrid Recommendations (XGBoost)

Select 3–5 favorite movies

Model ranks unseen movies using:

User-based similarity

Item-based similarity

Popularity score

Interactive 👍 / 👎 feedback buttons


##  Tools

Python

Streamlit

Pandas / NumPy

Scikit-learn

XGBoost


### ⚠️ Notes

The hybrid recommendation tab is under active improvement and should be interpreted as a prototype rather than a production-ready system. The application was optimized to work reliably on Streamlit Cloud, with careful handling of caching and file paths.


---
**Author:** Moein Gazestani
