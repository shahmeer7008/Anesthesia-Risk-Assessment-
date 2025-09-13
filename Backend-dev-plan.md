# 1) Executive Summary
- This document outlines the backend development plan for the Anesthesia Risk Assessment dashboard, built with a **Node.js (v18+)** and **Express.js** backend.
- The database will be **MongoDB Atlas**, accessed using the `mongoose` library for data modeling.
- The plan honors all user constraints: a Node.js stack, frontend-driven manual testing, and a single `main` branch Git workflow.
- Development is broken down into a dynamic number of sprints (S0-S6) to incrementally build and test all features required by the frontend.

# 2) In-scope & Success Criteria
- **In-scope Features:**
  - User authentication (signup, login, logout) with role-based access.
  - Patient and intake form management.
  - Automated risk score calculation.
  - Management of risk assessments.
  - PDF report generation.
  - User management for administrators.
  - An audit trail for tracking actions.
- **Success Criteria:**
  - The backend successfully powers all features of the frontend.
  - Each sprint passes manual testing via the UI.
  - The project is pushed to the `main` branch on GitHub after each successful sprint.

# 3) API Design
- **Conventions:**
  - API Base Path: `/api/v1`
  - Authentication: JWT Bearer tokens.
  - Error Model: `{ "message": "Error details" }`
- **Endpoints:**
  - **Auth**
    - `POST /api/v1/auth/signup`: Register a new user.
    - `POST /api/v1/auth/login`: Authenticate a user.
    - `GET /api/v1/auth/me`: Get the current user's profile.
  - **Patients**
    - `GET /api/v1/patients`: Get a list of all patients.
    - `GET /api/v1/patients/:patientId`: Get a single patient.
  - **Risk Assessments**
    - `GET /api/v1/assessments`: Get all risk assessments.
    - `GET /api/v1/assessments/:assessmentId`: Get a single risk assessment.
    - `PUT /api/v1/assessments/:assessmentId`: Update a risk assessment.
  - **Intake Forms (Webhook)**
    - `POST /api/v1/intake/truform`: Receive intake form data from a webhook.
  - **Users (Admin Only)**
    - `GET /api/v1/users`: Get a list of all users.
    - `PUT /api/v1/users/:userId`: Update a user's role.
  - **Reports**
    - `GET /api/v1/assessments/:assessmentId/report`: Generate a PDF report.
  - **Health Check**
    - `GET /healthz`: System health check.

# 4) Data Model (MongoDB Atlas with Mongoose)
- **`User` model:**
  - `email`: String, required, unique
  - `password`: String, required (will be hashed)
  - `name`: String, required
  - `role`: String, required, enum: ["oral-surgeon", "nurse", "office-staff"]
  - `createdAt`: Date, default: Date.now
- **`Patient` model:**
  - `firstName`: String, required
  - `lastName`: String, required
  - `dateOfBirth`: Date, required
  - `medicalHistory`: Object
  - `medications`: [String]
  - `allergies`: [String]
- **`RiskAssessment` model:**
  - `patient`: ObjectId, ref: 'Patient'
  - `status`: String, enum: ["pending-review", "completed", "archived"]
  - `scores`: { `asa`: Number, `stop_bang`: Number, `rcri`: Number, `mets`: Number }
  - `recommendations`: [Object]
  - `clinicalNotes`: String

# 5) Frontend Audit & Feature Map
- **Login/Register (`/login`, `/register`)** -> `POST /api/v1/auth/login`, `POST /api/v1/auth/signup`
- **Dashboard (`/dashboard`)** -> `GET /api/v1/assessments`
- **Patient Selection (`/patient-selection`)** -> `GET /api/v1/patients`
- **Risk Assessment (`/assessment/:assessmentId`)** -> `GET /api/v1/assessments/:id`, `PUT /api/v1/assessments/:id`
- **User Management (`/users`)** -> `GET /api/v1/users`, `PUT /api/v1/users/:id`
- **PDF Report Generation** -> `GET /api/v1/assessments/:id/report`

# 6) Configuration & ENV Vars (core only)
- `NODE_ENV`: Environment name (e.g., `development`).
- `PORT`: HTTP port (e.g., `8000`).
- `MONGODB_URI`: MongoDB Atlas connection string.
- `JWT_SECRET`: Secret key for signing JWTs.
- `JWT_EXPIRES_IN`: Token lifetime (e.g., `1h`).
- `CORS_ORIGIN`: The frontend URL.

# 7) Testing Strategy (Manual via Frontend)
- **Policy:** All backend features will be validated by interacting with the connected frontend application.
- **Process:** After each sprint, perform the tests outlined in the sprint's "Manual Test Checklist".
- **Post-sprint:** If tests pass, commit and push to `main`.

# 8) Dynamic Sprint Plan & Backlog (S0…S6)

### S0 - Environment Setup & Frontend Connection
- **Objectives:**
  - Initialize a Node.js project (`npm init`).
  - Install `express`, `mongoose`, `cors`, `dotenv`.
  - Create a basic Express server.
  - Connect to MongoDB using `mongoose`.
  - Implement a `/healthz` endpoint.
  - Configure CORS.
  - Initialize Git and push to GitHub `main`.
- **Definition of Done:**
  - The Express server runs locally.
  - `/healthz` returns a `200 OK` status.
  - The frontend can connect to the backend.
- **Manual Test Checklist (Frontend):**
  - 1. Start the backend server.
  - 2. Open the frontend application.
  - 3. Verify no CORS errors.
  - 4. Check that `http://localhost:8000/healthz` returns a success message.
- **User Test Prompt:** "Start the backend and confirm the frontend loads without CORS errors. Check the `/healthz` endpoint."
- **Post-sprint:** Commit and push to `main`.

### S1 - Basic Auth (signup, login, logout)
- **Objectives:**
  - Create User model.
  - Implement signup and login routes.
  - Use `bcryptjs` to hash passwords.
  - Use `jsonwebtoken` to issue tokens.
  - Create middleware to protect routes.
- **Definition of Done:**
  - Users can register and log in via the frontend.
  - Protected routes are inaccessible without a valid token.
- **Manual Test Checklist (Frontend):**
  - 1. Register a new user.
  - 2. Log out.
  - 3. Log in with the new user.
  - 4. Verify dashboard access is granted.
- **User Test Prompt:** "Test the user registration and login flow."
- **Post-sprint:** Commit and push to `main`.

### S2 - Patient & Intake Form Management
- **Objectives:**
  - Create Patient model.
  - Implement routes to list and view patients.
  - Create a webhook endpoint to receive intake data and create a new patient.
- **Definition of Done:**
  - The `Patient Selection` page lists patients from the database.
  - The intake webhook successfully creates new patient records.
- **Manual Test Checklist (Frontend):**
  - 1. Manually add patients to the database.
  - 2. Verify they appear on the `Patient Selection` page.
  - 3. Simulate a webhook call to create a new patient and verify it appears.
- **User Test Prompt:** "Verify the Patient Selection page loads data. Test the intake webhook."
- **Post-sprint:** Commit and push to `main`.

### S3 - Core Risk Assessment Logic
- **Objectives:**
  - Create RiskAssessment model.
  - On intake, automatically create a `RiskAssessment` and calculate scores.
  - Implement routes to get assessments.
- **Definition of Done:**
  - Intake webhook creates both a `Patient` and a `RiskAssessment`.
  - The `Risk Assessment` page displays the correct data.
- **Manual Test Checklist (Frontend):**
  - 1. Trigger the intake webhook.
  - 2. Verify a `risk_assessments` document is created with correct scores.
  - 3. View the new assessment on the `Risk Assessment` page.
- **User Test Prompt:** "Trigger the intake process and verify it creates a full risk assessment that you can view in the UI."
- **Post-sprint:** Commit and push to `main`.

### S4 - User Management & RBAC
- **Objectives:**
  - Implement routes for admins to list and update users.
  - Create middleware to check for the "oral-surgeon" role.
  - Protect user management routes.
- **Definition of Done:**
  - The `User Management` page loads users.
  - An admin can change another user's role.
  - Non-admins are blocked from user management APIs.
- **Manual Test Checklist (Frontend):**
  - 1. Log in as an admin and view the `User Management` page.
  - 2. Log in as a non-admin and verify access is denied.
- **User Test Prompt:** "Test role-based access. Confirm admins can see the User Management page and non-admins cannot."
- **Post-sprint:** Commit and push to `main`.

### S5 - PDF Report Generation
- **Objectives:**
  - Install a library like `pdfkit`.
  - Create a route that generates a PDF from assessment data.
  - Return the PDF as a file stream.
- **Definition of Done:**
  - Clicking "Generate Report" downloads a PDF with the correct data.
- **Manual Test Checklist (Frontend):**
  - 1. Go to a `Risk Assessment` page.
  - 2. Click "Generate Report".
  - 3. Verify the downloaded PDF is accurate.
- **User Test Prompt:** "Generate a report from an assessment and check the PDF."
- **Post-sprint:** Commit and push to `main`.

### S6 - Audit Trail
- **Objectives:**
  - Create an `AuditLog` model.
  - Create middleware to log important actions.
  - Implement a route to retrieve audit logs.
- **Definition of Done:**
  - Key actions are recorded in the `audit_logs` collection.
  - The `Audit Trail` page displays these logs.
- **Manual Test Checklist (Frontend):**
  - 1. Perform several actions (login, generate report).
  - 2. Go to the `Audit Trail` page.
  - 3. Verify the actions were logged.
- **User Test Prompt:** "Perform a few actions, then go to the Audit Trail page and confirm they were recorded."
- **Post-sprint:** Commit and push to `main`.