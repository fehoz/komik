# tukij design notes

These design notes explain why tukij keeps its short lint report sorted, small and free of runtime dependencies.

Goal: short lint for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Byte order of UUIDs differs in some Microsoft formats, so this case is handled explicitly.
