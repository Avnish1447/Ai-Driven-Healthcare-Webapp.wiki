# 🖥️ Usage

This page explains how to use the **AI-Driven Healthcare Webapp** for disease prediction, model retraining, evaluation, and exploration.

---

## 1. Web Application (Streamlit)

**Start the app:**
```bash
streamlit run src/app.py
```
- Open the provided local URL in your browser.
- Enter your symptoms in the chat input.
- The app will display the top 3 predicted diseases, confidence scores, and prescription recommendations.

---

## 2. Jupyter Notebook

**Explore and experiment:**
```bash
jupyter notebook notebooks/disease_pred.ipynb
```
- Use the notebook for data exploration, prototyping, and demonstration.
- You can run cells to see how the models work and visualize results.

---

## 3. Retrain Models

**If you want to retrain the models with new or updated data:**
```bash
python scripts/train_models.py
```
- This will use `data/Training.csv` to retrain the models and overwrite the `.pkl` files in `models/`.

---

## 4. Evaluate Models

**To evaluate the current models on the test dataset:**
```bash
python scripts/evaluate_model.py
```
- This will output accuracy, confusion matrix, and other metrics using `data/Testing.csv`.

---

## 5. File Locations

- **Input data:**  
  - `data/Training.csv` (for training)
  - `data/Testing.csv` (for evaluation)
- **Trained models:**  
  - `models/rf_model.pkl`, `models/svm_model.pkl`, `models/nb_model.pkl`
- **Main app:**  
  - `src/app.py`
- **Scripts:**  
  - `scripts/train_models.py`, `scripts/evaluate_model.py`
- **Notebook:**  
  - `notebooks/disease_pred.ipynb`

---

## 6. Troubleshooting

- **File Not Found Errors:**  
  Ensure you are running commands from the project root and that all required files are present in their respective folders.
- **Streamlit App Not Loading Assets:**  
  Make sure asset paths (e.g., `assets/generated-icon.png`) are correct and files exist.
- **Dependency Issues:**  
  Double-check that all packages in `requirements.txt` are installed.

---

**Continue to [Model Training & Evaluation](Model-Training-&-Evaluation) for more details on the ML workflow.**