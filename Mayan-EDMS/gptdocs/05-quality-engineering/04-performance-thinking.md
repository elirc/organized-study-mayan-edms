# Performance thinking

Measure before changing. Domains: template/render CPU, API payload/network, ORM query count/latency, storage throughput, OCR CPU, broker queue age, cache hit rate, and search latency.

Likely investigation targets, not confirmed problems: ACL query construction [managers.py](../../mayan/apps/acls/managers.py#L268-L294); page iteration/fan-out [ocr/tasks.py](../../mayan/apps/ocr/tasks.py#L30-L43); file hashing I/O [document_file_models.py](../../mayan/apps/documents/models/document_file_models.py#L186-L213). Find N+1 with query capture and `select_related/prefetch_related`; serial async with timelines; unbounded lists with pagination review; missing indexes with query plans; worker pressure with queue age.

Require baseline, representative dataset, p50/p95/p99, resource cost, correctness guard, and rollback.

## Grounded example: OCR fan-out cost

[ocr/tasks.py L30–L43](../../mayan/apps/ocr/tasks.py#L30-L43) iterates `document_version.pages.all()` and builds one Celery signature per page, then dispatches them as a `chord`. Cost model: one DB query for the pages, N broker messages, N worker executions, plus one callback that only fires after all N finish. A 500-page scan therefore puts 500 messages on the OCR queue at once; small interactive OCR requests queued behind it wait.

**Goal:** turn "OCR is slow" into a measurable question.
**Check:** you can name the three numbers you would capture before changing anything (queue depth/age on the OCR queue, per-page task duration p95, chord completion time per page count) and one fix you would *not* make without them (e.g. batching pages per task trades fairness for throughput).
