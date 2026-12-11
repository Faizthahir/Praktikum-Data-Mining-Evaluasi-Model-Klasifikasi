# Praktikum Data Mining – Evaluasi Model Klasifikasi

Repository ini berisi pengerjaan praktikum mata kuliah **Data Mining** dengan topik evaluasi performa model klasifikasi menggunakan Confusion Matrix, Accuracy, Precision, Recall, dan F1-Score.

Praktikum ini menggunakan dataset sintetis transaksi pembayaran digital untuk melakukan simulasi deteksi transaksi fraud (*fraud detection*) menggunakan algoritma Decision Tree.

## 📌 Tujuan Praktikum

1. Memahami konsep dan cara membaca Confusion Matrix.
2. Menghitung Accuracy, Precision, Recall, dan F1-Score secara manual.
3. Mengimplementasikan evaluasi model klasifikasi menggunakan Python dan Scikit-learn.
4. Membandingkan performa model Decision Tree dengan baseline classifier.
5. Memahami pengaruh ketidakseimbangan kelas (*class imbalance*) terhadap hasil evaluasi.
6. Menganalisis pengaruh perubahan threshold terhadap Precision dan Recall.

## 🛠️ Teknologi dan Library

Praktikum ini menggunakan beberapa teknologi dan library Python berikut:

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## 📂 Struktur Repository

```text
Praktikum-Data-Mining-Evaluasi-Model-Klasifikasi/
│
├── Praktikum_Evaluasi_Model_Klasifikasi.ipynb
└── README.md
```

## 📖 Materi Praktikum

### Bagian A – Langkah-Langkah Praktikum

1. **Menyiapkan Dataset Sintetis**  
   Membuat dataset simulasi transaksi pembayaran digital dengan fitur amount, hour, new_device, foreign_ip, dan isFraud.

2. **Membagi Data dan Melatih Model**  
   Membagi dataset menjadi 70% data training dan 30% data testing, kemudian melatih model Decision Tree.

3. **Menghitung Confusion Matrix**  
   Mengidentifikasi nilai True Positive (TP), True Negative (TN), False Positive (FP), dan False Negative (FN).

4. **Perhitungan Manual dan Verifikasi**  
   Menghitung Accuracy, Precision, Recall, dan F1-Score secara manual serta membandingkannya dengan hasil Scikit-learn.

5. **Visualisasi Confusion Matrix**  
   Menampilkan hasil klasifikasi dalam bentuk visualisasi Confusion Matrix.

6. **Interpretasi dan Studi Kasus**  
   Menganalisis kesalahan klasifikasi dalam konteks deteksi transaksi fraud.

7. **Eksperimen Baseline Semua Normal**  
   Membandingkan model Decision Tree dengan baseline yang selalu memprediksi transaksi sebagai normal.

8. **Eksperimen Pengaruh Threshold**  
   Mengamati perubahan Precision dan Recall berdasarkan beberapa nilai threshold.

### Bagian B – Tugas Praktikum

- **Tugas 1:** Menghitung Confusion Matrix dan metrik evaluasi secara manual.
- **Tugas 2:** Memverifikasi hasil perhitungan menggunakan Python dan Scikit-learn.
- **Tugas 3:** Mengevaluasi model pada dataset tidak seimbang (*imbalanced dataset*).
- **Tugas 4:** Melakukan eksperimen threshold dan menentukan rekomendasi berdasarkan biaya kesalahan klasifikasi.

## 📊 Hasil dan Pembahasan

Berdasarkan hasil praktikum, diperoleh beberapa temuan:

- Perhitungan manual menghasilkan nilai yang sama dengan fungsi evaluasi dari Scikit-learn.
- Model Decision Tree memperoleh accuracy sebesar 76,7%, precision sebesar 5,9%, recall sebesar 40%, dan F1-Score sebesar 10,3%.
- Baseline yang selalu memprediksi kelas normal memperoleh accuracy sebesar 96,7%, tetapi tidak berhasil mendeteksi satu pun transaksi fraud.
- Perubahan threshold memengaruhi keseimbangan antara Precision dan Recall.
- Pada skenario ketika biaya False Negative lebih tinggi daripada False Positive, threshold 0,2 dipilih untuk mempertahankan recall tertinggi pada eksperimen ini.

Hasil tersebut menunjukkan bahwa accuracy saja tidak cukup untuk mengevaluasi model klasifikasi, terutama ketika dataset memiliki distribusi kelas yang tidak seimbang.

## 🚀 Cara Menjalankan Praktikum

1. Clone repository ini:

   ```bash
   git clone https://github.com/Faizthahir/Praktikum-Data-Mining-Evaluasi-Model-Klasifikasi.git
   ```

2. Masuk ke direktori repository:

   ```bash
   cd Praktikum-Data-Mining-Evaluasi-Model-Klasifikasi
   ```

3. Install library yang dibutuhkan:

   ```bash
   pip install numpy pandas matplotlib scikit-learn jupyter
   ```

4. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Buka file `Praktikum_Evaluasi_Model_Klasifikasi.ipynb` dan jalankan seluruh cell secara berurutan.

## 📝 Catatan

Dataset yang digunakan merupakan dataset sintetis yang dibuat untuk keperluan pembelajaran, bukan data transaksi pembayaran digital yang sebenarnya.

---

**Mata Kuliah:** Data Mining  
**Program Studi:** Informatika  
**Fakultas:** Teknik  
**Universitas:** Universitas Negeri Padang
