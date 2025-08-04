# Retain User Management API

## 🚀 Tech Stack
- Frontend: React
- Backend: Node.js + Express
- Database: SQLite
- Passwords: bcryptjs (hashed)

## 🧱 Folder Structure
messy-migration/
├── backend/
├── frontend/
├── users.db

shell
Copy
Edit

## 🔧 Setup Instructions

### 🔙 Backend Setup
```bash
cd backend
npm install
nodemon index.js
# Server will run at http://localhost:5009
🔮 Frontend Setup
bash
Copy
Edit
cd frontend
npm install
npm start
# React app runs at http://localhost:3000
✅ Features Implemented
Create user

Login with password hash verification

Get all users

Update user

Delete user

Search user by name

🧪 Backend API Endpoints
GET / – Health check

GET /users – List all users

GET /user/:id – Get user by ID

POST /users – Create new user

PUT /user/:id – Update user

DELETE /user/:id – Delete user

GET /search?name=abc – Search users by name

POST /login – User login