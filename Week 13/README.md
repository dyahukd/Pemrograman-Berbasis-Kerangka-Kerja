
# Week 13 - Laravel Installation & Hello World

## Pemrograman Berbasis Kerangka Kerja (PBKK)

## Deskripsi

Pada pertemuan ke-13, materi perkuliahan membahas Laravel sebagai framework PHP yang menerapkan arsitektur Model-View-Controller (MVC).

Pada tugas ini, saya melakukan instalasi Laravel dan membuat aplikasi web sederhana melalui latihan Hello World dan Halo Bro. Latihan ini bertujuan untuk memahami penggunaan Router, Controller, dan View pada Laravel.

## Teknologi yang Digunakan

| Teknologi | Versi |
|---|---|
| PHP | 8.2.12 |
| Composer | 2.11.3 |
| Laravel Installer | 5.33.0 |
| Laravel Framework | 12.74.0 |
| Code Editor | Visual Studio Code |
| Operating System | Windows |

## 1. Instalasi Laravel

### Pengecekan PHP dan Composer

Memastikan PHP dan Composer telah terinstal menggunakan perintah:

```bash
php -v
composer -V
```

![PHP dan Composer](screenshots/01-php-composer.png)

### Instalasi Laravel Installer

```bash
composer global require laravel/installer
laravel --version
```

Pada proses instalasi, terdapat kendala karena ekstensi ZIP pada PHP belum aktif. Permasalahan tersebut diselesaikan dengan mengaktifkan `extension=zip` pada file `php.ini`.

Setelah ekstensi ZIP diaktifkan, instalasi Laravel Installer berhasil dilakukan.

![Laravel Installer](screenshots/02-laravel-installer.png)

### Membuat Project Laravel

```bash
composer create-project laravel/laravel week-13 "12.*"
```

![Create Project](screenshots/03-create-project.png)

Project kemudian diberi nama akhir `Week 13`.

Untuk mengetahui versi Laravel Framework, digunakan perintah:

```bash
php artisan --version
```

![Laravel Framework](screenshots/04-laravel-framework-version.png)

### Menjalankan Laravel

```bash
php artisan serve
```

Aplikasi dapat diakses melalui:

http://127.0.0.1:8000

![Laravel Welcome Page](screenshots/05-laravel-welcome.png)

## 2. Latihan Hello World

Latihan pertama dilakukan dengan memodifikasi file `routes/web.php` agar halaman utama menampilkan tulisan Hello, World!

```php
Route::get('/', function () {
    return '<h1>Hello, World!</h1>';
});
```

### Source Code

![Hello World Code](screenshots/07-web.php-hello-world.png)

### Hasil

![Hello World](screenshots/06-hello-world.png)

## 3. Latihan Halo Bro - Router

Routing digunakan untuk menghubungkan URL dengan fungsi yang akan dijalankan ketika pengguna mengakses halaman tertentu.

Pada latihan ini, ditambahkan route `/halo` pada file `routes/web.php`.

```php
Route::get('/halo', function () {
    return 'Halo, bro';
});
```

### Source Code

![Router Code](screenshots/08-web.php-halo-bro.png)

### Hasil

Halaman dapat diakses melalui:

http://127.0.0.1:8000/halo

![Halo Bro](screenshots/09-halo-bro.png)

## 4. Latihan Halo Bro - Controller

Controller digunakan untuk menangani request dan mengatur respons yang diberikan kepada pengguna.

Controller dibuat menggunakan perintah:

```bash
php artisan make:controller SiteController
```

![Create Controller](screenshots/10-create-controller.png)

Pada file `app/Http/Controllers/SiteController.php`, ditambahkan method berikut:

```php
public function haloJuga()
{
    return 'halo juga, bro';
}
```

![Site Controller](screenshots/11-sitecontroller.png)

Selanjutnya, Controller dihubungkan dengan Router melalui file `routes/web.php`.

```php
use App\Http\Controllers\SiteController;

Route::get('/halo-juga', [SiteController::class, 'haloJuga']);
```

![Controller Routing](screenshots/12-web.php-sitecontroller.png)

### Hasil

Halaman dapat diakses melalui:

http://127.0.0.1:8000/halo-juga

![Halo Juga Bro](screenshots/13-halo-juga-bro.png)

## 5. Latihan Halo Bro - View

View digunakan untuk memisahkan kode tampilan dari logika Controller.

Pada latihan ini, dibuat file `resources/views/halo_juga.blade.php` dengan struktur HTML berikut:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Halo Bro Laravel</title>
</head>
<body>
    halo juga, bro
</body>
</html>
```

![Blade View](screenshots/14-halo_juga-blade.png)

Method `haloJuga()` pada SiteController kemudian dimodifikasi menjadi:

```php
public function haloJuga()
{
    return view('halo_juga');
}
```

![Controller View](screenshots/15-site-controller.png)

### Hasil

![Halo Juga View](screenshots/16-halo-juga-bro-view.png)

Struktur HTML yang dihasilkan dapat diperiksa melalui View Page Source menggunakan Ctrl + U pada browser.

![View Page Source](screenshots/17-ctrl-u-halo-juga-bro-view.png)

## 6. Pengujian Routing

Untuk memastikan seluruh route telah terdaftar, digunakan perintah:

```bash
php artisan route:list
```

![Route List](screenshots/18-route-list.png)

### Hasil Pengujian

| URL | Output | Implementasi | Status |
|---|---|---|---|
| `/` | Hello, World! | Router | Berhasil |
| `/halo` | Halo, bro | Router | Berhasil |
| `/halo-juga` | halo juga, bro | Controller dan View | Berhasil |

## 7. Alur Kerja Aplikasi

### Hello World dan Halo Bro

```text
Browser -> Router -> Closure Function -> Response
```

### Halo Juga Bro

```text
Browser -> Router -> Controller -> View -> Response
```

## 8. Cara Menjalankan Project

Clone repository:

```bash
git clone https://github.com/dyahukd/Pemrograman-Berbasis-Kerangka-Kerja.git
```

Masuk ke folder project:

```bash
cd Pemrograman-Berbasis-Kerangka-Kerja
cd "Week 13"
```

Instalasi dependency:

```bash
composer install
```

Membuat file konfigurasi environment pada PowerShell:

```powershell
Copy-Item .env.example .env
```

Generate application key:

```bash
php artisan key:generate
```

Menyiapkan database SQLite bawaan:

```powershell
New-Item -ItemType File -Path database/database.sqlite -Force
php artisan migrate
```

Menjalankan server Laravel:

```bash
php artisan serve
```

Buka browser dan akses http://127.0.0.1:8000.

## Kesimpulan

Melalui tugas ini, saya memahami proses instalasi Laravel, konfigurasi PHP dan Composer, serta pembuatan aplikasi web sederhana menggunakan Laravel.

Saya juga mempelajari bagaimana Router mengatur jalur URL, Controller menangani request, dan View mengelola tampilan halaman. Pemisahan ketiga komponen tersebut membuat struktur kode lebih terorganisasi dan mudah dikembangkan.

Latihan ini menjadi dasar untuk memahami penerapan arsitektur MVC dalam pengembangan aplikasi web menggunakan Laravel.

## Referensi

- [Materi PBKK - Laravel](https://fajarbaskoro.blogspot.com/2019/04/pbkk-laravel.html)
- [Rekaman Perkuliahan](https://www.youtube.com/watch?v=KhhNN-Iqfg4)
- [Halo Bro: Membuat Halaman Web Pertama dengan Laravel](https://id-laravel.com/post/halo-bro-membuat-halaman-web-pertama-dengan-laravel/)
- [Laravel Documentation](https://laravel.com/docs/12.x)
