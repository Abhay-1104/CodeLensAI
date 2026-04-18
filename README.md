# 🔍 CodeLensAI

**AI-powered code review platform** — paste your code, get instant structured feedback with a quality score, detected issues, performance tips, and best practices.

🔗 **Live Demo:** 

---

## ✨ Features

- **AI Code Review** — Quality score (1–10), issues (error/warning/info), performance tips, and best practices
- **Multi-Model Fallback** — DeepSeek Chat v3 → Claude 3 Haiku → GPT-4o-mini via OpenRouter
- **12 Languages** — JavaScript, TypeScript, Python, Java, C, C++, C#, Go, Rust, PHP, Ruby, Swift
- **Review History** — Browse, filter, and delete past review sessions
- **Analytics Dashboard** — Score trends, review volume, and language distribution charts
- **Full Auth System** — Register, email verification, login, JWT sessions, and password reset
- **Dark / Light Mode** — System-aware theme with persistent preference
- **Self-Hostable** — Runs locally with a single command

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, shadcn/ui |
| Backend | Node.js (ESM), Express 4, better-sqlite3 |
| AI | OpenRouter API (DeepSeek / Claude / GPT-4o-mini) |
| Auth | JWT, bcrypt, Nodemailer |
| Charts | Recharts 3 |

---

## 🚀 Getting Started

### Prerequisites

- Node.js 20+
- An [OpenRouter](https://openrouter.ai) API key

### Installation

```bash
git clone https://github.com/your-username/codereview-ai.git
cd codereview-ai
npm install
```

### Configuration

```bash
cp .env.example .env
```

Open `.env` and add your key:

```env
OPENROUTER_API_KEY=your api key
```

> **Dev mode:** When `SMTP_HOST` is not set, email verification is skipped and accounts are auto-verified. No email setup needed to run locally.

### Run

```bash
npm run dev
```

Frontend → `http://localhost:5173`  
Backend → `http://localhost:5000`

---

## 📁 Project Structure

```
codereview-ai/
├── src/                    # React frontend
│   ├── pages/
│   │   ├── Landing.tsx     # Public landing page
│   │   ├── Login.tsx       # Sign in / Sign up
│   │   ├── Dashboard.tsx   # Stats overview
│   │   ├── CodeReview.tsx  # Core review interface ⭐
│   │   ├── History.tsx     # Past review sessions
│   │   ├── Analytics.tsx   # Charts and trends
│   │   └── Settings.tsx    # App preferences
│   ├── components/ui/      # shadcn/ui primitives
│   ├── context/            # Auth context
│   └── lib/
│       ├── api.ts          # API fetch wrapper
│       └── stats.ts        # Analytics computation
│
├── server/                 # Express backend
│   ├── index.js            # Server entry point
│   ├── db/database.js      # SQLite schema & init
│   ├── middleware/auth.js  # JWT middleware
│   ├── routes/
│   │   ├── auth.js         # Auth endpoints
│   │   └── reviews.js      # Review + AI call
│   └── services/
│       ├── openrouter.js   # AI gateway w/ fallback
│       └── email.js        # Nodemailer service
│
├── .env.example
├── package.json
└── vite.config.ts
```

---

## 🔌 API Reference

### Auth

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/signup` | Create account |
| `POST` | `/api/auth/login` | Login, returns JWT |
| `POST` | `/api/auth/signout` | Invalidate session |
| `GET` | `/api/auth/me` | Get current user |
| `POST` | `/api/auth/verify-email` | Verify email token |
| `POST` | `/api/auth/forgot-password` | Send reset email |
| `POST` | `/api/auth/reset-password` | Set new password |

### Reviews

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/reviews` | Fetch all user reviews |
| `POST` | `/api/reviews/review` | Submit code for AI review |
| `DELETE` | `/api/reviews/:id` | Delete a review |

#### Example Request

```json
POST /api/reviews/review
{
  "code": "function add(a, b) { return a + b; }",
  "language": "javascript",
  "filename": "utils.js"
}
```

#### Example Response

```json
{
  "feedback": {
    "score": 7.5,
    "summary": "Clean and simple. Consider adding input validation.",
    "issues": [
      {
        "type": "warning",
        "title": "No input validation",
        "description": "Does not check if inputs are numbers."
      }
    ],
    "performance": [{ "title": "No concerns", "description": "Function is minimal and fast." }],
    "bestPractices": [{ "title": "Add JSDoc", "description": "Document parameters and return type." }]
  },
  "reviewId": "uuid-here"
}
```

---

## ⚙️ Environment Variables

| Variable | Required | Description |
|---|---|---|
| `OPENROUTER_API_KEY` | ✅ | OpenRouter API key |
| `PORT` | — | Server port (default: `5000`) |
| `CLIENT_URL` | — | Frontend URL for CORS (default: `http://localhost:3000`) |
| `DB_PATH` | — | SQLite file path (default: `./data/codelensai.db`) |
| `SMTP_HOST` | Production | SMTP server hostname |
| `SMTP_PORT` | Production | SMTP port (default: `587`) |
| `SMTP_USER` | Production | SMTP username |
| `SMTP_PASS` | Production | SMTP password |
| `SMTP_FROM` | Production | From address for emails |

---

## 🔒 Security

- Passwords hashed with **bcrypt** (cost factor 12)
- Sessions stored in SQLite with 7-day TTL
- **Helmet** HTTP security headers on all responses
- **CORS** restricted to configured `CLIENT_URL`
- Request body capped at 2MB

---

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

---

<p align="center">Made with ❤️ using React + Node.js + OpenRouter AI</p>
