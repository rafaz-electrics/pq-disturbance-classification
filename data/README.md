# Data

Folder ini sengaja dikosongkan. Dataset tidak diunggah ke repositori karena merupakan milik penyusunnya dan tersedia secara publik.

## Cara mendapatkan dataset

1. Buka https://doi.org/10.17632/nkdpg8mn4f.4 (Mendeley Data, versi 4).
2. Klik **Download All** dan simpan file ZIP-nya.
3. Untuk menjalankan secara lokal, letakkan file ZIP di folder ini dengan nama `PQ Disturbances Dataset.zip`.

## File yang dipakai

Di dalam ZIP terdapat folder `PQ Disturbances Dataset/` berisi:

| File | Isi | Dipakai untuk |
|---|---|---|
| `Compressed PQ Data.xlsx` | 750 sampel × 21 fitur laten + kolom `label` (0–12) | Pelatihan dan evaluasi model |
| `PQ Dataset.xlsx` | 750 sampel × 72 fitur statistik DWT + nama gangguan (teks) | Penelusuran identitas label |

Lembar `Compressed PQ Data.xlsx` berisi 759 baris: 750 baris data (indeks 0–749), satu baris judul kolom yang terulang, dan delapan baris statistik ringkasan. Hanya indeks 0–749 yang dipakai.
