<div align="center">

# ⚙️ Backend Architecture & API Documentation

### Peoplecare International Hospital

Backend technical documentation for Peoplecare International Hospital.

This document explains the backend architecture, folder organization, packages, environment configuration, schemas, APIs, and deployment setup.

</div>

---

# 🏗️ 1. Backend Architecture

The backend follows a modular Express architecture where responsibilities are separated into APIs, models, services, middleware, and configuration layers.

### Request Processing Flow

```text
Client
↓
Express Server
↓
Middleware
↓
Authentication
↓
Route APIs
↓
Business Logic
↓
Database Models
↓
MongoDB Atlas
↓
Response
```

### Core Responsibilities

- Authentication & Authorization
- Appointment Management
- Doctor Management
- Patient Management
- Prescription Management
- Medical Report Handling
- File Upload Processing
- Email Notifications
- Background Scheduling

---

# 🚀 2. Local Installation

## Install Packages

```bash
cd backend
npm install
```

---

## Environment Variables

Create:

```text
backend/.env
```

Add:

```env
PORT=4000

DB_URL=your_mongodb_connection_string

JWT_SECRET=your_secret_key

NODE_ENV=development

FRONTEND_URL=http://localhost:5173

CORS_ORIGIN=http://localhost:5173

CLOUD_NAME=your_cloudinary_name
API_KEY=your_cloudinary_key
API_SECRET=your_cloudinary_secret

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email
SMTP_PASS=your_password
```

---

## Run Server

```bash
npm start
```

Server:

```text
http://localhost:4000
```

---

# 🌐 3. Deployment

Backend Production URL

```text
https://hospital-management-app-g81n.onrender.com
```

Deployment Stack:

- Render
- MongoDB Atlas

---

# 📂 4. Backend Project Structure

```text
backend/

├── APIs/
│   ├── AdminAPI.js
│   ├── AppointmentAPI.js
│   ├── DoctorAPI.js
│   ├── PatientAPI.js
│   ├── PrescriptionAPI.js
│   ├── ReportsAPI.js
│   ├── UserAPI.js
│   └── CommonAPI.js
│
├── models/
│   ├── UserModel.js
│   ├── DoctorModel.js
│   ├── PatientModel.js
│   ├── AppointmentModel.js
│   ├── PrescriptionModel.js
│   ├── MedicalReportModel.js
│   └── ReportModel.js
│
├── middleware/
│   └── verifyToken.js
│
├── services/
│   ├── authService.js
│   ├── emailService.js
│   └── reminderScheduler.js
│
├── config/
│   ├── cloudinary.js
│   ├── cloudinaryUpload.js
│   └── multer.js
│
├── server.js
├── package.json
├── package-lock.json
└── .env
```

---

# 📦 5. Packages & Why They Are Used

Install all packages:

```bash
npm install
```

| Package | Purpose |
|---|---|
| express | Backend API framework |
| mongoose | MongoDB schema management |
| jsonwebtoken | JWT authentication |
| bcryptjs | Password hashing |
| cookie-parser | Cookie session handling |
| cors | Secure frontend communication |
| dotenv | Environment configuration |
| multer | File upload handling |
| cloudinary | Cloud media storage |
| nodemailer | Email notifications |
| node-cron | Scheduled background tasks |
| puppeteer | PDF/report generation |
| path | File path utilities |

Manual install:

```bash
npm install express mongoose jsonwebtoken bcryptjs cookie-parser cors dotenv multer cloudinary nodemailer node-cron puppeteer
```

---

# 🗄️ 6. Schema Documentation

## User Schema

Purpose:

Stores authentication and platform identity.

Fields:

```text
name
email
password
role
createdAt
updatedAt
```

Responsibilities:

- Login
- Registration
- Role authorization
- Session ownership

---

## Doctor Schema

Purpose:

Stores doctor profile information.

Fields:

```text
doctorName
specialization
experience
availability
schedule
```

Responsibilities:

- Appointment assignment
- Doctor scheduling
- Dashboard information

---

## Patient Schema

Purpose:

Stores patient profile and medical information.

Fields:

```text
patientName
age
gender
medicalHistory
records
```

Responsibilities:

- Profile storage
- Medical tracking
- Appointment ownership

---

## Appointment Schema

Purpose:

Stores appointment lifecycle.

Fields:

```text
doctor
patient
date
time
status
```

Responsibilities:

- Booking
- Scheduling
- Tracking

---

## Prescription Schema

Purpose:

Stores medication records.

Fields:

```text
medicines
dosage
instructions
notes
```

Responsibilities:

- Prescription generation
- Medical follow-up

---

## Medical Report Schema

Purpose:

Stores uploaded hospital reports.

Fields:

```text
reportType
reportUrl
description
uploadedAt
```

Responsibilities:

- Report storage
- Cloud uploads
- Retrieval

---

# 🌐 7. API Documentation

Base URL

```text
https://hospital-management-app-g81n.onrender.com
```

---

## Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/login` | User login |
| POST | `/register` | User registration |
| GET | `/logout` | Logout |
| GET | `/check-auth` | Validate session |
| PUT | `/change-password` | Password update |

---

## User APIs

| Method | Endpoint |
|---|---|
| GET | `/users` |
| POST | `/users` |
| PUT | `/users/:id` |

---

## Doctor APIs

| Method | Endpoint |
|---|---|
| GET | `/doctors` |
| POST | `/doctors` |
| PUT | `/doctors/:id` |

---

## Patient APIs

| Method | Endpoint |
|---|---|
| GET | `/patients` |
| POST | `/patients` |
| PUT | `/patients/:id` |
| DELETE | `/patients/:id` |

---

## Appointment APIs

| Method | Endpoint |
|---|---|
| GET | `/appointments` |
| POST | `/appointment` |
| PUT | `/appointments/:id` |
| DELETE | `/appointments/:id` |

---

## Prescription APIs

| Method | Endpoint |
|---|---|
| GET | `/prescriptions` |
| POST | `/prescriptions` |
| PUT | `/prescriptions/:id` |

---

## Reports APIs

| Method | Endpoint |
|---|---|
| GET | `/reports` |
| POST | `/reports` |
| DELETE | `/reports/:id` |

---

# 🔔 8. Background Services

## Email Service

Responsible for:

- Appointment notifications
- Reminder emails
- Cancellation notifications

---

## Scheduler

Responsible for:

```text
Appointment Monitoring
↓
Reminder Generation
↓
Email Delivery
```

---

<div align="center">

Built to support secure healthcare workflows, modular backend design, and production deployment.

</div>
