# Clinic Management System

A full-stack web application for digitizing and streamlining clinic operations, including patient registration, doctor management, appointment scheduling, consultations, prescriptions, and billing.

The system provides a centralized platform for patients, doctors, and administrators, with role-based access control and database-level safeguards to ensure data consistency and reliable appointment management.

## Overview

The Clinic Management System offers an integrated solution for managing the day-to-day operations of a healthcare facility. It connects patients, doctors, and administrative staff through a unified application.

**Key capabilities include:**
- Patient registration and profile management.
- Doctor and department administration.
- Appointment scheduling with conflict prevention.
- Consultation records and prescription management.
- Automated billing and payment status tracking.
- Secure authentication and role-specific dashboards.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React (Single Page Application) |
| Styling | Tailwind CSS (CDN) |
| Backend | Python, Flask |
| API Architecture | REST APIs |
| Database | Oracle Database |
| Database Interface | SQL*Plus |
| Database Connectivity | cx_Oracle |

## Core Modules

### 1. Authentication and Role-Based Access Control

The application supports three user roles, each with access to role-specific functionality.

| Role | Responsibilities |
|---|---|
| Admin | Manage doctors and departments, oversee clinic operations, and access system reports. |
| Doctor | View appointments, record consultations, and create prescriptions. |
| Patient | Register, log in, book appointments, and access medical records. |

**Authentication workflow:**
1. Users log in using their email/username and password.
2. Credentials are validated against the database.
3. Passwords are stored using hashing rather than plaintext.
4. Successful authentication redirects users to their respective dashboards.
5. Invalid credentials result in an appropriate error response.

### 2. Patient Management

- Register and maintain patient profiles.
- Store personal information, including name, age, gender, contact details, and address.
- Assign a unique Patient ID to each registered patient.
- Maintain patient records for appointment and consultation history.

### 3. Doctor and Department Management

- Maintain doctor profiles and specializations.
- Organize doctors into medical departments.
- Associate each doctor with exactly one department.
- Define and manage doctor availability schedules.

### 4. Appointment Scheduling

The appointment module facilitates booking between patients and doctors while preventing scheduling conflicts.

**Workflow:**
1. Patients select a doctor.
2. Available appointment slots are displayed based on the doctor's schedule.
3. Patients select a suitable date and time.
4. The appointment is recorded in the database.
5. Database-level validation prevents duplicate bookings for the same doctor and time slot.

Each appointment maintains references to the corresponding patient and doctor.

### 5. Consultation and Prescription Management

Doctors can record consultation details for completed appointments.

**Consultation records include:**
- Patient symptoms.
- Diagnosis.
- Consultation notes.

**Prescriptions maintain structured medication details:**

| Field | Description |
|---|---|
| Medicine Name | Name of the prescribed medicine |
| Dosage | Prescribed quantity or strength |
| Frequency | How often the medicine should be taken |
| Duration | Prescribed treatment period |

Prescriptions are associated with consultations, ensuring that medical instructions remain linked to the relevant patient visit.

### 6. Medical Records

Patients can access their medical history through a consolidated view containing:

- Completed appointments.
- Upcoming or pending appointments.
- Doctor and consultation details.
- Prescriptions.
- Associated billing information.

### 7. Billing and Payments

The billing module automates the creation of billing records for appointments.

Each billing record contains:
- Unique Billing ID.
- Associated Appointment ID.
- Consultation amount.
- Payment status.

Billing records are initially created with a **Pending** payment status and can subsequently be updated based on payment completion.

## Database Design

The application uses Oracle Database to maintain structured healthcare records and enforce relationships between different entities.

### Main Entities

| Entity | Purpose |
|---|---|
| Patient | Stores patient information |
| Doctor | Stores doctor profiles and department associations |
| Department | Maintains medical departments |
| Appointment | Records patient-doctor appointments |
| Consultation | Stores diagnosis and consultation details |
| Prescription | Maintains prescribed medication details |
| Medication | Stores medication information |
| Billing | Maintains appointment billing records |

### Entity Relationships

| Relationship | Cardinality |
|---|---|
| Patient → Appointment | One-to-Many (1:M) |
| Doctor → Appointment | One-to-Many (1:M) |
| Appointment → Consultation | One-to-One (1:1) |
| Consultation → Prescription | One-to-Many (1:M) |
| Appointment → Billing | One-to-One (1:1) |

### Database-Level Automation

Oracle database triggers are used to enforce critical business rules and automate operations.

**1. Appointment Slot Conflict Prevention**

- **Trigger:** `BEFORE INSERT` on Appointment.
- Validates whether the selected doctor already has an appointment in the requested time slot.
- Rejects conflicting bookings to prevent double scheduling.

**2. Automatic Billing Generation**

- **Trigger:** `AFTER INSERT` on Appointment.
- Retrieves the consultation fee associated with the selected doctor.
- Automatically creates a corresponding billing record.
- Initializes the payment status as `Pending`.

These database-level operations help maintain consistency independently of frontend validation.

## Project Structure

```text
clinic_management_system/
│
├── clinic-frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       └── App.jsx
│
├── clinic-backend/
│   ├── app.py
│   ├── routes/
│   ├── models/
│   └── db/
│
├── schema.sql
├── trigger.sql
├── seed.sql
└── README.md
```

## Getting Started

### Prerequisites

Ensure the following are installed and configured:

- Python 3.x
- Node.js and npm
- Oracle Database (XE or compatible version)
- Oracle SQL*Plus
- Oracle client libraries required by `cx_Oracle`
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Anagha-Choudhary/clinic_management_system.git

cd clinic_management_system
```

### 2. Database Setup

Connect to your Oracle Database instance using SQL*Plus:

```bash
sqlplus <username>/<password>@localhost:1521/XE
```

Execute the SQL scripts in the following order:

```sql
@schema.sql
@trigger.sql
@seed.sql
```

This creates the database schema, configures the triggers, and inserts the initial seed data.

### 3. Backend Setup

Navigate to the backend directory:

```bash
cd clinic-backend
```

Create and activate a Python virtual environment:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install Flask Flask-CORS cx_Oracle
```

Configure the Oracle database connection using the appropriate credentials and connection details.

Start the Flask application:

```bash
python app.py
```

### 4. Frontend Setup

Open a separate terminal and navigate to the frontend directory:

```bash
cd clinic-frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm start
```

Tailwind CSS is included through its CDN in the application HTML. No separate Tailwind npm installation is required.

> Note: The frontend start command may vary depending on the configured React tooling (Create React App or Vite).

## Key Implementation Highlights

- **Role-Based Access Control:** Separates functionality and access according to user roles.
- **Database Integrity:** Uses relational constraints to maintain consistent healthcare records.
- **Appointment Conflict Prevention:** Enforces scheduling rules at the database level.
- **Automated Billing:** Generates billing records through database triggers.
- **Structured Medical Records:** Maintains consultation and prescription information through relational associations.
- **Modular Architecture:** Separates frontend components, backend routes, models, and database operations.

## Business Rules and Constraints

The system enforces the following core business rules:

1. A doctor cannot have conflicting appointments in the same time slot.
2. Every doctor must belong to exactly one department.
3. Every appointment must have an associated billing record.
4. A prescription can only be created after a consultation.
5. Each appointment is associated with one patient and one doctor.
6. Authentication credentials must be stored securely using password hashing.

## Future Enhancements

- Appointment reminders and notifications.
- Advanced reporting and clinic analytics.
- Improved patient medical history management.
- Enhanced audit logging and access monitoring.
- Online payment gateway integration.
- More comprehensive input validation and security controls.

## Author

**Anagha Choudhary**

[GitHub Profile](https://github.com/Anagha-Choudhary)

---

*Built to simplify clinic administration through integrated healthcare workflows, structured data management, and database-driven automation.*
