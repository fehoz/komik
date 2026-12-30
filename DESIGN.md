# cojow design notes

These design notes explain why cojow keeps its alpn guard report sorted, small and free of runtime dependencies.

Covers alpn guard for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Wildcards cover exactly one label, not sub-subdomains, so this case is handled explicitly.
