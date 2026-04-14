# Analisis Sentimen Ulasan Aplikasi Gojek

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square&logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8.0-orange?style=flat-square&logo=scikit-learn)


Membangun model machine learning klasifikasi teks untuk mendeteksi sentimen ulasan pengguna aplikasi Gojek di Google Play Store, dengan target akurasi di atas **85%** pada Testing Set.

---

## 🛠️ Teknologi yang Digunakan

| Kategori | Library / Tool |
|---|---|
| Bahasa Pemrograman | Python |
| Data Collection | `google-play-scraper==1.2.7` |
| Manipulasi Data | `pandas==3.0.2`, `numpy==2.4.4` |
| Machine Learning & NLP | `scikit-learn==1.8.0` |
| Visualisasi Data | `matplotlib==3.10.8`, `seaborn==0.13.2` |

---

## 📊 Informasi Dataset

- **Sumber Data**: Ulasan aplikasi Gojek di Google Play Store *(scraped data)*
- **Jumlah Data Mentah**: 12.500 sampel ulasan
- **Metode Pengambilan**: 2.500 ulasan terbaru untuk setiap tingkat bintang (rating 1–5)

### Aturan Pelabelan Kelas

| Rating | Label Sentimen |
|---|---|
| ⭐ 1 & 2 | Negatif |
| ⭐⭐⭐ 3 | Netral |
| ⭐⭐⭐⭐ 4 & 5 | Positif |

### Distribusi Kelas Mentah

| Kelas | Jumlah |
|---|---|
| Negatif | 5.000 |
| Positif | 5.000 |
| Netral | 2.500 |
| **Total** | **12.500** |

---

## 🧹 Strategi Peningkatan Kualitas Dataset

Pada dataset mentah ditemukan **label noise** yang ekstrem — pengguna sering memberikan rating menengah (netral) padahal isi ulasannya sangat negatif atau sangat positif.

Untuk mengatasi ini, diterapkan teknik **Out-of-Fold Probability Filtering**:

- Menggunakan `CalibratedClassifierCV` dengan base estimator `LinearSVC` dan validasi silang (`CV=3`)
- Membuang **2.400 ulasan** yang paling berpotensi anomali
- Menghasilkan **10.100 sampel data berkualitas tinggi** untuk pelatihan

### Distribusi Data Setelah Filtering

| Kelas | Jumlah |
|---|---|
| Negatif | 4.702 |
| Positif | 4.288 |
| Netral | 1.110 |
| **Total** | **10.100** |

---

## ⚙️ Ekstraksi Fitur & Skema Pelatihan Model

Seluruh teks ulasan diekstraksi menggunakan **TF-IDF Vectorizer** dengan konfigurasi:
- Kombinasi unigram dan bigram (`ngram_range=(1, 2)`)
- Maksimal **25.000 fitur**

### Perbandingan Skema Model

| Skema | Algoritma | Split Data | Akurasi Training | Akurasi Testing |
|---|---|---|---|---|
| 1 ✅ | LinearSVC | 80/20 | 99.75% | **86.68%** |
| 2 | Logistic Regression | 70/30 | 96.83% | 86.04% |
| 3 | Random Forest | 80/20 | 99.80% | 82.82% |

> ✅ **Skema 1 (LinearSVC)** dipilih sebagai model terbaik karena melampaui target akurasi pengujian **85%** dengan hasil **86.68%**.

---

## 🚀 Cara Menjalankan Proyek

**1. Install semua dependensi yang diperlukan:**

```bash
pip install -r requirements.txt
```

**2. Jalankan notebook scraping untuk mengambil data real-time:**

Buka dan jalankan `scraping_data.ipynb` secara berurutan. Notebook ini akan mengambil data dari Google Play Store dan menyimpannya sebagai `dataset_gojek_baru.csv`.

**3. Jalankan notebook pelatihan model:**

Buka dan jalankan `pelatihan_model_sentimen.ipynb` untuk menjalankan seluruh pipeline — mulai dari pembersihan anomali (*Out-of-Fold Filtering*), pelatihan 3 skema machine learning, hingga evaluasi model dan prediksi teks baru.

---

## 💡 Contoh Inferensi

Berikut adalah simulasi prediksi dari model LinearSVC menggunakan ulasan baru:

| Teks Ulasan | Prediksi |
|---|---|
| *"Wah pelayanannya keren banget, driver gojek cepat dan motornya nyaman pas ujan dikasih jas ujan mantap!"* | ✅ **POSITIF** |
| *"Sumpah lemot banget aplikasinya, nyari gocar 1 jam ngga dapet dapet buang waktu orang aja parah!!"* | ❌ **NEGATIF** |
| *"tolong kasih driver nya rekomendasi map yang tepat agar dapat tidak memakan waktu."* | ➖ **NETRAL** |
