# Naming convention

## Stored filename

Use:

```text
<project-or-source>-<YYYYMMDD>-<sequence>.<ext>
```

Examples:

```text
mw-20261128-0001.png
mw-20261128-0002.png
unassigned-20261128-0003.png
```

Rules:
- lowercase ASCII;
- hyphens between tokens;
- four-digit sequence, starting at `0001` for each collection;
- extension must match the actual media format;
- no spaces, emoji, or long prompt text in filenames.

## Stable asset ID

Use a stable identifier such as:

```text
gen-20261128-0001
```

The ID remains stable if the file is moved. If the underlying bytes are replaced by a different asset, create a new ID.

## Original filename

When renaming an upload, preserve its original name in `original_filename` in the manifest. Never discard source filename information.

## Duplicate policy

Record the lowercase hexadecimal SHA-256 digest of the original bytes. Exact byte duplicates may be excluded from the canonical collection; keep a note of excluded duplicate counts. Do not infer duplication from appearance alone.
