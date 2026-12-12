# Scratchpad — BV-BRC-Docs

## Current task (2026-08-10)
PredictStructure tutorial screenshots + docs cleanup + local docs build/host.

## Done
- **Cropped browser chrome** from all tutorial screenshots in
  `docroot/tutorial/predict_structure/images/` using `sips`:
  - 02/03/03b/04: `sips -c 1695 2900 --cropOffset 174 0` (2900x1870 → 2900x1695).
    Viewport top = y174 (row where the BV-BRC nav blue `rgb(0,90,148)` starts).
  - 05: `sips -c 1232 2352 --cropOffset 340 48` (2448x1620 → 2352x1232) —
    also trims the DevTools "debugging" pink highlight border.
- **Added `01_signin.png`** (was referenced at `predict_structure.md:38` but missing).
  Captured headless: `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
  --headless=new --force-device-scale-factor=2 --window-size=1450,848
  --virtual-time-budget=20000 --screenshot=out.png https://www.bv-brc.org/`
  then drew a red highlight box around the Sign In button (BMP pixel edit → sips → png).
- **Replaced `alpha.bv-brc.org` → `www.bv-brc.org`** in `predict_structure.md`
  (lines 36, 66). Repo convention is `https://www.bv-brc.org/app/<App>`.
- **Built + hosted docs locally**:
  - `docker build -t bvbrc-docs-sphinx -f docker/Dockerfile .`
  - `docker run --rm -v "$PWD:/doc_repo" -w /doc_repo/docroot bvbrc-docs-sphinx make html`
    → succeeded, 286 warnings (all pre-existing, none in predict_structure).
  - `docker run -d --name bvbrc-docs-web -p 8080:80 \
      -v "$PWD/docroot/_build/html:/usr/share/nginx/html:ro" \
      -v /private/tmp/bvbrc-nginx-conf:/etc/nginx/conf.d:ro nginx:alpine`
    → http://localhost:8080 (CORS conf mirrors singularity/nginx.conf.template).

## Key gotchas
- `sips --cropOffset` silently no-ops if `offset + size == image dimension`;
  must be strictly inside (hence height 1695 not 1696).
- Docker on macOS cannot bind-mount a single file under `/tmp` (symlink to
  `/private/tmp`) — mount the containing directory instead.

## Known issues / next steps
- `02_workspace_upload.png` and `04_submit_toast.png` still carry a faint pink
  DevTools debug-highlight tint on the nav-bar top and left/right/bottom edges.
  Only a recapture (dev instance at localhost:3000, currently down) fixes it cleanly.
- `docroot/quick_references/images/predict_structure_service_images/` is empty
  (`.gitkeep` only) — the service quick-reference page has no screenshots.
- Other repo files still reference `alpha.bv-brc.org` (e.g.
  `docroot/data_protocols/old_*.rst`) — left untouched, out of scope.
- Nothing committed yet; changes are in the working tree on `master`.
