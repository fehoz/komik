# xovif design notes

These design notes explain why xovif keeps its grapheme trace report sorted, small and free of runtime dependencies.

Goals: grapheme trace for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Whitespace includes more than space and tab in Unicode, so the parser treats that case explicitly.
