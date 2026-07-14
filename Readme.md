# Customer Support Intelligence (Complaint RAG)

This project is an end-to-end Customer Support Intelligence application. It provides support operations teams with AI-assisted complaint triage, resolution playbooks, and executive reporting.

---

## 🏛️ Application Architecture

- **Frontend**: A React application built with Vite and stylized with Tailwind/Vanilla CSS.
- **Backend**: A FastAPI server that implements a RAG (Retrieval-Augmented Generation) system for querying local customer complaints.
- **Database & Retrieval**:
  - SQLite database for users, sessions, chats, and messages history (`data/app.db`).
  - FAISS Vector Store + OpenAI Embeddings for semantic complaint retrieval.

---

## 🚀 How to Run the Application

To run the application locally, you must start both the **FastAPI Backend Server** and the **Vite Frontend Server**.

### 1. Start the Backend API Server

The backend runs using the local Python virtual environment (`.venv`).

1. Open a terminal in the root directory: `e:\Python_scripts\GenAI-LLMs-codes\edukron-coures\end-to-end\Build`
2. Activate your virtual environment and start the FastAPI server on port `8001` (to avoid local port `8000` conflicts):
   ```powershell
   .\.venv\Scripts\python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8001
   ```
3. The API documentation will be available at: [http://127.0.0.1:8001/docs](http://127.0.0.1:8001/docs)

### 2. Start the Frontend React App

1. Open a terminal in the `frontend` folder: `e:\Python_scripts\GenAI-LLMs-codes\edukron-coures\end-to-end\Build\frontend`
2. Start the Vite development server:
   ```bash
   npm run dev
   ```
3. The application is served locally at: [http://localhost:3000](http://localhost:3000)

---

## 🔑 Login Credentials

Use the following seeded credentials to log into the Support Operations Console:

* **Email**: `demo@support.ai`
* **Password**: `demo123`

---

## ⚙️ Configuration & Ports

- **Vite Proxy**: The frontend proxies `/api` calls directly to the backend. This is configured in `frontend/vite.config.js`:
  ```javascript
  proxy: {
    '/api': {
      target: 'http://127.0.0.1:8001', // Changed from 8000 due to local conflicts
      changeOrigin: true,
      rewrite: (path) => path.replace(/^\/api/, ''),
    }
  }
  ```
- **OpenAI Key**: The AI complaint assistant requires an OpenAI API key. Ensure `OPENAI_API_KEY` is configured in your environment or a `.env` file in the backend directory.

---

## 🐳 Running with Docker Compose

This runs the whole stack in isolated containers: a FastAPI backend (uvicorn on `8001`) and an Nginx-served React frontend (`3000` → `80`) that proxies `/api` to the backend.

### 1. Configure the environment

Copy the example env file and add your OpenAI key (used by the backend container):

```powershell
Copy-Item .env.example .env
# then edit .env and set OPENAI_API_KEY=...
```

### 2. Build and start

```powershell
docker compose up --build
```

- Frontend: http://localhost:3000
- Backend API docs: http://localhost:8001/docs
- Health check: http://localhost:8001/health

### 3. Notes

- The SQLite database and complaint corpus live in a named volume `app-data` mounted at `/app/data`, so they persist across container restarts. On first run the backend seeds the demo user (`demo@support.ai` / `demo123`) and the demo complaint dataset.
- To run only the stack without the API key, the assistant still responds but returns a "key not configured" message.
- Stop and remove containers with `docker compose down`. To also wipe the database volume, use `docker compose down -v`.
- If you already run a local backend on port `8001` (or frontend on `3000`), stop those first to avoid port conflicts.
