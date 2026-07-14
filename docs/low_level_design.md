# Low-Level Design Document — Customer Support Intelligence (Complaint RAG)

> Purpose: Internal reference describing how the application is structured and how its
> components interact at the code level. This complements the high-level `Readme.md`.
> Generated for future maintenance reference — keep in sync with code changes.

---

## 1. System Overview

A full-stack, container-ready web application that gives support-operations teams an
AI-assisted complaint triage and analytics workspace.

| Concern        | Technology                                            |
|----------------|-------------------------------------------------------|
| Frontend       | React 18 + Vite 5, vanilla inline CSS, Recharts, lucide-react |
| Backend        | FastAPI (ASGI) served by Uvicorn                      |
| Auth & Sessions| SQLite-backed users/sessions + bearer tokens          |
| Retrieval      | FAISS vector store + OpenAI embeddings                |
| Generation     | OpenAI `gpt-4o-mini` via LangChain LCEL chains       |
| Datastore      | SQLite file (`data/app.db`)                           |
| Knowledge base | JSON complaint records in `data/complaints/`          |
| Deployment     | Docker Compose (backend image + nginx-served frontend) |

---

## 2. Directory Layout

```
Build/
├── backend/
│   ├── app/
│   │   ├── main.py        # FastAPI app, routes, RAG pipeline, data seeding
│   │   ├── auth.py        # password verify, token create, session validate
│   │   └── database.py    # SQLite connection, schema, hashing, demo seed
│   └── requirements.txt   # backend runtime deps (incl. faiss-cpu)
├── frontend/
│   ├── src/
│   │   ├── App.jsx        # entire SPA (views, state, API client)
│   │   └── main.jsx       # React entry point
│   ├── index.html
│   ├── vite.config.js     # dev server :3000, /api proxy -> :8001
│   ├── Dockerfile         # node build -> nginx serve
│   └── nginx.conf         # static serve + /api proxy to backend
├── data/
│   ├── app.db             # SQLite (users, sessions, chats, messages, reset_tokens)
│   └── complaints/        # seeded complaint JSON records
├── src/
│   └── complaint_rag.py   # standalone TF-IDF RAG (Streamlit prototype, orphaned)
├── scripts/download_complaints.py
├── tests/test_rag.py      # unit tests for standalone RAG
├── docker-compose.yml
├── .dockerignore
├── .env.example
├── .gitignore
├── Readme.md
└── app.py                 # Streamlit prototype (orphaned, not in README runtime)
```

> Note: `app.py`, `src/complaint_rag.py`, `scripts/`, and `tests/` belong to an earlier
> TF-IDF Streamlit prototype. The shipped product is the FastAPI + React stack described here.

---

## 3. Backend (`backend/app`)

### 3.1 `database.py`

- `DB_PATH` = `<project_root>/data/app.db` (resolved via `parents[2]` from this file).
- `get_connection()` returns a `sqlite3.Connection` with `Row` row factory.
- `hash_password(pw)` → SHA-256 hex digest. **Not salted** (see Limitations).
- `init_db()` creates tables if missing:

  | Table          | Columns                                                       |
  |----------------|---------------------------------------------------------------|
  | `users`        | `id`, `email` UNIQUE, `password_hash`, `full_name`, `role`, `reset_token`, `reset_expiry` |
  | `sessions`     | `id`, `user_id`, `token` UNIQUE, `created_at`                 |
  | `chats`        | `id`, `user_id`, `title`, `created_at`                        |
  | `messages`     | `id`, `chat_id` FK→chats, `role`, `content`, `created_at`     |
  | `reset_tokens` | `id`, `email`, `token`, `created_at`                          |

- `seed_demo_user()` inserts `demo@support.ai` / `demo123` (full_name "Demo User",
  role `manager`) only if absent. Called at app import time in `main.py`.

### 3.2 `auth.py`

- `verify_password(pw, hash)` → `hash_password(pw) == hash`.
- `create_token()` → `secrets.token_urlsafe(24)`.
- `authenticate_user(email, pw)` → user dict or `None`.
- `create_session(user_id)` → inserts a session row and returns the token.
- `validate_session(token)` → user dict if token valid, else `None`.

### 3.3 `main.py`

Module-level side effects on import:
```python
init_db()          # create schema
seed_demo_user()   # ensure demo login exists
```
These run once when the module loads (i.e., at Uvicorn startup).

**CORS:** permissive (`allow_origins=["*"]`, credentials allowed).

**Auth helper `require_user(authorization)`:**
- No `Authorization` header → falls back to the demo user (`demo@support.ai`).
- `Bearer <token>` provided → validates via `validate_session`; on failure also falls
  back to the demo user. **This makes the API effectively open in demo mode** (see Limitations).

**Prompt templates** (`PROMPT_TEMPLATES`): keys `support`, `manager`, `analyst`,
each a LangChain `PromptTemplate` with `{question}` and `{context}`.

**Data loading:**
- `build_demo_dataset(count=200)` synthesizes complaint/solution records across 6
  topics (billing, delivery, product, subscription, support, refund).
- `seed_demo_data()` writes them to `data/complaints/complaint_*.json` only if the
  directory is empty.
- `load_documents()` → list of LangChain `Document`s with metadata `source` = filename.

### 3.4 API Endpoints

All JSON. Auth endpoints are public; everything else uses `require_user` (demo fallback).

| Method | Path                          | Auth | Purpose                                                      |
|--------|-------------------------------|------|--------------------------------------------------------------|
| GET    | `/health`                     | no   | Liveness probe (`{"status":"ok"}`).                          |
| POST   | `/login`                      | no   | Body `{email,password}` → `{access_token, token_type, user}`.|
| POST   | `/register`                   | no   | Body `{email,password,full_name,role}` → creates user + session, returns token + user. |
| POST   | `/forgot-password`            | no   | Body `{email}` → `{reset_token}` (demo returns token directly). |
| POST   | `/reset-password`             | no   | Body `{email,token,new_password}` → `{msg}`.                 |
| GET    | `/me`                         | yes* | Returns current user object.                                 |
| GET    | `/chats`                      | yes* | List chats for the user.                                     |
| POST   | `/chat`                       | yes* | Body `{title}` → creates chat, returns `{id,title}`.         |
| GET    | `/chat/{chat_id}/messages`    | yes* | Messages for a chat, ordered by id ASC.                      |
| POST   | `/chat/{chat_id}/message`     | yes* | Body `{role,content}` → persists a message.                 |
| GET    | `/templates`                  | no   | `{templates:["support","manager","analyst"]}`.               |
| POST   | `/ask`                        | yes* | Body `{question, template}` → RAG answer (see §4).          |
| POST   | `/upload`                     | yes* | Multipart JSON file → stored under `data/complaints/<name>/custom.json`. |

`* yes` = consumes `Authorization: Bearer <token>`, but falls back to demo user when
absent/invalid.

**Login/register response shape (consumed by frontend `App.jsx`):**
```json
{
  "access_token": "<token>",
  "token_type": "bearer",
  "user": { "email": "...", "full_name": "...", "role": "..." }
}
```

---

## 4. RAG Pipeline (`POST /ask`)

1. Validate `template ∈ {support, manager, analyst}` (else HTTP 400).
2. `load_documents()` — seeds + loads all complaint JSON into `Document`s.
3. If `OPENAI_API_KEY` is unset → return a fallback message plus the top-3 source
   filenames (no LLM call).
4. Otherwise:
   - `OpenAIEmbeddings(openai_api_key=...)` → `FAISS.from_documents(docs, embeddings)`.
   - Retriever with `k=5`; `get_relevant_documents(question)`.
   - Build `context` from retrieved docs; select prompt template.
   - `ChatOpenAI(model="gpt-4o-mini", temperature=0.2)`.
   - Chain: `prompt | llm | StrOutputParser()`.
   - Return `{answer, sources:[filenames]}`.

> `FAISS` and `OpenAIEmbeddings` are imported at module load in `main.py`; `faiss-cpu`
> must be installed (added to `backend/requirements.txt`) or `/ask` fails at runtime
> once a key is present.

---

## 5. Frontend (`frontend/src/App.jsx`)

Single-file SPA (no router). `API_URL = "/api"`.

### 5.1 State
- `view`: `'login' | 'register' | 'forgot' | 'reset' | 'dashboard' | 'assistant' | 'reports' | 'knowledge' | 'settings'`.
- `token`: bearer token from `localStorage` key `complaint-token`.
- `user`: current user object (gates the whole workspace UI).
- `justAuthed` (ref): prevents the session-restore `useEffect` from redundantly calling
  `/me` immediately after login/registration (avoids a redirect race).
- Forms: `loginForm`, `registerForm`, `forgotEmail`, `resetForm`.
- Conversation: `chatId`, `chats`, `messages`, `question`, `template`, `templates`.
- UI: `loading`, `error`, `registrationSuccess`, `forgotMessage`, `uploadMessage`.

### 5.2 Flows
- **Session restore:** on mount/`token` change, if not `justAuthed`, call `/me`;
  on success set `user` + `view='dashboard'` and load chats; on failure clear token.
- **Login / Register:** POST to `/login` or `/register`; on success store token,
  set `justAuthed=true`, go to dashboard. Register clears form, shows
  `registrationSuccess`, and returns to login.
- **Forgot / Reset password:** `/forgot-password` returns a demo token shown inline;
  `/reset-password` applies it and returns to login with a success message.
- **Assistant:** create conversation (`/chat`) → ask (`/ask`) → persist both user and
  assistant messages (`/chat/{id}/message`). Template chosen from `/templates`.
- **Knowledge base:** file upload (`/upload`) of complaint JSON.

### 5.3 Dev vs Prod
- Dev: Vite serves on `:3000` and proxies `/api` → `http://127.0.0.1:8001`.
- Prod (Docker): nginx serves built assets on `:80` and proxies `/api/` →
  `http://backend:8001/`.

---

## 6. Configuration

- `.env` (backend, host): `OPENAI_API_KEY=...`. Read by `main.py` via `os.getenv`.
  Passed into the container through Compose `env_file`.
- `backend/requirements.txt`: pinned-ish lower bounds; includes `faiss-cpu`.
- `frontend/vite.config.js`: dev proxy target (currently `127.0.0.1:8001`).

---

## 7. Running It

### Local
```powershell
# backend
.\.venv\Scripts\python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8001
# frontend
cd frontend; npm install; npm run dev   # http://localhost:3000
```
Demo login: `demo@support.ai` / `demo123`.

### Docker Compose
```powershell
Copy-Item .env.example .env   # set OPENAI_API_KEY
docker compose up --build     # frontend :3000 -> backend :8001
```
`data/` is mounted as a named volume `app-data` so the DB and corpus persist.

---

## 8. Known Limitations (for maintainers)

1. **No salt on password hashing** — `SHA-256(password)` only; vulnerable to rainbow
   tables. Prefer `passlib`/bcrypt.
2. **Demo auth fallback** — `require_user` returns the demo user when no/invalid token,
   so protected routes are effectively public. Remove the fallback for production.
3. **Reset token in HTTP response** — `/forgot-password` returns the token directly
   (acceptable for demo, not for production email flows).
4. **`reset_token`/`reset_expiry` columns in `users` are unused** — tokens live in the
   separate `reset_tokens` table.
5. **No pagination / ownership checks** on chat/message endpoints beyond `user_id` filter.
6. **Orphaned code** — `app.py`, `src/complaint_rag.py`, `scripts/`, `tests/` are a
   separate TF-IDF prototype and are not wired into the shipped app.
7. **No automated test coverage** for the FastAPI backend; only `tests/test_rag.py`
   covers the standalone RAG.

---

## 9. Change Log Reference

- Auth module added: `/register`, `/login` returning `access_token` + `user`.
- Password recovery: `/forgot-password`, `/reset-password`, `reset_tokens` table.
- Frontend views for register / forgot / reset wired; `justAuthed` ref added to fix a
  post-registration redirect race.
- Docker: `backend/Dockerfile`, `frontend/Dockerfile`, `frontend/nginx.conf`,
  `docker-compose.yml`, `.dockerignore`, `.env.example`, `.gitignore`.
- `faiss-cpu` added to `backend/requirements.txt` (runtime requirement for `/ask`).
