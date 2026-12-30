# kiwak design notes

These design notes explain why kiwak keeps its toml score report sorted, small and free of runtime dependencies.

Scope: toml score for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
