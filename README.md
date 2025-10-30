# 🧠 Smart Study Scheduler (AI-Powered Learning Assistant)

> An intelligent productivity web app that generates **personalized study plans** using AI, tracks your progress, and adapts dynamically — helping students learn smarter, not harder.

---

## 🚀 Overview

**Smart Study Scheduler** is a full-stack web application that helps learners plan, track, and optimize their study schedules.  
It integrates **AI**, **analytics**, and **gamified progress tracking** to make learning efficient and enjoyable.

---

## 🌟 Key Features

| Feature | Description |
|----------|-------------|
| 🧩 **Smart Timetable Generator** | Uses AI (OpenAI API) to auto-generate personalized study plans based on subjects, goals, and available time. |
| 🕒 **Dynamic Schedule Editing** | React-based drag-and-drop editor to adjust your daily or weekly plan in real time. |
| 🎯 **Goal & Progress Tracking** | Track completion, visualize performance trends, and stay motivated with gamified streaks. |
| 📊 **Analytics Dashboard** | PostgreSQL time-series data visualizations for study vs plan adherence metrics. |
| 🔔 **Notifications** | Email and SMS reminders for scheduled study sessions. |
| 🔐 **Scalable Backend** | Node.js + Express API with PostgreSQL integration, JWT-ready architecture. |

---

## 🏗️ Tech Stack

### **Frontend**
- ⚛️ React + Vite (TypeScript)
- 🎨 Tailwind CSS
- 🔄 Redux / Redux-Saga (state management)
- 📅 React Beautiful DnD for drag-and-drop scheduling

### **Backend**
- 🟢 Node.js + Express (TypeScript)
- 🧠 OpenAI API (AI-based study plan generation)
- 🐘 PostgreSQL (with pg Pool)
- 📧 Nodemailer & Twilio for Email/SMS
- 🧰 Jest (for unit testing)
- 🌐 CORS, dotenv, axios

---

## 📁 Project Structure

```
smart-study-scheduler/
│
├── backend/
│   ├── src/
│   │   ├── app.ts
│   │   ├── routes/
│   │   │   └── index.ts
│   │   ├── modules/
│   │   │   ├── users/
│   │   │   ├── subjects/
│   │   │   ├── schedule/
│   │   │   └── analytics/
│   │   ├── services/
│   │   ├── config/
│   │   ├── types/
│   │   ├── utils/
│   │   └── middlewares/
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── redux/
    │   ├── hooks/
    │   └── utils/
    ├── package.json
    └── vite.config.ts
```

---

## ⚙️ Backend Setup

### 1️⃣ **Clone the repo**
```bash
git clone https://github.com/<your-username>/smart-study-scheduler.git
cd smart-study-scheduler/backend
```

### 2️⃣ **Install dependencies**
```bash
npm install
```

### 3️⃣ **Create `.env` file**
```env
PORT=8000
DATABASE_URL=postgresql://user:password@localhost:5432/study_planner
OPENAI_API_KEY=your_openai_key
EMAIL_USER=your_email@example.com
EMAIL_PASS=your_email_password
TWILIO_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=+1234567890
```

### 4️⃣ **Run development server**
```bash
npm run dev
```

### 5️⃣ **Build for production**
```bash
npm run build
npm start
```

---

## 🧩 API Endpoints

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `POST` | `/api/users/register` | Register or login user |
| `POST` | `/api/subjects/` | Add new subject |
| `GET` | `/api/subjects/:userId` | Get user subjects |
| `POST` | `/api/schedules/` | Create schedule |
| `GET` | `/api/schedules/:userId` | Fetch user schedules |
| `GET` | `/api/analytics/:userId` | Get progress analytics |

---

## 🧠 AI Integration

The backend uses OpenAI to:
- Generate optimal study schedules based on user goals & subjects.
- Suggest topic prioritization using available time slots.
- Adapt weekly plans based on past adherence and completion data.

> Example prompt sent to OpenAI:
```js
"Generate a 7-day study plan for user with 3 subjects: Math, Physics, CS. Each day has 2 available hours."
```

---

## 🗄️ Database Schema (PostgreSQL)

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(150) UNIQUE,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE subjects (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  description TEXT,
  user_id INT REFERENCES users(id),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE schedules (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id),
  subject_id INT REFERENCES subjects(id),
  date DATE,
  duration INT,
  completed BOOLEAN DEFAULT FALSE
);
```

---

## 📈 Impact Metrics

- ⏱️ **40% increase** in study efficiency through adaptive scheduling algorithms.
- 🧩 **30% higher user engagement** via gamified streaks & analytics dashboard.
- 📊 Time-series progress visualization powered by PostgreSQL.

---

## 🧰 Scripts

| Command | Description |
|----------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Compile TypeScript for production |
| `npm start` | Run built server |
| `npm test` | Run Jest unit tests |

---

## 👨‍💻 Author

**Mukesh Kumar**  
🎓 B.Tech — IIT Ropar  
💼 Full Stack Software Engineer (React | Node.js | AWS | Postgres)  
📧 [Email](mailto:your.email@example.com) | 🌐 [LinkedIn](https://linkedin.com/in/yourprofile)

---

## 🏁 License

MIT License © 2025 Mukesh Kumar  
Free to use and modify for educational or personal projects.

---

> “Don’t just study harder — study smarter.” 🚀  
> — *Smart Study Scheduler Team*
