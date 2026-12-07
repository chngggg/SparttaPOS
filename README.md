# SparttaPOS

Aplikasi Point of Sale (POS) untuk toko sparepart motor. Versi awal dari
[POSSpartta](https://github.com/chngggg/POSSpartta) — manajemen stok, transaksi
penjualan, dan data pelanggan.

## Fitur

- Manajemen sparepart (CRUD, kategori, stok)
- Transaksi penjualan dengan detail item
- Data pelanggan dan supplier
- Manajemen pengguna (aktif/nonaktif)
- Stok opname
- Barcode

## Stack

Laravel · PHP · MySQL · Tailwind CSS

## Cara menjalankan

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
# sesuaikan kredensial basis data di .env
php artisan migrate
php artisan serve
```

## Catatan

Versi ini dipertahankan sebagai riwayat pengembangan. Versi yang lebih lengkap
ada di [POSSpartta](https://github.com/chngggg/POSSpartta).
