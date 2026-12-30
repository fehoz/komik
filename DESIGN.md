# qiqig design notes

These design notes explain why qiqig keeps its ratio guard report sorted, small and free of runtime dependencies.

Covers ratio guard for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The abbreviation m can mean metre or minute depending on context, so this case is handled explicitly.
