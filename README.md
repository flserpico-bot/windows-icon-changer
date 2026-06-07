# Windows Icon Changer

A free, open Windows 11 file & folder icon changer — backed by a library of
**360,205 open-licensed icons**, distributed as downloadable packs.

> **Status:** icon pack releases are live; the Windows app is in development.

## Icon packs

Packs are published as release assets under the
[`packs-v1`](https://github.com/flserpico-bot/windows-icon-changer/releases/tag/packs-v1)
release:

- **128 pack archives** (`<pack>_v<semver>.zip`) — multi-resolution `.ico` files
  (16/24/32/48/256 px), partitioned by source/theme, every pack ≤ 256 MB.
  Each archive embeds `LICENSES/` (full SPDX license texts), `CREDITS.txt`
  (per-icon attribution), and a `pack.json` manifest.
- **`index.json`** — the master catalog manifest: every pack's version,
  size, and `sha256`, plus the catalog version and download base URLs.
- **`index.json.minisig`** — [minisign](https://jedisct1.github.io/minisign/)
  signature over `index.json`.
- **`catalog.sqlite`** — browse index (FTS5) of all 360,205 icons with
  per-icon pack membership, names, and facets ("browse by category,
  download by theme").
- **`sources_v1.0.0.zip`** — Corresponding Source bundle (original SVG/raster
  sources for the entire icon pool), provided to satisfy GPL/copyleft source
  requirements for the copyleft-licensed subset.
- **`minisign.pub`** — copy of the signing public key.

## Verifying downloads

The catalog manifest is signed with minisign. The signing public key is:

```
RWRgrYvkKDfC0/x8p7YJ3Od3M9yxIfT7t4GyPQX6SwA5XahZNcg77WJP
```

Verify the manifest, then verify each pack against the `sha256` recorded in it:

```sh
minisign -Vm index.json -P RWRgrYvkKDfC0/x8p7YJ3Od3M9yxIfT7t4GyPQX6SwA5XahZNcg77WJP
sha256sum <pack>.zip   # compare to the sha256 in index.json
```

## Licensing

Every icon in the library carries a verified open license (per-icon
resolution for mixed-license aggregators). The whitelist spans public
domain, permissive (MIT/Apache/CC-BY...), and copyleft (GPL/CC-BY-SA...)
licenses; non-commercial, no-derivative, and personal-use-only material is
excluded. Full license texts ship inside every pack archive, attribution in
`CREDITS.txt`, and copyleft source in the `sources_v*.zip` bundle.

The application source code will be published in this repository.
