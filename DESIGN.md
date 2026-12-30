# mulex design notes

These design notes explain why mulex keeps its locale audit report sorted, small and free of runtime dependencies.

Goal: locale audit for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Number formatting swaps comma and period between locales, so this case is handled explicitly.
