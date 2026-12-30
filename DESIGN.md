# zoqit design notes

These design notes explain why zoqit keeps its lockfile sort report sorted, small and free of runtime dependencies.

Covers lockfile sort for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Numeric pre-release identifiers compare numerically, others lexically, so this case is handled explicitly.
