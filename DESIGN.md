# muwiw design notes

These design notes explain why muwiw keeps its dms fix report sorted, small and free of runtime dependencies.

Covers dms fix for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Ring winding order matters in GeoJSON RFC 7946, so this case is handled explicitly.
