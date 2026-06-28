# La Plata Vive

A revival of the classic **Terra** chat platform from the early 2000s — specifically the *La Plata Vive* community hub where people from the city of La Plata, Argentina connected in real time: chatting, playing trivia, and competing in mini-games.

## What is this?

In the 2000s, Terra hosted a real-time chat called **La Plata Vive** — a meeting point for the people of La Plata. Users could jump into chat rooms, play trivia against each other, and participate in various community games. This project brings that experience back with modern technology.

## Stack

| Layer | Technology |
|---|---|
| Frontend | Svelte 5 + TypeScript + Vite |
| Backend | Elixir + Phoenix |
| Real-time | Phoenix Channels (WebSockets) |
| Database | PostgreSQL |

## Project Structure

```
laplatavive/
├── frontend/   # Svelte SPA — chat UI, trivia, games
└── backend/    # Phoenix — channels, game logic, auth, API
```

## Getting Started

**Backend:**
```bash
cd backend
mix setup
mix phx.server
```

**Frontend:**
```bash
cd frontend
bun install
bun run dev
```

The frontend runs on `http://localhost:5173` and connects to the Phoenix backend at `http://localhost:4000`.

## Features (planned)

- Real-time chat rooms
- User registration and profiles
- Trivia game with live scoring
- Community games and mini-games
- City of La Plata themed rooms and events
