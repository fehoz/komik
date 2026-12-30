# nicus design notes

These design notes explain why nicus keeps its data count report sorted, small and free of runtime dependencies.

Covers data count for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A path of /a/../b normalizes to /b, which some proxies skip, so this case is handled explicitly.
