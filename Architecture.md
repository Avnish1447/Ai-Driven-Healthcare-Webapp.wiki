# 🏗️ Architecture

This page provides a detailed breakdown of the architecture for the **AI-Driven Healthcare Webapp**.

---

## Project Structure

```text
Ai-Driven-Healthcare-Webapp/
│
├── assets/               # Images, icons, and static assets
│   └── generated-icon.png
├── data/                 # Datasets
│   ├── Testing.csv
│   └── Training.csv
├── models/               # Trained model binaries
│   ├── nb_model.pkl
│   ├── rf_model.pkl
│   └── svm_model.pkl
├── notebooks/            # Jupyter notebooks for demo/experiments
│   └── disease_pred.ipynb
├── scripts/              # Utility scripts (training, evaluation)
│   ├── evaluate_model.py
│   └── train_models.py
└── src/                  # All source code
    ├── app.py
    ├── disease_pred.py
    ├── model.py
    ├── nlp_processor.py
    ├── prescriptions.py
    └── symptoms.py
```

---

## Module Descriptions

- **src/app.py**  
  Streamlit web app entry point. Handles user interaction, symptom input, and displays predictions.

- **src/disease_pred.py**  
  Core logic for disease prediction, including chat/CLI interface.

- **src/model.py**  
  Contains the `DiseasePredictor` class and all machine learning logic (training, prediction, ensemble).

- **src/nlp_processor.py**  
  Implements NLP utilities for symptom extraction and normalization.

- **src/prescriptions.py**  
  Maps diseases to prescription recommendations.

- **src/symptoms.py**  
  Loads available symptoms from the training data.

- **scripts/train_models.py**  
  Script to train ML models and save `.pkl` files.

- **scripts/evaluate_model.py**  
  Script to evaluate model performance and output metrics.

- **notebooks/disease_pred.ipynb**  
  Jupyter notebook for exploration, prototyping, and demonstration.

- **data/Training.csv, data/Testing.csv**  
  Datasets for model training and evaluation.

- **models/**  
  Stores trained model binaries (`.pkl` files).

- **assets/generated-icon.png**  
  App icon for the Streamlit UI.

---

## Data Flow

1. **User Input:**  
   User enters symptoms via the Streamlit web interface.

2. **NLP Processing:**  
   Input is processed by `SymptomExtractor` (NLP) to extract and normalize symptoms.

3. **Prediction:**  
   The `DiseasePredictor` model receives the processed symptoms and predicts the top diseases using an ensemble of ML models.

4. **Prescription Recommendation:**  
   For each predicted disease, recommended prescriptions are fetched from `prescriptions.py`.

5. **Results Display:**  
   The app displays the top predictions, confidence scores, and prescription recommendations to the user.

---

## Extending the Architecture

- **Add new models:**  
  Implement and integrate in `model.py`.
- **Add new data sources:**  
  Place new CSVs in `data/` and update scripts as needed.
- **API Integration:**  
  Expose prediction logic as a REST API for use with other frontends (e.g., Node.js, mobile apps).

---

**Continue to [Usage](Usage) for instructions on running and using the app.**