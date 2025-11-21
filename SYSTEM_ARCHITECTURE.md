# Healthcare Appointment System - Architecture Overview

## System Overview
A bilingual (English/Tagalog) healthcare appointment booking system with React frontend, Express backend, and Firebase Firestore database, deployed on Render.

---

## Technology Stack

### Frontend
- **Framework**: React 19.2.0
- **UI Library**: Tailwind CSS
- **Language Support**: English & Tagalog (state persisted via `localStorage`)
- **Routing/State**: Manual view management inside `App.js` (no client-side router)
- **Deployment**: Frontend hosted separately (static hosting)

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js 5.1.0 (`HealthCare-Backend/service.js`)
- **Database**: Firebase Firestore accessed through Firebase Admin SDK (preferred) with Web SDK fallback
- **Authentication**: Custom username/password endpoints with bcrypt hashing and admin JWT cookies
- **Deployment**: Render.com

### Database
- **Platform**: Firebase Firestore (NoSQL document database)
- **Collections**: 
  - `users` (each document contains user profile + embedded `appointments` array)
  - `admins` (admin accounts for system administration)
  - `availability` (tracks available appointment slots per date/time/service)

---

## System Flow: From Sign-Up to Appointment Submission

### **PART 1: USER AUTHENTICATION**

#### **1. Sign-Up Process**
1. User selects language (English/Tagalog) → saved to localStorage
2. User clicks "Sign Up" → `App.js` navigates to `Signup` component
3. User fills out form (firstName, lastName, age, cityDistrict, barangay, phone, username, password)
4. Frontend auto-generates suggested username: `${first2Letters}${last2Letters}${barangayNumber}`
5. User can edit username if needed
6. Frontend performs real-time availability checks:
   - `checkUsernameAvailability()` → GET `/api/check-username/:username`
   - `checkPhoneAvailability()` → GET `/api/check-phone/:phone`
7. User clicks "Sign Up" → validation runs
8. If valid, confirmation screen shows with all entered data
9. User reviews information → clicks "Confirm & Continue"
10. Frontend calls `signup()` from `src/utils/api.js`
11. POST request to `https://healthcare-for-render.onrender.com/api/signup`
12. Backend (`service.js` lines 566-687):
    - Validates all required fields (including username)
    - Enforces strong password policy (≥8 chars, ≥2 uppercase, ≥2 lowercase, ≥2 digits)
    - Checks username uniqueness via query
    - Checks phone number uniqueness (normalized, digits-only comparison)
    - Creates deterministic user ID: `${normalizedFirstName}__${normalizedBarangay}`
    - Checks if user already exists (by ID and legacy documents)
    - Normalizes names (removes accents, whitespace) and barangay (extracts numeric key)
    - Normalizes phone numbers to digits-only for duplicate prevention
    - Hashes password using bcrypt (10 rounds)
    - Creates user document in `users` collection with:
      - firstName, lastName, age, cityDistrict, barangay, number, username
      - verified: false (default)
      - password: hashedPassword
      - createdAt timestamp
      - empty `appointments: []` array
13. Backend returns success + user data (without password)
14. Frontend saves user to localStorage → navigates to Dashboard

#### **2. Login Process**
1. User clicks "Log In" from landing page
2. User enters username + password
3. Frontend calls `login()` from `src/utils/api.js`
4. POST request to `https://healthcare-for-render.onrender.com/api/login`
5. Backend (`service.js` lines 694-756):
   - Queries Firestore `users` collection for document with matching username
   - Verifies password using `bcrypt.compare()`
   - Returns user data (without password)
6. Frontend saves user to localStorage → navigates to Dashboard
7. **Admin Login (Parallel)**: If credentials match admin account, frontend calls `/api/admin/login`:
   - Backend queries `admins` collection by username
   - Verifies password with bcrypt
   - Issues HttpOnly JWT cookie (`admin_token`) with 2-hour expiration
   - Cookie configured: `secure` in production, `sameSite: 'none'` (production) or `'lax'` (dev)
   - Frontend redirects to Admin Panel on success

---

### **PART 2: APPOINTMENT BOOKING**

#### **3. Dashboard Load**
1. User lands on Dashboard (`src/component/Dashboard.js`)
2. `useEffect` automatically calls `loadAppointments()` on mount
3. GET request to `/api/appointments/user/:userId`
4. Backend fetches user document → returns `appointments` array
5. Frontend displays appointments list

#### **4. Scheduling an Appointment**
1. User clicks "Schedule an Appointment"
2. Modal opens (`AppointmentScheduler` component) - multi-step wizard
3. **Step 1 - Service Selection**: User selects service type:
   - General Check-up
   - Free Dental Services
   - Laboratory Services
   - Free Vaccination
   - Animal Bite Treatments
4. **Step 2 - Date Selection**: 
   - Calendar shows available dates (only service-specific days enabled)
   - Each date shows remaining slots count
   - Frontend subscribes to Firestore `availability` collection for real-time updates
   - Uses `formatDateId()` to create document keys: `YYYY-MM-DD__serviceId`
5. **Step 3 - Time Selection**:
   - Time slots displayed (e.g., 7:00 AM - 11:00 AM in 30-min intervals)
   - Slots disabled when fully booked (0 remaining)
   - Optional: Algorithm recommends optimal slot using `findOptimalAppointmentSlot()`
6. **Step 4 - Personal Assessment**:
   - Q1: Medications/Maintenance (checkboxes: medications, maintenance, no)
   - Q2: Allergies (yes/no, with subcategories: medication/food/other, specific items)
   - Q3: Family medical history (checkboxes: diabetes, heart disease, hepatitis, asthma, hypertension, cancer, others)
7. User clicks "Submit"
8. Frontend calls `handleAppointmentSubmit()` in Dashboard
9. POST request to `https://healthcare-for-render.onrender.com/api/appointments`
10. Request body: `{ userId, service, selectedDate, selectedTime, assessment: {...}, createdAt }`
11. Backend (`service.js` lines 952-1006):
    - Validates userId exists
    - Creates appointment ID: `apt_${timestamp}_${random}`
    - Creates appointment object with status: 'confirmed'
    - Fetches user document from Firestore
    - Adds appointment to user's `appointments` array
    - Updates user document in Firestore
    - Returns success + appointment data
12. Frontend calls `decrementTimeRemaining()` to atomically reduce availability slot count
13. Frontend refreshes appointments list
14. Modal closes → Dashboard shows new appointment

#### **5. Editing an Appointment**
1. User clicks "View Details" on an appointment
2. User clicks "Edit"
3. Same scheduler modal opens with pre-filled data
4. User modifies fields → clicks "Submit"
5. PUT request to `/api/appointments/:appointmentId`
6. Backend finds appointment across all users → updates it in Firestore
7. Frontend refreshes appointments list

#### **6. Deleting an Appointment**
1. User clicks "Delete" on an appointment
2. Confirmation dialog appears
3. User confirms → DELETE request to `/api/appointments/:appointmentId`
4. Backend finds and removes appointment from user's array
5. Frontend calls `incrementTimeRemaining()` to restore availability slot
6. Frontend refreshes appointments list

#### **7. Forgot Password Flow**
1. User clicks "Forgot Password" from login page
2. `ForgotPassword` component opens
3. **Step 1 - Identity Verification**:
   - User enters: username, firstName, lastName, barangay, phone number
   - Frontend validates all fields
   - POST request to `/api/auth/verify-identity`
   - Backend performs normalized matching:
     - Username: exact match
     - Names: normalized (whitespace collapsed, accents removed, case-insensitive)
     - Barangay: normalized (extracts numeric key, removes "barangay"/"brgy" keywords)
     - Phone: digits-only comparison
4. If verification succeeds, UI shows password reset form
5. **Step 2 - Password Reset**:
   - User enters new password + confirmation
   - Frontend validates password meets requirements
   - POST request to `/api/auth/reset-password` with all identity fields + newPassword
   - Backend re-verifies identity, hashes new password, updates user document
6. Success message shown → user returns to login

---

## Backend Architecture

### **File Structure**
```
HealthCare-Backend/
├── service.js              # Main Express server + API endpoints
├── package.json            # Dependencies (express, firebase, bcrypt, cors)
├── serviceAccountKey.json  # Firebase Admin SDK credentials (local dev)
└── node_modules/           # Installed packages
```

### **service.js Structure**

#### **Initialization (lines 1-422)**
- **Firebase Setup** (Priority Order):
  1. **Web SDK Check First**: Checks for Web SDK config env vars (`FIREBASE_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_PROJECT_ID`, `FIREBASE_STORAGE_BUCKET`, `FIREBASE_MESSAGING_SENDER_ID`, `FIREBASE_APP_ID`)
  2. **If Web SDK config present**: Initializes Firebase Web SDK and sets it as `primaryDb` (this is what happens in Render with env vars)
  3. **If Web SDK config missing**: Initializes Firebase Admin SDK as fallback:
     - Attempts to load credentials from: `FIREBASE_SERVICE_ACCOUNT` env var → `GOOGLE_APPLICATION_CREDENTIALS` → local `serviceAccountKey.json`
     - Sets Admin SDK as `primaryDb`
  - **Note**: In production (Render), if all Web SDK env vars are set, **Web SDK is the primary database connection**, not Admin SDK
  - Database helper functions (`dbHelpers`) abstract differences between Admin SDK and Web SDK, allowing seamless switching
- **Express Setup**:
  - Creates Express app
  - Configures CORS with dynamic origin resolution:
    - Reads `CLIENT_ORIGIN` env var (CSV list of allowed origins)
    - Defaults to `http://localhost:3000` in development
    - Supports credentials (cookies) for admin authentication
  - Adds JSON body parser and cookie parser middleware
- **Admin Authentication**:
  - JWT secret from `ADMIN_JWT_SECRET` env var (defaults to insecure value for dev)
  - Cookie name: `admin_token`
  - Cookie settings: HttpOnly, secure in production, 2-hour expiration
  - `requireAdmin` middleware validates JWT and checks role
  - `ensureAdminSeed()` function creates initial admin on startup if env vars provided:
    - `ADMIN_USERNAME`, `ADMIN_PASSWORD_HASH` (preferred) or `ADMIN_INITIAL_PASSWORD`
    - Creates document in `admins` collection with format: `admin_${username}`
- **Normalization Functions**:
  - `normalizeName()`: trims, lowercases, removes accents/diacritics
  - `normalizeBarangay()`: removes "barangay"/"brgy" keywords, extracts numeric key
  - `normalizeWhitespace()`: collapses multiple spaces, trims
  - Phone normalization: digits-only extraction for duplicate prevention

#### **API Endpoints**

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/admin/login` | Create admin session (HttpOnly JWT cookie) |
| POST | `/api/admin/logout` | Destroy admin session cookie |
| GET | `/api/admin/me` | Validate current admin session |
| GET | `/api/check-username/:username` | Check user-name availability |
| GET | `/api/check-phone/:phone` | Check phone number availability |
| POST | `/api/signup` | Create new user account |
| POST | `/api/login` | Authenticate existing user |
| POST | `/api/auth/verify-identity` | Validate identity for password reset |
| POST | `/api/auth/reset-password` | User-initiated password reset (after verification) |
| GET | `/api/users` | Get all users (admin protected) |
| GET | `/api/users/:userId` | Get specific user |
| PUT | `/api/users/:id/password` | Admin password reset |
| PUT | `/api/users/:id/verified` | Mark/unmark user as verified |
| DELETE | `/api/users/:userId` | Delete user (admin) |
| GET | `/api/appointments/user/:userId` | Get user's appointments |
| POST | `/api/appointments` | Create new appointment |
| PUT | `/api/appointments/:appointmentId` | Update appointment |
| PUT | `/api/appointments/:appointmentId/status` | Update appointment status (admin) |
| DELETE | `/api/appointments/:appointmentId` | Delete appointment |

#### **Database Operations**
All data is stored in Firebase Firestore:

**Collection: `users`**
- **Document ID**: Deterministic format `${normalizedFirstName}__${normalizedBarangay}`
- **Document Structure**:
  ```json
  {
    "firstName": "John",
    "lastName": "Doe",
    "age": 25,
    "cityDistrict": "District 1",
    "barangay": "Barangay 662",
    "number": "09123456789",
    "username": "jodo662",
    "password": "$2a$10$hashedpasswordhere...",
    "verified": false,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "appointments": [
      {
        "id": "apt_1234567890_abc123",
        "userId": "john__barangay 662",
        "service": "general",
        "selectedDate": "2024-02-15",
        "selectedTime": "9:00 AM",
        "assessment": {
          "taking": ["medications"],
          "allergies": {
            "hasAllergies": true,
            "selectedGroups": ["medication", "food"],
            "subcategory": ["medication:antibiotics", "food:seafood"],
            "details": { "medication": "...", "food": "...", "other": "" }
          },
          "familyHistory": {
            "hasHistory": true,
            "selections": ["diabetes", "hypertension"],
            "otherDetails": "..."
          }
        },
        "createdAt": "2024-01-15T00:00:00.000Z",
        "status": "confirmed"
      }
    ]
  }
  ```

**Collection: `admins`**
- **Document ID**: `admin_${username}`
- **Document Structure**:
  ```json
  {
    "username": "admin",
    "password": "$2a$10$hashedpassword...",
    "role": "admin",
    "createdAt": "2024-01-01T00:00:00.000Z"
  }
  ```

**Collection: `availability`**
- **Document ID**: `${YYYY-MM-DD}__${serviceId}` (e.g., `2024-02-15__general`)
- **Purpose**: Tracks remaining appointment slots per date/time/service
- **Document Structure**:
  ```json
  {
    "times": {
      "07-00-AM": 5,
      "07-30-AM": 3,
      "08-00-AM": 2,
      "08-30-AM": 0,
      ...
    },
    "defaultCapacity": 5,
    "serviceId": "general",
    "updatedAt": "2024-01-15T00:00:00.000Z"
  }
  ```
- **Operations**: Uses Firestore transactions for atomic increment/decrement to prevent race conditions

---

## Deployment: Render.com

### **Backend Deployment**
1. Push code to Git repository (GitHub/GitLab)
2. Create new Web Service on Render
3. Connect Git repository
4. Configure settings:
   - **Build Command**: `npm install`
   - **Start Command**: `node service.js`
   - **Environment Variables**:
     - `PORT`: 10000 (assigned by Render)
     - `FIREBASE_SERVICE_ACCOUNT`: JSON string of service account key
     - `FIREBASE_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_PROJECT_ID`, etc.
5. Render builds Docker container → deploys server
6. Render provisions URL: `https://healthcare-for-render.onrender.com`

### **How Render Handles the Backend**
1. **Initial Deployment**: Render clones repo → installs dependencies → builds server
2. **Runtime**: Node.js runs `service.js` → Express listens on assigned PORT
3. **Request Handling**:
   - Request arrives at Render URL → Load balancer routes to server instance
   - Express middleware (CORS, JSON parsing) processes request
   - Route handler extracts data → calls Firebase Firestore
   - Response sent back to client
4. **Scaling**: Render auto-scales based on traffic
5. **Sleep Policy**: Free tier spins down after 15 min inactivity
6. **Restart**: Render automatically restarts if server crashes

---

## Frontend-Backend Communication

### **API Configuration**
- **Base URL**: `https://healthcare-for-render.onrender.com/api`
- **Protocol**: HTTPS
- **Format**: REST API with JSON request/response
- **Headers**: `Content-Type: application/json`

### **Error Handling**
- Network errors caught in `handleApiError()` function
- Backend returns standardized error responses: `{ success: false, message: "..." }`
- Frontend displays error messages in UI

---

## Security Features

1. **Password Hashing**: bcrypt with 10 rounds
2. **Password Requirements**: Minimum 8 characters, ≥2 uppercase, ≥2 lowercase, ≥2 digits
3. **No Password Transmission**: Backend never returns password (even hashed) in API responses
4. **Admin Authentication**: JWT tokens stored in HttpOnly cookies (prevents XSS attacks)
5. **CORS**: Configurable allowed origins via `CLIENT_ORIGIN` env var, credentials enabled
6. **Input Validation**: Both frontend and backend validate required fields
7. **Normalization**: Prevents duplicate accounts via name/barangay/phone normalization
8. **Username Uniqueness**: Enforced via Firestore queries and availability checks
9. **Phone Uniqueness**: Digits-only comparison prevents duplicates across formatting variations
10. **Identity Verification**: Forgot password requires exact match on multiple normalized fields
11. **Firebase Security**: Firestore rules restrict access (if configured)
12. **Transaction Safety**: Availability updates use Firestore transactions to prevent race conditions

---

## Session Management

- **localStorage**: User data persists across page refreshes
- **Fields Saved**:
  - `userData`: Complete user object (no password)
  - `selectedLanguage`: User's language preference
  - `currentView`: Current page/screen
- **Admin Session**: Successful admin login sets an HttpOnly `admin_token` cookie scoped to the API domain; `adminLogout` clears it server-side
- **Logout**: `handleLogout` clears localStorage data and the client can call `/api/admin/logout` when leaving the Admin Panel

---

## Data Flow Summary

```
User Action → React Component → API Call → Express Backend → Firebase Firestore
                                      ↓
User Interface ← State Update ← API Response ← JSON Response ← Database Query
```

---

## Key Design Decisions

1. **Storing appointments in user documents** instead of separate collection (avoids composite indexes, simpler queries)
2. **Deterministic user IDs** (firstName + barangay) for faster lookups without queries
3. **Username-based authentication** instead of email (simpler for barangay context, auto-generated suggestions)
4. **Separate availability collection** tracks slots per date/time/service to enable real-time booking limits
5. **Firestore transactions** for availability updates to prevent double-booking race conditions
6. **Normalization functions** prevent duplicate accounts despite formatting variations (spaces, accents, phone formats)
7. **Admin JWT in HttpOnly cookies** instead of localStorage (more secure, prevents XSS)
8. **Multi-step appointment wizard** improves UX by breaking complex form into manageable steps
9. **Real-time availability** via Firestore `onSnapshot` subscriptions for live slot counts
10. **Greedy recommendation algorithm** suggests optimal appointment slots based on date proximity, availability, and time preference
11. **Service-specific availability** allows different booking rules per healthcare service type
12. **Mock data fallback** in frontend for testing when backend is down
13. **Bilingual UI** using content objects for easy translation management
14. **Session persistence** via localStorage for better UX
15. **Render deployment** for easy backend hosting with minimal configuration
16. **Dual Firebase SDK support** (Admin SDK preferred, Web SDK fallback) for deployment flexibility

---

## Testing & Development

- **Frontend**: React app runs on `localhost:3000` (via `npm start`)
- **Backend**: Express server runs on `localhost:5000` (via `node service.js` or `npm start`)
- **Backend URL Config**: `API_BASE_URL` in `src/utils/api.js` points to Render in production
- **Mock Mode**: Set `shouldUseMockData()` to `true` in `api.js` for offline testing

---

## Additional System Features

### **Admin Panel**
- **Access**: Protected by `requireAdmin` middleware (JWT cookie validation)
- **Features**:
  - View all users with filtering/sorting (name, age, registration date)
  - Toggle user verification status (verified/unverified checkbox)
  - Reset user passwords (admin-initiated)
  - Delete user accounts
  - View all appointments across all users
  - Filter appointments by status (active/done/missed)
  - Update appointment status (confirmed → done/missed)
  - View detailed appointment information (assessment data, service type)
  - Sort appointments by date, time, or user name
- **Session Management**: Validates admin session on mount, shows error if expired

### **Availability Management**
- **Real-time Updates**: Frontend subscribes to Firestore `availability` collection documents
- **Slot Capacity**: Default 5 slots per time slot, configurable per service
- **Atomic Operations**: `decrementTimeRemaining()` and `incrementTimeRemaining()` use Firestore transactions
- **Service-Specific**: Each service type (general, dental, lab, vax, bite) has separate availability tracking
- **Date Format**: Document IDs use `YYYY-MM-DD__serviceId` format for efficient querying

### **Appointment Recommendation Algorithm**
- **Location**: `src/utils/appointmentAlgorithm.js`
- **Algorithm**: Greedy selection based on weighted scoring:
  - Date score (35%): Prefers earlier dates
  - Availability score (25%): Prefers dates with more total slots
  - Time preference (20%): Prefers mid-morning slots (8:30-9:00 AM optimal)
  - Per-slot remaining (20%): Prefers time slots with more remaining capacity
- **Output**: Returns recommended date/time with reasoning scores

### **Personal Assessment System**
- **Three-Question Flow**:
  1. Current medications/maintenance (checkboxes)
  2. Allergies (yes/no → subcategories → specific items → details)
  3. Family medical history (checkboxes for conditions + optional details)
- **Data Structure**: Nested object stored in appointment `assessment` field
- **Admin View**: Full assessment displayed in Admin Panel appointment details

### **Username Generation**
- **Algorithm**: `${first2Letters}${last2Letters}${barangayNumber}`
- **Example**: "John Doe" in "Barangay 662" → `jodo662`
- **User Editable**: Users can modify suggested username if taken
- **Real-time Validation**: Frontend checks availability as user types

## Summary Statistics

- **Frontend Size**: ~8 component files + utilities
- **Backend Size**: 1 main file (service.js) with ~1,378 lines
- **API Endpoints**: 18 endpoints
- **Database Collections**: 3 (`users`, `admins`, `availability`)
- **Supported Languages**: 2 (English, Tagalog)
- **Deployment**: Render.com (backend), static host (frontend)
- **Authentication Methods**: 2 (username/password for users, JWT cookies for admins)

