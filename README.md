# NLP Information Extraction System

## 📌 Overview

This project implements an end-to-end Information Extraction (IE) system that extracts structured data from unstructured text using:

* BiLSTM for Part-of-Speech (POS) tagging
* DistilBERT for Named Entity Recognition (NER)

---

## ⚙️ Features

* POS tagging using BiLSTM
* NER using pretrained DistilBERT model
* Extraction of:

  * Person
  * Movie
  * Location
  * Date
* Rule-based improvements (regex for year detection)
* Interactive input system

---

## 🧠 Methodology

### 1. Text Preprocessing

* Tokenization
* Dataset parsing (CoNLL-2003)

### 2. POS Tagging

* BiLSTM model
* Class imbalance handled using weighted loss
* Achieved ~87% accuracy

### 3. Named Entity Recognition

* Transformer-based model (DistilBERT)
* Post-processing to fix subword tokens

### 4. Information Extraction

* Combined POS + NER outputs
* Structured JSON output

---

## 📌 Sample Input

Christopher Nolan directed Interstellar in 2014

## 📌 Sample Output

{
"Person": ["Christopher Nolan"],
"Movie": ["Interstellar"],
"Location": [],
"Date": ["2014"]
}

---

## 📊 Evaluation & Error Analysis

* POS struggles with rare/unseen words
* NER may split words into subwords (fixed using cleaning)
* Numeric dates handled using regex

---

## 🚀 Deployment

* Implemented as an interactive system in Google Colab
* Accepts real-time user input

---

## 📂 Files

* POS_+_NER.ipynb → Main implementation

---

## 👨‍💻 Author

Kiran S Menon
