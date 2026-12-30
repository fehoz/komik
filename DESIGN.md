# hisat design notes

These design notes explain why hisat keeps its defaults lint report sorted, small and free of runtime dependencies.

Goals: defaults lint for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Export prefixes are accepted by some loaders and not others, so the parser treats that case explicitly.
