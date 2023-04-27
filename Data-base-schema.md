```mermaid
---
title: db schema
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
    }
    class people{
        - index: int PK NN UQ AI
        - id: uuid
        + name: text NN
        + grad_year: int
    }
    class classes{
        + year: int NN UQ AI
        + president_name: text
        + contact_info: text
    }
%% all of these stores user_id
    class roles{
        - student: int NN UQ
        - teacher: int NN UQ
        - coach: int NN UQ
        - staff: int NN UQ
        - dev: int NN UQ
        - admin: int NN UQ
    }
    class states{
        
    }
    people ..|> profile: contains
    profile --|> people: are
    people .. classes: linked(some)
    people -- roles : linked(each)
    profile --|> auth_users: reference

```