```mermaid
---
title: DB Schema
---

%% + Public
%% - Private
%% # Protected
%% ~ Package/Internal
%% || depend on user whether private or public
%% PK = primary key
%% NN = not null
%% UQ = unique
%% AI = automatic increment

classDiagram
    class auth_users{
        - email: text NN UQ
        # password: text NN UQ
    }
    class profile{
        - index: int PK NN UQ AI
        - id: uuid NN UQ
        - created_at: int NN
        + preferred_name: text
        + pfp: text
        || current_location: text
        || phone_num: int
        || email_display: text
        + bio: text
        + social_media: text
        verified: BOOL
    }
    class people{
        - index: int PK NN UQ AI
        - id: uuid
        + name: text NN
        + grad_year: int
        + roles: [text]
    }
    class classes{
        - index: int PK NN UQ AI
        + year: int NN UQ
        + president_name: people_index
        + contact_info: text
    }
    people ..o profile: could be
    profile --|> people: are
    people .. classes: linked(some)
    profile --|> auth_users: reference

```