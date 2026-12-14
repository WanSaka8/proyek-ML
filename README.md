# Prediksi Harga Rumah Jabodetabek — Final Project Machine Learning

**Project ID A01 · Kelompok Koboy — Program Studi Informatika, Universitas Mikroskil**

| Nama | NIM |
|---|---|
| Wan Saka Nasa | 231111488 |
| Joni Fernando S | 231111598 |
| Percaya Mendrofa | 231110553 |

Kelas: [diisi]

Proyek ini membangun model regresi (*classical machine learning*) untuk mengestimasi harga wajar rumah tapak di
Jabodetabek berdasarkan ukuran, fasilitas, legalitas, kondisi, dan lokasi rumah.

- **Target:** `price_in_rp` (harga iklan dalam Rupiah); model final memprediksi log(harga per m² bangunan) lalu
  mengembalikannya ke Rupiah.
- **Metrik:** MAE dalam Rupiah (metrik keputusan), RMSE, R², MAPE, median APE, PPE10, dan PPE20.
- **Validasi:** test set 20% (711 rumah) dikunci sejak Milestone 1 dan dibuka satu kali di Milestone 7; perbandingan memakai
  GroupKFold-5 pada training set (listing kembar selalu berada pada *fold* yang sama) dan, sejak Milestone 5–6, 15 *fold*
  berulang (3 *seed* × 5). Sebuah perubahan dianggap terbukti lebih baik jika MAE turun **dan** unggul pada ≥ 80% *fold*.

## Hasil utama

| Tahap | Model | MAE GroupKFold-5 | MAE test (711 rumah) |
|---|---|---|---|
| Milestone 1 (*baseline*) | Linear Regression | Rp1.218.035.828 | Rp2.224.075.757 |
| Milestone 4 | C2: HistGradientBoosting + target harga per m² | Rp1.064.145.068 | – |
| Milestone 6–7 (**model final**) | C2 parameter Milestone 4 | Rp1.064.145.068 (15 *fold*: Rp1.084.085.848) | **Rp1.879.338.202** |

Pada test set, model final mencapai median APE **11,85%** (*baseline* 18,42%) dan **69,6%** rumah diprediksi dalam ±20%
(*baseline* 54,1%). Selisih MAE terhadap *baseline* −Rp344.737.555 dengan CI95 *bootstrap* −Rp547.519.283 hingga
−Rp184.447.941. Satu iklan seharga Rp580 miliar (label tidak wajar) menyumbang 42,9% total kesalahan absolut test; tanpa
rumah tersebut MAE menjadi Rp1,074 miliar. Fitur paling berpengaruh adalah luas bangunan, diikuti lokasi (kecamatan,
kota, jarak ke pusat) dan daya listrik.

## Dataset

**Daftar Harga Rumah Jabodetabek** — https://www.kaggle.com/datasets/nafisbarizki/daftar-harga-rumah-jabodetabek
(file `jabodetabek_house_price.csv`, 3.553 baris × 27 kolom, MD5 `6965a83e316713b5d7565dec3590e17a`).
Dataset tidak disimpan di repositori ini; notebook mengunduhnya langsung melalui Kaggle API.

## Struktur repositori

```
proyek-ML/
├── README.md
├── milestone1/                                   # UTS (Milestone 1) — tidak diubah
│   ├── ProjectHargaRumah_Jabodetabek_final.ipynb
│   ├── Laporan_UTS_ML_Prediksi_Harga_Rumah_Jabodetabek.pdf
│   └── hasil_milestone1/                         # tabel, grafik, log eksperimen, model card
├── milestone2_7/                                 # Milestone 2 sampai 7 dalam satu notebook
│   ├── ProjectHargaRumah_Milestone2_7.ipynb       # Bagian 2 = M2, 3 = M3, 4 = M4, 5 = M5, 6 = M6, 7 = M7
│   ├── laporan/                                  # Laporan_Milestone2 … Laporan_Milestone7 (PDF)
│   ├── hasil_m2/ … hasil_m5/                     # hasil Milestone 2–5
│   ├── hasil_m6/                                 # re-evaluasi, validitas, keputusan preprocessing, trial tuning,
│   │                                             # perbandingan multi-model, config_m6.json, experiment_log_m6.csv
│   └── hasil_m7/                                 # model_final.joblib, model_card.md, evaluasi test, interpretasi,
│                                                 # analisis kesalahan, robustness, reproducibility, config_m7.json
└── final_project/
    ├── Presentation_Report_A01_Koboy_Prediksi_Harga_Rumah_Jabodetabek.pdf
    └── Slide_Presentasi_A01_Koboy_Prediksi_Harga_Rumah_Jabodetabek.pdf
```

Notebook `ProjectHargaRumah_Milestone2_7.ipynb` menggantikan `ProjectHargaRumah_Milestone2_5.ipynb`: Bagian 2–5 identik,
dan Bagian 6.3.1 membuktikan bahwa 11 hasil kunci Milestone 1–5 tereproduksi persis.

## Ringkasan setiap milestone

| Milestone | Isi |
|---|---|
| 1 (UTS) | Perumusan masalah, data understanding, EDA, *preprocessing*, fitur turunan awal, *baseline* (Dummy, Linear Regression), kandidat (Ridge, Lasso, Random Forest, Gradient Boosting), validasi silang, uji PCA, seleksi fitur, *tuning*, dan *error analysis* |
| 2 | Model tambahan: **Support Vector Regression** (*margin-based*) dan **Gaussian Process Regression** (probabilistik, interval prediksi 95%) |
| 3 | Analisis fitur, *feature engineering* (*target encoding* kecamatan, luas per kamar, rasio kamar mandi, indikator umur kosong), *feature selection* *mutual information* di dalam *fold*, konfigurasi fitur A/B/C/D |
| 4 | Diagnosis model terbaik, **HistGradientBoosting** dengan kategori native, *loss* tahan *outlier*, target **harga per m²**, *stacking*, dan rekomendasi model C2 |
| 5 | Diagnosis C2: distribusi kesalahan, segmen, sensitivitas, kurva diagnostik, *learning curve*, robustness dan stabilitas, rencana optimasi |
| 6 | Re-evaluasi Milestone 1–5, validitas eksperimen, keputusan *preprocessing*, *tuning* Ridge (Grid Search), SVR, Random Forest, HistGradientBoosting (Optuna TPE) dan Random Search pembanding, perbandingan multi-model, pemilihan model final |
| 7 | Evaluasi test set satu kali dengan *bootstrap*, *permutation importance*, *partial dependence*/ICE, efek lokasi, analisis kesalahan, robustness, reproducibility, *model card*, dan integrasi Milestone 1–7 |

## Cara menjalankan

1. Buka `milestone2_7/ProjectHargaRumah_Milestone2_7.ipynb` di Google Colab.
2. Siapkan token Kaggle: login ke kaggle.com → foto profil → **Settings** → bagian **API** → **Create New Token**
   (jika tersedia dua pilihan, pilih yang mengunduh `kaggle.json`). File ini rahasia dan **tidak boleh** diunggah ke repositori.
3. Pilih *Runtime → Run all*, lalu unggah `kaggle.json` saat sel `files.upload()` meminta.
4. Satu kali *Run all* memerlukan sekitar 85–90 menit (run tercatat 85,7 menit). Seluruh keluaran tersimpan di
   `hasil_m2/` sampai `hasil_m7/` dan diunduh otomatis sebagai `hasil_milestone2_7.zip`.
5. Seluruh proses acak memakai `SEED = 42` (susunan *fold* berulang memakai *seed* 1, 2, 3). Versi library tercatat di
   `requirements.txt` pada setiap folder hasil.

Lingkungan run: Python 3.13.18, numpy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1, scipy 1.16.3, matplotlib 3.10.0,
optuna 5.1.0, joblib 1.6.0.

### Memakai model final

`hasil_m7/model_final.joblib` berisi estimator `ModelHarga` lengkap (pemilihan kolom, *pipeline* *preprocessing*, dan
HistGradientBoosting). Jalankan sel Bagian 1 dan 6.2 notebook terlebih dahulu agar kelas `ModelHarga`, `SeleksiMI`,
`TEHierarkis`, dan `HGBKategorikal` terdefinisi, lalu:

```python
import joblib
model = joblib.load('hasil_m7/model_final.joblib')
harga = model.predict(df_rumah)   # df_rumah: DataFrame dengan kolom data mentah; keluaran dalam Rupiah
```

## Dokumentasi eksperimen

| File | Isi |
|---|---|
| `hasil_m2/` … `hasil_m5/` | Konfigurasi, log eksperimen, dan tabel Milestone 2–5 |
| `hasil_m6/config_m6.json` | Validasi, *scoring*, *random state*, *pipeline*, keputusan *preprocessing*, kandidat, ruang pencarian, anggaran, aturan keputusan, dan hasil |
| `hasil_m6/tabel_m6_trial_*.csv` | Seluruh trial Grid Search, Optuna, dan Random Search |
| `hasil_m6/experiment_log_m6.csv` | Reproduksi Milestone 1–5, keputusan *preprocessing*, dan perbandingan multi-model |
| `hasil_m7/config_m7.json` | Model final, parameter, fitur terpilih, prosedur evaluasi, interpretasi, robustness, versi |
| `hasil_m7/model_card.md` | Penggunaan, data, kinerja, fitur terpenting, keterbatasan, dan cara memuat model |
| `hasil_m7/tabel_m7_reproducibility.csv` | Tujuh pemeriksaan reproducibility (seluruhnya lolos) |
| `hasil_m6/angka_laporan_m6_m7.csv` | Ringkasan angka utama berkode yang dirujuk laporan Milestone 6–7 |

## Keterbatasan dan pengembangan

Label berupa harga iklan (sebagian tidak wajar), contoh rumah mewah sedikit, model bergantung pada informasi kecamatan,
dan celah MAE latih–validasi masih besar (84,2%). *Target encoding* hierarkis kota → kecamatan terbukti menurunkan MAE
3,40% pada 15 *fold*, tetapi belum dipakai model final karena aturan pemilihan sudah ditetapkan sebelum hasilnya terlihat;
konfigurasi ini menjadi kandidat pengembangan berikutnya bersama penyaringan label berbasis harga per m², data transaksi,
dan fitur lingkungan.
