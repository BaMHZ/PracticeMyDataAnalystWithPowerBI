# Project Data Analyst

Proyek analisis data harga laptop yang mencakup proses pembersihan data dari data mentah hingga data yang siap digunakan untuk analisis lebih lanjut.

## 📊 Tentang Dataset

Dataset ini berisi informasi tentang berbagai laptop dari berbagai brand dengan detail spesifikasi lengkap seperti processor, RAM, storage, GPU, dan harga. Dataset awal terdiri dari 1.275 baris data dengan 15 kolom yang mencakup informasi lengkap tentang laptop.

## 🎯 Tujuan Proyek

Proyek ini dibuat untuk mempraktikkan teknik data cleaning dan feature engineering. Saya ingin memastikan data yang digunakan untuk analisis sudah bersih, konsisten, dan mudah digunakan untuk berbagai keperluan analisis seperti visualisasi di Power BI atau machine learning.

## 📁 Struktur File

```
Project Data Analyst/
│
├── LaptopPrice.csv          # Data mentah (raw data)
├── laptop_cleaned.csv       # Data yang sudah dibersihkan
├── Latihan.ipynb            # Notebook Jupyter berisi proses cleaning
├── Latihan Power BI.pbix    # File Power BI untuk visualisasi
└── README.md                # Dokumentasi proyek
```

## 🔄 Tahap-Tahap Pengolahan Data

### 1. **Eksplorasi Data Awal**
Pertama-tama, saya melakukan eksplorasi data untuk memahami struktur dan karakteristik dataset. Dari eksplorasi ini, saya menemukan bahwa dataset memiliki:
- 1.275 baris data
- 15 kolom dengan berbagai tipe data (object, float64, int64)
- Tidak ada missing values (semua kolom memiliki 1.275 non-null entries)
- Tidak ada data duplikat

### 2. **Analisis Statistik Deskriptif**
Saya melakukan analisis statistik deskriptif untuk memahami distribusi data numerik seperti harga, berat, ukuran layar, dan frekuensi CPU. Ini membantu saya memahami range dan karakteristik data sebelum melakukan cleaning.

### 3. **Feature Engineering - ScreenResolution**
Kolom `ScreenResolution` berisi informasi yang digabung antara resolusi layar (misalnya 1920x1080) dan tipe display (misalnya IPS Panel, Full HD). Saya memisahkan ini menjadi dua kolom terpisah:
- **Resolution**: Hanya berisi resolusi dalam format seperti 1920x1080, 2560x1600, dll
- **Display**: Berisi informasi tipe display seperti "IPS Panel Retina Display", "Full HD", dll

Ini memudahkan analisis karena sekarang kita bisa menganalisis resolusi dan tipe display secara terpisah.

### 4. **Feature Engineering - Memory**
Kolom `Memory` juga berisi informasi gabungan antara ukuran storage (misalnya 256GB, 1TB) dan tipe storage (SSD, HDD, Flash Storage). Saya melakukan ekstraksi dan standarisasi:
- **MemorySize**: Ukuran storage dalam GB (semua dikonversi ke GB, termasuk yang awalnya dalam TB)
- **MemoryType**: Tipe storage seperti SSD, HDD, Flash Storage, atau Hybrid

Konversi TB ke GB dilakukan dengan mengalikan 1024, sehingga semua ukuran storage sekarang dalam satuan yang sama dan mudah untuk dianalisis.

### 5. **Penyimpanan Data Cleaned**
Setelah semua proses cleaning dan feature engineering selesai, data yang sudah dibersihkan disimpan ke file `laptop_cleaned.csv` dengan format yang siap digunakan untuk analisis lebih lanjut.

## 🛠️ Teknologi yang Digunakan

- **Python**: Untuk proses data cleaning dan feature engineering
- **Pandas**: Library utama untuk manipulasi data
- **NumPy**: Untuk operasi numerik
- **Jupyter Notebook**: Environment untuk eksplorasi dan analisis data
- **Power BI**: Untuk visualisasi data

## 📈 Hasil Akhir

Setelah proses cleaning, dataset yang awalnya memiliki 15 kolom sekarang memiliki 21 kolom dengan informasi yang lebih terstruktur dan mudah dianalisis. Kolom-kolom baru yang ditambahkan:
- `Resolution`: Resolusi layar yang diekstrak
- `Display`: Tipe display yang diekstrak
- `Capacity`: Kapasitas storage dalam angka
- `Unit`: Unit storage (GB atau TB)
- `MemorySize`: Ukuran storage dalam GB (standar)
- `MemoryType`: Tipe storage

## 🚀 Cara Menggunakan

1. Clone repository ini
2. Buka `Latihan.ipynb` di Jupyter Notebook untuk melihat proses cleaning
3. File `laptop_cleaned.csv` bisa langsung digunakan untuk analisis atau visualisasi
4. File `Latihan Power BI.pbix` bisa dibuka di Power BI Desktop untuk melihat visualisasi

## 📝 Catatan

Dataset ini cocok untuk berbagai analisis seperti:
- Analisis harga berdasarkan spesifikasi
- Perbandingan performa antar brand
- Analisis trend spesifikasi laptop
- Prediksi harga menggunakan machine learning

## 🤝 Kontribusi

Jika ada saran atau masukan untuk perbaikan proses data cleaning atau analisis, silakan buat issue atau pull request!

---

*Dibuat dengan semangat belajar dan eksplorasi data* 📊

