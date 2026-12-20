# InstituteOS

A Pakistan-first institute management SaaS for private schools, tuition centres and coaching academies.

## Current MVP

- Responsive React + TypeScript dashboard.
- Student directory with search and browser-local student creation.
- Teacher-marked attendance register (Present, Absent, Late, Leave).
- Staff directory with role, assigned group and contact fields (browser-local demo).
- Learning group setup for classes, batches and courses with optional teacher and capacity.
- Institute profile setup (name, type, campus, city and contact) stored locally.
- Student admission can assign students to groups created in the learning-group module.
- Role-based demo navigation for Owner, Administrator, Teacher and Accountant (UI preview only; not security enforcement).
- Prototype fee ledger with paid/unpaid toggles.
- Dashboard metrics calculated from the demo workspace.
- Mobile navigation and English/Urdu language-toggle foundation.
- PWA manifest and GitHub Actions build workflow.

## Run locally

```bash
npm install
npm run dev
```

Create a production build with:

```bash
npm run build
```

## Important: demo data only

Student records, attendance marks and fee-status toggles are stored in the current browser's localStorage. They are not shared between devices, users or institutes and can be cleared by browser storage cleanup. The sample monthly fee is a flat Rs. 5,000 solely for demonstrating the UI. Do not enter real student, guardian, staff or financial information.

## Planned backend phase

Supabase PostgreSQL, Auth, Storage and Row Level Security are intentionally not connected yet. Before onboarding real institutes, implement and test:

- Tenant membership and institute-scoped authorization.
- RLS policies on every institute-owned table.
- Role-based permissions for owners, admins and teachers.
- Audit history for attendance and financial changes.
- Server-side validation, backups and a verified recovery procedure.

## Product scope

Institute onboarding, students and guardians, staff, classes/sections/batches, attendance, fee structures and vouchers, parent communication, reports, English/Urdu support and installable PWA experience. SMS/WhatsApp delivery will require a third-party provider and may incur additional charges.

## Planned stack

React, TypeScript, Vite, Tailwind CSS, Supabase (later), Zod and Recharts.
