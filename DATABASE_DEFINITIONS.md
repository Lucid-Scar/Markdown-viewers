# Database Definitions - Healthcare Appointment System

Simple and complete reference for all database structures, fields, and constraints.

---

## Collections Overview

| Collection | Document ID Format | Purpose |
|------------|-------------------|---------|
| `users` | `{firstName}__{barangay}` | User accounts and profiles |
| `admins` | `admin_{username}` | Administrator accounts |
| `availability` | `{YYYY-MM-DD}__{serviceId}` | Appointment slot availability tracking |

---

## 1. USERS Collection

### Document Structure
**Collection Name**: `users`  
**Document ID**: `{normalizedFirstName}__{normalizedBarangay}` (e.g., `"john__barangay 662"`)

### Fields

| Field Name | Type | Required | Unique | Description | Example |
|------------|------|----------|--------|-------------|---------|
| `id` | string | Yes | Yes | Document ID (Primary Key) | `"john__barangay 662"` |
| `firstName` | string | Yes | No | User's first name | `"John"` |
| `lastName` | string | Yes | No | User's last name | `"Doe"` |
| `age` | number | Yes | No | User's age (integer) | `25` |
| `barangay` | string | Yes | No | Barangay name | `"Barangay 662"` |
| `cityDistrict` | string | No | No | City district name | `"District 1"` |
| `number` | string | Yes | Yes* | Phone number | `"09123456789"` |
| `username` | string | Yes | Yes | Login username | `"jodo662"` |
| `password` | string | Yes | No | Hashed password (bcrypt) | `"$2a$10$..."` |
| `verified` | boolean | No | No | Admin verification status | `false` |
| `createdAt` | timestamp | Yes | No | Account creation date (ISO string) | `"2025-01-15T00:00:00.000Z"` |
| `appointments` | array | No | No | Array of appointment objects | See below |

*Phone number uniqueness is enforced by normalization (digits only comparison)

### Appointments Array Structure

Each item in the `appointments` array is an object with:

| Field Name | Type | Required | Description | Example |
|------------|------|----------|-------------|---------|
| `id` | string | Yes | Unique appointment ID | `"apt_1234567890_abc123"` |
| `userId` | string | Yes | Reference to user document ID (FK) | `"john__barangay 662"` |
| `service` | string | Yes | Service type identifier | `"general"`, `"dental"`, `"lab"`, `"vax"`, `"bite"` |
| `selectedDate` | string | Yes | Appointment date (YYYY-MM-DD) | `"2025-02-15"` |
| `selectedTime` | string | Yes | Appointment time (HH:MM AM/PM) | `"9:00 AM"` |
| `assessment` | object | Yes | Personal health assessment | See Assessment Object |
| `createdAt` | timestamp | Yes | Creation timestamp (ISO string) | `"2025-01-15T00:00:00.000Z"` |
| `updatedAt` | timestamp | No | Last update timestamp (ISO string) | `"2025-01-16T10:30:00.000Z"` |
| `status` | string | Yes | Appointment status | `"confirmed"`, `"done"`, `"missed"` |

### Assessment Object Structure

| Field Name | Type | Required | Description | Valid Values |
|------------|------|----------|-------------|--------------|
| `taking` | array | Yes | Medications/maintenance being taken | `["medications"]`, `["maintenance"]`, `["no"]`, or combinations (excluding "no" with others) |
| `allergies` | object | Yes | Allergy information | See Allergies Object |
| `familyHistory` | object | Yes | Family medical history | See Family History Object |

### Allergies Object Structure

| Field Name | Type | Required | Description | Valid Values |
|------------|------|----------|-------------|--------------|
| `hasAllergies` | string | Yes | Whether user has allergies | `"yes"`, `"no"` |
| `selectedGroups` | array | Conditional* | Selected allergy categories | `["medication"]`, `["food"]`, `["other"]`, or combinations |
| `subcategory` | array | Conditional* | Specific allergy subcategories | `["medication:antibiotics"]`, `["food:seafood"]`, etc. |
| `details` | object | Conditional* | Detailed allergy information | `{ medication: "...", food: "...", other: "..." }` |

*Required if `hasAllergies === "yes"`

**Subcategory Format**: `"{group}:{specific}"` (e.g., `"medication:antibiotics"`, `"food:seafood"`)

**Valid Subcategories**:
- Medication: `"medication:antibiotics"`, `"medication:painrelievers"`, `"medication:others"`
- Food: `"food:seafood"`, `"food:nuts"`, `"food:dairy"`, `"food:others"`
- Other: Requires `details.other` text field

### Family History Object Structure

| Field Name | Type | Required | Description | Valid Values |
|------------|------|----------|-------------|--------------|
| `hasHistory` | string | Yes | Whether family has medical history | `"yes"`, `"no"` |
| `selections` | array | Conditional* | Selected conditions | `["Diabetes"]`, `["Heart Diseases"]`, `["Hepatitis"]`, `["Asthma"]`, `["Hypertension"]`, `["Cancer"]`, `["Others"]` |
| `otherDetails` | string | Conditional** | Additional details | Free text |

*Required if `hasHistory === "yes"`  
**Required if `selections` includes `"Others"`

---

## 2. ADMINS Collection

### Document Structure
**Collection Name**: `admins`  
**Document ID**: `admin_{username}` (e.g., `"admin_admin"`)

### Fields

| Field Name | Type | Required | Unique | Description | Example |
|------------|------|----------|--------|-------------|---------|
| `id` | string | Yes | Yes | Document ID (Primary Key) | `"admin_admin"` |
| `username` | string | Yes | Yes | Admin username | `"admin"` |
| `password` | string | Yes | No | Hashed password (bcrypt) | `"$2a$10$..."` |
| `role` | string | Yes | No | User role (always "admin") | `"admin"` |
| `createdAt` | timestamp | Yes | No | Account creation date (ISO string) | `"2025-01-01T00:00:00.000Z"` |

---

## 3. AVAILABILITY Collection

### Document Structure
**Collection Name**: `availability`  
**Document ID**: `{YYYY-MM-DD}__{serviceId}` (e.g., `"2025-01-15__general"`)

### Fields

| Field Name | Type | Required | Description | Example |
|------------|------|----------|-------------|---------|
| `id` | string | Yes | Document ID (Primary Key) | `"2025-01-15__general"` |
| `times` | object | Yes | Time slot availability map | `{ "07-00-AM": 4, "07-30-AM": 3, ... }` |
| `defaultCapacity` | number | Yes | Default slots per time slot | `4` or `5` |
| `serviceId` | string | Yes | Service identifier | `"general"`, `"dental"`, `"lab"`, `"vax"`, `"bite"` |
| `updatedAt` | timestamp | Yes | Last update timestamp (ISO string) | `"2025-01-15T10:30:00.000Z"` |

### Times Object Structure

**Format**: Object with keys as normalized time strings and values as numbers

**Key Format**: `"{HH}-{MM}-{AM|PM}"` (e.g., `"07-00-AM"`, `"09-30-AM"`, `"01-00-PM"`)

**Value**: Number representing remaining available slots (0 or positive integer)

**Example**:
```json
{
  "times": {
    "07-00-AM": 4,
    "07-30-AM": 3,
    "08-00-AM": 2,
    "08-30-AM": 0,
    "09-00-AM": 5
  }
}
```

---

## 4. Service Types (Configuration)

**Note**: Services are defined in frontend code, not stored in database. Listed here for reference.

| Service ID | Service Name | Days Available* | Time Slots | Capacity Per Slot |
|------------|--------------|-----------------|------------|-------------------|
| `general` | General Check-up | Mon, Wed, Fri (1,3,5) | 7:00 AM - 11:00 AM (9 slots) | 4 |
| `dental` | Free Dental Services | Tue, Thu (2,4) | 9:00 AM - 11:00 AM (5 slots) | 4 |
| `lab` | Laboratory Services | Tue, Thu (2,4) | 7:00 AM - 11:00 AM (9 slots) | 5 |
| `vax` | Free Vaccination | Mon, Fri (1,5) | 9:00 AM - 3:00 PM (10 slots) | 4 |
| `bite` | Animal Bite Treatments | Mon, Wed, Fri (1,3,5) | 8:00 AM - 3:00 PM (12 slots) | 4 |

*Days: 0=Sunday, 1=Monday, 2=Tuesday, 3=Wednesday, 4=Thursday, 5=Friday, 6=Saturday

---

## Data Validation Rules

### Users Collection
1. **Username**: Must be unique across all users
2. **Phone Number**: Must be unique (normalized to digits only for comparison)
3. **Password**: Must meet requirements:
   - Minimum 8 characters
   - At least 2 uppercase letters
   - At least 2 lowercase letters
   - At least 2 numbers
4. **User ID**: Format must be `{firstName}__{barangay}` (normalized)

### Appointments Array
1. **Service**: Must be one of: `"general"`, `"dental"`, `"lab"`, `"vax"`, `"bite"`
2. **Date**: Format must be `YYYY-MM-DD`
3. **Time**: Format must be `HH:MM AM/PM` (e.g., `"9:00 AM"`)
4. **Status**: Must be one of: `"confirmed"`, `"done"`, `"missed"`
5. **Assessment.taking**: 
   - Cannot be empty array
   - If includes `"no"`, must be only `["no"]`
   - Cannot combine `"no"` with other values
6. **Assessment.allergies**:
   - If `hasAllergies === "yes"`, must have at least one `selectedGroups`
   - If `selectedGroups` includes `"other"`, `details.other` must be non-empty
   - If subcategory includes `"{group}:others"`, corresponding `details.{group}` must be non-empty
7. **Assessment.familyHistory**:
   - If `hasHistory === "yes"`, `selections` must be non-empty array
   - If `selections` includes `"Others"`, `otherDetails` must be non-empty

### Availability Collection
1. **Document ID**: Format must be `{YYYY-MM-DD}__{serviceId}`
2. **Service ID**: Must be one of valid service IDs
3. **Times Object**: 
   - Keys must match normalized time format
   - Values must be non-negative integers
   - Values cannot exceed `defaultCapacity`

---

## Relationship Rules

### Users → Appointments
- **Type**: One-to-Many (embedded)
- **Rule**: Each user can have multiple appointments
- **Implementation**: Appointments stored as array in user document
- **Constraint**: `appointment.userId` must match parent user's `id`

### Appointments → Services
- **Type**: Many-to-One (logical reference)
- **Rule**: Many appointments can reference one service type
- **Implementation**: `appointment.service` field contains service ID
- **Constraint**: Service ID must be valid (one of 5 service types)

### Availability → Services
- **Type**: Many-to-One (logical reference)
- **Rule**: Many availability documents track one service type
- **Implementation**: `availability.serviceId` field contains service ID
- **Constraint**: Service ID must be valid (one of 5 service types)

---

## Data Normalization Rules

### Name Normalization
- Trim whitespace
- Convert to lowercase
- Remove accents/diacritics (NFD normalization)

### Barangay Normalization
- Remove "barangay" or "brgy" keywords
- Collapse punctuation to spaces
- Prefer numeric identifier if available
- Convert to lowercase

### Phone Number Normalization
- Extract digits only for uniqueness comparison
- Original format preserved in database

### Time Key Normalization
- Format: `"HH:MM AM/PM"` → `"HH-MM-AM"` or `"HH-MM-PM"`
- Hour padded to 2 digits
- Example: `"8:30 AM"` → `"08-30-AM"`

---

## Example Documents

### Complete User Document Example
```json
{
  "id": "john__barangay 662",
  "firstName": "John",
  "lastName": "Doe",
  "age": 25,
  "barangay": "Barangay 662",
  "cityDistrict": "District 1",
  "number": "09123456789",
  "username": "jodo662",
  "password": "$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy",
  "verified": false,
  "createdAt": "2025-01-15T00:00:00.000Z",
  "appointments": [
    {
      "id": "apt_1705276800000_abc123",
      "userId": "john__barangay 662",
      "service": "general",
      "selectedDate": "2025-02-15",
      "selectedTime": "9:00 AM",
      "assessment": {
        "taking": ["medications"],
        "allergies": {
          "hasAllergies": "yes",
          "selectedGroups": ["medication", "food"],
          "subcategory": ["medication:antibiotics", "food:seafood"],
          "details": {
            "medication": "Penicillin",
            "food": "Shrimp and crab",
            "other": ""
          }
        },
        "familyHistory": {
          "hasHistory": "yes",
          "selections": ["Diabetes", "Hypertension"],
          "otherDetails": ""
        }
      },
      "createdAt": "2025-01-15T10:30:00.000Z",
      "status": "confirmed"
    }
  ]
}
```

### Complete Admin Document Example
```json
{
  "id": "admin_admin",
  "username": "admin",
  "password": "$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy",
  "role": "admin",
  "createdAt": "2025-01-01T00:00:00.000Z"
}
```

### Complete Availability Document Example
```json
{
  "id": "2025-01-15__general",
  "times": {
    "07-00-AM": 4,
    "07-30-AM": 3,
    "08-00-AM": 2,
    "08-30-AM": 0,
    "09-00-AM": 5,
    "09-30-AM": 4,
    "10-00-AM": 3,
    "10-30-AM": 2,
    "11-00-AM": 1
  },
  "defaultCapacity": 4,
  "serviceId": "general",
  "updatedAt": "2025-01-15T10:30:00.000Z"
}
```

---

## Index Requirements

Firestore automatically indexes:
- Document IDs (Primary Keys)
- Single-field queries

**No composite indexes required** - Deterministic document IDs avoid composite query needs.

---

## Constraints Summary

| Constraint Type | Collection | Field | Rule |
|----------------|------------|------|------|
| Unique | users | username | Must be unique across all users |
| Unique | users | number | Must be unique (normalized comparison) |
| Unique | users | id | Document ID is unique |
| Unique | admins | username | Must be unique across all admins |
| Unique | admins | id | Document ID is unique |
| Unique | availability | id | Document ID is unique |
| Foreign Key | appointments | userId | Must reference existing user.id |
| Enum | appointments | service | Must be: general, dental, lab, vax, bite |
| Enum | appointments | status | Must be: confirmed, done, missed |
| Enum | availability | serviceId | Must be: general, dental, lab, vax, bite |
| Format | appointments | selectedDate | Must be YYYY-MM-DD |
| Format | appointments | selectedTime | Must be HH:MM AM/PM |
| Format | availability | id | Must be YYYY-MM-DD__serviceId |
| Required | users | firstName, lastName, age, barangay, number, username, password | All required |
| Required | appointments | id, userId, service, selectedDate, selectedTime, assessment, createdAt, status | All required |
| Required | admins | username, password, role, createdAt | All required |
| Required | availability | times, defaultCapacity, serviceId, updatedAt | All required |

---

## Notes

- **NoSQL Design**: Document-based, not relational SQL
- **Embedded Data**: Appointments embedded in users for performance
- **Atomic Updates**: Availability uses Firestore transactions
- **Real-time**: Availability supports real-time listeners
- **Normalization**: Names, barangays, and phone numbers are normalized for consistency

