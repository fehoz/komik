# quhev design notes

These design notes explain why quhev keeps its mixed stats report sorted, small and free of runtime dependencies.

Covers mixed stats for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely, so this case is handled explicitly.
