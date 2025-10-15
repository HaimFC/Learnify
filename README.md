# Learnify

🚀 **Learnify** is a modern learning platform that empowers users to learn, practice, and grow through interactive content, challenges, and progress tracking.

---

## 🧠 About

Learnify provides a personalized learning experience through structured lessons, coding challenges, and intelligent progress insights. The platform allows learners to advance at their own pace while educators and admins manage course content effortlessly.

---

## ✨ Features

* 🔐 **Authentication** — Secure login and registration system
* 📚 **Course Management** — Create, update, and track learning materials
* 🧩 **Interactive Lessons** — Hands-on exercises and coding challenges
* 📊 **Progress Tracking** — Track completion rates and learning history
* 💬 **Real-time Communication** — In-app chat and notifications (optional)
* ⚙️ **Modular Design** — Separate client and server for scalable deployment

---

## 🏗️ Architecture & Tech Stack

| Layer    | Technology                               |
| -------- | ---------------------------------------- |
| Frontend | React (Vite) + Mantine UI + React Router |
| Backend  | Node.js + Express                        |
| Database | SQL                                      |
| Auth     | JWT                                      |
| Hosting  | Vercel / Render                          |

---

## ⚙️ Getting Started

### Prerequisites

* Node.js (v16+)
* npm or yarn
* Supabase account and project

### Installation

```bash
# Clone the repository
git clone https://github.com/HaimFC/Learnify.git
cd Learnify

# Install dependencies for client and server
cd client && npm install
cd ../server && npm install
```

### Running Locally

```bash
# Start the backend
cd server
npm run dev

# Start the frontend
cd ../client
npm run dev
```

The frontend runs at `http://localhost:5173` (default Vite port).

---

## 🔧 Environment Variables

Create `.env` files for both **client** and **server**.

**Client (`client/.env`):**

```env
VITE_SUPABASE_URL=https://yourproject.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

**Server (`server/.env`):**

```env
PORT=5000
DATABASE_URL=postgres://user:password@host:port/dbname
SUPABASE_SERVICE_ROLE_KEY=your-service-key
JWT_SECRET=your-secret
```

---

## 🗂️ Folder Structure

```
Learnify/
├── client/                # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── hooks/
│   │   └── main.jsx
│   ├── public/
│   └── package.json
│
├── server/                # Node.js backend
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── utils/
│   └── server.js
│
└── README.md
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

> Learnify — Learn smarter, together.
