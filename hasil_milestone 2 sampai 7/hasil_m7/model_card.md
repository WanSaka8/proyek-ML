# Model Card — Prediksi Harga Rumah Jabodetabek (Model Final)

**Kelompok Koboy, Program Studi Informatika, Universitas Mikroskil** · dibuat otomatis oleh notebook Milestone 2-7

## Ringkasan
- Model: C2 HGB parameter M4 (`ModelHarga` + HGBKategorikal)
- Target: `price_in_rp` (Rupiah); representasi target `per_m2`; bobot sampel alpha = 0.0
- Alasan pemilihan: akurasi setara dengan HistGradientBoosting (Optuna) (tidak terbukti berbeda) dan lebih stabil (CV 19.7% vs 22.3%)

## Penggunaan yang dimaksud
Estimasi harga wajar rumah tapak di Jabodetabek dari ukuran, fasilitas, legalitas, kondisi, dan lokasi iklan.
Bukan untuk apartemen, tanah kosong, atau properti di luar Jabodetabek, dan bukan pengganti penilaian (appraisal) resmi.

## Data
Daftar Harga Rumah Jabodetabek (Kaggle, MD5 6965a83e316713b5d7565dec3590e17a); 2,841 rumah training (anomali dibuang hanya saat
pelatihan: 18 rumah), 711 rumah test yang dikunci sejak Milestone 1.

## Kinerja
| Evaluasi | MAE (Rp) | R² | MAPE | Median APE | PPE20 |
|---|---|---|---|---|---|
| CV GroupKFold-5 | 1,064,145,068 | 0.711 | 23.14% | 15.00% | 61.1% |
| CV 15 fold berulang | 1,084,085,848 | 0.681 | 23.65% | 14.96% | 62.1% |
| Test set (CI95 bootstrap) | 1,879,338,202 (822,862,542 – 3,738,736,573) | 0.113 (0.033 – 0.836) | 19.30% | 11.85% | 69.6% |

## Fitur paling berpengaruh (permutation importance, kenaikan MAE)
- building_size_m2: +Rp2,425.6 juta
- building_land_ratio: +Rp480.6 juta
- district: +Rp270.8 juta
- city: +Rp223.0 juta
- dist_to_center_km: +Rp201.2 juta

## Keterbatasan
- Label berupa harga iklan, bukan harga transaksi; sebagian iklan memiliki harga per m² yang tidak wajar.
- Kesalahan Rupiah terkonsentrasi pada rumah mahal: 5% rumah test menyumbang 78.9% total kesalahan absolut.
- Kecamatan yang tidak dikenal menaikkan MAE test +16.0%.
- Data berasal dari satu periode scraping, sehingga perubahan harga pasar dari waktu ke waktu tidak tercakup.

## Reproducibility
SEED = 42; versi: {'python': '3.13.18', 'numpy': '2.4.6', 'pandas': '2.2.3', 'scikit-learn': '1.6.1', 'scipy': '1.16.3', 'matplotlib': '3.10.0', 'optuna': '5.1.0', 'joblib': '1.6.0'}; muat model dengan `joblib.load('model_final.joblib')` setelah sel Bagian 1 dan 6.2 notebook dijalankan.
