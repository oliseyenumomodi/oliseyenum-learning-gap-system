# Architecture

The system is planned as a hybrid education platform with a central backend intelligence engine and multiple user-facing apps.

## Platforms

- Web app: Next.js for school owners, admins, principals, teachers, dashboards, reports, and management.
- Backend: TypeScript API for school data, diagnostics, learning gap logic, reports, sync, and AI assistant.
- Database: PostgreSQL with Prisma.
- Mobile: Flutter for Android and iOS.
- Desktop: Tauri companion app for offline school office use.
- Local offline storage: SQLite.

## Central Principle

Learning gap detection, diagnostic rules, risk calculation, report logic, and intervention planning should live in the backend/core logic, not be duplicated separately across web, mobile, and desktop apps.

## Sync Direction

Cloud PostgreSQL connects to local SQLite stores through sync APIs.

Records should be designed with IDs, timestamps, versioning, soft delete, and sync status in mind.
