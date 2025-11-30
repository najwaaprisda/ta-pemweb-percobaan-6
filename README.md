# Tugas Akhir Judul 6 - Praktikum Pemrograman Web

## Tujuan & Ringkasan Project
Aplikasi ini dibuat untuk menampilkan informasi cuaca harian serta prakiraan beberapa hari ke depan. Semua data cuaca disimulasikan menggunakan objek data lokal, sehingga aplikasi dapat berjalan tanpa internet atau API cuaca eksternal.

Dashboard menyediakan antarmuka yang modern, responsif, dan mudah digunakan untuk menampilkan data cuaca berbagai kota di Indonesia.

## Fitur Utama

* Pencarian kota lengkap dengan fitur autocomplete yang menampilkan daftar kota Indonesia.
* Informasi cuaca lengkap seperti temperatur, kondisi cuaca, kelembapan, tekanan, visibilitas, dan kecepatan angin.
* Prakiraan 5 hari dengan ikon dan pembagian suhu minimum–maksimum.
* Daftar kota favorit yang tersimpan otomatis di localStorage dan dapat dipilih kapan saja.
* Mode gelap/terang yang dapat diganti melalui tombol tema.
* Pengaturan satuan suhu (°C / °F).
* Tombol Refresh untuk memperbarui data secara manual serta auto refresh setiap 5 menit.
* Indikator loading saat data diperbarui dan pesan error saat kota tidak ditemukan.

## Teknologi yang Digunakan

* HTML5 untuk struktur UI
* CSS3
* JavaScript DOM API
* LocalStorage untuk menyimpan favorit
* Font Awesome Icons untuk ikon cuaca

## Tampilan Web
<img width="1902" height="1005" alt="image" src="https://github.com/user-attachments/assets/607152a9-30e4-4cf4-89db-56bd9d7e6950" />

### Dashboard menampilkan:
* Cuaca utama
* Informasi detail
* Prakiraan 5 hari
* Daftar kota favorit
* Kontrol tema dan unit suhu

## Cara Menjalankan
  1. Buka file index.html di browser (Chrome/Firefox/Edge).
  2. Ketik nama kota pada kolom pencarian untuk memilih lokasi cuaca.
  3. Gunakan tombol di bagian header untuk mengganti tema, satuan suhu, dan memperbarui data.
  4. Pilih atau klik kota favorit untuk melihat cuacanya.


## Catatan Tambahan
* Data cuaca bersifat statis dan tidak berasal dari API online.
* Favorit tersimpan di browser melalui localStorage.
* Tampilan ramah perangkat mobile (responsive).
