# iCreate product rebrand playbook

Template for forking a Craft (or Tangency) engine under **iCreativate**, matching
[icreate-photo](../icreate-photo/docs/upstream.md).

## Naming

| Catalog `id` | Upstream | iCreate title | GitHub repo | Bundle id |
|---|---|---|---|---|
| photocraft | storytold/photocraft | iCreate Photo | iCreativate/icreate-photo | za.co.icreativate.icreate-photo |
| vectorcraft | storytold/vectorcraft | iCreate Vector | iCreativate/icreate-vector | za.co.icreativate.icreate-vector |
| filmcraft | storytold/filmcraft | iCreate Video | iCreativate/icreate-video | za.co.icreativate.icreate-video |
| lightcraft | storytold/lightcraft | iCreate Light | iCreativate/icreate-light | za.co.icreativate.icreate-light |
| pdfcraft | storytold/pdfcraft | iCreate PDF | iCreativate/icreate-pdf | za.co.icreativate.icreate-pdf |
| wordcraft | storytold/wordcraft | iCreate Write | iCreativate/icreate-write | za.co.icreativate.icreate-write |
| soundcraft | storytold/soundcraft | iCreate Audio | iCreativate/icreate-audio | za.co.icreativate.icreate-audio |
| solidcraft | tangency-labs/solidcraft | iCreate Solid | iCreativate/icreate-solid | za.co.icreativate.icreate-solid |

Keep the **asset stem** = catalog `id` (`vectorcraft-0.x-macos-….dmg`) so the launcher download matcher stays unchanged until you intentionally rename releases.

## Steps

1. Fork or create `iCreativate/icreate-<product>` from upstream; add `upstream` remote.
2. Branding surface only (keep engine/features from upstream):
   - Window title, app menu, About, splash / start screen
   - Help links → geticreativ.co.za / iCreativate GitHub
   - `UPDATE_APP` / `APP_NAME` / `APP_ID`
   - Packaging: `.app` name = iCreate title, Slate icons from `branding/icon-system-2026/`
   - Bundle id `za.co.icreativate.icreate-*`; put old id in `former_bundles` in launcher `apps.json`
3. Credit upstream in About / NOTICE / ATTRIBUTION — not in the Dock icon.
4. Point launcher + web `apps.json`: `repo`, `publisher: iCreativate`, `bundle`, `former_names` / `former_bundles`.
5. Sync: `git fetch upstream && git merge upstream/main`; resolve by **keeping branding**, taking engine from upstream.

## Until a signed fork release exists

The launcher’s [macOS install overlay](../icreate-launcher/docs/macos-install-branding.md) renames/icons upstream DMGs locally (ad-hoc sign; Gatekeeper may warn).

**Catalog `repo`:** keep pointing at upstream (`storytold/…` or `tangency-labs/…`) so Install still finds release assets. Switch `repo` to `iCreativate/icreate-…` only after that fork publishes matching `id`-stem assets.

Wave-1 fork homes (branding stubs seeded; full engine mirror + rebrand next):

- https://github.com/iCreativate/icreate-vector
- https://github.com/iCreativate/icreate-video
- https://github.com/iCreativate/icreate-light
- https://github.com/iCreativate/icreate-pdf
- https://github.com/iCreativate/icreate-write
- https://github.com/iCreativate/icreate-audio
- https://github.com/iCreativate/icreate-solid
