## Security Checklist (Recommended)

### ✅ Authentication

- Use token-based authentication (JWT) or session.
- Every request must include user identity.

### ✅ Authorization (Big one!)

- Check that the user is allowed to do the action.

Example rules:

Route | Rule
-- | --
create game | user is authenticated
join game | game phase is LOBBY + not full
start game | user is host
leave game | user is joined
lobby update | user is in lobby room
game board | user is player or spectator

### ✅ WebSocket

Right now, anyone can connect and listen to lobby updates.

You should enforce:

- only joined users can join lobby room

- only valid users can send lobby chat

#### Add userId validation to WebSocket

When a socket tries to join lobby, validate:

- game exists
- user is player or spectator
- if not → reject

#### Add guards to API routes

Example for /join, /start, /leave:

- verify userId belongs to requestor
- verify user is allowed



### ✅ Route Validation
- **Join Game**
    - game exists
    - phase is LOBBY
    - not full
    - user not already joined

- **Start Game**

    - user is host
    - enough players

- **Leave Game**

    - user is part of game

