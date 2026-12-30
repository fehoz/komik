# gavod design notes

These design notes explain why gavod keeps its status report report sorted, small and free of runtime dependencies.

Goal: status report for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- UID collisions make clients merge unrelated events, so this case is handled explicitly.
