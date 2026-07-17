# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Laravel 13 (PHP ^8.2) employee management app, incrementally upgraded from its original Laravel 8 baseline (8→9→10→11→12→13, one major version at a time). It's a hybrid of two UI paradigms in the same codebase:

- **Backend/admin CRUD** (Countries, States, Cities, Departments, Users) — classic server-rendered Blade views with `Route::resource`, controllers in `app/Http/Controllers/Backend/`.
- **Employees module** — a Vue 2 SPA (`vue-router`, history mode) mounted at `#app`, served by the catch-all route `Route::get('{any}', ...)` in [routes/web.php](routes/web.php), talking to a JSON API under `app/Http/Controllers/Api/` via `routes/api.php`.

All of the above (resource routes + the catch-all) sit behind `Route::middleware('auth')` in [routes/web.php](routes/web.php) — only `/`, `/login`, `/register`, etc. are public. This was a bug fix: originally none of these routes had `auth` applied, so `layouts/main.blade.php`'s unconditional `Auth::user()->username` call fatally crashed (PHP 8's stricter null-property-access behavior) for any unauthenticated visitor instead of redirecting to login.

Database is **PostgreSQL** (`DB_CONNECTION=pgsql`, `DB_DATABASE=laravel-employee-management`) — this was migrated off MySQL; unlike the sibling projects in this monorepo, this one now matches their Postgres convention.

The app still uses the pre-Laravel-11 Kernel-based bootstrap structure (`app/Http/Kernel.php`, `app/Console/Kernel.php`, `app/Exceptions/Handler.php`, classic `bootstrap/app.php`) rather than the newer fluent `bootstrap/app.php` skeleton — Laravel 11+ keeps this fully backward-compatible, and it was deliberately not migrated during the version upgrades to keep each step minimal.

**Known gap, not yet fixed:** `routes/api.php` (used by the Employees Vue SPA) has no auth middleware at all — `/api/employees/*` is fully open to unauthenticated requests, including destructive ones (`DELETE /api/employees/{id}`). Fixing this properly requires deciding on a token/session strategy (e.g. Sanctum) compatible with the Vue SPA's axios setup — flagged here rather than fixed unilaterally.

## Commands

```bash
composer install
npm install
cp .env.example .env && php artisan key:generate
php artisan migrate

# Backend dev server
php artisan serve

# Frontend build (Laravel Mix, not Vite)
npm run dev        # one-off dev build
npm run watch       # rebuild on change
npm run hot         # HMR
npm run prod         # production build

# Tests (PHPUnit 11, not Pest)
php artisan test
php artisan test --filter=TestName
./vendor/bin/phpunit --filter=TestName

# Formatting (Pint was added during the Laravel 10 upgrade step)
./vendor/bin/pint
```

`.styleci.yml` still exists from the pre-upgrade setup implying StyleCI on push, but `laravel/pint` is now also installed locally — running it for the first time will reformat the whole codebase to Laravel's default style, so treat that as a deliberate, separate change.

## Architecture

### Employees module (Vue SPA + API)

- Entry point [resources/js/app.js](resources/js/app.js) registers `employees-index` globally and boots `vue-router` with routes from [resources/js/routes.js](resources/js/routes.js) (`/employees`, `/employees/create`, `/employees/:id`).
- Components live in `resources/js/components/employees/` (`Index.vue`, `Create.vue`, `Edit.vue`) and call the JSON API directly (via axios/bootstrap.js).
- `EmployeeDataController` (`app/Http/Controllers/Api/EmployeeDataController.php`) feeds the Create/Edit forms with cascading location data: `GET /api/employees/countries`, `GET /api/employees/{country}/states`, `GET /api/employees/{state}/cities`, `GET /api/employees/departments`.
- `EmployeeController` (`app/Http/Controllers/Api/EmployeeController.php`) is a standard `apiResource` for `employees`, using `EmployeeStoreRequest` for validation and `EmployeeResource` / `EmployeeSingleResource` for output shaping. Index supports `?search=` (name match) and `?department_id=` filtering.
- Any non-matched web route falls through to `resources/views/employees/index.blade.php`, which mounts the Vue app — so the Vue router owns client-side navigation for everything not explicitly registered as a Blade route.

### Location hierarchy (Country → State → City)

`Country` → `State` → `City` are chained `belongsTo`/`hasMany` relations (see migrations `2021_05_05_1109*`), and `Employee` belongs to `country`, `state`, `city`, and `department` independently (not derived through the hierarchy). When editing employee-related logic, keep in mind the FK columns are stored redundantly on `employees` rather than inferred from `city_id` alone.

### Backend CRUD modules

`CityController`, `CountryController`, `StateController`, `DepartmentController`, `UserController` under `app/Http/Controllers/Backend/` all follow the same shape: `index` supports `?search=` filtering, `store`/`update` use a dedicated `*StoreRequest` form request, and every mutation redirects back to the resource's `index` route with a flash `message`. Views are plain Blade under `resources/views/{resource}/`.

`ChangePasswordController` is a one-off, non-resourceful route (`POST users/{user}/change-password`) separate from `UserController`.
