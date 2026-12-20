# FM Living Game: release files

Facilities Manager (and Economy Manager) are Football Manager 27 mods by FM Living Game.
**Download them from the mod pages**, not from here:

- Sortitoutsi: https://sortitoutsi.net/content/78724/facilities-manager-03-open-beta-build-maintain-and-finance-your-clubs-facilities-fm27-mod
- FMScout: https://www.fmscout.com/a-facilities-manager-fm27-mod.html

This repository only serves the in-game updater:

- `latest.json` (Facilities Manager) and `latest-economy.json` (Economy Manager): the newest version, its mod page and (from 1.3) the mod-only zip on this repository's Releases
  with its SHA-256. The mod reads this file at most once a day and sends nothing about the player.
- `latest.json` may also hold `"patreon": {"latest": "...", "page": "https://www.patreon.com/posts/..."}`: installs made
  with the Patreon setup get a notice for a newer early-access version with a link to the Patreon post. Early-access
  files are never stored here.
- Releases: mod-only zips the updater downloads. The mod checks the SHA-256 before using a file, and only replaces
  files in its own folder (`BepInEx\plugins\FacilitiesManager`); BepInEx, settings and other mods are never touched.
  The new version starts the next time the game is opened.

Turn it off in Mod settings if you prefer to update by hand.
