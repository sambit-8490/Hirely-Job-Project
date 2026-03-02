# 🚀 Hirely Job Portal

Hirely is a full-stack job portal application built with the MERN stack and containerized using Docker. It allows users to register, log in, upload profiles, and manage job listings.

---

## 🧰 Tech Stack

### Frontend

* React (Vite)
* Axios
* Tailwind CSS (if used)

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication
* Cloudinary (file uploads)

### DevOps

* Docker
* Docker Compose

---

## 📁 Project Structure

```
Hirely/
├── frontend/
│   ├── Dockerfile
│   └── ...
├── backend/
│   ├── Dockerfile
│   ├── .env
│   └── ...
├── docker-compose.yml
└── README.md
```

---

## ⚙️ Environment Variables

Create a `.env` file inside the `backend/` folder:

```env
PORT=3000
SECRET_KEY=your_jwt_secret
MONGO_URI=mongodb://mongo:27017/hirelydb
CLOUD_NAME=your_cloudinary_name
API_KEY=your_cloudinary_key
API_SECRET=your_cloudinary_secret
```

⚠️ **Never commit your `.env` file to Git.**

---

## 🐳 Running with Docker (Recommended)

### 1️⃣ Build and start containers

From the project root:

```bash
docker compose up --build
```

---

### 2️⃣ Access the app

* Frontend: http://localhost:5173
* Backend API: http://localhost:3000
* MongoDB: mongodb://localhost:27017

---

## 🧪 Running Without Docker

### Backend

```bash
cd backend
npm install
npm run dev
```

---

### Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## 🔐 Features

* ✅ User authentication (JWT)
* ✅ Password hashing
* ✅ File upload with Cloudinary
* ✅ RESTful API
* ✅ MongoDB integration
* ✅ Dockerized full stack

---

## 🚀 Production Build (Frontend)

To build the frontend:

```bash
cd frontend
npm run build
```

---

## 🧹 Useful Docker Commands

### Stop containers

```bash
docker compose down
```

### Rebuild clean

```bash
docker compose down -v
docker compose up --build
```

---

## 🛠️ Common Issues

### ❌ Mongo connection fails

Make sure your `.env` uses:

```env
MONGO_URI=mongodb://mongo:27017/hirelydb
```

---

### ❌ Frontend cannot reach backend

Ensure your API base URL points to:

```
http://localhost:3000
```

---

## 📌 Future Improvements

* 🔹 Role-based access (admin/recruiter)
* 🔹 Job search & filters
* 🔹 Pagination
* 🔹 CI/CD pipeline
* 🔹 Production deployment

---

## 📄 License

ISC

---

## 👨‍💻 Author

Built with ❤️ using the MERN stack.
