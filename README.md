<p align="center">
  <img src="./assets/hero.svg" alt="News Classification using NLP banner" width="100%" />
</p>

<p align="center">
  An NLP and machine-learning project that classifies news articles into four categories using text preprocessing, TF-IDF features, and Logistic Regression.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-9b2730?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/NLP-Text%20Classification-9b2730?style=for-the-badge" alt="NLP" />
  <img src="https://img.shields.io/badge/Scikit--learn-ML-9b2730?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/Status-Completed-9b2730?style=for-the-badge" alt="Completed" />
</p>

## Project Overview

This project builds a supervised text-classification pipeline that predicts the category of a news article from its text. The notebook uses natural-language preprocessing, TF-IDF feature extraction, and a Logistic Regression classifier.

## Dataset

- **File:** `newsdata01.xls`
- **Rows:** 3,608 news articles
- **Columns:** `text` and `category`
- **Categories:** EDUCATION, POLITICS, SPORTS, and TECH
- **Class distribution:** 902 articles per category.

The notebook loads the dataset into a Pandas DataFrame and checks the dataset shape, columns, and category distribution.

## Workflow

1. **Load and inspect data** using Pandas.
2. **Preprocess article text:**
   - Convert text to lowercase.
   - Remove characters other than English letters and whitespace.
   - Normalize repeated whitespace.
   - Tokenize using NLTK.
   - Remove English stop words and tokens shorter than three characters.
   - Apply Porter stemming.
3. **Split the data** into 80% training and 20% testing using `random_state=42`.
4. **Extract features** with `TfidfVectorizer`, using up to 5,000 features and unigrams/bigrams.
5. **Train the classifier** using Logistic Regression with `max_iter=1000`.
6. **Evaluate the model** on the held-out test set.
7. **Predict categories** for sample, unseen news sentences.

## Model & Evaluation

The notebook trains a Logistic Regression model on the TF-IDF representation of the news articles.

| Metric | Test result |
|---|---:|
| Accuracy | **87.67%** |
| Weighted Precision | 0.8773 |
| Weighted Recall | 0.8767 |
| Weighted F1-score | 0.8769 |

The test set contains 722 articles. The notebook also prints a per-class classification report and a confusion matrix for the four categories.

## Libraries & Tools

<p align="center">
  <img src="./assets/libraries.svg" alt="Libraries and tools used in the NLP project" width="100%" />
</p>

| Library / Tool | Purpose |
|---|---|
| **Pandas** | Loading and inspecting the news dataset and handling tabular data |
| **NLTK** | Tokenization, English stop words, and Porter stemming |
| **Scikit-learn** | Train/test split, TF-IDF vectorization, Logistic Regression, and evaluation metrics |
| **NumPy** | Numerical computing; included in the repository's data-analysis notebook |
| **Matplotlib** | Data visualization in the supplementary analysis notebook |
| **Seaborn** | Statistical visualization in the supplementary analysis notebook |
| **Python `re`** | Regular-expression text cleaning |
| **Google Colab / Jupyter** | Notebook development environment |

### Installation

```bash
pip install pandas nltk scikit-learn numpy matplotlib seaborn
```

Download the NLTK resources used by the notebook:

```python
import nltk
nltk.download("punkt")
nltk.download("punkt_tab")
nltk.download("stopwords")
```

## Repository Structure

```text
-News-Classification-using-NLP/
├── assets/
│   ├── hero.svg
│   └── libraries.svg
├── newsdata01.xls
├── nlppro01.ipynb
├── numpylib&pandaslib&mateplot&seaborn.ipynb
└── README.md
```

## Example Predictions

The notebook demonstrates predictions for sample news text, including:

- A football match sentence → **SPORTS**
- A sentence about a new iOS version → **TECH**
- A government tax-policy sentence → **POLITICS**
- An English exam sentence → **EDUCATION**

---

<p align="center">Made by <a href="https://github.com/Sad3nwl">Sadeen Abdelalrahman</a></p>
