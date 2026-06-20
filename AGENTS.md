# Project Context and AI Guidelines

## Project Overview
This is a web-based Clinic/Consultancy Management System. The system manages patient records, doctor schedules, room assignments, and billing. It operates under a strict Role-Based Access Control (RBAC) model with two primary roles: Administrator and Receptionist.

## Technology Stack
- **Framework:** Laravel 12.62
- **Language:** PHP 8.2.12
- **Database:** MariaDB 10.4.32
- **Frontend/Reactivity:** Livewire 4 (Strictly using single-file components)
- **Authentication:** Laravel built-in authentication (No teams support)
- **Testing:** Pest PHP
- **PDF Generation:** barryvdh/laravel-dompdf
- **OS Environment:** Linux Debian 13
- **AI Tooling:** Laravel Boost (AI Guidelines, Agent Skills, Boost MCP Server Configuration)
- **Agent Environment:** OpenCode configured with DeepSeek V4 flash model
- **Cloud:** No Laravel Cloud integration (Standard local/server deployment)

## Directory Structure & Key Paths
When modifying or creating files, adhere strictly to the following Laravel conventions:

- `app/Livewire/`: All Livewire single-file components.
- `app/Models/`: Eloquent models. Use PHP 8.2 features (enums, readonly properties where applicable).
- `app/Enums/`: PHP 8.1+ Backed Enums for statuses and roles.
- `app/Services/`: Business logic services (DoctorScheduleService, PatientFlowService, ReceiptGenerationService).
- `app/Exceptions/`: Custom exceptions (ScheduleConflictException).
- `app/Http/Middleware/`: Custom middleware (EnsureUserRole).
- `database/migrations/`: Database schema definitions.
- `database/seeders/` & `database/factories/`: Test data generation.
- `routes/web.php`: Web routes, middleware assignment, and role-based route grouping.
- `tests/Feature/`: Pest feature tests for HTTP requests and Livewire component testing.
- `tests/Unit/`: Pest unit tests for pure logic.
- `resources/views/layouts/`: Blade layouts (app.blade.php).
- `resources/views/receipts/`: DomPDF templates.
- `resources/views/components/`: Reusable Blade components (if any non-Livewire UI is needed).

## AI Guidelines & Coding Standards (Laravel Boost Context)
1. **Single-File Components:** All Livewire components must be single-file. Use the `render()` method returning an inline Blade string using the Heredoc/Nowdoc syntax (`<<<'HTML' ... HTML;`). Do not create separate `.blade.php` files for Livewire views.
2. **Strict Typing:** Use strict types (`declare(strict_types=1);`) in all PHP files. Type hint all properties, method arguments, and return types.
3. **Testing:** Every new feature or bug fix must include corresponding Pest tests. Use `Livewire::test()` for component testing (pest-plugin-livewire not compatible with Livewire 4 + PHP 8.2).
4. **Security:** Never bypass Laravel's built-in authorization. Use Gates and Policies for role-based access. The Receptionist role must be strictly blocked from Administrator routes at both the route (middleware) and UI levels.
5. **Database:** Use MariaDB 10.4 compatible syntax. Avoid MySQL 8.0+ specific features. Use proper indexing on foreign keys and frequently queried columns (e.g., patient status, appointment dates).
6. **Agent Skills:** When generating code, prioritize concise, readable, and idiomatic Laravel 12 syntax. Utilize Laravel Boost MCP tools for database schema generation and route registration when applicable.
7. **Code Formatting:** Run `vendor/bin/pint --format agent` before finalizing any PHP changes.
8. **Middleware:** Role-based middleware alias `role` is registered in `bootstrap/app.php`. Usage: `Route::middleware('role:admin')`.

## Core Business Logic Constraints
- **Doctor Schedules:** Administrators can modify doctor schedules, but the system must validate that no existing, active appointments are orphaned or conflicting.
- **Patient Status:** Patients transition through strict states: `registered` -> `in_clinic` -> `discharged`.
- **Receipts:** Only generated for discharged or currently treated patients.

## Execution Plan
The project is developed in 6 phases across 8 days:
- **Fase 1:** Project setup (dependencies, env, middleware, directory structure)
- **Fase 2:** Database and models (migrations, enums, factories, seeders)
- **Fase 3:** Authentication and RBAC
- **Fase 4:** Receptionist module
- **Fase 5:** Admin module
- **Fase 6:** Polish, security, and final testing

Each phase is developed in a separate branch and merged to main upon completion.
