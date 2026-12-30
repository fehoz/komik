# hamut design notes

These design notes explain why hamut keeps its dow map report sorted, small and free of runtime dependencies.

Goals: dow map for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed, so the parser treats that case explicitly.
