# v18 — Figma left-1 with Scene Editor controls

## Requested change

- Update the Landing page with the current Figma `left-1` artwork.
- Synchronize the new separated `left-1` assets with Scene Editor controls.

## Guardrails

- Render every current Figma child asset in its authored position and depth order.
- Preserve every child asset’s natural aspect ratio; resizing must never stretch it.
- Expose individual child position, proportional size, rotation, and layer-order controls, with source-backed Save and per-asset Reset.
- Preserve existing saved Scene Editor values and the canonical Landing composition outside `left-1`.
