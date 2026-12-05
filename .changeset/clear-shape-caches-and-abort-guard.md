---
'@electric-sql/client': minor
---

Export `clearShapeCaches()` to clear in-memory and `localStorage` shape caches (including any pending throttled save timer) on sign-out, and prevent aborted `ShapeStream` requests from recording cache entries or delivering messages after abort.
