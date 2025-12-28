# NBA Playstyle Analysis and Prediction

This project analyzes NBA team and player playstyle data using a combination of
unsupervised learning, supervised machine learning, and temporal modeling.
The goal is to understand how offensive tendencies evolve over time and to
predict future outcomes at both the player and team level.

The project was developed as part of a Creative Inquiry at Clemson University and
focuses on real NBA play-by-play, play type, and box score data.

---

## Project Objectives

The project addresses the following questions:

- How do NBA offensive playstyles change over time at the league and team level?
- Can teams be clustered by offensive tendencies using unsupervised learning?
- Can player offensive roles be learned and predicted across seasons?
- Which team-level features best predict next-season win percentage?
- How does shot selection (e.g., three-point rate, isolation usage) relate to success?

---

## Data Sources

This project uses three primary datasets:

1. **Play-by-Play Data (PBP)**  
   Season-level NBA play-by-play event data, used to derive
   team pace, event counts, and action diversity.

2. **NBA Play Type Data**  
   Player-level play type statistics (e.g., isolation, spot-up, pick-and-roll)
   including frequency and efficiency metrics.

3. **Box Score Statistics**  
   Traditional per-game box score stats used for team and player performance metrics.

All datasets are used for academic purposes only.

---

## Repository Contents

- `main.ipynb`  
  Main Jupyter notebook containing the full data pipeline:
  - Data loading and cleaning
  - Feature engineering
  - Unsupervised clustering
  - Supervised prediction models
  - Visualizations and analysis

- `FinalReport_macaste.pdf`  
  Written semester report describing methodology, results, and conclusions.

- `NBA_Playstyle_Project_Presentation.pptx`  
  Final presentation summarizing findings and visual results.

- `merged_team_dataset.csv`  
  Merged team-level dataset containing engineered features used for
  next-season win percentage prediction.

---

## Methods Overview

### Unsupervised Learning
- K-Means clustering is used to group teams and players by offensive playstyle.
- PCA is applied for visualization and dimensionality reduction.
- Player role clusters are learned based on play type usage and efficiency.

### Supervised Learning
- **Player Role Prediction**  
  Random Forest and XGBoost models predict a player’s offensive role in the
  following season based on current-season statistics.

- **Team Win Percentage Prediction**  
  A Random Forest regression model predicts next-season team win percentage
  using team-level playstyle and performance features.

Temporal (season-based) splits are used to avoid data leakage.

---

## Key Results

- Offensive roles learned via clustering align with intuitive basketball roles
  (primary scorers, off-ball shooters, role players, etc.).
- Team scoring volume and turnover rate are the most important predictors of
  future win percentage.
- Three-point rate and offensive diversity contribute meaningfully but are
  secondary to overall scoring efficiency.
- Models achieve moderate predictive performance, reflecting the inherent
  uncertainty in sports outcomes.

---

## How to Run

1. Clone the repository
2. Open `main.ipynb`
3. Run the notebook cells sequentially from top to bottom (skip cells that merge dataset)

All required data for analysis is already included.

---

## Tools and Libraries

- Python
- pandas, numpy
- scikit-learn
- xgboost
- matplotlib, seaborn

---

## Author

Mason Castellan
Clemson University  

---

## Notes

This repository is intended for academic and educational use.
