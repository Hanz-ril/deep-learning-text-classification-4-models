# 📊 LinkedIn Text Classification using Deep Learning

This project focuses on sentiment analysis of text data scraped from LinkedIn using multiple deep learning approaches. The main objective is to achieve high classification performance (target accuracy: **85%–92%**) by comparing four different modeling schemes.

---

## 🚀 Project Overview

In this project, text data is processed through a complete Natural Language Processing (NLP) pipeline, followed by implementation and evaluation of multiple deep learning models.

The project highlights how different approaches—from traditional machine learning techniques to advanced transformer-based models—affect classification performance.

---

## 🧠 Problem Statement

How can we effectively classify sentiment from user-generated text data using deep learning models while achieving high accuracy?

---

## 📁 Dataset

- Source: Scraped from LinkedIn
- Type: Text data with rating-based labels
- Sentiment Labels:
  - **Positive** (rating 4–5)
  - **Neutral** (rating 3)
  - **Negative** (rating 1–2)

---

## ⚙️ Data Preprocessing

The following preprocessing steps are applied:

- Text cleaning (removing URL, symbols, punctuation)
- Case folding
- Tokenization
- Stopword removal (NLTK + custom)
- Stemming (Sastrawi)

---

## 🧪 Model Schemes

This project compares **4 different modeling approaches**:

### 1. 🥇 BiLSTM + Word Embedding

- Sequential deep learning model
- Captures contextual dependencies in text

### 2. 🥈 TF-IDF + Deep Neural Network (DNN)

- Feature extraction using TF-IDF
- Classification using fully connected layers

### 3. 🥉 TF-IDF + Data Split Variation

- Uses alternative data splitting strategy (70/15/15)
- Focus on model robustness and generalization

### 4. 🚀 IndoBERT Fine-Tuning

- Transformer-based model
- Pretrained language model for Indonesian NLP
- Fine-tuned using HuggingFace Transformers

---

## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- PyTorch
- HuggingFace Transformers
- Scikit-learn
- NLTK
- Sastrawi
- Matplotlib / Seaborn

---

## 📊 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 📈 Results

All models were evaluated and compared based on performance metrics.

- Target accuracy (**85%–92%**) successfully achieved
- Transformer-based model (**IndoBERT**) provided the best performance

---

## ▶️ How to Run

1. Clone repository:

```bash
git clone https://github.com/username/repository-name.git
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run training:

```bash
python train.py
```

or open:

```bash
notebook.ipynb
```

---

## 📌 Key Insights

- Traditional methods like TF-IDF are still effective for baseline models
- Deep learning models (BiLSTM) improve contextual understanding
- Transformer models (IndoBERT) significantly outperform other approaches
- Data preprocessing plays a crucial role in model performance

---

## 🎯 Conclusion

This project demonstrates the effectiveness of combining multiple NLP approaches to solve text classification problems. The comparison between models provides valuable insights into choosing the right architecture for real-world applications.

---

## 📎 Notes

- Dataset is not fully shared due to scraping limitations
- Model performance may vary depending on dataset size and quality

---

## 👨‍💻 Author

Developed as part of a Deep Learning assignment and portfolio project.
