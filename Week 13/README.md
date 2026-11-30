# Laravel Fundamentals: Exploring Routing, Controllers, and Views

## Week 13 — Pemrograman Berbasis Kerangka Kerja

| Information | Details |
|---|---|
| Nama | Dyah Utami Kesuma Dewi |
| NRP | 5025241186 |
| Kelas | PBKK - D |
| Framework | Laravel 12 |

## Overview

Pada Week 13, materi pembelajaran berfokus pada pengenalan framework Laravel. Latihan dilakukan melalui instalasi Laravel serta implementasi halaman Hello World dan Halo Bro menggunakan Router, Controller, dan View.

Latihan ini bertujuan untuk memahami mekanisme routing, alur request dan response, serta pemisahan logika aplikasi dan tampilan sebagai dasar arsitektur MVC.

## Tech Stack

- Laravel Framework 12.74.0
- Laravel Installer 5.33.0
- PHP 8.2.12
- Composer 2.11.3
- Blade Template Engine
- HTML
- Visual Studio Code

## Installation

Pengecekan PHP dan Composer:

```bash
php -v
composer -V
```

Instalasi Laravel Installer:

```bash
composer global require laravel/installer
laravel --version
```

Pembuatan project Laravel:

```bash
composer create-project laravel/laravel week-13 "12.*"
```

![Laravel Installation](screenshots/04-laravel-framework-version.png)

## Implementation

### 1. Hello World

Membuat halaman utama melalui routing pada file `routes/web.php`.

```php
Route::get('/', function () {
    return '<h1>Hello, World!</h1>';
});
```

![Hello World](screenshots/06-hello-world.png)

### 2. Routing — Halo Bro

Menambahkan route baru menggunakan closure function.

```php
Route::get('/halo', function () {
    return 'Halo, bro';
});
```

![Halo Bro](screenshots/09-halo-bro.png)

### 3. Controller

Membuat SiteController menggunakan Artisan.

```bash
php artisan make:controller SiteController
```

Menghubungkan routing dengan Controller:

```php
use App\Http\Controllers\SiteController;

Route::get('/halo-juga', [SiteController::class, 'haloJuga']);
```

![SiteController](screenshots/11-sitecontroller.png)

### 4. View

Membuat file `resources/views/halo_juga.blade.php` sebagai tampilan halaman.

Method `haloJuga()` pada SiteController kemudian disesuaikan untuk memanggil View.

```php
public function haloJuga()
{
    return view('halo_juga');
}
```

![Blade View](screenshots/16-halo-juga-bro-view.png)

## Application Workflow

```text
Browser → Router → Closure → Response

Browser → Router → Controller → View → Response
```

## Project Structure

```text
Week 13/
├── app/
│   └── Http/
│       └── Controllers/
│           └── SiteController.php
├── resources/
│   └── views/
│       └── halo_juga.blade.php
├── routes/
│   └── web.php
├── screenshots/
├── artisan
├── composer.json
└── README.md
```

## Testing

Pengujian dilakukan melalui browser dan pemeriksaan daftar routing menggunakan perintah:

```bash
php artisan route:list
```

![Route List](screenshots/18-route-list.png)

| Route | Output | Status |
|---|---|---|
| `/` | Hello, World! | Passed |
| `/halo` | Halo, bro | Passed |
| `/halo-juga` | halo juga, bro | Passed |

Dokumentasi lengkap hasil latihan tersedia pada folder [screenshots](screenshots/).

## Getting Started

Clone repository dan masuk ke direktori project:

```bash
git clone https://github.com/dyahukd/Pemrograman-Berbasis-Kerangka-Kerja.git
cd Pemrograman-Berbasis-Kerangka-Kerja
cd "Week 13"
```

Instalasi dependency dan konfigurasi environment untuk project yang baru di-clone (PowerShell):

```powershell
composer install
Copy-Item .env.example .env
php artisan key:generate
New-Item -ItemType File -Path database/database.sqlite
php artisan migrate
```

Menjalankan aplikasi:

```bash
php artisan serve
```

Akses aplikasi melalui http://127.0.0.1:8000.

## Conclusion

Latihan ini memberikan pemahaman mengenai instalasi Laravel, penggunaan Routing, Controller, dan Blade View. Pemisahan logika aplikasi dan tampilan menghasilkan struktur kode yang lebih terorganisasi sebagai dasar pengembangan aplikasi berbasis Laravel.

## References

- [PBKK - Laravel](https://fajarbaskoro.blogspot.com/2019/04/pbkk-laravel.html)
- [Halo Bro - Laravel Tutorial](https://id-laravel.com/post/halo-bro-membuat-halaman-web-pertama-dengan-laravel/)
- [Laravel Documentation](https://laravel.com/docs/12.x)
