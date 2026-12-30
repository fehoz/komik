# zoram design notes

These design notes explain why zoram keeps its chain guard report sorted, small and free of runtime dependencies.

Covers chain guard for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Public certificate lifetimes are capped and keep getting shorter, so this case is handled explicitly.
