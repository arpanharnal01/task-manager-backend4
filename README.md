# task-manager-backend4
# Task Manager Backend API

## 📌 Project Overview
This project is a backend REST API for a simple **Task Manager application** built using **Node.js**, **Express.js**, and **MongoDB (Mongoose)**.  
It allows users to create, read, update, and delete tasks with advanced features like filtering, pagination, and sorting.

---

## 🚀 Features of the Project

### 🔹 Task Management (CRUD Operations)
- Create a new task
- Fetch all tasks
- Fetch a single task by ID
- Update an existing task
- Delete a task

---

### 🔹 MongoDB Integration
- MongoDB used as the database
- Mongoose used for schema modeling and database operations
- Secure database connection using environment variables (`dotenv`)

---

### 🔹 Schema Validation
- Task title is **required**
- Task title must have **minimum 3 characters**
- Default values handled at schema level
- Automatic timestamp for task creation

---

### 🔹 Advanced API Features
- **Filtering** tasks by completion status  
  Example:  
