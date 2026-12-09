# ComProg1 – Lab 8: Data Visualization

**Student:** CYRUS JUSTINE BARRIENTOS  
**Student ID:** TUPM-26-4184  
**Section:** BSECE-1D

## Overview
This repository contains the Python/Jupyter implementation for Laboratory Activity 8: Data Visualization. It follows the instructor's handout and uses the Kaggle Spotify Top 1000 Songs dataset.

## Dataset
Download the CSV from:
https://www.kaggle.com/datasets/kunalgp/top-1000-most-played-spotify-songs-of-all-time

Extract the CSV into `data/raw/`. The dataset is intentionally excluded from Git because its redistribution terms should be checked at the source.

## Setup in VS Code
1. Open this folder in VS Code.
2. Create and activate a virtual environment:
   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
3. Install requirements:
   ```powershell
   python -m pip install -r requirements.txt
   ```
4. Install the VS Code **Python** and **Jupyter** extensions if needed.
5. Open `Activity8_Data_Visualization.ipynb`, select the `.venv` kernel, and run the cells from top to bottom.

## Project structure
```text
Lab8_Data_Visualization_Barrientos/
├── Activity8_Data_Visualization.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── raw/                 # Place downloaded Kaggle CSV here
└── outputs/
    ├── figures/             # Generated static charts
    └── animations/          # Generated GIF animations
```

## Included work
- Dataset loading, cleaning, and feature engineering
- Procedure visualizations and yearly popularity animation
- Activities 0–20 from the Data and Observation section
- Additional Exercises 1–3, including animated density map

## Notes
Run the notebook with the downloaded dataset before submission. Actual chart appearance and observations depend on the CSV version supplied by Kaggle. Do not write numerical observations until you have run the notebook and checked the outputs.
