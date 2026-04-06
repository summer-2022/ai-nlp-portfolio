# Short Answer Grading with Rule-Based, BERT, and LLM Models

## Overview

This project investigates automatic grading of short-answer responses using multiple NLP approaches.  
The goal is to classify student answers into three categories:

- **1 (Correct)** – The response is semantically correct
- **0 (Partially Correct / Vague)** – The response is related but incomplete or imprecise
- **-1 (Incorrect)** – The response is irrelevant or wrong

This project compares rule-based methods, transformer-based models, and large language models for automated grading.

---

## Dataset

The dataset contains student responses to short-answer questions.

Each example includes:

- Question
- Response
- CorrectAnswer
- Label

Label definitions:

| Label | Meaning |
|------|------|
| 1 | Correct |
| 0 | Partially correct / vague |
| -1 | Incorrect |

The dataset is highly imbalanced, with **label 0 representing only a small portion of the data**, making it the most difficult class to predict.

---

## Approaches

### Rule-Based Model

A similarity-based classifier using lexical and semantic features:

- Jaccard similarity
- TF-IDF cosine similarity
- WordNet synonym expansion

These features are combined using threshold-based decision rules.

---

### BERT-Based Classifier

Transformer models were fine-tuned for three-class classification.

Models tested:

- BERT-base
- SciBERT
- DistilBERT

Input format:

[CLS] Question [SEP] Response [SEP]


Class imbalance was addressed using random upsampling.

*(This component was implemented by a team member.)*

---

### LLM-Based Grading

A GPT-4o prompting approach was developed for grading responses.

Key steps:

- Embed inputs using **MiniLM sentence embeddings**
- Retrieve **top-k similar examples** using FAISS
- Construct few-shot prompts with balanced labels
- Enforce structured output: `{ -1, 0, 1 }`

This approach specifically attempts to improve prediction of **partially correct answers (label 0)**.

*(LLM pipeline and experimental analysis were my primary contributions.)*

---

## Technologies

- Python
- PyTorch
- HuggingFace Transformers
- Sentence Transformers
- FAISS
- OpenAI API
- Scikit-learn
- NLTK

---

## Results

| Model | Macro F1 |
|------|------|
| SciBERT | 0.994 |
| BERT-base | 0.978 |
| GPT-4o | 0.620 |
| Rule-Based | 0.548 |
| DistilBERT | 0.184 |

Key findings:

- **SciBERT achieved the best performance overall**
- **GPT-4o performed well on clear answers but struggled with ambiguous responses**
- **Rule-based methods were interpretable but less accurate**

