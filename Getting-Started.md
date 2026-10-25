# Getting Started

## Requirements
- PHP 8.2 or newer (8.3 recommended) and Composer
- A database. MySQL is the default in `.env.example`; the test suite uses in-memory SQLite

## Install
```bash
git clone https://github.com/mahmoud-almalah/employee-manager-api.git
cd employee-manager-api
composer install
cp .env.example .env
php artisan key:generate
```
Create the database named in `DB_DATABASE`, then:
```bash
php artisan migrate --seed
php artisan passport:keys
php artisan passport:client --personal
php artisan serve
```

## Sample accounts
The seeder creates `admin`, `hr` and `manager` accounts plus a few employees. The password for all of them is `password`. Change them anywhere that is not your own machine.

## Sign in
```bash
curl -X POST http://localhost:8000/api/auth/login \
  -H "Accept: application/json" \
  -d "login=admin" -d "password=password"
```
The response contains a `token`. Send it as `Authorization: Bearer <token>` on every other request.

## Run the checks
```bash
vendor/bin/pest             # unit and feature tests
vendor/bin/pint --test      # code style
vendor/bin/phpstan analyse  # static analysis
```
CI runs the same three on every pull request.

## Troubleshooting
- **`composer install` fails on a fresh clone**: make sure `storage/framework/views` exists; the repository commits the storage skeleton, so a clean clone should have it.
- **Login returns 500**: `php artisan passport:keys` and `php artisan passport:client --personal` have not been run.
- **Everything returns 401**: the `Authorization` header is missing or the token was revoked (logout and deleting a user both revoke tokens).
