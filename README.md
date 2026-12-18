# Analisis dan Prediksi Customer Churn pada E-Commerce

## Deskripsi Proyek

Proyek ini bertujuan untuk menganalisis karakteristik pelanggan e-commerce dan membangun model prediksi *customer churn*, yaitu kondisi ketika pelanggan berhenti menggunakan layanan. Dataset yang digunakan adalah **E-Commerce Customer Churn** yang diperoleh dari Kaggle.

Dataset terdiri atas 3.941 observasi dan 11 variabel, yaitu 10 variabel prediktor dan 1 variabel target (`Churn`). Penelitian ini menggunakan dua algoritma klasifikasi, yaitu **Decision Tree** dan **Logistic Regression**. Kedua algoritma diuji sebelum dan sesudah penerapan SMOTE untuk menangani ketidakseimbangan kelas.

Evaluasi model dilakukan menggunakan metrik Accuracy, Precision, Recall, F1-Score, dan Confusion Matrix.

## Anggota Kelompok

Kelompok G:

| No. | Nama Anggota | NIM |
|---|---|---|
| 1 | Khalisha Lidya Paramitha | K1D025010 |
| 2 | Galang Rizqi Utomo | K1D025015 |
| 3 | Syahsiya Kamila | K1D025025 |
| 4 | Rosa Alifah | K1D025028 |

## Struktur Repositori

```text
.
├── README.md
├── data/
│   └── data_ecommerce_customer_churn.csv
├── notebooks/
│   └── analisis_customer_churn.ipynb
└── laporan/
    └── Laporan_Kelompok_G_final.pdf
```

Keterangan:
- `README.md`: Berisi informasi dan petunjuk penggunaan proyek.
- `data/`: Folder penyimpanan dataset.
- `notebooks/`: Folder penyimpanan notebook analisis.
- `laporan/`: Folder penyimpanan laporan akhir proyek.

## Dataset

Dataset yang digunakan adalah **E-Commerce Customer Churn** yang diperoleh dari Kaggle dengan nama file:

`data_ecommerce_customer_churn.csv`

Dataset memiliki 3.941 observasi dan 11 variabel. Variabel target `Churn` terdiri dari dua kategori:
- 0: Pelanggan tidak mengalami churn.
- 1: Pelanggan mengalami churn.

Distribusi kelas awal terdiri atas 3.267 pelanggan tidak churn (82,9%) dan 674 pelanggan churn (17,1%).

## Teknologi dan Library

Proyek ini menggunakan:
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn

## Petunjuk Menjalankan Notebook

Berikut langkah-langkah menjalankan notebook:

1. Buka Google Colab melalui https://colab.research.google.com/.
2. Pilih menu **File → Upload notebook**.
3. Unggah file notebook dari folder `notebooks/`.
4. Siapkan dataset `data_ecommerce_customer_churn.csv`.
5. Jalankan setiap sel kode secara berurutan dari atas ke bawah.
6. Jika diminta mengunggah dataset, pilih file CSV yang telah disiapkan.
7. Tunggu proses pengolahan data, pemodelan, dan evaluasi hingga selesai.
8. Amati hasil visualisasi dan evaluasi model yang ditampilkan pada notebook.

Jika library belum tersedia, jalankan perintah berikut:

```python
!pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
```

## Tahapan Analisis

Tahapan yang dilakukan dalam proyek ini meliputi:

1. Mengimpor library Python.
2. Memuat dataset.
3. Melakukan eksplorasi dan pemeriksaan data.
4. Melakukan pembersihan data.
5. Menangani missing value.
6. Melakukan transformasi variabel kategorikal dan numerik.
7. Membagi data menjadi data latih dan data uji.
8. Menangani ketidakseimbangan kelas menggunakan SMOTE.
9. Membangun model Decision Tree dan Logistic Regression.
10. Melakukan evaluasi dan membandingkan performa model.

## Ringkasan Hasil

Hasil evaluasi keempat model pada data uji adalah sebagai berikut:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Decision Tree sebelum SMOTE | 0,885 | 0,711 | 0,505 | 0,590 |
| Decision Tree sesudah SMOTE | 0,844 | 0,516 | 0,766 | 0,617 |
| Logistic Regression sebelum SMOTE | 0,891 | 0,731 | 0,533 | 0,616 |
| Logistic Regression sesudah SMOTE | 0,757 | 0,390 | 0,860 | 0,536 |

Berdasarkan hasil evaluasi, Decision Tree sesudah SMOTE menghasilkan F1-Score tertinggi sebesar 0,617. Sementara itu, Logistic Regression sesudah SMOTE menghasilkan Recall tertinggi sebesar 0,860. Adapun Logistic Regression sebelum SMOTE memperoleh Accuracy tertinggi sebesar 0,891.

Dengan demikian, pemilihan model terbaik disesuaikan dengan tujuan prediksi, apakah lebih mengutamakan ketepatan prediksi atau kemampuan mendeteksi pelanggan yang berpotensi mengalami churn.

---

**Kelompok G**  
Program Studi Statistika  
Fakultas Matematika dan Ilmu Pengetahuan Alam  
Universitas Jenderal Soedirman  
2026
