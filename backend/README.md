# Backend — La Plata Vive

Elixir/Phoenix application powering the La Plata Vive platform. Handles real-time communication via Phoenix Channels, game logic, user authentication, and the PostgreSQL database.

## Tech

- **Elixir ~> 1.20** (using the new gradual type system)
- **Phoenix ~> 1.8** with Bandit as the HTTP server
- **PostgreSQL** via Ecto
- **Phoenix Channels** for WebSocket-based real-time features

## Setup

```bash
# Install dependencies and set up the database
mix setup

# Start the server
mix phx.server

# Or inside an interactive Elixir shell
iex -S mix phx.server
```

The API and channel server will be available at `http://localhost:4000`.

## Environment

Copy your environment config and fill in the database credentials:

```bash
cp config/dev.exs.example config/dev.exs  # if applicable
```

Required env vars for production:
- `DATABASE_URL` — PostgreSQL connection string
- `SECRET_KEY_BASE` — Phoenix secret (generate with `mix phx.gen.secret`)
- `PHX_HOST` — production hostname

## Project Structure

```
lib/
├── backend/          # Business logic, contexts, schemas
└── backend_web/      # Phoenix router, controllers, channels, sockets
```

## Real-time Architecture

Phoenix Channels are the backbone of all real-time features. The frontend connects via WebSocket and joins topic-scoped channels:

- `room:<id>` — chat room messaging
- `trivia:<game_id>` — live trivia game state and scoring
- `presence` — online user tracking per room

## Useful Commands

```bash
# Run tests
mix test

# Run pre-commit checks (compile, format, test)
mix precommit

# Reset the database
mix ecto.reset

# Open a database console
mix ecto.gen.migration <name>
```

## Learn More

- [Phoenix Framework](https://www.phoenixframework.org/)
- [Phoenix Channels](https://hexdocs.pm/phoenix/channels.html)
- [Elixir Forum](https://elixirforum.com/c/phoenix-forum)
