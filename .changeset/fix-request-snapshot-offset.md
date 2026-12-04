---
'@electric-sql/client': patch
---

Preserve the stream's offset across `requestSnapshot()` unless still at `"now"` on cold start, preventing missed in-flight changes on `changes_only` streams.
