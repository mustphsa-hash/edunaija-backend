# EduNaija Backend API

Node.js + Express + PostgreSQL backend for the EduNaija Nigerian secondary school platform.

---

## Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js 18+ |
| Framework | Express 4 |
| Database | PostgreSQL 14+ |
| Auth | JWT (access + refresh tokens) |
| Caching | Redis |
| Email | Nodemailer (SMTP) |
| AI Tutor | Anthropic Claude API |
| Validation | Joi |

---

## Quick Start

```bash
# 1. Clone & install
git clone https://github.com/yourorg/edunaija-backend
cd edunaija-backend
npm install

# 2. Set up environment
cp .env.example .env
# Edit .env with your DB credentials, JWT secrets, Anthropic key

# 3. Create PostgreSQL database
createdb edunaija_db

# 4. Run migrations
npm run migrate

# 5. Seed sample data
npm run seed

# 6. Start development server
npm run dev
```

---

## API Reference

### Auth  `/api/v1/auth`
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/register` | Register new student/teacher |
| POST | `/login` | Login, returns access + refresh tokens |
| POST | `/refresh` | Rotate refresh token |
| POST | `/logout` | Revoke refresh token |
| GET  | `/verify-email?token=` | Verify email address |

### Users  `/api/v1/users`  🔒
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/me` | Get own profile |
| PATCH | `/me` | Update profile |
| PATCH | `/me/password` | Change password |
| GET | `/me/dashboard` | Progress dashboard |
| GET | `/` | List all users (admin only) |

### Subjects  `/api/v1/subjects`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | All subjects with lesson counts |
| GET | `/:slug/topics` | Topics for a subject |

### Lessons  `/api/v1/lessons`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | List lessons (filterable) |
| GET | `/:id` | Single lesson detail |
| POST | `/:id/watch` | Record a view/completion |
| POST | `/` | Create lesson (teacher/admin) 🔒 |

### Questions  `/api/v1/questions`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Filter questions by subject/exam/year/class |
| GET | `/stats` | Question bank statistics |
| GET | `/:id` | Single question |
| POST | `/` | Add question (teacher/admin) 🔒 |
| POST | `/bulk` | Bulk import up to 500 questions 🔒 |
| PUT | `/:id` | Update question 🔒 |
| DELETE | `/:id` | Delete question (admin) 🔒 |

### Quiz  `/api/v1/quiz`  🔒
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/start` | Start a quiz session |
| POST | `/:sessionId/answer` | Submit an answer |
| POST | `/:sessionId/complete` | Finish quiz, get results + grade |
| GET | `/history` | Past quiz sessions |

### Exams  `/api/v1/exams`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Exam types with question counts |
| GET | `/:examType/years` | Years available for an exam |

### Teachers  `/api/v1/teachers`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | List verified teachers |
| POST | `/:id/rate` | Rate a teacher 🔒 |

### Progress  `/api/v1/progress`  🔒
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Student's subject progress |

### Leaderboard  `/api/v1/leaderboard`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Top students (filter by state/class) |
| GET | `/me` | Current user's rank 🔒 |

### AI Tutor  `/api/v1/ai`
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/chat` | Chat with EduBot (rate limited: 20/min) |
| POST | `/generate-questions` | AI-generate practice questions 🔒 |
| GET | `/stats` | AI usage analytics (admin) 🔒 |

---

## Authentication

All 🔒 endpoints require:
```
Authorization: Bearer <access_token>
```

---

## Quiz Flow

```
POST /quiz/start           → { session_id, questions[] }
POST /quiz/:id/answer      → { is_correct, correct_option, explanation }
  ... repeat per question ...
POST /quiz/:id/complete    → { score_pct, grade, answers[], correct_count }
```

Grades follow WAEC scale: A1 (≥90%), B2 (≥80%), B3 (≥75%) … F9 (<50%)

---

## Database Schema

14 tables:
`users` · `email_verifications` · `refresh_tokens` · `subjects` · `topics` · `teacher_profiles` · `teacher_subjects` · `lessons` · `lesson_views` · `questions` · `quiz_sessions` · `quiz_answers` · `teacher_ratings` · `student_progress` · `ai_chat_logs` · `leaderboard_cache`

---

## Project Structure

```
src/
├── server.js              Entry point
├── app.js                 Express setup & middleware
├── config/
│   ├── database.js        PostgreSQL pool
│   ├── migrate.js         Run migrations
│   └── seed.js            Seed sample data
├── controllers/           Route handlers
├── middleware/            Auth, validation, errors
├── routes/                Express routers
└── services/
    └── email.service.js   Nodemailer templates
```
