# 🧠 Resume Mining

## 📘 Overview
**Resume Mining** is a Natural Language Processing (NLP) project that extracts structured information from unstructured resumes and matches them with relevant job descriptions.  
It applies **text mining**, **Named Entity Recognition (NER)**, and **document similarity** techniques to automate candidate screening and profile analysis.

---

## 🎯 Objectives
- Extract key entities (Name, Skills, Education, Experience, etc.) from resumes.
- Preprocess and clean text data from diverse resume formats.
- Train a custom **NER model** using **spaCy** for domain-specific entity extraction.
- Use **TF-IDF vectorization** and **cosine similarity** to rank resumes against job descriptions.
- Demonstrate a complete NLP workflow — from preprocessing to evaluation.

---

## 🧩 Methodology

### 1. Data Preprocessing
- Convert resumes to raw text from `.pdf` or `.docx`.
- Tokenization, stopword removal, lemmatization.
- Text normalization (lowercasing, punctuation cleanup, etc.).

### 2. Named Entity Recognition (NER)
- Custom NER model trained using **spaCy** on labeled resume data.
- Extract entities such as:
  - `NAME`
  - `SKILLS`
  - `EDUCATION`
  - `EXPERIENCE`
  - `PROJECTS`
  - `CERTIFICATIONS`

### 3. Feature Extraction
- Use **TF-IDF vectorization** to transform textual information into numerical form.
- Represent both resumes and job descriptions in the same vector space.

### 4. Resume–Job Matching
- Compute **cosine similarity** between resume vectors and job description vectors.
- Rank resumes by relevance scores to identify best matches.

### 5. Evaluation
- Evaluate model using precision, recall, and F1-score for entity extraction.
- Analyze similarity ranking performance qualitatively.

---

## 🛠️ Tech Stack
| Category | Tools / Libraries |
|-----------|-------------------|
| Language | Python 3 |
| NLP | spaCy, NLTK |
| Vectorization | Scikit-learn (TF-IDF) |
| Data Handling | Pandas, NumPy |
| Visualization | Matplotlib / Seaborn (optional) |
| Similarity | Cosine Similarity (sklearn.metrics) |