# Aplikasi Administrasi Warga
## Kampung Gedong RT 03 / RW 02

Aplikasi administrasi warga berbasis web untuk membantu pengelolaan data kependudukan, Kartu Keluarga, Unit Hunian, pemeriksaan data, surat administrasi, laporan, dan kebutuhan administrasi lingkungan RT.

Aplikasi ini dikembangkan untuk mendukung pengelolaan administrasi warga secara lebih terstruktur, mudah diperbarui, dan dapat digunakan melalui komputer maupun perangkat mobile.

---

## 🌐 Akses Aplikasi

**Website:**

https://kampunggedongrt3rw2.github.io/KampungGedongRT3RW2/

Aplikasi dapat diakses melalui browser pada:

- 💻 Komputer / Laptop
- 📱 Smartphone Android
- 📱 Smartphone iPhone / iPad

---

## 🏘️ Lingkup Aplikasi

Aplikasi saat ini mencakup beberapa modul utama:

### 1. Ringkasan / Dashboard

Menampilkan informasi ringkas mengenai kondisi data warga dan administrasi RT, antara lain:

- Total warga
- Warga aktif
- Warga pindah
- Warga meninggal dunia
- Kepala keluarga
- Kartu Keluarga
- Status rumah
- Statistik warga
- Akses cepat ke berbagai modul

---

### 2. Data Warga

Digunakan untuk mengelola data warga secara terpusat.

Data yang dikelola antara lain:

- NIK
- Nama
- Jenis kelamin
- Tempat dan tanggal lahir
- Agama
- Pendidikan
- Pekerjaan
- Status perkawinan
- Hubungan keluarga
- Status warga
- Status Domisili RT
- Nomor HP
- Nomor KK
- Alamat domisili
- Status rumah
- Unit hunian

Tersedia pencarian dan filter data untuk memudahkan pemeriksaan dan pengelolaan warga.

---

### 3. Kartu Keluarga

Digunakan untuk mengelola data Kartu Keluarga dan hubungan warga dengan KK.

Fitur meliputi:

- Daftar Kartu Keluarga
- Kepala Keluarga
- Anggota keluarga
- Status KK
- Status rumah
- Unit hunian
- Pencarian dan filter
- Reset filter
- Cetak Kartu Keluarga
- Ekspor Excel
- PDF

Data hubungan keluarga mengacu pada data Kartu Keluarga fisik sebagai sumber utama.

---

### 4. Unit Hunian

Digunakan untuk mengelola data rumah atau unit hunian warga.

Setiap unit hunian memiliki identitas tersendiri, misalnya:

`UH-001`, `UH-002`, `UH-003`, dan seterusnya.

Unit Hunian digunakan untuk menghubungkan:

**Rumah fisik → Unit Hunian → KK → Warga**

Identitas Unit Hunian tidak bergantung pada nomor rumah formal karena kondisi nomor rumah di lingkungan dapat berbeda-beda dan tidak selalu tersedia.

---

### 5. Import Data

Digunakan untuk membantu memasukkan data warga secara terstruktur.

Sistem memiliki pemeriksaan integritas untuk membantu mencegah masalah seperti:

- NIK ganda
- NIK yang sudah terdapat di aplikasi
- Data KK
- Hubungan warga dengan KK
- Integritas data hasil import

---

### 6. Pemeriksaan & Perbaikan Data

Digunakan untuk melakukan pemeriksaan kualitas data warga.

Sistem membantu menemukan data yang:

- Belum lengkap
- Belum ditentukan
- Tidak sesuai pilihan standar
- Membutuhkan perbaikan

Perbaikan dapat dilakukan secara langsung dan hasil pemeriksaan diperbarui setelah penyimpanan.

---

### 7. Laporan

Menyediakan berbagai kebutuhan pelaporan administrasi warga dan data RT.

---

### 8. Surat Administrasi

Aplikasi menyediakan pembuatan surat administrasi RT.

Jenis surat yang tersedia antara lain:

#### Surat Pengantar

Digunakan untuk kebutuhan administrasi warga yang memerlukan pengantar dari RT.

#### Surat Keterangan

Meliputi:

- Keterangan Kematian
- Keterangan Kelahiran
- Belum Memiliki KTP
- Keterangan Umum / Lainnya

Beberapa data surat dapat diisi secara otomatis berdasarkan data warga dan Kartu Keluarga.

---

## 📱 Dukungan Mobile

Aplikasi telah disesuaikan untuk penggunaan pada smartphone.

Antarmuka mobile mencakup:

- Data Warga
- Kartu Keluarga
- Unit Hunian
- Import Data
- Laporan
- Pemeriksaan Data
- Surat Pengantar
- Surat Keterangan

Tampilan dirancang agar pencarian, filter, tabel, formulir, dan preview surat tetap nyaman digunakan pada layar kecil.

---

## 🖨️ Cetak & Ekspor

Beberapa data dapat digunakan untuk kebutuhan dokumentasi dan administrasi, termasuk:

- Cetak
- PDF
- Excel

Khusus cetak Kartu Keluarga, layout telah disesuaikan untuk kertas A4 dengan tampilan yang mudah dibaca.

---

## 🔐 Sistem & Data

Aplikasi menggunakan:

**Frontend**
- HTML
- CSS
- JavaScript

**Application Engine / Backend**
- Google Apps Script

**Database**
- Google Spreadsheet

**Web Layer**
- GitHub Pages

Arsitektur aplikasi:

```text
Domain / Website
       ↓
GitHub Pages
       ↓
Aplikasi Google Apps Script
       ↓
Google Spreadsheet
```

GitHub Pages berfungsi sebagai lapisan web untuk mengakses aplikasi.

Data utama tetap dikelola melalui Google Spreadsheet dan aplikasi Google Apps Script.

---

## 🔄 Pembaruan Aplikasi

Pengembangan aplikasi dilakukan secara bertahap melalui beberapa tahap pengujian.

Setiap perubahan yang telah dinyatakan **LULUS** dipertahankan sebagai baseline agar perubahan berikutnya tidak merusak fungsi yang telah stabil.

Prinsip pengembangan:

- Mempertahankan fitur yang sudah lulus
- Perubahan dilakukan secara minimal dan terarah
- Tidak melakukan perubahan data secara otomatis tanpa dasar
- Tidak mengulang migrasi data yang telah selesai
- Setiap tahap penting dilakukan pengujian sebelum digunakan

---

## 📌 Status

**Aplikasi Administrasi Warga Kampung Gedong RT 03 / RW 02**

Status pengembangan:

**R-9E — Final / Stabil**

Integrasi GitHub Pages:

**FINAL LULUS**

Penggunaan mobile:

**FINAL LULUS**

---

## 👨‍💻 Repository

Repository ini digunakan sebagai web layer / wrapper untuk mengakses aplikasi administrasi warga.

Aplikasi utama berjalan melalui Google Apps Script dan menggunakan Google Spreadsheet sebagai basis data.

Perubahan pada aplikasi utama tidak selalu memerlukan perubahan pada repository GitHub.

---

## 📄 Catatan

Repository ini tidak dimaksudkan sebagai tempat penyimpanan database warga.

Data kependudukan dan data administrasi warga dikelola pada sistem aplikasi dan database yang terhubung secara terpisah.

Mohon tidak melakukan perubahan pada file aplikasi tanpa memahami hubungan antara GitHub Pages, Google Apps Script, dan database aplikasi.

---

## 🏡 Kampung Gedong RT 03 / RW 02

**Sistem Administrasi Warga**

Mendukung administrasi lingkungan yang lebih tertata, terintegrasi, dan mudah digunakan.
