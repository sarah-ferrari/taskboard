# TaskBoard security requirements

## SR-1 Every /tasks request is authenticated
- **Threat:** T1 (Spoofing, risk 9)
- **Requirement:** The API rejects every request to `/tasks` that does not carry a valid API key in the `X-API-Key` header, with status `401`. If no key is configured on the server, the API rejects every request to `/tasks` with status `503`.
- **ASVS 5.0:** V6 Authentication
- **Verified by:** `tests/test_auth.py` (Step 4)
- **Abuse story:** As an anonymous attacker, I send `GET /tasks` without any key so that I can read every task. Expected result: `401`, no data.

## SR-2 API error responses never expose internal details
- **Threat:** T2 (Information disclosure, risk 6)
- **Requirement:** When receiving malformed JSON or triggering an unhandled error, the API returns a generic JSON error payload (`400`, `422`, or `500`) without Python tracebacks, file paths, or internal framework details.
- **ASVS 5.0:** V16 Security Logging and Error Handling
- **Verified by:** manual review
- **Abuse story:** As an external attacker, I send malformed JSON payloads to `POST /tasks` so that I can trigger a stack trace and discover internal libraries and paths. Expected result: `422` or `400` with a sanitized message, no stack trace.

## SR-3 Task payload sizes are bounded
- **Threat:** T3 (Denial of service, risk 6)
- **Requirement:** The API enforces strict maximum lengths on task fields (e.g., title <= 200 characters, description <= 2000 characters) and rejects oversized payloads with HTTP status `422` before processing.
- **ASVS 5.0:** V2 Validation and Business Logic
- **Verified by:** not yet (planned for future session)
- **Abuse story:** As an attacker with an API key, I send `POST /tasks` with a 10 MB title string so that I exhaust server memory and crash the service. Expected result: `422` Unprocessable Entity, task rejected.

## SR-4 Main branch changes require reviewed pull requests
- **Threat:** T4 (Tampering, risk 6)
- **Requirement:** Direct pushes to `main` are blocked; every change to application code or `.github/workflows/` must go through a pull request with at least one partner approval and a green CI run before merging.
- **ASVS 5.0:** V13 Configuration
- **Verified by:** manual review
- **Abuse story:** As an attacker with compromised developer credentials, I push directly to `main` to disable security checks in `ci.yml`. Expected result: push rejected by repository branch protection rules.

## SR-5 CI workflows run with least privilege and pinned actions
- **Threat:** T5 (Elevation of privilege, risk 6)
- **Requirement:** Every GitHub Actions workflow sets top-level `permissions: contents: read`, uses `persist-credentials: false` on checkout, and pins third-party actions to full commit SHAs.
- **ASVS 5.0:** V13 Configuration
- **Verified by:** manual review
- **Abuse story:** As a malicious third-party action maintainer, I compromise a mutable tag (`@v4`) so that the CI runner reads repository secrets or pushes malicious commits. Expected result: workflow uses an immutable commit SHA and lacks write permissions.