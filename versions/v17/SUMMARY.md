# v17 — Figma left-bank layer reconstruction

## Delivered

- Downloaded the current Figma source artwork locally and optimized it into the Landing asset pipeline.
- Rebuilt `left-3` from six independently positioned child layers: background weeds, grass/sand bank, white flowers, centre rock, front rock, and water-contact rock.
- Rebuilt `left-4` from five independently positioned Figma child layers: background vegetation, left bank, large rocks, cattail flora, and the right-bank scene.
- Replaced the former `left-3` generated mask/base composition and the single-image `left-4` render with the new Figma composites.
- Extended local visual QA to assert both Figma groups, their child counts, aspect-ratio preservation, and viewport captures.

## Verification

- `npm run build` completed after syncing the new Figma assets.
- Isolated browser QA found both composites (`left-3`: 6 children; `left-4`: 5 children), no console errors, correct `object-fit: contain`, and no horizontal overflow on desktop or mobile.
- Visual captures are available under `qa/v17-left-3-figma-rebuild.png` and `qa/v17-left-4-figma-rebuild.png`.
