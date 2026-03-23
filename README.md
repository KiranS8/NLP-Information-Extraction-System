# NLP Information Extraction System

## 📌 Project Overview

This project implements an Information Extraction (IE) system using:

* Part-of-Speech (POS) tagging with BiLSTM
* Named Entity Recognition (NER) with DistilBERT

The system extracts structured information from unstructured text.

---

## ⚙️ Features

* POS tagging using deep learning (BiLSTM)
* NER using transformer model (DistilBERT)
* Rule-based enhancements (date extraction)
* Structured JSON output

---

## 🧠 Technologies Used

* Python
* PyTorch
* Transformers (Hugging Face)
* Google Colab

---

## 📂 Project Structure

* notebook1_pos_ner.ipynb → Complete implementation

---

## ▶️ How to Run

1. Open notebook in Google Colab
2. Run all cells
3. Enter custom input

---

## 📌 Sample Input

Christopher Nolan directed Interstellar in 2014

---

## 📌 Sample Output

{
"Person": ["Christopher Nolan"],
"Movie": ["Interstellar"],
"Date": ["2014"],
"Location": []
}

---

## 📊 Evaluation

* POS Accuracy: ~85–90%
* NER: High accuracy using pretrained model

---

## 🚀 Future Improvements

* Improve domain-specific entity detection
* Add web interface (Gradio)
* Expand dataset

---

## 👨‍💻 Author
* Kiran S Menon

Your Name

