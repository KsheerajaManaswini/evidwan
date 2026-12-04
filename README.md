# E-Vidwan

> A full-stack learning platform for course creation, structured learning, assessment and progress tracking.

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.9.5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express.js-5-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)

## Project overview

E-Vidwan brings course delivery and learning workflows into one application. Students can discover and enroll in courses, work through learning materials, attempt quizzes, submit assignments and review their progress. Instructors can author courses, manage content, grade submissions, communicate with learners and review course analytics.

The project pairs a React and TypeScript client with an Express REST API and MongoDB persistence. Its implementation includes role-protected workflows, embedded course content, assessment records, file uploads, email-based OTP flows and scheduled assignment reminders.

## Features

### Student Experience
- Browse available courses and enroll in a course.
- Access enrolled course material, including videos, YouTube links and resources.
- Attempt quizzes and submit assignment files.
- View course announcements and participate in course Q&A.
- Keep course notes and track section completion in the learning view.

### Instructor Experience
- Create, update and delete instructor-owned courses.
- View instructor courses and enrolled learners.
- Review student submissions and record grades and feedback.
- Publish and pin course announcements.
- View instructor dashboard and profile statistics.

### Course Authoring and Assessment
- Create courses through a two-step course-details and content-authoring flow.
- Add videos, YouTube URLs, resources, quizzes and assignments.
- Upload course thumbnails and video content.
- Configure quiz questions, points and passing scores.
- Set assignment completion windows relative to enrollment.
- Evaluate quiz answers on the server and store quiz-attempt records.

### Learning Analytics
- Track section completion and course progress.
- Record quiz attempts, assignment submissions and grades.
- Present student course and assessment statistics.
- Maintain instructor course and student performance data.

### Authentication and Communication
- Register as a Student or Instructor using email OTP verification.
- Log in with bcrypt-hashed passwords and JWT authentication.
- Reset passwords through an email OTP flow.
- Protect API routes with authentication and role checks.
- Persist user notifications and support marking them read or deleting them.
- Send scheduled assignment due-reminder emails.
- Support course Q&A, discussion posts and instructor announcements.

> Notifications are persisted and retrieved through REST APIs. The application does not currently implement live WebSocket notification delivery.

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | React 19, TypeScript, React Router |
| API client | Axios |
| UI and visualization | Bootstrap 5, Bootstrap Icons, React Icons, Framer Motion, Recharts |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens (`jsonwebtoken`), `bcryptjs` |
| File uploads | Multer, local filesystem |
| Email and scheduling | Nodemailer, `node-cron` |
| Testing | Jest, Supertest |

## System architecture

```mermaid
flowchart LR
    Browser["React + TypeScript SPA<br/>Components, hooks, React Router"]
    Services["Frontend service modules<br/>Axios"]
    API["Express REST API<br/>Routes and middleware"]
    Controllers["Controllers<br/>Workflow logic"]
    Models["Mongoose models"]
    Mongo[("MongoDB")]
    Uploads["Local uploads directory<br/>Static /uploads route"]
    Scheduler["node-cron<br/>Assignment reminders"]
    Mailer["Nodemailer<br/>Email provider"]

    Browser --> Services
    Services -->|"HTTP / JSON<br/>Bearer JWT when required"| API
    API --> Controllers
    Controllers --> Models
    Models --> Mongo
    Controllers --> Uploads
    API --> Uploads
    Scheduler --> Mailer
```

The React client calls feature-specific service modules, which use Axios to make HTTP requests. Express routes connect requests to authentication and role middleware and then to controllers. Controllers coordinate application workflows and Mongoose models; Mongoose reads and writes MongoDB documents. Uploaded files are stored on the backend filesystem and served through the Express `/uploads` static route. A scheduled job sends assignment reminder emails through Nodemailer.

### Authentication sequence

```mermaid
sequenceDiagram
    actor User
    participant UI as React client
    participant API as Express API
    participant Auth as Authentication and role middleware
    participant DB as MongoDB

    User->>UI: Submit email and password
    UI->>API: POST /api/auth/login
    API->>DB: Find user and verify bcrypt hash
    DB-->>API: User record
    API-->>UI: JWT and user role
    UI->>UI: Store token and role in sessionStorage
    UI->>API: Protected request with Bearer JWT
    API->>Auth: Verify token and load user
    Auth->>Auth: Check allowed role when route requires it
    Auth-->>API: Authenticated user or 401/403
    API-->>UI: API response
```

Frontend route guards control navigation, while backend middleware authenticates API requests and checks role access. Backend authorization is the enforcement boundary for protected data and actions.

## Database design

MongoDB documents are modeled with Mongoose. Course content, including quiz questions and assignment configuration, is embedded in Course documents. Learner activity, notifications and analytics are represented by separate documents.

```mermaid
erDiagram
    USER {
        ObjectId _id
        string username
        string email
        string password
        string role
        array enrolledCourses
        array createdCourses
    }

    COURSE {
        ObjectId _id
        ObjectId instructor
        string title
        string category
        array content
        array enrolledStudents
    }

    ASSIGNMENT_SUBMISSION {
        ObjectId _id
        ObjectId student
        ObjectId course
        ObjectId assignmentId
        string fileUrl
        number grade
        string feedback
    }

    QUIZ_ATTEMPT {
        ObjectId _id
        ObjectId student
        ObjectId course
        ObjectId quizId
        number score
        number maxScore
    }

    NOTIFICATION {
        ObjectId _id
        ObjectId userId
        string type
        string message
        boolean isRead
    }

    STUDENT_ANALYTICS {
        ObjectId _id
        ObjectId userId
        array enrolledCourses
    }

    INSTRUCTOR_ANALYTICS {
        ObjectId _id
        ObjectId instructor
        array courses
    }

    FORUM_POST {
        ObjectId _id
        ObjectId courseId
        ObjectId author
        string category
        array replies
    }

    USER ||--o{ COURSE : creates
    USER }o--o{ COURSE : "enrollment references on User and Course"
    USER ||--o{ ASSIGNMENT_SUBMISSION : submits
    COURSE ||--o{ ASSIGNMENT_SUBMISSION : receives
    USER ||--o{ QUIZ_ATTEMPT : attempts
    COURSE ||--o{ QUIZ_ATTEMPT : contains
    USER ||--o{ NOTIFICATION : receives
    USER ||--o| STUDENT_ANALYTICS : has
    USER ||--o| INSTRUCTOR_ANALYTICS : has
    COURSE ||--o{ FORUM_POST : contains
```

### Collections and relationships

- **User** stores account details, a Student or Instructor role, references to created courses and enrollment records referencing courses.
- **Course** references its instructor and embeds content items. Content can include quiz questions and assignment completion windows. The course also stores enrolled-student entries.
- **AssignmentSubmission** references a student and course and stores an embedded assignment ID, file URL, grade and feedback.
- **QuizAttempt** references a student and course and stores an embedded quiz ID, submitted answers and calculated score.
- **Notification** references the recipient User and stores message, category, read status and creation date.
- **StudentCourseAnalytics** stores per-user course progress, quiz results and assignment data.
- **InstructorAnalytics** stores instructor course and student performance data.
- **ForumPost** references a course and author, and embeds replies.
- **Otp** stores signup verification data. Password-reset OTP and expiry fields are stored on User.

The relationship diagram is conceptual: enrollment data appears on both User and Course records, and course content is embedded rather than stored in a separate collection.

## API overview

Route groups are mounted under `/api`.

| Route group | Responsibilities |
|---|---|
| `/auth` | Signup OTP, signup, login, password reset and profile statistics |
| `/courses` | Course discovery, details, enrollment, instructor courses, authoring, updates, deletion and course media uploads |
| `/assignments` | Assignment uploads, student submissions, instructor submission views and grading |
| `/quizzes` | Student quiz attempts, retrieval and clearing an attempt |
| `/forum` | Course forum and announcement operations |
| `/notifications` | List, mark read and delete the authenticated user's notifications |
| `/analytics` | Analytics endpoints |
| `/dashboard` | Instructor dashboard statistics and activity |
| `/student-dashboard` | Student dashboard statistics, activities and upcoming assignments |
| `/instructorAnalytics` | Instructor analytics endpoints |

Protected routes use Bearer JWT authentication. Access requirements vary by route and role.

## Technical highlights

- **Role-based access control:** Authentication middleware verifies JWTs and loads the user; role middleware restricts selected routes to Students or Instructors. Course ownership is checked for course updates/deletions and assignment grading.
- **OTP flows:** Signup and password reset send email OTPs with a 15-minute expiry. Passwords are hashed with bcrypt before storage.
- **Multi-step authoring:** A React flow collects course metadata and then course content. Video and thumbnail uploads report upload progress.
- **Quiz evaluation:** The quiz controller locates embedded quiz questions, evaluates submitted answers and calculates earned and maximum points.
- **Assignment workflow:** Student submissions are stored separately from course content. Instructors can grade submissions and leave feedback; related workflows also update analytics and create notifications.
- **Enrollment-based deadlines:** Assignment completion windows are calculated from the enrollment date and configured number of days.
- **Scheduled reminders:** A daily `node-cron` job checks upcoming assignment deadlines and emails students without a recorded submission.
- **Learning analytics:** Course progress and quiz/assignment activity are recorded for student and instructor reporting.

## Installation and setup

### Prerequisites

- Node.js and npm
- A MongoDB instance and connection URI
- Email-provider credentials to send OTP and reminder messages

The repository has separate frontend and backend package manifests and lockfiles. Install and run each application separately.

### 1. Configure and start the backend

```bash
cd backend
npm ci
```

Create `backend/.env` locally. Do not commit it.

```dotenv
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/evidwan
JWT_SECRET=replace-with-a-long-random-secret
CORS_ORIGIN=http://localhost:3000
BACKEND_URL=http://localhost:5000
EMAIL=your-email@example.com
EMAIL_PASSWORD=your-email-provider-app-password
```

These names match variables referenced in the backend. `EMAIL` and `EMAIL_PASSWORD` configure Nodemailer, currently set to Gmail service configuration. `PORT`, `CORS_ORIGIN` and `BACKEND_URL` have code defaults. `MONGO_URI` and `JWT_SECRET` should be provided. Use provider-approved email credentials; never commit real credentials.

Start the backend from the `backend` directory:

```bash
npm start
```

The backend package runs `nodemon server.js`. The server defaults to port `5000`.

### 2. Configure and start the frontend

In another terminal:

```bash
cd frontend
npm ci
npm start
```

The frontend uses Create React App and normally starts at `http://localhost:3000`.

Some frontend services read `REACT_APP_API_URL`, defaulting to `http://localhost:5000/api`. Authentication and course services currently use a hard-coded local API URL, so changing `REACT_APP_API_URL` does not reconfigure every service.

### 3. Run backend tests

```bash
cd backend
npm test
```

The backend package uses Jest. The checked-in suite covers selected authentication cases; it is not comprehensive integration coverage. The frontend test script exists, but the checked-in `App.test.jsx` is empty.

## Engineering considerations

The repository is an implementation snapshot, not evidence of production readiness. These areas need validation or further engineering:

- **Enrollment and assessment workflows:** Enrollment data is stored in both User and Course documents, and their schema/controller representations should be verified together. Quiz attempt uniqueness conflicts with comments suggesting multiple saved attempts. Validate these workflows end to end.
- **Analytics correctness and reliability:** Multiple workflows update nested analytics data. Add integration tests and verify analytics updates and reporting against persisted records.
- **Expanded automated integration testing:** Current tests cover selected authentication paths. Add tests for enrollment, role authorization, course ownership, submissions, grading, quiz attempts and course deletion.
- **Real-time notification delivery:** Notifications are database-backed and loaded through REST. Add a live update mechanism only if product requirements call for it.
- **Production-grade file storage and access control:** Uploads use local disk and static serving. Add strict type/content validation, authorization for file access, retention controls and durable storage before production use.
- **Centralized configuration and deployment:** Some frontend API services use environment configuration while others hard-code localhost. Centralize configuration and add verified deployment and operational configuration.

## Security and publication

- Keep `.env` files, JWT secrets, MongoDB credentials and email credentials out of Git.
- Review sensitive-value logging and test fixtures before distributing or deploying the code.
- Confirm permission to publish the source code and bundled assets. No license is included in this repository; do not assume the code or assets are available for reuse.
