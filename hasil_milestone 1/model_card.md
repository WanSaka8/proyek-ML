# Model Card — Prediksi Harga Rumah Jabodetabek

## Tujuan & konteks
Memberi estimasi harga wajar rumah tapak di Jabodetabek bagi calon pembeli, penjual, dan agen sebagai acuan awal.
Bukan pengganti appraisal resmi; tidak untuk apartemen/ruko; tidak untuk keputusan kredit tanpa penilaian manusia.

## Data
- Sumber: Kaggle "Daftar Harga Rumah Jabodetabek" (scraping iklan rumah123.com), MD5 6965a83e316713b5d7565dec3590e17a
- Data mentah 3,553 baris x 27 kolom; dipakai 3,552 rumah setelah filter
- Split: training 2,841 / test 711 (80/20, seed 42)
- Periode: satu kali scraping, tanpa kolom tanggal

## Metodologi
- Model final: Linear Regression (Baseline); fitur: 20 fitur asli; PCA: None
- Hyperparameter: default (lihat log eksperimen)
- Target dilatih dalam skala log1p, prediksi dikembalikan ke Rupiah
- Validasi: GroupKFold-5 pada training set (kunci listing kembar); test set dibuka satu kali
- Baseline pembanding: Dummy (median) dan Linear Regression

## Hasil
- CV (GroupKFold-5): MAE Rp 1,218,035,828 ± 254,229,337; R2 0.672 ± 0.101; MAPE 27.4%
- Test: MAE Rp 2,224,075,757 (CI95 1,108,547,301 – 4,156,815,872); R2 0.094 (CI95 0.029 – 0.719); MAPE 25.8% (CI95 23.7 – 28.1)
- Per kota (test, median APE):  Jakarta Barat 8.8%,  Jakarta Timur 9.1%,  Depok 13.9%,  Tangerang 18.3%,  Jakarta Selatan 18.7%,  Bekasi 19.9%,  Bogor 21.2%,  Jakarta Utara 21.4%,  Jakarta Pusat 42.3%

## Keterbatasan & risiko
- Target adalah harga iklan, bukan harga transaksi
- Koordinat hanya per kawasan; tidak ada informasi akses jalan/tol, banjir, atau kondisi lingkungan
- 208 baris test punya listing kembar di training set
- Harga berubah seiring waktu (tidak ada kolom tanggal) -> perlu dilatih ulang dengan data baru
- Error terbesar pada rumah dengan harga/ukuran tidak biasa; prediksi untuk rumah mewah perlu kehati-hatian
