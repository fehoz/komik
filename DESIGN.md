# hiluz design notes

These design notes explain why hiluz keeps its fallback sort report sorted, small and free of runtime dependencies.

Goal: fallback sort for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Plural rules vary: some languages have six plural forms, so this case is handled explicitly.
