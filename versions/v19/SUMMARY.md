# v19 — Motion reduction and bee removal

Removed the bee cursor, its transparent flower click targets, and the mouse-driven water ripple. The cleanup also removes four continuous/non-essential effects: island scroll depth, Read Me idle bobbing, arrow scroll drift, and decorative water-glint sweeps.

Retained requested motion is deliberately limited to layered riverbank scroll timing, per-child flower and weed sway, the slow cat prompt flash, smoke, and button hover.

Storage is now intentionally minimal: version snapshots no longer deploy into `public`, version notes remain available to the site, and a daily three-day archive retention task removes only expired `.tar.gz` snapshots. Regenerable `dist` and `qa` output has been cleared.
