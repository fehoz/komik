# qoxas design notes

These design notes explain why qoxas keeps its inline fix report sorted, small and free of runtime dependencies.

Covers inline fix for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently, so this case is handled explicitly.
