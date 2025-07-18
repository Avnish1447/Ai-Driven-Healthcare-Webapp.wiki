# 🗂️ API Reference

This page documents the key classes and functions in the **AI-Driven Healthcare Webapp** codebase.

---

## DiseasePredictor (`src/model.py`)

**Purpose:**  
Handles model training, prediction, and ensemble logic.

**Key Methods:**
- `train(training_data_path)`  
  Trains all models using the provided CSV file.
- `predict(symptoms)`  
  Returns top predicted diseases and confidence scores for a list of symptoms.

**Usage Example:**
```python
from model import DiseasePredictor

predictor = DiseasePredictor()
predictor.train("data/Training.csv")
diseases, confidences = predictor.predict(["fever", "cough"])
```

---

## SymptomExtractor (`src/nlp_processor.py`)

**Purpose:**  
Extracts and normalizes symptoms from user input using NLP.

**Key Methods:**
- `preprocess_text(text)`  
  Tokenizes, removes stopwords, and lemmatizes input text.
- `extract_symptoms(text, symptom_index)`  
  Returns a list of recognized symptoms from free-text input.

**Usage Example:**
```python
from nlp_processor import SymptomExtractor

extractor = SymptomExtractor()
symptoms = extractor.extract_symptoms("I have a headache and fever", symptom_index)
```

---

## Prescriptions (`src/prescriptions.py`)

**Purpose:**  
Maps diseases to recommended medications or treatments.

**Key Variable:**
- `PRESCRIPTIONS`  
  Dictionary mapping disease names to lists of recommended prescriptions.

**Usage Example:**
```python
from prescriptions import PRESCRIPTIONS

meds = PRESCRIPTIONS.get("Flu", [])
```

---

## Utility Scripts

- **`scripts/train_models.py`**  
  Script to train and save models.
- **`scripts/evaluate_model.py`**  
  Script to evaluate model performance.

---

## Data Files

- **`data/Training.csv`**  
  Training data for model fitting.
- **`data/Testing.csv`**  
  Test data for evaluation.

---

## Notebook

- **`notebooks/disease_pred.ipynb`**  
  Interactive notebook for exploration and demonstration.

---

**For more details, see the source code in the `src/` directory.**