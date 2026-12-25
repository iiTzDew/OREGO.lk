# OREGO.lk Hospital Management System
# QUICK START GUIDE

## ✅ WHAT'S BEEN COMPLETED:

### ✅ Backend (100% Complete)
- Flask application with PostgreSQL database
- All database models (User, Hospital, Resource, Booking, Notification, Discharge)
- Authentication system with JWT
- User management APIs (register, update, deactivate)
- Hospital setup APIs
- Resource management APIs (beds, OTs, machines)
- Booking system APIs (with conflict prevention)
- Notification system APIs
- Discharge system APIs
- Password reset functionality
- Role-based access control

### ✅ Frontend Foundation (70% Complete)
- React + TypeScript setup
- Material-UI theme (Blue color palette)
- Authentication context and services
- All service files for API calls
- Login page
- Dashboard layouts for all 5 roles:
  - Admin Dashboard
  - Doctor Dashboard
  - Nurse Dashboard
  - Patient Dashboard
  - Staff Dashboard

### ⚠️ TO BE COMPLETED (30% - YOU NEED TO BUILD):
- User registration form UI
- Hospital setup form UI
- Resource registration form UI
- Resource listing with filters
- Booking creation form
- Booking calendar view
- Notification display component
- Discharge form UI
- Profile settings UI
- Dashboard statistics/analytics

---

## 🚀 WINDOWS SETUP AND STARTUP

Run commands from PowerShell. The repository root is the folder containing
`README.md`, `backend`, and `frontend`.

### Prerequisites

- PostgreSQL installed and running locally.
- Python 3.12 and Node.js/npm installed.
- The repository's existing `backend/migrations` directory. Do not run
  `flask db init` or create a new migration for a normal setup.

### First-time setup

#### 1. Create the local PostgreSQL database

Start the PostgreSQL service from Windows Services if it is stopped. Then, from
PowerShell, create the database once:

```powershell
psql -U postgres -h localhost -c "CREATE DATABASE orego_hospital;"
```

If `orego_hospital` already exists, do not create it again.

#### 2. Configure and prepare the backend

Keep your database credentials in `backend/.env`; do not paste or commit them.
The `DATABASE_URL` value must point to the database created above, for example:

```text
DATABASE_URL=postgresql://<database-user>:<database-password>@localhost:5432/orego_hospital
CORS_ORIGINS=http://localhost:3000
```

Replace the placeholders with your PostgreSQL username and password. If the
password contains URL-reserved characters, URL-encode them. Do not overwrite
other working values in your existing `.env`.

From the repository root:

```powershell
Set-Location .\backend
if (-not (Test-Path .\venv\Scripts\python.exe)) { py -3.12 -m venv venv }
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m flask --app run db upgrade
```

`db upgrade` creates or updates the schema using the migrations already in the
repository. If it reports a connection error, check that PostgreSQL is running
and `DATABASE_URL` has the correct credentials, host, port, and database name.

#### 3. Create local demo accounts (once)

```powershell
.\venv\Scripts\python.exe create_admin.py
.\venv\Scripts\python.exe create_test_users.py
```

These scripts create accounts only when they do not already exist; they do not
reset existing passwords. Demo logins are `admin` / `admin123`, `doctor1` /
`doctor123`, `nurse1` / `nurse123`, `patient1` / `patient123`, and `staff1` /
`staff123`. Use these only for local development, not a deployed system.

#### 4. Install frontend dependencies (once)

Open a second PowerShell window at the repository root:

```powershell
Set-Location .\frontend
npm install
```

### Start the system again

Each time you want to run the system, start PostgreSQL if it is not already
running, then open two PowerShell windows at the repository root.

**Terminal 1 — backend:**

```powershell
Set-Location .\backend
.\venv\Scripts\python.exe run.py
```

The backend runs at **http://localhost:5000**.

**Terminal 2 — frontend:**

```powershell
Set-Location .\frontend
npm start
```

Open **http://localhost:3000**. In local development, the frontend's `/api`
requests use the proxy configured in `frontend/package.json`; do not set
`REACT_APP_API_URL` to a separate backend URL. This avoids browser CORS errors.
You do not need to recreate the database, rerun migrations, or recreate demo
accounts on each startup.

### VS Code TypeScript version

This frontend uses the TypeScript version supported by `react-scripts` 5.0.1.
If VS Code asks which TypeScript version to use, choose **Use Workspace
Version**. You can choose it later with **TypeScript: Select TypeScript
Version** from the Command Palette. The workspace setting points VS Code at the
frontend's installed TypeScript package.

---

## 🎯 SYSTEM ARCHITECTURE:

```
orego-hospital-system/
├── backend/                    ✅ COMPLETE
│   ├── app/
│   │   ├── models/            ✅ All database models
│   │   ├── routes/            ✅ All API endpoints
│   │   ├── services/          ✅ Business logic
│   │   ├── middleware/        ✅ Auth & validation
│   │   └── utils/             ✅ Helpers
│   ├── migrations/            ✅ Database migrations
│   ├── .env                   ✅ Configuration
│   └── run.py                 ✅ Main entry point
│
└── frontend/                   ⚠️ 70% COMPLETE
    ├── src/
    │   ├── types/             ✅ TypeScript interfaces
    │   ├── services/          ✅ API service files
    │   ├── context/           ✅ Auth context
    │   ├── pages/             ✅ Dashboard pages (basic)
    │   ├── components/        ⚠️ Need forms & lists
    │   ├── theme.ts           ✅ Material-UI theme
    │   ├── App.tsx            ✅ Main app component
    │   └── index.tsx          ✅ Entry point
    └── package.json           ✅ Dependencies
```

---

## 📝 API ENDPOINTS AVAILABLE:

### Authentication
- POST `/api/auth/login` - User login
- POST `/api/auth/refresh` - Refresh token
- GET `/api/auth/me` - Get current user
- POST `/api/auth/change-password` - Change password
- POST `/api/auth/request-password-reset` - Request reset
- POST `/api/auth/reset-password` - Reset password

### Users
- POST `/api/users/register` - Register new user (admin only)
- GET `/api/users` - Get all users (with filters)
- GET `/api/users/{id}` - Get user by ID
- PUT `/api/users/{id}` - Update user
- POST `/api/users/{id}/deactivate` - Deactivate user
- GET `/api/users/doctors` - Get all doctors
- GET `/api/users/nurses` - Get all nurses
- GET `/api/users/staff` - Get all staff
- GET `/api/users/patients` - Get all patients
- GET `/api/users/specialities` - Get speciality list

### Hospital
- POST `/api/hospital` - Create/update hospital
- GET `/api/hospital` - Get hospital details
- PUT `/api/hospital` - Update hospital

### Resources
- POST `/api/resources/register` - Register resource
- GET `/api/resources` - Get all resources (with filters)
- GET `/api/resources/{id}` - Get resource by ID
- PUT `/api/resources/{id}` - Update resource
- DELETE `/api/resources/{id}` - Delete resource
- GET `/api/resources/available` - Get available resources
- GET `/api/resources/beds` - Get all beds
- GET `/api/resources/operation-theatres` - Get all OTs
- GET `/api/resources/machines` - Get all machines

### Bookings
- POST `/api/bookings/create` - Create booking
- GET `/api/bookings` - Get all bookings
- GET `/api/bookings/{id}` - Get booking by ID
- POST `/api/bookings/{id}/complete` - Complete booking
- POST `/api/bookings/{id}/cancel` - Cancel booking

### Notifications
- GET `/api/notifications` - Get user notifications
- POST `/api/notifications/{id}/read` - Mark as read
- POST `/api/notifications/mark-all-read` - Mark all as read
- DELETE `/api/notifications/{id}` - Delete notification
- POST `/api/notifications/create` - Create notification (admin)
- POST `/api/notifications/broadcast` - Broadcast (admin)

### Discharges
- POST `/api/discharges/create` - Create discharge
- GET `/api/discharges` - Get all discharges
- GET `/api/discharges/{id}` - Get discharge by ID
- PUT `/api/discharges/{id}` - Update discharge
- POST `/api/discharges/{id}/approve` - Approve discharge

---

## 📋 NEXT STEPS (Follow in Order):

### Week 1: Core Features

1. **Day 1-2:** Build User Registration Form
   - File: `src/components/UserRegistrationForm.tsx`
   - See example in IMPLEMENTATION_GUIDE.md
   - Integrate into AdminDashboard

2. **Day 3-4:** Build Resource Management
   - ResourceRegistrationForm.tsx
   - ResourceList.tsx
   - Integrate into AdminDashboard

3. **Day 5-7:** Build Booking System
   - BookingForm.tsx (with multi-select for resources)
   - BookingCalendar.tsx
   - BookingList.tsx

### Week 2: Advanced Features

4. **Day 8-9:** Discharge & Notifications
   - DischargeForm.tsx
   - NotificationList.tsx
   - Integrate into all dashboards

5. **Day 10-11:** Profile & Settings
   - ProfileSettings.tsx
   - HospitalSetupForm.tsx

6. **Day 12-13:** Dashboard Statistics
   - Fetch and display counts
   - Add charts (optional)

7. **Day 14:** Testing & Polish
   - Test all features
   - Fix bugs
   - Improve UI/UX

---

## 🐛 TROUBLESHOOTING:

### Backend won't start?
- Check if PostgreSQL is running
- Verify DATABASE_URL in .env file
- Run `flask db upgrade` to create tables

### Frontend won't start?
- Delete `node_modules` and run `npm install` again
- Check if port 3000 is available

### Login not working?
- Verify admin user was created in database
- Check backend console for errors
- Open browser console (F12) for frontend errors

### API calls failing?
- Make sure backend is running on port 5000
- Check CORS settings in backend
- Verify token is being sent in headers

---

## 💡 DEVELOPMENT TIPS:

1. **Keep both terminals open** (backend + frontend)
2. **Use browser DevTools** (F12) to debug
3. **Check backend console** for API errors
4. **Test each feature** after building it
5. **Commit to Git** after each major feature

---

## 📚 RESOURCES:

- Material-UI Documentation: https://mui.com/
- React Router: https://reactrouter.com/
- Flask Documentation: https://flask.palletsprojects.com/
- PostgreSQL Guide: https://www.postgresql.org/docs/

---

## ✅ SUCCESS CRITERIA:

Your system is complete when:
- ✅ Admin can login and register users
- ✅ Admin can setup hospital details
- ✅ Admin/Staff can register resources
- ✅ Doctor can create bookings
- ✅ System prevents booking conflicts
- ✅ Notifications appear in dashboards
- ✅ Staff can process discharges
- ✅ All users can edit their profiles
- ✅ All dashboards show relevant data

---

**You now have a solid foundation! Follow the guide, build the components, and test thoroughly. Good luck! 🚀**
