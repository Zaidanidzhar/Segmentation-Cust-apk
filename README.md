# Customer Segmentation: RFM & K-Means

Aplikasi web untuk segmentasi pelanggan potensial pada industri konveksi
menggunakan model RFM dan algoritma K-Means Clustering. Dikembangkan sebagai
skripsi S1 Teknik Informatika (STMIK Mardira Indonesia, 2026).

![Dashboard Admin](docs/dashboard%20admin.png)
![Dashboard](docs/dashboard.png)
## Hasil
- Dataset: 610 baris transaksi, 322 pelanggan unik
- 4 segmen: Champion, Loyal Customer, At Risk, Hibernate/Churn
- Evaluasi: Silhouette Score 0.5438 | Davies-Bouldin Index 0.5193
- Jumlah klaster (k) ditentukan dengan [Elbow Method / Silhouette]
  
![Elbow](docs/Elbow.jpg) ![Dashboard](docs/sillhouete.jpg)

## Fitur
- Import data transaksi (CSV/Excel)
- Perhitungan Recency, Frequency, Monetary
- Clustering K-Means melalui layanan FastAPI
- Evaluasi klaster dan visualisasi dashboard

## Arsitektur
Laravel (dashboard) -> FastAPI (K-Means, scikit-learn) -> MySQL
[tambahkan diagram alur di docs/images/architecture.png]
![Diagram Alur](docs/diagram%20alur.jpeg)

## Tech Stack
Laravel, Blade, Tailwind CSS, Python, FastAPI, scikit-learn, pandas, NumPy, MySQL

## Struktur Repo
- `rfm-segmentation/`  : aplikasi web Laravel
- `fastapi-service/`   : API model K-Means
- `data/`              : dataset (sampel/anonim)
- `docs/`              : dokumentasi dan gambar

## Menjalankan
1. `git clone https://github.com/Zaidanidzhar/Segmentation-Cust-apk.git`
2. Laravel: `cd rfm-segmentation && composer install`, salin `.env.example` ke `.env`, atur DB, `php artisan migrate`, `php artisan serve`
3. FastAPI: `cd fastapi-service && pip install -r requirements.txt && uvicorn main:app --reload`

## Catatan Data
Data pada repo ini adalah [sampel/data teranonimisasi].

## Author
Zaidan Idzharulhaq | [LinkedIn](https://linkedin.com/in/zaidan-idzharulhaq)
