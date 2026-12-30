# juweb design notes

These design notes explain why juweb keeps its jsonl score report sorted, small and free of runtime dependencies.

Goals: jsonl score for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer, so the parser treats that case explicitly.
