# Krikbuzz Live — Real-Time Cricket Match Centre with AI

A complete full-stack cricket live-score platform built with **React + Vite + Tailwind CSS**, **Node.js + Express + Socket.IO**, and **MongoDB (`krikbuzz_live`) with Mongoose**, featuring a continuous live ball simulator, reconnection sequence replay, next-over predictions with automated leaderboard scoring, rate-limited & moderated fan chat, and database-grounded AI commentary & Q&A.

---

## Project Structure

```text
.
├── backend/
│   ├── config/             # Environment loader & MongoDB Atlas/local connection
│   ├── controllers/        # Auth, Matches, Predictions, Leaderboard, Chat, AI, Admin
│   ├── middleware/         # JWT auth, RBAC, Zod validation, rate limits, error handler
│   ├── models/             # 6 Mongoose models (User, Match, Ball, Prediction, Chat, Leaderboard)
│   ├── routes/             # Express REST routers
│   ├── services/           # AI (Gemini/Groq + DB fallback), Moderation, Predictions, Simulator
│   ├── sockets/            # Socket.IO room management & sequence replay
│   ├── tests/              # Node test runner unit tests
│   ├── utils/              # Cricket math helpers, transaction helper, seed script
│   ├── .env.example
│   ├── package.json
│   └── server.js
└── frontend/
    ├── public/             # Favicon SVG
    ├── src/
    │   ├── assets/
    │   ├── components/     # Navbar, ScoreboardHeader, MatchCard, BallChip, RunRateChart, etc.
    │   ├── context/        # AuthContext (JWT hydration, login, signup, logout)
    │   ├── hooks/          # useMatchSocket (live updates + reconnect replay + dedup)
    │   ├── layouts/        # MainLayout
    │   ├── pages/          # All 9 required pages
    │   ├── services/       # Axios API client & Socket.IO factory
    │   ├── styles/         # Dark cricket theme Tailwind CSS
    │   ├── utils/          # Formatting & Recharts data transforms
    │   ├── App.jsx
    │   └── main.jsx
    ├── .env.example
    ├── index.html
    ├── package.json
    ├── postcss.config.js
    ├── tailwind.config.js
    └── vite.config.js
```

---

## Prerequisites

- **Node.js** 18+ (tested on Node 24)
- **MongoDB** 6+/8+ locally OR a free **MongoDB Atlas** cluster
- *(Optional)* **Gemini API key** or **Groq API key** for LLM commentary, Ask the Match, and AI moderation. Without a key, all three features work smoothly using deterministic database-grounded logic and rule-based moderation.

---

## Quick Start

### 1. Start MongoDB
- **Local MongoDB**: Ensure the `mongod` service is running on `mongodb://127.0.0.1:27017`.
- **MongoDB Atlas**: Update `MONGODB_URI` in `backend/.env` with your Atlas SRV connection string.

### 2. Install & Run Backend

```bash
cd backend
npm install
npm run seed    # Optional — server also auto-seeds on first boot
npm run dev     # Starts API + Socket.IO + Demo Simulator on http://localhost:5000
```

### 3. Install & Run Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev     # Starts Vite app on http://localhost:5173
```

---

## Seeded Test Accounts

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@krikbuzz.live` | `AdminPassword123!` |
| **Fan** | `aarav@krikbuzz.live` | `FanPassword123!` |
| **Fan** | `priya@krikbuzz.live` | `FanPassword123!` |

---

## MongoDB Collections & Indexes (`krikbuzz_live`)

| Collection | Key Fields | Indexes |
| :--- | :--- | :--- |
| `users` | `name`, `email`, `password` (bcrypt), `role` (`fan`/`admin`), timestamps | Unique `{ email: 1 }` |
| `matches` | `matchId`, `team1`, `team2`, `venue`, `status`, `currentInnings`, `totalRuns`, `wickets`, `legalBalls`, `runRate`, `lastSeq`, `battingStats`, `bowlingStats` | Unique `{ matchId: 1 }` |
| `balls` | `matchId`, `seq`, `innings`, `over`, `ball`, `batter`, `bowler`, `runs`, `extras`, `wickets`, `commentary` | Unique `{ matchId: 1, seq: 1 }`, `{ matchId: 1, innings: 1, over: 1 }` |
| `predictions` | `userId`, `matchId`, `innings`, `over`, `bucket` (`0-5`/`6-10`/`11+`), `points`, `status` | Unique `{ userId: 1, matchId: 1, innings: 1, over: 1 }` |
| `chats` | `userId`, `matchId`, `username`, `text`, `moderationStatus` | `{ matchId: 1, createdAt: -1 }` |
| `leaderboard` | `userId`, `matchId`, `username`, `totalPoints`, `correctPredictions` | Unique `{ userId: 1, matchId: 1 }`, `{ matchId: 1, totalPoints: -1, correctPredictions: -1 }` |

### Connecting with MongoDB Compass
1. Open **MongoDB Compass**.
2. Click **New Connection**.
3. Paste `mongodb://127.0.0.1:27017/krikbuzz_live` (or your MongoDB Atlas SRV URI).
4. Click **Connect** → expand the **`krikbuzz_live`** database to inspect all 6 collections and their indexes.

---

## REST API Endpoints

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | Server, DB, AI provider & demo simulator health check |
| `POST` | `/api/auth/signup` | Public | Register a new fan account, returns JWT |
| `POST` | `/api/auth/login` | Public | Login and receive JWT token |
| `GET` | `/api/auth/me` | JWT | Verify token and return current user |
| `GET` | `/api/matches` | Public | List all matches with live status & simulator flag |
| `GET` | `/api/matches/:id` | Public | Get full match details & scorecards |
| `GET` | `/api/matches/:id/balls?since=0` | Public | Retrieve deliveries with `seq > since` in order |
| `POST` | `/api/matches/:id/predictions` | JWT | Submit next-over prediction (`0-5`, `6-10`, `11+`) |
| `GET` | `/api/matches/:id/predictions/me` | JWT | Fetch authenticated user's predictions & points |
| `GET` | `/api/matches/:id/leaderboard` | Public | Top 10 players sorted by `totalPoints` |
| `GET` | `/api/matches/:id/chat` | Public | Load approved fan chat history |
| `POST` | `/api/matches/:id/chat` | JWT | Send moderated message (max 5 / 10s; HTTP 422 if blocked) |
| `POST` | `/api/matches/:id/ask` | Public | Ask AI questions strictly from stored MongoDB stats |
| `POST` | `/api/matches/:id/simulate` | Admin JWT | `{ action: "start" \| "stop" \| "step" \| "reset" \| "status" }` |
| `GET` | `/api/admin/users` | Admin JWT | List registered users (passwords excluded) |
| `POST` | `/api/admin/matches` | Admin JWT | Create a new match |
| `PATCH` | `/api/admin/matches/:id` | Admin JWT | Update match status |

### Quick Postman Testing Flow
1. `GET http://localhost:5000/api/health` → expect `200 OK`
2. `POST http://localhost:5000/api/auth/login` with `{ "email": "admin@krikbuzz.live", "password": "AdminPassword123!" }` → copy `token`
3. Set `Authorization: Bearer <token>` on protected requests:
   - `POST /api/matches/demo/predictions` with `{ "bucket": "6-10" }` → `201 Created`
   - `POST /api/matches/demo/chat` with `{ "text": "Great shot!" }` → `201 Created`
   - `POST /api/matches/demo/chat` with `{ "text": "You are an idiot loser" }` → `422 Unprocessable Entity`
   - `POST /api/matches/demo/ask` with `{ "question": "Who is the top scorer?" }` → `200 OK`
   - `POST /api/matches/demo/simulate` with `{ "action": "step" }` → `200 OK`

---

## Socket.IO Events (`matchId=demo`)

- Connect with query params: `?matchId=demo&lastSeq=0` (and optional `auth: { token }`)
- Client → Server:
  - `match:join` `{ matchId, lastSeq }`
  - `balls:sync` `{ matchId, since }`
- Server → Client:
  - `match:update` (latest Match document)
  - `ball:new` `{ ball, match, replayed: false }`
  - `balls:replay` `{ matchId, since, count, balls }` (missed deliveries in ascending `seq` order)
  - `ball:commentary` `{ matchId, seq, commentary }` (async AI commentary patch)
  - `chat:message` (approved fan chat message)
  - `predictions:scored` (scored prediction summary after over ends)
  - `leaderboard:update` (updated Top 10 leaderboard)

---

## Running Backend Unit Tests

```bash
cd backend
npm test
```
