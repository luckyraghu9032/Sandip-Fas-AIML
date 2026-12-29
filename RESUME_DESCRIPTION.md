# Sandip University FAS Management System — Resume Description

## Project Title

**Sandip University FAS Management System — Faculty Academic Portal**

## Summary

A full-stack web application that digitizes Sandip University’s Faculty Academic System (FAS) workflow. It provides separate portals for HODs, coordinators, and students to manage student records, academic and mentoring information, notices, and FAS forms. The system supports Excel-based student uploads, PDF generation in the university’s FAS format, secure authentication, and an Android app wrapper.

## Key Features

| # | Feature | Description |
|---|---|---|
| 1 | Role-Based Portals | Separate dashboards and permissions for HODs, coordinators, and students. |
| 2 | Secure Authentication | JWT-based sessions and bcrypt password hashing; student login includes email OTP verification. |
| 3 | MFA Setup | Email verification followed by authenticator-app TOTP setup, with QR code generation. |
| 4 | HOD Administration | Manage coordinator accounts, assign divisions, review information, and send notices. |
| 5 | Student Record Management | Coordinators can upload student lists from Excel and manage division-based student and FAS records. |
| 6 | Student Portal | Students can view and update profile and academic information, see mentor details, and access notices. |
| 7 | FAS PDF Generation | Generate downloadable FAS documents using student, coordinator, and academic data in the university’s form layout. |
| 8 | Notifications | Support notices between HODs, coordinators, and students. |
| 9 | PostgreSQL Data Storage | Store user, student, FAS, and notification data, including flexible profile and form data in JSONB fields. |
| 10 | Android App Support | Package the web application for Android using Capacitor. |

## Technologies Used

- **Frontend:** HTML5, CSS3, JavaScript, Lucide Icons, html2pdf.js
- **Backend:** Node.js, Express.js, REST APIs, Multer, xlsx
- **Database:** PostgreSQL, Neon, JSONB
- **Authentication and Security:** JWT, bcrypt, Speakeasy, QRCode, Helmet, CORS, Express Rate Limit
- **Email and Deployment:** Nodemailer, Resend, Vercel, Render, Capacitor

## Architecture

```text
HOD / Coordinator / Student
            │
            ▼
 Web Frontend (HTML, CSS, JavaScript)
       │                  │
       │ REST API         └── FAS PDF generation
       ▼
 Node.js + Express Backend
       │             │
       ▼             ▼
PostgreSQL/Neon   Email services
                  (Resend/Nodemailer)

Android access via Capacitor
```

## Resume Bullet Points

- Developed a full-stack Faculty Academic System portal using HTML, CSS, JavaScript, Node.js, Express.js, and PostgreSQL.
- Built role-based dashboards for HODs, coordinators, and students to manage divisions, student records, academic information, and notices.
- Implemented JWT authentication, bcrypt password hashing, student email OTP verification, and authenticator-based MFA setup.
- Created REST APIs for coordinator administration, Excel-based student uploads, FAS record management, and notifications.
- Developed client-side PDF generation for downloadable FAS forms formatted to match the university’s document layout.
- Integrated PostgreSQL with JSONB fields for flexible storage of profile and FAS form data; added Capacitor support for Android.
