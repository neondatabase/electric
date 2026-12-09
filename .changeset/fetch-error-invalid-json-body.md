---
'@electric-sql/client': patch
---

Fix error responses that declare a JSON content type but have an empty or invalid body being retried forever. They now surface as a `FetchError` with the real status, so a 4xx such as a 401 from a proxy reaches `onError` instead of being treated as a transient failure.
