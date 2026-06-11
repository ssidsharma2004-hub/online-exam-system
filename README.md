# Online Examination System
### AICTE Task 4

A complete web-based Online Examination System built with Node.js, Express, and MongoDB.

---

## Features
- ✅ Login & Authentication (JWT)
- ✅ Update Profile & Password
- ✅ MCQ Exam Interface with Answer Selection
- ✅ Countdown Timer with Auto-Submit
- ✅ Closing Session & Logout
- ✅ Admin Panel (Add Questions, Create Exams, View Results)

---

## Tech Stack
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Mongoose)
- **Auth:** JWT (jsonwebtoken) + bcryptjs
- **File Upload:** Multer
- **Frontend:** HTML, CSS, Vanilla JavaScript

---

## Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Edit the `.env` file and fill in your details:
```
MONGO_URI=mongodb+srv://yourUsername:yourPassword@cluster0.xxxxx.mongodb.net/onlineExam
JWT_SECRET=yourSecretKeyHere
PORT=3000
```

> **Get MongoDB URI:** Create a free cluster at [mongodb.com/cloud/atlas](https://cloud.mongodb.com)

### 3. Start the Server
```bash
# Development (auto-restart)
npm run dev

# Production
npm start
```

### 4. Open in Browser
```
http://localhost:3000
```

---

## First-Time Setup (Using Postman or Thunder Client)

### Register Admin User
```
POST http://localhost:3000/api/auth/register
{
  "name": "Admin",
  "email": "admin@test.com",
  "password": "Admin@1234",
  "role": "admin"
}
```

### Register Student
```
POST http://localhost:3000/api/auth/register
{
  "name": "Student Name",
  "email": "student@test.com",
  "password": "Student@1234",
  "role": "student"
}
```

---

## Folder Structure
```
online-exam-system/
├── server.js
├── .env
├── config/db.js
├── models/          (User, Question, Exam, Result)
├── routes/          (auth, profile, exam, admin)
├── controllers/     (auth, profile, exam, admin)
├── middleware/      (authMiddleware)
├── public/          (HTML pages + CSS)
└── uploads/         (profile pictures)
```

---

## Deployment (Free)
- **Backend:** [Render.com](https://render.com)
- **Database:** [MongoDB Atlas](https://cloud.mongodb.com)

---

*Built for AICTE Task 4 - Online Examination System*
