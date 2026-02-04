#                                                     📝Blog Application – Internship Project


## 📌 Project Overview

This project is a **Full Stack Blog Application** developed as part of an **Internship Project**. The application allows users to **create, read, update, and delete (CRUD)** blog posts. It demonstrates real-world usage of **React (Frontend)**, **Node.js & Express (Backend)**, and **MongoDB (Database)**.

The goal of this project is to understand **full-stack development**, **API integration**, **database connectivity**, and **frontend–backend communication**.

---

## 🛠️ Technologies Used

### Frontend

* React.js
* JavaScript (ES6)
* HTML5
* CSS3
* Fetch API

### Backend

* Node.js
* Express.js
* MongoDB (Atlas)
* Mongoose
* CORS
* dotenv

### Tools

* VS Code
* MongoDB Atlas
* Postman (for API testing)
* Git & GitHub

---

## 📂 Project Structure

```
blog/
│
├── blog-backend/
│   ├── models/
│   │   └── Blog.js
│   ├── routes/
│   │   └── blogRoutes.js
│   ├── server.js
│   ├── .env
│   └── package.json
│
├── blog-frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   └── package.json
│
└── README.md
```

---

## ⚙️ Backend Setup (How We Did It)

### Step 1: Initialize Backend

```bash
npm init -y
npm install express mongoose cors dotenv
```

### Step 2: Create Express Server

* Created `server.js`
* Configured middleware (`cors`, `express.json()`)
* Loaded environment variables using dotenv

### Step 3: MongoDB Connection

* Created MongoDB Atlas cluster
* Stored MongoDB URI in `.env`
* Connected using Mongoose

```js
mongoose.connect(process.env.MONGO_URI)
```

### Step 4: Blog Schema (Model)

* Created `Blog.js` using Mongoose
* Fields: `title`, `description`, `createdAt`

### Step 5: API Routes

Implemented REST APIs:

* `GET /api/blogs` – Fetch all blogs
* `POST /api/blogs` – Add new blog
* `PUT /api/blogs/:id` – Edit blog
* `DELETE /api/blogs/:id` – Delete blog

---

## 🎨 Frontend Setup (How We Did It)

### Step 1: Create React App

```bash
npx create-react-app blog-frontend
cd blog-frontend
npm start
```

### Step 2: State Management

Used React Hooks:

* `useState` for form & blog data
* `useEffect` to fetch blogs on page load

### Step 3: API Integration

Used Fetch API to connect frontend with backend:

* GET blogs
* POST blog
* PUT blog
* DELETE blog

```js
fetch("http://localhost:5000/api/blogs")
```

### Step 4: Add & Edit Logic

* Used single form for **Add / Edit**
* Managed editing state using `editingBlogId`
* Dynamically changed button text

### Step 5: Styling with CSS

* Created `App.css`
* Removed inline styles
* Used class-based styling
* Fixed CSS override issue

---

## 🧠 Key Issues Faced & Solutions

### ❌ Issue: CSS Not Applying

**Reason:** Inline styles override external CSS

✅ **Solution:**

* Removed inline styles
* Used CSS classes instead

---

### ❌ Issue: Express Router Error

**Reason:** Incorrect route export

✅ **Solution:**

* Properly exported router using `module.exports = router`

---

### ❌ Issue: MongoDB Connection Error

**Reason:** Network access not allowed

✅ **Solution:**

* Allowed IP address in MongoDB Atlas

---

## ✅ Features Implemented

* Add blog post
* Edit blog post
* Delete blog post
* View all blogs
* Responsive UI
* Real-time data update

---

## 🚀 How to Run the Project

### Backend

```bash
cd blog-backend
node server.js
```

### Frontend

```bash
cd blog-frontend
npm start
```

---

## 📸 Output Screens

* Blog form
* Blog list
* Edit & Delete actions

---

## 📚 Learning Outcomes

* Full Stack Development
* REST API creation
* MongoDB integration
* React Hooks usage
* Debugging real-world issues
* Project structuring

---

## 👨‍💻 Developed By

**Intern Name:** M Srinu ( Srinu Chawan)

**Internship Project – Full Stack Web Development**

---

## 📌 
*This project is part of an internship and created for learning purposes.
