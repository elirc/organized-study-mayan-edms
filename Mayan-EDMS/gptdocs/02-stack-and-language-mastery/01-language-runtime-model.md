# Python runtime model

Python imports execute module top-level code once per process and cache modules. Django then populates an app registry; tasks often use `apps.get_model` to delay model resolution, as in [documents/tasks.py](../../mayan/apps/documents/tasks.py#L56-L72). Unlike Node promises, ordinary Python functions block the current worker; concurrency comes from multiple web/worker processes and Celery tasks. A Celery chord provides explicit parallel fan-out/fan-in at [ocr/tasks.py](../../mayan/apps/ocr/tasks.py#L30-L43).

Pitfalls: import cycles, shared mutable class registries, blocking I/O in web requests, catching `Exception`, and assuming retries undo side effects. Drill: mark every potentially blocking operation in the upload worker. Strong: separate DB, storage, and broker failure domains.

## Walkthrough: exception flow in the upload worker

Read [documents/tasks.py L82–L124](../../mayan/apps/documents/tasks.py#L82-L124) with these four exits in mind:

| Exception raised by `document.file_new(...)` | Handler | Task outcome | Staged file |
| --- | --- | --- | --- |
| `Warning` (new files blocked, e.g. checkout) | L90–L96 logs at info | success | deleted |
| `OperationalError` | L97–L102 `self.retry(...)` | retried later | **kept** (needed for retry) |
| any other `Exception` | L103–L116 logs at error | **success** (not re-raised) | deleted |
| none | `else` L117–L124 | success | deleted |

The comment at L104 says the `except`/`else` pair "emulate a finally": both paths delete the staged upload, but only after deciding whether to retry. In Node terms, it is a `try/catch` where the generic `catch` swallows and resolves rather than rejects.

**Goal:** explain why a caller who got `202 Accepted` can never learn that row 3 happened.
**Check:** you can point at the line where an unexpected error stops propagating (L103–L116, no `raise`), and name one change that would surface it (record an error on the document, or re-raise after cleanup so the task is marked failed).

## Interview angle

Practice questions Q1–Q4 in [runtime deep dive](../08-interview-prep/01-js-ts-node-deep-dive.md): import lifecycle, blocking concurrency, exception boundaries, and worker payloads.
