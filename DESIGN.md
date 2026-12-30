# xulup design notes

These design notes explain why xulup keeps its quiet diff report sorted, small and free of runtime dependencies.

Scope: quiet diff for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
