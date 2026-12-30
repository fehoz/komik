# fadeq design notes

These design notes explain why fadeq keeps its bidi audit report sorted, small and free of runtime dependencies.

Scope: bidi audit for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Whitespace includes more than space and tab in Unicode, so the parser treats that case explicitly.
