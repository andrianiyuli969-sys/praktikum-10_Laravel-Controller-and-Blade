# Praktikum 10 - Laravel Controller & Blade Template (E-Commerce)

## Identitas
- Nama: Yuli Andriani
- NIM: 2511501042
- Mata Kuliah: Pemrograman Fullstack

## Fitur
- Layout utama dengan Blade template inheritance
- Tambah dan edit kategori serta produk
- Validasi form dan perlindungan CSRF
- Dropdown kategori dari database

## Kebutuhan Sistem
PHP 8.4.1+, Laravel 13, Composer, Node.js, dan MySQL (Laragon)

## Cara Menjalankan
1. `composer install`
2. Salin `.env.example` menjadi `.env`, lalu atur database
3. `php artisan key:generate`
4. `php artisan migrate`
5. `php artisan serve`
