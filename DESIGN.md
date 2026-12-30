# kiruj design notes

These design notes explain why kiruj keeps its unc fix report sorted, small and free of runtime dependencies.

Goal: unc fix for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Windows accepts both slashes but some APIs only one, so this case is handled explicitly.
