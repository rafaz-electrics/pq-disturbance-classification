# Klasifikasi Gangguan Kualitas Daya dengan Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rafaz-electrics/pq-disturbance-classification/blob/main/notebooks/01_random_forest.ipynb)

Repositori ini berisi kode tugas akhir mata kuliah Machine Learning: klasifikasi 13 kelas sinyal gangguan kualitas daya (*power quality disturbances*) menggunakan **Random Forest** pada *PQ Disturbances Dataset* (Mendeley Data).

## Ringkasan

| Komponen | Keterangan |
|---|---|
| Dataset | PQ Disturbances Dataset v4, 750 sampel, 13 kelas (12 gangguan + sinus murni) |
| Fitur | 21 fitur laten hasil kompresi *autoencoder* dari 72 fitur statistik DWT (Daubechies level 8) |
| Model | `RandomForestClassifier(n_estimators=100, random_state=42)` |
| Pembagian data | 80:20 terstratifikasi (600 latih, 150 uji) |
| Evaluasi | Accuracy, precision, recall, F1-score, confusion matrix, Stratified 5-Fold CV, MDI dan permutation importance |

## Hasil

| Metrik | Nilai |
|---|---|
| Accuracy holdout (150 sampel uji) | 88,00% |
| Macro F1-score | 0,8819 |
| Rata-rata accuracy Stratified 5-Fold CV | 89,20% ± 3,11% |
| Accuracy data latih | 100,00% |

![Confusion matrix](figures/confusion_matrix_rf.png)

Catatan penting:

- **Label numerik 0–12 tidak dijelaskan oleh penyusun dataset.** Dengan mencocokkan jumlah sampel terhadap `PQ Dataset.xlsx`, hanya label 0 (harmonik) dan label 7 (sinus murni) yang dapat dipastikan. Label 1/10 dan 6/9 hanya dapat dipersempit menjadi pasangan, sedangkan tujuh label lainnya (60 sampel masing-masing) tidak dapat dibedakan.
- **Fitur X2–X61 adalah neuron laten *autoencoder*,** bukan statistik wavelet, sehingga *feature importance* tidak dapat ditafsirkan secara fisik.
- Versi awal notebook memakai `iloc[1:751]` sehingga satu sampel valid terbuang. Notebook ini sudah memakai `iloc[0:750]` (750 sampel).

## Struktur repositori

```
pq-disturbance-classification/
├── notebooks/
│   └── 01_random_forest.ipynb   # notebook utama, lengkap dengan output
├── figures/                     # grafik yang dipakai di laporan
├── data/
│   └── README.md                # cara mengunduh dataset (data tidak disertakan)
├── requirements.txt
├── LICENSE
└── README.md
```

## Cara menjalankan

**Google Colab (disarankan).** Klik lencana *Open in Colab* di atas, unduh file ZIP dataset (lihat [`data/README.md`](data/README.md)), lalu jalankan semua sel. Sel pertama akan meminta Anda mengunggah file ZIP tersebut.

**Lokal.** Notebook memakai `google.colab.files.upload()` untuk mengunggah data. Pada sel pertama, ganti tiga baris berikut:

```python
from google.colab import files
uploaded = files.upload()
zip_name = next(iter(uploaded))
```

dengan path file lokal:

```python
zip_name = 'data/PQ Disturbances Dataset.zip'
```

Kemudian pasang dependensi:

```bash
pip install -r requirements.txt
```

## Dataset

Dataset **tidak disertakan** di repositori ini. Unduh dari sumber aslinya:

> Veeramsetty, V., Gundapu, R. K., Aitha, D., & Aluri, N. (2026). *PQ Disturbances Dataset* (Version 4) [Data set]. Mendeley Data. https://doi.org/10.17632/nkdpg8mn4f.4

Paper penyusun dataset:

> Veeramsetty, V., Aitha, D., Aluri, N., Gundapu, R. K., & Salkuti, S. R. (2024). Power quality disturbances classification using autoencoder and radial basis function neural network. *International Journal of Emerging Electrical Power Systems, 25*(6), 817–842. https://doi.org/10.1515/ijeeps-2023-0143

## Lisensi

Kode di repositori ini dirilis di bawah lisensi MIT (lihat [`LICENSE`](LICENSE)). Lisensi tersebut tidak berlaku untuk dataset, yang tetap mengikuti lisensi dari penyusunnya di Mendeley Data.
