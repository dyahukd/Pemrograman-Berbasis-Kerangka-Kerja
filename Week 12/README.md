# Week 12 - ShopEase

Week 12 merupakan pengembangan lanjutan dari aplikasi **ShopEase** berbasis **CodeIgniter 4** dengan fokus pada implementasi operasi **CRUD (Create, Read, Update, Delete)**. Pada minggu ini, aplikasi dikembangkan dengan menambahkan dan menyempurnakan fitur pengelolaan data toko, alamat pelanggan, kategori, produk, serta pesanan.

Implementasi CRUD diterapkan untuk mendukung proses penambahan, penampilan, perubahan, dan penghapusan data sehingga pengelolaan toko online dapat dilakukan dengan lebih terstruktur.

## Fitur Utama

- **Customer:** Mengelola buku alamat (CRUD), menentukan alamat utama, melihat perubahan harga produk di keranjang, menyetujui harga terbaru, serta melihat riwayat status pesanan.
- **Admin:** Mengelola pengaturan toko, rekening pembayaran, kategori, produk unggulan, serta memantau riwayat dan keseluruhan pesanan.
- **Warehouse:** Mengakses antrean pengiriman dan menangani pesanan sesuai dengan hak akses yang diberikan.
- **Toko Online:** Menampilkan produk unggulan melalui carousel pada halaman beranda serta mendukung tampilan panel yang responsif.

## Cara Menjalankan

1. Pastikan **XAMPP (Apache dan MySQL)** serta **Composer** sudah terpasang.
2. Jalankan Apache dan MySQL melalui XAMPP.
3. Buat database dengan nama `shopease` melalui phpMyAdmin.
4. Buka terminal pada folder project `shopease`, kemudian jalankan:

   ```
   composer install
   ```

5. Sesuaikan konfigurasi database pada `.env` atau `app/Config/Database.php` jika diperlukan.
6. Jalankan migrasi database:

   ```
   php spark migrate
   ```

7. Jalankan aplikasi:

   ```
   php spark serve --port 8080
   ```

8. Buka aplikasi melalui browser:

   `http://localhost:8080`
