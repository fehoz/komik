# laqac design notes

These design notes explain why laqac keeps its json diff report sorted, small and free of runtime dependencies.

Scope: json diff for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer, so the parser treats that case explicitly.
