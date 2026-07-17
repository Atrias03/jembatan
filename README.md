# Membangun Jembatan

Deskripsi singkat tentang aplikasi ini — apa fungsinya dan masalah apa yang diselesaikan.

## Tech Stack

- **Framework:** Laravel 12
- **PHP:** ^8.2
- **Database:** MySQL / PostgreSQL / SQLite (sesuaikan)
- **Frontend:** Blade / Vite (sesuaikan jika pakai Vue/React)

## Requirement

Pastikan sudah terinstall di komputer kamu:

- PHP >= 8.2
- Composer
- Node.js >= 18 & NPM
- Database server (MySQL/PostgreSQL) atau SQLite
- Git

## Instalasi

1. **Clone repository**
   ```bash
   git clone https://github.com/Atrias03/jembatan.git
   cd nama-repo
   ```

2. **Install dependency PHP**
   ```bash
   composer install
   ```

3. **Install dependency JavaScript**
   ```bash
   npm install
   ```

4. **Setup file environment**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Konfigurasi database**

   Buka file `.env`, sesuaikan bagian berikut dengan database kamu:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=nama_database
   DB_USERNAME=root
   DB_PASSWORD=
   ```

6. **Jalankan migrasi database**
   ```bash
   php artisan migrate
   ```

   Jika ada seeder untuk data awal:
   ```bash
   php artisan migrate --seed
   ```

## Menjalankan Proyek

1. **Jalankan server Laravel**
   ```bash
   php artisan serve
   ```
   Aplikasi bisa diakses di `http://127.0.0.1:8000`

2. **Compile asset frontend** (di terminal terpisah, jika pakai Vite)
   ```bash
   npm run dev
   ```

   Untuk build production:
   ```bash
   npm run build
   ```

## Struktur Folder Penting

```
app/            → Logic aplikasi (Models, Controllers, dll)
routes/         → Definisi route (web.php, api.php)
resources/      → View (Blade), asset CSS/JS
database/       → Migration, seeder, factory
config/         → File konfigurasi aplikasi
```

## Testing

```bash
php artisan test
```

## Kontribusi

1. Fork repository ini
2. Buat branch baru (`git checkout -b feature/nama-fitur`)
3. Commit perubahan (`git commit -m "Menambahkan fitur X"`)
4. Push ke branch (`git push origin feature/nama-fitur`)
5. Buat Pull Request

## Lisensi

Proyek ini menggunakan lisensi [MIT](https://opensource.org/licenses/MIT) — sesuaikan jika perlu.
