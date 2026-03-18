# 🧪 Practical 8: MongoDB CRUD Operations using Node.js & Express

## 🎯 Objective

To implement a complete **CRUD (Create, Read, Update, Delete)** system using MongoDB with Node.js and Express.

---

## 📌 Learning Outcomes

By the end of this lab, students will be able to:

* Design a MongoDB schema using Mongoose
* Perform CRUD operations via REST APIs
* Test APIs using tools like Postman
* Structure a basic backend application

---

## 🧰 Pre-requisites

* Node.js and npm installed
* MongoDB installed and running (local or Atlas)
* Postman or any API testing tool
* Express + MongoDB connection

---

## 📁 Suggested Folder Structure

```
user-crud/
│
├── models/
│   └── User.js
├── routes/
│   └── userRoutes.js
├── server.js
└── package.json
```

---

## 🔹 Step 1: Setup Project (10–15 mins)

If not already done:

```bash
npm init -y
npm install express mongoose
```

---

## 🔹 Step 2: Define User Schema (15 mins)

Create file: `models/User.js`

```js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true },
  age: Number
});

module.exports = mongoose.model("User", userSchema);
```

---

## 🔹 Step 3: Create CRUD Routes (40–50 mins)

Create file: `routes/userRoutes.js`

```js
const express = require("express");
const router = express.Router();
const User = require("../models/User");

// CREATE
router.post("/", async (req, res) => {
  try {
    const user = new User(req.body);
    await user.save();
    res.send(user);
  } catch (err) {
    res.status(500).send(err);
  }
});

// READ ALL
router.get("/", async (req, res) => {
  const users = await User.find();
  res.send(users);
});

// READ ONE
router.get("/:id", async (req, res) => {
  const user = await User.findById(req.params.id);
  res.send(user);
});

// UPDATE
router.put("/:id", async (req, res) => {
  const user = await User.findByIdAndUpdate(req.params.id, req.body, { new: true });
  res.send(user);
});

// DELETE
router.delete("/:id", async (req, res) => {
  await User.findByIdAndDelete(req.params.id);
  res.send("User deleted successfully");
});

module.exports = router;
```

---

## 🔹 Step 4: Integrate Routes in Server (15 mins)

Update `server.js`:

```js
const express = require("express");
const mongoose = require("mongoose");

const app = express();
app.use(express.json());

// MongoDB connection (from Practical 6)
mongoose.connect("mongodb://127.0.0.1:27017/userDB")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));

// Routes
const userRoutes = require("./routes/userRoutes");
app.use("/users", userRoutes);

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

---

## 🔹 Step 5: Run the Application (5 mins)

```bash
node server.js
```

---

## 🔹 Step 6: Testing Using Postman (30 mins)

### ➤ Create User (POST)

```
POST http://localhost:3000/users
```

Body (JSON):

```json
{
  "name": "Chirag",
  "email": "chirag@example.com",
  "age": 25
}
```

---

### ➤ Get All Users (GET)

```
GET http://localhost:3000/users
```

---

### ➤ Get User by ID (GET)

```
GET http://localhost:3000/users/{id}
```

---

### ➤ Update User (PUT)

```
PUT http://localhost:3000/users/{id}
```

---

### ➤ Delete User (DELETE)

```
DELETE http://localhost:3000/users/{id}
```

---

## 🧪 Expected Output

* JSON responses for each API
* Successful creation, retrieval, update, and deletion of user records in MongoDB

---

## ⭐ Bonus Tasks

* Add validation (email format, required fields)
* Add timestamp fields (`createdAt`, `updatedAt`)
* Implement search (e.g., find user by name)
* Handle errors properly using middleware

