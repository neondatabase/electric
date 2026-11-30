---
"@electric-sql/client": patch
---

Serialize `ShapeStream` request loops across pause/resume transitions and guard `#requestAbortController` ownership per request so same-task pause and resume cannot clear the new request's abort controller or overlap `#teardown()`.
