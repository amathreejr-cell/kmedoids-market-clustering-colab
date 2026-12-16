# Notebook Reproducibility Colab

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/amathreejr-cell/kmedoids-market-clustering-colab/blob/main/notebooks/KMedoids_Market_Clustering.ipynb)

Repository publik: https://github.com/amathreejr-cell/kmedoids-market-clustering-colab

File utama: `KMedoids_Market_Clustering.ipynb`.

Notebook menghitung ulang model final dari enam fitur mentah, lalu memvalidasi hasilnya terhadap referensi final yang disertakan. Paket data kecil yang dibutuhkan notebook ada di `notebooks/data/`:

- `dataset_analisis_awal.csv`: 160 baris, enam indikator rata-rata 2020–2024 dalam satuan asli.
- `identitas_entitas.csv`: urutan baris, kode/nama negara, kawasan, dan pendapatan.
- `reference_final_membership.csv`: kode negara, label, dan penanda medoid dari keanggotaan final Fase 10; hanya dipakai sebagai pembanding.

Ketiga berkas salinan pendukung tersebut dibuat dari file proyek yang sudah ada. CSV sumber di `data/processed/` dan hasil penelitian tidak diubah.

## Jalankan di Google Colab

1. Unggah seluruh folder `KMEDOIDS-MARKET-CLUSTERING` ke Google Drive atau unggah notebook beserta folder `notebooks/data/` ke runtime Colab. Jika memakai Drive, mount Drive pada Colab, lalu isi `DATA_DIR` pada sel pemuatan data dengan folder Drive yang memuat tiga CSV tersebut.
2. Buka `KMedoids_Market_Clustering.ipynb` di Google Colab dan pilih **Runtime → Run all**. Jika dataset tidak ditemukan otomatis, sel pemuatan data menyediakan upload manual ketiga CSV.
3. Sel pertama memasang versi dependensi yang sama dengan proyek. Jalankan ulang runtime jika Colab meminta setelah instalasi.
4. Di akhir, periksa tulisan `SEMUA VALIDASI LULUS`. Notebook menegaskan jumlah negara, fitur, medoid, ukuran cluster, metrik, keanggotaan dan stabilitas.

Notebook tidak merujuk ke jalur Windows lokal dan tidak mengambil data simulasi atau data indikator terbaru dari API. Jika data lokal/Drive tidak tersedia, notebook mengunduh tiga CSV snapshot dari folder `notebooks/data/` repository publik; upload manual tetap tersedia sebagai fallback.

## Jalankan lokal / Visual Studio Code

Dari folder proyek, pilih kernel `.venv` dan jalankan semua sel notebook. Dependensi inti sudah dipatok di `../requirements.txt`. Untuk memulihkan environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Versi inti yang diuji pada environment proyek: Python 3.13.7, NumPy 2.2.6, pandas 2.3.0, SciPy 1.15.3, scikit-learn 1.7.0, kmedoids 0.5.5, dan Matplotlib 3.10.3. `requirements.txt` di root sudah memuat versi-versi tersebut, jadi tidak perlu dependensi tambahan untuk notebook.

## Konfigurasi dan batas interpretasi

Model: StandardScaler Z-score pada enam fitur, jarak Euclidean 160×160, PAM original melalui `kmedoids.pam`, `init="build"`, `k=3`, `max_iter=100`, `random_state=2026`. Uji stabilitas mengulang PAM random pada seed `[11, 22, 33, 44, 55, 66, 77, 88, 99, 2026]`.

Hasil final yang diuji: medoid BIH/LBR/CAN, ukuran cluster 85/38/37, Silhouette 0.324668060229, DBI 1.286858008288, PAM loss 197.549009048137, mean ARI 1.000 dan mean Medoid Jaccard 1.000. Notebook berhenti dengan assertion jika hasil tidak cocok dalam toleransi yang tercantum di sel validasi.

Label klaster adalah hasil partisi tanpa label. Cluster menggambarkan kemiripan indikator makroekonomi dan digital; ia tidak membuktikan permintaan, profitabilitas, keamanan investasi, atau keberhasilan ekspansi. PCA hanya digunakan untuk visualisasi.
