#  Campus Event Tracker

A full-stack MERN application for managing inter-college event participation — students register for events, submit live/geo-tagged proof of attendance and certificates, and faculty review, verify, and export achievement records.

##  Features

- **Role-based accounts** — separate student and faculty registration/login (one faculty account per department)
- **Event registration** — individual or team events, with multi-day event support and banner/PPT uploads
- **Team workflow** — invite teammates, accept/reject invitations, track per-member status
- **Live verification** — webcam capture with GPS geo-tagging for on-the-spot attendance proof
- **Certificate submission** — upload certificates or submit Google Drive links, including per-member links for team events
- **Faculty review** — approve/reject event registrations, verify submissions, leave remarks
- **Notifications** — in-app notifications for approvals, rejections, and verification updates
- **Dashboards** — student dashboard (my events, achievements) and faculty dashboard (department-wide stats, achievements by year)
- **Excel export** — faculty can export verified achievement records to Excel

##  Tech Stack

**Frontend**
- React 19 + Vite
- React Router
- Axios
- React Hot Toast
- React Webcam
- Lucide React (icons)

**Backend**
- Node.js + Express 5
- MongoDB + Mongoose
- JWT authentication
- bcryptjs (password hashing)
- Multer (file uploads)
- xlsx (Excel export)

##  Project Structure

```
college-event-management/
├── backend/
│   ├── models/          # Mongoose schemas (User, Event, Submission, Achievement, ExcelRow, GeoPhoto, Notification)
│   ├── routes/           # authRoutes, eventRoutes, notificationRoutes
│   ├── middleware/        # auth / role-check middleware
│   ├── utils/             # helper utilities
│   ├── uploads/           # uploaded files (certificates, photos, banners)
│   ├── exports/           # generated Excel exports
│   └── server.js          # Express app entry point
├── frontend/
│   ├── src/
│   │   ├── api/            # Axios API client
│   │   ├── components/     # shared UI components (Navigation, etc.)
│   │   ├── context/         # AuthContext
│   │   └── pages/           # Login, Register, FacultyRegister, StudentDashboard,
│   │                         # FacultyDashboard, RegisterEvent, LiveVerification,
│   │                         # SubmitCertificate, Profile
│   └── vite.config.js
└── package.json           # root scripts (runs both frontend & backend)
```

##  Getting Started

### Prerequisites

- Node.js 18.x or 20.x
- npm 9.x or 10.x
- A MongoDB instance (local or Atlas)

### Installation

```bash
# Clone the repo
git clone <your-repo-url>
cd college-event-management

# Install all dependencies (root, backend, frontend)
npm run install-all
```

### Environment Variables

**backend/.env**
```env
PORT=5000
NODE_ENV=development
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CORS_ORIGIN=http://localhost:5173
```

**frontend/.env**
```env
VITE_API_URL=http://localhost:5000
VITE_APP_NAME=Campus Event Tracker
```

### Running Locally

```bash
# Run backend + frontend together
npm run dev

# Or run them separately
cd backend && npm run dev      # API on http://localhost:5000
cd frontend && npm run dev     # App on http://localhost:5173
```

### Build for Production

```bash
npm run build          # builds the frontend
npm start               # starts the backend (serves the API)
```

##  API Overview

| Base Route | Description |
|---|---|
| `POST /api/auth/register` | Student registration |
| `POST /api/auth/register-faculty` | Faculty registration |
| `POST /api/auth/login` | Login (student/faculty) |
| `GET /api/auth/me` | Get current user profile |
| `PUT /api/auth/profile` | Update profile |
| `POST /api/events` | Register a new event |
| `GET /api/events/my-events` | Get events for the logged-in student |
| `GET /api/events/invitations` | Get pending team invitations |
| `POST /api/events/:id/accept-invitation` | Accept a team invitation |
| `POST /api/events/:id/reject-invitation` | Reject a team invitation |
| `POST /api/events/:id/live-verification` | Submit live/geo-tagged verification photo |
| `POST /api/events/:id/post-submission` | Submit certificates/results after the event |
| `GET /api/events/my-achievements` | Get the student's verified achievements |
| `GET /api/events/all` / `/global` | Faculty: view all events (dept / global) |
| `PUT /api/events/:id/status` | Faculty: approve/reject an event |
| `PUT /api/events/submission/:id/verify` | Faculty: verify a submission |
| `GET /api/events/export/excel` | Faculty: export achievements to Excel |
| `GET /api/notifications` | Get notifications |
| `PUT /api/notifications/:id/read` | Mark notification as read |

Health check endpoints: `GET /`, `GET /health`, `GET /api/health`

##  Authentication

JWT-based authentication. Tokens are issued on login/register and must be sent as `Authorization: Bearer <token>` on protected routes. Roles (`student` / `faculty`) gate access to role-specific endpoints via middleware.
