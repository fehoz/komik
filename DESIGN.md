# loxob design notes

These design notes explain why loxob keeps its recurrence audit report sorted, small and free of runtime dependencies.

Goal: recurrence audit for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Lines longer than 75 octets must be folded, so this case is handled explicitly.
