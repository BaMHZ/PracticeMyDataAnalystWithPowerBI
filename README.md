# 📊 Mini Proyek: Analisis Harga Laptop & Dashboard Interaktif

Proyek ini merupakan end-to-end data analysis project yang mengolah data mentah harga laptop menjadi dashboard interaktif menggunakan Power BI. Proses mencakup pembersihan data, eksplorasi, dan visualisasi untuk menghasilkan wawasan yang berguna.

---

## 🎯 Tujuan Proyek

- Membersihkan dan mempersiapkan data menggunakan Python & Pandas.  
- Membangun dashboard interaktif di Power BI.  
- Melatih alur kerja analisis data dari awal hingga akhir.

---

## 🚀 Alur Kerja Proyek

### **1. Pembersihan Data (Python & Jupyter Notebook)**

- **Input:** `LaptopPrice.csv`
- **Notebook:** `Latihan.ipynb`

Permasalahan data yang ditangani:

- Kolom **ScreenResolution** mengandung informasi gabungan (resolusi, panel, touchscreen).
- Kolom **Memory** tidak seragam → dipisah menjadi:
  - `MemorySize` (GB)
  - `MemoryType` (SSD/HDD/Hybrid)
- Kolom **Weight** dan **Price** diubah ke format numerik.
- Hasil akhir diekspor menjadi:  
  **`laptop_cleaned.csv`**

---

### **2. Visualisasi Data (Power BI)**

- **Input:** `laptop_cleaned.csv`
- **File:** `Latihan Power BI.pbix`

Dashboard menyediakan fitur:

- Harga rata-rata, berat rata-rata, total jumlah laptop.
- Filter berdasarkan perusahaan, tipe laptop, RAM, dan tipe memori.
- Histogram distribusi harga laptop.
- Perbandingan harga rata-rata antar perusahaan.
- Tooltip dan Drillthrough untuk detail tambahan.

---

## 🛠️ Teknologi yang Digunakan

- **Python**  
- **Pandas**  
- **Jupyter Notebook**  
- **Power BI Desktop**

---

## 📂 Struktur File
├── LaptopPrice.csv # Data mentah
├── Latihan.ipynb # Proses pembersihan data
├── laptop_cleaned.csv # Output data bersih
├── Latihan Power BI.pbix # Dashboard Power BI
└── README.md # Dokumentasi proyek

---

## 🏁 Cara Menggunakan

1. Clone repository ini ke komputer lokal.
2. Buka `Latihan.ipynb` menggunakan Jupyter Notebook untuk melihat proses pembersihan data.
3. Buka `Latihan Power BI.pbix` menggunakan Power BI Desktop.
4. Pastikan file `laptop_cleaned.csv` berada dalam direktori yang dapat dibaca oleh Power BI.

---
