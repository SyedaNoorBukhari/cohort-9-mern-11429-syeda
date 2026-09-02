# cohort-9-mern-11429-syeda
Cohort 9 — MERN (NodeJS+ReactJS) assignment for Syeda Noor Ul Ain Bukhari
# Cohort 9 MERN Project — Notes Management System

A full-stack **MERN (MongoDB, Express.js, React.js, Node.js)** Notes Management System developed as part of the **10Pearls Shine Internship Program — Cohort 9**.

The project includes user authentication, protected routes, Notes CRUD operations, structured backend APIs, frontend UI, logging, error handling, rate limiting, unit testing, and SonarQube code-quality analysis.

---

## 📌 Table of Contents

* [Project Overview](#-project-overview)
* [Features](#-features)
* [Technology Stack](#-technology-stack)
* [Project Structure](#-project-structure)
* [Prerequisites](#-prerequisites)
* [Installation](#-installation)
* [Backend Setup](#-backend-setup)
* [Frontend Setup](#-frontend-setup)
* [Environment Variables](#-environment-variables)
* [Running the Application](#-running-the-application)
* [Authentication](#-authentication)
* [Notes CRUD Operations](#-notes-crud-operations)
* [API Endpoints](#-api-endpoints)
* [Testing](#-testing)
* [Code Quality with SonarQube](#-code-quality-with-sonarqube)
* [Git and Branching Workflow](#-git-and-branching-workflow)
* [Pull Request Workflow](#-pull-request-workflow)
* [Troubleshooting](#-troubleshooting)
* [Future Improvements](#-future-improvements)
* [Author](#-author)

---

# 📖 Project Overview

This project is a web-based Notes Management System where users can:

* Create an account
* Log in securely
* Access protected pages
* Create notes
* View notes
* Update notes
* Delete notes
* Log out of their account

The project follows a separated frontend/backend architecture:

```text
React Frontend
      ↓
REST API
      ↓
Express + Node.js Backend
      ↓
MongoDB Database
```

The project also incorporates software engineering practices including:

* RESTful API design
* Authentication and authorization
* Password hashing
* JWT-based authentication
* Input validation
* Centralized error handling
* Logging
* Rate limiting
* Unit testing
* Git branching
* Pull requests
* Code review
* SonarQube code-quality analysis

---

# ✨ Features

## 🔐 Authentication

* User registration
* User login
* Password hashing using bcrypt
* JWT authentication
* Protected routes
* Token-based session handling
* Logout functionality

## 📝 Notes Management

Users can:

* Create notes
* View notes
* Update notes
* Delete notes
* Manage their notes through the dashboard

## 🛡️ Backend Security

* Password hashing
* JWT authentication
* Protected API endpoints
* Request rate limiting
* Environment variables for sensitive configuration
* Input validation
* Centralized error handling

## 📊 Code Quality

The project includes:

* Frontend unit tests
* Backend unit tests
* Jest testing
* Mocha/Chai/Sinon testing
* SonarQube configuration
* SonarQube analysis workflow

---

# 🛠️ Technology Stack

## Frontend

* React.js
* Vite
* JavaScript
* CSS
* React Quill
* Jest
* Testing Library

## Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT
* bcryptjs
* CORS
* Pino
* Pino HTTP
* Mocha
* Chai
* Sinon

## Development Tools

* Git
* GitHub
* Visual Studio Code
* Docker
* SonarQube
* GitHub Actions

---

# 📁 Project Structure

```text
cohort-9-mern-11429-syeda/
│
├── .coderabbit.yaml
├── .github/
│   └── workflows/
│       └── sonar.yml
│
├── backend/
│   ├── .env.example
│   ├── .gitignore
│   ├── package.json
│   ├── package-lock.json
│   ├── server.js
│   │
│   ├── src/
│   │   ├── app.js
│   │   │
│   │   ├── config/
│   │   │   ├── db.js
│   │   │   └── logger.js
│   │   │
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   └── noteController.js
│   │   │
│   │   ├── middleware/
│   │   │   ├── authMiddleware.js
│   │   │   └── errorMiddleware.js
│   │   │
│   │   ├── models/
│   │   │   ├── Note.js
│   │   │   └── User.js
│   │   │
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   └── noteRoutes.js
│   │   │
│   │   ├── services/
│   │   │   └── authService.js
│   │   │
│   │   └── utils/
│   │       └── generateToken.js
│   │
│   └── test/
│       ├── authController.test.js
│       ├── authMiddleware.test.js
│       ├── errorMiddleware.test.js
│       └── noteController.test.js
│
├── frontend/
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   ├── jest.config.cjs
│   ├── setupTests.js
│   │
│   ├── public/
│   │
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       │
│       ├── components/
│       │   ├── Button.jsx
│       │   ├── Button.css
│       │   └── Input.jsx
│       │
│       ├── pages/
│       │   ├── Dashboard.jsx
│       │   ├── Dashboard.css
│       │   ├── Login.jsx
│       │   ├── Login.css
│       │   ├── Logout.jsx
│       │   ├── Logout.css
│       │   ├── Profile.jsx
│       │   ├── Signup.jsx
│       │   └── Signup.css
│       │
│       ├── services/
│       │   ├── authService.js
│       │   └── noteService.js
│       │
│       └── tests/
│           ├── Dashboard.test.jsx
│           ├── authService.test.js
│           └── noteService.test.js
│
└── sonar-project.properties
```

---

# 💻 Prerequisites

Before running the project, install the following:

* Node.js
* npm
* MongoDB
* Git
* Visual Studio Code

Optional:

* Docker Desktop
* SonarQube

Verify Node.js and npm:

```bash
node --version
npm --version
```

Verify Git:

```bash
git --version
```

---

# 📥 Installation

Clone the repository:

```bash
git clone https://github.com/SyedaNoorBukhari/cohort-9-mern-11429-syeda.git
```

Move into the project:

```bash
cd cohort-9-mern-11429-syeda
```

---

# ⚙️ Backend Setup

Move into the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```text
backend/.env
```

Add the required environment variables:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Do not commit the `.env` file to GitHub.

Start the backend server:

```bash
npm run dev
```

The backend should run on:

```text
http://localhost:5000
```

The API can be tested using:

```text
http://localhost:5000
```

---

# 🌐 Frontend Setup

Open another terminal.

From the project root:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Vite will provide a local URL similar to:

```text
http://localhost:5173
```

Open the URL in your browser.

---

# 🔑 Environment Variables

Environment variables are used to keep sensitive configuration outside the source code.

### Backend `.env`

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

### Important

Never commit sensitive credentials such as:

* MongoDB passwords
* JWT secrets
* API keys
* Access tokens
* Private credentials

The repository includes `.env.example` to show the required configuration without exposing secrets.

---

# 🚀 Running the Complete Application

You need two terminals.

### Terminal 1 — Backend

```bash
cd backend
npm install
npm run dev
```

### Terminal 2 — Frontend

```bash
cd frontend
npm install
npm run dev
```

Then open the frontend URL provided by Vite.

---

# 🔐 Authentication Flow

The authentication process works as follows:

```text
User
  ↓
Signup / Login
  ↓
React Frontend
  ↓
Authentication API
  ↓
Express Backend
  ↓
MongoDB
  ↓
JWT Token
  ↓
Frontend stores authentication information
  ↓
Protected API requests
```

## Signup

The user provides:

* Name
* Email
* Password

The backend:

1. Validates the input.
2. Checks whether the email already exists.
3. Hashes the password.
4. Creates the user.
5. Generates a JWT.
6. Returns the authentication response.

## Login

The backend:

1. Validates credentials.
2. Finds the user.
3. Compares the password using bcrypt.
4. Generates a JWT.
5. Returns the authenticated user response.

## Protected Routes

Protected routes require a valid JWT token.

The authentication middleware:

```text
Request
  ↓
Authorization Header
  ↓
JWT Verification
  ↓
Valid Token?
  ├── Yes → Continue
  └── No  → Unauthorized
```

---

# 📝 Notes CRUD Operations

The application provides complete CRUD functionality.

### Create

Users can create a new note containing:

* Title
* Content

### Read

Users can retrieve their notes from the dashboard.

### Update

Existing notes can be modified.

### Delete

Users can delete unwanted notes.

The CRUD flow is:

```text
Frontend
   ↓
noteService.js
   ↓
REST API
   ↓
noteController.js
   ↓
Note Model
   ↓
MongoDB
```

---

# 🔌 API Endpoints

## Authentication

### Signup

```http
POST /api/auth/signup
```

Example request:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

### Login

```http
POST /api/auth/login
```

Example request:

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

---

## Notes

### Get Notes

```http
GET /api/notes
```

Requires authentication.

### Create Note

```http
POST /api/notes
```

Requires authentication.

Example:

```json
{
  "title": "My Note",
  "content": "This is my note."
}
```

### Update Note

```http
PUT /api/notes/:id
```

Requires authentication.

### Delete Note

```http
DELETE /api/notes/:id
```

Requires authentication.

---

# 🧪 Testing

The project contains both frontend and backend unit tests.

---

## Backend Testing

Move into backend:

```bash
cd backend
```

Run backend tests:

```bash
npm test
```

Backend tests cover areas including:

* Authentication controller
* Authentication middleware
* Error middleware
* Notes controller

The backend testing stack includes:

* Mocha
* Chai
* Sinon

---

# 🖥️ Frontend Testing

Move into frontend:

```bash
cd frontend
```

Run frontend tests:

```bash
npm test
```

The frontend tests cover:

### Authentication Service

```text
signup
login
getToken
getStoredUser
isAuthenticated
logout
```

### Notes Service

```text
getNotes
createNote
updateNote
deleteNote
```

### Dashboard

Tests include:

* User information
* Loading state
* Notes display
* Empty notes state
* Note creation
* Validation
* Logout
* Note deletion
* Confirmation/cancellation behavior

---

# 📊 Code Quality with SonarQube

The project is configured for SonarQube analysis.

The configuration is located in:

```text
sonar-project.properties
```

Current configuration:

```properties
sonar.projectKey=cohort-9-mern-11429-syeda
sonar.projectName=cohort-9-mern-11429-syeda
sonar.sources=backend,frontend
sonar.exclusions=**/node_modules/**,**/dist/**,**/build/**,**/coverage/**
```

---

## SonarQube Cloud

The project can be connected to SonarQube Cloud for code-quality analysis.

Official website:

https://sonarcloud.io/

The general workflow is:

```text
GitHub Repository
       ↓
SonarQube Cloud
       ↓
Project Analysis
       ↓
Code Quality Metrics
       ↓
Issues / Bugs / Vulnerabilities
       ↓
Quality Gate
```

---

# 🐳 Local SonarQube with Docker

SonarQube can also be run locally using Docker.

Make sure Docker Desktop is running.

Pull the SonarQube Community image:

```bash
docker pull sonarqube:community
```

Start SonarQube:

```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```

Check the container:

```bash
docker ps
```

Open SonarQube:

```text
http://localhost:9000
```

The SonarQube server may take some time to start.

---

# 🔍 SonarQube Scanner

Install the npm-based Sonar scanner:

```bash
npm install -g @sonar/scan
```

Check the scanner version:

```bash
sonar-scanner-npm --version
```

Run the scanner from the project root after configuring the SonarQube project and authentication.

Do not commit authentication tokens to GitHub.

---

# 🤖 GitHub Actions

The repository includes a SonarQube workflow:

```text
.github/workflows/sonar.yml
```

GitHub Actions can be used to automate SonarQube analysis.

The workflow allows code analysis to be integrated into the repository's development workflow.

---

# 🌿 Git and Branching Workflow

The project follows a feature-branch workflow.

Important branches include:

```text
main
develop
feature/setup
feature/auth
feature/notes-crud
feature/dashboard-rich-editor
feature/pino-logging-exception-handling
feature/unit-testing
```

## Create a new branch

First update your local repository:

```bash
git fetch origin
```

Switch to develop:

```bash
git checkout develop
```

Create a feature branch:

```bash
git checkout -b feature/your-feature-name
```

---

# 📤 Commit Changes

Check modified files:

```bash
git status
```

Add changes:

```bash
git add .
```

Create a commit:

```bash
git commit -m "feat: describe your change"
```

Push the branch:

```bash
git push origin feature/your-feature-name
```

---

# 🔀 Pull Request Workflow

After pushing a feature branch:

1. Open the GitHub repository.
2. Create a Pull Request.
3. Select the appropriate target branch.
4. Review the changed files.
5. Wait for automated checks.
6. Address review comments if required.
7. Merge the Pull Request after approval.

Example:

```text
feature/unit-testing
        ↓
      Pull Request
        ↓
     develop
```

---

# 🧹 Useful Git Commands

Check current branch:

```bash
git branch --show-current
```

View all branches:

```bash
git branch -a
```

Check status:

```bash
git status
```

Fetch remote changes:

```bash
git fetch origin
```

Pull changes:

```bash
git pull
```

View commit history:

```bash
git log --oneline
```

Switch branch:

```bash
git checkout branch-name
```

Push branch:

```bash
git push origin branch-name
```

---

# 🐛 Troubleshooting

## Backend does not start

Check:

```bash
node --version
npm --version
```

Then reinstall dependencies:

```bash
cd backend
npm install
```

Make sure `.env` contains the required values.

---

## MongoDB connection error

Check:

* MongoDB is running.
* `MONGO_URI` is correct.
* Database credentials are correct.
* Network access is configured if using MongoDB Atlas.

---

## Frontend cannot connect to backend

Check that the backend is running:

```text
http://localhost:5000
```

Also verify that the frontend is using the correct API URL and that CORS configuration allows the frontend origin.

---

## Port already in use

Check which process is using the port.

On Windows PowerShell:

```powershell
netstat -ano | findstr :5000
```

For the frontend:

```powershell
netstat -ano | findstr :5173
```

---

## Tests are failing

Reinstall dependencies:

```bash
npm install
```

Then run the tests again:

```bash
npm test
```

For frontend:

```bash
cd frontend
npm test
```

For backend:

```bash
cd backend
npm test
```

---

## SonarQube is not accessible

If using Docker:

```bash
docker ps
```

Make sure the SonarQube container is running.

If necessary:

```bash
docker start sonarqube
```

Then open:

```text
http://localhost:9000
```

---

# 🔮 Future Improvements

Potential future improvements include:

* Improved UI/UX
* Search and filtering for notes
* Note categories/tags
* Pagination
* Password reset functionality
* Email verification
* Refresh-token authentication
* Improved test coverage
* Continuous Integration/Continuous Deployment
* Additional SonarQube quality gates
* Deployment to a cloud platform

---

# 👩‍💻 Author

**Syeda Noor-ul-Ain**

BS Computer Science
Women University Multan

### Areas of Interest

* Full-Stack Development
* Artificial Intelligence
* Machine Learning
* Software Engineering
* Cybersecurity
* Health Technology

---

# 📄 License

This project was developed for educational and internship purposes as part of the **10Pearls Shine Internship Program — Cohort 9**.
