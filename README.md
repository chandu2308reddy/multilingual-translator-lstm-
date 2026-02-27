# 🌍 Multilingual Neural Machine Translation using Seq2Seq LSTM

## 📌 Project Overview

This project implements a Multilingual Neural Machine Translation (NMT) system using a Sequence-to-Sequence (Seq2Seq) LSTM-based Encoder–Decoder architecture.

The system translates English sentences into:

- 🇮🇳 Hindi
- 🇮🇳 Telugu

The model is trained on a custom dataset containing 20,000+ parallel sentence pairs across English, Hindi, and Telugu.

A simple web interface is built using Gradio to allow users to enter text and receive translations instantly.

---

## 🚀 Features

- ✅ English → Hindi Translation
- ✅ English → Telugu Translation
- ✅ LSTM-based Seq2Seq Encoder–Decoder Architecture
- ✅ Start and End Token Based Sequence Generation
- ✅ Greedy Decoding for Output Generation
- ✅ Custom Multilingual Dataset (20,000+ Rows)
- ✅ Gradio Web Interface

---

## 🧠 Model Architecture

### 🔹 Encoder
- Embedding Layer
- LSTM Layer
- Generates context vector (hidden states)

### 🔹 Decoder
- Embedding Layer
- LSTM initialized with encoder states
- Dense Layer with Softmax activation

The decoder generates translated text word-by-word until the `<end>` token is predicted.

---

## 🗂 Dataset

The dataset contains 20,000+ sentence triplets:

| English | Hindi | Telugu |
|----------|--------|--------|

It includes:
- Adjective sentences (e.g., "I am happy")
- Identity sentences (e.g., "She is a teacher")
- Action sentences (e.g., "They study Python")

---

## ⚙️ Technologies Used

- Python
- TensorFlow / Keras
- LSTM (Long Short-Term Memory)
- Seq2Seq Neural Network
- Pandas
- NumPy
- Gradio

---

## 📁 Project Structure
CODE FILE--
