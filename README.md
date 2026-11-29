# Prediksi Harga Harian Komoditas Pangan Strategis di Kota Makassar dengan Model Random Forest Regressor

Proyek UAS Data Mining, Teknik Komputer UNM, Kelompok 11.

## Deskripsi

Proyek ini memprediksi harga empat komoditas pangan di Kota Makassar, yaitu **beras, daging ayam, telur ayam, dan bawang merah**, menggunakan *Random Forest Regressor*. Prediksi dibuat untuk tiga horizon: **H+1, H+7, dan H+30**. Horizon dihitung berdasarkan observasi pada data (hari yang memiliki data harga), bukan hari kalender.

Ada dua eksperimen yang dibandingkan pada data uji yang sama:

| Aspek | Baseline | Eksperimen Utama |
|---|---|---|
| Fitur | 7 | 16 |
| Parameter | Mengikuti jurnal acuan | Disetel per kombinasi komoditas dan horizon |
| Jumlah model akhir | 12 | 12 |

Baseline mengikuti konfigurasi jurnal acuan (Pangaribuan et al., 2026) tanpa variabel iklim. Kedua eksperimen hanya memakai data harga dan kalender.

## Sumber Dataset

- **Sumber:** [Pusat Informasi Harga Pangan Strategis (PIHPS) Nasional, Bank Indonesia](https://www.bi.go.id/hargapangan)
- **Wilayah:** Kota Makassar (harga rata-rata)
- **Periode:** 2 Januari 2018 sampai 30 Oktober 2026
- **Satuan:** Rp/kg
- **Ukuran:** 2.305 baris mentah, 2.220 baris setelah 85 baris tanpa harga dihapus
- **Berkas:** `PIHPS Kota Makassar 2018-2026 4 komoditas.xlsx`
- **Sheet:** `PIHPS Makassar`
- **Kolom wajib:** `Tanggal`, `Beras`, `Daging Ayam`, `Telur Ayam`, `Bawang Merah`
- **Jenis pasar:** Tradisional
- **Tanggal akses:** 8 November 2026

## Struktur Repositori

```
.
├── eksperimen_Data_Mining_Kelompok_11.ipynb
├── PIHPS Kota Makassar 2018-2026 4 komoditas.xlsx
├── requirements.txt
└── README.md
```

## Alur Penelitian

1. **Konfigurasi:** komoditas, horizon, fitur, parameter model, serta kalender Ramadan dan Idulfitri.
2. **Eksplorasi data:** statistik deskriptif, tren harga, korelasi antarkomoditas, dan sebaran harga.
3. **Prapemrosesan:** pembersihan data, pembentukan fitur dan target, serta pemeriksaan keselarasan target.
4. **Baseline:** pelatihan Random Forest dengan parameter jurnal.
5. **Eksperimen utama:** penambahan fitur dan penyetelan parameter.
6. **Evaluasi:** MAE, RMSE, MAPE, uji Wilcoxon *signed-rank*, dan visualisasi.

### Fitur

- **Baseline (7):** harga lag 1, 7, dan 30; rata-rata bergerak 7 dan 30; tanggal dalam bulan; hari dalam minggu.
- **Tambahan pada eksperimen utama (9):** sinus dan kosinus hari dalam setahun, indikator Ramadan, indikator libur Idulfitri, harga tiga komoditas lain, *return* harian lag-1, dan volatilitas 7 observasi.

### Pemodelan

- **Pembagian data:** 80% latih dan 20% uji, berurutan menurut waktu.
- **Parameter baseline:** `n_estimators=200`, `max_features='sqrt'`, `min_samples_leaf=5`, `random_state=42`.
- **Penyetelan:** 18 kombinasi dari `min_samples_leaf` (5, 15, 30), `max_features` (`sqrt`, 0.3, 0.5), dan `log_target` (ya, tidak).
- **Validasi internal:** 85% bagian awal data latih dipakai untuk melatih dan sisa 15% di bagian akhir untuk validasi, dengan jeda sebesar horizon yang diambil dari bagian validasi. Parameter dipilih berdasarkan MAPE validasi terendah, lalu model dilatih ulang pada seluruh data latih. Data uji tidak dipakai untuk memilih parameter. 

## Cara Menjalankan

### Komputer lokal

Notebook ini dijalankan dengan Python 3.12.10.

1. Klon repositori.
   ```bash
   git clone https://github.com/[USERNAME]/prediksi-harga-pangan-makassar-random-forest.git
   cd prediksi-harga-pangan-makassar-random-forest
   ```
2. Buat dan aktifkan *virtual environment*.
   ```bash
   python -m venv .venv

   # Windows
   .venv\Scripts\activate

   # Linux atau macOS
   source .venv/bin/activate
   ```
3. Pasang dependensi.
   ```bash
   pip install -r requirements.txt
   ```
4. Buka notebook.
   ```bash
   jupyter notebook eksperimen_Data_Mining_Kelompok_11.ipynb
   ```
5. Pilih **Run All** agar semua sel dijalankan secara berurutan.

Berkas dataset harus berada di folder yang sama dengan notebook.

### Google Colab

1. Unggah notebook ke Google Colab.
2. Unggah berkas dataset melalui panel **Files** tanpa mengubah namanya.
3. Pilih **Runtime > Run all**.

Versi pustaka bawaan Colab dapat berbeda, sehingga hasilnya mungkin tidak sama persis.

## Dependensi

| Pustaka | Versi | Kegunaan |
|---|---|---|
| pandas | 3.0.5 | Pengolahan data |
| numpy | 2.5.2 | Komputasi numerik |
| scikit-learn | 1.9.1 | Pemodelan dan metrik |
| scipy | 1.18.1 | Uji Wilcoxon |
| matplotlib | tidak dikunci | Visualisasi |
| openpyxl | tidak dikunci | Membaca berkas Excel |
| notebook | tidak dikunci | Menjalankan notebook |

## Hasil Evaluasi

### Rata-rata 12 kombinasi

| Eksperimen | MAE (Rp/kg) | RMSE (Rp/kg) | MAPE (%) |
|---|---:|---:|---:|
| Baseline | 2.106,20 | 2.682,83 | 6,25 |
| Eksperimen Utama | 1.801,14 | 2.306,70 | 5,50 |

Rata-rata MAPE turun 0,75 poin persentase, atau sekitar 12% dibandingkan baseline. Rata-rata MAE dan RMSE antarkomoditas dipengaruhi oleh perbedaan skala harga.

### MAPE per kombinasi (%)

Nilai ditulis dengan format **Baseline → Eksperimen Utama**. Semakin kecil nilainya, semakin baik.

| Komoditas | H+1 | H+7 | H+30 |
|---|---|---|---|
| Beras | 0,68 → 1,41 | 0,99 → 1,19 | 1,97 → 2,28 |
| Daging Ayam | 3,56 → 3,41 | 7,97 → 7,93 | 11,82 → 11,81 |
| Telur Ayam | 2,56 → 1,62 | 5,25 → 4,12 | 8,64 → 6,31 |
| Bawang Merah | 3,74 → 3,36 | 8,20 → 7,74 | 19,59 → 14,81 |

MAPE eksperimen utama lebih rendah pada 9 dari 12 kombinasi. Pada ketiga horizon beras, baseline lebih baik.

### Uji Wilcoxon (α = 0,05)

Pengujian dilakukan pada selisih galat absolut dan selisih APE. Arah hasil ditentukan dari median selisih galat absolut.

| Hasil | Jumlah | Kombinasi |
|---|---:|---|
| Signifikan, eksperimen utama lebih baik | 6 | Daging Ayam H+1; Telur Ayam H+1 dan H+30; Bawang Merah H+1, H+7, dan H+30 |
| Signifikan, baseline lebih baik | 4 | Beras H+1, H+7, dan H+30; Telur Ayam H+7 |
| Tidak signifikan | 2 | Daging Ayam H+7 dan H+30 |

Pada Telur Ayam H+7, rata-rata galat eksperimen utama lebih rendah, tetapi median selisih berpasangan mengunggulkan baseline. Dengan demikian, keunggulan eksperimen utama tidak berlaku pada semua komoditas dan horizon.

## Anggota Kelompok 11

| Nama | NIM |
|---|---|
| Nur Ilhamsyah. B | 240210501030 |
| Muhammad Riyadhy Al-Haadiy | 240210500032 |
| Andi Nurul Rezki Sulaiman | 240210502010 |
