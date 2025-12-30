# Full Stack Task Management Application

This is a full-stack web application built as part of a Frontend Developer internship assignment.
The application includes authentication, a protected dashboard, and CRUD functionality for tasks.

---

## Tech Stack

Frontend:
- React.js
- Axios
- CSS

Backend:
- Node.js
- Express.js
- MongoDB Atlas
- JWT Authentication
- bcrypt

---

## Features

- User Registration & Login
- JWT Authentication
- Protected Dashboard
- Create, View, Delete Tasks
- MongoDB Integration

---

## Project Structure

frontend/
backend/
README.md

---

## API Endpoints

POST /api/auth/register  
POST /api/auth/login  

GET /api/tasks  
POST /api/tasks  
DELETE /api/tasks/:id  

---

## How to Run Locally

Backend:
cd backend  
npm install  
node server.js  

Frontend:
cd frontend  
npm install  
npm start  

---

## Scaling Improvements

- Separate frontend & backend deployment
- Pagination
- Role-based access
- CI/CD
