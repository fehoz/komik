# qaged design notes

These design notes explain why qaged keeps its elevation count report sorted, small and free of runtime dependencies.

Covers elevation count for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- GeoJSON puts longitude before latitude, the reverse of most maps, so this case is handled explicitly.
