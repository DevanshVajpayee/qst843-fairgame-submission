# QST843 FairGame: Measuring referee decisions in football

Final submission, stage 1 (Part A, Q1 to Q5) and stage 2 (ML-1 to ML-5) in one notebook.

## Files
- `QST1-FairGame-Measuring-Referee-Decisions-in-Football.ipynb`: the combined notebook, with every cell run and its outputs saved.
- `FairGame-Report.pdf`: the written report.

## Data
- Transfermarkt match data (via the dcaribou/transfermarkt-datasets project).
- StatsBomb open data (github.com/statsbomb/open-data), used only for foul-based questions. It covers a limited set of competitions and seasons.

## Re-running
Open the notebook in JupyterLab on a Dataproc cluster with PySpark, then choose Restart Kernel and Run All Cells. The notebook reads its tables from the team's Cloud Storage bucket, so you need access to that bucket.
