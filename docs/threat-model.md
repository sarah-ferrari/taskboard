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

| ID | Element | STRIDE | Threat | L | I | Risk | Response |
|----|---------|--------|--------|---|---|------|----------|
| T1 | F1 (API client -> TaskBoard API) | S | An unauthenticated attacker on the Internet calls `/tasks` endpoints directly, reading or modifying all tasks without authorization. | 3 | 3 | 9 | Mitigate: SR-1 (API key, Step 4) |
| T2 | F1 (API client -> TaskBoard API) | I | An attacker sends a malformed JSON payload or triggers verbose error responses on the API, exposing internal stack traces or implementation details. | 3 | 2 | 6 | Mitigate: SR-2 (Safe error handling) |
| T3 | F1 (API client -> TaskBoard API) | D | An attacker floods `/tasks` with high-volume requests or huge payloads (such as a 10 MB title), exhausting memory or CPU and making the API unavailable. | 3 | 2 | 6 | Mitigate: SR-3 (Request size limits) |
| T4 | F4 (Developer -> Git Repository) | T | An attacker with compromised developer credentials pushes malicious code or alters `.github/workflows/ci.yml` to weaken checks and inject backdoors. | 2 | 3 | 6 | Mitigate: SR-4 (Branch protection and PR review) |
| T5 | CI Runner | E | A malicious workflow or compromised step inside the CI runner escalates privileges or accesses repository/environment secrets beyond `contents: read`. | 2 | 3 | 6 | Mitigate: SR-5 (Least-privilege permissions and SHA pinning) |
| T6 | F2 (TaskBoard API -> Tasks DB) | T | An attacker exploiting an API flaw tampers with task records in `Tasks DB`, altering or deleting data belonging to other users. | 2 | 3 | 6 | Mitigate: Input validation and access checks |
| T7 | F2 (TaskBoard API -> Tasks DB) | D | A flaw or resource exhaustion in `TaskBoard API` floods `Tasks DB` with writes or locks, degrading or stopping task persistence. | 2 | 2 | 4 | Mitigate: Query bounds and timeouts |
| T8 | F3 (TaskBoard API -> Application Logs) | R | An attacker deletes or modifies tasks and denies the action because `Application Logs` lack a tamper-evident audit trail of who performed the action. | 2 | 2 | 4 | Mitigate: Structured audit logging |
| T9 | F5 (Git Repository -> CI Runner) | I | A misconfigured workflow or insecure logging exposes sensitive environment variables or tokens during CI execution. | 1 | 3 | 3 | Mitigate: Secret redaction and `persist-credentials: false` |
| T10 | Application Logs | I | Sensitive task content or operational metadata written to `Application Logs` is read by an unauthorized party with log access. | 1 | 2 | 2 | Accept: Restrict log access in runtime environment |

## 3. Accepted risks

- **T10 (`Application Logs` — Information disclosure, Risk 2):** Acceptable for now because TaskBoard is an internal/lab API running in a controlled environment with restricted log access and no production PII. We will revisit this before any production deployment or when multi-user data access is introduced.