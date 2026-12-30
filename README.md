# Full-Stack E-Commerce Platform

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-2-9553E9)
![Docker](https://img.shields.io/badge/Docker-MySQL_8-2496ED?logo=docker&logoColor=white)

Full-stack e-commerce web application built with **Laravel 12**, **Inertia.js 2**, **React 18**, and **TypeScript** — featuring an admin dashboard with reusable data tables, catalog/category management, authentication (Breeze + Sanctum), and automated backend & frontend test suites.

---

## Architecture

```mermaid
flowchart LR
    UI["React + TypeScript UI<br/>(Radix / Tailwind / TanStack Table)"]
    Inertia["Inertia.js v2 Bridge"]
    Laravel["Laravel 12 Controllers<br/>& Sanctum / Breeze Auth"]
    ORM["Eloquent ORM"]
    DB[("MySQL 8 / SQLite (tests)")]

    UI --> Inertia
    Inertia --> Laravel
    Laravel --> ORM
    ORM --> DB
```

### Engineering Highlights

- **Automated Backend Testing:** Feature & unit tests with **PHPUnit** (SQLite in-memory), including authentication, profile, and admin catalog pagination tests.
- **Reusable UI Architecture:** Refactored admin data tables, sortable headers, action cells, and formatters documented in [`docs/REFACTORING_SUMMARY.md`](docs/REFACTORING_SUMMARY.md).
- **Automated CI:** GitHub Actions runs both the **PHPUnit test suite** and the **Vite production build** on every push and pull request.
- **Additional Docs:** [`docs/TESTING.md`](docs/TESTING.md) · [`docs/REFACTORING_SUMMARY.md`](docs/REFACTORING_SUMMARY.md)

---

## Getting Started

### 1. Configure environment & database

```bash
cp .env.example .env
docker compose up -d
```

### 2. Install dependencies & migrate

```bash
composer install
npm ci
php artisan key:generate
php artisan migrate
```

### 3. Run development servers

```bash
php artisan serve
npm run dev
```

### 4. Tests & Build

```bash
# Backend (PHPUnit)
php artisan test

# Frontend production build (Vite)
npx vite build
```

---

## Author

**Bayron Rosero** — Backend Engineer (Python & TypeScript)
- Portfolio: [bayronrc.vercel.app](https://bayronrc.vercel.app)
- LinkedIn: [linkedin.com/in/bayron](https://www.linkedin.com/in/bayron/)
- GitHub: [@bayronrc](https://github.com/bayronrc)
