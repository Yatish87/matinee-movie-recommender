# Matinee — Movie Recommendation System

A curated movie recommendation system spanning **Hollywood**, **Bollywood (Hindi)**, and **Punjabi** cinema, featuring both an editorial web interface and a full Python machine-learning pipeline.

## Project Structure
```text
├── web_app.py                  # Flask web server (Matinee UI)
├── templates/index.html        # Editorial frontend template
├── static/                     # Modular CSS & JS
├── main.py                     # CLI ML pipeline (preprocessing, training, evaluation, plots)
├── scripts/expand_catalog.py   # Catalog builder & similarity artifact generator
├── src/movie_recommender/      # Core recommendation & ML modules
├── data/                       # Dataset & precomputed similarity artifacts
└── tests/test_recommender.py   # Automated pytest suite
```

## Quick Start

Install dependencies:
```bash
pip install -r requirements.txt
```

Launch the web interface (`http://127.0.0.1:8502`):
```bash
python3 web_app.py
```

Run the CLI ML pipeline & generate evaluation plots in `outputs/`:
```bash
python3 main.py --scaling standardization --activation relu --user-id 1 --top-n 5
```

Run tests:
```bash
pytest -v
```
