# Komparasi Model Machine Learning untuk Prediksi Harga Telur Ayam Ras Kota Tegal dengan Analisis SHAP-LIME

Repositori kode penelitian prediksi harga telur ayam ras Kota Tegal berdasarkan data Pusat Informasi Harga Pangan Strategis (PIHPS) Bank Indonesia. Penelitian membandingkan delapan konfigurasi model dengan evaluasi temporal dan menjelaskan Ridge Optuna menggunakan SHAP dan LIME.

## Tim penelitian

Kelompok 07 — Pembelajaran Mesin, Universitas Nusa Mandiri.

- Andri Miftahul Akhyar
- Rizki Kurnia Sandi
- Hapid Mizan

Dosen pengampu dan penulis bersama artikel: Dr. Irwansyah Saputra, M.Kom.

## Data dan protokol evaluasi

- Sumber: [PIHPS Nasional – Tabel Harga Berdasarkan Komoditas](https://www.bi.go.id/hargapangan/TabelHarga/PasarTradisionalKomoditas).
- Objek: harga telur ayam ras Kota Tegal, 3 Januari 2022–30 September 2026.
- 1.238 tanggal pada sumber, 1.220 harga tersedia, 18 harga kosong.
- 1.180 observasi setelah pembentukan fitur dan penghapusan 58 baris tidak lengkap (18 target kosong dan 40 target tersedia dengan prediktor tidak lengkap).
- Tujuh fitur: Lag_1, Lag_2, SMA_2, SMA_3, Month, WeekOfYear, DayOfYear.
- Pembagian kronologis 80:20: 944 observasi training (6 Januari 2022–20 Oktober 2025) dan 236 observasi testing (21 Oktober 2025–30 September 2026).
- Evaluasi rolling one-step-ahead dengan pembaruan riwayat harga aktual. Parameter model tidak diperbarui selama testing.
- Dataset Excel asli disertakan di `data/`. Lihat `data/README.md` untuk tautan sumber salinan dan SHA-256.

## Struktur repositori

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── UAS_Kode_Final_Kelompok_07.ipynb
├── data/
│   ├── README.md
│   └── Dataset_PIHPS_Telur_Tegal.xlsx
├── results_paper/
│   └── 33 artefak hasil historis penelitian
└── results_run/
    └── 33 artefak hasil eksekusi notebook
```

### Pemisahan hasil

- **`results_paper/`**: salinan artefak historis dari arsip asli penelitian yang digunakan untuk menyusun full paper. Nama file dibuat umum; isi file tidak diubah. File `09_Benchmark_Inferensi.csv` menyimpan mean, median, dan P95 yang dilaporkan pada Tabel 4 artikel.
- **`results_run/`**: keluaran notebook. Folder ini berisi artefak run ulang notebook versi publikasi di Google Colab pada 23 Desember 2026, termasuk diagram horizontal yang dihasilkan notebook. Saat notebook dijalankan kembali, folder ini diisi ulang.
- Hasil eksekusi baru tidak menimpa arsip historis. Waktu inferensi bergantung pada CPU, beban sistem, thread, dan versi library; angka timing hasil eksekusi ulang tidak harus identik dengan angka historis.
- Notebook versi publikasi telah menjalankan 24 sel kode di Google Colab pada 23 Desember 2026 tanpa error. Semua delapan konfigurasi berstatus sesuai toleransi; dataset asli, hasil prediksi, metrik akurasi, SHAP/LIME, dan model tersimpan identik dengan hasil sebelumnya. Pengukuran waktu inferensi berbeda sebagaimana lazimnya. Sel 2.6a menampilkan benchmark historis dari CSV arsip asli, diperiksa melalui eksekusi terpisah setelah folder results_paper tersedia.

## Cara menjalankan

### Google Colab

1. Unduh seluruh repositori atau ekstrak arsip repositori, lalu simpan direktori lengkap beserta folder `data/`, `results_paper/`, dan `results_run/` di lingkungan Colab.
2. Jadikan direktori tersebut sebagai working directory. Pastikan `data/Dataset_PIHPS_Telur_Tegal.xlsx` dapat dibaca dari working directory.
3. Buka `UAS_Kode_Final_Kelompok_07.ipynb`. Jalankan sel berurutan. Sel awal memasang beberapa library tambahan; Colab menyediakan library umum yang diperlukan. Versi yang tercatat pada eksekusi penelitian dapat diperiksa di `results_paper/metadata_lingkungan.json`.
4. Notebook memverifikasi SHA-256 dataset sebelum mengolah data. Jika dataset belum tersedia, notebook mencoba unduhan otomatis dari tautan Drive.
5. Notebook menyimpan hasil di `results_run/`. Bagian akhir membuat `experiment_results.zip`, berisi 33 artefak hasil eksekusi dan dataset Excel asli yang telah diverifikasi. ZIP hasil eksekusi ini tidak memuat seluruh repositori.
6. Unduh arsip atau simpan hasil yang diperlukan. Jangan menimpa folder `results_paper/`.

### Jupyter lokal

Gunakan Python yang kompatibel dengan dependensi yang tercatat pada `requirements.txt` (lingkungan penelitian asli: Python 3.13.18, Linux, CPU). Dari root repo:

```bash
python -m pip install -r requirements.txt
jupyter notebook UAS_Kode_Final_Kelompok_07.ipynb
```

Versi komponen utama mengikuti metadata hasil penelitian. Versi beberapa dependensi pendukung tidak tercatat sehingga tidak dipin. PyTorch pada eksperimen asli menggunakan build CPU; ketersediaan wheel bergantung pada platform Python. Pemasangan lingkungan baru perlu diverifikasi di platform yang digunakan. Notebook memaksa perangkat CPU dan menggunakan seed 42.

## Konfigurasi dan reproduktibilitas

Delapan konfigurasi: Naive Lag_1, Ridge Default, SVR Tuned, XGBoost Tuned, Ridge Tuned, Ridge Optuna, MLP Baseline, dan MLP Regularized. Konfigurasi Classical ML ditentukan melalui eksperimen validasi temporal sebelumnya; jumlah epoch MLP juga telah ditentukan melalui validasi sebelumnya. Notebook mereproduksi pelatihan final menggunakan parameter tersebut; pencarian ulang hyperparameter dan pemilihan epoch bukan bagian eksekusi notebook ini. Data testing tidak digunakan untuk memilih parameter maupun epoch.

Ringkasan hasil historis (data testing 236 observasi):

| Model | MAE (Rp/kg) | RMSE (Rp/kg) | MAPE (%) | R² | Mean inferensi (ms) |
|---|---:|---:|---:|---:|---:|
| Naive Lag_1 | 143.6441 | 264.0942 | 0.5107 | 0.9846 | 0.0124 |
| Ridge Default | 157.0203 | 257.0833 | 0.5585 | 0.9854 | 1.4410 |
| SVR Tuned | 280.9213 | 395.9346 | 0.9741 | 0.9654 | 1.5577 |
| XGBoost Tuned | 195.0289 | 290.3365 | 0.6935 | 0.9814 | 4.5575 |
| Ridge Tuned | 161.3751 | 256.4435 | 0.5743 | 0.9855 | 1.8984 |
| Ridge Optuna | 157.2654 | 256.3292 | 0.5598 | 0.9855 | 1.4943 |
| MLP Baseline | 195.5626 | 292.9148 | 0.7032 | 0.9810 | 1.4369 |
| MLP Regularized | 287.1844 | 368.4503 | 0.9993 | 0.9700 | 1.6222 |

Sumber: `results_paper/06_Metrik_Running.csv` dan `results_paper/09_Benchmark_Inferensi.csv`. Pembandingan bersifat deskriptif. SHAP dan LIME menunjukkan pola kontribusi fitur historis pada tiga kasus kesalahan terbesar Ridge Optuna; interpretasi tersebut bukan bukti kausalitas.

## Atribusi dan penggunaan data

Data bersumber dari PIHPS Bank Indonesia. Dataset dalam repositori merupakan salinan file asli yang digunakan tim; lihat `data/README.md` untuk provenance dan verifikasi integritas. Penggunaan kembali data harus memperhatikan ketentuan sumbernya. Tidak ada klaim kepemilikan atas data PIHPS. Naskah artikel yang belum diterbitkan dan dokumen administrasi akademik tidak termasuk dalam repositori.
