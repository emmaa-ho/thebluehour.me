# v17 — Figma left-bank layer reconstruction

## Requested change

- Replace the Landing page's existing `left-3` and `left-4` composite artwork with the separated child layers from the current Figma Testing board.

## Guardrails

- Use Figma's current child-layer geometry and depth order as the rendering source of truth.
- Preserve each child image's aspect ratio; no child asset may be stretched.
- Keep the authored Landing JSON positions, pool, existing interaction choreography, and saved editor settings unchanged.
- Keep the imported Figma artwork local and optimized for localhost use.
