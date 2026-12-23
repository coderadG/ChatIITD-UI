# ChatIITD UI

React frontend for ChatIITD, a chat assistant for IIT Delhi academic-rule and course questions.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)

Built by a team of IIT Delhi students. This repository is a fork of the team's frontend at [KeshavBansal0122/ChatIITD-UI](https://github.com/KeshavBansal0122/ChatIITD-UI). The matching backend is [ChatIITD-backend](https://github.com/coderadG/ChatIITD-backend).

This snapshot is the early Google-sign-in UI. The upstream repository later moved to a different auth and chat stack; the behaviour documented here is what this tree actually implements.

## Context

IIT Delhi academic information lives in long PDFs: rules, the Courses of Study, and programme curricula. ChatIITD lets a signed-in student ask those questions in a chat window. This repository is the browser client. Retrieval, the language-model agent, and persistence live in the backend.

## Overview

The app is a Vite + React single-page application. Unauthenticated visitors see a Google sign-in screen. After the backend accepts the Google ID token, the UI stores the returned access token and shows a two-pane chat layout: a sidebar of conversations and a message thread.

The client talks to the backend over REST. It does not call a vector database or an LLM directly.

## Features

- Google sign-in through `@react-oauth/google` (button and One Tap)
- Session restore from `localStorage` (`access_token`)
- List existing chats and create a new chat
- Load message history for the selected chat
- Send a user message and append the assistant reply returned by the API
- Optimistic send: the typed message appears immediately, and is rolled back if the request fails
- Logout that clears the in-memory token and `localStorage`

## Architecture

```mermaid
flowchart LR
    User[Browser] --> Login[Login screen]
    Login -- "Google ID token" --> G[Google Identity]
    Login -- "POST /auth/login" --> API[ChatIITD backend]
    API -- "access_token" --> Auth[AuthContext]
    Auth --> Store[(localStorage)]
    Auth --> Sidebar[ChatSidebar]
    Auth --> Thread[ChatInterface]
    Sidebar -- "GET /chats, POST /chats" --> API
    Thread -- "GET/POST /chats/:id/messages" --> API
```

### Auth flow

1. `AuthProvider` reads `VITE_GOOGLE_CLIENT_ID`. If it is missing, the app shows a configuration error and does not render the chat UI.
2. `Login` obtains a Google credential (`id_token`) and calls `loginWithGoogle`.
3. The client `POST`s `{ "id_token": "<google id token>" }` to `{VITE_API_BASE_URL}/auth/login`.
4. On success it stores `access_token` in React state and in `localStorage`.
5. Later API calls send `Authorization: Bearer <access_token>`.
6. Logout removes the token from memory and `localStorage`. The client does not call a backend logout endpoint, and it does not check token expiry.

### Backend API used by this UI

Base URL: `VITE_API_BASE_URL`. Chat routes require the bearer token.

| Method | Path | Auth | Used by | Purpose |
|---|---|---|---|---|
| POST | `/auth/login` | No | `AuthContext` | Exchange a Google ID token for `access_token` |
| GET | `/chats` | Yes | `ChatSidebar` | List the signed-in user's chats |
| POST | `/chats` | Yes | `ChatSidebar` | Create a chat; body is `{ "title": null }` |
| GET | `/chats/{chat_id}` | Yes | `api.ts` only | Fetch one chat; defined, not called by the UI |
| GET | `/chats/{chat_id}/messages` | Yes | `ChatInterface` | Load messages for the selected chat |
| POST | `/chats/{chat_id}/messages` | Yes | `ChatInterface` | Send `{ "content": "..." }` and receive the assistant message |

Expected chat objects have `id`, `user_id`, `title`, and `created_at`. Expected messages have `id`, `chat_id`, `sender` (`user` or `assistant`), `content`, and `created_at`.

## Project structure

```text
.
├── index.html
├── package.json
├── vite.config.ts
├── tailwind.config.js
├── .env.example
└── src/
    ├── main.tsx                 # React root
    ├── App.tsx                  # Auth gate, sidebar + thread layout
    ├── index.css                # Tailwind entry
    ├── components/
    │   ├── Login.tsx            # Google sign-in screen
    │   ├── ChatSidebar.tsx      # Chat list, new chat, logout
    │   └── ChatInterface.tsx    # Message list and composer
    ├── contexts/
    │   └── AuthContext.tsx      # Google provider, token state, login/logout
    └── services/
        └── api.ts               # REST client for chats and messages
```

## Getting started

### Prerequisites

- Node.js 18 or later and npm
- A running [ChatIITD backend](https://github.com/coderadG/ChatIITD-backend) whose login route accepts a Google ID token
- A Google OAuth 2.0 Web client ID, with this app's origin listed as an authorized JavaScript origin

### Environment variables

Copy `.env.example` to `.env` and fill in the values. Vite exposes only variables prefixed with `VITE_`. Restart the dev server after changing them.

| Variable | Required | Purpose |
|---|---|---|
| `VITE_API_BASE_URL` | Yes | Backend origin, for example the URL documented by the backend README |
| `VITE_GOOGLE_CLIENT_ID` | Yes | Google OAuth Web client ID |

No API keys or client secrets belong in this frontend. The Google client ID is a public identifier.

### Commands

```bash
npm ci
cp .env.example .env
# edit .env: set VITE_API_BASE_URL and VITE_GOOGLE_CLIENT_ID
npm run dev
```

Other scripts:

```bash
npm run build      # production bundle in dist/
npm run preview    # serve the production bundle
npm run lint       # ESLint
npm run typecheck  # tsc --noEmit
```

`npm run dev` uses Vite's default port 5173 unless that port is taken.

## Known limitations in this snapshot

- `index.html` references `/vite.svg`, and this tree has no `public/` directory, so the favicon request 404s.
- Failed chat or message requests are written to the console; the UI does not show an error banner.
- `AuthContext` records a login error string that the login screen does not display; `Login` shows its own failure message instead.
- The layout is a fixed-width sidebar beside the thread and is not adapted for small screens.
- `@supabase/supabase-js` is listed in `package.json` and is unused by `src/`.
- After a successful send, the optimistic user message is kept with the assistant message's `id`.

## Team

Built by a team of IIT Delhi students. The original commit in this fork is from Keshav Bansal ([KeshavBansal0122](https://github.com/KeshavBansal0122)). Later work on the upstream frontend includes commits from Devansh Kandpal ([0xDevansh](https://github.com/0xDevansh)). Radhika Goel ([coderadG](https://github.com/coderadG)) maintains this fork.

## Tech stack

| Area | Technologies |
|---|---|
| UI | React 18, TypeScript, Tailwind CSS, lucide-react |
| Auth | `@react-oauth/google`, backend-issued bearer token |
| HTTP | `fetch` against `VITE_API_BASE_URL` |
| Tooling | Vite 5, ESLint, npm |
