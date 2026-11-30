# v16 — Unmasked scene and seamless horizon

## Delivered

- Removed paper blur/fade/scale scroll reveals, so papers are continuously rendered in their authored positions.
- Removed the delayed rock `clip-path` reveal and its CSS mask; the rock is always fully visible.
- Restricted the sky background to its upper horizon band, leaving the lake artwork behind the transparent lower edge of the mountain/cloud layer and eliminating the exposed sky-blue strip.

## Verification

- Local preview responds successfully at `http://127.0.0.1:4173/`.
- Production build was run after the change.
- Isolated browser QA found no console errors; papers are fully opaque with no filter, the lower rock has no clip path, and the responsive canvas has no horizontal overflow.
