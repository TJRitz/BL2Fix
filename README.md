# BL2Fix — Updated (TJ Ritz maintenance fork)

Borderlands 2 overhaul mod: loot, progression, pacing, balance and endgame
rebalanced, with quality-of-life options you can toggle in Mod Options.

**Original mod by Flare2V (design) and alienoliver (programming).**
Full original credits: apple1417 (PythonSDK/NoAds), c0dycode (Hex Multitool),
FromDarkHell (cutscene disabler/UCP), Abahbob (PythonSDK/pauseinair),
ShadowEvil and the UCP Team. Original Nexus page:
https://www.nexusmods.com/borderlands2/mods/277

This fork exists because the original installer was abandoned and now breaks
modern installs: it bundles the old PythonSDK and downgrades the current
willow2 mod manager. This version ships clean for the modern SDK.

## Install (modern PythonSDK / willow2-mod-manager)

1. Install the current PythonSDK: https://github.com/bl-sdk/willow2-mod-manager
2. Extract the release zip and drop the `BL2Fix`, `AsyncUtil` and
   `UserFeedback` folders into your `Borderlands 2/sdk_mods` folder.
   (Loose folders, not .sdkmod files: the modern SDK only runs legacy
   mods from folders.)
3. Launch the game and enable BL2Fix in the Mods menu.

**Do not run the old BL2Fix installer.** It installs an obsolete SDK.

Level cap (72/80) is still a Hex Multitool change, done separately:
https://github.com/c0dycode/Borderlands-Hex-Multitool

## What changed in this fork (v1.2.0)

- Removed the abandoned installer and its bundled obsolete PythonSDK.
- Clean loose-folder packaging for willow2-mod-manager (legacy-compat layer;
  .sdkmod files are never treated as legacy mods by the SDK).
- Fixed Python 3.11+ crash: `random.seed(datetime)` calls removed.
- **Fixed Unlimited Bank item loss.** The old hack blocked withdrawals on
  swap without raising real capacity, so overflow items truncated when the
  bank closed/reopened, and it removed Earl's bank SDU, stranding eridium
  upgrades. Now "Expanded Bank" raises slots per SDU (50), which persists
  in your save via SDU count, and Earl's SDU stays in his shop.
- Updated stale `Binaries/Win32/Mods` paths to `sdk_mods`.
- Bank-open lag reduced: removed dead Swap/GetInternal hooks from the
  inventory hot path. The game's own bank UI still builds a card for
  every stored item, so a large bank takes a moment to open.

## Status

v1.2.0 released Dec 25, 2026. Field-tested in game: about 70 items
deposited in the bank, still there after closing/reopening the bank and
after leaving and reloading the character. Back up your saves before
installing any overhaul mod.

## License

This maintenance fork is released under the GNU General Public License
v3.0 (GPL-3.0) — see [LICENSE](LICENSE). The original BL2Fix was released
without a license; original authors Flare2V and alienoliver are credited
in full above, and TJ Ritz's maintenance fork, fixes, and packaging are
provided under GPL-3.0.
