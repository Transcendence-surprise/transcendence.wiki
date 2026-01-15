## DB transcendence
### Tables
#### Users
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




# All wishes add below:
Yes, write here what you need to store in DB!





