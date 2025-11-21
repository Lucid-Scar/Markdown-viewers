# Database Entity Relationship Diagram - Visual

## Mermaid ERD Diagram

This diagram shows the relationships between all entities in the Healthcare Appointment System database.

```mermaid
erDiagram
    USERS ||--o{ APPOINTMENTS : "has many"
    
    USERS {
        string id "PK"
        string firstName
        string lastName
        number age
        string barangay
        string cityDistrict
        string number
        string username "unique"
        string password "hashed"
        boolean verified
        timestamp createdAt
    }
    
    APPOINTMENTS {
        string id "PK"
        string userId "FK"
        string service
        string selectedDate
        string selectedTime
        object assessment
        timestamp createdAt
        timestamp updatedAt
        string status
    }
    
    ASSESSMENT {
        array taking
        object allergies
        object familyHistory
    }
    
    ALLERGIES {
        string hasAllergies
        array selectedGroups
        array subcategory
        object details
    }
    
    FAMILY_HISTORY {
        string hasHistory
        array selections
        string otherDetails
    }
    
    ADMINS {
        string id "PK"
        string username "unique"
        string password "hashed"
        string role
        timestamp createdAt
    }
    
    AVAILABILITY {
        string id "PK"
        object times
        number defaultCapacity
        string serviceId
        timestamp updatedAt
    }
    
    SERVICES {
        string id "general|dental|lab|vax|bite"
        array days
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

## Simplified Collection View

```
┌─────────────────────────────────────────────────────────────┐
│                    FIREBASE FIRESTORE                       │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────┐        ┌──────────┐      ┌──────────────┐
   │  USERS  │        │  ADMINS  │      │ AVAILABILITY │
   └─────────┘        └──────────┘      └──────────────┘
        │
        │ (embedded array)
        ▼
   ┌─────────────┐
   │APPOINTMENTS │
   └─────────────┘
        │
        │ (embedded object)
        ▼
   ┌────────────┐
   │ ASSESSMENT │
   └────────────┘
        │
   ┌───┴───┐
   ▼       ▼
┌──────┐ ┌──────────────┐
│ALLER-│ │FAMILY_HISTORY│
│GIES  │ └──────────────┘
└──────┘
```

---

## Document Structure Examples

### USERS Document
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
  "password": "$2a$10$...",
  "verified": false,
  "createdAt": "2025-01-15T00:00:00.000Z",
  "appointments": [
    {
      "id": "apt_1234567890_abc123",
      "userId": "john__barangay 662",
      "service": "general",
      "selectedDate": "2025-02-15",
      "selectedTime": "9:00 AM",
      "assessment": { ... },
      "createdAt": "2025-01-15T00:00:00.000Z",
      "status": "confirmed"
    }
  ]
}
```

### ADMINS Document
```json
{
  "id": "admin_admin",
  "username": "admin",
  "password": "$2a$10$...",
  "role": "admin",
  "createdAt": "2025-01-01T00:00:00.000Z"
}
```

### AVAILABILITY Document
```json
{
  "id": "2025-01-15__general",
  "times": {
    "07-00-AM": 4,
    "07-30-AM": 3,
    "08-00-AM": 2,
    "08-30-AM": 0,
    "09-00-AM": 5
  },
  "defaultCapacity": 4,
  "serviceId": "general",
  "updatedAt": "2025-01-15T10:30:00.000Z"
}
```

---

## Relationship Cardinality

| Relationship | Type | Description |
|--------------|------|-------------|
| USERS → APPOINTMENTS | One-to-Many | One user can have many appointments (embedded array) |
| APPOINTMENTS → ASSESSMENT | One-to-One | Each appointment has one assessment object |
| ASSESSMENT → ALLERGIES | One-to-One | Assessment contains one allergies object |
| ASSESSMENT → FAMILY_HISTORY | One-to-One | Assessment contains one family history object |
| APPOINTMENTS → SERVICES | Many-to-One | Many appointments reference one service type |
| AVAILABILITY → SERVICES | Many-to-One | Many availability docs track one service type |

---

## Key Constraints

1. **Unique Constraints**:
   - `users.username` - must be unique
   - `users.number` - phone number must be unique (normalized)
   - `users.id` - document ID is unique (deterministic)

2. **Foreign Key Relationships**:
   - `appointments.userId` → `users.id`
   - `appointments.service` → `services.id` (logical reference)
   - `availability.serviceId` → `services.id` (logical reference)

3. **Embedded Data**:
   - Appointments are embedded in users (not separate collection)
   - Assessment is embedded in appointments
   - Allergies and Family History are embedded in assessment

---

## Data Access Patterns

### Read Patterns:
1. **Get User + Appointments**: Single document read from `users/{userId}`
2. **Get All Users**: Query entire `users` collection
3. **Get Availability**: Read `availability/{date}__{service}` document
4. **Get Admin**: Read `admins/{admin_username}` document

### Write Patterns:
1. **Create Appointment**: Update `users/{userId}` document, append to `appointments` array
2. **Update Availability**: Transaction on `availability/{date}__{service}` document
3. **Create User**: Create new document in `users` collection
4. **Update Appointment Status**: Update specific item in `users/{userId}.appointments[]` array

---

## Notes

- **NoSQL Design**: Document-based, not relational
- **Embedded vs. Referenced**: Appointments embedded for performance
- **Real-time**: Availability uses Firestore real-time listeners
- **Atomic Updates**: Transactions used for availability to prevent race conditions
- **Deterministic IDs**: Predictable document IDs avoid composite index queries

