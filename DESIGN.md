# xazag design notes

These design notes explain why xazag keeps its zip64 count report sorted, small and free of runtime dependencies.

Goal: zip64 count for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Entries with ../ in the name can write outside the target directory (zip slip), so this case is handled explicitly.
