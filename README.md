# CS771 Mini-Project 1 — submission

| File | What it is |
|---|---|
| `notebook.ipynb` | Parts 0–5, runs top to bottom (needs the professor's package: see its Cell 1) |
| `kanpur_hourly_clean.csv` | Part 0 cleaned Kanpur hourly table with a `flag` column (no gap filling) |
| `forecast.py`, `model_arrays.npz`, `bihar_stations.csv` | Part 5 forecast function and the fitted model (plain numpy arrays) |
| `outputs/` | tables and figures produced by the notebook |

Final model: equal-weight blend of a standardised ridge, a log ridge (smearing correction) and extra trees on the change from
the issue-time reading (trees also trained on issue times 10:00–14:00), mixed with 10% persistence;
58 features in 5 groups.

Validation (every station x every 12:00 target 1 Sep – 30 Nov 2024, 42,588 rows):
RMSE 28.18, MAE 15.81 µg/m³ (persistence 32.75 / 17.47;
ridge baseline 29.58 / 18.16).

Check the submission from the professor's package folder: `python starter/check_submission.py <this folder>`.
The November RMSE printed by the checker is in-sample (the model was refitted through 30 Nov), not a test score.
