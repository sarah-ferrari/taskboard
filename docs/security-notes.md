# TaskBoard – initial security notes

| Question | Our answer |
| --- | --- |
| What data does the application handle? | Task titles, descriptions, statuses, IDs; later: users and owners. |
| Who should be able to create, update or delete a task? | Not defined yet: today anyone can create, update, or delete any task (no authentication). |
| Which inputs come from users? | JSON body (	itle, description, status) and path parameter 	ask_id. |
| What abuses are possible today? | Invalid data, enumeration of IDs, unauthorised modification, very large payloads, flooding the in-memory store. |
| What secrets could appear in this project later? | Database password, SECRET_KEY, API tokens, cloud credentials. |
| Which controls already exist, and which test proves each? | Schema validation (422 for invalid status, blank title, 
ull title/status, extra fields, non-positive 	ask_id) + 404 for unknown IDs proved by 	ests/test_tasks.py; also .gitignore, .env.example, protected main, peer review. |
| What automated control should we add next? | CI running tests, SAST, SCA, secret scanning, security gates. |
