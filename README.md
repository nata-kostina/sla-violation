# SLA Violation Prediction

**Context:**  
This project was developed as part of the M2 Internship – Code Evaluation – LLMs for SLA at **EasyVista**.  

**Objective:**  
The goal is to predict whether an SLA will be violated based on its **Title** and **Description**. Two machine learning models were trained and compared:  

1. **XGBoost Classifier** using TF-IDF features.
2. **BiLSTM on embeddings**.  

The notebook includes an exploratory data analysis (EDA), preprocessing, model training, evaluation, and comparison of results.

**Dataset**  
- File: `itsm_tickets_with_sla.csv`  

**Author:** Natallia Kostsina, M2 Student at ENSIMAG INP  
**Deadline:** December 19th, 2025  

---

## How to Run

1. Make sure you have **Python 3.10+** installed with the necessary libraries. You can install dependencies using:  

```bash
pip install -r requirements.txt
```

Open the Jupyter Notebook:
```
jupyter notebook Tickets_violation.ipynb
```

All code, visualizations, and metrics are contained within the notebook.

Notes:

* The work is fully implemented in a Jupyter Notebook.

* The dataset must be placed in the same folder as the notebook or the path must be updated accordingly.

* Metrics include Accuracy, F1-score, Precision, Recall, ROC AUC, and confusion matrices.

