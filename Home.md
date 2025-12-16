## Project Architecture Overview
```mermaid
flowchart LR

    %% ==== CLIENT LAYER ====
    subgraph Client
        CTitle["**Frontend (React)**"]
        UI[Browser UI]
        WSClient[WebSocket Client]
        APIClient[REST API Client]
    end

    %% ==== NGINX LAYER ====
    subgraph NGINX
        NTitle["**Reverse Proxy (Nginx)**"]
        Static[Static File Server]
        NREST[REST Router]
        NWS[WebSocket Router]
    end

    %% ==== BACKEND LAYER ====
    subgraph Backend
        BTitle["**Backend (NestJS / Express)**"]
        REST[REST Controllers]
        WS[WebSocket Gateway]
        Logic[Game Logic Services]
        Auth[Authentication & authorization]
    end

    %% ==== DATABASE ====
    DB[(PostgreSQL)]
    
    %% ==== CONNECTIONS ====
    UI -->|GET /static| Static
    APIClient -->|REST /api/*| NREST --> REST
    WSClient -->|WS /ws| NWS --> WS
    REST --> DB
    WS --> DB
```

Our Transcendence project is built as a modern full-stack web application featuring a real-time social-deduction multiplayer game.

- Frontend — React (JavaScript)

- Backend — NestJS running on Express (JavaScript)

- Database — PostgreSQL

- Reverse Proxy — Nginx

The system is containerized using Docker and orchestrated via docker-compose.

### Reverse Proxy Layer — Nginx

Nginx sits in front of all services and serves as the public entrypoint.

- Reverse Proxy

    - Routes API requests (/api/*) to the backend (NestJS).

    - Routes WebSocket connections (/ws/*) to the backend WebSocket gateway.

- Static File Hosting

    - Serves the compiled frontend (React build/ directory).

- Security & Networking

    - Handles HTTPS termination (SSL certificates).

    - Adds security headers.

    - Hides internal containers from the public internet.

- Performance

    - Caching, compression, connection handling.

### Backend Layer — NestJS (Express)

NestJS handles everything related to application logic.

Backend Responsibilities

- REST API

    - Authentication & authorization

    - User profiles

    - Matchmaking

    - Game state API

- WebSockets (Real-time)

    - Live game communication

    - Player events (join, leave, update)

    - Game synchronization

- Game Logic

    - Game rules

    - Match lifecycle

    - Game features

- Database Access

    - PostgreSQL ORM layer (Prisma / TypeORM)

    - Data validation & persistence

### Frontend Layer — React

A React single-page application (SPA) rendered in the browser.

- UI for login, profiles, matchmaking, and live game screen

- Consumes API routes /api/* via NGINX

- Maintains WebSocket connection /ws/* for real-time updates

- Renders the interactive game board and animations

- Manages game state from backend events

Build output (/build) is served by NGINX, not the backend.

### Database Layer — PostgreSQL

PostgreSQL stores all persistent application data:

- Users & authentication

- Game sessions & history

- Player statistics

- Matchmaking queues

- Game interactions?