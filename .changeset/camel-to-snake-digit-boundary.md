---
'@electric-sql/client': patch
---

Make `camelToSnake` insert an underscore when an uppercase letter follows a
digit, so columns such as `sha256_hash` round-trip through
`snakeCamelMapper()`. Previously `camelToSnake('sha256Hash')` returned
`sha256hash`, which sent nonexistent column names in `columns` and `where`
expressions whenever a column name had a digit before a camelCase boundary.
