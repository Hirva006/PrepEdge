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
PrepEdge/
├── index.html                    # Main user interface
├── index.css                     # Application styles
├── app.js                        # Frontend logic
├── README.md                     # Project documentation
└── backend/                      # Server and API directory
    ├── server.js                 # Server entry point
    ├── app.js                    # Express app configuration
    ├── package.json              # Dependencies and scripts
    ├── package-lock.json         # Dependency lockfile
    ├── .env.example              # Environment variable template
    ├── .gitignore                # Git ignore rules
    ├── README.md                 # Backend documentation
    ├── config/
    │   └── db.js                 # MongoDB connection
    ├── controllers/
    │   ├── authController.js     # Authentication handlers
    │   ├── questionsController.js # Question bank handlers
    │   └── sessionsController.js  # Practice session handlers
    ├── db/
    │   └── seed.js               # Seeds question bank into MongoDB
    ├── middleware/
    │   └── auth.js               # JWT verification
    ├── models/
    │   ├── Question.js           # Question schema
    │   ├── Session.js            # Session schema
    │   └── User.js               # User schema
    └── routes/                   # API endpoints (/api/auth, /api/questions, /api/sessions)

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
