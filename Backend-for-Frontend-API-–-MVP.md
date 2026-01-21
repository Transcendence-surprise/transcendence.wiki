## Game Backend API – MVP

#### Controllers define URLs
#### Services define behavior
#### Logic defines rules


```mermaid
flowchart TD
    A[HTTP Request<br/>POST /game/move] --> B[GameController<br/>Routes & DTOs]
    B --> C[EngineService<br/>Game orchestration]
    C --> D[processTurn<br/>engine.service.ts]
    D --> E[Game logic<br/>applyBoardAction / applyMoveAction]
    E --> D
    D --> C
    C --> B
    B --> F[HTTP Response<br/>ok true or error]
```

#### Blocks meaning (mapped to code)

Controller → Service → Engine → Logic

Diagram | Your code
-- | --
HTTP Request | curl / frontend fetch
GameController | controllers/game.controller.ts
EngineService | services/engine.service.nest.ts
processTurn | engine.service.ts (pure function)
Game logic | logic/game.reducer.ts, movement.logic.ts
HTTP Response | { ok, error } JSON

### Folder-level organization
```
src/
├── app.module.ts
├── main.ts
│
├── game/
│   ├── controllers/
│   │   └── game.controller.ts      <-- ALL /game endpoints
│   │
│   ├── services/
│   │   └── engine.service.nest.ts  <-- glue between HTTP & engine
│   │
│   ├── engine/                     <-- turn, join user engine
│   ├── logic/                      <-- pure rules
│   ├── models/                     <-- types
│   ├── factories/
│   ├── game.module.ts
```
### Controller

Controllers should be boring.

They:

- Read request body / params
- Call a service
- Return JSON

Example:

```
@Post('move')
move(@Body() dto: MoveDto) {
  return this.engineService.processMove(dto);
}
```

### Service

- Hold state (in-memory Map)
- Call your engine
- Translate engine result → HTTP response

Example responsibilities:

- getGameState(gameId)
- processTurn(...)
- createGame(...)

### Endpoints scale

Endpoints grouped by domain:

GameController
```
POST   /game/create
POST   /game/join
POST   /game/move
GET    /game/:gameId
POST   /game/end
```

HealthController
```
GET /api/health
```
... AuthController
```
POST /auth/login
POST /auth/logout
```

## ✅ Endpoints
Base URL
```
    /game
```

### ✅ Get game state (for frontend sync)

```
GET /game/:gameId
```
Returns current game state by ID

#### Response

```
{
  "ok": true,
  "state": {
    "phase": "PLAY",
    "currentPlayerId": "P1",
    "players": [
      { "id": "P1", "x": 0, "y": 0 },
      { "id": "P2", "x": 2, "y": 0 }
    ],
    "board": { ... }
  }
}

```

#### Errors

```
{ "ok": false, "error": "GAME_NOT_FOUND" }
```

### ✅ Get single player levels

```
GET /game/single/levels
```
Return list of lever for Single player settings

#### Response

```
[
{"id":"puzzle-01","name":"First"},
{"id":"puzzle-02","name":"Second"}
]
```

#### Errors 
None, return list or empty list.


### ✅ Get multiplayers game in phase LOBBY or PLAY

```
GET /game/multi/games
```
Returns current game state by ID

#### Response

```
[
  {
    "id": "game-123",
    "hostId": "user-abc",
    "phase": "LOBBY",
    "players": 2,
    "maxPlayers": 4,
    "allowSpectators": true,
    "boardSize": 7,
    "collectiblesPerPlayer": 5
  },
  {
    "id": "game-456",
    "hostId": "user-xyz",
    "phase": "PLAY",
    "players": 4,
    "maxPlayers": 4,
    "allowSpectators": false,
    "boardSize": 9,
    "collectiblesPerPlayer": 3
  }
]

```

#### Errors
None, return list or empty list.

### ✅ Check user

Check if user already present in any game with phase LOBBY or PLAY

```
/game/check-player/:playerId
```

#### Request

```
{
  "playerId": "user123"
}
```

#### Backend does

- Check if player in
    - single player game
    - multiplayer game phase LOBBY
    - multiplayer game phase PLAY

#### Response

If NOT in any game:

```
{
  "ok": true
}
```

If in game:
```
{
  "ok": false,
  "gameId": "game-123"
}
```
#### Errors

```
{
  "ok": false,
  "error": "PLAYER_NOT_FOUND"
}
```

### ✅ Create game

```
POST /game/create
```

Creates a new game and returns a gameId.

#### Request
```
{
  "hostId": "user123",       // unique ID of the host (player creating the game)
  "settings": {
    "maxPlayers": 4,         // maximum number of players allowed
    "allowSpectators": true, // can spectators join this game?
    "mode": "MULTI"          // "SINGLE" or "MULTI"
  }
}
```

#### Backend does

- Creates GameState

- Assigns gameId

- Sets:

    - currentPlayerId = ownerId

    - phase = "PLAY"

- Stores game in memory

#### Response

```
{
  "ok": true,
  "gameId": "game-123"
}
```

#### Errors

```
{ "ok": false, "error": "INVALID_LEVEL" }
```

### ✅ Join game

```
POST /game/join
```

Allows a player to enter an existing game that was previously created via */game/create*

- It takes a gameId and a playerId (or maybe a player name).
- It adds the player to the game state in memory.
- Returns the updated game info or an error if something goes wrong.

#### Request

```
{
  "gameId": "game-123",
  "playerId": "P2"
}
```

#### Backend does

- Look up the game by gameId in EngineService. Check if the game exists → if not, return error "GAME_NOT_FOUND".
- Check if player is already in the game → if yes, return "PLAYER_ALREADY_JOINED".
- Checks not started / not full
- Add the new player to state.players.
- Set initial position, hasMoved = false, collected keys, etc.
- Update currentPlayerId if this is the first player.

#### Response

```
{
  "ok": true,
}
```

#### Errors

```
{ "ok": false, "error": "GAME_NOT_FOUND" }
{ "ok": false, "error": "GAME_ALREADY_STARTED" }
{ "ok": false, "error": "PLAYER_ALREADY_EXISTS" }
```

### ✅ Start game

```
POST /game/start
```

Allows a player to start game

Host clicks Start Game (POST /game/start)

#### Request

```
{
  "gameId": "game-123",
  "hostId": "P1"
}
```
#### Backend does

- Single-player mode:
    - Run immediately → phase = PLAY
    -No need to wait for others
- Multi-player mode:
    - Check if at least 2 players joined → if yes, set phase = PLAY
    - If not enough → return error or wait

#### Response

```
{
  "ok": true,
}
```

#### Errors

```
{ "ok": false, "error": "GAME_NOT_FOUND" }
{ "ok": false, "error": "NOT_HOST" }
{ "ok": false, "error": "NOT_ENOUGH_PLAYERS" }
```

### ✅ Make a move (probably will be splitted)

```
POST /game/move
```

#### Request

```
{
  "gameId": "game-123",
  "playerId": "P1",
  "boardAction": {
    "type": "SHIFT",
    "axis": "ROW",
    "index": 0,
    "direction": "RIGHT"
  },
  "moveAction": {
    "type": "MOVE_PLAYER",
    "playerId": "P1",
    "path": [{ "x": 1, "y": 0 }]
  }
}
```

#### Backend does

- Loads GameState

- Calls processTurn(...)

- Mutates state if valid

#### Response

```
{ "ok": true }
```

#### Errors

```
{ "ok": false, "error": "NOT_YOUR_TURN" }
{ "ok": false, "error": "OUT_OF_BOUNDS" }
{ "ok": false, "error": "BOARD_ACTIONS_REQUIRED" }
{ "ok": false, "error": "GAME_ALREADY_ENDED" }
```

### ✅ End game

#### Leave waiting room (LOBBY)

```
POST /game/leave
```

- When: game phase = LOBBY

    What happens:

        - Player removed from players[] or spectators[].

        - If player is host, either:

            - Host leaves → assign new host if other players exist, or

            - Host leaves → destroy room (if room empty).

    -Special rule: If last player leaves → destroy game or keep as empty room.

#### ✅ Leave ongoing game (PLAY) (under constuction)

- When: game phase = PLAY

    What happens:

        - Player removed or marked as “disconnected”.
        - Turn order needs update: skip disconnected player in currentPlayerIndex.
        - Host cannot leave.
    - Spectators can leave anytime without impact (Remove from specrtators)

#### Request

```
{
  "gameId": "abc123",
  "playerId": "player1"
}
```

#### Response

```
{ "ok": true }
```

#### Errors

```
{ "ok": false, "error": "GAME_NOT_FOUND" }
{ "ok": false, "error": "HOST_CANNOT_LEAVE" }
{ "ok": false, "error": "PLAYER_NOT_FOUND" }
```


