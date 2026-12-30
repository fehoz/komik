# qufus design notes

These design notes explain why qufus keeps its rate report report sorted, small and free of runtime dependencies.

Goal: rate report for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Rounding rules (half-even vs half-up) change totals, so this case is handled explicitly.
