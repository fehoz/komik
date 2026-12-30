# wapok design notes

These design notes explain why wapok keeps its addr trace report sorted, small and free of runtime dependencies.

Covers addr trace for email addresses and headers. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Internationalized addresses need SMTPUTF8 support end to end, so this case is handled explicitly.
