# PHP 8.0.30 migration notes

Source-level migration only; no Composer install or runtime test has been performed in the target XAMPP environment.

- Laravel 9 accepts PHP 8.0.2+ and is used because newer Laravel releases require newer PHP.
- AdminLTE integration 3.x is used for AdminLTE 3 / Bootstrap 4.
- Spatie Activitylog 4.10.2 (pinned for PHP 8.0) and Permission 5.x replace incompatible newer major versions.
- PostgreSQL-specific full-text search and aggregate SQL were rewritten for MySQL. Search now uses `LIKE`; ranking/stemming behavior differs.
- Run `composer update`, `php artisan route:list`, `php artisan migrate:fresh --seed`, and verify each ticketing workflow.
- After install, run `php artisan adminlte:install --force` to publish AdminLTE 3 assets/config. Review the generated config before overwriting customizations.
- Laravel 9 is end-of-life; this is not a secure long-term production target.

- Replaced the AdminLTE 4 configuration with an AdminLTE 3 menu/config override; AdminLTE 3 package defaults supply the remaining settings and assets.
