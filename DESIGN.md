# jibej design notes

These design notes explain why jibej keeps its caret stats report sorted, small and free of runtime dependencies.

Covers caret stats for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Leading zeros in numeric fields are invalid, so this case is handled explicitly.
