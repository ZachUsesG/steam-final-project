# Predicting Profitable Game Development Opportunities on Steam

DATA 144 / EDUC 244 (Data Mining and Analytics), UC Berkeley, Fall 2026: final project.

**Team:** Shuang Bryce Wu, Zach Darush Makari, Nomin-Erdene Batchuluun, Iris Li, Hanna Doan Tran

## Research question
Can a game's price, release year, platforms, genres, and gameplay features predict whether it reaches **50,000+ estimated owners** on Steam? And which genre and price segments look like the best opportunities for indie developers?

## Data
- Source: [Steam Games Dataset 2025 (Kaggle, artermiloff)](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset), snapshot through March 2025.
- 89,618 raw records → **62,586 games** after removing non-games, unavailable ownership estimates, and games released after 2023 (recent releases haven't had time to reach 50K owners).
- Target: `popular = 1` if estimated owners ≥ 50,000 (**17.9%** of games).
- 22 features: price, release year, Windows/Mac/Linux, 12 genre flags, 5 gameplay categories. Reviews, playtime, player counts, and ownership are **excluded** from features to avoid leakage.
- Split: stratified random 80/20 (`random_state=42`): 50,068 train / 12,518 test.

## Repository structure
```
steam_final_project/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── part1_data_cleaning.ipynb          # Bryce: cleaning, target, EDA, train/test split
│   ├── part2_baseline_logreg.ipynb        # Hanna: naive baseline + logistic regression
│   ├── part3_tree_forest.ipynb            # Iris: decision tree + random forest
│   ├── part4_feature_experiment.ipynb     # Nomin: basic vs. genre/gameplay features, gradient boosting
│   └── part5_evaluation_insights.ipynb    # Zach: model comparison, importance, opportunities
├── data/
│   ├── steam_cleaned.csv                  # from Part 1
│   ├── steam_train.csv
│   ├── steam_test.csv
│   └── predictions/                       # one row per test game, same order as steam_test.csv
│       ├── part2_test_predictions.csv
│       ├── part3_test_predictions.csv
│       └── part4_test_predictions.csv
└── outputs/
    ├── part1/                             # EDA figures
    └── part5/                             # results table, ROC/PR curves, importance, opportunity heatmap
```

## How to run
1. `pip install -r requirements.txt`
2. Part 1 was run on Kaggle (reads the raw dataset from `/kaggle/input`). Its outputs are already in `data/`.
3. Parts 2–4 train models on `data/steam_train.csv` and write test-set predictions to `data/predictions/`.
4. Part 5: run `notebooks/part5_evaluation_insights.ipynb` from the `notebooks/` folder. It loads every prediction file it finds, checks that rows line up with `steam_test.csv`, and saves figures to `outputs/part5/`.

## Results (test set, 12,518 games)
| Model | ROC-AUC | PR-AUC |
|---|---|---|
| Baseline: always guess 17.9% | 0.50 | 0.18 |
| Baseline: genre success rate | 0.67 | 0.31 |
| Logistic regression | 0.77 | 0.47 |
| Decision tree | 0.78 | 0.51 |
| Gradient boosting | 0.80 | 0.55 |
| Random forest | **0.81** | **0.56** |

All models use `class_weight="balanced"`. Gradient boosting (Part 4) uses 19 features (no platform flags); the others use all 22.

## Limitations
Ownership is an estimated range, not sales or profit; price is the current listed price, not launch price; this is a single March 2025 snapshot with a random (not time-based) split.
