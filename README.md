# Nutrient-Prediction-from-NIR-Spectral-Data

## 1. Overview / Deskripsi Singkat
Project ini membangun model machine learning untuk memprediksi kandungan nutrisi pakan ternak (misalnya protein kasar, serat kasar, abu, bahan kering, dan lainnya) menggunakan sinyal spektroskopi Near-Infrared (NIR) yang dilaksanakan di Kelompok ternak Tri Mulyo Tengger.
Model ini memungkinkan estimasi cepat, tanpa proses laboratorium, sehingga sangat bermanfaat untuk proses formulasi pakan, pengawasan kualitas, dan efisiensi produksi.

## 2. Dataset
Sumber: Dataset NIR spektrum + tabel nutrisi dari dosen Peternakan dan hasil pengambilan mandiri data sensor nir dari alatnya.
Format: CSV
Fitur:
- Ratusan variabel panjang gelombang (X) → sinyal NIR
- Nilai nutrisi lab (Y):
- Protein Kasar
- Lemak Kasar
- Serat Kasar
- Abu
- Bahan Kering
- dll

Dataset tambahan:
- File Excel berisi perbandingan Prediksi vs Aktual dari alat NIR (real testing).

## 3. Tools & Libraries
Project ini dikembangkan menggunakan:
- Python
- NumPy, Pandas – data cleaning & processing
- Scikit-Learn – modelling (Linear Regression, Random Forest, SVR, PLSR)
- SciPy – fungsi statistik
- Pipeline SKLearn – preprocessing otomatis
- Jupyter Notebook

## 4. Objective / Tujuan Project
- Membangun model machine learning untuk memetakan spektrum NIR → nilai nutrisi pakan
- Mengurangi ketergantungan pada uji lab
- Mempercepat proses analisis nutrisi
- Memberikan insight fitur spektral yang paling berpengaruh
- Menjadi dasar pengembangan alat portabel prediksi nutrisi pakan

## 5. Workflow / Alur Pengerjaan

a. Data Pipeline:
1. Load dataset NIR
2. Cleaning: remove duplicates, fill missing values
3. Feature & target separation (X & Y)
4. SNV preprocessing (Standard Normal Variate)
5. Scaling (StandardScaler)
6. PCA (opsional)
7. Train-test split
8. Train model (PLSR, Random Forest, Linear Regression, SVR)
9. Evaluate (RMSE, MAE, R²)
10. Visualisasi: Prediksi vs Aktual, PCA, correlation
11. Validasi dengan data alat NIR (Excel testing)

## 6. Proses Teknis Utama
a. Preprocessing
Menggunakan pipeline berikut:
- SNV (Standard Normal Variate)
Membersihkan noise spektrum dan baseline correction
- StandardScaler
Menormalkan spektrum
- PCA
Mengurangi dimensi spektral sekaligus menangkap komponen penting

b. Modelling
Model yang dicoba:
- Partial Least Square Regression (PLSR)
- Random Forest Regressor
- Linear Regression
- SVR

Evaluasi menggunakan:
- R² Score
- RMSE
- MAE

## 7. Hasil & Insight
- Model mampu memprediksi kandungan nutrisi utama menggunakan data NIR dengan ketentuan kondisi tertentu.
- Preprocessing (SNV + scaling) meningkatkan akurasi model secara signifikan.
- PCA membantu mengurangi noise spektrum.
- Random Forest dan PLSR cenderung memiliki performa terbaik.

## 8. Visualisasi
<img width="1828" height="883" alt="image" src="https://github.com/user-attachments/assets/06205d88-49fe-4763-8533-011c3d949c90" />
Perbandingan protein kasar pada data asli dengan hasil kedua testing dengan sensor nir pada pakan. Testing ini dilakukan dalam kondisi yang berbeda.

Namun dalam prediksi fisik kasar seperti serat kasar tidak memiliki banyak perbedaan.
<img width="1828" height="883" alt="image" src="https://github.com/user-attachments/assets/0180a775-2efd-4a8d-b831-b8dce0f36b22" />

## 9. Kesimpulan Project
- Pipeline NIR ML berhasil dibuat dari preprocessing sampai deployment kecil.
- Model dapat memprediksi nilai nutrisi utama dengan cukup baik.
- Dapat dikembangkan sebagai alat prediksi nutrisi portabel, mempercepat Quality Control pakan.
- Tersedia dataset + notebook + hasil pengujian sehingga mudah direproduksi.
