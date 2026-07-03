# REIYA Beauty POS

POS PHP–MySQL untuk toko skincare dan beauty dengan katalog bertingkat:

1. **Pilih jenis produk** — Bedak, Foundation, Lipstik, Serum, Sunscreen, atau Facial Wash.
2. **Pilih merek** — misalnya Wardah, Make Over, Emina, Hanasui, Skintific, atau Azarine.
3. **Pilih shade/varian** — produk yang dipilih baru ditambahkan ke keranjang.

Fitur transaksi, stok otomatis, dashboard pemasukan, download nota, cetak nota, dan kirim nota melalui WhatsApp tetap tersedia.

## Desain antarmuka

Tampilan tetap mengikuti desain awal Elegant POS: sidebar hijau tua, latar abu-abu muda, panel putih, kartu produk membulat, dan tombol hijau. Perubahannya hanya pada alur katalog bertingkat **jenis produk → merek → shade/varian**.

## Menjalankan versi terbaru dari project lama

1. Cadangkan folder project dan database lama terlebih dahulu.
2. Salin folder `POSREIYA` ini ke `htdocs` XAMPP.
3. Nyalakan **Apache** dan **MySQL**.
4. Pastikan konfigurasi database pada `config.php` benar.
5. Buka:

   `http://localhost/POSREIYA/setup.php`

6. Klik **Migrasi dan Tambahkan Data Skincare**.
7. Setelah berhasil, buka:

   `http://localhost/POSREIYA/`

`setup.php` akan menambahkan kolom `brand` dan `variant` jika database masih memakai struktur lama. Enam produk demo bakery bawaan versi sebelumnya dinonaktifkan, sedangkan transaksi lama tetap dipertahankan.

## Instalasi database baru

Database dapat dibuat melalui phpMyAdmin dengan mengimpor `database.sql`. Konfigurasi default:

```php
'host' => 'localhost',
'name' => 'elegant_pos',
'user' => 'root',
'pass' => '',
```

## Mode demo tanpa database

Buka:

`http://localhost/POSREIYA/index.php?demo=1`

Tampilan tahap tertentu juga dapat dibuka langsung:

- Jenis produk: `index.php?demo=1`
- Merek Bedak: `index.php?demo=1&category=Bedak`
- Varian Wardah Bedak: `index.php?demo=1&category=Bedak&brand=Wardah`

## Menambah produk

Pada menu **Produk Beauty** atau tombol **+ Produk**, isi:

- Nama produk
- SKU unik
- Jenis produk
- Merek
- Shade/jenis/ukuran
- Harga
- Stok
- Foto produk

Produk baru otomatis masuk ke kelompok jenis dan merek yang sesuai.

## Nota digital dan WhatsApp

Sesudah transaksi tersimpan, tersedia pilihan:

- Download nota PDF
- Cetak nota melalui printer biasa atau thermal
- Kirim ringkasan dan tautan nota melalui WhatsApp

Untuk nota online, isi `base_url` di `config.php` setelah aplikasi diunggah ke hosting.

## Catatan data contoh

Nama, shade, harga, dan stok pada produk skincare adalah data contoh antarmuka dan dapat diedit melalui menu Produk.
