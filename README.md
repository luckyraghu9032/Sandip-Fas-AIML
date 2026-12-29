# Sandip University FAS Management System

A full-stack Faculty Academic System (FAS) portal with role-based access
for HODs, coordinators and students.

**Live demo:** https://sandip-fas-aiml-frontend.vercel.app/

## Features
- Role-based dashboards for HODs, coordinators and students
- Management of divisions, student records and notices
- JWT authentication and bcrypt password hashing
- Email OTP for student login and authenticator-app (TOTP) MFA
- Bulk student upload from Excel
- FAS PDF generation
- Android app built with Capacitor

## Tech Stack
HTML5, CSS3, JavaScript, Node.js, Express.js, PostgreSQL (Neon), JWT, bcrypt, Capacitor

## Run the backend
1. `npm run install-all`
2. Create `backend/.env` using `backend/.env.example`
3. `npm run init-db`
4. `npm start`