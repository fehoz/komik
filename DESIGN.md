# qeneh design notes

These design notes explain why qeneh keeps its anchor report report sorted, small and free of runtime dependencies.

Covers anchor report for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A document can hold several streams separated by ---, so this case is handled explicitly.
