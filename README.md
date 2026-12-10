# 🎬 Movie Recommendation System

A content-based movie recommender that suggests similar films using **TF-IDF** text similarity, combined with live posters and details from **TMDB**. It has a **FastAPI** backend and a **Streamlit** frontend.

## Features

- 🔍 **Search** any movie with live suggestions as you type
- 🎯 **"Because you liked..." recommendations** based on TF-IDF similarity over about 45K movies
- 🎭 **Same-genre recommendations** pulled from TMDB
- 🏠 **Home feed** of trending, popular, top-rated, now-playing or upcoming movies
- 🖼️ Poster grid with an adjustable number of columns, and a detail page for each movie

## How It Works

1. **Offline (notebook):** movie metadata (`movies_metadata.csv`, about 45K films) is cleaned, the text fields (overview, genres, tagline and so on) are vectorised with TF-IDF, and the results are saved as pickles (`df.pkl`, `indices.pkl`, `tfidf_matrix.pkl`, `tfidf.pkl`).
2. **Backend (`main.py`):** FastAPI loads the pickles at startup, works out the closest movies by cosine similarity, and adds posters and details from the TMDB API.
3. **Frontend (`app.py`):** Streamlit calls the backend and shows the results as a clickable poster grid.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/home` | Home feed by category (trending, popular, ...) |
| GET | `/tmdb/search` | Search TMDB for movies |
| GET | `/movie/search` | Search bundle: movie details plus TF-IDF and genre recommendations |
| GET | `/movie/id/{tmdb_id}` | Full details for one movie |
| GET | `/recommend/tfidf` | Content-based recommendations for a title |
| GET | `/recommend/genre` | Same-genre recommendations from TMDB |

Interactive docs are available at `/docs` when the backend is running.

## Tech Stack

**Backend:** Python 3.11 · FastAPI · Uvicorn · httpx · scikit-learn · pandas · NumPy · SciPy
**Frontend:** Streamlit · requests
**Data:** TMDB API · movies metadata dataset

## Project Structure

```
├── main.py                 # FastAPI backend
├── app.py                  # Streamlit frontend
├── movies.ipynb            # Data cleaning and TF-IDF model building
├── movies_metadata.csv     # Movie dataset
├── df.pkl, indices.pkl, tfidf.pkl, tfidf_matrix.pkl   # Saved model files
├── requirements.txt
└── runtime.txt             # Python version for deployment
```

## Run It Locally

1. **Get a free TMDB API key** at https://www.themoviedb.org/settings/api
2. **Set up:**
   ```bash
   git clone https://github.com/Ishitbarman/Movie-Recommendation_System.git
   cd Movie-Recommendation_System
   python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   echo "TMDB_API_KEY=your_key_here" > .env
   ```
3. **Start the backend:**
   ```bash
   uvicorn main:app --reload --port 8000
   ```
4. **Start the frontend** (in a second terminal). First set `API_BASE` in `app.py` to `http://127.0.0.1:8000`, then run:
   ```bash
   streamlit run app.py
   ```

> Never commit your `.env` file. It is already listed in `.gitignore`.
