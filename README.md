# Word2Vec from Scratch

##  Introduction
This project implements a **Word2Vec** model from scratch using pure Python and NumPy.  
The goal is to train distributed word embeddings on the **English Wikipedia** dataset (`enwik9`) and visualize them using **PCA** and **t-SNE**.  
The notebook walks through text preprocessing, vocabulary construction, skip-gram model training, and embedding visualization.

---

##  Table of Contents
1. [Installation](#installation)
2. [Dataset](#dataset)
3. [Usage](#usage)
4. [Approach](#approach)
5. [Dependencies](#dependencies)
6. [Output](#output)


---

##  Installation
Clone this repository and install the required Python libraries:

```bash
git clone https://github.com/yourusername/word2vec-from-scratch.git
cd word2vec-from-scratch
pip install -r requirements.txt
```

If no `requirements.txt` is available, you can manually install dependencies:
```bash
pip install numpy matplotlib scikit-learn
```

---

##  Dataset
The notebook automatically downloads the **enwik9** dataset (a cleaned Wikipedia dump) from:
```
https://mattmahoney.net/dc/enwik9.zip
```

Once downloaded, it extracts and preprocesses the text into a cleaned corpus file (`cleaned_corpus.txt`).

---

##  Usage
Run the notebook in Jupyter:

```bash
jupyter notebook word2vec.ipynb
```

Or execute it directly:

```bash
jupyter nbconvert --to notebook --execute word2vec.ipynb
```

After execution, the trained word embeddings and visualizations (PCA and t-SNE plots) will be generated automatically.

---

##  Approach
1. **Data Cleaning:**  
   Removes Wiki markup, HTML tags, references, and special characters.

2. **Vocabulary Building:**  
   Counts word frequencies and builds an indexed vocabulary.

3. **Training (Skip-Gram Model):**  
   Implements the Skip-Gram architecture using one-hot vectors and gradient descent to learn embeddings.

4. **Dimensionality Reduction:**  
   Visualizes high-dimensional embeddings with **PCA** and **t-SNE** for interpretability.

---

##  Dependencies
- Python ≥ 3.8  
- NumPy  
- Matplotlib  
- scikit-learn  
- json, os, re, urllib, zipfile (standard libraries)

---

##  Output
- `cleaned_corpus.txt` — preprocessed training data  
- `word_vectors.json` — trained word embeddings  
- PCA and t-SNE visualizations of semantic relationships between words  

---

