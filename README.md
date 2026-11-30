# phishing-detection-predictive-cybersecurity-nigeria
Machine learning framework for phishing detection, probability-based risk scoring and synthetic time-series forecasting for predictive cybersecurity planning in Nigeria.

CONTENTS
Model(A&B)(4).ipynb: original Jupyter Notebook (unchanged).
dataset_full.csv: original input dataset supplied by the author.
requirements.txt: Python dependencies (versions not pinned).

PART A: PHISHING CLASSIFICATION
The global phishing dataset contains 88,647 observations and 112 variables, including the phishing target. The notebook performs preprocessing, classification, evaluation, feature importance and risk scoring.
Dataset attribution: Grega Vrbančič (2020), Datasets for Phishing Websites Detection, Mendeley Data, version 1. https://data.mendeley.com/datasets/72ptz43s9v/1

PART B: SYNTHETIC FORECASTING DEMONSTRATION
Synthetic data are generated within Python in the notebook using NumPy random seed 42. The series contains 60 monthly observations from January 2021 to December 2025, with a chronological 48-month training and 12-month testing split. No separate synthetic dataset file is required. The simulated observations and illustrative forecasts do not represent actual phishing incidents in Nigeria.

HOW TO RUN
1. Extract the ZIP archive into a folder, keeping the notebook and CSV together.
2. In that folder, install dependencies: python -m pip install -r requirements.txt
3. Launch Jupyter: jupyter notebook
4. Open Model(A&B).ipynb and run all cells in order. Model training and validation may take considerable time.

The notebook is provided unchanged; exact original library versions were not supplied.
