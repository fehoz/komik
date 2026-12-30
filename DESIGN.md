# pofot design notes

These design notes explain why pofot keeps its flow guard report sorted, small and free of runtime dependencies.

Covers flow guard for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Tabs are not allowed for indentation, only spaces, so this case is handled explicitly.
