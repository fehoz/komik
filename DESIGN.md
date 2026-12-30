# foraz design notes

These design notes explain why foraz keeps its export prefix report sorted, small and free of runtime dependencies.

Goals: export prefix for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- .env files have no single standard for quoting or escaping, so the parser treats that case explicitly.
