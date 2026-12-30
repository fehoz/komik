# pagim design notes

These design notes explain why pagim keeps its norway summary report sorted, small and free of runtime dependencies.

Covers norway summary for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, so this case is handled explicitly.
