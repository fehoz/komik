# bafuv design notes

These design notes explain why bafuv keeps its port summary report sorted, small and free of runtime dependencies.

Goals: port summary for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Secrets end up in .env files that get committed, so the parser treats that case explicitly.
