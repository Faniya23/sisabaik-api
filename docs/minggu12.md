# Dokumentasi Minggu 12 — Integrasi Full-Stack dan Deployment SisaBaik

## 1. Pendahuluan

Dokumentasi ini berisi rangkuman proses pengerjaan dan pengembangan aplikasi SisaBaik pada Chapter 11. Fokus pengerjaan meliputi pemeriksaan integrasi frontend dan backend, persiapan database cloud, konfigurasi lingkungan produksi, deployment aplikasi, pengujian aplikasi, serta dokumentasi hasil pengembangan.

SisaBaik merupakan aplikasi berbasis web yang digunakan untuk mengelola penawaran makanan berlebih agar dapat dimanfaatkan oleh pembeli.

Pada tahap ini, aplikasi tidak hanya dipersiapkan untuk berjalan di lingkungan lokal, tetapi juga berhasil di-deploy agar dapat diakses secara online melalui platform Render.

**Link aplikasi:** https://sisabaik-api-r57q.onrender.com

## 2. Struktur dan Teknologi Proyek

Aplikasi SisaBaik dikembangkan menggunakan beberapa teknologi berikut:

| Teknologi | Kegunaan |
|---|---|
| Node.js | Menjalankan backend |
| Express.js | Mengelola REST API |
| Vue.js 3 | Membangun antarmuka pengguna |
| Vite | Menjalankan dan membangun frontend |
| Vue Router | Mengatur navigasi halaman |
| PostgreSQL | Menyimpan data aplikasi |
| Neon PostgreSQL | Menyediakan database PostgreSQL cloud |
| Render | Menyediakan layanan hosting dan deployment aplikasi |
| Git dan GitHub | Mengelola versi source code |

Frontend dan backend diintegrasikan melalui REST API dengan endpoint `/api`.

## 3. Integrasi Frontend dan Backend

Frontend menggunakan Vue.js untuk menampilkan halaman dan mengelola interaksi pengguna. Backend menggunakan Express.js untuk menerima request, melakukan validasi, memeriksa hak akses, serta mengelola komunikasi dengan database.

Pada lingkungan pengembangan, Vite menggunakan proxy untuk meneruskan request `/api` ke backend.

Pada lingkungan produksi, backend menyajikan hasil build frontend dari folder `frontend/dist`. Dengan demikian, frontend dan backend dapat diakses melalui satu aplikasi dan satu alamat deployment.

## 4. Konfigurasi Database Cloud

Database cloud menggunakan Neon PostgreSQL.

Konfigurasi koneksi database cloud disimpan dalam file `.env.cloud`, sedangkan `.env.cloud.example` digunakan sebagai contoh konfigurasi tanpa kredensial asli.

Inisialisasi database cloud dilakukan menggunakan perintah:

```bash
npm run db:init:cloud
```

Proses inisialisasi dilakukan tanpa seed data. Dengan demikian, database cloud dapat digunakan untuk proses pendaftaran akun melalui aplikasi.

Pemeriksaan struktur database dilakukan untuk memastikan tabel dan kolom yang diperlukan tersedia.

**Catatan keamanan:**
- Jangan memasukkan kredensial database ke repositori.
- Jangan membagikan isi `.env.cloud`.
- Gunakan koneksi SSL untuk database cloud.
- Jangan melakukan reset database tanpa memastikan kebutuhan dan keamanan data.
- Konfigurasi database lokal dan cloud disimpan secara terpisah.

## 5. Konfigurasi Lingkungan Produksi

Persiapan lingkungan produksi mencakup beberapa konfigurasi:

- Menggunakan runtime Node.js.
- Mengatur variabel lingkungan untuk aplikasi.
- Mengatur koneksi database cloud.
- Menggunakan secret khusus untuk autentikasi.
- Memastikan frontend telah melalui proses build.
- Menjalankan aplikasi melalui perintah `npm start`.
- Memastikan server dapat menerima request melalui port yang disediakan lingkungan hosting.

Perintah untuk membangun frontend dari folder root:

```bash
npm run build
```

Perintah untuk menjalankan aplikasi:

```bash
npm start
```

## 6. Deployment Menggunakan Render

### 6.1 Platform Deployment

Aplikasi SisaBaik berhasil di-deploy menggunakan Render sebagai platform hosting. Render digunakan untuk menjalankan backend Express.js sekaligus menyajikan hasil build frontend Vue.js.

Database aplikasi menggunakan Neon PostgreSQL sebagai database cloud yang terhubung dengan layanan Render.

Konfigurasi deployment yang digunakan:

| Komponen | Konfigurasi |
|---|---|
| Platform hosting | Render |
| Paket workspace | Hobby |
| Runtime | Node.js |
| Database | Neon PostgreSQL |
| Build command | `npm ci && npm --prefix frontend ci --include=dev && npm run build` |
| Start command | `npm run start` |
| Frontend | Vue.js 3 |
| Backend | Express.js |
| Koneksi database | PostgreSQL dengan SSL |

### 6.2 Konfigurasi Environment Variables

Variabel lingkungan produksi dikonfigurasi melalui dashboard Render agar informasi sensitif tidak perlu dimasukkan langsung ke source code.

Konfigurasi tersebut mencakup:

- Informasi koneksi database Neon PostgreSQL.
- Secret untuk autentikasi.
- Pengaturan lingkungan produksi.
- Pengaturan host server.
- Konfigurasi koneksi SSL database.

File `.env` dan `.env.cloud` tidak dimasukkan ke repositori GitHub.

### 6.3 Hasil Deployment

Setelah proses konfigurasi dan deployment selesai, aplikasi berhasil dijalankan pada layanan Render dan dapat diakses melalui internet.

**URL Website SisaBaik:**

https://sisabaik-api-r57q.onrender.com

Deployment ini memungkinkan pengguna mengakses aplikasi tanpa harus menjalankan server backend dan frontend secara manual pada komputer lokal.

### 6.4 Pemeriksaan Layanan Online

Pemeriksaan dilakukan untuk memastikan layanan Render dapat berjalan dan memberikan respons yang sesuai.

Beberapa hasil pemeriksaan dari log deployment:

- Server berhasil dijalankan pada host `0.0.0.0`.
- Layanan Render berhasil mendeteksi port aplikasi.
- Halaman utama memberikan respons HTTP `200`.
- File aset frontend dapat dimuat.
- Endpoint `/api/penawaran` berhasil memberikan respons HTTP `200` pada pemeriksaan berikutnya.

Pada proses awal deployment sempat ditemukan kendala koneksi database dengan pesan `ECONNREFUSED` yang menyebabkan respons `503` pada endpoint API. Setelah pemeriksaan dan proses deployment ulang, permintaan API kembali memperoleh respons `200`.

## 7. Pengujian Aplikasi

### 7.1 Pengujian Deployment Lokal

Pengujian dilakukan menggunakan perintah:

```bash
npm run deploy:test -- http://127.0.0.1:3000
```

Hasil pengujian menunjukkan 10 pemeriksaan berhasil (`PASS`), yang meliputi:

- Health check.
- Pemeriksaan halaman HTML.
- Pemeriksaan file JavaScript dan CSS.
- Pemeriksaan respons halaman yang tidak ditemukan.
- Pemeriksaan perlindungan endpoint yang membutuhkan autentikasi.
- Pemeriksaan agar file konfigurasi rahasia tidak dapat diakses melalui HTTP.

### 7.2 Pengujian Workflow

Pengujian workflow mencakup beberapa proses aplikasi, seperti:

- Pengelolaan penawaran.
- Pemesanan makanan.
- Reservasi stok.
- Pembatalan pesanan.
- Penolakan pesanan.
- Proses transaksi.
- Perhitungan dashboard.

Ditemukan kendala pada pengujian edit penawaran, yaitu respons `400 VALIDATION_ERROR` karena payload mengandung kolom yang tidak didukung validator backend. Oleh karena itu, pengujian bagian edit penawaran masih memerlukan pemeriksaan lanjutan.

### 7.3 Pengujian Manual

Pengujian manual dilakukan pada beberapa alur aplikasi, antara lain:

- Pembuatan penawaran oleh penyedia.
- Pemesanan oleh pembeli.
- Konfirmasi pesanan.
- Persiapan pesanan.
- Pengambilan pesanan dan pembayaran.
- Pemeriksaan dashboard.

Pengujian ini digunakan untuk memastikan alur utama aplikasi dapat dijalankan sesuai aturan bisnis.

### 7.4 Pengujian Website Online

Setelah deployment berhasil, website diperiksa melalui alamat Render untuk memastikan aplikasi dapat diakses secara online.

Pemeriksaan meliputi:

- Akses halaman utama website.
- Pemuatan aset frontend.
- Respons endpoint API.
- Koneksi aplikasi dengan database cloud.

Website berhasil diakses melalui URL deployment. Namun, pemeriksaan lebih lanjut tetap diperlukan untuk memastikan seluruh fitur dan data berjalan sesuai kebutuhan.

## 8. Aksesibilitas dan Performa

Pemeriksaan aksesibilitas dan performa dilakukan sebagai bagian dari evaluasi aplikasi.

Hasil pemeriksaan yang telah diperoleh:

- Skor aksesibilitas Lighthouse: 100.
- Pemeriksaan otomatis: 26 pemeriksaan berhasil.
- Pemeriksaan manual: masih terdapat beberapa item yang perlu diselesaikan.
- Pengukuran performa: belum memperoleh skor yang valid karena kendala `NO_NAVSTART`.

Pemeriksaan lanjutan masih diperlukan, terutama untuk pengujian navigasi keyboard, tampilan pada ukuran layar 320 piksel, dan pemeriksaan halaman secara menyeluruh.

## 9. Keamanan Aplikasi

Beberapa langkah keamanan yang diterapkan dalam pengembangan:

1. File konfigurasi rahasia tidak dimasukkan ke repositori Git.
2. File `.env.cloud.example` hanya berisi contoh konfigurasi.
3. Koneksi database cloud menggunakan SSL.
4. Endpoint tertentu dilindungi autentikasi dan pemeriksaan hak akses.
5. Akses fitur disesuaikan dengan peran pengguna.
6. Secret autentikasi produksi dipisahkan dari konfigurasi lokal.
7. Folder backup dan hasil build tidak dimasukkan ke repositori publik.
8. Variabel lingkungan produksi dikelola melalui dashboard Render.

## 10. Kendala dan Penyelesaian

| Kendala | Penjelasan dan Penanganan |
|---|---|
| `400 VALIDATION_ERROR` | Payload edit penawaran mengandung kolom yang tidak didukung validator backend. Perlu pemeriksaan dan penyesuaian payload. |
| `502 NON_JSON` | Dapat terjadi ketika backend tidak berjalan atau koneksi terputus. Pemeriksaan dilakukan pada status server dan koneksi. |
| Error impor modul | Nama fungsi impor tidak sesuai dengan ekspor pada file sumber. Perbaikan dilakukan dengan menyelaraskan nama fungsi. |
| Koneksi database cloud | Konfigurasi koneksi dipisahkan dari database lokal dan menggunakan SSL. |
| `ECONNREFUSED` pada deployment | Koneksi ke database cloud sempat mengalami kegagalan. Pemeriksaan dilakukan pada koneksi database dan layanan deployment hingga endpoint kembali memberikan respons `200`. |
| File font tidak ditemukan | Beberapa file font memperoleh respons `404` sehingga path aset font perlu diperiksa kembali. |

## 11. Evaluasi dan Pengembangan Selanjutnya

Berdasarkan proses pengerjaan, beberapa hal masih dapat dikembangkan:

- Memperbaiki dan melengkapi pengujian edit penawaran.
- Melengkapi pemeriksaan aksesibilitas secara manual.
- Mengulang pengukuran performa hingga memperoleh hasil yang valid.
- Menguji seluruh halaman dan alur aplikasi pada berbagai ukuran layar.
- Mengembangkan fitur reset kata sandi dan verifikasi email.
- Mengintegrasikan payment gateway.
- Mengembangkan pembaruan data secara real-time.
- Memastikan seluruh aset frontend, termasuk file font, dapat dimuat dengan benar pada lingkungan produksi.
- Melakukan pemeriksaan penggunaan resource Render agar tetap sesuai dengan batas paket yang digunakan.

## 12. Dokumentasi dan Repositori

Source code aplikasi dikelola melalui GitHub.

- **Repository:** https://github.com/Faniya23/sisabaik-api
- **Branch:** `feature/deployment-sisabaik`
- **Platform deployment:** Render
- **Website:** https://sisabaik-api-r57q.onrender.com

Dokumentasi Minggu 12 disimpan dalam folder `docs/minggu12/`.

## 13. Kesimpulan

Pengerjaan Chapter 11 berfokus pada integrasi full-stack dan deployment aplikasi SisaBaik ke lingkungan produksi. Proses yang dilakukan meliputi pemeriksaan integrasi frontend dan backend, inisialisasi database cloud menggunakan Neon PostgreSQL, pengaturan konfigurasi produksi, serta deployment aplikasi menggunakan Render.

Hasil pengerjaan menunjukkan bahwa aplikasi telah berhasil di-deploy dan dapat diakses secara online melalui URL Render. Pemeriksaan log juga menunjukkan bahwa server berhasil berjalan dan endpoint API kembali memberikan respons `200` setelah kendala koneksi database pada proses awal deployment ditangani.

Pengujian deployment lokal menunjukkan 10 pemeriksaan berhasil. Namun, masih terdapat beberapa bagian yang memerlukan perbaikan dan pengujian lanjutan, khususnya pada workflow edit penawaran, pemeriksaan aksesibilitas manual, pengukuran performa, dan pemuatan aset frontend.

Dengan demikian, proses integrasi dan deployment telah berhasil dilaksanakan, sementara pengembangan dan evaluasi lanjutan tetap diperlukan untuk meningkatkan kestabilan dan kualitas aplikasi.