```mermaid
---
title: Bank example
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
    class users{
        - id: int PK NN UQ AI
        - user_id: int NN UQ
        - email: text NN UQ
        # password: text NN UQ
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
        - id: int PK NN UQ AI
        - user_id: int
        + name: text NN
        + grad_year: int
        + start_year: int
        + end_year: int
    }
    class classes{

    }
    class roles
    class states
    people ..|> users: contains
    users --|> people: are
    people .. classes: linked(some)
    people -- roles : linked(each)

```