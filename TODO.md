# TODO - CMRG HRMS

## Plan checklist (scaffold phase)
- [x] Create base directories: backend, frontend, database, templates, reports, nginx.
- [x] Add docker-compose.yml (PostgreSQL + backend + frontend + nginx).
- [x] Add nginx config.
- [x] Add database schema.sql scaffold.
- [x] Add backend/Dockerfile and frontend/Dockerfile.
- [x] Implement backend skeleton (Express, RBAC roles, auth).
- [x] Implement frontend skeleton (React + Tailwind, light/dark, routing, landing page).

## Attendance (must-have)
- [x] Attendance kiosk endpoint exists: POST `/api/attendance/clock`.
- [x] SSID/IP lock: only `CMRG` or `CMRG-OLD` accepted.
- [x] Strict mode: clock-in/out denied until employee lock is saved on first office login.
- [x] EARLY/LATE rule kept: <= 08:30 EARLY, > 08:30 LATE.
- [ ] Add `attendance.reason` column in `database/schema.sql`.
- [ ] Persist `reason` when clock-in is LATE.
- [ ] Update kiosk UI to require/display `reason` when LATE.

## NYSC Portal (must-have)
- [ ] Implement corper registration gating in portal.
- [ ] Save start/end dates in `nysc_corper` table.
- [ ] Link biodata + documents to corper account.
- [ ] Store templates in `document_templates`.
- [ ] Auto-generate monthly clearance letters using placeholders.
- [ ] Clearance history + downloads.

## Phase 1-2 remaining modules
- [ ] Payroll Excel upload parsing + payslip generation.
- [ ] Clearance template upload + placeholder replacement.
- [ ] Scheduled reports (daily/weekly/monthly/yearly) + SMTP auto-email.
- [ ] Professional analytics UI + exports.

## Branding (must-have)
- [ ] Global company logo placement across all modules (offline cached).
- [ ] Footer credit line across all pages.

## New: Make app fully wired (remove 501 stubs + connect dashboard)
- [x] Implement POST `/api/payroll/upload` (remove 501) and create payroll_batches/payslips rows.
- [x] Implement POST `/api/clearance/templates` (remove 501) to store docx bytes.
- [x] Implement POST `/api/clearance/generate` (remove 501) to generate and store letter_file payload.

- [x] Make report-email failure non-fatal when SMTP is not configured.

- [x] Wire ExecutiveDashboard tiles to real backend endpoints.


