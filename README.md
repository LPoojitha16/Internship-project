# Frontend Developer Intern Assignment

## 🚀 Project Overview

This project is a full‑stack web application developed as part of a Frontend Developer Intern assignment. It includes a modern frontend built with React and a secure backend using Node.js, Express, MongoDB Atlas, and JWT authentication.

The application allows users to register, log in, manage tasks (CRUD), edit their profile, and access a protected dashboard.

---

## 🛠 Tech Stack

### **Frontend**

* React.js
* Vite
* Axios
* React Router
* TailwindCSS

### **Backend**

* Node.js
* Express.js
* MongoDB Atlas
* Mongoose
* JSON Web Token (JWT)
* bcrypt.js for password hashing

---

## 💡 Core Features

* 🔐 User Authentication (Register / Login / Logout)
* 🔑 JWT‑based protected routes
* 👤 Profile Page with user info
* 🗂 CRUD operations for Tasks
* 📱 Fully responsive UI
* 🛡 Secure backend with hashed passwords & validation
* 🌐 Deployed to Render (Backend + Frontend)

---

## 🌍 Live Demo Links

### Frontend URL:

[https://frontend-assignment-ltbb.onrender.com](https://frontend-assignment-ltbb.onrender.com)

### Backend Base API URL:

[https://backend-assignment-lmav.onrender.com/api](https://backend-assignment-lmav.onrender.com/api)

---

## 📌 API Endpoints

| Method | Endpoint           | Description                    |
| ------ | ------------------ | ------------------------------ |
| POST   | /api/auth/register | Register user                  |
| POST   | /api/auth/login    | Login user                     |
| GET    | /api/profile       | Fetch user profile (Protected) |
| GET    | /api/tasks         | List tasks (Protected)         |
| POST   | /api/tasks         | Create task                    |
| PUT    | /api/tasks/:id     | Update task                    |
| DELETE | /api/tasks/:id     | Delete task                    |

---

## 🧠 How to Run Locally

### **Backend**

```bash
cd backend
npm install
npm run dev
```

Create a `.env` file:

```env
MONGO_URI=your-mongo-connection-url
JWT_SECRET=your-secret-key
PORT=5000
```

### **Frontend**

```bash
cd frontend
npm install
npm run dev
```

Update axiosClient base URL:

```js
baseURL: "http://localhost:5000/api"
```

---

## 🚀 Deployment

* Frontend deployed using Render Static Site
* Backend deployed using Render Web Service (Node.js environment)
* MongoDB hosted on MongoDB Atlas

---

## 📦 Postman Collection

Included inside repository under `API_Docs/` folder.

---

## 📈 Scaling Plan

To scale this project in production:

* Deploy using Docker & Kubernetes for autoscaling
* Add Redis caching for faster performance & rate limiting
* Migrate backend to microservices architecture when load increases
* Move static frontend assets to CDN
* Enable monitoring using tools like Grafana & Prometheus
* Improve CI/CD using GitHub Actions

---

## 👩‍💻 Author

**Poojitha Lingubothu**
Frontend Developer | Full‑Stack Developer | UX Enthusiast

---

## 📧 Submission Email Format

```
Subject: Frontend Developer Task - Poojitha Lingubothu
```

---

Thank you for reviewing this assignment 💜

Feel free to connect 😊
