<div align="center">

# 🎨 Frontend Architecture & UI Documentation

### Peoplecare International Hospital

This document serves as the frontend technical guide for Peoplecare International Hospital.

It explains the UI architecture, routing strategy, state management, packages, environment configuration, and deployment setup.

</div>

---

# 🏗️ 1. Frontend Architecture

The frontend is implemented as a modern React Single Page Application (SPA).

The architecture follows:

- Component-driven UI
- Route-based rendering
- Centralized state management
- API abstraction layer
- Responsive layout system
- Environment-aware deployment

---

## Application Flow

```text
Browser
↓
React App
↓
React Router
↓
Layouts
↓
Pages
↓
Hooks
↓
API Layer
↓
Backend APIs
```

---

## UI Rendering Strategy

```text
Root
↓
Route Layer
↓
Layout
↓
Page
↓
Reusable Components
↓
State Updates
```

---

# 🚀 2. Local Installation & Setup

## Install Dependencies

```bash
cd frontend
npm install
```

---

## Environment Configuration

Create:

```text
frontend/.env
```

Add:

```env
VITE_API_BASE_URL=http://localhost:4000
```

Production:

```env
VITE_API_BASE_URL=https://hospital-management-app-g81n.onrender.com
```

---

## Start Development

```bash
npm run dev
```

Application:

```text
http://localhost:5173
```

---

## Production Build

```bash
npm run build
```

Preview:

```bash
npm run preview
```

---

# 🌐 3. Production Deployment

Frontend URL

```text
https://hospital-management-app-xi.vercel.app
```

Hosting Platform:

- Vercel

Build Tool:

- Vite

---

# 📂 4. Frontend Project Structure

```text
frontend/

├── public/
│
├── src/
│
│── assets/
│     Static files
│     Images
│
│── components/
│     Shared UI components
│
│── dashboards/
│     Admin dashboard
│     Doctor dashboard
│     Patient dashboard
│
│── hooks/
│     Reusable hooks
│
│── layouts/
│     Shared layouts
│
│── pages/
│     Route screens
│
│── services/
│     API communication
│
│── store/
│     Zustand global stores
│
│── utils/
│     Shared utilities
│
│── App.jsx
│── main.jsx
│
├── package.json
├── vite.config.js
└── .env
```

---

# 🧩 5. Frontend File Responsibilities

## main.jsx

Application bootstrap.

Responsibilities:

- Mount React app
- Initialize routing
- Load providers

---

## App.jsx

Application controller.

Responsibilities:

- Configure routes
- Register layouts
- Attach protected pages

---

## layouts/

Responsible for:

- Shared page shells
- Persistent navigation
- Dashboard structure

---

## dashboards/

Responsible for:

- Patient UI
- Doctor workflows
- Admin operations

---

## components/

Responsible for:

- Reusable interface blocks
- Forms
- Navigation
- Cards
- Dialogs

---

## services/

Responsible for:

- Axios setup
- API calls
- Request abstraction

---

## store/

Responsible for:

- User session
- Authentication state
- Shared application state

---

## hooks/

Responsible for:

- Business logic reuse
- Encapsulated UI behavior

---

# 📦 6. Frontend Packages & Technical Purpose

Install all packages:

```bash
npm install
```

---

| Package | Version | Purpose |
|---|---|---|
| react | ^19.2.4 | UI rendering |
| react-dom | ^19.2.4 | DOM rendering |
| vite | ^8.0.1 | Build tool |
| axios | ^1.13.6 | API requests |
| react-router | ^7.13.2 | Route management |
| react-router-dom | ^7.13.2 | Browser navigation |
| zustand | ^5.0.12 | Global state |
| react-hook-form | ^7.72.0 | Form handling |
| react-hot-toast | ^2.6.0 | Notifications |
| tailwindcss | ^4.2.2 | Styling |
| @tailwindcss/vite | ^4.2.2 | Tailwind integration |
| react-calendar | ^6.0.0 | Calendar UI |
| react-datepicker | ^9.1.0 | Date selection |
| @fullcalendar/react | ^6.1.20 | Calendar engine |
| @fullcalendar/daygrid | ^6.1.20 | Monthly views |
| @fullcalendar/timegrid | ^6.1.20 | Time scheduling |
| @fullcalendar/interaction | ^6.1.20 | Drag & interaction |
| leaflet | ^1.9.4 | Maps |
| react-leaflet | ^5.0.0 | React map rendering |
| lucide-react | ^1.16.0 | Icons |

---

## Manual Installation

```bash
npm install react react-dom vite axios react-router react-router-dom zustand react-hook-form react-hot-toast tailwindcss @tailwindcss/vite react-calendar react-datepicker @fullcalendar/react @fullcalendar/daygrid @fullcalendar/timegrid @fullcalendar/interaction leaflet react-leaflet lucide-react
```

---

# 🧠 7. State Management

Global state is handled using Zustand.

Stores typically manage:

```text
Authentication
↓
Current User
↓
Dashboard State
↓
Session Persistence
```

Benefits:

- Minimal boilerplate
- Fast updates
- Reduced prop drilling

---

# 🔐 8. Frontend Security Practices

Implemented UI protections:

- Protected Routes
- Role-Based Rendering
- Environment Isolation
- Secure Cookie Sessions
- API URL Separation
- Production Configuration

---

# 📱 9. User Experience Features

Implemented frontend capabilities:

- Responsive Design
- Calendar Scheduling
- Dynamic Navigation
- Dashboard Views
- Real-Time Feedback
- Form Validation
- Interactive Maps
- Mobile Compatibility

---

# 📚 10. Related Documentation

Additional documentation:

| Document | Description |
|---|---|
| `README.md` | Project overview |
| `backend/README.md` | Backend APIs & architecture |

---

<div align="center">

Built to deliver responsive healthcare experiences with scalable frontend architecture.

</div>
