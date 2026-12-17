# Helpdesk Ticketing System — PHP 8.0 / Laravel 9 conversion

Separate compatibility conversion of the original `gregamano3/ticketing_php` source.

## Target environment
- PHP 8.0.30 (existing XAMPP PHP; do not upgrade)
- Laravel 9.x
- Bootst (XAMPP)
- Composer 2.x
- Node.js 18+ (frontend asset build)

> Laravel 9 and the AdminLTE 3 integration are legacy/EOL. Use this conversion for local development/testing, not a new public production deployment.

## Setup on XAMPP
1. Extract to `C:\propel\htdocs\ticketing_php`.
2. Start Apache and MySQL.
3. Create a MySQL database named `ticketing_db` (utf8mb4 / utf8mb4_unicode_ci).
4. Open CMD in this folder and confirm `php -v` shows PHP 8.0.30.
5. Run:

```bash
composer update
copy .env.example .env
php artisan key:generate
php artisan adminlte:install
php artisan migrate --seed
npm install
npm run build
php artisan serve


6. Open `http://127.0.0.1:8000`. For Apache VirtualHost, point DocumentRoot to this folder's `public` directory.

## Migration details
- Laravel 13 bootstrap changed to Laravel 9 kernels/providers.
- Laravel 13 Eloquent attributes and `casts()` methods changed to Laravel 9 `$fillable`, `$hidden`, `$casts` properties.
- Laravel 13 console attributes changed to Laravel 9 command properties.
- Spatie packages moved to Activitylog 4 / Permission 5.
- PostgreSQL-only full-text search and report SQL changed to MySQL-compatible `LIKE`, `CASE`, and `TIMESTAMPDIFF` queries. Search results work but no longer use PostgreSQL ranking/stemming.
- `.env.example` now targets XAMPP MySQL. Existing PostgreSQL data is not automatically migrated; use a fresh MySQL database and migrate.
