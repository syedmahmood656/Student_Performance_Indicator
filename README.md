# Student Performance Indicator

An end-to-end Machine Learning web application that predicts student performance (math scores) based on demographic and academic factors—including gender, ethnicity, parental level of education, lunch type, test preparation course, reading score, and writing score.

## Architecture & Pipeline

```
notebook/ (EDA & Model Training)
   └─► src/components/
         ├── data_ingestion.py       # Train/test split saved to artifacts/
         ├── data_transformation.py  # Feature scaling & encoding pipeline
         └── model_trainer.py        # Evaluates & persists best regressor
   └─► src/pipeline/
         ├── train_pipeline.py
         └── predic_pipeline.py      # Inference pipeline
   └─► app.py                        # Flask web app serving predictions
```

## Project Structure

```
.
├── app.py                     # Flask server & routes ('/', '/predictdata')
├── src/
│   ├── components/            # Ingestion, transformation, model training
│   ├── pipeline/              # Training & prediction pipelines
│   ├── exception.py           # Custom exception handling
│   ├── logger.py              # File logging
│   └── utlis.py               # Model save/load & evaluation helpers
├── templates/
│   ├── index.html
│   └── home.html
├── notebook/
│   ├── 1 . EDA STUDENT PERFORMANCE .ipynb
│   ├── 2. MODEL TRAINING.ipynb
│   └── data/stud_per.csv
├── artifacts/                 # Saved CSV splits, preprocessor & model pickles
├── requirements.txt
└── setup.py
```

## Models Explored

Includes regression models such as Linear Regression, Lasso, Ridge, K-Neighbors Regressor, Random Forest, Decision Tree, XGBoost, and CatBoost.

## Local Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the Flask app:
   ```bash
   python app.py
   ```
3. Open `http://127.0.0.1:5000/predictdata` in your browser.

## License

MIT License — see [LICENSE](LICENSE).
