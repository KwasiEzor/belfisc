# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Belfisc is a Laravel 12 + Inertia.js v2 + React 19 SPA. Authentication is handled by Laravel Fortify (not Breeze/Jetstream) with 2FA support. Payments use Laravel Cashier (Stripe). Real-time features use Laravel Reverb + Echo. Search uses Laravel Scout. AI features use `laravel/ai`.

Served locally via Laravel Herd at `https://belfisc.test`.

## Common Commands

```bash
# Development (runs server, queue, pail logs, vite concurrently)
composer run dev

# Build frontend assets
npm run build

# Run all tests
php artisan test --compact

# Run a specific test file
php artisan test --compact tests/Feature/SomeTest.php

# Run tests matching a name
php artisan test --compact --filter=testName

# Create a Pest test
php artisan make:test --pest SomeTest          # Feature test
php artisan make:test --pest --unit SomeTest    # Unit test

# PHP code formatting (run after modifying PHP files)
vendor/bin/pint --dirty --format agent

# Frontend linting and formatting
npm run lint        # ESLint with auto-fix
npm run format      # Prettier
npm run types       # TypeScript type checking

# Generate Wayfinder route types
# (runs automatically via vite plugin during dev/build)
```

## Architecture

### Backend (Laravel 12)

- **Routing**: `routes/web.php` (main), `routes/settings.php` (user settings), `routes/channels.php` (broadcast). No API routes yet.
- **Middleware config**: `bootstrap/app.php` — no `app/Http/Kernel.php`.
- **Providers**: `bootstrap/providers.php` registers `AppServiceProvider` and `FortifyServiceProvider`.
- **Auth flow**: Fortify handles all auth views (login, register, password reset, email verification, 2FA challenge) by rendering Inertia pages from `FortifyServiceProvider::configureViews()`. User actions live in `app/Actions/Fortify/`.
- **Controllers**: `app/Http/Controllers/Settings/` for profile, password, and 2FA management.
- **Shared Inertia data**: Defined in `HandleInertiaRequests::share()` — provides `auth.user`, `name`, and `sidebarOpen` to all pages.

### Frontend (React 19 + Inertia v2)

- **Entry**: `resources/js/app.tsx` — creates Inertia app, configures Echo with Reverb broadcaster.
- **Pages**: `resources/js/pages/` — resolved by filename convention (e.g., `Inertia::render('dashboard')` → `pages/dashboard.tsx`).
- **Layouts**: `resources/js/layouts/` — `app-layout.tsx` (authenticated) and `auth-layout.tsx` (guest).
- **UI components**: `resources/js/components/ui/` — Radix-based primitives (button, dialog, dropdown-menu, select, etc.) styled with `class-variance-authority` + `tailwind-merge` + `clsx`.
- **App components**: `resources/js/components/` — app-shell, sidebar, nav, breadcrumbs, user-menu, etc.
- **Types**: `resources/js/types/` — barrel-exported from `index.ts`. Key types: `User`, `Auth`, `TwoFactorSetupData`.
- **Hooks**: `resources/js/hooks/` — `use-appearance`, `use-mobile`, `use-clipboard`, `use-two-factor-auth`, etc.
- **Route helpers**: Wayfinder generates TypeScript functions at `@/actions/` (controllers) and `@/routes/` (named routes). Import from these instead of hardcoding URLs.

### Build & Tooling

- **Vite** with `laravel-vite-plugin`, `@vitejs/plugin-react` (with React Compiler via babel), `@tailwindcss/vite`, and `@laravel/vite-plugin-wayfinder`.
- **Tailwind CSS v4** — configured via the Vite plugin, not `tailwind.config.js`.
- **TypeScript** strict mode enabled. Path alias `@/*` → `resources/js/*`.
- **React Compiler** enabled via `babel-plugin-react-compiler` — no need for manual `useMemo`/`useCallback` optimizations.

### Key Packages

- `spatie/laravel-permission` — roles and permissions
- `spatie/laravel-medialibrary` — file uploads and media management
- `spatie/laravel-pdf` — PDF generation
- `spatie/laravel-tags` — tagging
- `spatie/laravel-personal-data-export` — GDPR data export
- `owen-it/laravel-auditing` — model audit trails
- `intervention/image-laravel` — image processing
- `pragmarx/google2fa-laravel` — 2FA TOTP generation
- `smalot/pdfparser` — PDF text extraction
- `laraveljutsu/zap` — Laravel utility package
- `react-hook-form` + `zod` — form handling and validation on frontend
- `recharts` — charting library
- `lucide-react` — icons

## Conventions

- PHP formatting is enforced by Laravel Pint. Always run `vendor/bin/pint --dirty --format agent` after PHP changes.
- Use `php artisan make:*` commands with `--no-interaction` to scaffold files.
- Every code change must have a corresponding test. Prefer feature tests over unit tests.
- Use Form Request classes for validation, not inline controller validation.
- Avoid `DB::` facade; use `Model::query()` and Eloquent relationships.
- Use `config()` helper, never `env()` outside config files.
- Frontend forms: use `react-hook-form` with `zod` for validation, or Inertia's `useForm` for simple cases.

<laravel-boost-guidelines>
</laravel-boost-guidelines>
