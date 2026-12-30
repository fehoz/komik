# xamej design notes

These design notes explain why xamej keeps its etag summary report sorted, small and free of runtime dependencies.

Goals: etag summary for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A 304 response carries no body, so validators matter, so the parser treats that case explicitly.
