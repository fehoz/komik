# guxif design notes

These design notes explain why guxif keeps its peer watch report sorted, small and free of runtime dependencies.

Covers peer watch for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Leading zeros in numeric fields are invalid, so this case is handled explicitly.
