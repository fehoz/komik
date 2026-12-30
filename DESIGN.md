# bejix design notes

These design notes explain why bejix keeps its price summary report sorted, small and free of runtime dependencies.

Goal: price summary for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Floating-point arithmetic cannot represent most decimal cents exactly, so this case is handled explicitly.
