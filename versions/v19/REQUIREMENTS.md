# v19 — Motion reduction and bee removal

## Request

- Remove the bee hover/click cursor interaction.
- Remove the mouse-driven water-ripple interaction.
- Make the landing scene less resource-intensive by removing non-essential continuous micro-motion.
- Keep the requested plant, flower, button, smoke, and layered riverbank behaviour.

## Acceptance checks

- No bee cursor, flower hotspot overlay, or flower beacon ring remains in the DOM.
- No mouse-driven ripple DOM or pointer-driven water hit testing remains.
- Island depth motion, Read Me idle bob, arrow scroll drift, and water glint sweeps are absent.
- The existing flower and weed motion remains intentionally varied by child asset.
- The right/left riverbank groups retain their reversible, staggered child-layer scroll timing.
- Typecheck and production build succeed.

## Storage retention

- Keep version Markdown notes indefinitely for lightweight change history.
- Keep complete `.tar.gz` source snapshots for three days only.
- Never copy source snapshots into `public`; only copy version Markdown notes needed by the site.
- Allow regenerable `dist` and `qa` output to be removed.
