# 🚀 Team Task Manager

## Enterprise-Style Full Stack Collaboration Platform

A modern full-stack web application where users can create projects, assign tasks, track progress, and manage teams with secure role-based access control.

---

# 📖 Overview

Team Task Manager is a modern collaboration platform designed for teams and organizations to efficiently manage projects and workflows in a centralized system.

The application provides:

- Secure authentication system
- Project & team management
- Task assignment workflow
- Task status tracking
- Dashboard analytics
- Role-based authorization
- Overdue task monitoring
- Responsive UI

This project demonstrates:

- Full-stack development
- REST API development
- Authentication & authorization
- Database relationships
- Frontend & backend integration
- Deployment pipeline

---

# ✨ Features

## 🔐 Authentication

- User Signup
- User Login
- JWT Authentication
- Password Hashing
- Protected Routes
- Session Handling

---

## 👥 Project & Team Management

- Create Projects
- Manage Team Members
- Assign Roles
- Project Ownership Access
- View Team Projects

---

## ✅ Task Management

- Create Tasks
- Assign Tasks to Members
- Update Task Status
- Set Due Dates
- Track Overdue Tasks
- Task Filtering & Searching

---

## 📊 Dashboard

- Total Tasks Overview
- Pending Tasks
- Completed Tasks
- In Progress Tasks
- Overdue Tasks
- Productivity Insights

---

## 🛡️ Role-Based Access Control

### Admin
- Create/Delete Projects
- Manage Team Members
- Assign Tasks
- Update Any Task
- Access Full Dashboard

### Member
- View Assigned Projects
- Update Assigned Tasks
- Track Personal Progress

---

# 🏗️ System Architecture

Frontend (React)
        ↓
REST API (FastAPI / Node.js)
        ↓
Authentication Layer (JWT)
        ↓
Database (MongoDB / PostgreSQL)

---

# 🧠 Tech Stack

## Frontend
- React.js
- Axios
- React Router DOM
- Tailwind CSS / CSS
- Context API

## Backend
- FastAPI / Node.js Express
- REST APIs
- JWT Authentication
- Bcrypt Password Hashing

## Database
- MongoDB / PostgreSQL

## Deployment
- Railway

---

# 📂 Project Structure

team-task-manager/
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   └── context/
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── config/
│   └── utils/
│
├── README.md
└── package.json

---

# ⚙️ Installation & Setup

## 1️⃣ Clone Repository

git clone https://github.com/your-username/team-task-manager.git

---

## 2️⃣ Backend Setup

cd backend

pip install -r requirements.txt

OR

npm install

---

## 3️⃣ Configure Environment Variables

Create .env file inside backend folder:

DATABASE_URL=your_database_url
JWT_SECRET=your_secret_key
PORT=8000

---

## 4️⃣ Run Backend

uvicorn main:app --reload

OR

npm start

---

## 5️⃣ Frontend Setup

cd frontend

npm install
npm run dev

---

# 🌐 API Endpoints

## Authentication

POST   /api/auth/signup      -> Register User
POST   /api/auth/login       -> Login User

---

## Projects

POST   /api/projects         -> Create Project
GET    /api/projects         -> Get All Projects
GET    /api/projects/:id     -> Get Single Project

---

## Tasks

POST   /api/tasks            -> Create Task
GET    /api/tasks            -> Get Tasks
PUT    /api/tasks/:id        -> Update Task
DELETE /api/tasks/:id        -> Delete Task

---

# 🔒 Security Features

- JWT Authentication
- Password Hashing using Bcrypt
- Protected Backend Routes
- Role-Based Access Middleware
- Request Validation
- Secure API Handling

---

# 📊 Database Relationships

## User
- Can belong to multiple projects
- Can be assigned multiple tasks

## Project
- Contains multiple tasks
- Contains multiple team members

## Task
- Belongs to one project
- Assigned to one user

---

# 🎯 Key Learning Outcomes

This project helped in understanding:

- Full-stack architecture
- REST API development
- Authentication workflows
- Database schema design
- RBAC implementation
- Deployment pipeline

---

# 🚀 Deployment

Application deployed on Railway.

## Live Application

https://your-live-app-url.railway.app

---

# 💻 GitHub Repository

https://github.com/your-username/team-task-manager

---

# 🎥 Demo Video

Demo video includes:
- Authentication
- Project Management
- Task Assignment
- Dashboard Features
- Role-Based Access

https://your-demo-video-link.com

---

# 🧪 Future Improvements

- Real-time Notifications
- Email Reminders
- Activity Logs
- File Attachments
- Kanban Board
- Team Chat System
- Dark Mode
- AI Productivity Insights

---

# 👨‍💻 Developed By

Haku

Full Stack Developer | AI & Backend Enthusiast

---

# 📌 Conclusion

Team Task Manager is a scalable and production-style collaboration platform that demonstrates:

- Full-stack development
- Authentication systems
- REST APIs
- RBAC security
- Database management
- Deployment workflows

The project is designed with scalability, clean architecture, and real-world usability in mind.