# 🌉 SamadhanSetu Backend (SIH Problem Statement 26043)
> **Tagline:** *From People's Problems to Real-World Solutions.*

A production-grade, secure, and scalable backend for **SamadhanSetu**, a societal problem crowdsourcing and collaborative solution platform designed for Smart India Hackathon (SIH 2026), Problem Statement 26043.

---

## 📋 Table of Contents
1. [Overview & Architecture](#overview--architecture)
2. [Tech Stack](#tech-stack)
3. [User Roles & Permissions (RBAC)](#user-roles--permissions-rbac)
4. [Folder Structure](#folder-structure)
5. [Prerequisites & Installation](#prerequisites--installation)
6. [Database Setup & Migrations](#database-setup--migrations)
7. [Demo Accounts for Hackathon Jury](#demo-accounts-for-hackathon-jury)
8. [Running the Application](#running-the-application)
9. [Running Automated Tests](#running-automated-tests)
10. [API Documentation (Swagger)](#api-documentation-swagger)
11. [React Frontend Integration Guide](#react-frontend-integration-guide)
12. [Completed & Planned Features](#completed--planned-features)

---

## 1. Overview & Architecture

SamadhanSetu bridges citizens facing real ground-level societal challenges with universities, student teams, faculty mentors, industry experts, and government bodies.

```
       [Citizens / Organizations]
                   │
         Reports Problems & Media
                   ▼
       [ADMIN Verification Gate]
                   │ Approved
                   ▼
     [Students & Collaborative Teams]
                   │
           Submits Proposals
                   ▼
     [Faculty & Industry Experts]
                   │
           Evaluates & Reviews
                   ▼
      [Implementation & Telemetry]
                   │
         Tracks Public Milestones
```

### Complete Solution Lifecycle
```
PROPOSED ➔ UNDER_REVIEW ➔ APPROVED ➔ IN_DEVELOPMENT ➔ PILOT_TESTING ➔ IMPLEMENTED ➔ COMPLETED
                                    └── (or REJECTED)
```

---

## 2. Tech Stack

- **Runtime:** Node.js (v24 LTS, Native ES Modules)
- **Framework:** Express.js 4.x
- **Database:** PostgreSQL (with Prisma ORM 6.x)
- **Authentication:** JWT Access Tokens (15m expiry) + Cryptographic Refresh Token Rotation & Revocation
- **Password Security:** bcryptjs (12 salt rounds)
- **Input Validation:** Zod 3.x
- **File Upload:** Multer (restricted MIME whitelist, file size limit, sanitized file names)
- **Security:** Helmet, CORS, express-rate-limit
- **API Documentation:** Swagger / OpenAPI 3.0 (`swagger-ui-express`)
- **Testing:** Vitest 3.x + Supertest 7.x (31 automated tests)

---

## 3. User Roles & Permissions (RBAC)

The backend strictly enforces role checks on every non-public route:

| Role | Core Capabilities |
| :--- | :--- |
| **`CITIZEN`** | Submits societal challenges with media attachments, tracks verification & status history, views public progress milestones. |
| **`STUDENT`** | Browses verified challenges, creates & leads collaborative teams, sends member invitations, submits solution proposals. |
| **`FACULTY`** | Maintains academic profile, mentors student teams, evaluates solution proposals with technical criteria, submits reviews. |
| **`INDUSTRY_EXPERT`**| Evaluates solution feasibility, advises on commercialization and industrial standards, submits reviews. |
| **`ORGANIZATION`** | Registers universities, startups, or municipal bodies; publishes institutional societal challenges. |
| **`ADMIN`** | Approves/rejects challenges, verifies users & organizations, audits platform logs, accesses executive analytics dashboard. |

---

## 4. Folder Structure

```
backend/
├── prisma/
│   ├── schema.prisma                  # Relational PostgreSQL models & enums
│   ├── migrations/
│   │   └── 20261113000000_init/       # Baseline SQL DDL migration
│   └── seed.js                        # Demo data seed script
├── src/
│   ├── config/                        # Env config, Prisma client setup
│   ├── constants/                     # Enums, roles, status constants
│   ├── controllers/                   # HTTP handlers for all resources
│   ├── docs/
│   │   └── swagger.json               # OpenAPI 3.0 specification
│   ├── middleware/                    # Auth, RBAC, Multer, Rate-limit, Errors
│   ├── routes/                        # Resource routing (/api/v1/*)
│   ├── services/                      # Business logic layer
│   ├── utils/                         # JWT, Bcrypt, Logger, Response helpers
│   ├── validators/                    # Zod schemas for request validation
│   ├── app.js                         # Express application setup
│   └── server.js                      # Server startup & graceful shutdown
├── tests/                             # 8 Vitest + Supertest test suites
├── uploads/                           # Uploaded media & document storage
├── .env.example                       # Template for environment configuration
├── .gitignore
├── package.json
└── README.md
```

---

## 5. Prerequisites & Installation

### Prerequisites
- Node.js >= 18.0.0 (Node 24 recommended)
- PostgreSQL database instance (local PostgreSQL, Supabase, Neon, or Railway)

### Installation
```bash
cd backend
npm install
```

---

## 6. Database Setup & Migrations

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Set your `DATABASE_URL` in `.env`:
   ```env
   DATABASE_URL="postgresql://postgres:password@localhost:5432/samadhansetu?schema=public"
   ```
3. Generate the Prisma Client:
   ```bash
   npm run prisma:generate
   ```
4. Apply the database schema:
   ```bash
   npx prisma migrate dev --name init
   # Or for hosted databases (Supabase/Neon):
   npx prisma db push
   ```
5. Seed the database with sample demo records:
   ```bash
   npm run prisma:seed
   ```

---

## 7. Demo Accounts for Hackathon Jury

All accounts are pre-configured with the default password: `Password@123`

| Role | Email | Password | Purpose |
| :--- | :--- | :--- | :--- |
| **`ADMIN`** | `admin@samadhansetu.gov.in` | `Password@123` | Challenge verification, dashboard metrics, audit logs |
| **`CITIZEN`** | `citizen@samadhansetu.gov.in` | `Password@123` | Problem submission & tracking |
| **`STUDENT`** | `student@samadhansetu.gov.in` | `Password@123` | Team leader, solution proposal submitter |
| **`FACULTY`** | `faculty@samadhansetu.gov.in` | `Password@123` | Academic evaluator & reviewer |
| **`INDUSTRY_EXPERT`** | `expert@samadhansetu.gov.in` | `Password@123` | Commercial & technical feasibility reviewer |
| **`ORGANIZATION`** | `organization@samadhansetu.gov.in` | `Password@123` | Municipal/University institutional publisher |

---

## 8. Running the Application

### Development Mode (with hot-reload):
```bash
npm run dev
```

### Production Mode:
```bash
npm start
```

Default URLs:
- **Server Root:** `http://localhost:5000/`
- **Swagger Docs:** `http://localhost:5000/api/docs`
- **Health Check:** `http://localhost:5000/api/v1/health`

---

## 9. Running Automated Tests

Run the comprehensive Vitest test suite covering authentication, RBAC, challenges, teams, solutions, reviews, milestones, uploads, and health check:

```bash
npm test
```

### Test Coverage Highlights:
- ✅ **Health Check**: Server availability & database latency verification.
- ✅ **Authentication**: Registration, login, password hashing, 401 on bad credentials, token refresh rotation, and reuse detection.
- ✅ **RBAC Enforcement**: Access control for CITIZEN, STUDENT, FACULTY, INDUSTRY_EXPERT, ORGANIZATION, and ADMIN.
- ✅ **Challenge Lifecycle**: Multi-step submission, location validation, and admin approval/rejection.
- ✅ **Team Collaboration**: Team creation, invitation sending, invitation responses, role assignments.
- ✅ **Solution Management**: Proposal submission, status transitions, expert reviews with multidimensional scores, and milestone progress.
- ✅ **File Upload Security**: Verification of allowed MIME types (PDF, PNG, JPEG) and rejection of unsafe files (.exe, .sh) with HTTP 400.

---

## 10. API Documentation (Swagger)

Interactive Swagger UI is accessible at:
👉 **`http://localhost:5000/api/docs`**

Raw OpenAPI 3.0 specification available at:
👉 **`http://localhost:5000/api/docs.json`**

### Core Endpoint Summary

| Module | Method | Endpoint | Description | Auth Required |
| :--- | :---: | :--- | :--- | :---: |
| **Health** | `GET` | `/api/v1/health` | System health & DB ping | None |
| **Auth** | `POST` | `/api/v1/auth/register` | Register new user account | None |
| **Auth** | `POST` | `/api/v1/auth/login` | Login & receive tokens | None |
| **Auth** | `POST` | `/api/v1/auth/refresh-token` | Rotate refresh token | None |
| **Auth** | `GET` | `/api/v1/auth/me` | Current authenticated user profile | Bearer Token |
| **Users** | `GET` | `/api/v1/users/profile` | Detailed user profile | Bearer Token |
| **Users** | `PUT` | `/api/v1/users/profile` | Update personal details | Bearer Token |
| **Users** | `PUT` | `/api/v1/users/profile/academic` | Update academic records | Bearer Token |
| **Users** | `PUT` | `/api/v1/users/profile/skills` | Update skill tags | Bearer Token |
| **Challenges** | `GET` | `/api/v1/challenges` | List approved challenges (search & filter) | Optional |
| **Challenges** | `POST` | `/api/v1/challenges` | Submit new challenge + attachments | Bearer Token |
| **Challenges** | `GET` | `/api/v1/challenges/:id` | Get challenge by ID | Optional |
| **Challenges** | `PATCH` | `/api/v1/challenges/:id/status`| Approve or reject challenge | Admin Only |
| **Teams** | `POST` | `/api/v1/teams` | Create collaborative team | Student/Faculty/Admin |
| **Teams** | `POST` | `/api/v1/teams/:id/invitations` | Invite team members | Team Leader |
| **Teams** | `PATCH` | `/api/v1/teams/invitations/:id/respond` | Accept/Reject invitation | Bearer Token |
| **Solutions** | `POST` | `/api/v1/solutions` | Submit solution proposal | Bearer Token |
| **Solutions** | `GET` | `/api/v1/solutions` | Filter solutions by challenge/team | Optional |
| **Solutions** | `PATCH` | `/api/v1/solutions/:id/status` | Advance solution lifecycle | Evaluator/Admin |
| **Reviews** | `POST` | `/api/v1/reviews` | Submit expert rating & feedback | Faculty/Expert/Admin |
| **Reviews** | `GET` | `/api/v1/reviews/solution/:solutionId` | Get reviews for a solution | Optional |
| **Progress** | `POST` | `/api/v1/progress` | Add milestone / progress update | Team/Author |
| **Notifications** | `GET` | `/api/v1/notifications` | Get in-app alerts | Bearer Token |
| **Admin** | `GET` | `/api/v1/admin/stats` | Executive platform metrics | Admin Only |
| **Analytics** | `GET` | `/api/v1/analytics/summary` | Problems vs Solutions summary | None |
| **Analytics** | `GET` | `/api/v1/analytics/geographic` | Distribution by city and state | None |
| **Analytics** | `GET` | `/api/v1/analytics/report` | Comprehensive impact report | None |

---

## 11. React Frontend Integration Guide

Our React frontend (Vite + Tailwind CSS + Axios) can easily consume these APIs.

### 1. Consistent API Response Format

#### Standard Success:
```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": { ... }
}
```

#### Standard Error:
```json
{
  "success": false,
  "message": "Descriptive error message",
  "errors": [ ... ]
}
```

### 2. Recommended Axios Client Setup (`src/services/api.js`)

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:5000/api/v1',
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request Interceptor: Attach Access Token
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('samadhan_access_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response Interceptor: Automatic Refresh Token Rotation
api.interceptors.response.use(
  (response) => response.data,
  async (error) => {
    const originalRequest = error.config;
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;
      const refreshToken = localStorage.getItem('samadhan_refresh_token');
      if (refreshToken) {
        try {
          const res = await axios.post('http://localhost:5000/api/v1/auth/refresh-token', {
            refreshToken,
          });
          const { accessToken, refreshToken: newRefreshToken } = res.data.data;
          localStorage.setItem('samadhan_access_token', accessToken);
          localStorage.setItem('samadhan_refresh_token', newRefreshToken);
          originalRequest.headers.Authorization = `Bearer ${accessToken}`;
          return api(originalRequest);
        } catch (refreshErr) {
          localStorage.clear();
          window.location.href = '/login';
        }
      }
    }
    return Promise.reject(error.response?.data || error);
  }
);

export default api;
```

---

## 12. Completed & Planned Features

### ✅ Completed Features
- Full 6-role RBAC authorization system.
- Secure JWT authentication with Refresh Token rotation and reuse detection.
- Normalised PostgreSQL database schema with UUID primary keys and cascading deletion rules.
- Societal challenge submission with image/document upload validation.
- Admin challenge verification with approval/rejection reason logging.
- Team collaboration system with invitation workflow and role assignments.
- Solution proposal submission linked with teams and challenges.
- Multi-dimensional expert evaluation (Technical Feasibility, Impact, Scalability).
- Lifecycle status tracking with milestone progress updates and status history.
- Notification dispatching across challenge, team, and solution events.
- Executive Admin dashboard and Impact Analytics (geographic breakdown, category breakdown).
- Interactive OpenAPI / Swagger documentation.
- 31 passing unit and integration tests.

### 🔮 Future Enhancements
- Integration of SMS gateway (e.g. CDAC / Twilio) for rural citizens without active internet access.
- Spatial GIS mapping using PostGIS extensions for precise flood and pothole heatmaps.
- WebSocket support for real-time live notification popups.
