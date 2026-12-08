# AdventureWorks Sales Analytics: SQL to Power BI

Dashboard Power BI interaktif untuk memantau penjualan internet, pelanggan dan produk terbaik, serta perbandingan penjualan dengan budget. Proyek ini mengganti laporan penjualan statis menjadi dashboard yang bisa difilter per tahun, bulan, kota, kategori, dan produk.

**Tools:** SQL Server (T-SQL) · SQL Server Management Studio · Power BI Desktop · Excel/CSV

---

## Daftar Isi

1. [Business Problem](#1-business-problem)
2. [Tentang Data](#2-tentang-data)
3. [Visualisasi Dashboard](#3-visualisasi-dashboard)
4. [Jawaban Business Request](#4-jawaban-business-request)
5. [Next Steps](#5-next-steps)
6. [Business Recommendation](#6-business-recommendation)
7. [Struktur Folder](#7-struktur-folder)

---

## 1. Business Problem

Request datang dari **Bambang, Sales Manager**. Ringkasnya:

> Tim sales masih memakai laporan statis. Bambang ingin laporan yang mudah dipahami untuk melihat berapa banyak yang terjual, produk apa yang paling laku, pelanggan mana yang paling banyak membeli, dan bagaimana perkembangan penjualan dari waktu ke waktu. Hasil penjualan juga perlu dibandingkan dengan budget. Budget yang dipakai adalah budget 2026, dan analisis melihat data dua tahun ke belakang (2024–2026).

Dokumen lengkap: [Business Request.pdf](BusinessRequestAndPlanning/Business%20Request.pdf) · [Business Demand Overview.pdf](BusinessRequestAndPlanning/Business%20Demand%20Overview.pdf)

### User Stories

| # | Sebagai | Ingin | Supaya | Acceptance Criteria |
|---|---|---|---|---|
| 1 | Sales Manager | Dashboard overview internet sales | Bisa memantau customer dan produk yang paling laku | Dashboard Power BI yang ter-update sekali sehari |
| 2 | Sales Representative | Overview detail internet sales per customer | Bisa follow up customer yang paling banyak membeli dan yang berpotensi dijual lebih | Dashboard Power BI yang bisa difilter per customer |
| 3 | Sales Representative | Overview detail internet sales per produk | Bisa follow up produk yang paling laku | Dashboard Power BI yang bisa difilter per produk |
| 4 | Sales Manager | Dashboard overview internet sales | Bisa memantau penjualan dari waktu ke waktu terhadap budget | Dashboard Power BI dengan grafik dan KPI yang dibandingkan dengan budget |

---

## 2. Tentang Data

### Database: AdventureWorks

Data berasal dari **AdventureWorks**, sample database resmi dari Microsoft untuk SQL Server. Isinya adalah data bisnis fiktif dari **Adventure Works Cycles**, perusahaan multinasional yang memproduksi dan menjual sepeda, komponen sepeda, aksesoris, dan pakaian. Database ini umum dipakai untuk belajar SQL, data warehousing, dan BI.

Ada dua file backup (`.bak`) di folder [`CleaningAndTransformation`](CleaningAndTransformation):

| File | Jenis | Keterangan |
|---|---|---|
| `AdventureWorksDW2025.bak` | Data Warehouse (OLAP) | Sudah berbentuk star schema (tabel `Dim*` dan `Fact*`), cocok untuk analisis dan BI. **Ini yang dipakai di proyek ini.** |
| `AdventureWorksLT2025.bak` | Lightweight (OLTP) | Versi ringan dari database transaksional dengan skema yang lebih sederhana. |

Sumber dan cara instalasi: [AdventureWorks sample databases – Microsoft Learn](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver17&tabs=ssms)

**Cara restore di SSMS:** klik kanan **Databases** → **Restore Database...** → pilih **Device** → tambahkan file `.bak` → **OK**.

### Cleaning dan Transformasi (SQL)

Data diambil dari `AdventureWorksDW2025` dengan query T-SQL. Kolom yang tidak dibutuhkan di-comment out, nama kolom dirapikan, dan beberapa tabel di-join supaya model di Power BI lebih ringkas.

| Tabel | Sumber | Transformasi utama |
|---|---|---|
| [`DIM_Calender`](CleaningAndTransformation/DIM_Calender.sql) | `DimDate` | Ambil tanggal, hari, minggu, bulan, kuartal, tahun. Tambah `MonthShort` (3 huruf). Filter `CalendarYear >= 2024`. |
| [`DIM_Customer`](CleaningAndTransformation/DIM_Customer.sql) | `DimCustomer` + `DimGeography` | Gabung `FirstName` + `LastName` jadi `FullName`, ubah gender `M/F` jadi `Male/Female`, join kota dari tabel geografi. |
| [`DIM_Products`](CleaningAndTransformation/DIM_Products.sql) | `DimProduct` + `DimProductSubcategory` + `DimProductCategory` | Join subkategori dan kategori. Status produk yang `NULL` diisi `Outdated`. |
| [`FACT_InternetSales`](CleaningAndTransformation/FACT_InternetSales.sql) | `FactInternetSales` | Ambil key tanggal, customer, produk, dan `SalesAmount`. Filter dua tahun ke belakang dari tahun berjalan (2024–2026). |
| [`FACT_Budget`](BusinessRequestAndPlanning/FACT_Budget.csv) | File Excel/CSV dari Sales Manager | Budget bulanan Januari 2024 – Januari 2026. |

### Data Model

Model di Power BI memakai **star schema**: dua tabel fakta (`FACT_InternetSales` dan `FACT_Budget`) terhubung ke tabel dimensi dengan relasi one-to-many. `FACT_Budget` terhubung ke `DIM_Calender` lewat tanggal, sehingga sales dan budget bisa dibandingkan per bulan.

![Class Diagram](images/class%20diagram.png)

**Cara membaca diagram:**

- **Tabel dimensi (`DIM_*`)** berisi atribut deskriptif yang dipakai untuk memfilter dan mengelompokkan data, misalnya nama customer, kota, kategori produk, bulan, dan tahun.
- **Tabel fakta (`FACT_*`)** berisi angka yang dihitung, yaitu `SalesAmount` di `FACT_InternetSales` dan `budget` di `FACT_Budget`.
- **Angka `1` dan tanda `*`** di ujung garis menunjukkan relasi **one-to-many**. Satu baris di tabel dimensi (misalnya satu customer) bisa punya banyak baris di tabel fakta (banyak transaksi).
- **Tanda panah di tengah garis** menunjukkan arah filter: dari dimensi ke fakta. Saat slicer City atau Year dipilih di dashboard, filter mengalir dari tabel dimensi ke tabel fakta.

**Relasi antar tabel:**

| Dari (sisi 1) | Ke (sisi *) | Kolom penghubung | Fungsi |
|---|---|---|---|
| `DIM_Calender` | `FACT_InternetSales` | `DateKey` → `OrderDateKey` | Mengelompokkan penjualan per hari, bulan, dan tahun berdasarkan tanggal order |
| `DIM_Customer` | `FACT_InternetSales` | `CustomerKey` → `CustomerKey` | Menghubungkan transaksi ke nama dan kota customer, dipakai untuk Top 10 Customer |
| `DIM_Products` | `FACT_InternetSales` | `ProductKey` → `ProductKey` | Menghubungkan transaksi ke nama, kategori, dan subkategori produk, dipakai untuk Top 10 Product |
| `DIM_Calender` | `FACT_Budget` | `Date` → `date` | Menyamakan periode budget dengan periode penjualan |

`DIM_Calender` menjadi penghubung antara dua tabel fakta. Karena `FACT_InternetSales` dan `FACT_Budget` sama-sama terhubung ke tabel kalender, keduanya bisa ditampilkan dalam satu grafik garis Sales vs Budget per bulan, dan ikut berubah saat slicer Year atau Month dipilih. Budget dicatat per bulan (tanggal 1 setiap bulan), sedangkan sales dicatat per transaksi harian, jadi perbandingannya dilakukan di level bulan.

`FACT_Budget` hanya terhubung ke `DIM_Calender`. Artinya, slicer City, Category, SubCategory, atau ProductName hanya memfilter angka sales, sedangkan angka budget tetap menunjukkan budget total.

Ukuran data setelah transformasi: **58.168** baris transaksi, **18.484** customer, **606** produk, dan **1.096** hari kalender.

---

## 3. Visualisasi Dashboard

Dashboard terdiri dari tiga halaman. Semua halaman punya slicer **Year**, **Month**, **City**, **Category**, **SubCategory**, dan **ProductName**, jadi data yang tampil bisa disesuaikan dengan parameter yang dipilih. File dashboard: [`visualization.pbix`](visualization.pbix).

### Sales Overview
![Sales Overview](images/dashboard-sales-overview.png)

### Customer Details
![Customer Details](images/dashboard-customer-detail.png)

### Product Details
![Product Details](images/dashboard-product-detail.png)

---

## 4. Jawaban Business Request

Dashboard dibuat interaktif, jadi data yang ditampilkan bisa disesuaikan dengan parameter.

Secara ringkas, jumlah uang yang didapatkan dari penjualan barang (Sales Amount, USD) adalah:

| Periode | Total Sales | Budget | Pencapaian |
|---|---:|---:|---:|
| 2024 | 5.842.485 | 5.650.000 | 103,4% |
| 2025 | 16.351.550 | 13.250.000 | 123,4% |
| Januari 2026 (data s.d. 28 Jan) | 45.695 | 1.500.000 | 3,0% |

Data terakhir tercatat pada Januari 2026 dengan jumlah uang yang didapatkan dari penjualan barang sebesar 45.695.

### Perkembangan Penjualan

Perkembangan penjualan dapat dilihat dari visualisasi tahun ke tahun.

**2024**
![Annual Sales Growth 2024](dashboard/Annual%20Sales%20Growth%202024.png)

**2025**
![Annual Sales Growth 2025](dashboard/Annual%20Sales%20Growth%202025.png)

**Januari 2026**
![Annual Sales Growth 2026](dashboard/Annual%20Sales%20Growth%202026.png)

Pada 2024, penjualan bulanan bergerak di kisaran 359 ribu sampai 625 ribu. Pada 2025, penjualan naik sekitar 2,8 kali lipat dibanding 2024, dengan tren yang terus menanjak dari 858 ribu di Januari hingga puncaknya 1,87 juta di Desember 2025. Untuk Januari 2026, data baru tercatat 45.695.

### Top 10 Customer

Pelanggan berikut perlu lebih diperhatikan, karena list ini dibuat berdasarkan besar nominal pembelian barang. Jordan Turner, Maurice Shan, dan Janet Munoz adalah top 3 customer.

![Top 10 Customer](dashboard/Top%2010%20Customer.png)

### Top 10 Product

Di sisi lain, terdapat list produk yang perlu diperhatikan karena list ini diurutkan berdasarkan nilai penjualan. Mountain-200 Black ukuran 46, Mountain-200 Black ukuran 42, dan Mountain-200 Silver ukuran 38 adalah top 3 product, dengan penjualan masing-masing sekitar 1,4 juta, 1,4 juta, dan 1,3 juta. Enam produk teratas semuanya berasal dari model Mountain-200 (1,3–1,4 juta per produk), sedangkan empat sisanya dari model Road-250 dengan penjualan sekitar setengahnya (0,6–0,7 juta).

![Top 10 Product](dashboard/top%2010%20product%20revisi%202.png)

### Efektivitas Penggunaan Budget

Efektivitas penggunaan budget bisa langsung dilihat pada grafik garis perbandingan Sales dan Budget dari tahun ke tahun.

**2024**
![Budget vs Sales 2024](dashboard/Budget%20and%20Sales%20graph%202024.png)

**2025**
![Budget vs Sales 2025](dashboard/Budget%20and%20Sales%20graph%202025.png)

**Januari 2026**
![Budget vs Sales 2026](dashboard/Budget%20and%20Sales%20graph%202026.png)

- **2024:** tidak banyak selisih positif yang didapat terhadap budget, karena garis Sales hanya berada di atas Budget pada 6 dari 12 bulan. Secara total, Sales hanya melampaui budget sebesar 192.485 (103,4%).
- **2025:** Sales berada di atas Budget sepanjang tahun, dengan total selisih 3.101.550 (123,4%). Selisih terbesar ada di bulan **Juni**: Sales 1.643.178 vs Budget 900.000.
- **Januari 2026:** baru 3% dari budget bulanan. Data hanya sampai 28 Januari dan belum ada penjualan Bikes, jadi belum bisa dijadikan kesimpulan.

Versi dokumen untuk stakeholder: [Jawaban Business Request.docx](Jawaban%20Business%20Request.docx)

---

## 5. Next Steps

1. **Tambah dimensi Sales Person.** Business request meminta data bisa dilihat per sales person, tapi `FactInternetSales` tidak punya kolom karyawan. Opsinya: tarik `SalesTerritoryKey` (saat ini di-comment out) dan join ke `DimSalesTerritory` untuk memetakan wilayah ke sales person, atau pakai `FactResellerSales` yang punya `EmployeeKey`.
2. **Otomatisasi refresh harian.** Acceptance criteria meminta data ter-update sekali sehari. Hubungkan Power BI langsung ke SQL Server (bukan CSV), publish ke Power BI Service, lalu atur **scheduled refresh** lewat **on-premises data gateway**.
3. **Tambah measure jumlah unit terjual.** Kolom `OrderQuantity` belum ditarik, padahal Sales Manager ingin tahu berapa banyak barang yang terjual. Dengan kolom ini, dashboard bisa menampilkan unit dan nilai penjualan sekaligus.
4. **Tambah KPI DAX.** Contohnya YoY Growth %, MTD/YTD Sales, Budget Variance, dan % Budget Achievement sebagai KPI card.
5. **Row-Level Security (RLS).** Setelah dimensi sales person tersedia, setiap sales rep hanya melihat customer dan produk miliknya.
6. **Lengkapi budget 2026.** Budget saat ini baru sampai Januari 2026. Budget bulanan sisa tahun 2026 perlu ditambahkan supaya pencapaian bisa dipantau sepanjang tahun.
7. **Analisis lanjutan.** Segmentasi customer dengan RFM (Recency, Frequency, Monetary) dan forecasting penjualan 2026 untuk membantu penyusunan target.

---

## 6. Business Recommendation

1. **Prioritaskan top customer.** Buat program loyalitas atau penawaran personal untuk top 10 customer (Jordan Turner, Maurice Shan, Janet Munoz, dst.). Kontribusi tiap customer relatif kecil (top 10 hanya sekitar 0,5% dari total sales), jadi strategi terbaik adalah mencari lebih banyak customer dengan pola pembelian serupa, bukan bergantung pada segelintir customer.
2. **Jaga ketersediaan Mountain-200.** Model Mountain-200 menyumbang sekitar 7,9 juta atau 36% dari total penjualan, dan mengisi 6 dari 10 produk teratas. Pastikan stok aman dan jadikan model ini fokus promosi.
3. **Cross-sell aksesoris dan pakaian.** Bikes menyumbang sekitar 95% penjualan. Aksesoris seperti botol minum, helm, dan ban dalam paling sering dibeli tapi nilainya kecil, jadi cocok dibundel dengan pembelian sepeda untuk menaikkan nilai per transaksi.
4. **Replikasi pola Juni 2025.** Cari tahu pendorong lonjakan Juni 2025 (promo, musim, atau kampanye), lalu terapkan di bulan-bulan yang di 2024 berada di bawah budget (Maret, Mei, Juli, September–November).
5. **Validasi data Januari 2026 sebelum evaluasi budget.** Penjualan Januari 2026 hanya 45.695 tanpa satu pun penjualan Bikes. Pastikan dulu apakah ini karena data belum lengkap atau penurunan nyata, sebelum mengambil keputusan berdasarkan budget 2026.

---

## 7. Struktur Folder

```
adventureworks-sales-analytics/
├── BusinessRequestAndPlanning/
│   ├── Business Request.pdf
│   ├── Business Demand Overview.pdf
│   └── FACT_Budget.csv
├── CleaningAndTransformation/
│   ├── AdventureWorksDW2025.bak
│   ├── AdventureWorksLT2025.bak
│   ├── Class Diagram Databases.png
│   ├── DIM_Calender.sql / .csv
│   ├── DIM_Customer.sql / .csv
│   ├── DIM_Products.sql / .csv
│   └── FACT_InternetSales.sql / .csv
├── dashboard/                  # export PDF dan screenshot visual dashboard
├── images/                     # gambar untuk README
├── Jawaban Business Request.docx
├── visualization.pbix
└── README.md
```
