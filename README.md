# PrepEdge | Interview Preparation Platform

## Overview
PrepEdge is a full-stack web application designed to help students prepare for technical interviews through structured question practice, timed sessions, and interview preparation workflows.

## Features
- User registration and authentication
- Interview question browsing and practice
- Timed interview preparation sessions
- Practice session tracking and review
- User dashboard and preparation workflow

## Technology Stack
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Authentication:** JWT and bcryptjs

## Project Structure
```
prepedge/
├── server.js               ← Entry point — serves API + frontend
├── .env.example            ← Environment variable template
├── package.json
│
├── public/                 ← Frontend (served as static files)
│   ├── index.html
│   ├── app.js
│   └── index.css
│
├── config/
│   └── db.js               ← MongoDB connection
│
├── models/
│   ├── User.js
│   ├── Question.js
│   └── Session.js
│
├── controllers/
│   ├── authController.js
│   ├── questionsController.js
│   └── sessionsController.js
│
├── routes/
│   ├── auth.js             ← /api/auth/*
│   ├── questions.js        ← /api/questions/*
│   └── sessions.js         ← /api/sessions/*
│
├── middleware/
│   └── auth.js             ← JWT verification
│
└── db/
    └── seed.js             ← Seeds question bank into MongoDB
```

## Getting Started
1. Clone the repository.
2. Install the required dependencies.
3. Configure the required environment variables.
4. Start the backend server using the project's configured start command.
5. Open the frontend in the appropriate local environment.

Refer to the project configuration and scripts for exact setup commands.

## Project Status
This project demonstrates full-stack web development, authentication, database integration, and interview preparation workflows.
