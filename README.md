# Placement Job Portal

A web-based Placement Job Portal developed using Laravel, Vue 3, Inertia.js, and Tailwind CSS.

## Technology Stack

- PHP 8.3.38
- Laravel
- Composer 2.11.4
- Vue 3
- Inertia.js
- Tailwind CSS
- Node.js 24.13.0
- npm 11.7.0
- MySQL 8.4.3

## Installation and Setup

1. Clone the repository.
2. Install PHP dependencies:

   ```bash
   composer install
   ```

3. Create the environment file:

   ```bash
   copy .env.example .env
   ```

4. Generate the application key:

   ```bash
   php artisan key:generate
   ```

5. Configure your MySQL database credentials in `.env`.

6. Run database migrations:

   ```bash
   php artisan migrate
   ```

7. Install frontend dependencies:

   ```bash
   npm install
   ```

8. Build frontend assets:

   ```bash
   npm run build
   ```

9. Start the Laravel development server:

   ```bash
   php artisan serve
   ```

## Git Branches

- `main` – Main project branch
- `develop` – Development branch
- `feat/w1-project-bootstrap` – Initial project setup feature

## Project Status

Initial project bootstrap and development environment setup.