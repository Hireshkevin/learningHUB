<p align="center">
  <img src="https://img.shields.io/badge/LearningHUB-LMS-6366F1?style=for-the-badge&logo=book&logoColor=white" alt="LearningHUB" />
</p>

<h1 align="center">📚 LearningHUB</h1>
<p align="center"><strong>A modern, open-source Learning Management System built with React, Flask, and MySQL.</strong></p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#api-reference">API Reference</a> •
  <a href="#license">License</a>
</p>

---

LearningHUB is a full-stack LMS with role-based access control for **Admins**, **Teachers**, and **Students**. Teachers manage courses using simple YouTube links instead of heavy video uploads, and the whole UI is wrapped in a polished dark, glassmorphic design.

## Features

**Core**
- JWT authentication with bcrypt password hashing
- Three roles — Admin, Teacher, Student — each with dedicated dashboards and protected routes
- YouTube-based course creation (no video hosting required)
- Bulk course assignment from teachers to students
- Student-side progress tracking and completion marking

**Design**
- Dark theme with sapphire/emerald accents
- Glassmorphism on cards and modals, with subtle floating background orbs
- 3D tilted course cards
- Fully responsive across mobile, tablet, and desktop

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, React Router v6, Tailwind CSS, Framer Motion, Axios, Vite |
| Backend | Flask 3.1.1, Flask-SQLAlchemy, Flask-JWT-Extended, Flask-CORS, PyMySQL, bcrypt |
| Database | MySQL 8.0+ |

## Project Structure

```
learninghub/
├── learninghub-backend/          # Flask REST API
│   ├── app/
│   │   ├── __init__.py           # App factory
│   │   ├── models.py             # SQLAlchemy models (User, Course, Enrollment)
│   │   ├── routes/
│   │   │   ├── auth.py           # Authentication
│   │   │   ├── admin.py          # Admin endpoints
│   │   │   ├── teacher.py        # Teacher endpoints
│   │   │   └── student.py        # Student endpoints
│   │   └── utils/decorators.py   # Role-based access decorators
│   ├── requirements.txt
│   ├── run.py                    # Dev server entry point
│   ├── schema.sql                # MySQL schema
│   └── .env.example
│
└── learninghub-frontend/         # React + Vite app
    ├── src/
    │   ├── App.jsx                # Router
    │   ├── main.jsx                # Entry point
    │   ├── index.css               # Global styles
    │   ├── api/axios.js             # HTTP client with JWT auth
    │   ├── components/common/
    │   │   ├── Navbar.jsx
    │   │   ├── Modal.jsx
    │   │   ├── GlassCard.jsx
    │   │   ├── TiltedCard.jsx
    │   │   ├── StatsCard.jsx
    │   │   └── FloatingOrbs.jsx
    │   ├── context/AuthContext.jsx  # Global auth state
    │   ├── pages/
    │   │   ├── Login.jsx
    │   │   ├── Register.jsx
    │   │   ├── AdminDashboard.jsx
    │   │   ├── TeacherDashboard.jsx
    │   │   ├── StudentDashboard.jsx
    │   │   └── VideoPlayer.jsx
    │   └── routes/ProtectedRoute.jsx
    ├── index.html
    ├── package.json
    ├── tailwind.config.js
    ├── vite.config.js
    └── .env.example
```

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.9+
- MySQL 8.0+
- Git

### Backend

```bash
cd learninghub-backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Set up the database:

```bash
mysql -u root -p < schema.sql
```

Or manually:

```sql
CREATE DATABASE learninghub CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE learninghub;
-- paste contents of schema.sql
```

Configure and run:

```bash
cp .env.example .env    # edit with your DB credentials
python run.py           # runs at http://localhost:5000
```

### Frontend

```bash
cd learninghub-frontend
npm install
cp .env.example .env     # default API URL already points to http://localhost:5000/api
npm run dev               # runs at http://localhost:5173
```

### First-Time Setup

1. Visit `http://localhost:5173/register` and create the first account — it automatically becomes the admin.
2. Log in and go to **Admin Dashboard → Users → Add Teacher** to create a teacher account.
3. Log in as the teacher to add students and create courses.

**Sample credentials** (if using seed data):

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Teacher | `teacher` | `teacher123` |
| Student | `student` | `student123` |

## API Reference

### Auth — `/api/auth`
| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Create admin account |
| POST | `/login` | Login, returns JWT |
| GET | `/me` | Get current user info |

### Admin — `/api/admin` *(admin only)*
| Method | Endpoint | Description |
|---|---|---|
| GET | `/overview` | System statistics |
| GET | `/users?role=teacher` | List users by role |
| POST | `/users` | Create teacher account |
| PUT | `/users/:id` | Update user |
| DELETE | `/users/:id` | Delete user |

### Teacher — `/api/teacher` *(teacher only)*
| Method | Endpoint | Description |
|---|---|---|
| GET | `/students` | List my students |
| POST | `/students` | Create student account |
| GET | `/courses` | List my courses |
| POST | `/courses` | Create YouTube course |
| PUT | `/courses/:id` | Update course |
| DELETE | `/courses/:id` | Delete course |
| POST | `/assign` | Assign course(s) to student(s) |
| GET | `/enrollments` | List enrollments across my courses |

### Student — `/api/student` *(student only)*
| Method | Endpoint | Description |
|---|---|---|
| GET | `/courses` | List enrolled courses |
| PUT | `/courses/:id/complete` | Toggle course completion |

## License

Open-source under the [MIT License](LICENSE).

---

<p align="center">Built with ❤️ for modern education.</p>