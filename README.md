# Proyek Peramalan Penjualan Ritel & Deteksi Anomali
Sebuah proyek data science *end-to-end* untuk menganalisis data penjualan historis, membangun model *machine learning* untuk meramalkan penjualan, dan mengidentifikasi anomali menggunakan Python, Pandas, dan Prophet.

---
## 🎯 Tujuan
Proyek ini bertujuan untuk memecahkan masalah bisnis ritel yang umum: bagaimana cara mengantisipasi permintaan pelanggan di masa depan? Dengan membuat peramalan penjualan yang akurat, perusahaan dapat mengoptimalkan **manajemen stok**, **penjadwalan staf**, dan **strategi kampanye pemasaran** untuk meningkatkan efisiensi dan pendapatan.

---
## 📊 Dataset
- **Sumber:** [Store Sales - Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data) di Kaggle.
- **Deskripsi:** Dataset ini berisi lebih dari 3 juta baris data penjualan harian dari tahun 2013 hingga 2017 di berbagai toko ritel Favorita di Ekuador. Data ini diperkaya dengan informasi toko, detail produk, serta kalender hari libur dan event nasional/lokal.
- **Catatan Teknis:** File `train.csv` berukuran lebih dari 100MB, sehingga repositori ini menggunakan **Git LFS (Large File Storage)** untuk manajemen file besar.

---
## 🔍 Temuan Kunci dari Analisis (EDA)
Analisis data eksplorasi mengungkapkan beberapa pola utama:
- **Tren Pertumbuhan:** Terdapat tren naik yang jelas dalam penjualan total dari tahun ke tahun, menandakan pertumbuhan bisnis yang sehat.
- **Pola Mingguan:** Penjualan secara konsisten mencapai puncaknya pada **akhir pekan (Sabtu dan Minggu)**.
- **Pola Tahunan:** Terdapat pola musiman yang kuat setiap tahun, dengan penjualan melonjak drastis di bulan **Desember** dan turun tajam di bulan Januari.
- **Efek Hari Libur yang Unik:** Tidak semua hari libur sama. Hari libur resmi (`Holiday`) cenderung memiliki penjualan rendah (kemungkinan karena toko tutup), sementara hari libur yang menciptakan akhir pekan panjang (`Bridge`, `Transfer`) justru menunjukkan lonjakan penjualan.

---
## 🤖 Metodologi
1.  **Pra-pemrosesan Data:** Menggabungkan beberapa sumber data (`train.csv`, `stores.csv`, `holidays_events.csv`) menjadi satu DataFrame utama.
2.  **Model Peramalan:** Menggunakan library **Prophet** dari Meta, yang dipilih karena kemampuannya yang unggul dalam menangani tren, musiman ganda (mingguan & tahunan), serta efek hari libur yang kompleks.
3.  **Deteksi Anomali:** Anomali diidentifikasi dengan mencari titik data penjualan aktual (`y`) yang berada di luar rentang interval kepercayaan (*uncertainty interval*) yang diprediksi oleh model.

---
## 📈 Hasil
Model berhasil dilatih untuk mengikuti pola historis dan meramalkan penjualan untuk 365 hari ke depan. Grafik di bawah ini menunjukkan hasil peramalan (garis biru), interval kepercayaan (area biru muda), dan anomali yang terdeteksi (titik merah).

<img width="989" height="597" alt="image" src="https://github.com/user-attachments/assets/e672ad01-74f6-42ef-99d9-685dc03d0430" />


---
## 🛠️ Teknologi yang Digunakan
- **Bahasa:** Python 3
- **Library:** Pandas, NumPy, Prophet, Seaborn, Matplotlib
- **Tools:** Jupyter Notebook (VS Code), Git, Git LFS

---
## 🚀 Cara Menjalankan Proyek
1.  Clone repositori ini dan pastikan Git LFS terinstal.
    ```bash
    git clone [https://www.andarepository.com/](https://www.andarepository.com/)
    git lfs pull
    ```
2.  Buat dan aktifkan *virtual environment*:
    ```bash
    python -m venv venv
    source venv/bin/activate  # atau .\venv\Scripts\activate untuk Windows
    ```
3.  Instal semua dependensi (pastikan Anda sudah membuat file `requirements.txt`):
    ```bash
    pip install -r requirements.txt
    ```
4.  Buka dan jalankan file Jupyter Notebook.
