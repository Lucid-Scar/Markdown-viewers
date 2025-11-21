# Entity Relationship Diagram (ERD) - Healthcare Appointment System

## Database Overview
This system uses **Firebase Firestore** (NoSQL document database) with three main collections: `users`, `admins`, and `availability`.

## Terminology: PK and FK

**PK = Primary Key**
- The **unique identifier** for each document in a collection
- In Firestore, this is the **Document ID**
- Examples:
  - `users` collection: Document ID = `"john__barangay 662"` (PK)
  - `admins` collection: Document ID = `"admin_admin"` (PK)
  - `availability` collection: Document ID = `"2025-01-15__general"` (PK)

**FK = Foreign Key**
- A **reference** to another document's Primary Key
- Used to establish relationships between collections
- Examples:
  - In an `appointment` object: `userId: "john__barangay 662"` (FK) → references `users` document
  - In an `availability` document: `serviceId: "general"` (FK) → references service configuration

**Note**: Since this is a NoSQL database, relationships are more flexible than in SQL. Some relationships are:
- **Embedded** (appointments stored inside user documents)
- **Referenced** (using IDs to link documents)
- **Logical** (service IDs reference frontend configuration, not database documents)

---

## Visual ERD Diagram

```mermaid
erDiagram
    USERS ||--o{ APPOINTMENTS : "has many"
    USERS {
        string id "PK: firstName__barangay"
        string firstName
        string lastName
        number age
        string barangay
        string cityDistrict
        string number "phone"
        string username "unique"
        string password "hashed"
        boolean verified
        timestamp createdAt
        array appointments "embedded"
    }
    
    APPOINTMENTS {
        string id "PK: apt_timestamp_random"
        string userId "FK: references users.id"
        string service "general|dental|lab|vax|bite"
        string selectedDate "YYYY-MM-DD"
        string selectedTime "HH:MM AM/PM"
        object assessment
        timestamp createdAt
        timestamp updatedAt
        string status "confirmed|done|missed"
    }
    
    ASSESSMENT {
        array taking "medications|maintenance|no"
        object allergies
        object familyHistory
    }
    
    ALLERGIES {
        string hasAllergies "yes|no"
        array selectedGroups "medication|food|other"
        array subcategory "medication:antibiotics, etc."
        object details "medication|food|other"
    }
    
    FAMILY_HISTORY {
        string hasHistory "yes|no"
        array selections "diabetes|heart|hepatitis|asthma|hypertension|cancer|Others"
        string otherDetails
    }
    
    ADMINS {
        string id "PK: admin_username"
        string username "unique"
        string password "hashed"
        string role "admin"
        timestamp createdAt
    }
    
    AVAILABILITY {
        string id "PK: YYYY-MM-DD__serviceId"
        object times "key: HH-MM-AM/PM, value: remaining slots"
        number defaultCapacity
        string serviceId "general|dental|lab|vax|bite"
        timestamp updatedAt
    }
    
    SERVICES {
        string id "general|dental|lab|vax|bite"
        array days "0-6 (Sun-Sat)"
        array timeSlots
        number capacityPerSlot
    }
    
    APPOINTMENTS ||--|| ASSESSMENT : "contains"
    ASSESSMENT ||--|| ALLERGIES : "has"
    ASSESSMENT ||--|| FAMILY_HISTORY : "has"
    APPOINTMENTS }o--|| SERVICES : "references"
    AVAILABILITY }o--|| SERVICES : "tracks"
```

---

## Collection Details

### 1. **USERS Collection**

**Document ID Format**: `{normalizedFirstName}__{normalizedBarangay}`  
**Example**: `john__barangay 662`

**Fields**:
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `id` | string | Document ID (PK) | Format: `firstName__barangay` |
| `firstName` | string | User's first name | Required |
| `lastName` | string | User's last name | Required |
| `age` | number | User's age | Required, integer |
| `barangay` | string | Barangay name | Required |
| `cityDistrict` | string | City district | Optional |
| `number` | string | Phone number | Required, unique |
| `username` | string | Login username | Required, unique |
| `password` | string | Hashed password | bcrypt hash |
| `verified` | boolean | Admin verification status | Default: false |
| `createdAt` | timestamp | Account creation date | ISO string |
| `appointments` | array | Embedded appointments | Array of appointment objects |

**Relationships**:
- **One-to-Many** with `APPOINTMENTS` (embedded array)
- Each user can have multiple appointments

---

### 2. **APPOINTMENTS (Embedded in Users)**

**Note**: Appointments are stored as an **embedded array** within user documents, not as a separate collection.

**Structure**:
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `id` | string | Appointment ID (PK) | Format: `apt_{timestamp}_{random}` |
| `userId` | string | Reference to user | FK: `users.id` |
| `service` | string | Service type | `general`, `dental`, `lab`, `vax`, `bite` |
| `selectedDate` | string | Appointment date | Format: `YYYY-MM-DD` |
| `selectedTime` | string | Appointment time | Format: `HH:MM AM/PM` |
| `assessment` | object | Personal assessment | See ASSESSMENT structure |
| `createdAt` | timestamp | Creation date | ISO string |
| `updatedAt` | timestamp | Last update date | ISO string |
| `status` | string | Appointment status | `confirmed`, `done`, `missed` |

**Assessment Object Structure**:
```json
{
  "taking": ["medications", "maintenance"] | ["no"],
  "allergies": {
    "hasAllergies": "yes" | "no",
    "selectedGroups": ["medication", "food", "other"],
    "subcategory": ["medication:antibiotics", "food:seafood", ...],
    "details": {
      "medication": "string",
      "food": "string",
      "other": "string"
    }
  },
  "familyHistory": {
    "hasHistory": "yes" | "no",
    "selections": ["diabetes", "heart", "hepatitis", "asthma", "hypertension", "cancer", "Others"],
    "otherDetails": "string"
  }
}
```

**Relationships**:
- **Many-to-One** with `USERS` (via `userId`)
- **One-to-One** with `ASSESSMENT`
- **Many-to-One** with `SERVICES` (via `service` field)

---

### 3. **ADMINS Collection**

**Document ID Format**: `admin_{username}`  
**Example**: `admin_admin`

**Fields**:
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `id` | string | Document ID (PK) | Format: `admin_{username}` |
| `username` | string | Admin username | Required, unique |
| `password` | string | Hashed password | bcrypt hash |
| `role` | string | User role | Always `"admin"` |
| `createdAt` | timestamp | Account creation date | ISO string |

**Relationships**:
- **Independent** entity (no foreign keys)

---

### 4. **AVAILABILITY Collection**

**Document ID Format**: `{YYYY-MM-DD}__{serviceId}`  
**Example**: `2025-01-15__general`

**Fields**:
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `id` | string | Document ID (PK) | Format: `YYYY-MM-DD__serviceId` |
| `times` | object | Time slot availability | Key: `HH-MM-AM/PM`, Value: number (remaining slots) |
| `defaultCapacity` | number | Default slots per time | Integer, typically 4-5 |
| `serviceId` | string | Service identifier | `general`, `dental`, `lab`, `vax`, `bite` |
| `updatedAt` | timestamp | Last update timestamp | ISO string |

**Times Object Example**:
```json
{
  "times": {
    "07-00-AM": 4,
    "07-30-AM": 3,
    "08-00-AM": 2,
    "08-30-AM": 0,
    "09-00-AM": 5,
    ...
  }
}
```

**Relationships**:
- **Many-to-One** with `SERVICES` (via `serviceId`)

---

### 5. **SERVICES (Configuration - Not Stored in DB)**

**Note**: Service configurations are defined in the frontend code (`AppointmentScheduler.js`), not stored in Firestore.

**Service Types**:
| Service ID | Name | Days Available | Time Slots | Capacity Per Slot |
|------------|------|----------------|------------|-------------------|
| `general` | General Check-up | Mon, Wed, Fri (1,3,5) | 7:00 AM - 11:00 AM (9 slots) | 4 |
| `dental` | Free Dental Services | Tue, Thu (2,4) | 9:00 AM - 11:00 AM (5 slots) | 4 |
| `lab` | Laboratory Services | Tue, Thu (2,4) | 7:00 AM - 11:00 AM (9 slots) | 5 |
| `vax` | Free Vaccination | Mon, Fri (1,5) | 9:00 AM - 3:00 PM (10 slots) | 4 |
| `bite` | Animal Bite Treatments | Mon, Wed, Fri (1,3,5) | 8:00 AM - 3:00 PM (12 slots) | 4 |

**Relationships**:
- **One-to-Many** with `APPOINTMENTS` (via `service` field)
- **One-to-Many** with `AVAILABILITY` (via `serviceId` field)

---

## Relationship Summary

1. **USERS ↔ APPOINTMENTS**: One-to-Many (embedded)
   - One user can have many appointments
   - Appointments are stored as an array within the user document

2. **APPOINTMENTS ↔ SERVICES**: Many-to-One
   - Many appointments can reference one service type
   - Relationship via `service` field in appointment

3. **AVAILABILITY ↔ SERVICES**: Many-to-One
   - Many availability documents track one service type
   - Relationship via `serviceId` field in availability document

4. **APPOINTMENTS ↔ ASSESSMENT**: One-to-One
   - Each appointment contains one assessment object
   - Assessment is embedded within the appointment

5. **ADMINS**: Independent entity
   - No relationships with other collections

---

## Key Design Decisions

### 1. **Embedded Appointments**
- Appointments are stored as an array within user documents rather than a separate collection
- **Pros**: Faster reads (single document fetch), atomic updates
- **Cons**: Document size limits (Firestore max 1MB per document), harder to query across users

### 2. **Deterministic Document IDs**
- User IDs: `firstName__barangay` (normalized)
- Admin IDs: `admin_{username}`
- Availability IDs: `YYYY-MM-DD__serviceId`
- **Pros**: Predictable, no composite index queries needed
- **Cons**: Less flexible, requires normalization

### 3. **Availability Tracking**
- Separate collection for real-time slot tracking
- Uses Firestore transactions for atomic updates
- **Pros**: Prevents double-booking, real-time updates
- **Cons**: Additional collection to maintain

### 4. **Service Configuration**
- Services defined in frontend code, not database
- **Pros**: Easy to update without database migration
- **Cons**: Configuration scattered, harder to manage centrally

---

## Index Requirements

Firestore automatically creates indexes for:
- Single-field queries (e.g., `username` in `users`)
- Document ID lookups

**Composite Indexes** (if needed):
- None currently required (deterministic IDs avoid composite queries)

---

## Data Flow Examples

### Creating an Appointment:
1. User selects service, date, time
2. Frontend checks `availability/{date}__{service}` document
3. If slot available, create appointment in `users/{userId}/appointments[]`
4. Decrement availability using Firestore transaction
5. Update `users/{userId}` document with new appointment

### Querying User Appointments:
1. Fetch `users/{userId}` document
2. Extract `appointments` array from document
3. Filter/sort appointments in memory (frontend)

### Admin Viewing All Appointments:
1. Fetch all documents from `users` collection
2. Extract and flatten all `appointments` arrays
3. Sort/filter in memory (backend or frontend)

---

## Notes

- **NoSQL Design**: This is a document-based database, not relational SQL
- **Embedded vs. Referenced**: Appointments are embedded (not referenced) for performance
- **Real-time Updates**: Availability uses Firestore real-time listeners for live updates
- **Atomic Operations**: Availability updates use transactions to prevent race conditions
- **Normalization**: Names, barangays, and phone numbers are normalized for duplicate prevention

