# UMKM CULINARY MANAGEMENT PLATFORM

## Project Foundation v1.0 (LOCKED)

Status: LOCKED

Tanggal Penguncian: Juni 2026

---

# Project Overview

UMKM Culinary Management Platform adalah platform digital yang dirancang untuk membantu UMKM kuliner dalam melakukan digitalisasi operasional bisnis melalui pengelolaan transaksi, inventaris bahan baku, laporan keuangan, dan analisis penjualan berbasis data.

Platform ini bertujuan membantu pemilik usaha mengambil keputusan yang lebih tepat berdasarkan informasi yang tersimpan secara terstruktur dan real-time.

---

# Core Problems

Sistem dibangun untuk menyelesaikan empat permasalahan utama UMKM kuliner:

## 1. Pencatatan Masih Manual

Permasalahan:

* Transaksi dicatat menggunakan buku atau nota.
* Data mudah hilang.
* Sulit melakukan rekap penjualan.

Dampak:

* Kesalahan pencatatan transaksi.
* Sulit melakukan evaluasi bisnis.

---

## 2. Sulit Mengetahui Menu Terlaris

Permasalahan:

* Tidak tersedia data penjualan yang terstruktur.
* Pemilik usaha tidak mengetahui produk yang paling diminati pelanggan.

Dampak:

* Sulit menentukan strategi promosi.
* Sulit melakukan optimasi menu.

---

## 3. Tidak Ada Laporan Keuangan Sederhana

Permasalahan:

* Pendapatan dan pengeluaran tidak tercatat dengan baik.
* Tidak tersedia laporan laba sederhana.

Dampak:

* Sulit mengetahui kondisi bisnis sebenarnya.

---

## 4. Sulit Memantau Stok

Permasalahan:

* Pengelolaan stok masih dilakukan secara manual.
* Tidak ada notifikasi stok menipis.
* Sulit mengetahui penggunaan bahan baku.

Dampak:

* Kehabisan stok saat operasional.
* Pemborosan bahan baku.

---

# Project Goals

Sistem dikembangkan untuk:

* Membantu digitalisasi operasional UMKM kuliner.
* Membantu monitoring stok bahan baku.
* Menyediakan laporan keuangan sederhana.
* Menyediakan analisis penjualan berbasis data.
* Membantu pengambilan keputusan bisnis.

---

# User Roles

## Owner

Bertanggung jawab terhadap:

* Dashboard Analytics
* Financial Reporting
* Inventory Management
* Menu Management
* Employee Management
* Waste Monitoring

---

## Cashier

Bertanggung jawab terhadap:

* Order Processing
* Payment Processing
* Customer Handling
* Waste Recording

---

## Customer

Bertanggung jawab terhadap:

* Register menggunakan nomor HP
* Login menggunakan nomor HP
* Browse Menu
* QR Ordering
* Checkout Order
* Order Tracking
* Order History

---

# Ordering Strategy

Sistem mendukung dua jenis pemesanan.

## Dine In

Flow:

Customer

→ Login

→ Scan QR Meja

→ Browse Menu

→ Add To Cart

→ Checkout

→ Order Masuk ke Dashboard Cashier

---

## Take Away

Flow:

Customer

→ Login

→ Browse Menu

→ Add To Cart

→ Checkout

→ Order Masuk ke Dashboard Cashier

---

# QR Strategy

QR digunakan untuk identifikasi meja.

Contoh:

QR Meja 1

↓

Table ID 1

QR Meja 2

↓

Table ID 2

QR Meja 3

↓

Table ID 3

Tujuan:

* Mengetahui lokasi pesanan.
* Mempermudah operasional kasir.
* Mempermudah pelayanan pelanggan.

---

# Inventory Strategy

Sistem menggunakan konsep Recipe / Bill Of Materials (BOM).

Contoh:

Menu:

Nasi Goreng

Menggunakan:

* Beras 0.2 Kg
* Telur 1 Pcs
* Minyak 10 Ml

Ketika order selesai:

↓

Sistem otomatis mengurangi stok bahan baku sesuai recipe.

---

# Stock Tracking Strategy

Semua perubahan stok dicatat pada Stock Movement.

Jenis Pergerakan:

* IN
* OUT
* WASTE
* ADJUSTMENT

Sistem tidak menggunakan tabel waste terpisah.

Waste dicatat sebagai salah satu tipe stock movement.

---

# Financial Strategy

Revenue berasal dari:

* Orders
* Payments

Expense berasal dari:

* Pembelian bahan baku
* Gas
* Listrik
* Internet
* Operasional lainnya

Output:

* Revenue Report
* Expense Report
* Profit Report

---

# Analytics Dashboard

## Sales Analytics

* Penjualan Harian
* Penjualan Mingguan
* Penjualan Bulanan

---

## Menu Analytics

* Menu Terlaris
* Menu Kurang Diminati

---

## Inventory Analytics

* Low Stock Ingredients
* Most Used Ingredients
* Waste Statistics

---

## Customer Analytics

* Total Customer
* Active Customer
* Repeat Customer

---

## Financial Analytics

* Revenue
* Expense
* Profit

---

# Technology Stack

## Owner & Cashier Application

Laravel 13 Web Application

Technology:

* Laravel 13
* Blade
* Tailwind CSS

Authentication:

* Laravel Breeze
* Session Authentication

---

## Customer Application

Ionic Angular

Authentication:

* JWT Authentication

Login Method:

* Nomor HP

---

## Backend API

Laravel 13 API

Function:

* Menyediakan REST API untuk aplikasi customer.

---

## Database

MySQL 8

---

# Architecture

Customer Mobile App (Ionic Angular)

↓

Laravel 13 API

↓

MySQL 8

↑

Owner & Cashier Web Panel (Laravel 13)

---

# Authorization

## Users

Role:

* owner
* cashier

Menggunakan:

* Role Based Access Control (RBAC)

---

# System Limitations

* Single UMKM
* Single Branch
* Tidak mendukung Multi Tenant
* Tidak mendukung Multi Branch
* Tidak terintegrasi Payment Gateway
* Tidak mendukung Delivery
* Belum menggunakan Artificial Intelligence
* Belum menggunakan Machine Learning

---

# Future Development

## Intelligent Recommendation

* Restock Recommendation
* Revenue Insight
* Waste Reduction Recommendation
* Low Performing Menu Recommendation

---

## Advanced Analytics

* Inventory Forecasting
* Sales Forecasting
* Demand Forecasting

---

## Enterprise Features

* Multi Branch Management
* Multi Tenant Management
* Supplier Management
* Purchase Management

---

# Locked Entity Candidates

users

customers

tables

categories

menus

inventories

recipe_items

orders

order_items

payments

stock_movements

expenses

Total Entity Candidates: 12

---

# Tahap 3.1 — Table Design

Status: LOCKED

Tujuan:

* Menentukan struktur database sebelum pembuatan ERD.
* Menentukan kolom, relasi, dan constraint utama setiap tabel.
* Menjadi acuan pembuatan migration Laravel.

---

# Master Tables

## 1. users

Digunakan untuk Owner dan Cashier.

| Column     | Type         | Constraint     |
| ---------- | ------------ | -------------- |
| id         | BIGINT       | Primary Key    |
| name       | VARCHAR(100) | NOT NULL       |
| email      | VARCHAR(255) | UNIQUE         |
| password   | VARCHAR(255) | NOT NULL       |
| role       | ENUM         | owner, cashier |
| created_at | TIMESTAMP    |                |
| updated_at | TIMESTAMP    |                |

Keterangan:

* Menggunakan Laravel Breeze.
* Menggunakan Session Authentication.
* Menggunakan Role Based Access Control (RBAC).

---

## 2. customers

Digunakan untuk aplikasi mobile customer.

| Column     | Type         | Constraint  |
| ---------- | ------------ | ----------- |
| id         | BIGINT       | Primary Key |
| name       | VARCHAR(100) | NOT NULL    |
| phone      | VARCHAR(20)  | UNIQUE      |
| password   | VARCHAR(255) | NOT NULL    |
| created_at | TIMESTAMP    |             |
| updated_at | TIMESTAMP    |             |

Keterangan:

* Login menggunakan nomor HP.
* Menggunakan JWT Authentication.

---

## 3. tables

Digunakan untuk QR Ordering dan identifikasi meja.

| Column     | Type         | Constraint                       |
| ---------- | ------------ | -------------------------------- |
| id         | BIGINT       | Primary Key                      |
| number     | VARCHAR(20)  | UNIQUE                           |
| capacity   | INTEGER      |                                  |
| qr_code    | VARCHAR(255) | UNIQUE                           |
| status     | ENUM         | available, occupied, maintenance |
| created_at | TIMESTAMP    |                                  |
| updated_at | TIMESTAMP    |                                  |

Keterangan:

* Setiap meja memiliki QR unik.
* Digunakan untuk order tipe Dine In.

---

## 4. categories

Kategori menu.

| Column      | Type         | Constraint  |
| ----------- | ------------ | ----------- |
| id          | BIGINT       | Primary Key |
| name        | VARCHAR(100) | NOT NULL    |
| description | TEXT         | NULLABLE    |
| created_at  | TIMESTAMP    |             |
| updated_at  | TIMESTAMP    |             |

Contoh:

* Makanan
* Minuman
* Dessert
* Snack

---

## 5. menus

Data menu yang dijual.

| Column      | Type          | Constraint             |
| ----------- | ------------- | ---------------------- |
| id          | BIGINT        | Primary Key            |
| category_id | BIGINT        | Foreign Key            |
| name        | VARCHAR(150)  | NOT NULL               |
| image       | VARCHAR(255)  | NULLABLE               |
| description | TEXT          | NULLABLE               |
| price       | DECIMAL(15,2) | NOT NULL               |
| status      | ENUM          | available, unavailable |
| created_at  | TIMESTAMP     |                        |
| updated_at  | TIMESTAMP     |                        |

Relasi:

* Banyak menu dimiliki oleh satu kategori.

---

## 6. inventories

Data bahan baku.

| Column        | Type          | Constraint                     |
| ------------- | ------------- | ------------------------------ |
| id            | BIGINT        | Primary Key                    |
| name          | VARCHAR(150)  | NOT NULL                       |
| unit          | ENUM          | kg, gram, liter, ml, pcs, pack |
| current_stock | DECIMAL(15,2) | NOT NULL                       |
| minimum_stock | DECIMAL(15,2) | NOT NULL                       |
| cost_per_unit | DECIMAL(15,2) | NOT NULL                       |
| created_at    | TIMESTAMP     |                                |
| updated_at    | TIMESTAMP     |                                |

Contoh:

* Beras
* Ayam
* Minyak
* Telur
* Gula

---

# Relationship Tables

## 7. recipe_items

Bill Of Materials (BOM) untuk setiap menu.

| Column       | Type          | Constraint  |
| ------------ | ------------- | ----------- |
| id           | BIGINT        | Primary Key |
| menu_id      | BIGINT        | Foreign Key |
| inventory_id | BIGINT        | Foreign Key |
| quantity     | DECIMAL(15,2) | NOT NULL    |
| created_at   | TIMESTAMP     |             |
| updated_at   | TIMESTAMP     |             |

Contoh:

Menu:

Nasi Goreng

Recipe:

* Beras 0.2 Kg
* Telur 1 Pcs
* Minyak 10 Ml

Relasi:

* Satu Menu memiliki banyak Recipe Item.
* Satu Inventory dapat digunakan oleh banyak Menu.

---

# Transaction Tables

## 8. orders

Header transaksi pemesanan.

| Column       | Type          | Constraint                               |
| ------------ | ------------- | ---------------------------------------- |
| id           | BIGINT        | Primary Key                              |
| customer_id  | BIGINT        | Foreign Key                              |
| table_id     | BIGINT        | Foreign Key, NULLABLE                    |
| order_number | VARCHAR(50)   | UNIQUE                                   |
| order_type   | ENUM          | dine_in, take_away                       |
| subtotal     | DECIMAL(15,2) | NOT NULL                                 |
| status       | ENUM          | pending, confirmed, completed, cancelled |
| created_at   | TIMESTAMP     |                                          |
| updated_at   | TIMESTAMP     |                                          |

Keterangan:

* table_id wajib untuk Dine In.
* table_id boleh kosong untuk Take Away.

---

## 9. order_items

Detail menu yang dipesan.

| Column     | Type          | Constraint  |
| ---------- | ------------- | ----------- |
| id         | BIGINT        | Primary Key |
| order_id   | BIGINT        | Foreign Key |
| menu_id    | BIGINT        | Foreign Key |
| quantity   | INTEGER       | NOT NULL    |
| price      | DECIMAL(15,2) | NOT NULL    |
| subtotal   | DECIMAL(15,2) | NOT NULL    |
| created_at | TIMESTAMP     |             |
| updated_at | TIMESTAMP     |             |

Contoh:

Order:

* 2x Nasi Goreng
* 1x Es Teh

---

## 10. payments

Data pembayaran transaksi.

| Column         | Type          | Constraint            |
| -------------- | ------------- | --------------------- |
| id             | BIGINT        | Primary Key           |
| order_id       | BIGINT        | Foreign Key           |
| payment_method | ENUM          | cash, transfer, qris  |
| amount         | DECIMAL(15,2) | NOT NULL              |
| paid_at        | TIMESTAMP     | NULLABLE              |
| status         | ENUM          | pending, paid, failed |
| created_at     | TIMESTAMP     |                       |
| updated_at     | TIMESTAMP     |                       |

Keterangan:

* Satu Order memiliki satu Payment.

---

## 11. stock_movements

Riwayat seluruh perubahan stok.

| Column       | Type          | Constraint                 |
| ------------ | ------------- | -------------------------- |
| id           | BIGINT        | Primary Key                |
| inventory_id | BIGINT        | Foreign Key                |
| user_id      | BIGINT        | Foreign Key                |
| type         | ENUM          | in, out, waste, adjustment |
| quantity     | DECIMAL(15,2) | NOT NULL                   |
| notes        | TEXT          | NULLABLE                   |
| created_at   | TIMESTAMP     |                            |
| updated_at   | TIMESTAMP     |                            |

Contoh:

* Stock In
* Stock Out
* Waste
* Adjustment

Keterangan:

* Menjadi sumber audit seluruh pergerakan stok.

---

## 12. expenses

Data pengeluaran operasional.

| Column       | Type          | Constraint  |
| ------------ | ------------- | ----------- |
| id           | BIGINT        | Primary Key |
| user_id      | BIGINT        | Foreign Key |
| title        | VARCHAR(255)  | NOT NULL    |
| amount       | DECIMAL(15,2) | NOT NULL    |
| description  | TEXT          | NULLABLE    |
| expense_date | DATE          | NOT NULL    |
| created_at   | TIMESTAMP     |             |
| updated_at   | TIMESTAMP     |             |

Contoh:

* Pembelian Beras
* Pembelian Gas
* Tagihan Internet
* Biaya Operasional

---

# Table Summary

## Master Tables

* users
* customers
* tables
* categories
* menus
* inventories

Total: 6 Tables

---

## Relationship Tables

* recipe_items

Total: 1 Table

---

## Transaction Tables

* orders
* order_items
* payments
* stock_movements
* expenses

Total: 5 Tables

---

# Final Table Count

Master Tables: 6

Relationship Tables: 1

Transaction Tables: 5

Total Tables: 12

---

# Tahap 3.2 — Relationship Design

Status: LOCKED

Tujuan:

* Menentukan hubungan antar tabel.
* Menentukan cardinality setiap relasi.
* Menentukan foreign key.
* Menjadi dasar pembuatan ERD Final V1.
* Menjadi acuan pembuatan migration Laravel.

---

# One To Many Relationships (1:N)

## 1. users → expenses

### Relationship

```text
users (1)
    |
    |------< (N)
expenses
```

### Foreign Key

```text
expenses.user_id
→ users.id
```

### Business Rule

Satu user dapat mencatat banyak pengeluaran operasional.

Contoh:

```text
Owner
├─ Pembelian Beras
├─ Pembelian Gas
├─ Pembelian Minyak
└─ Tagihan Internet
```

---

## 2. users → stock_movements

### Relationship

```text
users (1)
    |
    |------< (N)
stock_movements
```

### Foreign Key

```text
stock_movements.user_id
→ users.id
```

### Business Rule

Satu user dapat melakukan banyak aktivitas stok.

Contoh:

```text
Cashier
├─ Stock In Beras
├─ Waste Ayam
└─ Adjustment Minyak
```

---

## 3. customers → orders

### Relationship

```text
customers (1)
    |
    |------< (N)
orders
```

### Foreign Key

```text
orders.customer_id
→ customers.id
```

### Business Rule

Satu customer dapat memiliki banyak transaksi.

Contoh:

```text
Nori
├─ Order #001
├─ Order #002
└─ Order #003
```

---

## 4. tables → orders

### Relationship

```text
tables (1)
    |
    |------< (N)
orders
```

### Foreign Key

```text
orders.table_id
→ tables.id
```

### Business Rule

Satu meja dapat memiliki banyak riwayat transaksi.

Catatan:

```text
table_id nullable
```

Karena:

```text
take_away
```

tidak memerlukan meja.

---

## 5. categories → menus

### Relationship

```text
categories (1)
    |
    |------< (N)
menus
```

### Foreign Key

```text
menus.category_id
→ categories.id
```

### Business Rule

Satu kategori memiliki banyak menu.

Contoh:

```text
Minuman
├─ Es Teh
├─ Kopi Hitam
└─ Cappuccino
```

---

## 6. menus → recipe_items

### Relationship

```text
menus (1)
    |
    |------< (N)
recipe_items
```

### Foreign Key

```text
recipe_items.menu_id
→ menus.id
```

### Business Rule

Satu menu memiliki banyak bahan baku.

Contoh:

```text
Nasi Goreng
├─ Beras
├─ Telur
└─ Minyak
```

---

## 7. inventories → recipe_items

### Relationship

```text
inventories (1)
    |
    |------< (N)
recipe_items
```

### Foreign Key

```text
recipe_items.inventory_id
→ inventories.id
```

### Business Rule

Satu bahan baku dapat digunakan oleh banyak menu.

Contoh:

```text
Minyak
├─ Nasi Goreng
├─ Ayam Geprek
└─ Kentang Goreng
```

---

## 8. orders → order_items

### Relationship

```text
orders (1)
    |
    |------< (N)
order_items
```

### Foreign Key

```text
order_items.order_id
→ orders.id
```

### Business Rule

Satu order dapat memiliki banyak item menu.

Contoh:

```text
Order #001

2x Nasi Goreng
1x Es Teh
1x Ayam Geprek
```

---

## 9. menus → order_items

### Relationship

```text
menus (1)
    |
    |------< (N)
order_items
```

### Foreign Key

```text
order_items.menu_id
→ menus.id
```

### Business Rule

Satu menu dapat muncul pada banyak transaksi.

Contoh:

```text
Nasi Goreng

Order #001
Order #002
Order #003
```

---

## 10. inventories → stock_movements

### Relationship

```text
inventories (1)
    |
    |------< (N)
stock_movements
```

### Foreign Key

```text
stock_movements.inventory_id
→ inventories.id
```

### Business Rule

Satu bahan baku memiliki banyak riwayat pergerakan stok.

Contoh:

```text
Beras

+20 Kg
-5 Kg
-2 Kg
+10 Kg
```

---

# One To One Relationship (1:1)

## 11. orders → payments

### Relationship

```text
orders (1)
    |
    |------ (1)
payments
```

### Foreign Key

```text
payments.order_id
→ orders.id
```

### Business Rule

Satu order memiliki satu pembayaran.

Contoh:

```text
Order #001
↓
Payment #001
```

---

# Many To Many Relationships (N:M)

Secara database tidak terdapat relasi langsung Many To Many.

Relasi Many To Many dipecahkan menggunakan tabel penghubung.

---

## 12. menus ↔ inventories

### Conceptual Relationship

```text
menus
   N
   |
   |
   M
inventories
```

### Bridge Table

```text
recipe_items
```

### Structure

```text
menus
    |
recipe_items
    |
inventories
```

### Business Rule

Satu menu menggunakan banyak bahan baku.

Satu bahan baku dapat digunakan oleh banyak menu.

Contoh:

```text
Nasi Goreng
├─ Beras
├─ Telur
└─ Minyak

Ayam Geprek
├─ Ayam
├─ Tepung
└─ Minyak
```

---

## 13. orders ↔ menus

### Conceptual Relationship

```text
orders
   N
   |
   |
   M
menus
```

### Bridge Table

```text
order_items
```

### Structure

```text
orders
    |
order_items
    |
menus
```

### Business Rule

Satu order dapat memiliki banyak menu.

Satu menu dapat muncul di banyak transaksi.

Contoh:

```text
Order #001
├─ Nasi Goreng
├─ Es Teh
└─ Ayam Geprek
```

---

# Foreign Key Mapping

```text
menus.category_id
→ categories.id

recipe_items.menu_id
→ menus.id

recipe_items.inventory_id
→ inventories.id

orders.customer_id
→ customers.id

orders.table_id
→ tables.id

order_items.order_id
→ orders.id

order_items.menu_id
→ menus.id

payments.order_id
→ orders.id

stock_movements.inventory_id
→ inventories.id

stock_movements.user_id
→ users.id

expenses.user_id
→ users.id
```

---

# Relationship Summary

## One To Many (1:N)

```text
users → expenses

users → stock_movements

customers → orders

tables → orders

categories → menus

menus → recipe_items

inventories → recipe_items

orders → order_items

menus → order_items

inventories → stock_movements
```

---

## One To One (1:1)

```text
orders → payments
```

---

## Many To Many (N:M)

### Menu ↔ Inventory

```text
menus
   N
   |
recipe_items
   |
   M
inventories
```

### Order ↔ Menu

```text
orders
   N
   |
order_items
   |
   M
menus
```

---

# Relationship Validation

## Inventory Module

```text
inventories
↓
recipe_items
↓
menus
↓
order_items
↓
orders
```

Valid ✅

---

## Financial Module

```text
orders
↓
payments

expenses
```

Valid ✅

---

## Customer Module

```text
customers
↓
orders
↓
payments
```

Valid ✅

---

## QR Ordering Module

```text
tables
↓
orders
↓
order_items
```

Valid ✅

---

## Analytics Module

```text
orders
order_items
menus
customers
payments
expenses
stock_movements
```

Valid ✅

---

# Output Tahap 3.2

Completed:

* Relationship Design
* Cardinality Design
* Foreign Key Mapping
* Business Rule Validation

Status:

```text
Problem Analysis        ✅
Business Flow           ✅
Entity Identification   ✅
Table Design            ✅
Relationship Design     ✅
```

---

# Next Stage

Tahap 3.3 — ERD Final V1

Output:

* Visual ERD
* Database Blueprint
* Laravel Migration Blueprint
* API Design Preparation

Status: READY FOR ERD FINAL V1 🚀
