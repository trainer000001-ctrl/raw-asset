# Manual upload workflow

## 1. Prepare the file

1. Select the correct date collection.
2. Preserve the original file bytes.
3. Assign the next unused sequence number.
4. Verify the file extension matches the media type.
5. Check for an existing filename and SHA-256 duplicate.

## 2. Upload using GitHub website

1. Open `trainer000001-ctrl/raw-asset`.
2. Navigate to the collection's `images/` folder.
3. Choose **Add file → Upload files**.
4. Select the image and confirm its destination path.
5. Use a descriptive commit message, for example:
   `assets: add gen-20261128-0001`.
6. Commit to `main` after checking the path and filename.

GitHub browser uploads are limited to 25 MiB per file. See [Adding a file to a repository](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository).

## 3. Files above browser limit

- Above 25 MiB: use Git CLI or GitHub Desktop rather than the browser uploader.
- Above 50 MiB: GitHub warns about regular Git file size.
- Above 100 MiB: regular Git blocks the file; use Git LFS or external object storage.
- Git LFS has separate storage and bandwidth quotas. Review the quota before uploading a large batch.

See [About large files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).

## 4. Update manifest after successful upload

Only after the file is visible in the target branch:

1. Add its entry to `collection.json`.
2. Record `id`, `file`, `media_type`, `size_bytes`, and `sha256`.
3. Record `original_filename` when the stored name differs.
4. Add dimensions, project, prompt summary, and tags only when known.
5. Increment `inventory.uploaded_files`.
6. Change status from `pending_manual_upload` to `in_progress`; use `complete` only when all expected unique files are uploaded and verified.
7. Update the corresponding item in root `catalog.json`.

Never count a file merely because it was selected in the upload dialog. It must be committed, visible, and verified.

## 5. Verification checklist

- The file opens from the repository.
- Path and filename are correct.
- File size matches the local source.
- SHA-256 matches, when local hashing is available.
- Manifest path and metadata are correct.
- No secret, personal data, or unapproved material was included.

## 6. Commit discipline

- Keep commits focused by collection or small logical batch.
- Do not overwrite existing assets silently.
- Do not force-push for routine asset additions.
- ZIP archives are distribution packages, not individual files in `images/`.
- Never commit access tokens, credentials, or private user data.

## 7. Collection statuses

| Status | Meaning |
|---|---|
| `pending_manual_upload` | Collection prepared; no images uploaded |
| `in_progress` | Some images uploaded and verified |
| `complete` | All expected unique images uploaded and verified |
| `blocked` | Upload cannot proceed; reason documented |
