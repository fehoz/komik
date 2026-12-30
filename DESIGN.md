# kofud design notes

These design notes explain why kofud keeps its flow sort report sorted, small and free of runtime dependencies.

Covers flow sort for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1, so this case is handled explicitly.
