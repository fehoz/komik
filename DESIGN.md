# jekag design notes

These design notes explain why jekag keeps its inline map report sorted, small and free of runtime dependencies.

Goal: inline map for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- A canonical link only helps when it points to a reachable page, so this case is handled explicitly.
