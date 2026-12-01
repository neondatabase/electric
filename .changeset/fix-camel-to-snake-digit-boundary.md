---
'@electric-sql/client': patch
---

Preserve word-boundary underscores after digits in `camelToSnake` so `snakeCamelMapper()` round-trips digit-containing column names like `sha256_hash` across `columns`, `where`, and expression encoding.
