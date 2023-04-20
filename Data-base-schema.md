```mermaid
---
title: Bank example
---
classDiagram
    class users{
        - int id PK NN UQ AI
        - int user_id
        - text email
        # text password
        - int created_at
    }
    class people{
        int id
        int user_id 
        text email
        text password
        int created_at
    }
    class classes
    class roles
    class states

```