# fedun design notes

These design notes explain why fedun keeps its iso audit report sorted, small and free of runtime dependencies.

Goal: iso audit for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Rounding rules (half-even vs half-up) change totals, so this case is handled explicitly.
