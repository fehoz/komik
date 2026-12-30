# jemet design notes

These design notes explain why jemet keeps its privacy map report sorted, small and free of runtime dependencies.

Goal: privacy map for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Resizing tools often drop metadata silently, so this case is handled explicitly.
