# xepil design notes

These design notes explain why xepil keeps its norway diff report sorted, small and free of runtime dependencies.

Covers norway diff for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop, so this case is handled explicitly.
