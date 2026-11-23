<div align="center">
  <h1>ha-assets</h1>
  <p><strong>One visual language, from queue to result.</strong></p>
  <p><a href="./README.zh-CN.md">简体中文</a></p>
</div>

ha-assets provides the SVG visual vocabulary for MatchCoreArena-Client and SamuelClient. It gives designers and developers a coherent set of icons, states, flows, rank marks, patterns, and brand artwork.

## Why ha-assets

- **Curated at scale.** 104 SVGs map to 48 stable IDs, so references do not depend on guessed filenames.
- **Sized for the interface.** Icon, flow, and mode families include size variants for different display contexts.
- **Theme-aware by design.** `currentColor` and `--ha-*` variables connect artwork to host colors and states.
- **Easy to review.** A browser contact sheet presents the collection by group for visual inspection.

## Learn more

- [Asset catalog and stable IDs](manifest.json) — machine-readable inventory
- [Browser contact sheet](preview.html) — grouped visual preview
- [Brand marks](brand/) — MatchCore and Samuel artwork
- [Repeating patterns](patterns/) — tileable background graphics

## Boundary

This is not an npm package, and `<img>` usage cannot inherit host CSS theming.

## License

No license is declared in this repository.
