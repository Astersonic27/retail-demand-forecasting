# Step 1: Project Setup

## Goal
Prepare a clean, reproducible project before writing any model code.

## What I did
- Installed Python and Git
- Created a virtual environment (venv) to keep this project's libraries separate
- Organized folders by purpose: raw data, processed data, notebooks, source code, docs
- Listed the libraries in requirements.txt and installed them with pip
- Added a .gitignore so the venv and large data files are not uploaded to GitHub
- Downloaded the Kaggle "Store Item Demand Forecasting Challenge" dataset
- Verified the data loads correctly with pandas

## Key concept
Time-series data must be split by time, not randomly. A random split lets the
model see future data while training (data leakage) and gives unrealistic results.

## Result
The data loads with shape (913000, 4). Columns: date, store, item, sales.