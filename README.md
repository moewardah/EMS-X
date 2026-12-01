# EMS-X: Employee Management System

A MERN-stack app for managing a company's staff, with an admin dashboard and an employee dashboard.

## Features

**Admin**
- Dashboard summary (employees, departments, salaries, leave status)
- Departments: add, edit, delete
- Employees: add (with profile photo upload), edit, view details
- Salaries: record and view salary history per employee
- Leave requests: review, approve or reject
- Attendance: daily marking and attendance reports
- Tasks and meetings: assign and schedule

**Employee**
- Personal dashboard and profile
- Request leave and track its status
- View salary history, assigned tasks and meetings
- Change password

## Tech

**Frontend:** React · Vite · Tailwind CSS · React Router · Axios · react-data-table-component
**Backend:** Node.js · Express · MongoDB (Mongoose) · JWT auth · bcrypt · Multer (file uploads)

## Run locally

Requires Node.js and a MongoDB database.

```bash
# backend
cd server
npm install
# create server/.env:
#   PORT=5000
#   MONGODB_URL=mongodb://localhost:27017/ems
#   JWT_KEY=change_me
npm start

# frontend (in a second terminal)
cd frontend
npm install
npm run dev
```

The frontend expects the API at `http://localhost:5000`.
