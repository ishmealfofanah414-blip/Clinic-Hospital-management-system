# Clinic Appointment & Medical Records System

A university-grade, full-stack medical administration and patient management system engineered with **Node.js**, **Express.js**, **PostgreSQL** (3NF Normalized), and **React.js** featuring a modern Green (#16A34A) & White interface.

---

## 📌 Project Overview & Objectives

The primary objective of this system is to enable clinic administrators and medical staff to manage clinical departments, physician registries, patient demographics, appointment scheduling, and treatment prescriptions within a centralized, normalized database architecture.

### Key Objectives
- **3NF Database Normalization**: Eliminate data redundancy, prevent insertion/deletion anomalies, and enforce atomic key relationships.
- **RESTful Backend Architecture**: Built using Express.js with strict parameterized SQL queries via `pg`, centralized error handling, and robust input validation.
- **Responsive React Dashboard**: Interactive SPA providing search, filtering, pagination, modal forms, toast alerts, and real-time metric counters.
- **Examination Ready**: Includes sample seeds, automated schema DDLs, and a complete Postman API collection for project defense and demonstration.

---

## 🛠️ Technology Stack

### Backend
- **Node.js**: Asynchronous JavaScript runtime engine.
- **Express.js**: Fast, minimalist web framework for REST API routing.
- **PostgreSQL**: Relational database management system (RDBMS).
- **`pg`**: Official PostgreSQL driver utilizing **parameterized queries exclusively** for SQL injection protection.
- **`dotenv`**: Environment variable configuration management.
- **`express-validator`**: Input payload sanitization and validation middleware.
- **`cors`**: Cross-Origin Resource Sharing enablement.
- **`helmet`**: HTTP security headers middleware.
- **`morgan`**: HTTP request logger middleware.
- **`nodemon`**: Development server hot-reloading tool.

### Frontend
- **React.js (Vite)**: Declarative UI component engine.
- **Axios**: Promise-based HTTP client for API integration.
- **React Router (v6)**: Dynamic SPA client-side routing.
- **Lucide React**: Modern iconography library.
- **Vanilla CSS**: CSS custom properties design tokens, glassmorphism, responsive grid & flexbox layouts.

### Testing & API Specs
- **Postman Collection**: `postman_collection.json` export v2.1.

---

## 📁 Project Folder Structure

```
clinic-appointment-and-medical-records/
├── backend/
│   ├── config/
│   │   └── db.js                 # PostgreSQL connection pool configuration
│   ├── controllers/
│   │   ├── departmentController.js
│   │   ├── doctorController.js
│   │   ├── patientController.js
│   │   ├── appointmentController.js
│   │   ├── prescriptionController.js
│   │   └── statsController.js
│   ├── database/
│   │   ├── schema.sql            # 3NF DDL Schema Script
│   │   └── seed.sql              # Realistic Sample Clinical Dataset
│   ├── middleware/
│   │   ├── errorHandler.js       # Centralized Error & 404 Handlers
│   │   └── validator.js          # Express-validator input middleware
│   ├── routes/
│   │   ├── departmentRoutes.js
│   │   ├── doctorRoutes.js
│   │   ├── patientRoutes.js
│   │   ├── appointmentRoutes.js
│   │   ├── prescriptionRoutes.js
│   │   └── statsRoutes.js
│   ├── utils/
│   │   └── apiResponse.js        # Standardized JSON response utilities
│   ├── .env.example
│   ├── schema.sql
│   ├── seed.sql
│   ├── server.js                 # Express server bootstrap
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Sidebar.jsx       # Navigation drawer (#16A34A theme)
│   │   │   ├── Navbar.jsx        # Admin header & dynamic route title
│   │   │   ├── StatCard.jsx      # Dashboard summary cards
│   │   │   ├── Table.jsx         # Reusable data grid with empty states
│   │   │   ├── Pagination.jsx   # Dynamic page switcher
│   │   │   ├── Modal.jsx         # Accessible modal overlay
│   │   │   ├── ConfirmDialog.jsx # Delete safety modal
│   │   │   └── Toast.jsx         # Feedback notification system
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Departments.jsx
│   │   │   ├── Doctors.jsx
│   │   │   ├── Patients.jsx
│   │   │   ├── Appointments.jsx
│   │   │   └── Prescriptions.jsx
│   │   ├── services/
│   │   │   └── api.js            # Axios client & endpoint handlers
│   │   ├── App.jsx
│   │   ├── index.css             # Theme design system & utility classes
│   │   └── main.jsx
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── postman_collection.json       # Postman v2.1 importable collection
├── README.md                     # University Documentation
└── package.json                  # Main root script runner
```

---

## 🗄️ Database Design & 3NF Normalization

### Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    DEPARTMENTS ||--o{ DOCTORS : "has many"
    DOCTORS ||--o{ APPOINTMENTS : "conducts"
    PATIENTS ||--o{ APPOINTMENTS : "books"
    APPOINTMENTS ||--o| PRESCRIPTIONS : "has one"

    DEPARTMENTS {
        int department_id PK
        string department_name UK
        text description
        timestamp created_at
    }

    DOCTORS {
        int doctor_id PK
        string employee_number UK
        string first_name
        string last_name
        string gender
        string email UK
        string phone
        string specialization
        int department_id FK
        timestamp created_at
    }

    PATIENTS {
        int patient_id PK
        string patient_number UK
        string first_name
        string last_name
        string gender
        date date_of_birth
        string phone
        string email UK
        text address
        string blood_group
        timestamp created_at
    }

    APPOINTMENTS {
        int appointment_id PK
        int patient_id FK
        int doctor_id FK
        date appointment_date
        time appointment_time
        string status
        text reason
        timestamp created_at
    }

    PRESCRIPTIONS {
        int prescription_id PK
        int appointment_id FK, UK
        text diagnosis
        text medication
        string dosage
        text instructions
        timestamp created_at
    }
```

### Normalization Proof (3NF Compliance)

1. **First Normal Form (1NF)**:
   - All columns contain **atomic (indivisible) values**.
   - No multi-valued attributes or repeating groups (e.g., patient names separated into `first_name` and `last_name`, address stored as single scalar text, phone and email normalized).
   - Every table features a single `SERIAL PRIMARY KEY`.

2. **Second Normal Form (2NF)**:
   - Satisfies 1NF.
   - Every non-key attribute is **fully functionally dependent on the entire Primary Key**.
   - Since all primary keys are single-column surrogate keys (`department_id`, `doctor_id`, `patient_id`, `appointment_id`, `prescription_id`), partial key dependencies are mathematically impossible.

3. **Third Normal Form (3NF)**:
   - Satisfies 2NF.
   - **No transitive dependencies exist**: Non-key attributes depend *only* on the primary key, not on other non-key attributes.
   - Department descriptions are stored in `departments`, not duplicated in `doctors`.
   - Doctor names/specializations are stored in `doctors`, not duplicated in `appointments`.
   - Patient demographics are stored in `patients`, not duplicated in `appointments`.
   - Prescriptions are strictly isolated in `prescriptions` and linked to `appointment_id` via a 1-to-1 unique constraint.

---

## ⚡ Installation & Setup Guide

### Prerequisites
- **Node.js**: v18.x or higher
- **PostgreSQL**: v14.x or higher
- **npm**: v9.x or higher

### Step 1: Clone & Install Dependencies

From the repository root directory, run:

```bash
npm run install:all
```

This installs packages across root, `backend/`, and `frontend/`.

---

### Step 2: Configure PostgreSQL Database

1. Open PostgreSQL terminal (`psql`) or PGAdmin and create a new database:

```sql
CREATE DATABASE clinic_db;
```

2. Execute the schema DDL script to create tables and indexes:

```bash
psql -U postgres -d clinic_db -f backend/database/schema.sql
```

3. Execute the seed script to populate realistic sample clinic data:

```bash
psql -U postgres -d clinic_db -f backend/database/seed.sql
```

---

### Step 3: Configure Environment Variables

Create `.env` file in the `backend/` directory (or modify `backend/.env.example`):

```env
PORT=5000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_postgres_password
DB_NAME=clinic_db
```

---

### Step 4: Run Application

#### Option A: Run Backend & Frontend Concurrently (2 Terminals)

**Terminal 1 (Backend Server):**
```bash
npm run backend
```
*Server runs at `http://localhost:5000` (Health Check: `http://localhost:5000/api/health`)*

**Terminal 2 (React Frontend SPA):**
```bash
npm run frontend
```
*Frontend runs at `http://localhost:3000`*

---

## 📡 REST API Documentation

All responses follow a consistent JSON envelope:

```json
{
  "success": true,
  "message": "Operation response message",
  "data": [],
  "pagination": { "total": 10, "page": 1, "limit": 10, "totalPages": 1 }
}
```

### 1. Departments API (`/api/departments`)
| Method | Endpoint | Description | Query / Body Params |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/departments` | Get paginated departments | `page`, `limit`, `search` |
| `GET` | `/api/departments/:id` | Get department details & doctor count | - |
| `POST` | `/api/departments` | Create department | `{ department_name, description }` |
| `PUT` | `/api/departments/:id` | Update department | `{ department_name, description }` |
| `DELETE` | `/api/departments/:id` | Delete department (checks doctor allocation) | - |

### 2. Doctors API (`/api/doctors`)
| Method | Endpoint | Description | Query / Body Params |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/doctors` | Get paginated doctors with joined dept | `page`, `limit`, `search`, `department_id`, `gender` |
| `GET` | `/api/doctors/:id` | Get doctor details & appointment count | - |
| `POST` | `/api/doctors` | Register new doctor | `{ employee_number, first_name, last_name, gender, email, phone, specialization, department_id }` |
| `PUT` | `/api/doctors/:id` | Update doctor profile | `{ employee_number, first_name, last_name, gender, email, phone, specialization, department_id }` |
| `DELETE` | `/api/doctors/:id` | Delete doctor record | - |

### 3. Patients API (`/api/patients`)
| Method | Endpoint | Description | Query / Body Params |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/patients` | Get paginated patient registry | `page`, `limit`, `search`, `blood_group`, `gender` |
| `GET` | `/api/patients/:id` | Get patient details & complete medical history | - |
| `POST` | `/api/patients` | Register new patient | `{ patient_number, first_name, last_name, gender, date_of_birth, phone, email, address, blood_group }` |
| `PUT` | `/api/patients/:id` | Update patient record | `{ patient_number, first_name, last_name, gender, date_of_birth, phone, email, address, blood_group }` |
| `DELETE` | `/api/patients/:id` | Purge patient record | - |

### 4. Appointments API (`/api/appointments`)
| Method | Endpoint | Description | Query / Body Params |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/appointments` | Get paginated appointment schedule | `page`, `limit`, `search`, `status`, `doctor_id` |
| `GET` | `/api/appointments/:id` | Get appointment details with prescription | - |
| `POST` | `/api/appointments` | Book appointment | `{ patient_id, doctor_id, appointment_date, appointment_time, status, reason }` |
| `PUT` | `/api/appointments/:id` | Update appointment or status | `{ patient_id, doctor_id, appointment_date, appointment_time, status, reason }` |
| `DELETE` | `/api/appointments/:id` | Cancel & delete appointment | - |

### 5. Prescriptions API (`/api/prescriptions`)
| Method | Endpoint | Description | Query / Body Params |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/prescriptions` | Get paginated clinical prescriptions | `page`, `limit`, `search` |
| `GET` | `/api/prescriptions/:id` | Get prescription details | - |
| `POST` | `/api/prescriptions` | Create prescription & mark appointment completed | `{ appointment_id, diagnosis, medication, dosage, instructions }` |
| `PUT` | `/api/prescriptions/:id` | Update prescription | `{ appointment_id, diagnosis, medication, dosage, instructions }` |
| `DELETE` | `/api/prescriptions/:id` | Delete prescription | - |

### 6. Dashboard Statistics (`/api/stats`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/stats/dashboard` | Returns metric counts (Departments, Doctors, Patients, Appointments, Completed, Scheduled) & recent appointments list |

---

## 🧪 Testing with Postman

1. Open Postman.
2. Click **Import** -> Select `postman_collection.json` located at the root of the workspace.
3. The collection is pre-configured with a `baseUrl` variable (`http://localhost:5000/api`).
4. Execute test requests for all CRUD routes across Departments, Doctors, Patients, Appointments, and Prescriptions.

---

## 📄 License & Presentation Note

This software system was developed for academic defense and database engineering evaluation. Built according to clean MVC principles and 3NF relational normalization standards.
