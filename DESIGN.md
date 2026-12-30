# ficik design notes

These design notes explain why ficik keeps its glob report report sorted, small and free of runtime dependencies.

Goal: glob report for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Path length limits differ between systems and APIs, so this case is handled explicitly.
