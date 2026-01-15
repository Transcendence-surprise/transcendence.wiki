## DB transcendence
### Tables:
#### Table "users"
| Column     | Type         | Constraints                    | Description                     |
|------------|--------------|--------------------------------|---------------------------------|
| id         | SERIAL       | PRIMARY KEY                    | Unique user identifier          |
| username   | VARCHAR(32)  | UNIQUE                         | Public username                 |
| email      | VARCHAR(32)  | NOT NULL, UNIQUE               | User email address              |
| password   | VARCHAR(255) | NOT NULL                       | Hashed user password            |
| created_at | TIMESTAMPTZ  | NOT NULL, DEFAULT now()        | Account creation timestamp     |
| updated_at | TIMESTAMPTZ  | NOT NULL, DEFAULT now()        | Last update timestamp          |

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





