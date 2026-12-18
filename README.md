# Tentative Schedule KAI DAOP 6

Aplikasi web internal untuk menyusun jadwal pegawai, mengelola undangan dan persetujuan kegiatan, serta membuat rekap jadwal di PT Kereta Api Indonesia Daerah Operasi 6 Yogyakarta.

## Fitur

- Kalender jadwal pribadi, unit, dan bersama.
- Pembuatan jadwal mandiri, delegasi, dan undangan rapat dengan beberapa peserta. Jadwal dapat berulang harian, mingguan, atau bulanan.
- Notifikasi undangan, persetujuan jadwal, evaluasi realisasi kegiatan, dan pengajuan perubahan atau penghapusan jadwal.
- Rekap jadwal yang sudah disetujui berdasarkan rentang tanggal, dengan lingkup pribadi atau unit dan ekspor PDF atau TXT. Rekap tersedia untuk Super Admin, Manajer, dan Asisten Manajer.
- Pendaftaran pegawai, aktivasi akun, pengelolaan akun dan unit, serta login dengan NIPP atau email.

## Struktur proyek

| Lokasi | Isi |
| --- | --- |
| [`client/`](client/) | Frontend React dan TypeScript dengan Vite, Tailwind CSS, React Router, dan FullCalendar. |
| [`server/`](server/) | API Express dengan autentikasi JWT, Prisma, dan MySQL. |
| [`server/prisma/`](server/prisma/) | Skema database dan skrip seed untuk data uji. |
| [`src/`](src/) | Implementasi awal berbasis Next.js. Panduan ini menggunakan frontend Vite dan backend Express pada branch `master`. |

## Menjalankan secara lokal

Gunakan **Node.js 22.12 atau versi yang lebih baru**, npm, dan MySQL. Dari folder proyek, pasang dependensi kedua aplikasi.

```sh
npm --prefix client ci
npm --prefix server ci
```

Buat database MySQL lokal bernama `kai_schedule`. Buat berkas `server/.env`, lalu sesuaikan akun MySQL dan isi `JWT_SECRET` dengan nilai acak yang panjang.

```dotenv
DATABASE_URL="mysql://user:password@localhost:3306/kai_schedule"
JWT_SECRET="ganti-dengan-secret-acak"
JWT_EXPIRES_IN="7d"
PORT=5000
```

`JWT_EXPIRES_IN` bersifat opsional dan menggunakan `7d` secara default. Pertahankan port `5000` untuk pengembangan karena alamat API pada frontend menggunakan port tersebut.

Terapkan skema Prisma ke database lokal, lalu jalankan backend.

```sh
cd server
npx prisma db push
npm run dev
```

Dari **terminal kedua**, jalankan frontend dari folder proyek.

```sh
npm --prefix client run dev
```

- Buka [aplikasi lokal](http://localhost:5173/tentative-schedule/).
- Cek backend melalui [`/api/health`](http://localhost:5000/api/health).

### Membuat akun lokal pertama

Jalankan `npx prisma studio` dari folder `server/` di terminal terpisah. Tambahkan satu baris pada tabel `Unit`, lalu daftarkan akun melalui halaman **Daftar** di aplikasi. Di Prisma Studio, buka tabel `User` dan ubah `account_status` akun tersebut menjadi `ACTIVE`. Untuk menguji fungsi administrasi, tetapkan role akun uji menjadi `SUPER_ADMIN`.

## Build frontend

Dari folder proyek, jalankan `npm --prefix client run build`. Skrip ini menjalankan pemeriksaan TypeScript sebelum menghasilkan `client/dist`. Backend dapat dijalankan dengan `npm --prefix server start` setelah database dan `server/.env` tersedia.

Frontend produksi menggunakan awalan URL `/tentative-schedule/` dan memanggil `/api` pada origin yang sama. Untuk deployment intranet dengan reverse proxy, teruskan permintaan aset di bawah awalan tersebut ke path file statis yang disajikan Express dan arahkan rute halaman ke fallback SPA.

## Dokumentasi

- [Rencana pengujian STQA](https://github.com/chestayurcel/Projek-Magang-Tentative-Schedule/blob/master/STQA_TestPlan.md) mencakup autentikasi, hak akses, penjadwalan, notifikasi, dan ekspor rekap.
- [Kontrak UI/UX](ui_contract.md) mencatat rancangan antarmuka awal.
