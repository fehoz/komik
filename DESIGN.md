# jahul design notes

These design notes explain why jahul keeps its accept watch report sorted, small and free of runtime dependencies.

Goal: accept watch for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Type and subtype are case-insensitive, parameter values may not be, so this case is handled explicitly.
