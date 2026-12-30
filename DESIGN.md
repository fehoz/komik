# hizuq design notes

These design notes explain why hizuq keeps its entry lint report sorted, small and free of runtime dependencies.

Goal: entry lint for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Timestamps in zip have two-second resolution and no time zone, so this case is handled explicitly.
