# Perbandingan Metode Peramalan Time Series untuk Prediksi Penjualan Ritel Pakaian dan Aksesori di Amerika Serikat

Tugas Individu Peramalan Time Series, Mata Kuliah Sains Manajemen, Universitas Gadjah Mada.

**Nama:** Aulia Fathus Tsani · **NIM:** 24/534388/PA/22661

## Dataset

*Retail Sales: Clothing and Clothing Accessory Stores* (Amerika Serikat), bulanan, juta USD, tidak disesuaikan musiman.
Sumber: U.S. Census Bureau melalui FRED (Federal Reserve Bank of St. Louis), kode seri `MRTSSM448USN`:
https://fred.stlouisfed.org/series/MRTSSM448USN

Periode analisis: Januari 1992 – Desember 2019 (336 observasi). Data latih 268 observasi (Jan 1992 – Apr 2014), data uji 68 observasi (Mei 2014 – Des 2019).

## Isi repositori

| Berkas / folder | Keterangan |
|---|---|
| `Laporan_24-534388-PA-22661_Aulia Fathus Tsani.pdf` | Laporan |
| `Peramalan_Time_Series.ipynb` | Notebook lengkap: eksplorasi data sampai evaluasi |
| `data/MRTSSM448USN.csv` | Data mentah dari FRED |
| `results/metrics.csv` | Tabel MAE, RMSE, dan MAPE semua metode pada data uji |
| `figures/` | Grafik hasil notebook |
| `requirements.txt` | Library Python yang dibutuhkan |

## Cara menjalankan ulang

**Google Colab:** https://colab.research.google.com/drive/1bGhrA2tREanJj8HbzHkAwANyVMGHA9GU?usp=sharing
Pilih *Runtime → Restart session and run all* dengan runtime **CPU**. Data dibaca dari `data/MRTSSM448USN.csv` di repositori ini, sehingga angka yang dihasilkan sama dengan laporan.

**Lokal:**

```bash
pip install -r requirements.txt
jupyter notebook Peramalan_Time_Series.ipynb
```

## Metode

Naive, seasonal naive, moving average, SES, Holt, Holt-Winters (aditif dan multiplikatif), regresi tren linear, SARIMA (Box-Jenkins), MLP, dan LSTM. Semua metode dievaluasi dengan ramalan satu langkah ke depan pada data uji yang sama.

## Hasil utama (data uji)

| Metode | MAE (juta USD) | RMSE (juta USD) | MAPE (%) |
|---|---|---|---|
| SARIMA(2,1,0)(0,1,1)₁₂ | 398,231 | **502,322** | 1,883 |
| Holt-Winters multiplikatif | **397,553** | 503,052 | **1,859** |
| Holt-Winters aditif | 407,866 | 510,553 | 1,908 |

Tabel lengkap untuk semua metode ada di `results/metrics.csv` dan di laporan.
