
# AI NLP Portfolio — LLM, RAG, and Scientific Text Mining

**Author:** Jiwon(Summer) Choi  
**Focus:** NLP · LLM Systems · Scientific Text Mining

This repository showcases a collection of Natural Language Processing projects focused on scientific text mining, document classification, retrieval-augmented generation (RAG), and automated grading systems.

Across these projects, I explore both classical NLP techniques and modern transformer and large language model approaches. The work focuses on practical challenges such as **class imbalance, semantic ambiguity, prompt design, and evaluation of generative systems**.

---

# Projects

1. Text Mining (TF-IDF / Word2Vec)  
2. Document Classification (BERT)  
3. Retrieval-Augmented Generation  
4. Short Answer Grading  

---

# Highlight Project

## Short Answer Grading with BERT and LLM

This project explores automated grading of short-answer responses using multiple NLP approaches.

The goal is to understand how different modeling approaches behave when evaluating **short and ambiguous answers**, particularly under **class imbalance conditions**.

### Models Explored

- rule-based similarity methods  
- transformer models (BERT / SciBERT)  
- prompt-based large language models  

### My Contribution

- Designed an **LLM-based grading pipeline**
- Implemented **prompt-based grading experiments using GPT**
- Conducted **prompt engineering experiments**
- Performed **error analysis on ambiguous responses**
- Wrote the **final project report and experimental analysis**

---

# Project Details

## 1. Text Mining with TF-IDF and Word2Vec

Explores fundamental NLP techniques for extracting meaningful phrases from scientific text.

📂 [Project Folder](01_text_mining_tfidf_word2vec)

Main components include:

- text preprocessing  
- TF-IDF analysis  
- Word2Vec embeddings  
- phrase mining  
- word cloud visualization  

---

## 2. Scientific Paper Classification with BERT

Builds a document classification system to determine whether scientific papers should be curated into a genetics research database.

📂 [Project Folder](02_document_classification_bert)

Key elements:

- DistilBERT-based classification  
- comparison with traditional machine learning models  
- handling **severe class imbalance**  
- threshold tuning and evaluation  

---

## 3. Retrieval-Augmented Generation for Title Generation

Generates scientific paper titles from abstracts using LLM prompting.

📂 [Project Folder](03_retrieval_augmented_generation_llm)

Key experiments include:

- dynamic few-shot prompting  
- embedding-based example retrieval  
- prompt design comparison  
- generation parameter tuning  

---

## 4. Short Answer Grading with BERT and LLM

Compares multiple approaches for automatically grading short-answer responses.

📂 [Project Folder](04_short_answer_grading_llm)

Models explored:

- rule-based similarity methods  
- transformer models (BERT / SciBERT)  
- prompt-based LLM grading  

---

# Tech Stack

- Python  
- PyTorch  
- HuggingFace Transformers  
- OpenAI API  
- Sentence Transformers  
- Scikit-learn  
- FAISS  
- NLTK  
- Jupyter Notebook  

---

# Notes

Experiments are implemented primarily in **Jupyter notebooks**.

Each project folder contains:

- experiment notebooks  
- project-specific README documentation  
- experiment reports (PDF)  
- optional output files generated during experiments  

Some datasets used in these projects are **private or restricted and cannot be publicly shared**.

Please refer to the **README inside each project folder** for details about the experiments and methodology.


---

# Repository Structure

```
ai-nlp-portfolio
│
├── 01_text_mining_tfidf_word2vec
│   ├── notebooks
│   ├── outputs
│   ├── README.md
│   └── report_text_mining.pdf
│
├── 02_document_classification_bert
│   ├── notebooks
│   ├── outputs
│   ├── README.md
│   └── report_document_classification.pdf
│
├── 03_retrieval_augmented_generation_llm
│   ├── notebooks
│   ├── outputs
│   ├── README.md
│   └── report_rag_generation.pdf
│
└── 04_short_answer_grading_llm
    ├── notebooks
    ├── outputs
    ├── README.md
    └── report_short_answer_grading.pdf


