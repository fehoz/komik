# komos design notes

These design notes explain why komos keeps its compat count report sorted, small and free of runtime dependencies.

Covers compat count for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Leading zeros in numeric fields are invalid, so this case is handled explicitly.
