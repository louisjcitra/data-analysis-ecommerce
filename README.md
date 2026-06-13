# Data Analysis E-Commerce

## 📖 Deskripsi Proyek
Proyek ini melakukan analisis mendalam terhadap data publik *e-commerce* **Olist** di Brasil. Fokus utama dari analisis ini adalah untuk memberikan gambaran menyeluruh mengenai performa bisnis, perilaku pelanggan, serta segmentasi pasar melalui parameter RFM (*Recency, Frequency, Monetary*). Seluruh proses mulai dari pembersihan data (*data cleaning*), eksplorasi, hingga visualisasi dibangun menggunakan ekosistem Python dan disajikan dalam bentuk *dashboard* interaktif agar memudahkan proses pengambilan keputusan bisnis.

---

### ✨ Proses Analisis & Fitur Dashboard

#### 🔍 Analisis Data (Jupyter Notebook)
- **Business Questions (SMART):** Merumuskan pertanyaan bisnis yang terstruktur sebagai landasan utama untuk mengarahkan fokus eksplorasi data.
- **Data Wrangling:** Melakukan proses *gathering*, *assessing*, dan *cleaning* pada dataset publik Olist yang terdiri dari berbagai tabel relasional.
- **Exploratory Data Analysis (EDA):** Mengeksplorasi tren penjualan, performa produk, serta pola demografi pelanggan untuk menjawab pertanyaan bisnis yang telah dibuat.
- **RFM Analysis:** Mengelompokkan segmentasi pelanggan berdasarkan interaksi terakhir (*Recency*), frekuensi pembelian (*Frequency*), dan total nilai transaksi (*Monetary*).
- **Conclusion & Recommendation:** Menarik kesimpulan berdasarkan visualisasi data dan menyusun rekomendasi bisnis (*action item*) yang nyata dan dapat ditindaklanjuti.

#### 📊 Dashboard Interaktif (Streamlit)
- Menampilkan visualisasi performa penjualan dan tren pendapatan perusahaan dari waktu ke waktu.
- Menyajikan grafik interaktif untuk mengidentifikasi produk yang paling laris dan kurang diminati.
- Menampilkan profil demografi serta peta sebaran geografis dari pelanggan.
- Memvisualisasikan hasil analisis segmentasi pelanggan (RFM) secara dinamis.

---

## 🎯 Pencapaian Kompetensi Teknis
Proyek analisis data ini diimplementasikan dengan memenuhi seluruh kriteria kelayakan dan standar evaluasi berikut:

- **Perumusan Masalah (SMART Framework):** Mendefinisikan pertanyaan bisnis yang *Specific, Measurable, Action-Oriented, Relevant,* dan *Time-bound* sebagai landasan utama alur analisis.
- **End-to-End Data Wrangling & EDA:** Melakukan siklus komprehensif mulai dari pengumpulan data (*gathering*), penilaian kualitas (*assessing* anomali seperti *missing* atau *inconsistent value*), pembersihan (*cleaning*), hingga eksplorasi data mendalam dengan dokumentasi Markdown yang rapi.
- **Advanced Data Analytics (RFM):** Menerapkan teknik segmentasi pelanggan tingkat lanjut (*Recency, Frequency, Monetary*) untuk mengidentifikasi dan mengelompokkan pola perilaku pembelian.
- **Explanatory Analysis & Visualisasi:** Membangun visualisasi data yang informatif dengan menerapkan prinsip desain dan integritas untuk menjawab setiap pertanyaan bisnis secara efektif.
- **Action-Oriented Recommendation:** Menarik kesimpulan yang kuat dari hasil visualisasi serta merumuskan minimal satu rekomendasi bisnis (*action item*) yang nyata dan dapat ditindaklanjuti oleh *stakeholder*.
- **Dashboard Deployment:** Mengembangkan aplikasi *dashboard* interaktif menggunakan Streamlit yang beroperasi lancar di lingkungan lokal (*local machine*) serta berhasil di-*deploy* ke Streamlit Cloud.

---

## 🛠️ Tech Stack yang Digunakan

<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white" alt="Streamlit" />
</div>

---

## 📂 Struktur Direktori

```text
📦 data-analysis-ecommerce
 ┣ 📂 .devcontainer                 # Konfigurasi lingkungan pengembangan berbasis kontainer
 ┣ 📂 dashboard                     # Berkas utama untuk pembuatan antarmuka web
 ┃ ┗ 📜 dashboard.py                # Script Python penyusun dashboard interaktif Streamlit
 ┣ 📂 data                          # Direktori penyimpanan berkas dataset e-commerce (CSV)
 ┣ 📜 .gitignore                    # Aturan pengecualian berkas atau dataset besar untuk Git
 ┣ 📜 LICENSE                       # Lisensi penggunaan proyek (MIT License)
 ┣ 📜 Proyek Analisis Data.ipynb    # Notebook utama tempat seluruh proses analisis (Wrangling, EDA, RFM) dilakukan
 ┣ 📜 main_data.csv                 # Dataset hasil gabungan dan pembersihan untuk konsumsi dashboard
 ┣ 📜 requirements.txt              # Daftar library dependensi Python yang dibutuhkan
 ┗ 📜 url.txt                       # Berkas teks berisi tautan aplikasi dashboard Streamlit yang telah dideploy
```

---

## 🚀 Instalasi & Konfigurasi

Untuk menjalankan proyek ini dan memuat *dashboard* secara lokal di komputer Anda:

### Setup Environment - Anaconda
Jika Anda menggunakan Anaconda atau Miniconda, ikuti langkah berikut:

1. Buka Terminal / Command Prompt dan masuk ke dalam direktori folder proyek ini (tempat file `requirements.txt` berada).
2. Buat *environment* baru dengan Python versi 3.9:
   ```bash
   conda create --name main-ds python=3.9
   ```
3. Aktifkan *environment* yang baru dibuat:
   ```bash
   conda activate main-ds
   ```
4. Instal seluruh library dan dependensi yang dibutuhkan:
   ```bash
   pip install -r requirements.txt
   ```

### Cara Menjalankan Dashboard
Setelah seluruh dependensi terinstal dengan benar, jalankan perintah berikut dari terminal Anda:
```bash
streamlit run dashboard/dashboard.py
```
Setelah perintah dijalankan, dashboard otomatis akan terbuka di *browser* default Anda pada alamat `http://localhost:8501`.

---

## 💡 Catatan Penggunaan (Eksplorasi Data)

Karena proyek ini merupakan aplikasi visualisasi dan analisis data statis, sistem tidak memerlukan proses autentikasi khusus:
* **Akses Fitur:** Terbuka penuh tanpa perlu menggunakan akun atau kredensial (*login*).
* **Fitur Interaktif:** Gunakan komponen *widget* atau *sidebar* yang tersedia pada aplikasi Streamlit untuk melakukan pemfilteran berdasarkan parameter waktu, wilayah, atau kategori produk tertentu secara dinamis.