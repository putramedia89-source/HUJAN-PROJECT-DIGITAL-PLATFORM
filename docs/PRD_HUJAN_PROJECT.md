# PRODUCT REQUIREMENTS DOCUMENT (PRD)

## Pengembangan Platform Digital HUJAN PROJECT Event Organizer Berbasis Website

**Versi:** 1.0\
**Status:** Draft rancangan akademik\
**Produk:** HUJAN PROJECT -- Event Organizer & Creative Production\
**Platform:** Website\
**Pemilik/Organisasi Produk:** HUJAN PROJECT BY ABI PICTURE\
**Penyusun:** \[ALIF PUTRA FIRMANSYAH\]\
**Mata Kuliah:** \[PEMOGRAMAN BERBASIS WEB\]\
**Tanggal:** \[11 DESEMBER 2026\]

------------------------------------------------------------------------

## 1. Ringkasan Produk

HUJAN PROJECT merupakan platform website untuk memperkenalkan layanan
Event Organizer dan Creative Production kepada calon klien serta
mendukung pengelolaan informasi oleh administrator. Website yang menjadi
objek perancangan telah memiliki halaman publik dan halaman admin.

Berdasarkan tampilan yang diberikan, halaman admin saat ini menyediakan
menu Dashboard, Booking, Services, dan Projects. Dashboard menampilkan
ringkasan Total Booking, Pending, Diproses, Total Project, serta Booking
Terbaru. Halaman Services menyediakan formulir penambahan nama dan
deskripsi layanan. Halaman Projects menyediakan formulir penambahan nama
proyek, kategori event, dan URL gambar. Pada saat screenshot diambil,
daftar booking, layanan, dan project masih menampilkan keadaan kosong.

Pengembangan yang direncanakan berfokus pada penyempurnaan alur booking
online, pengelolaan data klien, penjadwalan dan progres event, serta
pelaporan. Dokumen ini membedakan fitur yang telah terlihat pada sistem
saat ini dengan fitur yang masih menjadi usulan pengembangan.

## 2. Latar Belakang

Calon klien membutuhkan informasi yang jelas mengenai layanan, hasil
pekerjaan, dan cara menghubungi atau mengajukan permintaan layanan Event
Organizer. Di sisi pengelola, permintaan dari calon klien perlu dicatat
dan ditindaklanjuti secara teratur. Informasi layanan dan portofolio
juga perlu diperbarui tanpa harus mengubah halaman website secara manual
setiap kali terdapat perubahan.

Website HUJAN PROJECT telah menyediakan halaman publik dan panel admin.
Oleh karena itu, pengembangan diarahkan untuk menjadikan website
tersebut sebagai platform informasi dan pengelolaan permintaan event
yang lebih terintegrasi.

## 3. Pernyataan Masalah

1.  Calon klien membutuhkan alur pengajuan booking yang jelas dan mudah
    diakses.
2.  Pengelola membutuhkan pencatatan permintaan booking dalam satu
    tempat.
3.  Pengelola membutuhkan data klien yang terstruktur agar komunikasi
    dan tindak lanjut lebih mudah.
4.  Pengelola membutuhkan pengelolaan jadwal dan progres pekerjaan
    event.
5.  Pengelola membutuhkan ringkasan dan laporan untuk memantau aktivitas
    layanan.

Pernyataan tersebut merupakan kebutuhan dan peluang pengembangan; bukan
klaim bahwa seluruh masalah tersebut telah terjadi atau telah diukur
pada operasional HUJAN PROJECT.

## 4. Tujuan Produk

### 4.1 Tujuan utama

Mengembangkan website HUJAN PROJECT menjadi platform digital yang
membantu calon klien mengenal layanan dan mengajukan booking, sekaligus
membantu admin mengelola permintaan serta informasi event.

### 4.2 Tujuan khusus

-   Menyediakan informasi layanan dan portofolio yang dapat dikelola
    admin.
-   Menyediakan formulir booking online dengan data kebutuhan acara.
-   Menyediakan daftar booking dan status tindak lanjut.
-   Menyediakan pengelolaan data klien.
-   Menyediakan pengelolaan jadwal dan progres event.
-   Menyediakan ringkasan dan laporan aktivitas booking.

## 5. Indikator Keberhasilan

Keberhasilan produk dapat dievaluasi melalui indikator berikut: - Calon
klien dapat mengirim formulir booking tanpa bantuan admin. - Setiap
booking yang valid tercatat dan dapat ditemukan di panel admin. - Admin
dapat memperbarui status booking. - Admin dapat menambah, mengubah, dan
menghapus data layanan serta proyek sesuai hak akses. - Admin dapat
menghubungkan booking dengan data klien dan jadwal event. - Dashboard
menampilkan angka yang konsisten dengan data booking dan project. -
Pengguna dapat mengakses website melalui browser desktop maupun
perangkat mobile.

Target angka seperti waktu respons, tingkat keberhasilan, atau jumlah
booking perlu ditentukan setelah pengujian awal dan pengumpulan data
operasional.

## 6. Target Pengguna dan Pemangku Kepentingan

  -----------------------------------------------------------------------
  Pengguna/Pemangku kepentingan       Kebutuhan
  ----------------------------------- -----------------------------------
  Calon klien                         Melihat layanan, portofolio, dan
                                      mengajukan booking

  Klien                               Mendapat informasi tindak lanjut
                                      dan status permintaan

  Admin HUJAN PROJECT                 Mengelola booking, layanan,
                                      project, klien, dan jadwal

  Pemilik/pengelola                   Memantau aktivitas dan laporan
                                      bisnis
  -----------------------------------------------------------------------

### 6.1 Persona ringkas: Calon Klien

Individu, komunitas, atau organisasi yang membutuhkan layanan acara
maupun produksi kreatif. Pengguna ingin memahami layanan, melihat contoh
pekerjaan, dan mengirim kebutuhan acara dengan praktis.

### 6.2 Persona ringkas: Admin

Petugas internal yang bertanggung jawab menerima permintaan, memeriksa
detail kebutuhan, menghubungi klien, memperbarui status, serta mengelola
konten website.

## 7. Ruang Lingkup Produk

### 7.1 Fitur yang telah terlihat pada website saat ini

  ---------------------------------------------------------------------------
  Modul                   Kemampuan yang terlihat     Status berdasarkan
                                                      bukti
  ----------------------- --------------------------- -----------------------
  Website publik          Halaman                     Telah tersedia; rincian
                          profil/layanan/portofolio   seluruh halaman perlu
                          website                     inventarisasi lebih
                                                      lanjut

  Admin Dashboard         Ringkasan Total Booking,    Menu dan komponen
                          Pending, Diproses, Total    tampak tersedia
                          Project, Booking Terbaru    

  Admin Booking           Halaman Manajemen Booking   Menu dan halaman
                                                      tersedia; screenshot
                                                      menunjukkan belum ada
                                                      booking

  Admin Services          Form nama layanan dan       Form tersedia;
                          deskripsi layanan           screenshot menunjukkan
                                                      belum ada layanan

  Admin Projects          Form nama project, kategori Form tersedia;
                          event, URL gambar           screenshot menunjukkan
                                                      belum ada project

  Admin access            Panel admin dan tombol      Tampilan tersedia;
                          Logout                      mekanisme autentikasi
                                                      perlu verifikasi teknis
  ---------------------------------------------------------------------------

Pengguna menyampaikan bahwa data Services dan Projects yang ditambahkan
tersimpan secara permanen dan tetap ada setelah halaman di-refresh.
Mekanisme penyimpanan, nama layanan database, dan struktur tabel belum
diverifikasi dalam dokumen ini.

### 7.2 Fitur pengembangan yang diusulkan

  -----------------------------------------------------------------------
  Modul                   Fitur usulan            Prioritas
  ----------------------- ----------------------- -----------------------
  Booking publik          Formulir permintaan     Must
                          layanan dan acara       

  Booking admin           Melihat detail,         Must
                          memfilter, dan          
                          memperbarui status      
                          booking                 

  Data klien              Menyimpan identitas dan Should
                          riwayat permintaan      
                          klien                   

  Jadwal event            Kalender/jadwal event   Should
                          dan penanggung jawab    

  Progres event           Tahapan persiapan,      Should
                          pelaksanaan, dan        
                          penyelesaian            

  Notifikasi              Konfirmasi penerimaan   Could
                          permintaan melalui      
                          email/WhatsApp          

  Laporan                 Rekap booking           Should
                          berdasarkan periode dan 
                          status                  

  Keuangan                Pencatatan              Could; perlu validasi
                          estimasi/penawaran dan  kebutuhan bisnis
                          pembayaran              
  -----------------------------------------------------------------------

### 7.3 Di luar ruang lingkup versi awal

-   Aplikasi mobile native Android/iOS.
-   Payment gateway dan pembayaran otomatis.
-   Sistem akuntansi lengkap.
-   Integrasi otomatis dengan seluruh platform media sosial.
-   Pelacakan lokasi real-time kru atau peralatan.

## 8. Alur Pengguna

### 8.1 Alur calon klien

1.  Membuka website HUJAN PROJECT.
2.  Melihat profil, layanan, dan portofolio.
3.  Memilih layanan yang dibutuhkan.
4.  Mengisi formulir booking dengan informasi kontak dan detail acara.
5.  Menyetujui pengiriman data.
6.  Mengirim permintaan booking.
7.  Menerima pemberitahuan bahwa permintaan telah diterima.
8.  Menunggu admin menghubungi untuk klarifikasi dan tindak lanjut.

### 8.2 Alur admin

1.  Admin membuka halaman admin dan melakukan autentikasi.
2.  Admin melihat ringkasan dashboard.
3.  Admin membuka daftar booking.
4.  Admin memeriksa kebutuhan dan data kontak calon klien.
5.  Admin menghubungi calon klien jika diperlukan.
6.  Admin memperbarui status booking.
7.  Jika disepakati, admin membuat/menautkan data event dan jadwal.
8.  Admin memperbarui progres hingga event selesai.
9.  Admin melihat laporan.

### 8.3 Diagram alur booking

``` mermaid
flowchart TD
    A[Calon klien membuka website] --> B[Melihat layanan dan portofolio]
    B --> C[Memilih layanan]
    C --> D[Mengisi formulir booking]
    D --> E{Validasi data}
    E -- Tidak valid --> D
    E -- Valid --> F[Booking tersimpan]
    F --> G[Admin melihat booking]
    G --> H[Admin menghubungi calon klien]
    H --> I{Hasil tindak lanjut}
    I -- Perlu klarifikasi --> H
    I -- Disetujui --> J[Booking diproses menjadi event]
    I -- Tidak dilanjutkan --> K[Status ditutup/ditolak]
    J --> L[Pengelolaan jadwal dan progres]
    L --> M[Event selesai]
```

## 9. Kebutuhan Fungsional

  --------------------------------------------------------------------------
  ID                Kebutuhan         Deskripsi            Prioritas
  ----------------- ----------------- -------------------- -----------------
  FR-01             Menampilkan       Sistem menampilkan   Must
                    informasi website profil dan informasi 
                                      HUJAN PROJECT        

  FR-02             Menampilkan       Pengunjung dapat     Must
                    layanan           melihat daftar       
                                      layanan              

  FR-03             Menampilkan       Pengunjung dapat     Must
                    portofolio        melihat              
                                      project/portofolio   

  FR-04             Mengirim booking  Calon klien dapat    Must
                                      mengirim formulir    
                                      booking              

  FR-05             Validasi booking  Sistem memeriksa     Must
                                      kolom wajib dan      
                                      format data          

  FR-06             Menyimpan booking Sistem menyimpan     Must
                                      permintaan booking   
                                      secara persisten     

  FR-07             Login admin       Admin harus          Must
                                      terautentikasi       
                                      sebelum mengakses    
                                      fungsi pengelolaan   

  FR-08             Melihat dashboard Admin melihat        Must
                                      ringkasan booking    
                                      dan project          

  FR-09             Mengelola booking Admin dapat melihat  Must
                                      detail dan           
                                      memperbarui status   
                                      booking              

  FR-10             Mengelola layanan Admin dapat          Must
                                      menambah, mengubah,  
                                      dan menghapus        
                                      layanan              

  FR-11             Mengelola project Admin dapat          Must
                                      menambah, mengubah,  
                                      dan menghapus        
                                      project              

  FR-12             Mengelola klien   Admin dapat melihat  Should
                                      dan memperbarui data 
                                      klien                

  FR-13             Mengelola jadwal  Admin dapat membuat  Should
                                      dan mengubah jadwal  
                                      event                

  FR-14             Memantau progres  Admin dapat          Should
                                      memperbarui tahapan  
                                      pengerjaan event     

  FR-15             Membuat laporan   Admin dapat          Should
                                      melihat/mengunduh    
                                      rekap booking        

  FR-16             Notifikasi        Sistem mengirim      Could
                                      pemberitahuan        
                                      penerimaan booking   
  --------------------------------------------------------------------------

Fitur tambah/edit/hapus pada layanan dan project perlu diuji lebih
lanjut. Screenshot yang tersedia secara langsung memperlihatkan formulir
penambahan, bukan seluruh operasi CRUD.

## 10. Kebutuhan Non-Fungsional

  -----------------------------------------------------------------------
  ID                      Kategori                Kebutuhan
  ----------------------- ----------------------- -----------------------
  NFR-01                  Usability               Antarmuka mudah
                                                  dipahami oleh calon
                                                  klien dan admin

  NFR-02                  Responsive              Tampilan menyesuaikan
                                                  desktop, tablet, dan
                                                  ponsel

  NFR-03                  Performance             Halaman dan data utama
                                                  dimuat secara efisien

  NFR-04                  Security                Halaman dan API admin
                                                  dilindungi autentikasi
                                                  dan otorisasi

  NFR-05                  Data integrity          Data booking dan event
                                                  divalidasi sebelum
                                                  disimpan

  NFR-06                  Availability            Website dapat diakses
                                                  selama layanan hosting
                                                  tersedia

  NFR-07                  Maintainability         Struktur kode dan
                                                  dokumentasi mudah
                                                  dipelihara

  NFR-08                  Compatibility           Mendukung browser
                                                  modern

  NFR-09                  Privacy                 Data pribadi klien
                                                  hanya digunakan untuk
                                                  kebutuhan layanan dan
                                                  dibatasi aksesnya

  NFR-10                  Backup                  Data penting memiliki
                                                  prosedur pencadangan
                                                  dan pemulihan
  -----------------------------------------------------------------------

## 11. Aturan Bisnis

1.  Booking yang dikirim calon klien berstatus awal **Pending**.
2.  Admin bertanggung jawab memeriksa dan menindaklanjuti booking.
3.  Status **Diproses** digunakan ketika permintaan sedang ditangani.
4.  Status akhir seperti Disetujui, Ditolak, atau Selesai perlu
    disepakati oleh pemilik produk sebelum implementasi.
5.  Booking tidak otomatis dianggap sebagai kontrak atau konfirmasi
    final sebelum ada persetujuan dari HUJAN PROJECT.
6.  Hanya admin terautentikasi yang dapat mengelola data internal.
7.  Data layanan dan project yang ditampilkan ke publik harus berasal
    dari data yang dikelola admin.

## 12. Acceptance Criteria

-   Form booking menolak pengiriman jika kolom wajib belum valid.
-   Booking yang berhasil dikirim muncul di daftar admin.
-   Admin dapat membuka detail booking dan memperbarui status.
-   Perubahan status tercermin pada dashboard.
-   Data layanan dan project yang disimpan tetap tersedia setelah
    halaman dimuat ulang.
-   Pengunjung tidak dapat mengakses fungsi admin tanpa autentikasi yang
    sah.
-   Tampilan inti dapat digunakan pada desktop dan ponsel.
-   Pesan sukses dan gagal ditampilkan dengan jelas.

## 13. Asumsi, Batasan, dan Hal yang Perlu Diverifikasi

### Asumsi

-   Website saat ini menggunakan HTML, CSS, dan JavaScript biasa
    (Vanilla JavaScript), berdasarkan keterangan pemilik proyek.
-   Data Services dan Projects tersimpan secara permanen setelah
    refresh, berdasarkan keterangan pemilik proyek.
-   Pengembangan dilakukan bertahap tanpa menghilangkan fungsi website
    yang sudah tersedia.

### Batasan informasi

-   Teknologi penyimpanan/database saat ini belum diidentifikasi.
-   Teknologi backend dan mekanisme autentikasi saat ini belum
    diverifikasi.
-   Struktur data booking dan perilaku setiap tombol admin belum
    diperiksa melalui source code.
-   Screenshot menunjukkan data kosong pada saat pengambilan gambar; hal
    ini tidak membuktikan bahwa fitur tidak berfungsi.

### Verifikasi lanjutan

-   Memeriksa repository/source code.
-   Mengidentifikasi database dan API yang digunakan saat ini.
-   Menguji proses booking dari halaman publik hingga masuk ke admin.
-   Menguji autentikasi, hak akses, dan validasi.
-   Mengonfirmasi definisi status booking kepada pemilik produk.

## 14. Rencana Tahapan Pengembangan

  Tahap   Aktivitas                     Hasil
  ------- ----------------------------- ------------------------------------
  1       Audit website dan kebutuhan   Daftar fitur dan gap
  2       Penyempurnaan booking         Form dan alur booking terintegrasi
  3       Pengelolaan klien             Data klien dan riwayat
  4       Manajemen event               Jadwal dan progres
  5       Laporan dan notifikasi        Rekap dan pemberitahuan
  6       Pengujian dan rilis           Sistem tervalidasi

## 15. Persetujuan Dokumen

  Peran              Nama                        Tanggal       Tanda tangan
  ------------------ --------------------------- ------------- --------------
  Penyusun           \[Nama Mahasiswa\]          \[Tanggal\]   
  Dosen/Pembimbing   \[Nama Dosen\]              \[Tanggal\]   
  Pemilik Produk     \[Nama Penanggung Jawab\]   \[Tanggal\]   

------------------------------------------------------------------------

**Akhir Dokumen PRD**
