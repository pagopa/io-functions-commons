---
"@pagopa/io-functions-commons": patch
---

Restrict `PathTraversalSafePathParam` to a single segment of ASCII letters, digits, `_`, `-`, `=`, `@`, `+`, and non-consecutive dots. A dot alone is not allowed.
