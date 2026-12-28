# Scan triage

Note on B101 (`assert`): `assert` can be disabled by Python optimization (`-O`), skipping security checks in application code, whereas in `pytest` tests assertions are the normal way to verify expected behavior.

| ID | Tool | Rule | Location | Severity / confidence | Decision | Reason | Fixed in |
|----|------|------|----------|-----------------------|----------|--------|----------|
| F1 | Bandit | B602 | `app/routers/debug.py:16` | High / High | Fix | `shell=True` with an f-string allows command injection (e.g. `example.com; cat /etc/passwd`). A public API should not run shell commands on the server; remove `/debug/ping` (eliminate) or use `subprocess.run` with a fixed argument list and no shell. | pending |
| F2 | Bandit | B324 | `app/routers/debug.py:32` | High / High | Fix | MD5 is cryptographically weak for security, though here it only computes a cache key (`etag`). Prefer passing `usedforsecurity=False` to `hashlib.md5` (or `# nosec B324` only if needed) rather than relying on an unannotated weak hash. | pending |
| F3 | Bandit | B307 | `app/routers/debug.py:26` | Medium / High | Fix | `eval()` executes arbitrary Python expressions sent by the caller (RCE risk). A calculator is not a TaskBoard feature; remove `/debug/calc` instead of using `eval`. | pending |
| F4 | Bandit | B105 | `app/routers/debug.py:8` | Low / Medium | Fix | Hardcoded token/secret in source code. Remove `ADMIN_TOKEN` and `/debug/admin` (a public endpoint should not expose token checks); real secrets belong in env vars / secret managers (like `TASKBOARD_API_KEY`). | pending |
| F5 | Bandit | B404 | `app/routers/debug.py:3` | Low / High | Fix | Importing `subprocess` is low-severity warning noise on its own, but it should disappear once `/debug/ping` is removed (eliminating the `subprocess` usage). | pending |

## Notes & questions

- **B105 & `-ll -ii` gate:** With `-ll -ii` (medium severity, medium confidence), Bandit would **not** have blocked `B105` because its severity is `Low`. Secret scanners (**gitleaks** / GitHub secret scanning) are better suited to catch leaked tokens, including in Git history.