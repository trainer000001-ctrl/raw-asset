# raw-asset

Repository untuk menyimpan **aset mentah** lintas proyek: gambar, ilustrasi, media hasil generasi, dan sumber visual yang memiliki provenance jelas.

## Prinsip repository

1. **Raw-first** — file asli tidak di-resize, di-recompress, atau diubah formatnya.
2. **Traceable** — setiap file tercatat pada manifest koleksinya.
3. **Date-based** — koleksi dipisahkan menurut tanggal koleksi dan timezone yang eksplisit.
4. **Deduplicated** — duplikasi byte-identik dikenali menggunakan SHA-256.
5. **No silent overwrite** — file yang ada tidak ditimpa tanpa ID dan riwayat baru.
6. **Metadata separated** — prompt, tags, deskripsi, dan provenance berada di manifest.
7. **Public-safe** — hanya unggah materi yang memang boleh dipublikasikan.

## Struktur

```text
assets/
  generated/
    inbox/
      YYYY/
        MM/
          DD/
            README.md
            collection.json
            images/
    <project-slug>/
      YYYY/
        MM/
          DD/
            README.md
            collection.json
            images/
  reference/
  source/
docs/
schemas/
catalog.json
```

- `generated/inbox`: aset generated yang belum diklasifikasikan ke proyek tertentu.
- `generated/<project-slug>`: aset generated yang sudah diklasifikasikan.
- `reference`: referensi visual yang secara eksplisit boleh disimpan.
- `source`: aset sumber eksternal dengan asal-usul yang jelas.
- `catalog.json`: indeks tingkat repository.
- `collection.json`: manifest setiap batch koleksi.

## Koleksi yang disiapkan

Koleksi **28 November 2026** disiapkan untuk 139 PNG unik. File gambar belum diunggah; unggah manual satu per satu ke:

`assets/generated/inbox/2026/11/28/images/`

Lihat [README koleksi](assets/generated/inbox/2026/11/28/README.md) dan [manifest](assets/generated/inbox/2026/11/28/collection.json).

## Prosedur dan status ingest

- [Status inventaris dan backlog upload](docs/INGESTION-STATUS.md)
- [Struktur aset](docs/ASSET-STRUCTURE.md)
- [Konvensi penamaan](docs/NAMING-CONVENTION.md)
- [Upload dan verifikasi manual](docs/UPLOAD-WORKFLOW.md)
- [JSON Schema manifest](schemas/asset-manifest.schema.json)

## Batas ukuran GitHub

Upload melalui browser memiliki batas 25 MiB per file. File besar perlu diunggah melalui Git CLI/GitHub Desktop atau Git LFS sesuai ukuran dan pola pemakaian. Periksa [dokumentasi GitHub tentang file besar](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).

## Status

Fondasi repository dan metadata koleksi sudah disiapkan. Jumlah file pada manifest hanya dinaikkan setelah file benar-benar terlihat di branch dan lolos verifikasi.
