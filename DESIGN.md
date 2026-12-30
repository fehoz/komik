# kedeq design notes

These design notes explain why kedeq keeps its dtd summary report sorted, small and free of runtime dependencies.

Goal: dtd summary for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- An XML declaration's encoding must match the actual bytes, so this case is handled explicitly.
