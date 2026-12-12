<div align="center">

# Logue

**A real-time collaborative screenplay editor.**

Write a script together, like Google Docs for screenwriters: live cursors, roles and permissions, screenplay shortcuts and one-click export to Word.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Yjs](https://img.shields.io/badge/Yjs-CRDT-F7DF1E)
![TipTap](https://img.shields.io/badge/TipTap-editor-000000)
![Express](https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Prisma-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)

<!-- Add a screenshot of two windows editing the same script: docs/screenshots/01-editor.png -->
<!-- <img src="docs/screenshots/01-editor.png" alt="Two collaborators editing the same scene" width="820"/> -->

<!-- Demo GIF: two browser windows side by side, typing in one shows in the other. Save as docs/demo.gif -->
<!-- ![Logue demo](docs/demo.gif) -->

</div>

---

## Features

- **Live co-editing.** Several people edit the same script at once. Changes merge automatically with Yjs CRDTs, so there are no conflicts to resolve.
- **Presence.** Remote cursors, collaborator avatars, a live count and toasts when someone joins or leaves.
- **Screenplay shortcuts.** Type `\scene`, `\dialogue` or `\action` at the start of a line and press Enter to insert a formatted block.
- **Rich text.** Bold, italic, underline, strike, code blocks, lists, quotes and font sizes, built on TipTap.
- **Sharing and roles.** Owners invite collaborators by email as Editor, Commenter or Viewer, and can change or remove them.
- **Autosave.** Snapshots are saved to Postgres in the background and reloaded on refresh.
- **Export.** Download the current draft as a `.docx` Word file.
- **Google sign-in** with server-side sessions.

## Architecture

```text
 Browser (React + TipTap + Yjs)
     │  REST: documents, members, snapshots          │  WebSocket: live edits + presence
     ▼                                               ▼
 backend/  (Express + Prisma)  ◄── snapshots ───  collaborative-server/  (y-websocket)
     │
     ▼
 PostgreSQL
```

| Service | Folder | Default port |
|---|---|---|
| REST API: auth, documents, members, snapshots | `backend/` | 4000 |
| Real-time sync over WebSockets | `collaborative-server/` | 1234 |
| Editor UI (Vite) | `frontend/` | 5173 |

## Run it locally

### Quick start with Docker

```sh
cd docker
docker compose up --build
```

Set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `SESSION_SECRET` in your shell first, for Google sign-in.

### Or run each service

**1. Database**

```sh
docker run --name logue-postgres \
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=logue \
  -p 5432:5432 -d postgres:16-alpine
```

**2. Backend API**

```sh
cd backend
npm install
# create .env with DATABASE_URL, GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET,
# GOOGLE_REDIRECT_URI, SESSION_SECRET and APP_BASE_URL
npm run prisma:migrate
npm start                  # http://localhost:4000
```

**3. Collaboration server**

```sh
cd collaborative-server
npm install
BACKEND_URL=http://localhost:4000 npm start   # ws://localhost:1234
```

**4. Frontend**

```sh
cd frontend
npm install
echo "VITE_BACKEND_URL=http://localhost:4000" > .env.local
echo "VITE_COLLAB_SERVER_URL=ws://localhost:1234" >> .env.local
npm run dev                # http://localhost:5173
```

Open the frontend in two windows, open the same document and type in one: the other updates live.

## API

| Method | Route | Purpose |
|---|---|---|
| GET | `/health` | Status check with a database ping |
| GET, POST | `/documents` | List or create documents |
| GET, PATCH, DELETE | `/documents/:id` | Read, rename or delete a document |
| GET, PUT | `/documents/:id/snapshot` | Load or save the Yjs snapshot |
| GET, POST | `/documents/:id/members` | List or invite collaborators |
| PATCH, DELETE | `/documents/:id/members/:memberId` | Change a role or remove someone |

## Tech

React 19, Vite, TipTap, Yjs and y-websocket, Express, Prisma, PostgreSQL, Google OAuth, the `docx` library and Docker Compose.
