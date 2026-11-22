<div align="center">

# AcePath — Smart Interview Preparation Platform

**A MERN stack web application built for technical interview preparation, combining 100 curated interview questions, 100 DSA problems, 50 MCQ quizzes, SuperMemo SM-2 spaced repetition flashcards, and real-time progress analytics.**

![MERN Stack](https://img.shields.io/badge/Stack-MERN-0ea5e9?style=flat-square)
![React](https://img.shields.io/badge/Frontend-React%2018-61dafb?style=flat-square)
![Express](https://img.shields.io/badge/Backend-Express%205-1e293b?style=flat-square)
![MongoDB](https://img.shields.io/badge/Database-MongoDB%20%2B%20Mongoose-16a34a?style=flat-square)
![SM-2](https://img.shields.io/badge/Algorithm-SuperMemo%20SM--2-8b5cf6?style=flat-square)

</div>

- **GitHub Repository:** https://github.com/aayushi2212/AcePath
- **Live Frontend URL:** https://ace-path-34lwcbjdl-aayu8.vercel.app/login *(Preview URL currently has Vercel Deployment Protection enabled)*
- **Deployed Backend API (Render):** https://smart-interview-preparation-platform-zrcx.onrender.com

---

## 1. Project Description & Features

**AcePath** is built on the **MERN stack (MongoDB, Express.js, React, Node.js)** to bring structured interview preparation into one connected workspace. Every user action—reading interview questions, solving DSA problems, answering MCQs, or reviewing flashcards—persists to MongoDB and aggregates into live dashboard and profile analytics.

### Core Modules & Capabilities

| Module | What It Provides |
| :--- | :--- |
| **Authentication & Security** | JWT-based registration and login (`bcryptjs` password hashing, 7-day tokens), protected API routes via `authMiddleware`, and a 3-step OTP password recovery flow using `crypto.randomInt`, expiring `OtpToken` records (10-minute TTL), and Google Gmail OAuth2 REST API (with Nodemailer SMTP fallback). |
| **Progress Dashboard** | Live summary cards for **Questions Seen**, **DSA Seen**, **DSA Solved**, **MCQ Solved**, and **SRS Cards**, automatic refresh on window focus, manual refresh, and quick-launch module cards. |
| **Profile & Topic Analytics** | Visual dual-layer progress bars (`ProgressBar`) tracking seen/attempted vs. solved counts across all Interview Question categories, DSA topics, and MCQ categories, plus overall progress totals. |
| **Interview Questions Hub** | **100 curated questions** across 10 categories (`JavaScript`, `React`, `Node.js`, `CSS`, `HTML`, `Data Structures`, `Algorithms`, `System Design`, `Behavioral`, `Database`) with difficulty filtering, search, random question fetch, answer toggle, and automatic SRS card creation. |
| **DSA Problem Hub** | **100 curated DSA problems** across 19 dataset topics (`20` schema topic enums) with problem statements, algorithmic approaches, time/space complexities, solutions, search/filtering, and seen/solved toggles. |
| **MCQ Quiz System** | **50 multiple-choice questions** across 10 categories (`Arrays`, `Strings`, `Trees`, `Graphs`, `Dynamic Programming`, `Sorting & Searching`, `Linked Lists`, `Stacks & Queues`, `Hashing`, `System Design`) with category/difficulty filters, instant evaluation, and explanations. |
| **Spaced Repetition System (SRS)** | SuperMemo **SM-2 algorithm** (`calculateNextReview`) that adjusts easiness factor (`>= 1.3`) and review intervals (`1` day, `3` days, `interval * EF`) from `0`–`5` recall quality ratings, paired with due-card practice and retention stats views. |

---

## 2. Technology Stack

- **Frontend:** React `18.2.0` (`react-scripts`), React Router DOM `6.20.0` (`BrowserRouter`, `Routes`, `Route`, `Navigate`, `Link`, `useNavigate`), React Hooks (`useState`, `useEffect`, `useCallback`), Fetch API (`fetch()`), CSS3 & responsive flex/grid layouts
- **Backend:** Node.js, Express.js `5.2.1`, Mongoose `7.8.7`, `jsonwebtoken`, `bcryptjs`, `cors`, `dotenv`, `nodemailer`
- **Database:** MongoDB (`InterviewDB`)
- **External API Integration:** Google OAuth2 & Gmail REST API (`https://oauth2.googleapis.com/token`, `https://gmail.googleapis.com/gmail/v1/users/me/messages/send`) for OTP email delivery

---

## 3. Application Architecture

```text
React 18 Frontend (http://localhost:3000 / Vercel)
  |-- React Router v6 + fetch() + Bearer JWT in localStorage
  v
Express.js 5 REST API (http://localhost:5000 / Render)
  |-- cors(), express.json(), authMiddleware (JWT), optional getUser middleware
  |-- /api/auth | /api/profile | /api/questions | /api/dsa | /api/mcq | /api/srs
  |-- /api/auth/forgot-password --> Google Gmail OAuth2 API (or Nodemailer SMTP fallback)
  v
MongoDB + Mongoose ODM (InterviewDB)
  |-- User, InterviewQuestion, DSAQuestion, MCQQuestion, SRSCard, OtpToken
```

---

## 4. Folder Structure

```text
AcePath/
├── backend/
│   ├── config/
│   │   └── db.js                   # MongoDB connection with local fallback
│   ├── data/
│   │   ├── dsaData.js              # 100 curated DSA problems dataset
│   │   ├── mcqData.js              # 50 curated MCQ questions dataset
│   │   └── questionsData.js        # 100 curated interview questions dataset
│   ├── middleware/
│   │   └── authMiddleware.js       # JWT Bearer token verification middleware
│   ├── models/
│   │   ├── DSAQuestion.js          # DSA problem Mongoose schema
│   │   ├── InterviewQuestion.js    # Interview question Mongoose schema
│   │   ├── MCQQuestion.js          # MCQ question Mongoose schema
│   │   ├── OtpToken.js             # Expiring 10-minute OTP token schema
│   │   ├── SRSCard.js              # SM-2 flashcard & review history schema
│   │   └── User.js                 # User credentials & progress tracking schema
│   ├── routes/
│   │   ├── authRoutes.js           # /api/auth (register, login, OTP reset)
│   │   ├── dsaRoutes.js            # /api/dsa (list, filter, seen/solved)
│   │   ├── mcqRoutes.js            # /api/mcq (filter, categories, submit)
│   │   ├── profileRoutes.js        # /api/profile (aggregated user analytics)
│   │   ├── questionRoutes.js       # /api/questions (list, random, seen)
│   │   └── srs.js                  # /api/srs (SM-2 cards, reviews, stats)
│   ├── utils/
│   │   ├── mailer.js               # Gmail OAuth2 & Nodemailer SMTP helper
│   │   └── srsAlgorithm.js         # SuperMemo SM-2 calculation logic
│   ├── seedDSA.js                  # Seed script for DSAQuestion collection
│   ├── seedMCQ.js                  # Seed script for MCQQuestion collection
│   ├── seedQuestions.js            # Seed script for InterviewQuestion collection
│   ├── server.js                   # Express app setup, middleware & route mounts
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── public/
│   │   ├── index.html
│   │   ├── manifest.json
│   │   ├── robots.txt
│   │   ├── favicon.ico
│   │   ├── logo192.png
│   │   └── logo512.png
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx          # Global navigation bar & logout handler
│   │   │   └── SRS/
│   │   │       ├── SRSPractice.jsx # SM-2 flashcard review session UI
│   │   │       ├── SRSStats.jsx    # SRS deck & retention statistics UI
│   │   │       └── SRSPractice.css
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx       # Overview stats cards & module links
│   │   │   ├── DSA.jsx             # DSA practice hub & solution viewer
│   │   │   ├── ForgotPassword.jsx  # 3-step email OTP password reset flow
│   │   │   ├── Login.jsx           # User login form
│   │   │   ├── Profile.jsx         # Profile details & category/topic analytics
│   │   │   ├── Questions.jsx       # Interview questions browser & tracker
│   │   │   ├── QuizPage.jsx        # Interactive MCQ quiz runner
│   │   │   ├── Register.jsx        # User registration form
│   │   │   └── styles/
│   │   │       └── QuizPage.css
│   │   ├── App.jsx                 # React Router route configuration
│   │   ├── config.js               # Backend API base URL configuration
│   │   ├── index.css               # Global styles & page title styling
│   │   └── index.js                # React root entry point
│   ├── .env.example
│   └── package.json
│
├── .gitignore
├── package.json                    # Root convenience scripts
├── package-lock.json
└── README.md
```

---

## 5. Environment-Variable Requirements

### Backend (`backend/.env`) — see `backend/.env.example`

| Variable | Required | Description |
| :--- | :---: | :--- |
| `MONGO_URI` | Yes | MongoDB connection string (falls back to `mongodb://127.0.0.1:27017/InterviewDB` if unset) |
| `JWT_SECRET` | Yes | Secret key used to sign and verify 7-day JWT authentication tokens |
| `PORT` | No | Express server port (defaults to `5000`) |
| `GMAIL_USER` | Option 1 (Render) | Sender Gmail address for OAuth2 Gmail API emails |
| `GMAIL_CLIENT_ID` | Option 1 (Render) | Google OAuth2 Client ID for Gmail API (`mailer.js`) |
| `GMAIL_CLIENT_SECRET` | Option 1 (Render) | Google OAuth2 Client Secret |
| `GMAIL_REFRESH_TOKEN` | Option 1 (Render) | Google OAuth2 Refresh Token |
| `MAIL_USER` | Option 2 (Local) | Gmail address for local Nodemailer SMTP fallback |
| `MAIL_PASS` | Option 2 (Local) | Gmail App Password for local Nodemailer SMTP fallback |

### Frontend (`frontend/.env`) — see `frontend/.env.example`

| Variable | Required | Description |
| :--- | :---: | :--- |
| `REACT_APP_API_URL` | No | Backend API base URL (defaults to `http://localhost:5000` in `frontend/src/config.js`) |

---

## 6. Installation & Execution Instructions

### Prerequisites
- **Node.js** (v16+ recommended) and **npm**
- **MongoDB** (local MongoDB Community Server running on `127.0.0.1:27017` or MongoDB Atlas)

### 1. Clone the Repository
```bash
git clone https://github.com/aayushi2212/AcePath.git
cd AcePath
```

### 2. Backend Setup & Database Seeding
```bash
cd backend
npm install
```
Create `backend/.env` from `backend/.env.example`, then seed MongoDB:
```bash
npm run seed:questions
npm run seed:mcq
npm run seed:dsa
```
Start the backend server:
```bash
npm start      # runs: node server.js
npm run dev    # runs: node --watch server.js
```
Expected output:
```text
Server running on port 5000
MongoDB Connected: 127.0.0.1
```

### 3. Frontend Setup & Launch
Open a second terminal:
```bash
cd frontend
npm install
npm start      # runs: react-scripts start on http://localhost:3000
```
To build for production:
```bash
npm run build  # runs: react-scripts build
```

Root convenience scripts (`package.json`): `npm start` / `npm run frontend`, `npm run backend`, `npm run backend:dev`.

---

## 7. REST API Endpoints Reference

Protected routes expect an `Authorization: Bearer <token>` header.

### Health Check
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/` | No | Returns `"API Running..."` (`200`) |

### Authentication (`/api/auth`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/auth/register` | No | Register user (`name`, `email`, `password`), hash with `bcryptjs`, return JWT (`201` / `400`) |
| `POST` | `/api/auth/login` | No | Validate credentials, return JWT & user object (`200` / `401`) |
| `POST` | `/api/auth/forgot-password` | No | Generate 6-digit OTP (`10` min TTL) & email via Gmail API / SMTP (`200` / `404`) |
| `POST` | `/api/auth/verify-otp` | No | Verify email + 6-digit OTP (`200` / `400`) |
| `POST` | `/api/auth/reset-password` | No | Verify OTP, hash `newPassword`, update user, and clear OTP (`200` / `400`) |

### Profile & Progress Analytics (`/api/profile`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/profile` | JWT | Return user info (`srsStats` included) plus aggregated `questions`, `dsa`, and `mcq` counts with `categoryStats` / `topicStats` |

### Interview Questions (`/api/questions`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/questions` | Optional | List questions; supports `?category`, `?difficulty`, and `?tags` (comma-separated) |
| `GET` | `/api/questions/random` | Optional | Return one random question (`?category`, `?difficulty`) |
| `GET` | `/api/questions/:id` | Optional | Fetch single question by `questionNumber` (`200` / `404`) |
| `POST` | `/api/questions/seen/:questionNumber` | JWT | Mark question as seen (`$addToSet` on `seenQuestions`) |

### DSA Problems (`/api/dsa`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/dsa` | Optional | List DSA problems; supports `?topic` and `?difficulty` |
| `GET` | `/api/dsa/:id` | Optional | Fetch single DSA problem by `dsaNumber` (`200` / `404`) |
| `POST` | `/api/dsa/seen/:dsaNumber` | JWT | Mark DSA problem as seen (`$addToSet` on `seenDSA`) |
| `POST` | `/api/dsa/solved/:dsaNumber` | JWT | Mark DSA problem as solved and seen (`$addToSet` on `solvedDSA`, `seenDSA`) |
| `DELETE` | `/api/dsa/solved/:dsaNumber` | JWT | Unmark DSA problem as solved (`$pull` from `solvedDSA`) |

### MCQ Quiz (`/api/mcq`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/mcq/all` | No | Return all 50 MCQ questions |
| `GET` | `/api/mcq/meta/categories` | No | Return distinct MCQ categories with question counts |
| `GET` | `/api/mcq/category/:category` | No | Filter MCQ questions by `:category` |
| `GET` | `/api/mcq/difficulty/:difficulty` | No | Filter MCQ questions by `:difficulty` |
| `POST` | `/api/mcq/submit-answer/:questionId` | JWT | Evaluate `selectedAnswerIndex`, update `mcqAttempted`/`mcqSolved`, and return explanation |

### Spaced Repetition System (`/api/srs`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/srs/create-card` | JWT | Create an SRS card for `questionId` and increment user's `srsStats` |
| `POST` | `/api/srs/submit-review` | JWT | Submit SM-2 `quality` (`0`–`5`) for `cardId` and reschedule `nextReviewDate` |
| `POST` | `/api/srs/review/:cardId` | JWT | Compatibility endpoint to submit SM-2 review by `:cardId` |
| `GET` | `/api/srs/due-cards` | JWT | Return up to 50 due non-suspended cards (`nextReviewDate <= now`) and status counts |
| `GET` | `/api/srs/cards-by-status` | JWT | Count user's `new`, `learning`, and `review` cards |
| `GET` | `/api/srs/stats` | JWT | Return overall SRS deck stats (`totalCards`, `totalReviews`, `averageEasinessFactor`, etc.) |
| `GET` | `/api/srs/stats/:cardId` | JWT | Return review history and success rate for a single card |
| `POST` | `/api/srs/toggle-suspend/:cardId` | JWT | Toggle `suspended` state on an SRS card |

---

## 8. Team Contributors

| Team Member | Module & Responsibilities |
| :--- | :--- |
| **Aayushi Shah** | MCQ Quiz System, SuperMemo SM-2 Spaced Repetition System, Gmail OAuth2 mailer, & Shared Setup |
| **Kalagi Pandya** | Progress Dashboard, Profile Analytics API, Global Navigation, Server Integration & Documentation |
| **Khushi Odedara** | Authentication (JWT, bcryptjs, OTP Recovery) & User Profile Info |
| **Nishit Gal** | Technical Interview Questions & DSA Problem Hub |
