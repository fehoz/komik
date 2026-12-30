# vijup design notes

These design notes explain why vijup keeps its c14n watch report sorted, small and free of runtime dependencies.

Goal: c14n watch for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- CDATA sections and escaped text are equivalent after parsing, so this case is handled explicitly.
