# Student Task Manager (MERN)

A full-stack student and teacher task & assignment management web application built with **MongoDB, Express.js, React 18, and Node.js**.

## Features

- **JWT Authentication & Roles:** Register/login with `bcryptjs` password hashing and role-aware `StudentDashboard` and `TeacherDashboard` views.
- **Task & Assignment Management:** Full CRUD tasks with categories (`homework`, `project`, `exam`, `assignment`, `other`), priorities (`low`, `medium`, `high`), status tracking (`pending`, `in-progress`, `completed`), due dates, and assignment submissions.
- **Responsive Dark UI:** Built with React 18, Context API, React Router, and custom responsive dark-theme CSS.

## Tech Stack

- **Backend:** Node.js, Express.js, MongoDB + Mongoose, JWT (`jsonwebtoken`), `bcryptjs`, `express-validator`, `multer` / GridFS, `nodemailer`, CORS
- **Frontend:** React 18, React Router, Axios, Context API, CSS3

## Quick Start

### Prerequisites
- [Node.js](https://nodejs.org/) (v14+) and npm
- Running [MongoDB](https://www.mongodb.com/) instance (local or MongoDB Atlas)

### 1. Install Dependencies
```bash
git clone https://github.com/BioSOnline/StudentTaskManager.git
cd StudentTaskManager

cd backend && npm install
cd ../frontend && npm install
```

### 2. Configure Environment
Create `backend/.env` based on `backend/.env.example`:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/student-task-manager
JWT_SECRET=your-super-secure-jwt-secret-key-here
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
```

### 3. Run the Application
Start the backend (`http://localhost:5000`) and frontend (`http://localhost:3000`) in separate terminals (or via VS Code **Tasks: Run Task**):

```bash
# Terminal 1 — Backend
cd backend
npm run dev

# Terminal 2 — Frontend
cd frontend
npm start
```

Production frontend build:
```bash
cd frontend && npm run build
```

## API Endpoints

- **Auth:** `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- **Tasks:** `GET /api/tasks`, `GET /api/tasks/:id`, `POST /api/tasks`, `PUT /api/tasks/:id`, `DELETE /api/tasks/:id`
- **Students & Assignments:** `/api/students`, `/api/assignments`, `/api/assignment-management`

## Project Structure

```text
StudentTaskManager/
├── backend/
│   ├── constants/
│   ├── middleware/       # JWT auth middleware
│   ├── models/           # Assignment, AssignmentSubmission, Student, Task, User
│   ├── routes/           # auth, students, tasks, assignments, assignmentManagement
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/   # Navbar, TaskForm, TaskItem, AssignmentUpload, ...
│   │   ├── context/      # AuthContext
│   │   ├── pages/        # StudentDashboard, TeacherDashboard, Tasks, Assignments, Login, Register
│   │   ├── services/     # Axios API services
│   │   ├── styles/       # DarkTheme, Dashboard, MobileOptimized, component CSS
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
└── LICENSE
```

## License

Licensed under the [MIT License](LICENSE).
