###📌 WebSocket Documentation (Channels & Events)
## ✅ Overview

We use one WebSocket gateway (WsGateway) to handle multiplayer events.

Clients connect and join different rooms (channels) depending on the action:

- Lobby room: lobby:<gameId>
- Game room: game:<gameId>
- General list room (Join/spectate): multiplayerList

## 🧩 Rooms / Channels
### lobby:<gameId>

Used for:

- lobby updates (players join/leave)
- chat messages inside lobby
- host actions (start game)

**Client events (emit → server)**
Event | Payload | Description
-- | -- | --
joinLobby | { gameId, userId } | Join lobby room
leaveLobby | { gameId, userId } | Leave lobby room
lobbyMessage | { gameId, userId, message } | Send chat message
startGame | { gameId, userId } | Host starts game

**Server events (emit → client)**

Event | Payload | Description
-- | -- | --
lobbyUpdate | { gameId, host, players, maxPlayers, phase } | Lobby state changed
lobbyMessage | { userId, message, timestamp } | New chat message

### game:<gameId>

Used for:

- live game updates
- player movement & actions

**Client events (emit → server)**
Event | Payload | Description
-- | -- | --
joinGame | { gameId, userId } | Join game room
move | { gameId, userId, direction } | Player movement (future)

**Server events (emit → client)**

Event | Payload | Description
-- | -- | --
gameUpdate | { game state } | Updated game state

### multiplayerList

**When a player joins lobby**

- Client emits joinLobby
- Server adds socket to lobby:<gameId>
- Server sends lobbyUpdate to everyone in room

**When a player leaves lobby**

- Client emits leaveLobby
- Server removes socket from lobby:<gameId>
- Server sends lobbyUpdate

**When game starts**

- Host emits startGame
- Server changes game state to PLAY
- Server emits lobbyUpdate + gameUpdate
- Clients navigate to /game/:gameId




