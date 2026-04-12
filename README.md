# SketchRoom — Real-Time Collaborative Whiteboard

> Two people. One canvas. Zero lag.  
> Draw together from anywhere using a shared room code.

---

## What It Does

SketchRoom lets two or more users join a shared whiteboard room via a 6-character code and draw simultaneously in real time. Every stroke appears on the other person's screen within milliseconds — no refresh, no delay, no polling.

Built with a Java Spring Boot backend and a React frontend, it demonstrates real-time distributed systems, WebSocket protocol design, Redis caching patterns, and full production deployment.

---

## Live Demo

| Service | URL |
|---|---|
| Frontend | `https://sketchroom.vercel.app` |
| Backend API | `https://sketchroom-backend-production.up.railway.app` |
| Health Check | `GET /api/rooms/health` → `OK` |

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Backend | Java 17 + Spring Boot 3.2 | Industry-standard, strong WebSocket support, JPA integration |
| Real-time | WebSocket + STOMP | Bidirectional persistent connection, pub/sub topic routing |
| Database | PostgreSQL | Persistent room storage, canvas snapshots for late joiners |
| Cache | Redis | High-frequency draw event buffering, session membership tracking |
| Frontend | React + TypeScript (Lovable) | Type-safe, component-based UI |
| WS Client | @stomp/stompjs | STOMP client matching Spring's broker protocol |
| Deploy (BE) | Railway + Docker | Auto-deploy from GitHub, managed Postgres + Redis |
| Deploy (FE) | Vercel | Zero-config React deployment |
| Container | Docker (multi-stage build) | 180MB final image vs 600MB single-stage |

---

## Architecture

```
Browser A (React)                    Browser B (React)
     │                                      │
     │  POST /api/rooms/join                │
     │─────────────────────────────► Spring Boot (Railway)
     │                                      │
     │  WS: CONNECT /ws/websocket           │
     │─────────────────────────────►        │◄──────────────────
     │                                      │
     │  SEND /app/draw/ABC123               │
     │  {x, y, prevX, prevY, color}         │
     │─────────────────────────────►        │
     │                               ┌──────┴──────┐
     │                               │  DrawingController  │
     │                               │  broadcasts to      │
     │                               │  /topic/room/ABC123 │
     │                               └──────┬──────┘
     │                                      │
     │◄─────────────── Draw event ──────────┤
     │   render on canvas                   │  render on canvas
```

---

## Core Design Decisions

### Why WebSocket over HTTP polling?

HTTP polling has the client ask "any updates?" every N milliseconds — wasteful, adds latency proportional to the interval, and hammers the server. WebSocket keeps a persistent TCP connection open so the server pushes data the instant it arrives. For a drawing app where users emit 20–30 events/second, this difference is the entire user experience.

### Why STOMP over raw WebSocket?

Raw WebSocket gives you a pipe — you have to build routing yourself. STOMP adds a publish/subscribe layer: clients subscribe to named topics (`/topic/room/ABC123`) and send to named destinations (`/app/draw/ABC123`). Spring's message broker handles the routing. This makes the code clean and the mental model simple.

### Why Redis for draw events?

Drawing generates ~20–30 events/second per user. Writing each directly to PostgreSQL would create thousands of DB writes per minute under load. Instead:

1. Each draw event is appended to a Redis List in microseconds
2. A `@Scheduled` task flushes the buffer to PostgreSQL every 30 seconds
3. PostgreSQL gets one calm batch write instead of thousands of individual inserts

This is called **write-behind caching** — a standard pattern in high-write production systems.

### Why save canvas snapshots to PostgreSQL?

If User A joins a room 10 minutes after User B has been drawing, A needs to see the existing canvas. The snapshot (stored as a JSON array of DrawEvents) is sent to the joiner before they're connected to the live WebSocket stream. They replay all historical events, then seamlessly receive new live events.

### Why exclude 0, O, 1, I, L from room codes?

Visual ambiguity. When someone reads a code off a screen and types it manually, `0` and `O` are indistinguishable, as are `1`, `I`, and `l`. The character set `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` removes all ambiguous characters. Small detail — meaningful UX.

---

## Project Structure

```
sketchroom-backend/
├── config/
│   ├── WebSocketConfig.java        # STOMP broker + SockJS endpoint
│   ├── CorsConfig.java             # Cross-origin for Vercel frontend
│   ├── RedisConfig.java            # Lettuce connection + string serialization
│   └── WebSocketEventListener.java # Session connect/disconnect lifecycle
├── controller/
│   ├── RoomController.java         # POST /api/rooms, POST /api/rooms/join
│   └── DrawingController.java      # @MessageMapping draw/clear/join
├── service/
│   └── RoomService.java            # Room creation, session tracking, snapshots
├── model/
│   └── Room.java                   # JPA entity → PostgreSQL rooms table
├── repository/
│   └── RoomRepository.java         # Spring Data derived queries
└── dto/
    ├── DrawEvent.java              # Mirrors TypeScript DrawEvent interface exactly
    └── RoomDtos.java               # Request/response shapes for REST API
```

---

## API Reference

### REST Endpoints

```
POST /api/rooms
→ Creates a new room
← { roomCode: "XK92AB", wsUrl: "wss://...", connectedUsers: 0 }

POST /api/rooms/join
→ Body: { "roomCode": "XK92AB" }
← { roomCode, wsUrl, canvasSnapshot, connectedUsers, success }

GET /api/rooms/{roomCode}/users
← { connectedUsers: 2 }

GET /api/rooms/health
← "OK"
```

### WebSocket Topics (STOMP)

```
Client → Server:
  SEND /app/draw/{roomKey}     # DrawEvent payload
  SEND /app/clear/{roomKey}    # Clear canvas
  SEND /app/join/{roomKey}     # Announce presence

Server → Client:
  /topic/room/{roomKey}        # Draw + clear events broadcast
  /topic/room/{roomKey}/users  # { connectedUsers: N }
```

---

## Running Locally

**Prerequisites:** Java 17+, Maven, Docker Desktop

```bash
# 1. Start PostgreSQL and Redis
docker-compose up db redis -d

# 2. Run Spring Boot
./mvnw spring-boot:run

# 3. In a separate terminal, run the frontend
cd sketchroom-frontend
npm install && npm run dev
```

Backend: `http://localhost:8080`  
Frontend: `http://localhost:5173`

Open two browser windows, create a room in one, join with the code in the other. Draw.

---

## Docker

Multi-stage build keeps the final image at ~180MB.

```dockerfile
# Stage 1: Build (Maven + JDK 17) → ~600MB
FROM maven:3.9.6-eclipse-temurin-17 AS build
...

# Stage 2: Run (JRE only) → ~180MB
FROM eclipse-temurin:17-jre-alpine
COPY --from=build /app/target/*.jar app.jar
ENTRYPOINT ["java", "-Xmx256m", "-jar", "/app/app.jar"]
```

---

## Environment Variables

| Variable | Description | Example |
|---|---|---|
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC URL | `jdbc:postgresql://host:5432/railway` |
| `SPRING_DATASOURCE_USERNAME` | DB username | `postgres` |
| `SPRING_DATASOURCE_PASSWORD` | DB password | `••••••••` |
| `REDIS_URL` | Redis connection URL | `redis://default:pass@host:6379` |
| `WS_URL` | Public WebSocket URL returned to clients | `wss://your-backend.railway.app/ws` |
| `CORS_ORIGINS` | Allowed frontend origin | `https://your-app.vercel.app` |

---

## What I'd Add Next

- **Authentication** — JWT-based login so rooms can be private and persistent across sessions
- **Touch support** — Mobile drawing via pointer events
- **Undo/redo sync** — Currently undo is local only; syncing it requires a shared event log with inverse operations
- **Cursor presence** — Show each user's cursor position in real time (separate low-frequency topic)
- **Room persistence** — Let users save and revisit named boards

---

## Key Concepts Demonstrated

- Real-time bidirectional communication via **WebSocket + STOMP**
- **Write-behind caching** with Redis and periodic PostgreSQL flush
- **JPA entity lifecycle hooks** (`@PrePersist`) for automatic timestamp management
- **Spring Data derived queries** — no SQL written manually
- **Constructor injection** over field injection for testable, clean Spring components
- **Multi-stage Docker builds** for minimal production image size
- **Environment-based configuration** — same codebase runs locally and in production

---

*Built with Spring Boot 3.2 · React 18 · PostgreSQL 15 · Redis 7 · Docker · Railway · Vercel*
