# Spotify Exploratory Visual Analysis

## Overview
This project performs an exploratory visual analysis of a Spotify tracks dataset containing approximately 114,000 songs across a wide range of genres. The goal is to identify patterns and relationships between audio features (energy, danceability, valence, duration) and song popularity.

## Dataset
**Source:** [Spotify Tracks Dataset — Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)

The dataset includes the following key attributes:
- `popularity` — Spotify popularity score (0–100)
- `energy` — Intensity and activity of a track (0–1)
- `danceability` — How suitable a track is for dancing (0–1)
- `valence` — Musical positivity of a track (0–1)
- `duration_ms` — Track duration in milliseconds
- `track_genre` — Genre of the track
- `tempo`, `loudness`, `acousticness`, `speechiness`, and more

## Questions Explored

### Breadth Questions
| # | Question |
|---|----------|
| Q1 | Is there a relationship between a song's energy and its popularity? |
| Q2 | Does danceability correlate with popularity? |
| Q3 | Is there a pattern in song duration across genres? |
| Q4 | Does a song's mood (valence) affect its popularity? |

### Follow-up Questions
| # | Question |
|---|----------|
| Q1.1 | Does the energy-popularity relationship differ by genre? |
| Q1.2 | Which genres have the highest average energy? |
| Q2.1 | Are the most danceable songs also the most energetic? |
| Q2.2 | Which genres score highest in danceability? |
| Q3.1 | How does duration vary across short vs long genre types? |
| Q3.2 | Do shorter songs tend to score higher in popularity? |
| Q4.1 | Which genres have the highest and lowest average valence? |
| Q4.2 | Are happier songs more danceable? |

## Files
- `spotify_analysis.ipynb` — Main analysis notebook with all visualizations and interpretations
- `dataset.csv` — Spotify tracks dataset

## Requirements
Install dependencies with:
```bash
pip install pandas matplotlib seaborn
```

## How to Run
1. Clone the repository
2. Place `dataset.csv` in the same folder as the notebook
3. Open `spotify_analysis.ipynb` in VS Code or Jupyter
4. Run all cells

## Key Findings
- No single audio feature strongly predicts popularity on its own
- Danceability shows a slightly stronger association with popularity than energy
- High-energy genres (metal, grindcore) are among the least popular despite intense sonic characteristics
- The optimal song duration for popularity appears to be between 150–300 seconds
- Genre is a strong predictor of emotional tone (valence)
