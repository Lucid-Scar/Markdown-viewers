# Source Folder Analysis - Healthcare Appointment System

## 📁 Project Overview

This is a **bilingual (English/Tagalog) healthcare appointment booking system** built with React 19.2.0, Tailwind CSS, and Firebase Firestore. The system allows users to schedule appointments for various healthcare services in a barangay (Philippine community) health center.

---

## 🏗️ Architecture Overview

### **Technology Stack**
- **Frontend Framework**: React 19.2.0
- **Styling**: Tailwind CSS 3.4.18
- **Backend API**: Express.js service (`HealthCare-Backend/service.js`) deployed on Render
- **Database**: Firebase Firestore (NoSQL) accessed via either Firebase Admin SDK (server credentials) or Firebase Web SDK (client-style credentials) with a runtime fallback
- **Authentication**: Custom username/password flow with bcrypt hashing and JWT cookies for admin sessions
- **State Management**: React Hooks (`useState`, `useEffect`, `useCallback`)
- **Build Tool**: Create React App (`react-scripts` 5.0.1)

---

## 📂 Folder Structure

```
src/
├── App.js                      # Main application router/state manager
├── index.js                    # React app entry point
├── index.css                   # Global styles
├── firebase.js                 # Firebase configuration
├── tailwind.config.js          # Tailwind CSS configuration
│
├── assets/                     # Static assets
│   ├── phFlag.png             # Philippine flag icon
│   └── usFlag.png             # US flag icon
│
├── component/                  # React components
│   ├── AdminPanel.js          # Admin dashboard (user/appointment management)
│   ├── AppointmentScheduler.js # Multi-step appointment booking form
│   ├── Dashboard.js           # Main user dashboard (appointment management)
│   ├── LandingPage.js         # Public landing page with services
│   ├── LanguageSelection.js   # Initial language selection screen
│   ├── Login.js               # User login form
│   └── Signup.js              # User registration form
│
├── data/                       # Static data
│   └── barangays.js           # Barangay address data (Paco, Manila)
│
└── utils/                      # Utility functions
    ├── api.js                 # API client (REST calls to backend)
    ├── appointmentAlgorithm.js # Greedy algorithm for optimal slot selection
    └── availability.js        # Firebase availability management
```

---

## 🔑 Key Components

### **1. App.js** (Main Router)
- **Purpose**: Central state management and navigation controller
- **Key Features**:
  - Manages user session persistence via `localStorage`
  - Handles language selection (English/Tagalog)
  - Routes between: Language Selection → Landing → Login/Signup → Dashboard → Admin Panel
  - Stores user data, language preference, and current view in browser storage
- **State Management**:
  - `selectedLanguage`: 'en' | 'tl' | null
  - `currentView`: 'languageSelection' | 'landing' | 'login' | 'signup' | 'dashboard' | 'admin'
  - `userData`: User object from backend (stored in localStorage)

### **2. Dashboard.js** (User Dashboard)
- **Purpose**: Main user interface after login
- **Key Features**:
  - Displays user's appointments (loaded from Firebase via backend API)
  - Allows scheduling new appointments
  - Edit/delete existing appointments
  - View account information and settings
  - Language switching
  - Logout functionality
- **Data Flow**:
  - Loads appointments on mount via `getUserAppointments(userId)`
  - Creates appointments via `createAppointment(userId, data)`
  - Updates appointments via `updateAppointment(appointmentId, data)`
  - Deletes appointments via `deleteAppointment(appointmentId)`
  - Manages availability slots (decrements/increments) when booking/canceling

### **3. AppointmentScheduler.js** (Booking Form)
- **Purpose**: Multi-step appointment booking wizard
- **Steps**:
  1. **Service Selection**: Choose from 5 services (General Check-up, Dental, Lab, Vaccination, Animal Bite)
  2. **Date Selection**: Calendar view with real-time availability from Firebase
  3. **Time Selection**: Available time slots for selected date
  4. **Personal Assessment**: Health questionnaire (medications, allergies, family history)
- **Key Features**:
  - Real-time availability tracking via Firebase Firestore
  - AI-powered slot recommendation using greedy algorithm
  - Service-specific scheduling (different days/times per service)
  - Capacity management (tracks remaining slots per time slot)
  - Live updates via Firebase `onSnapshot` listeners

### **4. Login.js & Signup.js** (Authentication)
- **Login.js**:
  - Username/password authentication against the Express API (`/api/login`)
  - Attempts privileged login via `/api/admin/login`; on success the backend issues a secure HttpOnly cookie and the UI routes to `AdminPanel`
  - Includes input validation, password visibility toggle, and localized messaging
- **Signup.js**:
  - Multi-step registration with confirmation screen
  - Auto-generated username (first 2 letters of first name + last 2 letters of last name + barangay number)
  - Username/phone availability checking
  - Form validation (name, age, phone, password)
  - Password policy enforcement: at least 8 chars with ≥2 uppercase, ≥2 lowercase, and ≥2 digits
  - Barangay autocomplete dropdown
  - Password requirements: min 6 characters, at least 2 numbers

### **5. AdminPanel.js** (Admin Dashboard)
- **Purpose**: Administrative interface for managing users and appointments
- **Features**:
  - **Users Tab**: View all users, filter/sort, verify users, reset passwords, delete users
  - **Appointments Tab**: View all appointments, filter by status (active/done/missed), update appointment status
  - Password-protected actions (requires admin password)
  - Expandable appointment details (shows personal assessment data)

### **6. LandingPage.js** (Public Landing Page)
- **Purpose**: Marketing/landing page before login
- **Features**:
  - Service carousel (displays available healthcare services)
  - Contact information section
  - Responsive navbar with mobile menu
  - Login/Signup buttons
  - Language switching option

### **7. LanguageSelection.js** (Language Picker)
- **Purpose**: Initial screen for language selection
- **Features**:
  - English/Tagalog selection
  - Flag icons for visual identification
  - Sets language preference in localStorage

---

## 🔧 Utility Files

### **1. api.js** (API Client)
- **Purpose**: Centralized API communication with backend
- **Base URL**: `https://healthcare-for-render.onrender.com/api`
- **Functions**:
  - `signup(userData)`: Create new user account
  - `login(credentials)`: Authenticate user
  - `adminLogin({ username, password })` / `adminLogout()`: Manage admin cookie sessions
  - `getCurrentAdmin()`: Check if the current cookie session is still valid
  - `getUserAppointments(userId)`: Get user's appointments
  - `createAppointment(userId, data)`: Create new appointment
  - `updateAppointment(appointmentId, data)`: Update appointment
  - `deleteAppointment(appointmentId)`: Delete appointment
  - `checkUsernameAvailability(username)`: Check if username is available
  - `checkPhoneAvailability(phone)`: Check if phone number is available
  - `getAllUsers()`: Get all users (admin)
  - `setUserVerified(userId, verified)`: Verify/unverify user (admin)
  - `resetPasswordAdmin(userId, newPassword)`: Reset user password (admin)
  - `deleteUser(userId)`: Delete user (admin)
  - `updateAppointmentStatus(appointmentId, status)`: Update appointment status

### **2. appointmentAlgorithm.js** (Slot Recommendation)
- **Purpose**: Greedy algorithm for optimal appointment slot selection
- **Algorithm**:
  - Scores slots based on: date proximity (35%), availability (25%), time preference (20%), per-time capacity (20%)
  - Prefers mid-morning slots (8:30-10:00 AM) for elderly patients
  - Time complexity: O(n * m) where n = days, m = time slots
- **Functions**:
  - `findOptimalAppointmentSlot(availableDates, timeSlots)`: Returns best slot
  - `formatRecommendationReason(bestSlot, language)`: Formats recommendation for display

### **3. availability.js** (Firebase Availability Management)
- **Purpose**: Manages appointment availability in Firebase Firestore
- **Data Structure**:
  - Collection: `availability`
  - Document ID: `{YYYY-MM-DD}__{serviceId}` (e.g., `2025-01-15__general`)
  - Document: `{ times: { '08-30-AM': 4, '09-00-AM': 5, ... }, defaultCapacity: 5, serviceId: 'general' }`
- **Functions**:
  - `ensureDayTimes(date, timeSlots, defaultCapacity, serviceId)`: Initialize/ensure availability doc exists
  - `getTimeRemaining(date, timeLabel, serviceId)`: Get remaining slots for a time
  - `getAllTimesRemaining(date, timeSlots, defaultCapacity, serviceId)`: Get all times for a date
  - `decrementTimeRemaining(date, timeLabel, serviceId)`: Decrease availability (when booking)
  - `incrementTimeRemaining(date, timeLabel, serviceId)`: Increase availability (when canceling)
  - Uses Firebase transactions for atomic updates

### **4. barangays.js** (Barangay Data)
- **Purpose**: Static data for barangay addresses (Paco, Manila)
- **Functions**:
  - `getBarangaysForLocation(location)`: Get barangays for a location
  - `filterBarangays(searchTerm, location)`: Filter barangays by search term
- **Data**: Currently contains 43 barangays from Paco, Manila

---

## 🔄 Data Flow

### **User Registration Flow**
1. User selects language → `LanguageSelection.js`
2. User clicks "Sign Up" → `Signup.js`
3. User fills form → validation → confirmation screen
4. User confirms → `signup()` API call → backend validates fields (including strong password rule) and creates user in Firestore
5. Backend returns sanitized user data → saved to localStorage → navigate to Dashboard

### **User Login Flow**
1. User clicks "Log In" → `Login.js`
2. User enters username + password → `login()` helper posts to `/api/login`
3. Backend verifies hash, returns user profile (no password) → saved to localStorage → navigates to Dashboard
4. Component also attempts `/api/admin/login`; on success the backend sets an HttpOnly cookie and the UI routes to `AdminPanel`

### **Appointment Booking Flow**
1. User clicks "Schedule an Appointment" → `AppointmentScheduler.js` opens
2. User selects service → availability loaded from Firebase
3. User selects date → available times displayed
4. User selects time → personal assessment form
5. User submits → `createAppointment()` API call → backend saves to Firebase
6. Backend decrements availability → returns appointment data
7. Dashboard refreshes appointments list

### **Appointment Management Flow**
- **Edit**: User clicks "Edit" → `AppointmentScheduler.js` opens with pre-filled data → `updateAppointment()` → backend updates → availability adjusted
- **Delete**: User clicks "Delete" → confirmation → `deleteAppointment()` → backend deletes → availability incremented → list refreshed

---

## 🎨 Styling & UI

### **Design System**
- **Color Palette**:
  - Primary Green: `#31572c`, `#b5c99a`, `#e9f5db`
  - Accent: `#636e54`, `#99aa82`
  - Background: `#e9f5db`, `#eff1f5`, `#f2f2f2`
- **Typography**: Tailwind CSS default fonts
- **Responsive**: Mobile-first design with Tailwind breakpoints

### **UI Components**
- Modal dialogs (appointment scheduler, confirmation modals)
- Tables (admin panel, appointment lists)
- Forms (login, signup, appointment booking)
- Cards (service cards, appointment cards)
- Navigation (sticky navbar, mobile menu)

---

## 🔐 Security Features

1. **Password Hashing**: Backend uses bcrypt (10 rounds)
2. **Session Persistence**: User view-level data stored in `localStorage`; admin sessions rely on HttpOnly JWT cookies
3. **Input Validation**: Frontend and backend validation
4. **Admin Protection**: Admin login issues role-aware JWT; sensitive routes wrapped with middleware
5. **CORS**: Backend configured for cross-origin requests via env-driven whitelist
6. **Firebase Security**: Firestore rules (if configured) restrict access

---

## 🌐 Internationalization (i18n)

- **Supported Languages**: English ('en'), Tagalog ('tl')
- **Implementation**: Content objects in each component
- **Persistence**: Language preference saved in localStorage
- **Components**: All user-facing components support both languages

---

## 📊 Service Configuration

### **Available Services**
1. **General Check-up**: Monday, Wednesday, Friday (7:00 AM - 11:00 AM), 4 slots per time
2. **Free Dental Services**: Tuesday, Thursday (9:00 AM - 11:00 AM), 4 slots per time
3. **Laboratory Services**: Tuesday, Thursday (7:00 AM - 11:00 AM), 5 slots per time
4. **Free Vaccination**: Monday, Friday (9:00 AM - 3:00 PM), 4 slots per time
5. **Animal Bite Treatments**: Monday, Wednesday, Friday (8:00 AM - 3:00 PM), 4 slots per time

---

## 🐛 Known Issues & Limitations

1. **Session Security**: User data stored in localStorage (not secure for sensitive data)
2. **Admin Secret**: Backend falls back to a weak default `ADMIN_JWT_SECRET`; production deployments must override it
3. **Mock Data**: API has mock data fallback (currently disabled)
4. **Error Handling**: Basic error handling, could be improved
5. **Loading States**: Some components lack loading indicators
6. **Date Validation**: Calendar only shows 2025 (hardcoded year)
7. **Barangay Data**: Limited to Paco, Manila (43 barangays)

---

## 🚀 Deployment

### **Frontend**
- Build command: `npm run build`
- Output: `build/` folder (static files)
- Deploy to: Static hosting (Netlify, Vercel, GitHub Pages, etc.)

### **Backend**
- Deployed on: Render.com
- URL: `https://healthcare-for-render.onrender.com`
- Environment: Production

---

## 📈 Performance Considerations

1. **Firebase Queries**: Uses real-time listeners (`onSnapshot`) for availability
2. **State Management**: Uses React hooks (useState, useEffect, useCallback) for optimization
3. **API Calls**: Centralized in `api.js` with error handling
4. **Calendar Generation**: Generates full year calendar (could be optimized for lazy loading)
5. **Availability Caching**: Caches availability data in component state

---

## 🔮 Future Improvements

1. **Security**:
   - Implement JWT tokens for authentication
   - Move session management to secure HTTP-only cookies
   - Enforce strong, environment-managed admin secrets (no fallback defaults)

2. **Features**:
   - Email notifications for appointments
   - SMS reminders
   - Appointment history
   - User profile editing
   - Password reset via email
   - Multi-location support (expand beyond Paco, Manila)

3. **UI/UX**:
   - Loading skeletons
   - Better error messages
   - Accessibility improvements (ARIA labels, keyboard navigation)
   - Dark mode support

4. **Performance**:
   - Lazy loading for calendar
   - Pagination for appointments list
   - Optimistic UI updates
   - Service worker for offline support

5. **Testing**:
   - Unit tests for utilities
   - Integration tests for API calls
   - E2E tests for user flows

---

## 📝 Code Quality Notes

### **Strengths**
- ✅ Well-organized component structure
- ✅ Bilingual support throughout
- ✅ Real-time availability tracking
- ✅ Comprehensive form validation
- ✅ Error handling in API calls
- ✅ Responsive design

### **Areas for Improvement**
- ⚠️ Large component files (Dashboard.js: 1561 lines, AppointmentScheduler.js: 1379 lines)
- ⚠️ Some duplicate code (validation, formatting)
- ⚠️ Hardcoded values (calendar year 2025, default secrets in backend)
- ⚠️ Missing TypeScript (would improve type safety)
- ⚠️ Limited error boundaries
- ⚠️ No unit tests

---

## 🎯 Summary

This is a **well-structured React application** for a healthcare appointment booking system. It features:
- Bilingual support (English/Tagalog)
- Real-time availability tracking via Firebase
- Multi-step appointment booking with health assessment
- Admin panel for user/appointment management
- Responsive design with Tailwind CSS
- RESTful API integration with Express backend

The codebase is **production-ready** but could benefit from:
- Security improvements (JWT tokens, secure sessions)
- Code refactoring (split large components)
- Testing (unit, integration, E2E)
- Performance optimizations (lazy loading, pagination)

Overall, this is a **functional and feature-rich healthcare appointment system** suitable for barangay health centers in the Philippines.

