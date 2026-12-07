---
"@electric-sql/client": patch
---

Fix a race condition when `ShapeStream` releases a pause in the same task that acquired it, ensuring each request only clears its own `AbortController` and waits for the prior run to settle before resuming.
