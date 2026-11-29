# Asset ingestion status

Last verified: 2026-11-29
Repository: `trainer000001-ctrl/raw-asset`
Target branch: `main`

## Summary

The repository foundation is committed and verified. This document tracks the current image-ingestion backlog. Counts below distinguish files recovered locally from files actually committed to GitHub.

## Date inventory

| Collection date (Asia/Jakarta) | Recovered files | Unique files | Duplicate copies excluded | GitHub uploads | State |
|---|---:|---:|---:|---:|---|
| 2026-11-27 | Not available in the accessible library search | Unknown | Unknown | 0 | Needs source recovery |
| 2026-11-28 | 242 | 139 PNG | 103 | 0 | Ready for manual upload |

### 2026-11-28 verified collection

- Unique source files: **139 PNG**.
- Duplicate handling: exact byte duplicates were detected using SHA-256; 103 duplicate copies were excluded.
- Total size of unique original PNGs: **324,004,252 bytes** (about 309 MiB).
- Largest individual file: **4,097,912 bytes** (about 3.91 MiB).
- All 139 unique files are below GitHub's 25 MiB browser-upload limit.
- Four ZIP distribution parts were prepared separately; those ZIP files are not image assets and are not committed to this repository.
- The originals must remain unchanged. Do not resize, recompress, or convert them for ingestion.

The source files are staged locally in the ChatGPT working collection. **They have not been uploaded to GitHub.** The collection manifest currently records 139 expected unique files, 0 uploaded files, and an empty verified-file list. This is intentional: do not mark an image as uploaded before it appears on the target branch.

## Upload target

`assets/generated/inbox/2026/11/28/images/`

Collection manifest:

`assets/generated/inbox/2026/11/28/collection.json`

## Manual ingestion sequence

1. Upload one original PNG into the target `images/` directory.
2. Confirm the image appears in the GitHub folder and opens correctly.
3. Record the stored path, original filename, byte size, and SHA-256 in `collection.json`.
4. Increment `inventory.uploaded_files` only after verification.
5. Keep status `pending_manual_upload` until the first verified image; then use `in_progress`.
6. Mark `complete` only after all 139 unique images are present and verified.
7. Update root `catalog.json` whenever the collection status or uploaded count changes.

Suggested commit message per image:

`assets: add mw-20261128-XXXX`

Use the next unused four-digit sequence number. Follow `docs/NAMING-CONVENTION.md`; preserve the source filename in the manifest when renaming.

## Recovery requirement for 2026-11-27

The prior library scan did not locate accessible image files for 27 November. This does **not** prove that no images were generated on that date. Do not create a fake inventory or mark the date complete. If those source files become available, run the same exact-byte deduplication and manifest process before upload.

## Operational limitation

This repo is prepared for manual uploads. Uploads must be performed during an active session or by the repository owner through GitHub's web interface/Git client. No future/background upload is implied by this plan.
