# luxez design notes

These design notes explain why luxez keeps its fqdn count report sorted, small and free of runtime dependencies.

Covers fqdn count for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL, so this case is handled explicitly.
