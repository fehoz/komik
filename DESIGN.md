# kihig design notes

These design notes explain why kihig keeps its link report report sorted, small and free of runtime dependencies.

Goals: link report for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Setext headings (underlined with === or ---) are easy to miss with a regex, so the parser treats that case explicitly.
