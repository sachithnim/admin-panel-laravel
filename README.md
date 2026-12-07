# Admin Panel

A Laravel 11 admin panel for managing products and categories. Signed-in users can add, edit, search and delete products and categories, upload product images, and export the current list to Excel or PDF.

## Features

- **Accounts** (Laravel Jetstream): registration, sign-in, email verification, password reset, two-factor authentication, and a profile page
- **Products**: title, price, description, unique SKU, category and an image of up to 2 MB
- **Categories**: name and description. Deleting a category keeps its products and leaves them without a category
- **Search and filters**: search products by title, description or SKU and filter by category; search categories by name or description. Lists show 5 items per page
- **Exports**: download products or categories as Excel (Laravel Excel) or PDF (DomPDF). Exports include only the rows that match the current search
- Form validation with error messages, and success messages after each change

## Tech Stack

- PHP 8.2+, Laravel 11
- Laravel Jetstream with Livewire, Tailwind CSS
- Bootstrap for the product and category pages
- MySQL
- maatwebsite/excel, barryvdh/laravel-dompdf

## Running it

Requirements: PHP 8.2+, Composer, Node.js and MySQL.

```bash
composer install
npm install
npm run build

cp .env.example .env
php artisan key:generate
```

Create a MySQL database and set `DB_DATABASE`, `DB_USERNAME` and `DB_PASSWORD` in `.env`. Then:

```bash
php artisan migrate
php artisan storage:link   # serves uploaded product images from /storage
php artisan serve
```

Open `http://localhost:8000`, register an account and verify your email.

With the default `MAIL_MAILER=log`, emails aren't sent. The verification link is written to `storage/logs/laravel.log`.

## Pages

| Path | What it is |
| --- | --- |
| `/dashboard` | Product list with search, category filter and exports |
| `/add-product`, `/edit-product/{id}` | Product forms |
| `/category` | Category list with search and exports |
| `/add-category`, `/edit-category/{id}` | Category forms |
| `/user/profile` | Profile, password and two-factor settings |

All pages except the welcome page and the sign-in pages need a verified account.

## Project Structure

```
app/Http/Controllers/ProductController.php    products: CRUD, search, image upload, exports
app/Http/Controllers/CategoryController.php   categories: CRUD, search, exports
app/Exports/                                  Excel export classes
app/Models/                                   Product, Category, User
database/migrations/                          categories and products tables
resources/views/products/, categories/        Blade views and PDF templates
routes/web.php                                routes
```
