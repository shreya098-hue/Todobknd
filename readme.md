# ToDo App Backend - README

## 📌 Overview

This is the **backend** for a ToDo Application built with the **MERN stack**. It provides APIs for user authentication and CRUD operations on todos.

The backend is built using:

* **Node.js** + **Express.js** → Server framework
* **MongoDB + Mongoose** → Database
* **dotenv** → Environment variable management
* **cors** → Handling cross-origin requests

For simplicity:

* **Passwords are stored as plain text** (❌ not recommended for production)
* **No JWT or middleware authentication** is used.

---

## 📂 Project Structure

```
todobknd/
│-- routes/         # API route definitions
│-- controllers/    # Business logic for APIs
│-- models/         # Mongoose schemas
│-- middleware/     # (Optional, not used in this project)
│-- server.js       # Entry point
│-- .env            # Environment variables
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone <repo_url>
cd todobknd
```

### 2. Install dependencies

```bash
npm install
```

### 3. Setup environment variables

Create a `.env` file in the root directory:

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/todo_db
```

### 4. Start the server

```bash
npm start
```

Server will run on: `http://localhost:5000`

---

## 🚀 API Endpoints

### 🔑 Auth Routes

* **POST** `/api/auth/signup` → Register a new user
* **POST** `/api/auth/login` → Login user
* **POST** `/api/auth/reset` → Reset password

### 📝 ToDo Routes

* **GET** `/api/todos` → Get all todos
* **POST** `/api/todos` → Create a new todo
* **PUT** `/api/todos/:id` → Update a todo
* **DELETE** `/api/todos/:id` → Delete a todo

---

## 📌 Example Todo Schema

```js
const TodoSchema = new mongoose.Schema({
  title: String,
  description: String,
  completed: Boolean,
  createdAt: { type: Date, default: Date.now }
});
```

---

## ⚠️ Notes

* This backend is for **learning/demo purposes only**.
* For production:

  * Use **bcrypt** for password hashing
  * Add **JWT authentication**
  * Implement proper **error handling & validation**

---

## 🛠️ Future Improvements

* Add JWT authentication & authorization
* Password hashing with bcrypt
* User-specific todos
* Pagination & filtering
* Deployment setup

---

✅ Backend is now ready to connect with the React frontend of the ToDo App.
