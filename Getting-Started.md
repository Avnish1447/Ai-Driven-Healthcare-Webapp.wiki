# 🚀 Getting Started

This guide will help you set up and run the **AI-Driven Healthcare Webapp** on your local machine.

---

## Prerequisites

- **Python 3.8+**  
  (Recommended: Python 3.10 or later)
- **Git** (for cloning the repository)
- **pip** (Python package manager)

---

## Installation

1. **Clone the repository**
    ```bash
    git clone https://github.com/Avnish1447/Ai-Driven-Healthcare-Webapp.git
    cd Ai-Driven-Healthcare-Webapp
    ```

2. **Create and activate a virtual environment**
    ```bash
    python -m venv venv
    # On Windows:
    venv\Scripts\activate
    # On Mac/Linux:
    source venv/bin/activate
    ```

3. **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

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

## Quickstart

### 1. **Run the Streamlit Web App**
```bash
streamlit run src/app.py
```
- Open the provided local URL in your browser.
- Enter your symptoms in the chat to get predictions and recommendations.

### 2. **Retrain Models (Optional)**
```bash
python scripts/train_models.py
```
- This will retrain and overwrite the `.pkl` model files using `data/Training.csv`.

### 3. **Evaluate Models (Optional)**
```bash
python scripts/evaluate_model.py
```
- Outputs accuracy and confusion matrix for the current models.

### 4. **Explore in Jupyter Notebook**
```bash
jupyter notebook notebooks/disease_pred.ipynb
```

---

**Continue to [Architecture](Architecture) for a detailed breakdown of the project’s modules and data flow.**