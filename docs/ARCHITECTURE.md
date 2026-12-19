# Architecture and data safety

## Frontend
React + TypeScript + Vite. Tailwind for UI. Keep domain types and data access isolated from page components.

## Planned backend — not connected yet
Supabase PostgreSQL, Auth and Storage. Every institute-owned table must include institute_id. Verify membership through Row Level Security; never authorize using a frontend-supplied institute_id alone.

## Planned core tables
institutes, profiles, memberships, campuses, students, guardians, teachers, groups, enrollments, attendance_sessions, attendance_records, fee_structures, invoices, payments, notifications, subscriptions, audit_logs. Use groups.group_type for class, batch or course. Soft-delete student and financial records; audit important changes.

## Before real customer data
Test RLS for every tenant-owned table, role permissions and cross-tenant isolation; validate backups and recovery; add server-side validation, audit logging, privacy and retention procedures.

The initial UI uses demo data only.
