# 🎓 AI-Powered Smart Placement & Internship Portal

> **Student:** Suraj Mali | **Roll No:** MCA24256
> **University:** Pimpri Chinchwad University (PCU)
> **Guide:** Prof. Pallavi Ma'am
> **Program:** Masters of Computer Applications (MCA)

---

## 📌 Project Overview

The **Smart Placement and Internship Portal** is a full-stack, production-ready web application that automates and digitizes the entire college placement process. It connects **Students**, **Companies/Recruiters**, and **Placement Officers (Admin)** on a single platform, with AI-powered resume analysis, intelligent job recommendations, and real-time analytics dashboards.

### Key Highlights
- ✅ Three user roles with separate dashboards
- ✅ AI resume analyzer with skill extraction & scoring
- ✅ TF-IDF based AI job recommendation engine
- ✅ Full application lifecycle tracking
- ✅ Admin analytics with 6 chart types
- ✅ Automated eligibility checking (CGPA, department, year)
- ✅ JWT authentication with role-based access control
- ✅ MySQL relational database with Sequelize ORM

---

## 🏗️ Tech Stack

| Layer          | Technology                                      |
|----------------|-------------------------------------------------|
| **Frontend**   | React.js 18, Tailwind CSS, Recharts             |
| **Backend**    | Node.js, Express.js                             |
| **Database**   | MySQL 8.0+ with Sequelize ORM                   |
| **AI Service** | Python 3.10+, FastAPI, Scikit-learn, Pandas     |
| **Auth**       | JWT (JSON Web Token) + Bcrypt                   |
| **File Upload**| Multer (PDF resumes)                            |
| **API Testing**| Postman                                         |

---

## 📁 Project Folder Structure

```
placement-portal/
│
├── 📂 backend/                          # Node.js + Express API Server
│   ├── 📂 config/
│   │   └── db.js                        # MySQL + Sequelize connection
│   ├── 📂 controllers/
│   │   ├── authController.js            # Register, Login, Profile
│   │   ├── studentController.js         # Student profile & resume upload
│   │   ├── jobController.js             # Job CRUD + eligibility check
│   │   ├── applicationController.js     # Apply, track, update status
│   │   ├── adminController.js           # Admin management actions
│   │   └── analyticsController.js       # MySQL analytics queries
│   ├── 📂 middleware/
│   │   └── auth.js                      # JWT protect + authorize roles
│   ├── 📂 models/
│   │   ├── index.js                     # Model associations (FK relations)
│   │   ├── User.js                      # Base user (all roles)
│   │   ├── Student.js                   # Student profile + resume
│   │   ├── Company.js                   # Company profile
│   │   ├── Job.js                       # Job/internship postings
│   │   └── Application.js              # Application + status history
│   ├── 📂 routes/
│   │   ├── authRoutes.js
│   │   ├── studentRoutes.js             # Includes Multer resume upload
│   │   ├── companyRoutes.js
│   │   ├── jobRoutes.js
│   │   ├── applicationRoutes.js
│   │   ├── adminRoutes.js
│   │   └── analyticsRoutes.js
│   ├── 📂 uploads/resumes/              # Uploaded PDF resumes (auto-created)
│   ├── 📂 utils/
│   │   └── seeder.js                    # Sample data seeder (30 students etc.)
│   ├── .env.example                     # Environment variable template
│   ├── package.json
│   └── server.js                        # Express entry point
│
├── 📂 frontend/                         # React.js + Tailwind CSS
│   ├── 📂 public/
│   │   └── index.html
│   └── 📂 src/
│       ├── 📂 components/common/
│       │   └── Layout.jsx               # Sidebar + header shell
│       ├── 📂 context/
│       │   └── AuthContext.jsx          # Global auth state (useReducer)
│       ├── 📂 services/
│       │   └── api.js                   # Axios instance + interceptors
│       ├── 📂 pages/
│       │   ├── 📂 auth/
│       │   │   ├── LoginPage.jsx
│       │   │   └── RegisterPage.jsx
│       │   ├── 📂 student/
│       │   │   ├── StudentDashboard.jsx
│       │   │   ├── StudentProfile.jsx
│       │   │   ├── JobListings.jsx
│       │   │   ├── JobDetail.jsx
│       │   │   ├── MyApplications.jsx
│       │   │   └── Recommendations.jsx
│       │   ├── 📂 company/
│       │   │   ├── CompanyDashboard.jsx
│       │   │   ├── CompanyProfile.jsx
│       │   │   ├── PostJob.jsx
│       │   │   ├── MyPostings.jsx
│       │   │   └── Applicants.jsx
│       │   └── 📂 admin/
│       │       ├── AdminDashboard.jsx
│       │       ├── ManageUsers.jsx
│       │       ├── ManageJobs.jsx
│       │       ├── ManageCompanies.jsx
│       │       └── AnalyticsDashboard.jsx
│       ├── App.jsx                      # Routes + role-based guards
│       ├── index.js
│       └── index.css
│
├── 📂 ai-service/                       # Python FastAPI Microservice
│   ├── 📂 routes/
│   │   ├── __init__.py
│   │   ├── resume_routes.py             # Skill extraction + resume scoring
│   │   ├── recommendation_routes.py     # TF-IDF job matching
│   │   └── analytics_routes.py          # Placement prediction + skill gap
│   ├── main.py                          # FastAPI entry point
│   └── requirements.txt
│
└── README.md
```

---

## 🗄️ MySQL Database Schema

### Table: `users`
| Column      | Type         | Description                  |
|-------------|--------------|------------------------------|
| id          | INT (PK)     | Auto-increment primary key   |
| name        | VARCHAR(100) | Full name                    |
| email       | VARCHAR(150) | Unique email                 |
| password    | VARCHAR(255) | Bcrypt hashed                |
| role        | ENUM         | student / company / admin    |
| isActive    | BOOLEAN      | Account active status        |
| isApproved  | BOOLEAN      | Admin approval flag          |
| createdAt   | DATETIME     | Sequelize timestamp          |
| updatedAt   | DATETIME     | Sequelize timestamp          |

### Table: `students`
| Column               | Type         | Description                   |
|----------------------|--------------|-------------------------------|
| id                   | INT (PK)     |                               |
| userId               | INT (FK)     | References users.id           |
| rollNumber           | VARCHAR(50)  | Unique roll number            |
| department           | ENUM         | CS / IT / MCA / etc.          |
| year                 | INT          | Study year (1–5)              |
| cgpa                 | DECIMAL(4,2) | CGPA out of 10                |
| skills               | JSON         | Array of skill strings        |
| resumeUrl            | VARCHAR(500) | Path to uploaded PDF          |
| resumeExtractedSkills| JSON         | AI-extracted skills           |
| resumeAnalysisScore  | FLOAT        | AI resume score (0–100)       |
| projects             | JSON         | Array of project objects      |
| placementStatus      | ENUM         | Not Placed / Placed / Opted Out|
| placedCompany        | VARCHAR(200) | Company where placed          |
| placedSalary         | BIGINT       | Salary in INR                 |

### Table: `companies`
| Column       | Type         | Description               |
|--------------|--------------|---------------------------|
| id           | INT (PK)     |                           |
| userId       | INT (FK)     | References users.id       |
| companyName  | VARCHAR(200) | Company name              |
| industry     | ENUM         | IT/Software / Finance etc.|
| isVerified   | BOOLEAN      | Admin verified flag       |

### Table: `jobs`
| Column              | Type         | Description                  |
|---------------------|--------------|------------------------------|
| id                  | INT (PK)     |                              |
| companyId           | INT (FK)     | References companies.id      |
| title               | VARCHAR(200) | Job title                    |
| type                | ENUM         | Full-time/Internship/etc.    |
| requiredSkills      | JSON         | Array of required skills     |
| minCGPA             | DECIMAL(4,2) | Minimum CGPA eligibility     |
| allowedDepartments  | JSON         | Eligible departments         |
| salaryMin / salaryMax| BIGINT      | Salary range                 |
| applicationDeadline | DATE         | Last date to apply           |
| status              | ENUM         | Pending/Approved/Rejected    |

### Table: `applications`
| Column        | Type    | Description                          |
|---------------|---------|--------------------------------------|
| id            | INT(PK) |                                      |
| jobId         | INT(FK) | References jobs.id                   |
| studentId     | INT(FK) | References students.id               |
| status        | ENUM    | Applied/Shortlisted/Selected/etc.    |
| statusHistory | JSON    | Full history of status changes       |
| matchScore    | FLOAT   | AI-computed match score (0–100)      |
| isEligible    | BOOLEAN | Auto-checked on application          |

---

## 🔌 API Endpoints

### Auth — `/api/auth`
| Method | Endpoint          | Access  | Description          |
|--------|-------------------|---------|----------------------|
| POST   | /register         | Public  | Register new user    |
| POST   | /login            | Public  | Login, get JWT token |
| GET    | /me               | Private | Get current user     |
| PUT    | /updatepassword   | Private | Change password      |

### Students — `/api/students`
| Method | Endpoint          | Access  | Description              |
|--------|-------------------|---------|--------------------------|
| GET    | /profile          | Student | Get own profile          |
| PUT    | /profile          | Student | Update profile           |
| PUT    | /resume           | Student | Upload PDF resume        |
| GET    | /recommendations  | Student | AI job recommendations   |
| GET    | /                 | Admin   | List all students        |

### Jobs — `/api/jobs`
| Method | Endpoint       | Access        | Description          |
|--------|----------------|---------------|----------------------|
| GET    | /              | All auth      | List approved jobs   |
| GET    | /:id           | All auth      | Get single job       |
| POST   | /              | Company       | Create job posting   |
| PUT    | /:id           | Company/Admin | Update job           |
| DELETE | /:id           | Company/Admin | Delete job           |
| GET    | /my-postings   | Company       | Own job postings     |

### Applications — `/api/applications`
| Method | Endpoint        | Access        | Description            |
|--------|-----------------|---------------|------------------------|
| POST   | /:jobId         | Student       | Apply to a job         |
| GET    | /my             | Student       | My applications        |
| GET    | /job/:jobId     | Company/Admin | Applicants for job     |
| PUT    | /:id/status     | Company/Admin | Update status          |
| PUT    | /:id/withdraw   | Student       | Withdraw application   |

### Admin — `/api/admin`
| Method | Endpoint                 | Access | Description            |
|--------|--------------------------|--------|------------------------|
| GET    | /dashboard               | Admin  | Stats summary          |
| GET    | /users                   | Admin  | All users              |
| PUT    | /users/:id/toggle        | Admin  | Activate/deactivate    |
| GET    | /jobs/pending            | Admin  | Pending approvals      |
| PUT    | /jobs/:id/approve        | Admin  | Approve/reject job     |
| PUT    | /companies/:id/approve   | Admin  | Approve company        |

### Analytics — `/api/analytics`
| Method | Endpoint              | Access | Chart Description         |
|--------|-----------------------|--------|---------------------------|
| GET    | /cgpa-placement       | Admin  | CGPA vs placement rate    |
| GET    | /skill-demand         | Admin  | Top 15 demanded skills    |
| GET    | /salary-distribution  | Admin  | Salary range breakdown    |
| GET    | /department-stats     | Admin  | Dept-wise stats           |
| GET    | /placement-trends     | Admin  | Month-wise trend          |
| GET    | /company-stats        | Admin  | Company selection ratios  |

### AI Service — `http://localhost:8000/api`
| Method | Endpoint           | Description                       |
|--------|--------------------|-----------------------------------|
| POST   | /analyze-resume    | Extract skills + score resume PDF |
| POST   | /recommend-jobs    | TF-IDF job match + ranking        |
| POST   | /predict-placement | Placement probability (0–100%)    |
| POST   | /skill-gap         | Missing skills for target role    |

---

## ⚙️ Complete Setup & Run Instructions

### ✅ Prerequisites — Install These First

| Software    | Version | Download Link                              |
|-------------|---------|---------------------------------------------|
| Node.js     | v18+    | https://nodejs.org                          |
| Python      | 3.10+   | https://python.org (check "Add to PATH")    |
| MySQL       | 8.0+    | https://dev.mysql.com/downloads/installer/  |
| VS Code     | Latest  | https://code.visualstudio.com               |

---

### STEP 1 — Extract the Project

1. Download and extract `placement-portal.zip`
2. Open the `placement-portal/` folder in VS Code

---

### STEP 2 — Setup MySQL Database

1. Open **MySQL Command Line** or **MySQL Workbench**
2. Login with your root password
3. Run this command to create the database:

```sql
CREATE DATABASE placement_portal;
```

4. Verify it was created:
```sql
SHOW DATABASES;
```

---

### STEP 3 — Setup Backend

Open a terminal in VS Code (`Ctrl + ~`) and run:

```bash
cd backend
npm install
```

Create your environment file:
```bash
# Windows
copy .env.example .env

# Mac/Linux
cp .env.example .env
```

Open `.env` and update your MySQL credentials:
```env
PORT=5000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_actual_mysql_password
DB_NAME=placement_portal
JWT_SECRET=placement_portal_secret_key_2024
JWT_EXPIRE=30d
AI_SERVICE_URL=http://localhost:8000
CLIENT_URL=http://localhost:3000
```

**Seed sample data** (creates all tables automatically + inserts 30 students, 4 companies, 4 jobs):
```bash
node utils/seeder.js
```

Expected output:
```
✅ MySQL Connected successfully
✅ All tables synced
✅ Companies created
✅ Students created
✅ Jobs created
🎉 Seed completed!
  Admin   → admin@pcu.edu            / Admin@123
  Company → hr@techcorpsolutions.com / Company@123
  Student → student1@pcu.edu        / Student@123
```

**Start the backend server:**
```bash
npm run dev
```
✅ You should see: `🚀 Server running on port 5000`

---

### STEP 4 — Setup AI Service

Open a **second terminal** in VS Code:

```bash
cd ai-service
```

Create and activate a virtual environment:
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Mac/Linux
python3 -m venv venv
source venv/bin/activate
```

Install Python packages:
```bash
pip install -r requirements.txt
```

Start the AI service:
```bash
uvicorn main:app --reload --port 8000
```
✅ You should see: `Uvicorn running on http://0.0.0.0:8000`

---

### STEP 5 — Setup Frontend

Open a **third terminal** in VS Code:

```bash
cd frontend
npm install
npm start
```

✅ Browser opens automatically at **http://localhost:3000**

---

### STEP 6 — Login and Test

Click any demo button on the login page:

| Role    | Email                         | Password     |
|---------|-------------------------------|--------------|
| 👨‍🎓 Student | student1@pcu.edu         | Student@123  |
| 🏢 Company | hr@techcorpsolutions.com | Company@123  |
| 👨‍💼 Admin  | admin@pcu.edu            | Admin@123    |

---

## 📋 All 3 Services Summary

```
Terminal 1 → cd backend    → npm run dev                        → http://localhost:5000
Terminal 2 → cd ai-service → uvicorn main:app --reload --port 8000 → http://localhost:8000
Terminal 3 → cd frontend   → npm start                          → http://localhost:3000
```

**All 3 must be running simultaneously.**

---

## 🔒 Security Features

- JWT authentication on all protected routes
- Bcrypt password hashing (salt rounds: 10)
- Role-based access control (Student / Company / Admin)
- Rate limiting (200 req / 10 min per IP)
- Helmet.js HTTP security headers
- Companies require admin approval before posting jobs
- Job postings require admin approval before going live
- Duplicate application prevention via MySQL unique constraint

---

## 🤖 AI Features Explained

1. **Resume Analyzer** — Parses uploaded PDF, extracts skill keywords using regex, scores resume quality (0–100) based on skills count, project mentions, and resume length.

2. **Job Recommender** — Uses TF-IDF + cosine similarity to rank all available jobs against a student's skill profile. Returns top N matches with matched/missing skills.

3. **Placement Predictor** — Heuristic model that estimates placement probability based on CGPA, skill count, and presence of high-demand skills.

4. **Skill Gap Analyzer** — Compares student skills against target role requirements and shows readiness score + missing skills to learn.

---

## 📊 Analytics Dashboard (Admin Only)

| Chart                   | Type    | Description                                |
|-------------------------|---------|--------------------------------------------|
| CGPA vs Placement Rate  | Bar     | How CGPA range affects placement success   |
| Salary Distribution     | Bar     | Students grouped by salary package range   |
| Top Skill Demand        | Bar     | Most required skills across all job posts  |
| Department Stats        | Table   | Per-department placement rate & avg salary |
| Monthly Trend           | Line    | Month-wise placement count for the year    |
| Company Selection Ratio | Table   | Top companies by selection rate            |

---

## 🚀 User Flow

```
STUDENT
  Register → Complete Profile → Upload Resume (AI analyzes)
  → Browse Jobs → Check Eligibility → Apply
  → Track Status (Applied → Shortlisted → Selected)
  → View AI Recommendations

COMPANY
  Register (pending admin approval)
  → Post Job (pending admin approval)
  → View Applicants → Shortlist → Schedule Interview → Select

ADMIN
  Approve Company Registrations → Approve Job Postings
  → Manage Users → Monitor Placement Statistics
  → View Analytics Dashboard
```

---

## 📝 Notes for Submission

- Database: **MySQL 8.0** with **Sequelize ORM** (replaces MongoDB)
- All MySQL tables are auto-created by Sequelize on first run (`sync`)
- Raw SQL queries used for complex analytics (GROUP BY, CASE WHEN)
- JSON columns used in MySQL for arrays (skills, projects, statusHistory)
- The AI service is optional — backend gracefully falls back if unavailable
