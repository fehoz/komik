# rexug design notes

These design notes explain why rexug keeps its encoding report report sorted, small and free of runtime dependencies.

Goal: encoding report for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Whitespace between elements may or may not be significant, so this case is handled explicitly.
