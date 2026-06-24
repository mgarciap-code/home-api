## Language Model Architecture
The language is typescript.

## API Design
API Rest 
### Structure
Here will come the project structure directory.

### Database
```mermaid
erDiagram
households ||--o{ users : has
households ||--o{ accounts : owns
households ||--o{ transactions : contains
households ||--o{ categories : defines

    users ||--o{ accounts : owns
    users ||--o{ transactions : registers

    banks ||--o{ accounts : issues

    accounts ||--o{ transactions : records

    categories ||--o{ transactions : classifies
    categories ||--o{ categories : parent_of

    households {
        bigserial id PK
        text name
        text address
        timestamp created_at
        timestamp updated_at
    }

    users {
        bigserial id PK
        bigint household_id FK
        varchar(100) email UK
        char(2) country
        text name
        text last_name
        varchar(35) identifier
        varchar(64) password
        date birth_date
        timestamp created_at
        timestamp updated_at
    }

    banks {
        bigserial id PK
        varchar(100) name UK
        char(2) country
        timestamp created_at
        timestamp updated_at
    }

    accounts {
        bigserial id PK
        bigint bank_id FK
        bigint household_id FK
        bigint owner_user_id FK
        text number
        account_type type
        currency_type currency
        timestamp closed_at
        timestamp created_at
        timestamp updated_at
    }

    categories {
        bigserial id PK
        bigint parent_category_id FK
        bigint household_id FK
        text name
        text icon
        text color
        category_type type
        classification_type classification
        timestamp created_at
        timestamp updated_at
    }

    transactions {
        bigserial id PK
        bigint account_id FK
        bigint register_by FK
        bigint household_id FK
        bigint category_id FK
        numeric amount
        text description
        timestamp occurred_at
        timestamp created_at
        timestamp deleted_at
        timestamp updated_at
    }
```

### Prompt
Here is the prompt to know that what we want to do.

Quiero que me des la estructura de directorios para el proyecto sin 
los archivos ya que quiero la mejor estructura para ir iterando y 
agregando archivos a medida que avanzamos en el desarrollo.

