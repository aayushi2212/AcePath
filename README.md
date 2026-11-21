# AcePath — Smart Interview Preparation Platform

A comprehensive full-stack MERN web application designed to help users prepare for technical interviews through structured learning paths, spaced repetition, adaptive practice, and real-time progress tracking.

---

## 🎯 Key Features

### Core Learning Modules
- **📚 Interview Questions** - 100+ curated technical interview questions across 10 categories
- **🧠 DSA Problems** - 50+ Data Structure & Algorithm problems with dual C++/Java solutions and complexity analysis
- **🎯 MCQ Quiz System** - 50 multiple-choice questions across 10 categories with instant feedback and explanations
- **🔁 Spaced Repetition System (SRS)** - SuperMemo SM-2 algorithm-based intelligent flashcard scheduling
- **📊 Progress Dashboard & Analytics** - Real-time statistics with per-category and per-topic progress tracking

### Smart Learning Features
- **Intelligent Scheduling** - Auto-reschedule questions based on recall quality (0–5)
- **Performance Tracking** - Track seen, attempted, and solved counts across all modules
- **Quality-Based Intervals** - Optimal review intervals calculated via the SM-2 algorithm
- **Review History** - Detailed logs with quality ratings, easiness factor, and timestamps
- **Category & Topic Analytics** - Visual progress bars for each interview category, DSA topic, and MCQ category

### User Experience
- **Secure Authentication** - JWT-based authentication with `bcryptjs` password hashing and OTP password recovery
- **User Profiles** - Personal dashboards with learning statistics and topic breakdowns
- **Real-time Updates** - Live statistics and progress synchronization on dashboard focus and refresh

---

## 🛠️ Tech Stack

### Frontend
- React 18+ (`react-scripts`)
- React Router v6
- CSS3 & inline responsive layouts

### Backend
- Node.js & Express.js 5
- MongoDB & Mongoose
- JSON Web Tokens (`jsonwebtoken`) & `bcryptjs`
- Nodemailer (OTP email delivery)
- CORS & `dotenv`

### Algorithm
- SuperMemo SM-2 Spaced Repetition Algorithm

---

## 📁 Project Structure

```
AcePath/
│
├── backend/
│   ├── config/
│   │   └── db.js                   # MongoDB connection & local fallback
│   ├── data/
│   │   ├── dsaData.js              # 50+ DSA problems dataset
│   │   ├── mcqData.js              # 50+ MCQ questions dataset
│   │   └── questionsData.js        # 100+ interview questions dataset
│   ├── middleware/
│   │   └── authMiddleware.js       # JWT authentication middleware
│   ├── models/
│   │   ├── DSAQuestion.js          # DSA problem schema
│   │   ├── InterviewQuestion.js    # Interview question schema
│   │   ├── MCQQuestion.js          # MCQ question schema
│   │   ├── OtpToken.js             # Expiring OTP token schema
│   │   ├── SRSCard.js              # Spaced Repetition card schema
│   │   └── User.js                 # User & progress tracking schema
│   ├── routes/
│   │   ├── authRoutes.js           # Register, login, OTP password reset
│   │   ├── dsaRoutes.js            # DSA problems & seen/solved tracking
│   │   ├── mcqRoutes.js            # MCQ quiz & answer submission
│   │   ├── profileRoutes.js        # User profile & analytics aggregation
│   │   ├── questionRoutes.js       # Interview questions & seen tracking
│   │   └── srs.js                  # Spaced Repetition System endpoints
│   ├── utils/
│   │   ├── mailer.js               # Nodemailer SMTP OTP email service
│   │   └── srsAlgorithm.js         # SuperMemo SM-2 implementation
│   ├── seedDSA.js                  # DSA database seeder
│   ├── seedMCQ.js                  # MCQ database seeder
│   ├── seedQuestions.js            # Interview questions database seeder
│   ├── server.js                   # Express server entry point
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── public/
│   │   ├── index.html
│   │   ├── manifest.json
│   │   └── robots.txt
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx          # Global navigation bar
│   │   │   └── SRS/
│   │   │       ├── SRSPractice.jsx # SM-2 flashcard review session
│   │   │       ├── SRSStats.jsx    # SRS retention & card statistics
│   │   │       └── SRSPractice.css
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx       # Progress dashboard & module shortcuts
│   │   │   ├── DSA.jsx             # DSA problem hub
│   │   │   ├── ForgotPassword.jsx  # 3-step OTP password recovery
│   │   │   ├── Login.jsx           # User login
│   │   │   ├── Profile.jsx         # Profile & category/topic analytics
│   │   │   ├── Questions.jsx       # Technical interview questions
│   │   │   ├── QuizPage.jsx        # Interactive MCQ quiz
│   │   │   ├── Register.jsx        # User registration
│   │   │   └── styles/QuizPage.css
│   │   ├── App.jsx                 # Client-side routing
│   │   ├── config.js               # API base URL configuration
│   │   ├── index.css
│   │   └── index.js
│   ├── .env.example
│   └── package.json
│
├── .gitignore
├── package.json                    # Root convenience scripts
└── README.md
```

---

## 🚀 Getting Started (Run Locally)

### 📋 Prerequisites
- **Node.js** (v16.x or higher) & **npm**
- **MongoDB** (local MongoDB Community Server or MongoDB Atlas)

### 📥 1. Clone the Repository

```bash
git clone https://github.com/aayushi2212/AcePath.git
cd AcePath
```

### ⚙️ 2. Backend Setup

1. Navigate to `backend/` and install dependencies:
   ```bash
   cd backend
   npm install
   ```

2. Create `backend/.env` from `backend/.env.example`:
   ```env
   MONGO_URI=mongodb://127.0.0.1:27017/InterviewDB
   JWT_SECRET=your_strong_random_secret_here
   PORT=5000
   MAIL_USER=your_gmail_address@gmail.com
   MAIL_PASS=your_gmail_app_password
   ```

3. Seed the database:
   ```bash
   npm run seed:questions
   npm run seed:mcq
   npm run seed:dsa
   ```

4. Start the backend server:
   ```bash
   npm run dev
   ```
   The API starts on `http://localhost:5000`.

### 💻 3. Frontend Setup

1. Navigate to `frontend/` and install dependencies:
   ```bash
   cd frontend
   npm install
   ```

2. Optionally configure `frontend/.env` (defaults to `http://localhost:5000`):
   ```env
   REACT_APP_API_URL=http://localhost:5000
   ```

3. Start the frontend development server:
   ```bash
   npm start
   ```
   The app opens at `http://localhost:3000`.

---

## 👥 Contributors

- **Aayushi Shah** — MCQ Quiz System, Spaced Repetition System (SM-2), & Core Setup
- **Kalagi Pandya** — Progress Dashboard, Profile Analytics API, Global Navigation & Server Integration
- **Khushi Odedara** — Authentication, JWT Security, OTP Password Reset & User Profile
- **Nishit Gal** — Technical Interview Questions & DSA Problem Hub
