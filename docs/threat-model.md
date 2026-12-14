# TaskBoard threat model

## 1. Data flow diagram

```mermaid
flowchart LR
    subgraph internet [Internet, untrusted]
        client[API client]
    end

    subgraph runtime [TaskBoard runtime]
        api([TaskBoard API])
        db[(Tasks DB)]
        logs[(Application Logs)]
    end

    subgraph delivery [Delivery chain]
        dev[Developer]
        repo[(Git Repository)]
        ci([CI Runner])
    end

    client -->|F1 HTTPS JSON requests| api
    api -->|F2 Read and write tasks| db
    api -->|F3 Write log lines| logs
    dev -->|F4 Git push code and workflows| repo
    repo -->|F5 Trigger CI workflow| ci
    ci -->|F6 Run tests and checks| api
    ci -->|F7 Deploy verified build| api
```

| Flow | From -> To | What moves | Crosses a boundary? |
| :--- | :--- | :--- | :--- |
| **F1** | API client -> TaskBoard API | HTTPS JSON requests and responses | Yes (Internet -> TaskBoard runtime) |
| **F2** | TaskBoard API -> Tasks DB | Task records (create, read, update, delete) | No (Internal to TaskBoard runtime) |
| **F3** | TaskBoard API -> Application Logs | Log lines and error traces | No (Internal to TaskBoard runtime) |
| **F4** | Developer -> Git Repository | Application code, tests, and CI workflow files | No (Internal to Delivery chain) |
| **F5** | Git Repository -> CI Runner | Source code checkout and workflow execution trigger | No (Internal to Delivery chain) |
| **F6** | CI Runner -> TaskBoard API | Automated test requests and fake test secrets | No (Internal to Delivery chain) |
| **F7** | CI Runner -> TaskBoard API | Verified application deployment artifact | Yes (Delivery chain -> TaskBoard runtime) |

## 2. Threats

## 3. Accepted risks