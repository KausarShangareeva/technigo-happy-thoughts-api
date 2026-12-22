<div align="center">

<br />

# 💌 Happy Thoughts API

### _The backend for Happy Thoughts_

<br />

![Node.js](https://img.shields.io/badge/Node.js-API-3A3A3A?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-3A3A3A?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![bcrypt](https://img.shields.io/badge/bcrypt-Passwords-FF9A9A?style=flat-square)

<br />

> A REST API that stores happy thoughts, users and likes.
> It works together with the [Happy Thoughts app](https://github.com/KausarShangareeva/technigo-happy-thoughts).

<br />

🎓 _Built during the **Technigo JavaScript Development Bootcamp**._

<br />

</div>

---

## ✨ Features

- **🔄 Full CRUD** — create, read, update and delete thoughts
- **❤️ Likes** — add a heart to any thought
- **🔐 Accounts** — sign up and log in; passwords are hashed with bcrypt
- **🛡️ Protected routes** — you need to be logged in to post, edit or delete
- **✅ Validation** — a message has 5 to 140 characters
- **🌱 Sample data** — fill the database with one setting

---

## 🧰 Tools & Tech Stack

| Layer        | Tools                     |
| ------------ | ------------------------- |
| **Server**   | Node.js, Express 4, Babel |
| **Database** | MongoDB with Mongoose     |
| **Security** | bcrypt, access tokens     |
| **Tooling**  | Nodemon, dotenv           |

---

## 📁 Project Structure

```
technigo-happy-thoughts-api/
└── backend/
    ├── server.js       # Models, routes and validation
    ├── data.json       # Sample thoughts
    └── package.json
```

---

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/KausarShangareeva/technigo-happy-thoughts-api.git
cd technigo-happy-thoughts-api
```

**2. Install dependencies**

```bash
cd backend
npm install
```

**3. Configure environment variables**

Create `backend/.env`:

```env
MONGO_URL=mongodb://localhost:27017/happy-thoughts
PORT=3000

# Set to true once to fill the database with sample data
RESET_DB=false
```

> ⚠️ `RESET_DB=true` replaces the saved thoughts with sample data each time the server starts.

**4. Run the server**

```bash
npm run dev
```

Open **http://localhost:3000**

---

## 📡 Endpoints

| Method   | Path                 | Description       | Login |
| -------- | -------------------- | ----------------- | ----- |
| `GET`    | `/`                  | API documentation | —     |
| `POST`   | `/register`          | Create an account | —     |
| `POST`   | `/login`             | Log in            | —     |
| `GET`    | `/thoughts`          | Latest thoughts   | —     |
| `GET`    | `/thoughts/:id`      | One thought       | —     |
| `POST`   | `/thoughts`          | Create a thought  | Yes   |
| `PATCH`  | `/thoughts/:id`      | Update a thought  | Yes   |
| `DELETE` | `/thoughts/:id`      | Delete a thought  | Yes   |
| `POST`   | `/thoughts/:id/like` | Add a heart       | —     |

---

<div align="center">

<br />

Small messages, big smiles 💌

</div>
