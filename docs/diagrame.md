\# Schema bazei de date



```mermaid

erDiagram

&#x20;   users ||--o{ events : creeaza

&#x20;   events ||--o{ rounds : contine

&#x20;   rounds ||--o{ questions : contine

&#x20;   questions ||--o{ question\_options : are

&#x20;   events ||--o{ games : "se joaca in"

&#x20;   games ||--o{ teams : are

&#x20;   teams ||--o{ answers : trimite

&#x20;   questions ||--o{ answers : primeste

&#x20;   teams ||--o{ score\_changes : are



&#x20;   users {

&#x20;       int id PK

&#x20;       string email UK

&#x20;       string password\_hash

&#x20;   }

&#x20;   events {

&#x20;       int id PK

&#x20;       int owner\_id FK

&#x20;       string name

&#x20;       string description

&#x20;   }

&#x20;   rounds {

&#x20;       int id PK

&#x20;       int event\_id FK

&#x20;       string name

&#x20;       string type

&#x20;       string rules

&#x20;       int position

&#x20;   }

&#x20;   questions {

&#x20;       int id PK

&#x20;       int round\_id FK

&#x20;       int position

&#x20;       string title

&#x20;       string artist

&#x20;       string audio\_file

&#x20;       int hard\_from

&#x20;       int hard\_to

&#x20;       int easy\_from

&#x20;       int easy\_to

&#x20;       int hard\_points

&#x20;       int easy\_points

&#x20;   }

&#x20;   question\_options {

&#x20;       int id PK

&#x20;       int question\_id FK

&#x20;       string label

&#x20;       string image\_file

&#x20;       boolean is\_correct

&#x20;   }

&#x20;   games {

&#x20;       int id PK

&#x20;       int event\_id FK

&#x20;       string join\_code UK

&#x20;       string status

&#x20;   }

&#x20;   teams {

&#x20;       int id PK

&#x20;       int game\_id FK

&#x20;       string name

&#x20;       string captain

&#x20;       string device\_token

&#x20;   }

&#x20;   answers {

&#x20;       int id PK

&#x20;       int team\_id FK

&#x20;       int question\_id FK

&#x20;       int option\_id FK

&#x20;       string part

&#x20;       string title\_answer

&#x20;       string artist\_answer

&#x20;       int points

&#x20;   }

&#x20;   score\_changes {

&#x20;       int id PK

&#x20;       int team\_id FK

&#x20;       int points

&#x20;       string reason

&#x20;   }

```



\## Reguli



\- O echipă are un singur răspuns pentru o piesă.

\- Punctajul unei echipe se calculează din `answers` și `score\_changes`.

\- Serverul nu trimite `is\_correct` pe telefoane.

