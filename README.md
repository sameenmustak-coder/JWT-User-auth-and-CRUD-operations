# JWT Authentication & Notes CRUD Application

A full-stack web application that demonstrates **JWT (JSON Web Token) Authentication** with a secure **CRUD (Create, Read, Update, Delete)** Notes system. Users can register, log in, and manage their own personal notes. Passwords are securely hashed using **bcrypt**, and all note operations are protected using JWT authentication.

---

## Features

### Authentication
- User Registration
- User Login
- Password hashing using bcryptjs
- JWT token generation
- Protected API routes
- Token-based authentication middleware
- Logout functionality

### Notes Management (CRUD)
- Create new notes
- View personal notes
- Edit existing notes
- Delete notes
- Notes are visible only to the logged-in user

### Frontend
- React + Vite
- Login/Register screen
- JWT token handling
- Responsive Notes Dashboard
- Add, Edit, Delete notes
- Error and success messages

### Backend
- Express.js REST API
- JWT Authentication
- bcrypt password hashing
- CORS enabled
- In-memory data storage (No database required)

---

# Technologies Used

## Frontend
- React
- Vite
- JavaScript
- CSS

## Backend
- Node.js
- Express.js
- JWT (jsonwebtoken)
- bcryptjs
- CORS

---

# Project Structure

```
project/
│
├── backend/
│   ├── index.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

---

# Installation

## Clone the Repository

```bash
git clone <repository-url>
```

---

## Backend Setup

Move to backend folder

```bash
cd backend
```

Install dependencies

```bash
npm install
```

Start the server

```bash
node index.js
```

Server runs on

```
http://localhost:5000
```

---

## Frontend Setup

Move to frontend folder

```bash
cd frontend
```

Install dependencies

```bash
npm install
```

Start React application

```bash
npm run dev
```

Frontend runs on

```
http://localhost:5173
```

---

# API Endpoints

## Authentication

### Register

**POST**

```
/register
```

Request Body

```json
{
  "username": "john",
  "password": "123456"
}
```

---

### Login

**POST**

```
/login
```

Request Body

```json
{
  "username": "john",
  "password": "123456"
}
```

Response

```json
{
  "token": "<JWT_TOKEN>"
}
```

---

## Notes APIs

All Notes APIs require the Authorization header.

```
Authorization: Bearer <JWT_TOKEN>
```

---

### Create Note

**POST**

```
/notes
```

Request

```json
{
  "text": "My first note"
}
```

---

### Get All Notes

**GET**

```
/notes
```

---

### Update Note

**PUT**

```
/notes/:id
```

Request

```json
{
  "text": "Updated note"
}
```

---

### Delete Note

**DELETE**

```
/notes/:id
```

---

# Authentication Flow

1. User registers with username and password.
2. Password is securely hashed using bcrypt.
3. User logs in.
4. Server verifies credentials.
5. JWT token is generated.
6. Token is sent to the frontend.
7. Frontend stores the token in memory.
8. Every protected request sends:

```
Authorization: Bearer <JWT_TOKEN>
```

9. Backend verifies the token.
10. User can access only their own notes.

---

# Security Features

- Password hashing with bcryptjs
- JWT Authentication
- Protected REST APIs
- User-specific notes
- Unauthorized access prevention
- Token expiration (1 hour)

---

# Sample Workflow

1. Register a new account.
2. Log in using your credentials.
3. Receive a JWT token.
4. Create notes.
5. View your notes.
6. Edit notes.
7. Delete notes.
8. Log out.

---

# Future Enhancements

- MongoDB database integration
- Refresh Tokens
- Forgot Password
- Email Verification
- User Profile Management
- Dark Mode
- Search Notes
- Categories and Tags
- Rich Text Editor
- Persistent Login using Local Storage
- Pagination
- Docker Deployment

---

# Learning Objectives

This project demonstrates:

- REST API development
- JWT Authentication
- Password Hashing
- React State Management
- Protected Routes
- CRUD Operations
- Client-Server Communication
- Express Middleware
- Secure Authentication Flow

---

# Dependencies

### Backend

```
express
cors
jsonwebtoken
bcryptjs
```

### Frontend

```
react
vite
```

---

# License

This project is created for educational purposes and can be freely modified for learning and practice.

---

# Author

Developed as a **JWT Authentication + CRUD Notes Demo** using **React**, **Node.js**, **Express.js**, **JWT**, and **bcryptjs**.
