```mermaid
---
title: Bank example
---

%% + Public
%% - Private
%% # Protected
%% ~ Package/Internal
%% || depend on user whether private or public

classDiagram
    class users{
        - id: int PK NN UQ AI
        - user_id: int NN UQ
        - email: text NN UQ
        # password: text NN UQ
        - created_at: int NN
        + name: text
        + preferred_name: text
        + pfp: text
        || current_location: text
        || phone_num
    }
    class people{
        - id: int PK NN UQ AI
        - user_id: int
        - name: text NN
        - grad_year: int NN
    }
    class classes
    class roles
    class states

```