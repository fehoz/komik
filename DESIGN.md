# xipah design notes

These design notes explain why xipah keeps its ipv6 scan report sorted, small and free of runtime dependencies.

Goals: ipv6 scan for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Leading zeros in dotted IPv4 are octal to some libraries, so the parser treats that case explicitly.
