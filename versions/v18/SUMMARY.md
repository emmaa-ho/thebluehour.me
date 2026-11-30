# v18 — Figma left-1 with Scene Editor controls

## Delivered

- Imported and optimized the three current Figma `left-1` source assets locally.
- Reconstructed the upper-left riverbank from independent rear vegetation, shore bank, and front rock layers at their Figma geometry and z-order.
- Preserved the front rock’s authored 5.52° rotation.
- Added `left-1` as a Scene Editor group and made all three child layers directly selectable on the canvas.
- Each child control supports X/Y position, proportional size, rotation, Send backward/Bring forward, per-asset Reset, and source-backed Save.

## Verification

- `npm run typecheck` and `npm run build` completed successfully.
- Browser QA found `left-1` with three Figma children, no console errors, no desktop/mobile horizontal overflow, and `object-fit: contain` for the child assets.
- The front-rock editor opened successfully with four transform fields and its initial `rotate(5.52deg)` style.
- Visual reference: `qa/v18-left-1-figma-rebuild.png`.
