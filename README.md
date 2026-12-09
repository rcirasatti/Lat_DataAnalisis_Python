# Latihan Analisis Data dengan Python — Dicoding Collection

Latihan proses analisis data menggunakan dataset penjualan fiktif **Dicoding Collection** (pelanggan, pesanan, produk, dan penjualan), dilengkapi dashboard **Streamlit**.

## Tahapan Analisis

1. **Gathering data** — memuat tabel `customers`, `orders`, `products`, dan `sales`.
2. **Assessing data** — memeriksa tipe data, missing value, duplikasi, dan nilai tidak akurat.
3. **Cleaning data** — menghapus duplikasi, imputasi missing value, memperbaiki nilai tidak akurat dan tipe data tanggal.
4. **Exploratory data analysis** — demografi pelanggan, waktu pengiriman, status pelanggan aktif, serta performa produk.

## Temuan

- Terdapat **1.001 pelanggan** berusia 20–80 tahun (rata-rata ±50 tahun).
- Rata-rata waktu pengiriman **14 hari** (minimum 1 hari, maksimum 27 hari).
- **Trousers** adalah tipe produk yang paling laris, sedangkan **Jacket** menyumbang revenue terbesar.
- Produk **Denim** paling laris sekaligus penyumbang revenue terbanyak.

## Struktur Proyek

```
.
├── simple.ipynb     # notebook data wrangling dan EDA
├── all_data.csv     # data gabungan hasil cleaning
└── dashboard.py     # dashboard Streamlit
```

## Menjalankan Dashboard

```bash
pip install pandas matplotlib seaborn streamlit babel
streamlit run dashboard.py
```

## Tech Stack

Python · pandas · matplotlib · seaborn · Streamlit · Jupyter Notebook
