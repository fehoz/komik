# xevum design notes

These design notes explain why xevum keeps its nfd audit report sorted, small and free of runtime dependencies.

Goal: nfd audit for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Unicode file names may be stored in NFC or NFD depending on the OS, so this case is handled explicitly.
