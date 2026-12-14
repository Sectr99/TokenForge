# Changelog

## [3.0.1] - 2026-12-14

### Added
- A short "How to make a VTT token" guide below the tool
- Search and link-preview tags: a descriptive title and description, canonical URL, Open Graph and Twitter Card tags with `assets/og.jpg`, and `WebApplication` structured data
- `robots.txt` and `sitemap.xml`

### Fixed
- Footer links pointed at the old `Sectr99/Tokenizer` repository name

## [3.0.0] - 2026-10-26

### Changed
- Redesigned in the DungeonTools style: bone paper and ink, Oswald and Crimson Pro, ruled numbered panels, light and dark mode (Auto/Light/Dark)
- Preview and Download stay in view on desktop; on phones the Download button sticks to the bottom
- Portraits can be dropped or chosen straight on the preview
- Exports are named after the portrait (`goblin-token.png`)
- Removed Tailwind and daisyUI; the CSS is plain and there is no build step
- New border art for all 10 borders, redrawn from the originals with a solid, fully opaque band (the old art was 15–35% semi-transparent, so the page showed through the metal); WebP, 0.9 MB in total

### Added
- Paste a portrait with Ctrl+V / Cmd+V
- Export size: 256, 512 or 1024 px; larger sizes redraw the portrait from its source pixels
- Pinch to zoom on touch screens
- Custom borders get their cut radius detected from the image instead of a fixed 180
- Settings are remembered between visits (border, cut radius, adjustments, rotation, size, ring)
- Free rotation slider (−180° to 180°) next to Rotate 90°; double-click the preview to recentre
- Keyboard control: border tiles and the upload area are buttons; arrow keys nudge the portrait, + and − zoom
- An error message when a dropped file is not a PNG, JPG or WEBP

### Fixed
- The safe-area ring now marks exactly where the portrait is cut (it sat 20px inside before); built-in radii updated to match
- File names with `<` or `&` broke the upload label

### Removed
- Torch emoji, flicker animation and the random background canvas

## [2.1.0] - 2026-06-15

### Added
- **Image adjustments panel** — collapsible sidebar section with brightness, contrast, and saturation sliders (0–200, default 100)
- **Flip horizontal** — mirror the portrait with one click; click again to restore
- **Rotate 90°** — rotate the portrait clockwise in 90° increments
- **Reset adjustments** button — restores all sliders and transforms to default in one click
- All adjustments apply only to the portrait layer; the border is unaffected

## [2.0.0] - 2026-06-15

### Added
- Rebuilt UI with Tailwind CSS v4 and daisyUI v5
- Canvas-first layout: preview is the hero element with compact flanking sidebars
- Collapsible Safe Area panel with clip-radius slider and safe-ring overlay
- Cloudflare Pages deployment with auto CSS build via `wrangler.jsonc`
- Custom torch-glow dark fantasy theme

### Changed
- Moved from self-contained single-file to a build-step static site (Tailwind CLI)
- Header centered with flanking torch emojis using CSS grid (1fr auto 1fr)
- Layout capped at 1400px max-width, centered on wide displays

## [1.1.0] - 2025-06-14

### Added
- 9 high-quality hand-crafted token borders from asset sheet:
  Celtic Gold, Vine Serpent, Blood Ruby, Runic Amethyst,
  Sapphire Knot, Dragon Coil, Dwarven Rune, Iron Barb, Copper Vine
- Black background auto-stripped from border sheet on import

### Changed
- Replaced procedurally generated placeholder borders with real assets
- Iron Ring (original uploaded border) retained as first option

## [1.0.0] - 2025-06-14

### Added
- Initial release with dungeon-themed UI and animated background
- 9 procedural placeholder borders
- Portrait upload, drag/zoom/scale, transparent PNG export
