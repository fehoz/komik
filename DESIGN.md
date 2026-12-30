# libon design notes

These design notes explain why libon keeps its plural scan report sorted, small and free of runtime dependencies.

Goal: plural scan for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Plural rules vary: some languages have six plural forms, so this case is handled explicitly.
