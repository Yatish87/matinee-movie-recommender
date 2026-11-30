<div align="center">

# 🎬 Matinee.
### *Discover cinema worth your evening.*

**An editorial-grade movie discovery platform & end-to-end machine learning laboratory spanning Hollywood, Bollywood, and Punjabi cinema.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-1B3B2B?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0%2B-C85A32?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML%20Pipeline-1B3B2B?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Catalog](https://img.shields.io/badge/Catalog-10%2C782%20Films-C85A32?style=flat-square)](#the-catalog)
[![Ratings](https://img.shields.io/badge/User%20Ratings-105%2C339-1B3B2B?style=flat-square)](#the-catalog)

</div>

---

## ✨ About Matinee

Most movie recommenders feel either like cluttered spreadsheets or generic dark-mode templates skewed almost entirely toward Hollywood. **Matinee** was built to bridge both worlds:

1. **A Human-Centered Editorial Web App (`web_app.py`):** Inspired by *MUBI* and *The Criterion Collection*, Matinee pairs warm ivory paper tones (`#F8F6F1`), deep forest green (`#1B3B2B`), and terracotta accents (`#C85A32`) with distraction-free discovery—letting users explore films across **Hollywood**, **Bollywood (Hindi)**, and **Punjabi** cinema without a single line of technical clutter on screen.
2. **A Comprehensive ML Laboratory (`main.py`):** Under the hood sits a full, modular machine-learning pipeline benchmarking **Regression**, **Classification**, **Artificial Neural Networks (ANN)**, **Clustering**, **Association Rule Mining (Apriori)**, and **TF-IDF Cosine Similarity** across more than 105,000 ratings.

---

## 🎞️ The Catalog

Matinee blends global classics with regional South Asian favorites so searches like *Lagaan*, *3 Idiots*, *Carry On Jatta*, *Angrej*, or *Interstellar* return culturally and stylistically relevant recommendations:

| Cinema Industry | Language Code | Films Indexed | Highlights |
| :--- | :---: | :---: | :--- |
| **Hollywood & Global** | `en` | **10,327** | *The Shawshank Redemption, Pulp Fiction, Interstellar, The Matrix, Inception* |
| **Bollywood** | `hi` | **280** | *Lagaan, Swades, 3 Idiots, Andhadhun, Dangal, Zindagi Na Milegi Dobara* |
| **Punjabi Cinema** | `pa` | **175** | *Angrej, Carry On Jatta, Qismat, Chal Mera Putt, Jatt & Juliet, Ardaas* |
| **Total Catalog** | — | **10,782** | Backed by **105,339** user ratings & live metadata/poster resolution |

---

## 🌟 Key Highlights

### 🖥️ Editorial Discovery Experience (`web_app.py`)
- **Asymmetric Split Hero & Editor's Pick:** Showcases a curated daily spotlight film alongside instant title search and cinema tabs (`All`, `Hollywood`, `Bollywood`, `Punjabi`).
- **Context-Aware Recommendations:** Combines `overview + genres + cast + director + language + industry` inside a `TfidfVectorizer` & `cosine_similarity` engine so regional queries stay grounded in their cultural context.
- **Interactive Film Dossier:** Clicking any poster opens a slide-over detail drawer featuring synopsis, director, cast, runtime, fallback editorial SVG artwork, and a **"More like this"** rail.

### 🧠 Machine Learning Pipeline (`main.py`)
- **Data Preprocessing:** Missing-value cleaning, relational integration, feature engineering (`release_year`, one-hot genre encoding), active-user/movie filtering (`> 50` ratings), `StandardScaler` / `MinMaxScaler` scaling, and stratified splitting.
- **Regression & ANN Regressors:** Simple Linear, Multiple Linear, Polynomial (`deg=2`), Ridge (`L2`), Lasso (`L1`), and `MLPRegressor` (`ReLU`, `Logistic`, `Tanh`) evaluated on **RMSE**, **MAE**, **Pearson $r$**, and **$R^2$**.
- **Classification & ANN Classifiers:** Logistic Regression, Decision Trees (`Entropy` & `Gini`), Random Forest, Naïve Bayes, K-Nearest Neighbours (`K=15`), Support Vector Machine (`SVM`), and `MLPClassifier` evaluated on **Accuracy**, **Sensitivity**, **Specificity**, **Precision**, and **F1-Score**.
- **Unsupervised Clustering:** `k-Means`, Hierarchical (`AgglomerativeClustering`), and Density-Based (`DBSCAN`) segmentation of viewer rating behavior.
- **Association Rule Mining:** Both **Naïve** frequent itemset generation and the **Apriori** algorithm extracting high-confidence, high-lift watch patterns (*"Viewers who loved X also loved Y"*).
- **Automated Visualization:** Exports publication-ready model comparison charts (`data_overview.png`, `regression_comparison.png`, `classification_comparison.png`, `movie_clusters.png`) into `outputs/`.

---

## 🗂️ Repository Architecture

```text
matinee-movie-recommender/
├── web_app.py                        # Flask server powering the Matinee UI & REST API
├── main.py                           # CLI ML laboratory (training, evaluation & plots)
├── requirements.txt                  # Python dependencies
├── README.md                         # Project documentation
│
├── templates/
│   └── index.html                    # Editorial HTML layout
├── static/
│   ├── styles.css                    # Warm ivory, forest green & terracotta theme
│   └── app.js                        # Autocomplete, industry filters & detail drawer
│
├── src/movie_recommender/
│   ├── __init__.py
│   ├── preprocessing.py              # Cleaning, integration, scaling & train/test split
│   ├── regression.py                 # Linear, Polynomial, Ridge, Lasso & ANN regressors
│   ├── classification.py             # Logistic, Trees, RF, NB, K-NN, SVM & ANN classifiers
│   ├── clustering.py                 # k-Means, Hierarchical & DBSCAN clustering
│   ├── association_rules.py          # Naive & Apriori frequent itemset & rule mining
│   ├── recommender.py                # Supervised user-recommendation ranking
│   ├── visualization.py              # Matplotlib & Seaborn evaluation plots
│   ├── catalog_builder.py            # Multi-industry catalog & TF-IDF artifact builder
│   └── web_service.py                # Film discovery, caching & similarity backend
│
├── scripts/
│   └── expand_catalog.py             # Utility to enrich catalog & rebuild .pkl artifacts
├── data/
│   ├── movies.csv                    # Base movie titles & genres
│   ├── ratings.csv                   # 105,339 user-movie ratings
│   ├── movies_catalog.csv            # Unified Hollywood, Bollywood & Punjabi catalog
│   ├── metadata_cache.json           # Cached posters, synopses, directors & cast
│   └── similarity_artifacts.pkl      # Precomputed TF-IDF & cosine similarity matrices
└── tests/
    └── test_recommender.py           # Automated pytest verification suite
```

---

## 🚀 Quick Start

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/YOUR_USERNAME/matinee-movie-recommender.git
cd matinee-movie-recommender
pip install -r requirements.txt
```

### 2. Launch the Matinee Web App
```bash
python3 web_app.py
```
Then visit **[http://127.0.0.1:8502](http://127.0.0.1:8502)** in your browser.

### 3. Run the Full ML Pipeline (CLI)
Train and benchmark all models, print top recommendations for a target user, and generate comparison charts in `outputs/`:
```bash
python3 main.py --scaling standardization --activation relu --user-id 1 --top-n 5
```

| Flag | Options | Default | Description |
| :--- | :--- | :---: | :--- |
| `--scaling` | `standardization`, `normalization` | `standardization` | Feature scaling strategy |
| `--activation` | `relu`, `logistic`, `tanh` | `relu` | Hidden-layer activation for ANN models |
| `--user-id` | Any active user ID (`int`) | `1` | Target user for personalized recommendations |
| `--top-n` | `int` | `5` | Number of recommended films to display |
| `--skip-plots` | Flag | `False` | Skip generating PNG plots in `outputs/` |

### 4. Run Tests
```bash
pytest -v
```

---

## 🔌 REST API Reference

| Method & Endpoint | Description |
| :--- | :--- |
| `GET /` | Renders the Matinee editorial web interface |
| `GET /api/home` | Fetches the Editor's Pick spotlight and curated cinema rails |
| `GET /api/movies?industry=All&genre=All&q=&limit=16` | Filters films by cinema industry, genre, and search text |
| `GET /api/search?q=<query>&industry=All&limit=8` | Fast title autocomplete across all 10,782 films |
| `GET /api/recommend/<movie_id>?limit=16` | Returns ranked similar films for a chosen title |
| `GET /api/movie/<movie_id>` | Returns full movie dossier (cast, director, synopsis) + *"More like this"* |
| `GET /api/poster/<movie_id>` | Redirects to resolved poster artwork or renders an editorial SVG poster |

---

<div align="center">
  <sub>Built with Python, Flask, and scikit-learn • Designed for lovers of world, Indian, and Punjabi cinema.</sub>
</div>
