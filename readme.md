# Student Management System (Database Integration)

A simple backend project built using **Node.js**, **Express.js**, and **MongoDB** that demonstrates database integration by performing CRUD (Create, Read, Update, Delete) operations on student records.

---

## 📌 Project Overview

This project is designed to demonstrate how a backend application connects to a MongoDB database, stores student information, retrieves records, updates existing data, and deletes records using RESTful APIs.

---

## 🚀 Features

- Add new students
- View all students
- Update student information
- Delete student records
- MongoDB database integration
- RESTful API development
- Tested using Thunder Client

---

## 🛠️ Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- Dotenv
- CORS
- Nodemon
- Thunder Client (API Testing)

---

## 📂 Project Structure

```
Student Management System (Database Integration)
│
├── src
│   ├── config
│   │   └── db.js
│   ├── controllers
│   │   └── studentController.js
│   ├── models
│   │   └── Student.js
│   ├── routes
│   │   └── studentRoutes.js
│   └── server.js
│
├── .env
├── package.json
├── package-lock.json
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/student-management-system.git
```

### 2. Navigate to the project folder

```bash
cd student-management-system
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/studentDB
```

### 5. Start the server

```bash
npm run dev
```

Expected Output

```
Server running on port 5000
MongoDB Connected
```

---

## 📡 API Endpoints

### Create Student

**POST**

```
http://localhost:5000/api/students
```

Request Body

```json
{
  "name": "Muhammad Firdous",
  "rollNo": "SE-23045",
  "department": "Software Engineering"
}
```

---

### Get All Students

**GET**

```
http://localhost:5000/api/students
```

---

### Update Student

**PUT**

```
http://localhost:5000/api/students/:id
```

Example Body

```json
{
  "department": "Computer Science"
}
```

---

### Delete Student

**DELETE**

```
http://localhost:5000/api/students/:id
```

---

## 🧪 Testing

The APIs were tested using **Thunder Client** inside Visual Studio Code.

Supported operations:

- Create Student
- Read Student Records
- Update Student
- Delete Student

---

## 📚 Learning Outcomes

This project helped in understanding:

- Backend development using Node.js and Express.js
- MongoDB database integration
- Mongoose models and schemas
- RESTful API development
- CRUD operations
- API testing with Thunder Client
- Environment variable management using Dotenv

---

## 👨‍💻 Author

**Muhammad Firdous**

Software Engineering Student

GitHub: https://github.com/muhammadfirdoussheikh

---

## 📄 License

This project is developed for educational and internship learning purposes.