# fulus design notes

These design notes explain why fulus keeps its dedup stats report sorted, small and free of runtime dependencies.

Scope: dedup stats for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Log rotation can split one event across two files, so the parser treats that case explicitly.
