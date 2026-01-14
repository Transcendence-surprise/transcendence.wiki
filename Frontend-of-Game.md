## Achitecture

[Backend API] ↔ [Frontend State / Engine Connector] ↔ [UI Components / Views]

- Backend API: your existing engine, exposes /api/health, /api/move, /api/state, etc.
- Frontend State / Engine Connector: holds board, players, collectibles in React state, listens to backend events, exposes actions.
- UI Components: React components rendering Board, Tile, Player, Collectible, handles input.

```mermaid

```


###### Data Flow:

User input → Frontend Action → Update state / send to backend → Backend validates → Response / Event → Update state → UI re-render

### Folder Structure (React + TS)

- src/api/ → all backend communication
    - health.ts        → /api/health
    - game.ts          → game endpoints
- src/game/hooks/      → game logic & state
    - useGame.ts       → orchestrates joining, starting, leaving, syncing backend state
    - useBoard.ts      → stores board & collectibles
    - usePlayer.ts     → player position, moves, collisions
- src/game/components/ → UI rendering
    - Board.tsx        → renders 2D grid, uses board array from hook
    - Tile.tsx         → single tile, renders empty / player / collectible
    - Player.tsx       → render player, just visual
    - Collectible.tsx  → render collectible, just visual
- src/game/pages/
    - GamePage.tsx     → main gameplay
    - LobbyPage.tsx    → before start, join room, waiting, etc.

```
src/
├─ api/                # functions to call backend endpoints
│  ├─ health.ts
│  ├─ game.ts          # movePlayer, rotateTile, etc.
│
├─ components/         # reusable UI components
│  ├─ game
│  │  ├─ Board.tsx
│  │  └─ Cell.tsx
│  │  └─ ...
│  └─Layout.tsx
│
├─ game/
│  │
│  ├─ hooks/              # custom React hooks
│  │  ├─ useBoard.ts      # board state & logic
│  │  └─ usePlayer.ts     # player movement, key events
│  │
│  ├─ models/             # TypeScript types/interfaces
│  │  ├─ Board.ts
│  │  ├─ Tile.ts
│  │  ├─ Player.ts
│  │  └─ Collectible.ts
│  │
│  ├─ screens/              # high-level pages / scenes
│  │  ├─ CreateGameRoute.tsx # screen upon game creation
│  │  ├─ GameRoute.tsx       # game router
│  │  └─ GameSetup.tsx       # game settings 
│  │
│  ├─ utils/                 # helper functions
│     └─ randomUser.ts       # random user ID generator
│
├─ App.tsx
└─ index.tsx
```

**api/**

- Talks to your backend: fetch game state, send moves.
- Example: movePlayer(playerId, direction) → Promise<GameState>

**components/**

- Board: renders the 2D grid.
- Tile: individual cell.
- Player / Collectible: renders sprites or colored shapes.
- Composable: can add animations or effects later.

**hooks/**

- Encapsulate game logic: movement, collision, collectible detection.
- Example: useBoard() → returns board, movePlayer, collectItem.

**models/**

- TS interfaces: guarantees type safety.
```
export interface Tile {
  x: number;
  y: number;
  type: 'normal' | 'obstacle';
  content?: 'player' | 'collectible';
}
```

**screens/**
- High-level scenes like GamePage.tsx, LobbyPage.tsx.
- Handles lifecycle (init board, start game, end game).



### Game components

- Board – the grid where everything happens.
- Tiles – each cell in the board.
- Players – characters that move on the tiles.
- Collectibles – items players can pick up.
- Actions – player moves, tile rotates, shifts, etc.
- Backend ↔ Frontend – backend keeps the logic, frontend shows it.

### Data structure (blueprint)

Database/schema for the frontend:

```
Board:
- Size: width x height
- Tiles: 2D array [row][col]

Tile:
- x, y: coordinates
- type: normal, obstacle, special
- content: empty / player / collectible

Player:
- id
- x, y: current position
- color / sprite
- inventory (optional)

Collectible:
- id
- x, y
- type
```

So board state in the frontend is:

```
board: Tile[][]
players: Player[]
collectibles: Collectible[]
```

### Events (what changes the state)

```
MOVE_PLAYER:
- playerId
- direction (up, down, left, right)

COLLECT_ITEM:
- playerId
- collectibleId

ROTATE_TILE:
- tileX, tileY
- direction (clockwise / counterclockwise)

SHIFT_ROW / SHIFT_COL:
- row or column index
- direction (left/right or up/down)
```

The frontend listens to these events and updates the visuals.

### Frontend rendering

- Board → grid of squares or tiles.
- Player → colored circle or sprite.
- Collectible → smaller colored circle or sprite.
- Animations → optional, can start simple.
- Input → On-screen buttons, click, drag
- Updates → apply backend events to board state.

### React + TypeScript approach (conceptual)

State:

- board: Tile[][]
- players: Player[]
- collectibles: Collectible[]

Effects / Updates:

- On mount: initialize board.
- On backend message: update state (player moved, collected, etc.).
- On keypress: send move to backend.

Render:

- Map board array to grid of divs or Canvas.
- Draw players and collectibles inside tiles.
- Highlight selected tiles (optional).