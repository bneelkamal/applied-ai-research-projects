# Data Quality Validation & MLOps Preprocessing Pipeline

Automated data profiling, anomaly detection, and preprocessing validation workflow on clinical tabular data (768 records, 9 numerical features).

## Key Components
- **Schema & Missingness Profiling**: Inspects null counts, data types, and feature distributions across all columns.
- **Domain Anomaly Detection**: Identifies biologically impossible zero values (e.g., `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`) and applies structured imputation/cleaning.
- **Reproducible Preprocessing**: Prepares validated feature matrices ready for downstream model training.

## Tech Stack
- Python, Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn

## How to Run
Open [`diabetes_data_validation_pipeline.ipynb`](./diabetes_data_validation_pipeline.ipynb) in Jupyter or Google Colab and run cells sequentially.
