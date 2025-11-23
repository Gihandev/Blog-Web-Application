# Blog Web Application (MERN + Azure)

A dynamic **full-stack blogging platform** developed during an **Internship**.  
Built with the **MERN Stack** (MongoDB, Express, React, Node.js) and deployed/integrated with **Microsoft Azure**, this application allows users to create, manage, and interact with blog content seamlessly.

<!-- REPLACE WITH YOUR ACTUAL SCREENSHOT -->


---

## 🚀 Features
- 🔐 **Secure Authentication**: User login and registration protected by **JWT** (JSON Web Tokens).
- 📝 **Blog Management**: Full **CRUD** (Create, Read, Update, Delete) capabilities for blog posts.
- 💬 **Interactive Comments**: Users can add, edit, and delete comments on posts.
- 👥 **User Management**: System to handle user profiles and permissions.
- ☁️ **Cloud Integration**: Built with **Microsoft Azure** (hosting/storage integration).

---

## 🛠 Tech Stack

| Layer | Technology |
|--------|-------------|
| **Frontend** | React (Vite), CSS/Tailwind |
| **Backend** | Node.js, Express.js, JWT |
| **Database** | MongoDB |
| **Cloud** | Microsoft Azure |

---

## 📦 Setup Guide

### 1. Clone Repository
```bash
git clone https://github.com/Gihandev/Blog-Web-Application.git
```

### 2. Backend Setup
```bash
cd server
npm install


Create a .env file inside server/:
Mongo_URL=""
JWT_SECRET=""
MAIL_PW =""


Start the server:
npm start
```

### 3. Frontend Setup
```bash
cd ../client
npm install

Start the frontend:
npm run dev
```



## 🎥 Demo
Repo Link - https://github.com/Gihandev/Blog-Web-Application

---

## ⚠️ Notes & Trade-offs
- Internship Project: This application was developed to meet specific industry requirements during an internship program.
- Security: Middleware is used to verify JWT tokens for protected routes (like creating posts).
- Azure: Ensure Azure resources (if used for storage or hosting) are active and configured in the environment variables.

## 👨‍💻 Author

Gihan Serasinghe

- Portfolio: https://gihandev.vercel.app/
- GitHub: https://github.com/Gihandev


If you like this project, please give it a ⭐!
