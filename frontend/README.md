# Frontend — La Plata Vive

Svelte 5 SPA for the La Plata Vive platform. Connects to the Phoenix backend via REST and WebSocket (Phoenix Channels) to power the real-time chat, trivia, and community games.

## Tech

- **Svelte 5** with TypeScript
- **Vite** for bundling and dev server
- **Bun** as the package manager
- **Phoenix Channels JS client** for WebSocket communication

## Setup

```bash
bun install
bun run dev
```

The app runs at `http://localhost:5173`. Make sure the Phoenix backend is running at `http://localhost:4000`.

## Available Scripts

```bash
bun run dev       # Start development server with HMR
bun run build     # Build for production (outputs to dist/)
bun run preview   # Preview the production build locally
bun run check     # Type-check with svelte-check
```

## Project Structure

```
src/
├── lib/           # Shared components, stores, utilities
├── App.svelte     # Root component and router
└── main.ts        # Entry point
```

## Real-time Connection

The app uses the official `phoenix` JS package to connect to Phoenix Channels:

```ts
import { Socket } from 'phoenix'

const socket = new Socket('ws://localhost:4000/socket', {
  params: { token: userToken }
})

socket.connect()

const channel = socket.channel('room:lobby', {})
channel.join()
```

Each feature (chat rooms, trivia, games) joins its own channel topic and reacts to server push events.

## No SSR

This is a pure client-side SPA — no server-side rendering. The Phoenix backend is the only server. All routing is handled client-side.
