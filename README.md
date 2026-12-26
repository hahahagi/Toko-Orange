# TokoOrange 🍊

TokoOrange adalah aplikasi toko online sederhana untuk menjelajahi katalog,
mencoba alur belanja, dan melihat dashboard penjualan admin. Antarmuka dibuat
dengan React dan Vite, dengan tampilan berbahasa Indonesia.

## Fitur

- Beranda dan katalog produk dengan halaman detail.
- Login demo customer, keranjang belanja, dan formulir checkout.
- Dashboard admin untuk melihat pesanan, mengubah status, dan meninjau laporan.
- Navigasi yang menyesuaikan peran customer atau admin.

## Teknologi

- React 19
- React Router
- Vite
- Lucide React

## Menjalankan secara lokal

Pastikan [Node.js](https://nodejs.org/) dan npm sudah terpasang.

```bash
# Unduh dependensi
npm install

# Jalankan server pengembangan
npm run dev
```

Buka URL lokal yang ditampilkan Vite di terminal. Untuk memeriksa kualitas kode
dan membuat build produksi, gunakan:

```bash
npm run lint
npm run build
```

Build dibuat di direktori `dist`. Untuk melihat hasil build secara lokal:

```bash
npm run preview
```

## Akun demo

Gunakan akun berikut pada halaman login yang sesuai:

| Peran | Email | Password |
| --- | --- | --- |
| Admin | `admin@tokoorange.id` | `admin123` |
| Customer | `customer@tokoorange.id` | `customer123` |
| Customer | `sinta@tokoorange.id` | `sinta123` |

Login customer diperlukan untuk menambahkan produk ke keranjang. Login admin
membuka halaman penjualan dan laporan.

> **Catatan:** kredensial di atas ditanam di aplikasi dan hanya untuk demonstrasi.
> Jangan gunakan akun atau mekanisme autentikasi ini untuk layanan produksi.

## Halaman aplikasi

| Halaman | URL | Keterangan |
| --- | --- | --- |
| Beranda | `/` | Halaman utama toko |
| Produk | `/products` | Katalog produk |
| Detail produk | `/product/:id` | Informasi produk |
| Keranjang | `/cart` | Produk yang dipilih customer |
| Checkout | `/checkout` | Formulir simulasi pemesanan |
| Login customer | `/customer/login` | Masuk dengan akun customer demo |
| Login admin | `/admin/login` | Masuk dengan akun admin demo |
| Penjualan | `/admin/penjualan` | Daftar pesanan dan status (admin) |
| Laporan | `/admin/laporan` | Ringkasan laporan statis (admin) |

## Batasan demo

Aplikasi ini belum terhubung ke backend atau layanan pembayaran. Produk dan data
pesanan admin bersifat statis, sedangkan checkout hanya mensimulasikan konfirmasi
pesanan dan mengosongkan keranjang. Status autentikasi disimpan di `localStorage`
pada browser.
