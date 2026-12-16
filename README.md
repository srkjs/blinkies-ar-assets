# Blinkies AR assets

Each design has an independent full-feature MindAR target under
`experiences/<id>/target-<revision>.mind`. The manifest references it through
`targetMindUrl` and declares `localTargetIndex: 0`. The existing `targetIndex` is a
stable catalog/legacy identifier, not the target's index inside its individual file.

The universal scanner asks the recognition service to identify the artwork, then
downloads only the matched design's target and media for local tracking. The default
recognition route is `/api/recognition/recognize` on the scanner's origin. The service
code and runnable setup are in the companion `blinkies/services/recognition` folder.

The initial conversion extracted all eight original target records without
recompiling. Original media, per-layer transforms, feature records, design timestamps
and indices are retained. The original combined `targets.mind` is retained for
legacy compatibility; the new scanner does not download it.

Create and update designs using the companion `blinkies-admin` application's
single-design compiler. It uploads the new target before updating the manifest.
Deletion does not recompile or reindex surviving designs. Do not switch back to an
older admin that overwrites the combined catalog and reindexes entries.

For another legacy catalog, run the lossless migration from admin:

```sh
node scripts/migrate-targets.mjs ../blinkies-ar-assets --check
node scripts/migrate-targets.mjs ../blinkies-ar-assets
```

For local end-to-end testing, keep the three repositories beside one another and
run `npm run cloud` from `blinkies`. Its launcher reads this local checkout and
serves the scanner and API together. For production, publish these assets along
with the matching admin/scanner release and deploy the recognition service; local
file changes do not update the live GitHub assets or website automatically.

## Automatic scanner rebuilds

When admin commits `manifest.json` to `main`, the
[scanner rebuild workflow](.github/workflows/rebuild-scanner.yml) triggers alpha
and production independently. Configure these GitHub Actions repository secrets:

- `NETLIFY_SCANNER_ALPHA_BUILD_HOOK`: the alpha Netlify site's build hook URL.
- `NETLIFY_SCANNER_PROD_BUILD_HOOK`: the production Netlify site's build hook URL.

Both sites must use the combined `npm run build:netlify` build. The previous
`NETLIFY_SCANNER_BUILD_HOOK` secret is no longer used. A missing hook or failed
request fails only its own job; the other site is still triggered. Manual runs
are available through Actions → Rebuild scanner recognition snapshot → Run workflow.

A successful workflow confirms that the build requests were accepted, not that
Netlify finished deploying. New designs become available after each site's build
and deployment succeed. Verify deployment status in Netlify and refresh any
already-open scanner sessions.
