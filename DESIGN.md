# fedis design notes

These design notes explain why fedis keeps its lease summary report sorted, small and free of runtime dependencies.

Goals: lease summary for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Some implementations accept seconds as a sixth field and others reject it, so the parser treats that case explicitly.
