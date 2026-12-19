# InstituteOS

A Pakistan-first institute management SaaS for private schools, tuition centres and coaching academies.

## Current status
This repository starts the responsive React + TypeScript MVP. The current interface uses clearly labelled demo data; authentication, database persistence, billing and messaging integrations are not connected yet.

## Stack
- React + TypeScript + Vite
- Tailwind CSS
- Lucide React icons
- Recharts
- Zod (planned for form validation)

## Run locally
```bash
npm install
npm run dev
```

## Product scope
Institute onboarding, students, guardians, staff, classes/batches, attendance, fees, parent communication and dashboards. English/Urdu interface foundation and responsive PWA setup.

## Planned backend
Supabase PostgreSQL, Auth, Storage and Row Level Security will be introduced in a later phase. Every institute-owned record must be scoped by institute membership; never trust a client-provided institute ID.

## Security note
Do not enter real student, guardian, staff or financial information into this demo build. Production readiness requires authorization tests, RLS policies, backups and recovery verification.
