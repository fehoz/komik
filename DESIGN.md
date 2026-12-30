# roded design notes

These design notes explain why roded keeps its rational report report sorted, small and free of runtime dependencies.

Goal: rational report for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- EXIF date-times have no time zone unless the offset tags are present, so this case is handled explicitly.
