# SmartIntern --- Job & Internship Portal

SmartIntern is a full-stack job and internship portal built with the
MERN stack. It connects students looking for opportunities with
recruiters managing job listings and applications, with administration
features for platform management.

## Live Demo

-   **Frontend:** https://smart-intern-two.vercel.app
-   **Backend:** https://smartintern-fkbj.onrender.com
-   **GitHub:** https://github.com/rathore80/SmartIntern

## Features

### Student

-   Register and log in.
-   Create and manage a profile, including skills, education, projects,
    and experience.
-   Add GitHub, LinkedIn, and portfolio links.
-   Upload a resume.
-   Browse, search, and filter jobs and internships.
-   Apply for opportunities and track application status.
-   View profile-based job recommendations.
-   Receive application-related notifications.

### Recruiter

-   Manage a recruiter profile.
-   Create and manage job listings.
-   View applicants and manage application statuses.

### Admin

-   Access an admin dashboard.
-   Manage users and job listings.

## Technology Stack

  Layer              Technologies
  ------------------ -------------------------------------
  Frontend           React.js, Vite, CSS
  Routing            React Router
  State management   React Context API
  HTTP client        Axios
  Backend            Node.js, Express.js
  Database           MongoDB Atlas
  ODM                Mongoose
  Authentication     JWT
  Password hashing   bcrypt
  File uploads       Multer
  Version control    Git, GitHub
  Deployment         Vercel (frontend), Render (backend)

## Architecture

SmartIntern follows a three-tier architecture:

1.  **Presentation:** React frontend hosted on Vercel.
2.  **Application:** Express and Node.js REST API hosted on Render.
3.  **Data:** MongoDB Atlas accessed through Mongoose.

``` text
React + Vite (Vercel)
        |
      Axios
        |
Express + Node.js (Render)
        |
     Mongoose
        |
MongoDB Atlas
```

## Backend Structure

``` text
server/
├── config/
│   └── db.js
├── controllers/
│   ├── authcontroller.js
│   ├── studentController.js
│   ├── recruiterController.js
│   ├── jobcontroller.js
│   ├── applicationController.js
│   ├── recommendationController.js
│   ├── notificationController.js
│   └── adminController.js
├── middleware/
├── models/
│   ├── User.js
│   ├── StudentProfile.js
│   ├── RecruiterProfile.js
│   ├── Job.js
│   ├── Application.js
│   └── Notification.js
├── routes/
├── uploads/
├── .env
├── package.json
└── server.js
```

## Database Models

  Model                Purpose
  -------------------- ----------------------------------------
  `User`               Account and authentication information
  `StudentProfile`     Student details and resume metadata
  `RecruiterProfile`   Recruiter information
  `Job`                Job and internship listings
  `Application`        Applications and their statuses
  `Notification`       User notifications

Related documents are connected using MongoDB ObjectId references.
Mongoose `populate()` is used when related document data is required.

## Job Recommendation Logic

The project includes a weighted, rule-based recommendation system:

  Matching criterion         Weight
  ---------------------- ----------
  Skills                        60%
  Experience                    20%
  Education                     10%
  Location / work mode          10%
  **Total**                **100%**

The system compares student profile information with job requirements to
identify relevant opportunities. This is rule-based matching, not a
machine-learning model.

## API Route Groups

  Route prefix             Responsibility
  ------------------------ ------------------------
  `/api/auth`              Registration and login
  `/api/students`          Student profiles
  `/api/recruiters`        Recruiter profiles
  `/api/jobs`              Job management
  `/api/applications`      Job applications
  `/api/recommendations`   Job recommendations
  `/api/admin`             Admin operations
  `/api/notifications`     Notifications

These are route prefixes; consult the backend route files for exact
endpoint paths, HTTP methods, and request payloads.

## Local Development Setup

### Prerequisites

-   Node.js and npm
-   MongoDB Atlas account or local MongoDB instance
-   Git

### 1. Clone the repository

``` bash
git clone https://github.com/rathore80/SmartIntern.git
cd SmartIntern
```

### 2. Set up the backend

``` bash
cd server
npm install
```

Create `server/.env`:

``` env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_strong_jwt_secret
CLIENT_URL=http://localhost:5173
```

Start the backend:

``` bash
npm run dev
```

### 3. Set up the frontend

In a second terminal:

``` bash
cd client
npm install
```

Create `client/.env`:

``` env
VITE_API_URL=http://127.0.0.1:5000
```

Start the frontend:

``` bash
npm run dev
```

Vite normally serves the frontend at `http://localhost:5173`. The
frontend API client appends `/api` to `VITE_API_URL`, so set the
variable to the backend origin only---do not append `/api`.

## Production Deployment

### Frontend --- Vercel

-   Root directory: `client`
-   Framework: Vite
-   Build command: `npm run build`
-   Output directory: `dist`

Environment variable:

``` env
VITE_API_URL=https://smartintern-fkbj.onrender.com
```

The project uses `client/vercel.json` rewrites so React Router routes
work on direct navigation and refresh.

### Backend --- Render

-   Root directory: `server`
-   Build command: `npm install`
-   Start command: `npm start`

Configure these environment variables in Render:

``` env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_strong_jwt_secret
CLIENT_URL=https://smart-intern-two.vercel.app
```

Keep real credentials in hosting-provider environment settings. Never
commit `.env` files, tokens, or database credentials.

## Development Milestones

1.  **Project setup and architecture:** Initialized frontend, backend,
    dependencies, and MongoDB connection.
2.  **Database and student profiles:** Created Mongoose models and
    student profile management, including resume upload.
3.  **Authentication and authorization:** Added registration, login,
    bcrypt password hashing, JWT, and role-based access.
4.  **Job and recruiter management:** Added recruiter profiles, job
    posting, search, filtering, and pagination.
5.  **Applications:** Added application submission, applicant
    management, and status tracking.
6.  **Recommendations, notifications, and admin:** Added weighted job
    matching, notifications, and admin management.
7.  **Frontend integration and testing:** Connected React pages to
    backend APIs and tested workflows.
8.  **Production deployment:** Deployed the frontend on Vercel, backend
    on Render, and connected MongoDB Atlas.

## Security and Production Notes

-   Passwords are hashed using bcrypt; never store plain-text passwords.
-   Protected backend routes use JWT authentication and role-based
    authorization.
-   Configure CORS to allow the deployed frontend origin.
-   Do not commit `.env` files, tokens, or database credentials.
-   Resume files currently use `server/uploads/`. Render's local
    filesystem on a free web service is not persistent across restarts
    or redeploys. Move resume uploads to persistent object storage
    before relying on them in production.

## Future Improvements

-   Move resume uploads to persistent cloud object storage.
-   Add comprehensive automated tests for critical API and UI flows.
-   Improve production monitoring and structured logging.
-   Review validation, rate limiting, and security settings for public
    deployment.
-   Expand and evaluate recommendation quality.

## Author

**SmartIntern** --- Full-Stack MERN Project

------------------------------------------------------------------------

*This README describes the project at a high level. Refer to the current
source code for exact implementation details.*
