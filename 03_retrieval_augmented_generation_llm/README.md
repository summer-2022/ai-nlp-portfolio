# Retrieval-Augmented Title Generation with GPT-4o

This project builds a retrieval-augmented generation (RAG) pipeline to automatically generate research paper titles from scientific abstracts.

Instead of generating titles from a single abstract alone, the system retrieves semantically similar training examples and uses them as few-shot context for a large language model.

---

## Overview

The goal is to generate concise and accurate titles for scientific papers in the animal genetics domain.

Input:
- paper abstract

Output:
- generated paper title

The model is evaluated by comparing generated titles with reference titles using ROUGE and BLEU metrics.

---

## Dataset

Two datasets are used:

**QTL_text.json**

- Training dataset containing:
  - title
  - abstract
  - category label

Titles and abstracts are used to construct few-shot prompts.

**QTL_test_unlabeled.tsv**

- Test dataset containing:
  - PMID
  - title (reference for evaluation)
  - abstract

The abstract is used as input, and the reference title is used for evaluation. :contentReference[oaicite:0]{index=0}

---

## Method

The system combines embedding-based retrieval with LLM generation.

### Retrieval (Few-shot Example Selection)

Abstracts are embedded and compared using cosine similarity.

The most similar training examples are retrieved and used as few-shot prompts.

Experiments were conducted with different values of **Top-k** (number of retrieved examples).

### Generation Model

The generation model is **GPT-4o**, which provides strong performance for scientific text generation and prompt-controlled outputs. :contentReference[oaicite:1]{index=1}

### Prompt Engineering

Several prompt variations were tested:

- simple prompt
- detailed prompt
- no-paraphrasing prompt (encourages reuse of key phrases)

System messages were also compared to guide generation behavior.

### Hyperparameter Experiments

Experiments were conducted across:

- Top-k retrieval size
- prompt styles
- system message types
- temperature values
- embedding models

---

## Results

### Best Configuration

| Setting | Best Value |
|------|------|
| Embedding Model | BGE-small-en |
| Top-k | 11 |
| Prompt Type | No Paraphrasing |
| System Message | Simple |
| Temperature | 0.5 |

### Best Performance

| Metric | Score |
|------|------|
| ROUGE-2 | 0.2785 |
| ROUGE-L | 0.4343 |
| BLEU | 0.1332 |

Embedding quality significantly impacted performance, and BGE embeddings provided the strongest retrieval results. :contentReference[oaicite:2]{index=2}

---

## Key Insight

Dynamic few-shot prompting using retrieved examples improves title generation quality compared to single-prompt generation.

Prompt design also plays a major role. Explicitly instructing the model to reuse key phrases from the abstract improved both ROUGE and BLEU scores.

---

## Repository Structure

notebooks/
rag_generation_gpt4o.ipynb

outputs/
experiment_results.csv
evaluation_results.csv

report_rag_generation.pdf


---

## Technologies

- Python
- OpenAI API
- Sentence Transformers
- FAISS
- Pandas
- NumPy
- Scikit-learn