```mermaid
---
title: DB Schema
---
erDiagram
    PERSON ||--O| AUTH_USER: "logged in as"
    PERSON |O--O{ SPOTLIGHT: "referenced by"
    PERSON {
        int8        id           PK "AI"
        timestamptz created_at      "NN"
        uuid        auth_user_id FK "From auth, upon verification"
        text        first_name      "NN"
        text        last_name       "NN"
        int2        grad_year       "NN"
        text        pausd_email
    }
    AUTH_USER ||--|| PROFILE: has
    AUTH_USER {
        uuid id PK
    }
    PROFILE {
        uuid    auth_user_id     PK,FK
        %% is this extraneous?
        %% int8    index               "AI"
        text    preferred_name         "NN"
        text    pfp
        text    bio
        text    current_location
        text    phone_num
        jsonb[] links
    }
    SPOTLIGHT {
        int8        id          PK "AI"
        timestamptz created_at     "NN"
        timestamptz updated_at     "NN"
        text        name           "NN"
        int8        person_id   FK
        int2        grad_year      "NN"
        text        thumbnail
        text        description
        text        content
        text        author
        %% uuid        auth_id     FK "For profile, if it exists"
    }
```

```
Legend:
PK || primary key
FK || foreign key
NN || non-null i.e. required
AI || automatically incrementing
int8 || bigint i.e. signed 64-bit integer
```
