# Changelog

## v1.2.0 — TJ Ritz maintenance fork (Dec 25, 2026)
- Clean modern packaging: BL2Fix/AsyncUtil/UserFeedback as loose folders
  for willow2-mod-manager; abandoned installer + bundled old SDK removed.
- Python 3.11+ fix: removed random.seed(datetime) calls.
- Unlimited Bank fixed as Expanded Bank: 50 slots per SDU (persistent),
  swap-block hack removed, Earl's bank SDU no longer deleted.
- sdk_mods paths updated.
- Bank-open lag fix (Dec 25 field proof, 70 items): removed dead
  Swap/GetInternal hooks from the inventory hot path; bank popup text
  updated to Expanded Bank. Native GFx still builds a card per stored
  item on open, so a large bank takes a few seconds by design.

## v1.1 — Flare2V & alienoliver (Mar 1, 2021, Nexus)
- Last original release. See BL2Fix/Changelog.txt for full history.
