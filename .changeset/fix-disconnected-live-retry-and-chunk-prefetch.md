---
'@electric-sql/client': patch
---

Retry failed `live=true` requests as non-live catch-up requests while disconnected and re-enable chunk prefetching during multi-chunk live bursts.
