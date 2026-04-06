# Text Mining with TF-IDF and Word2Vec

This project explores foundational Natural Language Processing (NLP) techniques for mining terminology and semantic relationships from scientific abstracts in animal genetics research.

The analysis focuses on extracting meaningful phrases from research papers and examining their semantic relationships using TF-IDF and Word2Vec.

---

## Methods

The pipeline consists of the following steps:

1. **Text Preprocessing**
   - Selected abstracts labeled as relevant to animal QTL studies
   - Sentence tokenization
   - Lowercasing
   - Stopword removal

2. **Phrase Mining**
   - Extracted phrases using an **n-gram model (2–4 grams)** with `CountVectorizer`

3. **TF-IDF Analysis**
   - Identified important terms and phrases using TF-IDF scores
   - Generated TF-IDF based word clouds

4. **Word2Vec Embeddings**
   - Trained a Word2Vec model to explore semantic similarity between terms

5. **Dictionary Matching**
   - Compared extracted phrases with a domain **Trait Dictionary** using exact string matching

---

## Dataset

The dataset consists of scientific abstracts related to animal genetics research.

Two resources are used:

**QTL_text.json**
- Collection of research paper abstracts
- Only papers with `Category = 1` were used (relevant to animal QTL studies)

**Trait dictionary.txt**
- A domain dictionary containing trait-related terminology
- Used for exact string matching with extracted phrases

---

## Key Results

- Phrase extraction using **2–4 gram models**
- TF-IDF successfully highlighted domain-specific research terms
- Word2Vec captured semantic relationships between genetics research concepts
- Exact string matching with the Trait Dictionary found **404 matching phrases (1.78%)**

The results suggest that while the dictionary captures important domain terms, many research phrases are not included, indicating potential for dictionary expansion or semantic matching approaches.

---

## Repository Structure

notebooks/
text_mining_word2vec.ipynb

outputs/
wordcloud_frequency.png
wordcloud_tfidf.png

report_text_mining.pdf

---

## Technologies

- Python
- NLTK
- Scikit-learn
- Word2Vec (Gensim)
- WordCloud
- Matplotlib

---

## Summary

This project demonstrates how basic NLP techniques can be applied to extract meaningful terminology and semantic relationships from scientific text. Combining phrase mining, TF-IDF, and Word2Vec provides insights into both frequently used and semantically important research terms.