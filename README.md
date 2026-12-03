# Praktikum PBO Pertemuan 10: Final dan Friend dalam PHP

Kumpulan kode praktikum Pemrograman Berorientasi Objek (PBO) tentang keyword `final` dan alternatif `friend` pada PHP.

| Komponen | Keterangan |
| --- | --- |
| Nama | Diandras Rio Triasmoro |
| NIM | 2530521062 |
| Kelas | 3TIC |
| Bahasa | PHP 8+ |
| Tools | XAMPP, Visual Studio Code |
| Penyimpanan | Tanpa database |

## Tujuan

- Memahami Final Class dan Final Method
- Membatasi inheritance dan overriding
- Menggabungkan `final` dengan polymorphism
- Memahami Friend dan alternatifnya di PHP lewat public method
- Menganalisis pesan kesalahan PHP

## Struktur Folder

```
PBO10_Final_Friend/
├── Eksperimen/
│   ├── 01_class_biasa.php
│   ├── 02_final_class.php
│   ├── 03_final_method.php
│   ├── 04_final_polymorphism.php
│   ├── 05_private_access.php
│   ├── 06_friend_alternatif.php
│   ├── 07_integrasi_mahasiswa.php
│   └── Eksperimen Lanjutan/
│       ├── 01_class_biasa.php
│       ├── 02_final_class.php
│       ├── 03_final_method.php
│       ├── 04_final_polymorphism.php
│       ├── 05_private_access.php
│       ├── 06_friend_alternatif.php
│       ├── 07_uji1_override_getnim.php
│       └── 07_uji2_warisi_laporan.php
└── Tugas Mandiri/
    └── 08_tugas_pegawai.php
```

- **Eksperimen**: kode praktikum dari modul.
- **Eksperimen Lanjutan**: modifikasi kode untuk mengamati perubahan output dan pesan error.
- **Tugas Mandiri**: program data pegawai.

## Daftar File

| File | Isi |
| --- | --- |
| `01_class_biasa.php` | Inheritance dan overriding |
| `02_final_class.php` | Final Class: pembatasan inheritance |
| `03_final_method.php` | Final Method: pembatasan overriding |
| `04_final_polymorphism.php` | Final dan polymorphism |
| `05_private_access.php` | Pembatasan akses property private |
| `06_friend_alternatif.php` | Alternatif Friend lewat getter |
| `07_integrasi_mahasiswa.php` | Integrasi semua konsep |
| `07_uji1_override_getnim.php` | Pengujian error: override Final Method `getNim()` |
| `07_uji2_warisi_laporan.php` | Pengujian error: mewariskan Final Class `LaporanMahasiswa` |
| `08_tugas_pegawai.php` | Tugas mandiri: data pegawai |

## Cara Menjalankan

1. Aktifkan Apache lewat XAMPP Control Panel (MySQL tidak diperlukan).
2. Salin folder ini ke `C:\xampp\htdocs\PBO10_Final_Friend`.
3. Buka di browser sesuai lokasi file:

```
http://localhost/PBO10_Final_Friend/Eksperimen/01_class_biasa.php
http://localhost/PBO10_Final_Friend/Eksperimen/Eksperimen%20Lanjutan/02_final_class.php
http://localhost/PBO10_Final_Friend/Tugas%20Mandiri/08_tugas_pegawai.php
```

Spasi pada nama folder ditulis `%20` di alamat browser.

Setiap file berdiri sendiri. Beberapa nama class dipakai ulang di banyak file, jadi file tidak boleh digabung.

## Hasil yang Diharapkan

### Eksperimen

| File | Output |
| --- | --- |
| `01` | `Mobil sedang berjalan` |
| `02` | `Kendaraan sedang berjalan` |
| `03` | `Mahasiswa wajib mengikuti ujian.` lalu `Mahasiswa mengikuti organisasi.` |
| `04` | Hewan bernapas, lalu suara Kucing, Anjing, dan Ayam |
| `05` | `Nama : Andi` dan `Nilai : 85` |
| `06` | `Nama : Andi` dan `Nilai : 90` |
| `07` | Tabel UKT: Andi Rp5.000.000, Siti Rp3.000.000, Budi Rp5.000.000 |

### Eksperimen Lanjutan

| File | Output |
| --- | --- |
| `01` | `Kendaraan sedang berjalan` (method `Mobil` dihapus) |
| `02` | Fatal error: `Class Mobil cannot extend final class Kendaraan` |
| `03` | Fatal error: `Cannot override final method Mahasiswa::peraturan()` |
| `04` | Output awal ditambah `Moooo!` dari class `Sapi` |
| `05` | Fatal error: `Cannot access private property Mahasiswa::$nilai` |
| `06` | Fatal error: `Cannot access private property Mahasiswa::$nilai` |
| `07_uji1` | Fatal error: `Cannot override final method Mahasiswa::getNim()` |
| `07_uji2` | Fatal error: `Class LaporanBaru cannot extend final class LaporanMahasiswa` |

File di folder Eksperimen Lanjutan memang dibuat untuk memicu error. Itu bagian dari pengujian, bukan kesalahan kode.

### Tugas Mandiri

| File | Output |
| --- | --- |
| `08` | Tabel gaji: Andi Rp6.000.000, Siti Rp4.000.000, Budi Rp6.000.000 |

## Ringkasan Konsep

- **Final Class**: tidak bisa diwariskan, tetapi tetap bisa dibuat objeknya.
- **Final Method**: tidak bisa di-override, tetapi bisa dipanggil child class.
- **Friend**: hak akses khusus ke anggota private/protected. PHP tidak punya keyword ini. Getter public menjadi alternatif, tetapi terbuka untuk semua class, bukan satu class tertentu.
