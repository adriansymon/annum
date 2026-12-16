# ANNUM.

**From Intention to Reflection.**

An annual personal design exhibition by Adrian Symon. Each calendar year develops its own original visual identity, informed by that year's narrative. The Intention Edition looks ahead; the Reflection Edition looks back. ANNUM. begins with the 2026 Reflection Edition.

## 2026: A Year of Becoming

- Concept: The Golden Current
- Artistic interpretation: Organic Fluidity, inspired by contemporary Taiwanese cultural exhibition design
- Composition: Monumental Horizon
- Material: Satin Liquid Current, with frosted sapphire glass headlines
- Palette: deep sapphire, glacier blue, teal, amber gold and warm ivory
- Format: A2 portrait, 420 × 594 mm

The artwork is the approved December 17, 2026 composition. It represents the experiences and reflection available at approval time, not a claim that the calendar year has ended. No unconfirmed 2027 goals or personal journal details are included.

## GitHub Pages deployment

1. Create or rename the repository to [`adriansymon/annum`](https://github.com/adriansymon/annum).
2. Extract `annum-v1.0.0.zip` and upload the contents (not the enclosing ZIP) at the root of the repository. Keep the `assets` directory and filenames intact.
3. From **Settings → Pages**, choose **Deploy from a branch**, the `main` branch, and `/ (root)`.
4. Once published, the intended URL is `https://adriansymon.github.io/annum/`.

No servers, build steps, API keys, external dependencies or external fonts are required. Open `index.html` with its relative assets folder intact for local viewing.

## Project structure

```
index.html
README.md
assets/
  2026/
    annum-2026-reflection.webp
    annum-2026-reflection-a2.png
    annum-2026-reflection-a2.pdf
```

- `index.html`: single-file bilingual exhibition website with responsive Satin Liquid Glass styling, annual archive, mobile navigation and full-viewport gallery. The language preference is stored on the visitor's own browser. The artwork viewer supports keyboard + / −, 0 to fit, Escape to close, mouse drag, touch scrolling, and zoom controls.
- `.webp`: optimized digital preview of the approved poster.
- `.png`: 4,961 × 7,016 pixel A2 print export with 300 dpi metadata, faithfully resampled from the 1,054 × 1,492 pixel approved artwork. Resampling does not create new native image detail.
- `.pdf`: one A2-sized page containing a high-quality raster reproduction of the same artwork, RGB, no added bleed. It is not a vector or certified CMYK prepress PDF. Confirm print-provider color, bleed and resolution requirements and request a physical proof for professional printing.

## Annual growth

The `CATALOG` array in `index.html` contains year-specific asset paths, edition labels, bilingual titles and availability. Add a new record and its artwork assets to extend the archive. The 2027 Intention Edition is deliberately listed as forthcoming only.

Every new calendar year may receive a completely redesigned exhibition layout, typography, palette and artistic concept. Keep `CATALOG` and earlier assets intact when updating the annual skin, and preserve bilingual content, download links, viewer accessibility and public-safe scope. Old artworks remain unchanged and downloadable.

ANNUM. is an original personal collection with AI-assisted visual design. The project does not reproduce an existing Taiwan Design Expo visual identity.
