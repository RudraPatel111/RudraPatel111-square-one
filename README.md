# Square One: Task 1 (Chess Elo Prediction)

**Name:** Rudra Patel
**Roll number:** [your roll number]

## Overview

This repository contains my solution for Task 1 of the IITG.ai Square One recruitment (predicting the White and Black Elo of each chess game). Task 2 (the bonus) was not attempted.

Everything is in `task1/solution.ipynb`, which runs top to bottom. It uses Python, NumPy, Pandas, Matplotlib, Seaborn, scikit-learn and LightGBM.

## Approach

1. **EDA:** checked dtypes, missing values, duplicate `game_id`s, the different spellings in `result` and `time_control`, the mixed types in `num_moves`, and the Elo distributions.
2. **Cleaning:**
   - Removed duplicate games by `game_id`.
   - Converted Elo to numbers and dropped training rows with impossible ratings (below 400 or above 3500).
   - Normalised `result` into white, black, draw or unknown.
   - Rebuilt `num_moves` from the move string.
   - Split `time_control` into base time and increment, and grouped it into bullet, blitz, rapid and classical.
   - No test rows were dropped.
3. **Features:** built from `moves_san` using plain string parsing: game length, whether it ended in mate, first capture, and for each side separately the number of captures, checks, promotions and queen moves (including early ones), castling and when it happened, piece-type move counts, and how common the opening is.
4. **Model:** one LightGBM regressor for each of `white_elo` and `black_elo`, trained with an L1 (MAE) objective to match the metric. Early stopping on a seeded 80/20 split (seed 42).
5. **Predictions:** clipped to the range 400 to 3500 and rounded.

## Results (validation MAE)

| Target | Median baseline | LightGBM |
|---|---|---|
| white_elo | [baseline MAE] | [model MAE] |
| black_elo | [baseline MAE] | [model MAE] |

## Files

- `task1/solution.ipynb`: full notebook (EDA, cleaning, features, model)
- `task1/submission.csv`: predictions (14,732 rows, columns `id,elo`)
- `task1/requirements.txt`: library versions

## Notes

[Optional: add a line here about using AI assistance if you want to, for example "I used an AI assistant to help write and debug code while building this solution."]