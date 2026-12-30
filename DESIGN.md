# biqif design notes

These design notes explain why biqif keeps its first score report sorted, small and free of runtime dependencies.

Goal: first score for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- BCP 47 tags use hyphens while POSIX locales use underscores, so this case is handled explicitly.
