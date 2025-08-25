
# ENTSO-E Forecasting Pipeline

This project builds an **automated forecasting pipeline** for predicting energy generation and consumption intensity across Germany and its states using data from the **ENTSO-E API**. It integrates:

-  Data extraction from ENTSO-E and CO₂Map APIs
-  Data consolidation, transformation, and timestamp alignment
-  Model training via AutoGluon (AutoML)
-  Prediction and CSV export for future inference use

---

## Repository Structure

| File/Folder | Purpose |
|-------------|---------|
| `Main_Pipeline.ipynb` | Extracts data from ENTSO-E and CO₂Map, consolidates it, and stores it as a clean CSV file and trains the autoglueon models |
| `Get_Predictions.ipynb` | Loads trained models and makes predictions using the consolidated CSV |
| `Main_pipeline_Usage_Guide.docx/pdf` | How to run and customize `Main_Pipeline.ipynb` |
| `Get_Predictions_Usage_Guide.docx/pdf` | How to use `Get_Predictions.ipynb` and where prediction outputs are saved |

---

## How to Run

### Step 1: Run Data Consolidation
Run the `Main_Pipeline.ipynb` notebook first to:
- Fetch cross-border, forecast, and CO₂ data
- Consolidate everything into a cleaned `.csv` file

📘 Refer to: `Main_pipeline_Usage_Guide.docx` for setup & date changes

---

### Step 2: Run Model Predictions
After data consolidation, run `Get_Predictions.ipynb` to:
- Load trained AutoGluon models
- Generate predictions for generation & consumption intensity
- Export predictions to a new CSV


📘 Refer to: `Get_Predictions_Usage_Guide.docx` for guide on how models are loaded

---

## Models

- Models are trained using AutoGluon and stored inside:
```
/autogluon_models/
```
- You can extend it by adding more models for other states or metrics.

---

## Output Directory Structure

```
/entsoe_pipeline_optimized/
├── entsoe_data_DE.db                # SQLite DB (optional)
├── entsoe_DB_data_DE/
│   ├── DE_LU_consolidated.csv       # Raw data for prediction
│   └── Predicted_Values_consolidated_DE_LU.csv  # Final output with predictions
├── autogluon_models/                # Trained model folders
```
---

## Requirements

- Python 3.10+
- Install via:
```bash
pip install entsoe-py pyyaml pandas numpy requests "autogluon.tabular" scikit-learn
```
---
