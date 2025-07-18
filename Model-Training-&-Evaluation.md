# 🏋️ Model Training & Evaluation

This page explains how to train, retrain, and evaluate the machine learning models used in the **AI-Driven Healthcare Webapp**.

---

## 1. Training Data

- **Location:**  
  - `data/Training.csv` (main training data)
  - `data/Testing.csv` (for evaluation)
- **Format:**  
  - CSV file where each row represents a patient case.
  - Columns: symptoms (as binary features or text), and a target column for the disease label.

---

## 2. Training the Models

**To train or retrain the models:**
```bash
python scripts/train_models.py
```
- This script reads `data/Training.csv`, trains the Random Forest, SVM, and Naive Bayes models, and saves them as `.pkl` files in the `models/` directory.

**Output:**
- `models/rf_model.pkl`
- `models/svm_model.pkl`
- `models/nb_model.pkl`

---

## 3. Evaluating the Models

**To evaluate the trained models:**
```bash
python scripts/evaluate_model.py
```
- This script uses `data/Testing.csv` to assess model performance.
- Outputs include accuracy, confusion matrix, and other metrics.

---

## 4. Model Files

- **Random Forest:** `models/rf_model.pkl`
- **SVM:** `models/svm_model.pkl`
- **Naive Bayes:** `models/nb_model.pkl`

These files are loaded by the app for making predictions.

---

## 5. Custom Training

- **To use your own data:**  
  Replace `data/Training.csv` and `data/Testing.csv` with your datasets (ensure the format matches).
- **Retrain:**  
  Run the training script again to generate new model files.

---

## 6. Troubleshooting

- **File Not Found:**  
  Ensure your CSV files are in the `data/` directory and named correctly.
- **Model Not Updating:**  
  Delete old `.pkl` files in `models/` before retraining, or ensure the script overwrites them.
- **Data Format Issues:**  
  Check that your CSV columns match the expected format.

---

**Continue to [API Reference](API-Reference) for details on key classes and functions.**