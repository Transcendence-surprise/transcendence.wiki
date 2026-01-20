## DB transcendence
### Tables:
#### Table "users"
| Column     | Type         | Constraints                               | Description                     |
|------------|--------------|-------------------------------------------|---------------------------------|
| id         | SERIAL       | PRIMARY KEY                               | Unique user identifier          |
| username   | VARCHAR(32)  | UNIQUE (non-null only)                    | Public username                 |
| email      | VARCHAR(32)  | UNIQUE (non-null only), NULLABLE          | User email address              |
| password   | VARCHAR(255) | NULLABLE                                  | Hashed user password            |
| user_type  | VARCHAR(16)  | NOT NULL, DEFAULT 'registered'            | registered \| visitor           |
| created_at | TIMESTAMPTZ  | NOT NULL, DEFAULT now()                   | Account creation timestamp      |
| updated_at | TIMESTAMPTZ  | NOT NULL, DEFAULT now()                   | Last update timestamp           |
Notes:
- Visitors require email/password NULL.
- Registered users require email/password NOT NULL.


#### Game
| Column     | Type         | Constraints                    | Description                     |
|------------|--------------|--------------------------------|---------------------------------|
| id         | SERIAL       | PRIMARY KEY                    | Unique game identifier          |


#### Table "games-played"

id                  UUID (PK)
game_state_id
players id FK
mode                ENUM('SINGLE', 'MULTI') NOT NULL
level_id            VARCHAR NOT NULL
phase               ENUM('LOBBY', 'PLAY', 'END')   NOT NULL
board_size          INT NOT NULL
max_players         INT 
started_at          TIMESTAMP
ended_at            TIMESTAMP NULL
host_user_id        UUID NULL NOT NULL
winner_user_ids     JSONB NULL

#### Table "game_state"
id 


table game_type





