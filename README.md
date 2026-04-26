# Toko CRUD (Flutter)

Project ini merupakan implementasi sederhana konsep CRUD (Create, Read, Update, Delete) menggunakan Flutter. Tujuan utama dari project ini adalah untuk memahami bagaimana pengelolaan data dilakukan pada aplikasi berbasis mobile/web menggunakan state lokal.

## Deskripsi

Project ini menampilkan daftar data produk yang dapat ditambahkan, diubah, dan dihapus. Setiap data produk terdiri dari nama, harga, dan gambar yang diambil dari URL.

Data yang digunakan masih bersifat sementara (in-memory) dan tidak disimpan ke dalam database, sehingga akan kembali ke kondisi awal saat project dijalankan ulang.

## Fitur

* Menambahkan data produk
* Mengubah data produk
* Menghapus data produk
* Menampilkan gambar dari URL
* Pengelolaan state menggunakan StatefulWidget

## Tampilan Output

Berikut merupakan hasil output dari project yang telah dijalankan:

<img width="627" height="988" alt="Screenshot 2026-04-26 183739" src="https://github.com/user-attachments/assets/712bc691-853a-4e30-9bbc-3fc5774f115d" />
<img width="627" height="988" alt="Screenshot 2026-04-26 184138" src="https://github.com/user-attachments/assets/450ca97a-5815-4e62-83ae-7bb121d03143" />
<img width="627" height="988" alt="Screenshot 2026-04-26 184134" src="https://github.com/user-attachments/assets/7a28a494-1d84-4533-b5e8-3e9f857b2e00" />


Keterangan:

* Halaman utama menampilkan daftar produk
* Terdapat tombol untuk menambah data
* Setiap item memiliki fitur edit dan hapus
* Form digunakan untuk proses input dan update data

## Struktur Data

Struktur data yang digunakan:

* Nama produk
* Harga produk
* URL gambar

## Cara Menjalankan

1. Pastikan Flutter sudah terpasang
2. Jalankan perintah berikut:

```bash id="k2w9pl"
flutter pub get
flutter run
```

## Catatan

* Project ini belum menggunakan database
* Data masih disimpan secara lokal (state)
* Dapat dikembangkan lebih lanjut menggunakan database seperti SQLite atau Firebase

## Pengembang

Nama: (isi sesuai nama)
