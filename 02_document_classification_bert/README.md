# Scientific Paper Classification with BERT

This project builds a binary document classifier to identify whether a scientific paper is relevant for curation in the Animal QTL database.

The model uses the title and abstract of each paper to predict whether the paper contains genotype–trait findings that can be curated.

---

## Dataset

The dataset consists of scientific papers retrieved from PubMed.

Each paper contains:

- Title
- Abstract
- Binary label indicating relevance to QTL database curation

The dataset is highly imbalanced, with only about **9% positive samples**.

---

## Methods

The project compares transformer-based models with traditional machine learning baselines.

Models explored:

- DistilBERT
- MiniLM
- Logistic Regression
- Linear SVM
- Random Forest

Key techniques:

- combining title + abstract as model input
- class imbalance handling (under/over-sampling)
- threshold tuning for F1 optimization
- hyperparameter tuning

---

## Results

| Model | F1 Score |
|------|------|
| DistilBERT | ~0.73 |
| Logistic Regression | ~0.71 |
| MiniLM | ~0.60 |
| Linear SVM | ~0.58 |
| Random Forest | ~0.23 |

The best DistilBERT configuration achieved **F1 ≈ 0.85** after sampling and hyperparameter tuning.

---

## Repository Structure

notebooks/
classification_bert.ipynb
classification_minilm_comparison.ipynb
classification_ml_baselines.ipynb

outputs/

report_document_classification.pdf


---

## Technologies

- Python
- Hugging Face Transformers
- PyTorch
- Scikit-learn
- Pandas
- NumPy
- Matplotlib