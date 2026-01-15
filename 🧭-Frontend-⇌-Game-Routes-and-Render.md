🧠 Core Idea

- Routes decide what happens.
- Pages decide what is shown.
- Components decide how it looks.

### 1️⃣ Routes — “Traffic controllers”

📍 Routes are tied to URLs

They:

- Read URL params
- Call backend
- Hold state
- Decide which page to show

They do NOT:

- Draw buttons nicely
- Contain layout logic
- Care about CSS

```
/                      → HomeRoute
/game                  → GameEntryRoute
/game/:id              → GameRoute
/multiplayer/lobby/:id → LobbyRoute
```

### 2️⃣ Pages — “Screens”

📄 Pages are full screens

They:

- Receive data via props
- Render layout
- Combine components

They do NOT:

- Fetch data
- Navigate
- Know URLs

Example pages
- HomePage
- GameSetupPage
- GamePage
- LobbyPage

### 3️⃣ Components — “LEGO blocks”

🧩 Components are reusable pieces

They:
- Render small UI parts
- Are stateless (or minimal state)
- Are reusable

They do NOT:

- Fetch
- Navigate
- Know game rules

Example components

```
Button
Board
Cell
PlayerList
LobbyPlayerRow
```
### 4️⃣ Services / API — “Backend talkers”

📡 These:

- Call backend
- Return data
- Know URLs

```
createGame()
getGameState()
joinGame()
startGame()
```

### 🔄 Normal Flow

Let’s walk one full user action.

🎮 User opens app

URL: /
→ HomePage
→ Buttons: Play, ..., ...

🛠 User clicks “Play”

URL:/game
Mode options
→ Single player
→ Multiplayer

#####🔹 **SINGLE PLAYER FLOW**

**UI**
→ Settings
→ [ Start Game]

**Logic**
POST /game/create (mode=SINGLE)
→ backend returns game { id, phase: PLAY }
→ navigate(`/game/${id}`)

🔥 Navigate(`/game/${id}`) in phase "PLAY" shows Board ready to play!

**Single game started**

#####🔸 **MULTIPLAYER FLOW**

**UI**
→ Multiplayer
→ [ Create Game ]
→ [ Join Game ]

🅰 Multiplayer → Create
```
POST /game/create (mode=MULTI)
→ backend returns game { id, phase: LOBBY }
→ navigate(`/game/${id}`)
```

🔥 Navigate(`/game/${id}`) in phase "LOBBY" shows Lobby screen!

🅱 Multiplayer → Join

GET /game/list

User selects game with phase LOBBY
→ navigate(`/game/${id}`)

🔥 Navigate(`/game/${id}`) in phase "LOBBY" shows Lobby screen!

### 🎲 Game Route
URL: /game/:id

This route always loads the game, then decides what screen to show.

```
if (!game) return <Loading />;

if (game.phase === "LOBBY") {
  return <Lobby game={game} />;
}

if (game.phase === "PLAY") {
  return <GameBoard game={game} />;
}

if (game.phase === "ENDED") {
  return <GameResult game={game} />;
}
```
🧩
```
/game/:id
   |
   +-- phase = LOBBY → LobbyScreen
   |
   +-- phase = PLAY  → BoardScreen
   |
   +-- phase = ENDED → ResultScreen
```

🔥 THIS is the key idea
One route → multiple screens depending on game state

### 🧱 Components responsibilities
GameRoute

- Reads :id
- Fetches game
- Decides which screen to show

Lobby

- Shows players
- Shows “Start Game” (host only)
- Calls startGame()

GameBoard

- Draws board
- Handles moves
- Renders cells

🗂️ OPTIONAL (Later, Not Now)

/game/:gameId/spectate
/profile
/settings

```
/game                           → GameEntryRoute (choose Single/Multi)
/gameEntryPage
    - SinglePlayerSettingsForm
    - MultiplayerOptionPage (Create / Join)
        - Create                → MultiplayerSettingsForm
        - Join                  → GamesListPage

/multiplayer/lobby/:id          → LobbyPage
    - Show players, host
    - Start Game (host only)

/game/:id                       → GameRoute
    - If PLAY                   → BoardPage
    - If LOBBY                  → LobbyPage
    - If ENDED                  → GameResultPage

```