# Smart Interview Preparation Platform

A comprehensive web application designed to help users prepare for technical interviews through structured learning paths, spaced repetition, adaptive practice, and real-time progress tracking.

---

## 🎯 Key Features

### Core Learning Modules
- **📚 Interview Questions** - 100+ curated technical interview questions across multiple categories
- **🔢 DSA Problems** - 50+ Data Structure & Algorithm problems with dual C++/Java solutions
- **📝 MCQ Quiz System** - 50 multiple-choice questions across 10 categories with instant feedback
- **🎯 Spaced Repetition System (SRS)** - SM-2 algorithm-based intelligent question scheduling
- **📊 Progress Dashboard** - Real-time statistics with per-category and per-topic analytics

### Smart Learning Features
- **Intelligent Scheduling** - Auto-reschedule questions based on performance
- **Performance Tracking** - Track success rates, attempt history, and improvement
- **Quality-Based Intervals** - Questions return at optimal times using SM-2 algorithm
- **Review History** - Detailed logs with quality ratings and timestamps
- **Category Analytics** - Visual progress bars for each topic

### User Experience
- **Secure Authentication** - JWT-based user authentication with bcryptjs hashing
- **User Profiles** - Personal dashboards with learning statistics
- **Responsive Design** - Desktop, tablet, and mobile optimization
- **Real-time Updates** - Live statistics and progress synchronization

---

## 🛠️ Tech Stack

### Frontend
- React 18+ - UI library
- React Router - Client-side routing
- Axios - HTTP client
- CSS3 - Responsive styling

### Backend
- Node.js - JavaScript runtime
- Express.js - Web framework
- MongoDB - NoSQL database
- Mongoose - MongoDB object modeling
- JWT - JSON Web Tokens for authentication
- bcryptjs - Password encryption
- CORS - Cross-origin requests

### Algorithm
- SuperMemo SM-2 - Spaced Repetition algorithm

---

## 📁 Project Structure

```
Smart_Interview_Preparation_Platform/
│
├── backend/
│   ├── models/
│   │   ├── User.js                 # User data with SRS stats
│   │   ├── InterviewQuestion.js    # Interview questions
│   │   ├── DSAQuestion.js          # DSA problems
│   │   ├── MCQQuestion.js          # MCQ questions
│   │   └── SRSCard.js              # Spaced Repetition cards
│   │
│   ├── routes/
│   │   ├── authRoutes.js           # Authentication endpoints
│   │   ├── questionRoutes.js       # Interview questions API
│   │   ├── dsaRoutes.js            # DSA problems API
│   │   ├── mcqRoutes.js            # MCQ quiz API
│   │   ├── profileRoutes.js        # User profile API
│   │   └── srs.js                  # Spaced Repetition System API
│   │
│   ├── middleware/
│   │   └── authMiddleware.js       # JWT authentication
│   │
│   ├── utils/
│   │   └── srsAlgorithm.js         # SM-2 algorithm implementation
│   │
│   ├── config/
│   │   └── db.js                   # MongoDB connection
│   │
│   ├── data/
│   │   ├── questionsData.js        # Interview questions data
│   │   ├── dsaData.js              # DSA problems data
│   │   └── mcqData.js              # MCQ questions data
│   │
│   ├── server.js                   # Express server entry point
│   ├── .env                        # Environment variables
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Auth/
│   │   │   │   ├── Login.jsx
│   │   │   │   ├── Register.jsx
│   │   │   │   └── ForgotPassword.jsx
│   │   │   │
│   │   │   ├── Dashboard/
│   │   │   │   └── Dashboard.jsx
│   │   │   │
│   │   │   ├── Questions/
│   │   │   │   └── Questions.jsx
│   │   │   │
│   │   │   ├── MCQ/
│   │   │   │   └── QuizPage.jsx
│   │   │   │
│   │   │   ├── Profile/
│   │   │   │   └── Profile.jsx
│   │   │   │
│   │   │   └── SRS/                # NEW - Spaced Repetition
│   │   │       ├── SRSPractice.jsx
│   │   │       ├── SRSStats.jsx
│   │   │       └── SRSPractice.css
│   │   │
│   │   ├── pages/
│   │   ├── styles/
│   │   ├── App.jsx
│   │   ├── index.js
│   │   └── index.css
│   │
│   ├── public/
│   └── package.json
│
└── README.md
```

---

## 🚀 Getting Started (Run Locally)

Follow these instructions to clone, set up, and run the project entirely on your local machine.

### 📋 Prerequisites

Make sure you have the following installed on your machine:
- **Node.js** (v16.x or higher) & **npm** (v8.x or higher) — [Download Node.js](https://nodejs.org/)
- **MongoDB** (running locally via MongoDB Community Server / Compass, or a cloud connection via MongoDB Atlas) — [Download MongoDB](https://www.mongodb.com/try/download/community)
- **Git** — [Download Git](https://git-scm.com/)

---

### 📥 1. Clone the Repository

```bash
git clone <repository-url>
cd Smart_Interview_Preparation_Platform
```

---

### ⚙️ 2. Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```

2. **Install backend dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create a `.env` file in the `backend/` folder (or copy from `.env.example`):
   ```bash
   cp .env.example .env
   ```
   Ensure the following environment variables are defined in `backend/.env`:
   ```env
   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/InterviewDB
   JWT_SECRET=your_jwt_secret_key_here
   ```
   > **Note:** If you are using MongoDB Atlas instead of a local MongoDB instance, replace `MONGO_URI` with your Atlas connection string:
   > ```env
   > MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/InterviewDB?retryWrites=true&w=majority
   > ```

4. **Seed the Database:**
   Populate MongoDB with curated interview questions, DSA problems, and MCQ quiz questions:
   ```bash
   npm run seed:questions
   npm run seed:mcq
   npm run seed:dsa
   ```

5. **Start the Backend Server:**
   - **Development mode** (with auto-reload):
     ```bash
     npm run dev
     ```
   - **Standard mode:**
     ```bash
     npm start
     ```
   The backend API will start on **`http://localhost:5000`**. You should see:
   ```
   MongoDB Connected: 127.0.0.1
   Server running on port 5000
   ```

---

### 💻 3. Frontend Setup

1. **Open a new terminal window** and navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. **Install frontend dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables (Optional):**
   Create a `.env` file inside the `frontend/` directory if you wish to explicitly set the backend API URL (defaults to `http://localhost:5000` automatically):
   ```env
   REACT_APP_API_URL=http://localhost:5000
   ```

4. **Start the Frontend Development Server:**
   ```bash
   npm start
   ```
   The frontend will automatically compile and launch in your default browser at **`http://localhost:3000`**.

---

### ⚡ Quick Start from Root (Alternative)

If you prefer running commands from the root project folder:

1. **Install all dependencies:**
   ```bash
   npm install --prefix backend
   npm install --prefix frontend
   ```
2. **Seed the backend data:**
   ```bash
   npm run seed:questions --prefix backend
   npm run seed:mcq --prefix backend
   npm run seed:dsa --prefix backend
   ```
3. **Start the backend server:**
   ```bash
   npm run backend:dev
   ```
4. **Start the frontend (in a separate terminal):**
   ```bash
   npm start
   ```

---

### 🎯 How to Use the Application Locally

1. Open [http://localhost:3000](http://localhost:3000) in your browser.
2. Navigate to **Sign Up** (`/register`) to create a new local account.
3. Once registered, log in to access:
   - **Dashboard** (`/dashboard`): Overall stats, metrics, and navigation shortcuts.
   - **Questions** (`/questions`): Categorized interview questions with answers.
   - **DSA Problems** (`/dsa`): Data Structure & Algorithm problems with C++ and Java code solutions.
   - **MCQ Quiz** (`/quiz`): Timed multiple-choice quizzes with instant feedback and score tracking.
   - **SRS Practice** (`/srs-practice`): Spaced Repetition flashcards with SuperMemo SM-2 quality rating (0–5).
   - **SRS Stats** (`/srs-stats`): Card retention breakdown and review progress.
   - **Profile** (`/profile`): User account details and topic-wise visual progress bars.

---

### 🛠️ Common Troubleshooting

- **MongoDB connection failure (`DB Connection Error`)**:
  - Verify your local MongoDB service is running (`mongod` or check MongoDB Compass).
  - If using MongoDB Atlas, check your network whitelist (IP access) in MongoDB Atlas dashboard.
- **Empty questions / DSA / MCQ pages**:
  - Ensure you ran the database seeding scripts in the `backend/` folder (`npm run seed:questions`, `npm run seed:mcq`, `npm run seed:dsa`).
- **Port 5000 or 3000 already in use**:
  - Close any existing processes using those ports or specify a different `PORT` in `backend/.env`.

---

## 👤 Author

**Aayushi**  

---

## 🙏 Acknowledgments

- SuperMemo SM-2 Algorithm creators
- MongoDB and Express.js communities
- React documentation
- All open-source contributors

---

## 📞 Support & Issues

- 🐛 Found a bug? Open an issue on GitHub
- 💬 Have a feature request? Start a discussion
- 📧 Need help? Email for support

---

## 📚 Additional Resources

- [React Documentation](https://react.dev)
- [Express.js Guide](https://expressjs.com)
- [MongoDB Documentation](https://docs.mongodb.com)
- [JWT.io](https://jwt.io)
- [SuperMemo Learning](https://supermemopedia.com/wiki/SuperMemo_SM-2_Algorithm)

---

**Built with ❤️ for smarter interview preparation**

Last Updated: July 2026  
Version: 1.1.0 (SRS Edition)
