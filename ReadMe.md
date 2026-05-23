# Analisis Sentimen Berita Finansial Menggunakan Bi-LSTM dan FinBERT

Repository ini berisi implementasi **Analisis Sentimen Berita Finansial** menggunakan dua pendekatan deep learning, yaitu:

- Bi-LSTM dengan beberapa metode word embedding
- FinBERT (ProsusAI/finbert) berbasis arsitektur Transformer

Penelitian ini bertujuan untuk membandingkan performa model sequential berbasis RNN dengan pretrained Transformer pada tugas klasifikasi sentimen berita finansial multiclass.

---

# Dataset

Dataset yang digunakan:

- `financial_news.xlsx`

Sumber dataset:

- Financial News Headlines Dataset
- https://doi.org/10.17632/FK37GB6DMP

Dataset terdiri dari headline berita finansial berbahasa Inggris dengan tiga label sentimen:

- Positive
- Negative
- Neutral

---

# Struktur Folder

```bash
.
├── dataset
│   └── financial_news.xlsx
│
├── notebooks
│   ├── AoL_DL_2_v2_EDA.ipynb
│   ├── AoL_DL_2_v2_Embedding.ipynb
│   └── AoL_DL_2_v2.ipynb
│
├── requirements.txt
└── README.md
```

---

# Penjelasan Notebook

## 1. AoL_DL_2_v2_EDA.ipynb

Notebook ini berisi:

- Pemeriksaan dataset
- Pengecekan missing value
- Pengecekan data duplikat
- Analisis distribusi label sentimen
- Analisis panjang headline
- Analisis frekuensi kata
- Word cloud
- Exploratory Data Analysis (EDA)

---

## 2. AoL_DL_2_v2_Embedding.ipynb

Notebook ini berisi eksperimen perbandingan metode word embedding:

- Word2Vec Skip-Gram
- GloVe
- FastText
- Pretrained embedding

Metrik evaluasi yang digunakan:

- Accuracy
- Precision
- Recall
- F1-score
- Classification Report

---

## 3. AoL_DL_2_v2.ipynb

Notebook utama yang berisi:

- Preprocessing data
- Implementasi Bi-LSTM
- Implementasi FinBERT
- Hyperparameter tuning
- Training model
- Evaluasi model
- Confusion matrix
- Classification report

---

# Ringkasan Hasil

| Model   | Accuracy | Precision | Recall | F1-score |
| ------- | -------- | --------- | ------ | -------- |
| Bi-LSTM | 72.34%   | 72.92%    | 72.34% | 72.45%   |
| FinBERT | 74.87%   | 80.22%    | 74.87% | 73.13%   |

Hasil penelitian menunjukkan:

- FinBERT menghasilkan performa lebih baik dibandingkan Bi-LSTM
- GloVe 800B 300D menghasilkan performa Bi-LSTM paling seimbang antar kelas
- Klasifikasi sentimen finansial masih cukup menantang karena konteks headline yang ambigu

---

# Instalasi

## Clone Repository

```bash
git clone https://github.com/username/nama-repository.git
cd nama-repository
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Model Weight / Model Terlatih

Model hasil training dapat diakses melalui Google Drive berikut:

## Bi-LSTM Best Weights

- https://drive.google.com/drive/folders/10T76AzPNNx8Fk9U37DRb7OWEPdjBnzvW?usp=sharing

## FinBERT Best Model

- https://drive.google.com/drive/folders/1qp35KjKRHN9f-vIPhCGPZW5UT4H0BkCa?usp=sharing

---
