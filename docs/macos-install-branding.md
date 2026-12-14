# macOS install branding overlay

When the launcher installs a Craft app from a DMG, it places an **`iCreate ….app`** in
Applications with the Slate catalog icon and iCreate display name in Finder and the Dock.

## Behaviour

1. Locate `{title}.app` or `{CraftName}.app` on the mounted image (Photo forks ship titled).
2. Copy with `ditto`, then verify the Developer ID team when `mac_team` is set.
3. If `CFBundleDisplayName` / icons are not already iCreate, rewrite the plist and `.icns`, then
   **ad-hoc re-sign** (`codesign -s -`).
4. Swap into `/Applications/iCreate ….app` (or the chosen folder). An older Craft-named copy is
   moved to Trash when migrating.

## Gatekeeper

Ad-hoc re-sign **invalidates upstream notarization**. The first open of an overlaid upstream build
may need **right-click → Open**. Signed iCreativate forks (Phase D) skip the overlay when the
bundle is already titled and badged, so notarization can stay intact.

## Detect

`detect::macos::candidates` looks for both the iCreate title and Craft / `former_names` basenames,
matching on bundle id (including `former_bundles`).
