# CAM Academy School Management System

Next.js 15 + React 19 frontend for CAM Academy. Current planning capacity: **1,000 students and 20 teachers**. The database is hosted in the existing Supabase project `cam-academy-school-system`.

## Implemented in this build

- Responsive Next.js 15 / React 19 app, Supabase authentication and role-filtered navigation.
- Student admission and verification, guardian capture, shared parent/student login invitation.
- Staff register, qualifications, attendance and leave records.
- Academic allocations, lesson plans, CBC strands and timetable creation/editing.
- Student attendance, assessment creation and marks entry, grading scale configuration and printable student report cards.
- Fee invoice creation, manual payment recording, automatic invoice balance status, printable invoices and individual payment receipts.
- Procurement requisitions, itemised purchase details, submit/approve/reject workflow and printable procurement documents.
- Assignment publication, student submission and teacher marking/feedback.
- Payroll periods, pay entries, approval and payment reference recording. Database trigger blocks paid status until the payroll period is approved.
- School expenses, inventory, maintenance, student transfers, medical/emergency and discipline records.
- Announcements, in-app notifications, Super Admin account invitations and CSV exports.
- Super Admin account creation for principals, deputy principals, teachers, registrars, bursars, support staff and students. Staff invitations automatically create a linked staff record; student invitations must be linked to an existing student record.
- KCB reconciliation staging remains available, but the live KCB connection is intentionally not connected.

## Setup

1. Install Node.js 20.9 or newer.
2. Copy `.env.example` to `.env.local`.
3. Enter the Supabase publishable key from the Supabase project API settings. Do not use the service-role key in the browser.
4. Run `npm install`.
5. Run `npm run dev` and open `http://localhost:3000`.

The Edge Functions `invite-student-portal-user` and `create-school-user` are deployed to the connected Supabase project. `create-school-user` accepts requests only from an active `super_admin`, sends a Supabase Auth email invitation, creates the profile, creates a linked staff record for staff roles, and links student accounts to an existing student record. It does not expose the service-role key to the browser. The project Supabase Auth Site URL and redirect allowlist must include the application URL before sending invitations. The function sends an invitation using the project's configured Supabase Site URL. The user must ensure the app's intended local or deployed URL is included in Supabase Authentication → URL Configuration so invitation links return to the running app.

## Visual design

- Updated navy, maroon and white visual system, refined typography, icon treatments, hover states, animated dashboard cards and responsive account-management layouts.
- Removed redundant capacity/module count tiles and the repeated capacity note from the sidebar.

## Database and security

- Supabase currently has 46 public tables; all 46 have Row Level Security enabled. The internal admission-number counter intentionally has no client-facing policy; the other 45 tables have explicit policies.
- Teacher attendance, assessments, assignments, lesson plans and timetable access are scoped to teacher class/subject allocations.
- Student/parent portal access is linked through `students.auth_user_id` and restricted to the linked student's own records.
- Finance and payroll are restricted to finance roles. Procurement approval is restricted to school leadership/finance approvers.
- Fee payment validation ensures the invoice belongs to the selected student and prevents overpayment. Invoice status refreshes automatically after payment changes.
- Payroll cannot be marked paid unless its payroll period has been approved.
- The database security advisor still reports intentionally private/internal items and recommends enabling leaked-password protection in Supabase Auth settings. Three authenticated security-definer RPCs remain exposed for their guarded application workflows (teacher roster, admission verification, bank-event posting); each performs its own role checks.

## Role testing status

- Database RLS and policy presence were inspected after the latest migrations.
- Source files were parsed for TypeScript/TSX syntax; no syntax diagnostics were found.
- Live end-to-end testing of every role is not complete: the connected project currently has only one active user profile, a `super_admin`. Real test accounts for principal, deputy principal, bursar, registrar, teacher, student and support staff are required to verify their login-specific flows safely.

## Build verification and deployment

A full production build is **not yet verified**. Two dependency-install attempts timed out while contacting `https://registry.npmjs.org/`, so Next.js and React packages could not be installed in this environment and `next build` could not run. The source tree passed a TypeScript/TSX syntax parse across 55 files, but that is not a substitute for a dependency-backed type check or production build. On a machine with npm registry access, run:

```bash
npm install
npm run build
```

Do not deploy or enter live student data until the production build succeeds and role-by-role end-to-end tests are completed. Configure Supabase Auth Site URL and redirect allowlist before sending student portal invitations.

## Deliberately postponed

- SMS provider integration.
- Live KCB API/webhook connection and transaction tests.


## Super Admin account creation and first-login password change

The Super Admin creates staff and student portal accounts directly from **Security & User Accounts**. The `create-school-user` Supabase Edge Function validates the active Super Admin session and creates a confirmed Auth user with a temporary password. For staff and school leaders the temporary password is based on the first word of the full name; for the shared parent/student portal it is based on the linked student's first name. Format: `Firstname@2027`. The function returns the temporary password once to the Super Admin UI. Share it privately with the account holder.

New accounts are created with `user_metadata.must_change_password=true`. After sign-in, the application routes the user to `/change-password` and blocks other application routes until the password is changed. The change screen calls Supabase Auth `updateUser({ password, data: { must_change_password: false } })`. Supabase stores a salted password hash; the application never writes a plaintext password to a database table.

**Security warning:** Firstname@2027 is predictable and should be treated only as a short-lived bootstrap credential. Give it to the account holder privately and require immediate replacement. A random, one-time password or invitation-based setup is safer for production.

## Dashboard and profile updates

- The dashboard now adapts its summary metrics and module shortcuts to the signed-in role (student/parent, teacher, school leadership, bursar, registrar or support staff).
- Users can upload a JPG, PNG or WebP profile picture (up to 5 MB) from **My profile**. Pictures are stored in the `profile-photos` Supabase Storage bucket and the URL is saved on `profiles.avatar_url` through the `update_my_profile` security-definer RPC, which only updates the caller's own profile.
- The sidebar, dashboard profile chip and Super Admin account directory display profile pictures when available.
- The mobile module navigation uses a wrapping grid instead of a horizontal scrolling rail.
- Apply `supabase/migrations/20261231140000_profile_photos_and_personal_dashboard.sql` when setting up a fresh database; it has already been applied to the connected CAM Academy Supabase project.

## Mobile navigation, account creation and profile photo updates

- Super Admin account creation is available from the dashboard's **Create user accounts** shortcut and from **Security & User Accounts** in the navigation drawer/sidebar.
- Mobile navigation uses a slide-in drawer with a dimmed backdrop. Selecting a module closes the drawer.
- Main module route changes use a short fade-and-rise transition, with reduced-motion preferences respected.
- Profile pictures are cropped to a square in the browser, resized to 320 × 320 pixels and converted to WebP at quality 0.72 before upload. The Supabase `profile-photos` bucket accepts WebP only and limits each object to 150 KB.
- Users can preview and scale the crop before upload and remove their current profile picture. Storage policies allow each authenticated user to manage only files in their own user-ID folder.
