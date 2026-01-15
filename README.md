# cine-match-movie-recommender
AI based movie recommender system
# 🎬 CineMatch – Movie Recommendation System

CineMatch is a simple **content-based movie recommendation system** that suggests
movies similar to a user’s choice based on plot descriptions.

The idea behind CineMatch is straightforward:
> *If you liked a movie, you’ll probably enjoy movies with similar stories.*

This project focuses on explaining **how recommendations work**, not just showing results,
which makes it ideal for learning, demos, and academic projects.

🔗 Live Demo (Frontend): [https://cine-match-c75029ed.base44.app/home](https://cine-match-c75029ed.base44.app/recommendations)

---

## ✨ What This Project Does

- Takes a movie name as input from the user
- Analyzes movie descriptions (overviews)
- Finds similar movies using text similarity
- Recommends the top matching movies
- Visually explains *why* those movies were recommended

---

## 🧠 How the Recommendation System Works

1. Each movie’s **overview** is converted into numerical form using **TF-IDF**.
2. **Cosine similarity** is used to measure how close two movies are in meaning.
3. Movies with the highest similarity scores are recommended.
4. The system is **case-insensitive**, so inputs like `Avatar`, `avatar`, or `AVATAR` all work.

This approach does not require user ratings and works purely on movie content.

---

## 📊 Visual Explanation

To make the system easier to understand, visualizations are included:

- **Bar Chart**
  - Shows similarity scores between the input movie and recommended movies.
- **Heatmap**
  - Displays pairwise similarity between the input movie and its recommendations.

These visuals help explain *why* a particular movie was suggested.

---

## 📂 Dataset Used

**TMDB 5000 Movie Dataset**  
Source: https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata

Key columns used:
- `title`
- `overview`

---

## 🛠️ Tech Stack

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

Frontend (reference):
- Web-based UI (CineMatch site)

---

## ▶️ How to Run the Project

1. Open the notebook in **Google Colab**
2. Upload `tmdb_5000_movies.csv`
3. Run all cells
4. Enter a movie name when prompted

Example:
```text
Enter a movie title: avatar
