# maren design notes

These design notes explain why maren keeps its recurrence scan report sorted, small and free of runtime dependencies.

Goal: recurrence scan for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Lines longer than 75 octets must be folded, so this case is handled explicitly.
