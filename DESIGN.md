# munip design notes

These design notes explain why munip keeps its entity fix report sorted, small and free of runtime dependencies.

Goal: entity fix for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Whitespace between elements may or may not be significant, so this case is handled explicitly.
