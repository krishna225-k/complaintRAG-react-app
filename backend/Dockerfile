FROM python:3.13-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

# Build tooling for compiling wheels (e.g. faiss-cpu, numpy)
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY backend/requirements.txt ./backend/requirements.txt
RUN pip install --no-cache-dir -r backend/requirements.txt

# Copy the whole project so backend/app and the data directory align
# (backend/app/main.py -> parents[2] resolves to /app, matching /app/data)
COPY . .

EXPOSE 8001

CMD ["sh", "-c", "python -m uvicorn backend.app.main:app --host 0.0.0.0 --port 8001"]
