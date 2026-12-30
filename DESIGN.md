# ginal design notes

These design notes explain why ginal keeps its status summary report sorted, small and free of runtime dependencies.

Goals: status summary for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line stack traces break line-oriented tools, so the parser treats that case explicitly.
