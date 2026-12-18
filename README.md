# Analisis dan Prediksi Customer Churn pada E-Commerce

## 1. Deskripsi Singkat Proyek

Proyek ini membahas analisis dan prediksi *customer churn* pada platform e-commerce menggunakan metode *Machine Learning*. Tujuannya adalah mengidentifikasi pelanggan yang berpotensi berhenti menggunakan layanan. Metode yang digunakan yaitu Decision Tree dan Logistic Regression, dengan membandingkan hasil sebelum dan sesudah penerapan SMOTE untuk mengatasi ketidakseimbangan data.

## 2. Anggota Kelompok

1. Khalisha Lidya Paramitha — K1D025010
2. Galang Rizqi Utomo — K1D025015
3. Syahsiya Kamila — K1D025025
4. Rosa Alifah — K1D025028

## 3. Struktur Repository

```text
├── KelompokG_PPT.pdf
├── Laporan_Akhir_PSD_G
├── Pemrograman Phyton.ipynb
├── README.md
└── data_ecommerce_customer_churn (2).csv
```

Keterangan:
- **KelompokG_PPT.pdf**: File presentasi proyek.
- **Laporan_Akhir_PSD_G**: Dokumen laporan akhir proyek.
- **Pemrograman Phyton.ipynb**: Notebook yang berisi proses analisis data dan pemodelan.
- **README.md**: Dokumentasi proyek.
- **data_ecommerce_customer_churn (2).csv**: Dataset yang digunakan dalam proyek.

## 4. Petunjuk Menjalankan Notebook

Notebook dijalankan menggunakan Google Colab dengan langkah-langkah berikut:

1. Buka repository GitHub dan pilih file **Pemrograman Phyton.ipynb**.
2. Unduh notebook atau buka menggunakan Google Colab.
3. Pastikan file dataset **data_ecommerce_customer_churn (2).csv** sudah tersedia.
4. Jika menggunakan Google Colab, unggah dataset melalui menu Files atau jalankan kode berikut:

   ```python
   from google.colab import files
   uploaded = files.upload()
   ```

5. Pastikan library yang dibutuhkan sudah tersedia. Jika belum, jalankan:

   ```python
   !pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
   ```

6. Jalankan seluruh *cell* notebook secara berurutan dari awal hingga akhir.
7. Hasil analisis dan evaluasi model akan ditampilkan pada notebook.
