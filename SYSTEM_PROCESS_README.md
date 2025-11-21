## BaranggayHealthCare — System Process Overview

This document explains, in detail, how the application flows from the moment a user opens a page through authentication, admin interactions, appointment scheduling/cancellation, and logout. It covers the frontend render lifecycle, which components are involved, and how the frontend interacts with backend services / APIs (Firebase or custom APIs in `src/utils`). Use this as a developer-facing guide to understand system movement and responsibilities.

---

## High-level architecture (quick)

- Frontend: React single-page app (entry `src/index.js` / `src/App.js`). UI components live in `src/component/` (e.g., `Login.js`, `Signup.js`, `Dashboard.js`, `AdminPanel.js`, `AppointmentScheduler.js`). Styling via Tailwind (`tailwind.config.js`) and `index.css`.
- Backend: Custom Express service (`HealthCare-Backend/service.js`) that fronts Firebase Firestore. Frontend talks to it through helper APIs in `src/utils/api.js`. Business logic helpers live in `src/utils/appointmentAlgorithm.js` and `src/utils/availability.js`.

Responsibilities:
- Frontend: render views, manage local state, call backend for auth and data, show feedback.
- Backend (Express + Firestore): authentication (signup/login/password reset), user profiles, appointments storage, availability and scheduling enforcement, admin actions (CRUD on appointments/users), and CORS/JWT enforcement for privileged endpoints.

---

## Contract & data shapes (summary)

Inputs/Outputs (examples):
- Signup: `{ firstName, lastName, age, barangay, number, username, password }` → backend creates Firestore user doc with hashed password and empty `appointments` array
- Login: `{ username, password }` → backend responds with `{ success, user }` (no tokens; UI stores the payload in `localStorage`)
- Admin login: `{ username, password }` → backend sets HttpOnly `admin_token` cookie when credentials match a Firestore admin record
- Appointment create: `{ userId, formAnswers, selectedDate, selectedTime, serviceType }` → appended to the user's `appointments` array with generated id + timestamps
- Availability query: `{ date, serviceId }` → Firestore `availability` document resolved via helper functions

Minimal example embedded appointment record:

- id: string (`apt_${timestamp}_${random}`)
- userId: string (matches parent document id)
- serviceType: string
- selectedDate: ISO string (YYYY-MM-DD)
- selectedTime: human-readable label (e.g., `9:00 AM`)
- status: `'confirmed' | 'done' | 'missed' | 'cancelled'`
- createdAt: ISO timestamp
- symptoms / assessment fields: objects captured from the scheduler form

Edge cases to consider:
- Username collisions (`check-username` endpoint handles this)
- Phone number duplicates (normalized comparison)
- Overlapping appointments (Firestone availability + server-side checks)
- Network/API failures and retries
- Admin session expiry (JWT cookie limited to 2 hours)

---

## Frontend render & data flow (page open → interactive)

1. App entry: user opens index.html → `src/index.js` mounts `App`.
2. `App.js` reads persisted values (`selectedLanguage`, `currentView`, `userData`) from `localStorage` to hydrate initial state, then stores updates back via `useEffect`.
3. Manual routing inside `App.js` switches between top-level views (LanguageSelection, Landing, Login, Signup, Dashboard, ForgotPassword, AdminPanel) based on `currentView`.
4. When a page mounts, it fetches required data via `src/utils/api.js` (Express endpoints backed by Firestore) and updates component state. Components re-render on state changes.

Notes on rendering:
- Keep components small: each page composes smaller components (e.g., `Dashboard` contains `AppointmentList`, `AvailabilityCalendar`, etc.).
- Use optimistic UI only when safe (e.g., adding a local item while awaiting server confirm) — appointment creation should wait for server acknowledgement to prevent conflicts.

---

## Authentication flows

Files: `src/component/Login.js`, `Signup.js`, `ForgotPassword.js`, supporting utilities in `src/utils/api.js`, and backend logic in `HealthCare-Backend/service.js`.

Common patterns:
- Signup: user fills the multi-step form → component runs client validation (name/age/phone/password rules) → `signup()` helper posts to `/api/signup`. Backend enforces the same validations, hashes the password, stores the user document, and returns sanitized profile data. UI saves the payload to `localStorage` and jumps to the Dashboard.
- Login: user provides username/password → `login()` helper posts to `/api/login`. Backend queries Firestore by username, validates the bcrypt hash, and responds with profile data. The component also attempts `adminLogin()`; when credentials match an admin record the backend sets an HttpOnly cookie and the UI redirects to `AdminPanel`.
- Forgot password: flow starts in `ForgotPassword.js`. Step 1 posts identity answers to `/api/auth/verify-identity`. If successful, Step 2 submits the new password to `/api/auth/reset-password`, which rechecks the data, enforces password policy, and updates Firestore.

Security & errors:
- Client performs optimistic validation (e.g., password strength, required fields) but backend re-validates everything.
- Error messages are localized; sensitive routes return generic responses (e.g., "Wrong information") to prevent user enumeration.
- Admin session is limited to a 2-hour JWT cookie; middleware returns 401/403 which the UI surfaces as session-expired prompts.

---

## Signup/Login/Forgot Password — step-by-step (user perspective, with components & backend actions)

Signup flow:
1. User opens `Signup.js`.
2. As the user fills fields, the component offers a suggested username and validates phone format/password strength.
3. User presses "Sign Up" → client runs final validation; when successful a confirmation screen appears.
4. User confirms → `signup()` posts payload to `/api/signup`.
5. Backend normalizes strings, enforces password policy, checks username + phone uniqueness, hashes password, and writes the Firestore document.
6. Response returns `{ success, user, userId }`; UI saves the profile to `localStorage`, flips `currentView` to `"dashboard"`, and notifies the user.

Login flow:
1. User opens `Login.js` → enters username + password.
2. Component calls `login()` helper; UI shows loading spinner.
3. Backend looks up user by username, validates bcrypt hash, and responds with profile data (no password).
4. UI stores the payload, switches to Dashboard, and then calls `adminLogin()` with the same credentials.
5. If admin login succeeds, backend sets `admin_token` cookie; client navigates to Admin Panel and hides the standard login form.

Forgot password flow:
1. User opens `ForgotPassword.js` and completes identity verification fields (username, name, barangay, phone).
2. Component submits to `/api/auth/verify-identity`; backend normalizes each field and returns success only on an exact match.
3. When verified, UI enables the "set new password" step. User enters new password → `/api/auth/reset-password` stores the hash after rechecking requirements.
4. UI surfaces success message and directs the user back to login.

---

## Admin panel (features and how they move data)

File: `src/component/AdminPanel.js` (top-level). The AdminPanel composes tabs for:
- Manage users (list, view, change role, deactivate)
- Manage appointments (view all, filter, cancel, change status)
- System settings (availability calendars, service types)

How actions map to backend:
- List users: component calls `getAllUsers()` (`/api/users`) which requires the admin cookie.
- Reset password / mark verified / delete user: component invokes respective admin endpoints (`/api/users/:id/password`, `/api/users/:id/verified`, `/api/users/:userId`).
- Appointment status updates: `updateAppointmentStatus()` posts to `/api/appointments/:appointmentId/status`.
- Admin logout: `adminLogout()` clears the cookie and returns the UI to the landing page.

Security:
- Backend middleware (`requireAdmin`) guards all privileged routes by verifying the JWT cookie and ensuring `role === 'admin'`.
- Firestore operations flow through the server, so security rules should still back-stop access if direct client credentials are ever used.

---

## User dashboard & appointment scheduling

Files: `Dashboard.js`, `AppointmentScheduler.js`, `utils/appointmentAlgorithm.js`, `utils/availability.js`, and `utils/api.js`.

Typical schedule flow (user perspective):
1. User navigates to `Dashboard` which fetches the user's appointments (query `appointments` where userId==uid).
2. To create an appointment, the user opens `AppointmentScheduler.js`.
3. Scheduler queries availability for the chosen service/date using helpers in `src/utils/availability.js`, which talk directly to Firestore via the client SDK.
4. When the user selects a slot and confirms, the frontend calls the Express `createAppointment` endpoint. The server appends the appointment to the user's document and coordinates availability adjustments.
5. On success, user sees the new appointment in their dashboard. If the server rejects due to conflict, show an error and refresh availability.

Concurrency and conflict prevention:
- Race conditions when multiple users try to book the same slot are mitigated by server-side checks, but availability updates are not yet transactional—consider Firestore transactions for stronger guarantees.
- The client should re-fetch availability after failures and retry or ask the user to pick another slot.

Cancel / Delete appointment:
1. User clicks cancel on an appointment listed in `AppointmentList` (part of `Dashboard`).
2. Client calls an API (or deletes the `appointments/{id}` doc) setting status='cancelled' (or deletes depending on retention policy).
3. Backend triggers any necessary side-effects (e.g., freeing slot, notifying admin) via Cloud Function or database-triggered flows.

---

## Logging out

1. User clicks logout in the Dashboard header → `handleLogout` clears `localStorage` entries (`userData`, `selectedLanguage`, `currentView`) and resets in-memory state.
2. If the user is in the Admin Panel, the UI also calls `adminLogout()` so the backend clears the HttpOnly cookie.
3. Component state resets `currentView` to `"languageSelection"`, effectively booting the user to the welcome screen.

---

## Developer pointers (where to look, small checklist)

- Authentication helpers: `src/firebase.js` — contains initialization and wrappers. Start here to change auth behavior.
- API wrappers: `src/utils/api.js` — centralize network calls here; update if you add endpoints or Cloud Functions.
- Scheduling logic: `src/utils/appointmentAlgorithm.js` and `src/utils/availability.js` — the heart of appointment conflict resolution.
- UI components: `src/component/` — follow component names above for UX flows.

Quick changes to consider:
- Move critical scheduling checks to a Cloud Function if they are currently enforced only client-side.
- Add tests for `appointmentAlgorithm.js` to validate edge cases (overlaps, daylight-savings, timezone handling).

---

## Error handling & observability

- Surface friendly messages to users for common errors (invalid input, full slot, auth failure).
- Log important server-side events (appointment created/cancelled, role change) to a secure log (Cloud Functions + Stackdriver / Firebase logs).
- Add client-side breadcrumbs around scheduling steps to help reproduce user issues.

---

## Security notes

- Set strong `ADMIN_JWT_SECRET` and `CLIENT_ORIGIN` environment variables in production; never rely on defaults.
- Sanitize user inputs before writing to the database (especially free-text notes).
- Mirror backend protections with restrictive Firestore security rules as a second line of defense.

---

## Final checklist when modifying flows

1. Update UI components and add user feedback for all operations.
2. Ensure server-side checks exist for all critical invariants (appointment uniqueness, role changes).
3. Add or update tests for scheduling algorithms.
4. Update this README when adding new major flows or API endpoints.

---

If you want, I can also:
- Add inline diagrams (ASCII flowcharts) for the most critical flows (signup and appointment creation).
- Create a short developer-runbook for deploying Firebase rules and Cloud Functions.

End of document.
