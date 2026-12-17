# Data Science Ignite 2026
### Pemetaan Risiko Otomatisasi Pekerjaan Berbasis Kecerdasan Buatan

<p align="center">
  <strong>Intelligent Data Analytics: Shaping Future Workforce, Smart Education, and Digital Economy</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Machine%20Learning-Regression-orange" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Competition-Data%20Science%20Ignite%202026-green" alt="Competition">
  <img src="https://img.shields.io/badge/Status-Completed-success" alt="Status">
</p>

## 1. Tentang Proyek

Repository ini berisi implementasi solusi untuk kompetisi **Data Science Ignite 2026** dengan tema:

> *"Intelligent Data Analytics: Shaping Future Workforce, Smart Education, and Digital Economy"*

Proyek ini bertujuan membangun model prediktif untuk memperkirakan nilai `automation_risk_score` berdasarkan berbagai karakteristik pekerjaan, kebutuhan keterampilan, penggunaan teknologi AI, dan indikator pasar kerja.

Dengan memanfaatkan pendekatan Exploratory Data Analysis (EDA), Feature Engineering, Machine Learning, dan Deep Learning, proyek ini berupaya mengidentifikasi pola yang berkaitan dengan risiko otomatisasi pekerjaan di era perkembangan kecerdasan buatan.

## 2. Latar Belakang dan Tujuan

Perkembangan Artificial Intelligence (AI) membawa perubahan signifikan terhadap dunia kerja. Otomatisasi memungkinkan sebagian tugas dilakukan dengan lebih efisien, tetapi juga mengubah kebutuhan keterampilan dan kompetensi tenaga kerja.

Oleh karena itu, diperlukan pendekatan berbasis data untuk memahami karakteristik pekerjaan yang memiliki tingkat paparan otomatisasi berbeda.

**Tujuan proyek:**

- Menganalisis hubungan antara karakteristik pekerjaan dan risiko otomatisasi.
- Mengidentifikasi fitur yang berkontribusi terhadap prediksi risiko otomatisasi.
- Mengembangkan dan membandingkan beberapa model Machine Learning dan Deep Learning.
- Mengoptimalkan hasil prediksi melalui pendekatan ensemble learning.
- Menghasilkan prediksi `automation_risk_score` untuk data pengujian.

## 3. Struktur Repository

```text
Data-Science-Ignite-2026/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── sample_submission.csv
│
├── notebooks/
│   └── competition.ipynb
│
├── outputs/
│
└── README.md
```

**Deskripsi direktori:**

| Direktori/File | Deskripsi |
|---|---|
| `data/` | Menyimpan dataset pelatihan, pengujian, dan template submission. |
| `train.csv` | Dataset pelatihan yang memuat fitur dan target. |
| `test.csv` | Dataset pengujian untuk menghasilkan prediksi. |
| `sample_submission.csv` | Template format pengumpulan hasil prediksi. |
| `notebooks/` | Menyimpan notebook untuk seluruh proses analisis dan pemodelan. |
| `competition.ipynb` | Notebook utama yang berisi EDA, preprocessing, feature engineering, training, evaluasi, dan submission. |
| `outputs/` | Direktori untuk menyimpan hasil eksperimen dan keluaran analisis. |
| `README.md` | Dokumentasi proyek. |

## 4. Dataset dan Target Prediksi

Dataset yang digunakan menyediakan informasi mengenai karakteristik pekerjaan, kebutuhan keterampilan, penggunaan AI, serta indikator pasar kerja.

### Ringkasan Dataset

| Komponen | Jumlah |
|---|---:|
| Data Training | 32.000 baris |
| Data Testing | 8.000 baris |
| Fitur Awal | 24 |
| Fitur Setelah Feature Engineering | 29 |
| Target | `automation_risk_score` |

Dataset memiliki empat fitur kategorikal dan dua puluh fitur numerik.

### Target Prediksi

Target yang digunakan adalah:

`automation_risk_score`

Target tersebut merupakan variabel numerik kontinu yang merepresentasikan skor risiko otomatisasi pekerjaan.

### Contoh Fitur

| Fitur | Deskripsi |
|---|---|
| `job_role` | Jenis pekerjaan |
| `industry_sector` | Sektor industri |
| `education_level` | Tingkat pendidikan |
| `task_repetition_level` | Tingkat repetisi tugas |
| `creativity_requirement` | Kebutuhan kreativitas |
| `social_interaction_level` | Tingkat interaksi sosial |
| `ai_tool_maturity_score` | Tingkat kematangan teknologi AI |
| `ai_dependency_current` | Ketergantungan AI saat ini |
| `ai_dependency_future` | Ketergantungan AI di masa depan |
| `training_hours_needed` | Kebutuhan jam pelatihan |

## 5. Methodology / Pipeline

Proyek ini menerapkan tahapan analisis data dan pemodelan prediktif sebagai berikut:

```text
Dataset
   |
   v
Exploratory Data Analysis (EDA)
   |
   v
Data Preprocessing
   |
   v
Feature Engineering
   |
   v
Model Training
   |
   v
Cross Validation (5-Fold)
   |
   v
Model Evaluation
   |
   v
Ensemble Learning
   |
   v
Final Prediction
   |
   v
Submission
```

### 5.1 Exploratory Data Analysis (EDA)

Tahapan EDA dilakukan untuk memahami karakteristik dataset melalui:

- Pemeriksaan struktur dan tipe data.
- Analisis missing values.
- Analisis distribusi target.
- Visualisasi distribusi fitur numerik dan kategorikal.
- Analisis korelasi antarfitur.
- Analisis hubungan karakteristik pekerjaan dengan skor otomatisasi.

### 5.2 Data Preprocessing

Tahapan preprocessing meliputi:

- Memeriksa data duplikat.
- Menghapus kolom identitas (`ID`) dari fitur pemodelan.
- Menangani missing values pada `ai_tool_availability` menggunakan kategori `Unknown`.
- Melakukan encoding pada fitur kategorikal.
- Melakukan standardisasi fitur numerik untuk model MLP.

### 5.3 Feature Engineering

Lima fitur baru dikembangkan untuk menangkap hubungan antarvariabel yang relevan dengan otomatisasi pekerjaan.

| Fitur Baru | Deskripsi |
|---|---|
| `ai_dependency_gap` | Selisih ketergantungan AI masa depan dan saat ini. |
| `automation_exposure` | Interaksi antara repetisi tugas dan persentase tugas yang dapat diotomatisasi. |
| `human_skill_index` | Rata-rata kebutuhan kreativitas, interaksi sosial, dan komunikasi. |
| `ai_training_ratio` | Rasio kebutuhan jam pelatihan terhadap ketergantungan AI masa depan. |
| `skill_ai_interaction` | Interaksi kompleksitas keterampilan dan kematangan alat AI. |

Feature engineering meningkatkan jumlah prediktor dari 24 menjadi 29 fitur.

### 5.4 Model Training

Beberapa algoritma digunakan untuk membandingkan performa prediksi.

| Model | Library |
|---|---|
| CatBoost | `catboost` |
| LightGBM | `lightgbm` |
| XGBoost | `xgboost` |
| Multilayer Perceptron (MLP) | `PyTorch` |

Model berbasis gradient boosting digunakan untuk menangkap hubungan nonlinier dan interaksi antarfitur. Sementara itu, MLP digunakan sebagai pendekatan Deep Learning dengan embedding untuk fitur kategorikal.

### 5.5 Validation Strategy

Evaluasi model menggunakan **5-Fold Cross Validation** dengan konfigurasi:

- `n_splits = 5`
- `shuffle = True`
- `random_state = 42`

Setiap model dievaluasi menggunakan Root Mean Squared Error (RMSE).

Semakin rendah nilai RMSE, semakin baik performa prediksi model.

### 5.6 Ensemble Learning

Prediksi dari beberapa model terbaik digabungkan menggunakan weighted averaging.

Bobot yang digunakan untuk menghasilkan submission:

- CatBoost: 10%
- LightGBM: 40%
- XGBoost: 50%

Pendekatan ini digunakan untuk menggabungkan hasil prediksi dari beberapa model dan memperoleh performa validasi yang lebih baik.

## 6. Model Evaluation

Evaluasi dilakukan menggunakan rata-rata RMSE dari lima fold cross validation.

### Perbandingan Model

| Model | Mean CV RMSE | Std CV RMSE |
|---|---:|---:|
| Baseline (DummyRegressor) | 0.296049 | - |
| CatBoost | 0.082584 | 0.000380 |
| LightGBM | 0.082230 | 0.000484 |
| **XGBoost** | **0.081863** | **0.000333** |
| MLP (PyTorch) | 0.091487 | 0.000397 |
| Ensemble | 0.081214 | - |

**Best Single Model: XGBoost**

XGBoost memperoleh nilai rata-rata RMSE terendah di antara model tunggal yang diuji, yaitu **0.081863**.

**Best Ensemble Configuration:**

| Model | Weight |
|---|---:|
| CatBoost | 10% |
| LightGBM | 40% |
| XGBoost | 50% |
| **OOF RMSE** | **0.081214** |

Ensemble menghasilkan OOF RMSE sebesar 0.081214 dan digunakan untuk menghasilkan file submission.

*Catatan: Nilai RMSE merupakan hasil validasi internal pada data training, bukan skor resmi leaderboard kompetisi.*

## 7. Key Findings

Berdasarkan hasil analisis dan pemodelan, beberapa temuan utama adalah:

1. **AI Dependency Future** menjadi salah satu fitur paling menonjol dalam memprediksi risiko otomatisasi.
2. **Task Repetition Level** menunjukkan hubungan positif dengan skor risiko otomatisasi.
3. **Social Interaction Level** dan **Communication Requirement** memiliki hubungan negatif dengan target berdasarkan korelasi Pearson.
4. XGBoost memberikan performa terbaik di antara model tunggal yang diuji.
5. Ensemble learning memberikan hasil validasi internal yang lebih baik dibandingkan model tunggal.

### Strategic Recommendations

Hasil analisis dapat menjadi masukan awal untuk:

- Mengembangkan kurikulum pendidikan yang mengintegrasikan literasi AI dan keterampilan digital.
- Meningkatkan kemampuan komunikasi, kreativitas, kolaborasi, dan pemecahan masalah.
- Mendorong program upskilling dan reskilling bagi tenaga kerja.
- Mengidentifikasi tugas yang berpotensi diotomatisasi untuk mendukung transformasi pekerjaan.

Temuan prediktif ini merupakan alat bantu analisis dan tidak dapat dianggap sebagai kepastian bahwa suatu pekerjaan akan digantikan oleh AI.

## 8. Technologies & Libraries

Proyek ini dikembangkan menggunakan Python dengan beberapa library berikut:

| Library | Kegunaan |
|---|---|
| Pandas | Manipulasi dan analisis data |
| NumPy | Komputasi numerik |
| Matplotlib | Visualisasi data |
| Seaborn | Visualisasi statistik |
| Scikit-learn | Preprocessing, validasi, dan evaluasi model |
| CatBoost | Gradient boosting |
| LightGBM | Gradient boosting |
| XGBoost | Gradient boosting |
| PyTorch | Implementasi neural network |
| SHAP | Interpretasi model |

## 9. How to Run Locally

### 9.1 Clone Repository

```bash
git clone https://github.com/ianion31/Data-Science-Ignite-2026.git

cd Data-Science-Ignite-2026
```

### 9.2 Create Virtual Environment (Optional)

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

Linux / macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 9.3 Install Dependencies

Pastikan Python telah terpasang, kemudian jalankan:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
pip install catboost lightgbm xgboost torch shap
```

### 9.4 Run Jupyter Notebook

Instal Jupyter Notebook:

```bash
pip install notebook
```

Jalankan:

```bash
jupyter notebook
```

Buka notebook berikut:

```text
notebooks/competition.ipynb
```

Jalankan setiap cell secara berurutan untuk melakukan analisis data, preprocessing, feature engineering, pelatihan model, evaluasi, dan pembuatan prediksi.

## 10. Team & Contributors

**Team Name: karep wes**

**Institution:** Institut Teknologi Sepuluh Nopember (ITS)

| Nama | Peran |
|---|---|
| Rayyan Aura Rahman | Ketua Tim |
| Ahmad Fateh Eydil Faiq | Anggota |

**Competition:** Data Science Ignite 2026

**Theme:** Intelligent Data Analytics: Shaping Future Workforce, Smart Education, and Digital Economy.

---

<p align="center">
  <strong>Data Science Ignite 2026 — Team karep wes</strong>
  <br>
  <i>Turning Data into Insights for the Future of Work.</i>
</p>
