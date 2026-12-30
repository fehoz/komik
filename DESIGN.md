# woliz design notes

These design notes explain why woliz keeps its unc scan report sorted, small and free of runtime dependencies.

Goal: unc scan for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Symlinks can make two different paths point to one file, so this case is handled explicitly.
