# Schema bazei de date

```mermaid
erDiagram
    users ||--o{ events : creeaza
    events ||--o{ rounds : contine
    rounds ||--o{ questions : contine
    questions ||--o{ question_options : are
    events ||--o{ games : "se joaca in"
    games ||--o{ teams : are
    teams ||--o{ answers : trimite
    questions ||--o{ answers : primeste
    teams ||--o{ score_changes : are

    users {
        int id PK
        string name
        string email UK
        string password_hash
    }
    events {
        int id PK
        int owner_id FK
        string name
        string description
    }
    rounds {
        int id PK
        int event_id FK
        string name
        string type
        string rules
        int position
    }
    questions {
        int id PK
        int round_id FK
        int position
        string title
        string artist
        string audio_file
        int hard_from
        int hard_to
        int easy_from
        int easy_to
        int hard_points
        int easy_points
    }
    question_options {
        int id PK
        int question_id FK
        string label
        string image_file
        boolean is_correct
    }
    games {
        int id PK
        int event_id FK
        string join_code UK
        string status
    }
    teams {
        int id PK
        int game_id FK
        string name
        string captain
        string device_token
    }
    answers {
        int id PK
        int team_id FK
        int question_id FK
        int option_id FK
        string part
        string title_answer
        string artist_answer
        int points
    }
    score_changes {
        int id PK
        int team_id FK
        int points
        string reason
    }
```

## Reguli

- O echipă are un singur răspuns pentru o piesă.
- Punctajul unei echipe se calculează din `answers` și `score_changes`.
- Serverul nu trimite `is_correct` pe telefoane.
