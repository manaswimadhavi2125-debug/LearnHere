# MentorLink – One-to-One Mentor–Student Platform

A real-time mentoring platform built with **FastAPI (Python)** and **Next.js (React + TypeScript + Tailwind)**.
A student requests a session, the mentor accepts it, and both join a room with a **shared Monaco code editor, live chat and WebRTC video**.

## Features
| Feature | Implementation |
|---|---|
| Roles & authentication | Student / Mentor accounts, JWT, Argon2 password hashing |
| Mentor directory | `GET /mentors` |
| Session management | Request, accept, reject, cancel, end (`PATCH /sessions/{id}/accept\|reject\|cancel\|complete`) |
| Shared code editor | Monaco editor synced over a FastAPI WebSocket room, Python / JavaScript / TypeScript, throttled last-write-wins, code persisted per session |
| Chat | Persisted messages (`messages` table), delivered live over WebSocket, history via REST |
| Video | WebRTC peer-to-peer; FastAPI WebSocket does signaling (SDP + ICE); mute, camera, screen share, join/leave |
| Integration | One session room page combines editor + chat + video; reconnect handling |
| Deployment | `render.yaml` (API + PostgreSQL + web) |

## Architecture
```
Next.js (browser) ──REST──► FastAPI ──SQLAlchemy──► PostgreSQL
        │  ▲
        └──┴── WebSocket /ws/session/{id}?token=JWT  (code · chat · signaling)
Browser A ◄══ WebRTC audio/video (peer-to-peer) ══► Browser B
```
Only the two participants of an **accepted** session can join its WebSocket room (JWT verified on connect).

### WebSocket protocol (`/ws/session/{session_id}`)
Client → server: `code`, `chat`, `signal` (offer/answer/candidate), `video-ready`, `video-leave`.
Server → client: `init`, `code`, `chat`, `peer-joined`, `peer-left`, `signal`, `video-ready`, `video-leave`, `error`.

## Database (ER)
`users(id, name, email, hashed_password, role, bio)` 1—* `mentoring_sessions(id, topic, scheduled_at, status, mentor_id, student_id)`
`mentoring_sessions` 1—* `messages(id, session_id, sender_id, content, created_at)`
`mentoring_sessions` 1—1 `code_snapshots(id, session_id, code, language, updated_at)`
Session status: `requested → accepted → completed`, or `rejected` / `cancelled`.

## Run locally
```bash
# backend
cd backend
python -m venv .venv && .venv\Scripts\activate      # Windows (use source .venv/bin/activate on macOS/Linux)
pip install -r requirements.txt
uvicorn app.main:app --reload                       # http://127.0.0.1:8000/docs

# frontend (new terminal)
cd frontend
copy .env.local.example .env.local                  # NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
npm install
npm run dev                                         # http://localhost:3000
```

## Test
```bash
cd backend
pip install -r requirements.txt -r requirements-dev.txt
python tests/test_e2e.py     # auth, roles, sessions, chat, editor sync, signaling, access control
```

## Deploy
Push to GitHub and create a Render **Blueprint** from `render.yaml`. Set `NEXT_PUBLIC_API_URL` on the web service to the API URL
(no trailing slash) and `CORS_ORIGINS` on the API to the web URL.

## Known limitations
- Video uses a public STUN server only; some strict networks need a TURN server.
- Editor sync is last-write-wins (no cursor sync); code execution is not included.
- The WebSocket room manager is in-memory (single API instance; Redis pub/sub would be needed to scale out).
