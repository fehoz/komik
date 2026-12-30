# rasez design notes

These design notes explain why rasez keeps its dtend score report sorted, small and free of runtime dependencies.

Goal: dtend score for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events, so this case is handled explicitly.
