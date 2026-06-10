# Perencanaan Aplikasi Minima Nails

## Ringkasan
Aplikasi web SaaS untuk nail artist independen dan micro-salon. Fokus pada pengelolaan pelanggan, booking, pencatatan keuangan sederhana, dan pelaporan usaha.

## Target Pengguna
- Nail artist independen
- Micro-salon
- Smartphone Android kelas menengah ke bawah
- Akses internet dengan kecepatan rendah

## Fitur Utama

### 1. Dashboard
- Jumlah booking hari ini
- Booking yang akan datang
- Total pelanggan
- Total pemasukan bulan ini
- Total pengeluaran bulan ini
- Layanan yang paling sering digunakan
- Tombol besar "Tambah Booking"

### 2. Manajemen Pelanggan
- Daftar pelanggan
- Tambah/Edit/Hapus pelanggan
- Data: Nama, Nomor WhatsApp, Riwayat layanan

### 3. Manajemen Booking
- Daftar booking
- Tambah/Edit/Hapus booking
- Status: Booking Baru, Dijadwalkan, Selesai
- Filter berdasarkan status dan tanggal

### 4. Keuangan
- Pencatatan pemasukan
- Pencatatan pengeluaran
- Data: Tanggal, Keterangan, Jumlah

### 5. Laporan Usaha
- Total transaksi
- Total pemasukan
- Total pengeluaran
- Jumlah booking
- Layanan paling banyak digunakan

### 6. Profil Pengguna
- Informasi akun
- Pengaturan toko

## Struktur Halaman

```
/                 - Dashboard
/pelanggan        - Daftar pelanggan
/pelanggan/tambah - Tambah pelanggan
/pelanggan/[id]   - Detail/Edit pelanggan
/booking          - Daftar booking
/booking/tambah   - Tambah booking
/booking/[id]     - Detail/Edit booking
/keuangan         - Pencatatan keuangan
/keuangan/tambah  - Tambah transaksi
/laporan          - Laporan usaha
/profil           - Profil pengguna
/login            - Halaman login
/register         - Halaman registrasi
```

## Desain UI/UX

### Prinsip Desain
- Mobile-friendly (responsive)
- Tombol besar untuk kemudahan penggunaan
- Navigasi bawah (bottom navigation)
- Warna: Sage green, putih, krem
- Font mudah dibaca
- Ringan untuk koneksi lambat

### Sistem Warna
```css
--sage-green: #9CA885;
--sage-dark: #7A8464;
--white: #FFFFFF;
--cream: #F5F3E7;
--gray-light: #E8E8E8;
--gray-dark: #666666;
```

## Struktur Database

### users
| Field | Type | Description |
|-------|------|-------------|
| id | primary key | ID pengguna |
| email | string, unique | Email (untuk login) |
| password | string | Password hash |
| nama_toko | string | Nama toko |
| created_at | timestamp | Waktu dibuat |

### customers
| Field | Type | Description |
|-------|------|-------------|
| id | primary key | ID pelanggan |
| user_id | foreign key | ID pemilik |
| nama | string | Nama pelanggan |
| whatsapp | string | Nomor WhatsApp |
| created_at | timestamp | Waktu dibuat |

### services
| Field | Type | Description |
|-------|------|-------------|
| id | primary key | ID layanan |
| user_id | foreign key | ID pemilik |
| nama | string | Nama layanan |
| kategori | string | Kategori layanan |
| harga | decimal | Harga layanan |
| deskripsi | text | Deskripsi singkat |

### bookings
| Field | Type | Description |
|-------|------|-------------|
| id | primary key | ID booking |
| user_id | foreign key | ID pemilik |
| customer_id | foreign key | ID pelanggan |
| service_id | foreign key | ID layanan |
| tanggal | date | Tanggal booking |
| jam | time | Jam booking |
| status | enum | Baru/Dijadwalkan/Selesai |
| catatan | text | Catatan tambahan |
| created_at | timestamp | Waktu dibuat |

### transactions
| Field | Type | Description |
|-------|------|-------------|
| id | primary key | ID transaksi |
| user_id | foreign key | ID pemilik |
| tipe | enum | pemasukan/pengeluaran |
| jumlah | decimal | Jumlah transaksi |
| tanggal | date | Tanggal transaksi |
| keterangan | string | Keterangan |

## API Endpoints

```
POST   /api/auth/register   - Registrasi pengguna
POST   /api/auth/login      - Login pengguna

GET    /api/dashboard       - Data dashboard
GET    /api/customers       - Daftar pelanggan
POST   /api/customers       - Tambah pelanggan
GET    /api/customers/:id   - Detail pelanggan
PUT    /api/customers/:id   - Update pelanggan
DELETE /api/customers/:id   - Hapus pelanggan

GET    /api/bookings        - Daftar booking
POST   /api/bookings        - Tambah booking
GET    /api/bookings/:id    - Detail booking
PUT    /api/bookings/:id    - Update booking
DELETE /api/bookings/:id    - Hapus booking

GET    /api/services        - Daftar layanan
POST   /api/services        - Tambah layanan

GET    /api/transactions    - Daftar transaksi
POST   /api/transactions    - Tambah transaksi

GET    /api/reports         - Laporan usaha
```

## Teknologi yang Direkomendasikan

### Frontend
- HTML5 + CSS3 (vanilla, tanpa framework berat)
- JavaScript (minimal, vanilla JS)
- PWA (Progressive Web App) untuk offline capability dasar

### Backend
- Node.js + Express.js atau PHP + Laravel
- Database: MySQL atau PostgreSQL
- Session management untuk multi-user

### Deployment
- Hosting shared/sederhana
- Optimasi aset (minify, compress)
- CDN untuk aset statis

## Roadmap Pengembangan

### Fase 1: MVP (2-3 minggu)
- [ ] Autentikasi (login/register)
- [ ] Dashboard sederhana
- [ ] CRUD pelanggan
- [ ] CRUD booking dengan status
- [ ] CRUD layanan

### Fase 2: Keuangan (1-2 minggu)
- [ ] CRUD transaksi
- [ ] Laporan keuangan dasar

### Fase 3: Polish & Deploy (1 minggu)
- [ ] Optimasi mobile
- [ ] Testing di perangkat kelas menengah
- [ ] Deploy ke hosting

## Catatan Penting
- Tidak ada payment gateway
- Tidak ada manajemen stok
- Tidak ada integrasi WhatsApp otomatis
- Tidak ada pelacakan lokasi
- Tidak ada marketplace
- Fokus pada kebutuhan utama nail artist