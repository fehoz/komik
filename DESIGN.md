# fizem design notes

These design notes explain why fizem keeps its oklch diff report sorted, small and free of runtime dependencies.

Covers oklch diff for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- HSL lightness is not perceptually uniform; OKLCH is closer, so this case is handled explicitly.
