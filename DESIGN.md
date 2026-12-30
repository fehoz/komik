# dawis design notes

These design notes explain why dawis keeps its dist trace report sorted, small and free of runtime dependencies.

Covers dist trace for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Pre-release versions sort before the release with the same core version, so this case is handled explicitly.
