```mermaid
---
title: Gitgraph Diagrams
---

gitGraph
    commit
    commit
    commit
    branch dev
    checkout dev
    commit
    commit
    branch changes1
    branch changes2
    checkout changes1
    commit
    commit
    checkout dev
    merge changes1
    checkout main
    merge dev
    checkout changes2
    commit
    commit
    checkout dev
    merge changes2
    checkout main
    merge dev

    