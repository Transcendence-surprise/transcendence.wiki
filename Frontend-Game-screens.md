🎮 Screen Flow
```mermaid
flowchart TD
    A[Main Screen] --> B[Choose Game Mode]

    %% Single player path
    B --> D[Single Player]

    %% Multiplayer path
    B --> C[Multiplayer]

    %% After setup
    C --> E[Game Setup]
    D --> J[Choose Level]
    
    E --> F[Join Game]
    E --> G[Create Game]
 
    G --> L[Host game]

    F --> H[List of Available Games]

    H --> I[Lobby]
    L --> I

    I --> K[Game Page]
    J --> K
```

✔ Settings chosen before create/join

✔ Host = creator (not a choice)

✔ Settings locked after creation

✔ Same UI used for create + join

✔ No lobby settings editing

### PLAY on Main Screen

### After PLAY → Game Setup Screen

#### Mode selector
Buttons:
    - Single Player
    - Multiplayer

This controls everything below.

- SINGLE PLAYER settings
    - Shown only if mode === "SINGLE"
    - Level (optional)
    - Spectators (optional, allowed or not)

These map exactly to:
```
SinglePlayerSettings {
  allowSpectators?: false
  levelId?: string
}
```
- MULTIPLAYER settings

    Action Buttons:
```
    [ Create Game ]
    [ Join Game ]
```
#### -> Create Game
- Settings screen

    - maxPlayers (2 | 3 | 4)
    - allow spectators: Yes / No
    - boardSize (6–9)
    - collectiblesPerPlayer

These map exactly to:
```
MultiplayerSettings {
  maxPlayers
  allowSpectators
  boardSize
  collectiblesPerPlayer
}
```

- Lobby Screen (host)
    - shows settings (read-only)
    - Start button

#### -> Join Game Screen
    Game List
    - filtered by settings
    - choose one
    - enter Lobby (player)

- Lobby Screen (player)
    - shows settings (read-only)
    - Start button hidden or not active

### Navigation
```
[ Back ]
```

💡 Important decision: These settings are chosen BEFORE game creation

They are:

    - Saved when creating a game
    - Used as filters when joining a game

Same UI → two meanings

- Multiplayer
    - Join Game enabled
    - Settings act as filters