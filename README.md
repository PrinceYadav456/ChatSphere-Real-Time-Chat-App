# ChatSphere – Real-Time Chat Application 💬

ChatSphere is a full-stack real-time chat application built using the MERN stack.
It allows users to communicate instantly through one-to-one and group chats using Socket.io for real-time messaging. User authentication and data storage are handled securely using MongoDB.

---

## 🛠 Tech Stack

**Frontend:** React.js
**Backend:** Node.js, Express.js
**Database:** MongoDB
**Real-Time Communication:** Socket.io

---

## ⚙️ Run Locally

### 1️⃣ Go to the project directory

```bash
cd real-time-chat-app
```

### 2️⃣ Install backend dependencies

```bash
npm install
```

### 3️⃣ Install frontend dependencies

```bash
cd frontend
npm install
```

### 4️⃣ Configure environment variables

Create a `.env` file in the root folder and add:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

---

### 5️⃣ Start the backend server

```bash
npm run start
```

### 6️⃣ Start the frontend

```bash
# open a new terminal
cd frontend
npm start
```

---

## ✨ Features

### 🔐 Authentication

Secure user signup and login with encrypted credentials.

### 💬 Real-Time Chat with Typing Indicators

Instant messaging with live typing status.

### 👤 One-to-One Chat

Private conversations between users.

### 🔍 Search Users

Search and start chats with other users easily.

### 👥 Group Chats

Create group chats and manage participants.

### 🔔 Notifications

Real-time notifications for new messages.

### ➕➖ Add / Remove Group Members

Group admins can add or remove users.

### 🧑 View User Profiles

View profile details of other users.

---

## 🚀 Future Improvements

* Message read receipts
* Online/offline user status
* Media sharing (images, files)
* Dark mode UI

---


⭐ If you like this project, feel free to star the repository!
