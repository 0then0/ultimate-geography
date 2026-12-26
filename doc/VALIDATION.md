# Validation

Run the [build and test commands](BUILD.md#checks-and-releases) from a checkout.
The tests use disposable Anki collections. They require no account or personal
collection. Reports and rendered HTML go to `build/qa/`.

## Update compatibility

The suite imports the seven GitHub packages together and the AnkiWeb bundle
in a separate collection. It checks the published model IDs and names,
deck paths, counts and media. It schedules a review in each language, simulates
older note text, then imports twice using **If newer** without merging note types.
Fields, tags and image content are compared with the build. Card IDs, scheduling
and review logs must survive. This tests each channel independently.

The public package checks also test independent rebuilds and installation in
both language orders. For the historical Russian baseline, use
`utils/audit_reference.py /path/to/reference.apkg` or pass `--reference` to
`utils/verify_release.py` in the export environment. The reference is optional.

## Layout

After running `verify_release.py`, use `node utils/verify_layout.cjs` with
an existing Playwright and Chromium installation. Set `NODE_PATH` for a shared
Node package directory and `UG_CHROMIUM_PATH` for an external browser.
The script checks light and dark themes at 360, 393, 412 and 1920 CSS pixels.
Inspect screenshots for wrapping, clipping and legibility. Browser checks do
not cover native mobile clients or AnkiWeb publication.

## 2026-12-26 release

All seven standard APKGs retain the exact deck and model names, model IDs,
323 note GUIDs, 996 cards and 564 referenced media files per language.
Source checks, 12 tooling tests and Ruff passed. The pronunciation audit
covers 3,815 names with 3,280 readings and 535 documented exemptions.

The seven 2026.10.27 ZIPs and embedded APKGs matched the published SHA-256
checksums. Run `python utils/verify_release.py --previous-release build/qa/previous`
with those ZIPs to repeat the migration check. Anki 26.9.3 imported each
update twice with the if-newer setting after one scheduled review. Card IDs,
scheduling and review history were preserved. All fields and media matched
the build. Both installation orders yielded 2,261 notes and 6,972 cards.
These checks use disposable collections and do not test AnkiWeb publication.
