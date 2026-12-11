# TECHNICAL REQUIREMENTS DOCUMENT (TRD)

## Pengembangan Platform Digital HUJAN PROJECT Event Organizer Berbasis Website

**Versi:** 1.0\
**Status:** Draft rancangan akademik\
**Dokumen terkait:** PRD HUJAN PROJECT versi 1.0\
**Produk:** HUJAN PROJECT -- Event Organizer & Creative Production\
**Penyusun:** \[ALIF PUTRA FIRMANSYAH\]\
**Tanggal:** \[11 DESEMBER 2026\]

------------------------------------------------------------------------

## 1. Pendahuluan

Dokumen Technical Requirements Document (TRD) menjelaskan rancangan
teknis untuk mengembangkan HUJAN PROJECT menjadi platform website yang
mendukung informasi layanan, portofolio, booking online, pengelolaan
klien, dan manajemen event.

TRD ini disusun berdasarkan informasi yang tersedia mengenai website
berjalan dan kebutuhan pengembangan pada PRD. Dokumen membedakan
teknologi yang telah diketahui dari rancangan teknologi yang diusulkan.

## 2. Kondisi Teknologi Saat Ini dan Target

### 2.1 Informasi kondisi saat ini

  -----------------------------------------------------------------------
  Komponen                Informasi yang          Catatan
                          diketahui               
  ----------------------- ----------------------- -----------------------
  Frontend                HTML, CSS, JavaScript   Berdasarkan keterangan
                          biasa                   pemilik proyek

  Hosting website         Vercel                  Berdasarkan alamat
                                                  website yang diberikan

  Admin panel             Dashboard, Booking,     Berdasarkan screenshot
                          Services, Projects      

  Persistensi Services    Data tetap tersedia     Berdasarkan keterangan
  dan Projects            setelah refresh         pemilik proyek

  Database                Belum diketahui         Perlu pemeriksaan
                                                  source
                                                  code/configuration

  Backend/API             Belum diketahui         Perlu pemeriksaan
                                                  source code

  Authentication          Halaman admin tersedia  Metode autentikasi
                                                  belum diverifikasi
  -----------------------------------------------------------------------

### 2.2 Target teknologi yang diusulkan

Untuk pengembangan sistem, rancangan berikut dapat digunakan:

  -----------------------------------------------------------------------
  Lapisan                 Teknologi usulan        Tanggung jawab
  ----------------------- ----------------------- -----------------------
  Frontend                HTML, CSS, Vanilla      Antarmuka publik dan
                          JavaScript              admin

  Hosting frontend        Vercel                  Menyajikan website

  Backend/API             Node.js + Express.js    Logika bisnis dan
                                                  endpoint

  Database                Supabase PostgreSQL     Penyimpanan data
                                                  terstruktur

  Authentication          Supabase Auth atau      Login dan identitas
                          mekanisme server-side   admin
                          yang setara             

  File storage            Supabase Storage        Penyimpanan gambar jika
                                                  dibutuhkan

  Version control         Git dan GitHub          Pengelolaan source code
  -----------------------------------------------------------------------

**Penting:** Tabel ini adalah rekomendasi arsitektur target, bukan
pernyataan bahwa website saat ini sudah menggunakan Node.js, Express,
Supabase, atau PostgreSQL. Sebelum implementasi, teknologi existing
perlu diaudit agar tidak membuat dua sistem penyimpanan yang tidak
diperlukan.

## 3. Gambaran Arsitektur Sistem

### 3.1 Arsitektur target

``` mermaid
flowchart TD
    U[Pengunjung / Calon Klien] --> FE[Website Publik<br/>HTML CSS JavaScript]
    A[Admin] --> AD[Admin Panel<br/>HTML CSS JavaScript]
    FE --> API[Backend API<br/>Node.js + Express]
    AD --> API
    API --> AUTH[Authentication dan Authorization]
    API --> DB[(Supabase PostgreSQL)]
    API --> ST[Supabase Storage]
    DB --> API
    ST --> API
    API --> FE
    API --> AD
```

### 3.2 Penjelasan komponen

-   **Website publik:** menampilkan profil, layanan, portofolio, dan
    formulir booking.
-   **Admin panel:** menyediakan dashboard dan fungsi pengelolaan data.
-   **Backend API:** memvalidasi permintaan, menjalankan aturan bisnis,
    dan mengakses database.
-   **Authentication/Authorization:** memastikan hanya admin yang
    berwenang mengakses operasi internal.
-   **Database:** menyimpan booking, klien, layanan, project, dan event.
-   **Storage:** menyimpan file gambar jika gambar tidak menggunakan URL
    eksternal.

## 4. Kebutuhan Lingkungan Pengembangan

### 4.1 Perangkat lunak

-   Code editor, misalnya Visual Studio Code.
-   Browser modern untuk pengujian.
-   Git untuk version control.
-   Node.js dan npm apabila backend Express digunakan.
-   Akun GitHub.
-   Akun layanan hosting dan database sesuai arsitektur yang dipilih.

### 4.2 Lingkungan

  Lingkungan        Tujuan
  ----------------- ----------------------------------
  Development       Pengembangan dan pengujian lokal
  Preview/Staging   Pemeriksaan sebelum rilis
  Production        Website yang digunakan publik

## 5. Rancangan Modul

### 5.1 Modul website publik

-   Halaman profil HUJAN PROJECT.
-   Daftar layanan.
-   Daftar portofolio/project.
-   Form booking.
-   Informasi kontak.

### 5.2 Modul admin

-   Login dan logout.
-   Dashboard ringkasan.
-   Manajemen booking.
-   Manajemen services.
-   Manajemen projects.
-   Manajemen klien (pengembangan).
-   Manajemen jadwal dan progres event (pengembangan).
-   Laporan (pengembangan).

## 6. Rancangan Database Target

Skema berikut merupakan usulan untuk kebutuhan pengembangan. Nama tabel
dan kolom dapat disesuaikan setelah audit database existing.

### 6.1 Tabel `admins`

  Kolom          Tipe data      Keterangan
  -------------- -------------- ---------------------------------
  id             UUID           Primary key
  auth_user_id   UUID           Referensi identitas autentikasi
  name           VARCHAR(150)   Nama admin
  email          VARCHAR(255)   Email admin
  created_at     TIMESTAMPTZ    Waktu dibuat

### 6.2 Tabel `clients`

  Kolom          Tipe data      Keterangan
  -------------- -------------- ----------------------------------------
  id             UUID           Primary key
  name           VARCHAR(150)   Nama klien
  email          VARCHAR(255)   Email klien, opsional sesuai kebutuhan
  phone          VARCHAR(30)    Nomor telepon/WhatsApp
  organization   VARCHAR(180)   Nama organisasi, opsional
  created_at     TIMESTAMPTZ    Waktu dibuat
  updated_at     TIMESTAMPTZ    Waktu diperbarui

### 6.3 Tabel `services`

  Kolom         Tipe data      Keterangan
  ------------- -------------- -------------------
  id            UUID           Primary key
  name          VARCHAR(150)   Nama layanan
  description   TEXT           Deskripsi layanan
  is_active     BOOLEAN        Status publikasi
  created_at    TIMESTAMPTZ    Waktu dibuat
  updated_at    TIMESTAMPTZ    Waktu diperbarui

### 6.4 Tabel `projects`

  Kolom         Tipe data      Keterangan
  ------------- -------------- ------------------------------
  id            UUID           Primary key
  name          VARCHAR(180)   Nama project
  category      VARCHAR(120)   Kategori event
  image_url     TEXT           URL gambar
  description   TEXT           Deskripsi tambahan, opsional
  event_date    DATE           Tanggal project, opsional
  created_at    TIMESTAMPTZ    Waktu dibuat
  updated_at    TIMESTAMPTZ    Waktu diperbarui

### 6.5 Tabel `bookings`

  Kolom            Tipe data      Keterangan
  ---------------- -------------- --------------------------
  id               UUID           Primary key
  client_id        UUID           Foreign key ke clients
  service_id       UUID           Foreign key ke services
  event_name       VARCHAR(180)   Nama acara
  event_category   VARCHAR(120)   Kategori acara
  event_date       DATE           Tanggal acara
  event_location   TEXT           Lokasi acara
  guest_estimate   INTEGER        Perkiraan jumlah peserta
  description      TEXT           Kebutuhan/brief acara
  status           VARCHAR(30)    Status booking
  created_at       TIMESTAMPTZ    Waktu booking dibuat
  updated_at       TIMESTAMPTZ    Waktu booking diperbarui

### 6.6 Tabel `events`

  Kolom             Tipe data      Keterangan
  ----------------- -------------- ----------------------------------
  id                UUID           Primary key
  booking_id        UUID           Referensi booking yang disetujui
  event_name        VARCHAR(180)   Nama event
  start_at          TIMESTAMPTZ    Waktu mulai
  end_at            TIMESTAMPTZ    Waktu selesai
  location          TEXT           Lokasi
  progress_status   VARCHAR(40)    Tahap progres
  notes             TEXT           Catatan internal
  created_at        TIMESTAMPTZ    Waktu dibuat
  updated_at        TIMESTAMPTZ    Waktu diperbarui

### 6.7 Relasi data

``` mermaid
erDiagram
    CLIENTS ||--o{ BOOKINGS : mengajukan
    SERVICES ||--o{ BOOKINGS : dipilih
    BOOKINGS ||--o| EVENTS : ditindaklanjuti_menjadi
    CLIENTS {
        uuid id PK
        varchar name
        varchar email
        varchar phone
    }
    SERVICES {
        uuid id PK
        varchar name
        text description
        boolean is_active
    }
    BOOKINGS {
        uuid id PK
        uuid client_id FK
        uuid service_id FK
        varchar event_name
        date event_date
        varchar status
    }
    EVENTS {
        uuid id PK
        uuid booking_id FK
        timestamptz start_at
        timestamptz end_at
        varchar progress_status
    }
```

**Catatan desain:** Satu booking dapat menjadi satu event setelah
disetujui. Apabila kebutuhan bisnis mengizinkan satu booking memiliki
beberapa layanan, rancangan perlu diubah dengan tabel penghubung
`booking_services`.

## 7. Rancangan API

Endpoint berikut adalah rancangan API target, bukan daftar endpoint yang
sudah diverifikasi pada sistem berjalan.

  ------------------------------------------------------------------------------------------------
  Method            Endpoint                           Akses             Fungsi
  ----------------- ---------------------------------- ----------------- -------------------------
  GET               `/api/services`                    Publik            Mengambil layanan aktif

  GET               `/api/projects`                    Publik            Mengambil portofolio

  POST              `/api/bookings`                    Publik            Mengirim booking

  POST              `/api/auth/login`                  Publik            Login admin

  POST              `/api/auth/logout`                 Admin             Logout/invalidate session
                                                                         sesuai mekanisme

  GET               `/api/admin/dashboard`             Admin             Mengambil ringkasan
                                                                         dashboard

  GET               `/api/admin/bookings`              Admin             Melihat daftar booking

  GET               `/api/admin/bookings/:id`          Admin             Melihat detail booking

  PATCH             `/api/admin/bookings/:id/status`   Admin             Memperbarui status
                                                                         booking

  POST              `/api/admin/services`              Admin             Menambah layanan

  PUT               `/api/admin/services/:id`          Admin             Mengubah layanan

  DELETE            `/api/admin/services/:id`          Admin             Menghapus/menonaktifkan
                                                                         layanan

  POST              `/api/admin/projects`              Admin             Menambah project

  PUT               `/api/admin/projects/:id`          Admin             Mengubah project

  DELETE            `/api/admin/projects/:id`          Admin             Menghapus project

  GET               `/api/admin/clients`               Admin             Melihat data klien

  GET               `/api/admin/events`                Admin             Melihat jadwal event

  POST              `/api/admin/events`                Admin             Membuat event

  PATCH             `/api/admin/events/:id`            Admin             Memperbarui event/progres
  ------------------------------------------------------------------------------------------------

### 7.1 Format respons API

Contoh respons sukses:

``` json
{
  "success": true,
  "message": "Booking berhasil dikirim",
  "data": {
    "id": "generated-booking-id",
    "status": "pending"
  }
}
```

Contoh respons validasi:

``` json
{
  "success": false,
  "message": "Validasi gagal",
  "errors": {
    "phone": "Nomor telepon wajib diisi"
  }
}
```

Respons aktual dapat disesuaikan dengan standar implementasi backend.

## 8. Aturan Status Booking dan Event

Status awal yang direncanakan: - `pending`: permintaan baru diterima. -
`processing`: admin sedang menindaklanjuti. - `approved`: permintaan
disetujui. - `rejected`: permintaan tidak dilanjutkan. - `completed`:
pekerjaan/event selesai. - `cancelled`: permintaan dibatalkan.

Status tersebut adalah usulan teknis. Nama dan transisi status harus
disepakati dengan pemilik produk. Dashboard harus menghitung total
berdasarkan definisi status yang konsisten.

## 9. Keamanan Sistem

1.  Endpoint admin wajib memeriksa token/session yang sah.
2.  Otorisasi dilakukan di backend, bukan hanya dengan menyembunyikan
    menu pada frontend.
3.  Password tidak boleh disimpan sebagai teks biasa.
4.  Secret key dan kredensial database tidak boleh ditulis di kode
    frontend atau repository publik.
5.  Input booking dan admin harus divalidasi di frontend dan backend.
6.  Query database harus menggunakan mekanisme aman/parameterized.
7.  Akses database dibatasi sesuai prinsip least privilege.
8.  Koneksi menggunakan HTTPS pada production.
9.  Data pribadi klien hanya dapat diakses oleh pihak yang berwenang.
10. Perlu mekanisme backup dan prosedur pemulihan data.

## 10. Validasi dan Penanganan Kesalahan

-   Nama dan nomor kontak klien wajib divalidasi.
-   Tanggal acara harus memiliki format valid.
-   Jumlah peserta, bila diisi, harus berupa bilangan yang masuk akal.
-   URL gambar project harus divalidasi.
-   Sistem harus menangani kegagalan jaringan dan kegagalan penyimpanan.
-   Sistem tidak boleh menampilkan pesan sukses sebelum server
    mengonfirmasi penyimpanan.
-   Kesalahan teknis dicatat pada log server tanpa mengekspos informasi
    rahasia kepada pengguna.

## 11. Kebutuhan Antarmuka

### 11.1 Website publik

-   Navigasi mudah ditemukan.
-   Informasi layanan dan portofolio jelas.
-   Form booking mudah digunakan.
-   Pesan validasi dan konfirmasi mudah dipahami.
-   Desain responsif untuk desktop dan ponsel.

### 11.2 Admin panel

-   Sidebar navigasi untuk Dashboard, Booking, Services, dan Projects.
-   Ringkasan data pada Dashboard.
-   Form input dengan label dan validasi.
-   Daftar data dengan status yang mudah dibaca.
-   Konfirmasi sebelum penghapusan data.
-   Tampilan responsif dan aksesibilitas dasar.

## 12. Deployment dan Konfigurasi

Rancangan deployment target: - Frontend dipublikasikan melalui Vercel. -
Backend dapat ditempatkan pada layanan hosting yang mendukung Node.js,
atau menggunakan fungsi serverless jika sesuai. - Database dikelola
melalui Supabase PostgreSQL. - Variabel lingkungan disimpan melalui
pengaturan environment pada platform hosting. - Domain production
menggunakan HTTPS. - Perubahan source code dikelola melalui GitHub dan
proses deployment yang terkontrol.

Diagram deployment:

``` mermaid
flowchart TD
    DEV[Developer] --> GH[GitHub Repository]
    GH --> V[Vercel Deployment]
    GH --> B[Backend Hosting]
    USER[Pengunjung dan Admin] --> V
    V --> B
    B --> DB[(Supabase PostgreSQL)]
    B --> FS[Supabase Storage]
```

## 13. Strategi Pengujian

  -----------------------------------------------------------------------
  Jenis pengujian                     Skenario
  ----------------------------------- -----------------------------------
  Functional testing                  Menguji layanan, project, booking,
                                      dan dashboard

  Form validation                     Mengirim data kosong, format salah,
                                      dan data valid

  Authentication                      Menguji login, logout, dan akses
                                      tanpa autentikasi

  Authorization                       Memastikan pengunjung tidak dapat
                                      menjalankan fungsi admin

  Integration testing                 Memastikan booking publik masuk ke
                                      daftar admin

  Persistence testing                 Memastikan data tetap ada setelah
                                      refresh dan login ulang

  Responsive testing                  Menguji desktop, tablet, dan ponsel

  Security testing                    Memeriksa validasi input, kebocoran
                                      secret, dan akses API

  Performance testing                 Mengukur waktu muat dan respons
                                      endpoint
  -----------------------------------------------------------------------

## 14. Pemetaan Kebutuhan PRD ke Solusi Teknis

  Kebutuhan PRD        Solusi teknis
  -------------------- -------------------------------------------------------
  FR-01 sampai FR-03   Halaman publik dan endpoint GET
  FR-04 sampai FR-06   Form booking, validasi backend, tabel bookings
  FR-07                Authentication dan middleware otorisasi
  FR-08                Endpoint dashboard dan agregasi data
  FR-09                Endpoint daftar, detail, dan pembaruan status booking
  FR-10                CRUD tabel services
  FR-11                CRUD tabel projects
  FR-12                Tabel clients dan endpoint admin
  FR-13                Tabel events dan endpoint jadwal
  FR-14                Pembaruan progress_status
  FR-15                Query laporan dan ekspor data
  FR-16                Integrasi layanan notifikasi eksternal

## 15. Risiko Teknis dan Mitigasi

  -----------------------------------------------------------------------
  Risiko                  Dampak                  Mitigasi
  ----------------------- ----------------------- -----------------------
  Struktur database       Integrasi dapat salah   Audit source code dan
  existing belum                                  database sebelum
  diketahui                                       migrasi

  Data booking tidak      Data tidak konsisten    Validasi frontend dan
  tervalidasi                                     backend

  Kredensial bocor        Akses tidak sah         Simpan secret di
                                                  environment variables

  Kegagalan layanan pihak Booking/notifikasi      Logging, retry
  ketiga                  tertunda                terkontrol, dan
                                                  prosedur manual

  Perubahan kebutuhan     Penambahan biaya/waktu  Prioritaskan fitur
                                                  berdasarkan PRD

  Data hilang             Operasional terganggu   Backup dan uji
                                                  pemulihan
  -----------------------------------------------------------------------

## 16. Asumsi dan Hal yang Harus Diverifikasi

-   Frontend website saat ini menggunakan HTML, CSS, dan JavaScript
    biasa berdasarkan keterangan pemilik proyek.
-   Website diakses melalui Vercel berdasarkan URL yang diberikan.
-   Data Services dan Projects dinyatakan tersimpan permanen setelah
    refresh oleh pemilik proyek.
-   Database, backend, metode autentikasi, struktur tabel, dan endpoint
    existing belum diverifikasi.
-   Node.js, Express.js, Supabase, dan PostgreSQL merupakan rekomendasi
    target pengembangan.
-   Sebelum implementasi, audit source code dan konfigurasi harus
    dilakukan untuk memastikan apakah layanan backend/database sudah
    tersedia.

## 17. Kesimpulan

TRD ini memberikan rancangan teknis untuk mendukung kebutuhan produk
yang dijelaskan dalam PRD HUJAN PROJECT. Rancangan target menggunakan
frontend HTML, CSS, dan Vanilla JavaScript, backend API, database
relasional, autentikasi admin, dan hosting website. Pemilihan teknologi
backend serta database tetap perlu disesuaikan dengan hasil audit sistem
yang sedang berjalan.

## 18. Persetujuan Dokumen

  Peran              Nama                        Tanggal       Tanda tangan
  ------------------ --------------------------- ------------- --------------
  Penyusun           \[Nama Mahasiswa\]          \[Tanggal\]   
  Dosen/Pembimbing   \[Nama Dosen\]              \[Tanggal\]   
  Pemilik Produk     \[Nama Penanggung Jawab\]   \[Tanggal\]   

------------------------------------------------------------------------

**Akhir Dokumen TRD**
