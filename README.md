# PromptToInvoice

AI-powered invoice SaaS for the US and European markets. Users sign up with email and password, manage a business profile, create and track invoices (USD/EUR), and draft invoices from plain text using Google Gemini.

**Repository:** [github.com/muhammadsheheryarrommi/-PromptToInvoice](https://github.com/muhammadsheheryarrommi/-PromptToInvoice)

## Features

- Natural-language invoice drafting (Google Gemini)
- JWT-based registration, login, and protected routes
- Full invoice CRUD with statuses: draft, unpaid, paid, overdue
- Business profile with logo, stamp, and signature uploads
- Dashboard with KPIs and recent activity
- Invoice preview and editing
- Responsive UI (Tailwind CSS)

## Tech stack

| Layer | Technologies |
|--------|----------------|
| **Frontend** | Next.js 16 (App Router), React 19, Tailwind CSS, Lucide React |
| **Backend** | Node.js, Express 5 (ESM), Mongoose 9 |
| **Database** | MongoDB |
| **Auth** | bcryptjs, jsonwebtoken (Bearer token in `localStorage`) |
| **AI** | `@google/genai` (Gemini 2.5 Flash / Pro fallback) |
| **Uploads** | Multer (local `backend/uploads/`) |
| **Tooling** | concurrently (monorepo dev), ESLint, PostCSS |

## Prerequisites

- Node.js 18+
- MongoDB (local or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))
- [Google AI Studio](https://aistudio.google.com) API key for Gemini

## Quick start

From the project root (`PromptToInvoice/`):

```bash
npm run install:all
npm run dev
```

| Service | URL |
|---------|-----|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:4000 |

### Run services separately

```bash
# Terminal 1 — API
cd backend
npm install
npm start

# Terminal 2 — Web app
cd frontend
npm install
npm run dev
```

## Environment variables

Copy `backend/.env.example` to `backend/.env` and set:

```env
JWT_SECRET=use_a_long_random_secret_in_production
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/PromptToInvoice
GEMINI_API_KEY=your_gemini_api_key
```

| Variable | Required | Description |
|----------|----------|-------------|
| `JWT_SECRET` | Yes (production) | Signs session JWTs (7-day expiry). Do not use the dev fallback in production. |
| `MONGODB_URI` | Recommended | MongoDB connection string. Defaults to `mongodb://127.0.0.1:27017/PromptToInvoice` if unset. |
| `GEMINI_API_KEY` | Yes (for AI) | Required for `POST /api/ai/generate`. |

The frontend calls the API at `http://localhost:4000` (hardcoded). For other hosts, update `API_BASE` in `frontend/context/AuthContext.jsx` and related components, and adjust CORS in `backend/server.js`.

**Never commit `.env` files** — they are listed in `.gitignore`.

## NPM scripts (root)

| Script | Action |
|--------|--------|
| `npm run dev` | Start backend and frontend together |
| `npm start` | Alias for `npm run dev` |
| `npm run dev:backend` | Backend only |
| `npm run dev:frontend` | Frontend only |
| `npm run install:all` | Install root, backend, and frontend dependencies |

## Project structure

```
PromptToInvoice/
├── package.json           # Monorepo scripts
├── backend/
│   ├── config/db.js
│   ├── controllers/
│   ├── middleware/requireAuth.js
│   ├── models/
│   ├── routes/
│   ├── uploads/           # Uploaded assets (gitignored)
│   ├── .env.example
│   └── server.js
└── frontend/
    ├── app/               # Next.js App Router pages
    ├── components/
    ├── context/AuthContext.jsx
    ├── lib/
    └── assets/
```

## API overview

### Auth (`/api/auth`)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/register` | No | Create account; returns JWT + user |
| POST | `/login` | No | Sign in; returns JWT + user |
| GET | `/me` | Bearer JWT | Current user |

### Invoices (`/api/invoices`) — all routes require JWT

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | List invoices for the signed-in user |
| GET | `/:id` | Get one invoice |
| POST | `/` | Create invoice |
| PUT | `/:id` | Update invoice |
| DELETE | `/:id` | Delete invoice |

### Business profile (`/api/businessProfile`) — JWT required

| Method | Path | Description |
|--------|------|-------------|
| GET | `/me` | Current user's profile |
| POST | `/` | Create profile (multipart: logo, stamp, signature) |
| PUT | `/:id` | Update profile |

### AI (`/api/ai`)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/generate` | No | Body: `{ "prompt": "..." }` → structured invoice JSON |

Send authenticated requests with header: `Authorization: Bearer <token>`.

## Troubleshooting

**Port in use (Windows)**

```powershell
netstat -ano | findstr :4000
taskkill /PID <PID> /F
```

**MongoDB connection errors** — Verify `MONGODB_URI` and Atlas IP allowlist.

**401 on invoices** — Sign in again; token may be expired or `JWT_SECRET` changed.

**AI errors** — Check `GEMINI_API_KEY`, quota in Google AI Studio, and server logs (model fallback and error types are logged).

## Documentation links

- [Next.js](https://nextjs.org/docs)
- [Express](https://expressjs.com/)
- [Mongoose](https://mongoosejs.com/docs/)
- [Google Gemini API](https://ai.google.dev/docs)

## License

MIT

## Contributing

Issues and pull requests are welcome.