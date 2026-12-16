# K-Medoids Market Clustering — Colab

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/amathreejr-cell/kmedoids-market-clustering-colab/blob/main/notebooks/KMedoids_Market_Clustering.ipynb)

Repository publik untuk menjalankan ulang model penelitian klasterisasi 160 negara berdasarkan enam indikator World Bank periode 2020–2024.

## Isi repository

- `notebooks/KMedoids_Market_Clustering.ipynb`: pipeline PAM original, evaluasi, stabilitas, profil, dan visualisasi.
- `notebooks/data/`: enam fitur sumber, identitas negara, dan label final untuk validasi.
- `requirements.txt`: pin dependensi proyek.
- `notebooks/README_NOTEBOOK.md`: petunjuk Colab, Drive, upload manual, dan VS Code.

## Mulai di Colab

Klik badge **Open in Colab**, lalu pilih **Runtime → Run all**. Notebook menginstal dependensi, mencari data di Drive/folder proyek, mengunduh CSV dari repository ini bila perlu, atau meminta upload manual.

Model final terkunci pada PAM original, `k=3`, StandardScaler Z-score, Euclidean, BUILD, medoid BIH/LBR/CAN, dan ukuran cluster 85/38/37. Klaster hanya mengukur kemiripan profil indikator, bukan profitabilitas atau keberhasilan ekspansi bisnis.
