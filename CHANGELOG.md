# Changelog

## 0.4.1 (2026-12-06)

- Dependency updates:
  - Bump the actions group with 4 updates (#7)

## 0.4.0 (2026-11-25)

- Speaks VGI protocol 3.4: require vgi-python `>=0.55.1,<0.56`; uv.lock re-locked. This release
  needs Haybarn 2.0.1 (or stock DuckDB 2.0 with `INSTALL vgi FROM query_farm`): Haybarn 2.0.0
  loads a 3.3 `vgi` extension that cannot attach it.
- SQL tests run on haybarn-unittest 2.0.1rc3 (CI and Makefile).
- New `serve` extra (`vgi-python[http,oauth]`); the Docker image installs it, so the image runs in
  Orchard hosted mode (`VGI_ORCHARD_HOSTED=1` with VGI_JWT_ISSUER, VGI_JWT_AUDIENCE,
  VGI_JWT_JWKS_URI and VGI_SIGNING_KEY).

## 0.3.4 (2026-11-16)

- Require vgi-python `>=0.52.2,<0.53`; uv.lock re-locked.
- Move to Python 3.14: `requires-python >=3.14`, CI, the Docker image and lint tooling target 3.14.

## 0.3.3 (2026-11-14)

- Docs link to upstream sources: the catalog docs now link the Mapbox Vector Tile, PMTiles v3
  and MBTiles specifications (vgi-lint VGI183).
- The `main` schema comment is now a one-line summary; its Markdown docs no longer repeat it
  (vgi-lint VGI102).

## 0.3.2 (2026-11-14)

- Examples return the same rows for every user, not only inside a checkout of this repo
  (vgi-lint VGI516/VGI913): they read the committed fixtures (`sample.pmtiles`,
  `edges.pmtiles`, `0-0-0.mvt`, `xyz/`) over HTTP from the v0.3.1 release tag instead of
  repo-relative `test/fixtures/` paths. The MBTiles fixture is local-only (SQLite), so the
  `tileset_layers`/`tileset_metadata` examples use the PMTiles fixture and the `mvt_decode`
  example decodes XYZ tiles fetched with `read_blob`. The SQL surface is unchanged.

## 0.3.1 (2026-11-14)

- The catalog comment (the worker's one-line description in directories) is now a short
  plain-text sentence instead of the Markdown overview, which stays in the catalog's
  `vgi.doc_md` tag.
- Composed example queries and a roads-crossing-areas agent task. The SQL surface is unchanged.

## 0.3.0 (2026-11-12)

- Speaks VGI protocol 3.3 (vgi-python `>=0.51.0,<0.52`). The vgi DuckDB extension matches
  the protocol's major and minor version exactly, so the current extension refuses 0.2.x
  workers and this release needs the current extension. The SQL surface is unchanged.

## 0.2.2 (2026-11-11)

- Written archives get normal file permissions (0666 minus the umask, or those of the file
  they replace) instead of the temporary file's 0600, which a web server running as another
  user couldn't read.

## 0.2.1 (2026-11-11)

- `tile_edges := 'merge'` no longer slows to a crawl on long lines spread over many tiles.
  Decoded neighbour tiles were cached by count (256), and once a read covered more tiles
  than that, each feature's walk re-decoded tiles the previous walk had evicted: 2,000
  random lines over 653 tiles took over 10 minutes instead of 3 s. The cache is now sized
  by memory (256 MiB of decoded pieces), skips tiles whose pieces are all written, and
  evicts those first. Each tile is decoded once unless a read's pieces exceed the budget.

## 0.2.0 (2026-11-11)

Write vector tilesets: `COPY (SELECT ...) TO 'out.pmtiles' (FORMAT 'mvt.pmtiles')`.

- One row per feature; a `layer` column writes several layers in one COPY. `feature_id`
  becomes the id, a `properties` column of JSON objects is expanded, other columns become
  typed attributes, so `read_tiles` output writes back.
- Clip with a buffer, per-zoom simplification, snapping to the tile grid with validity repair,
  MVT 2.1 winding; per-feature zoom ranges (`minzoom_column`, `maxzoom_column`).
- Clustered PMTiles v3 with `vector_layers` metadata, identical tiles stored once, written to a
  temporary file and renamed into place. Fails with the tile's address rather than drop
  features when a tile passes `max_tile_bytes`.
- `make conformance` also checks the writer: mapbox-vector-tile must read every written tile
  exactly like this worker's decoder, and every polygon must be valid.
- Local tilesets are no longer held open (memory-mapped) between reads, so on Windows a
  tileset the worker has read can still be replaced or deleted.

## 0.1.0 (2026-11-10)

First release: decode Mapbox Vector Tiles from PMTiles (local or HTTP range), MBTiles,
XYZ templates and single `.mvt` files into DuckDB rows with `GEOMETRY` and JSON columns.

- `read_tiles`, `read_mvt`, `mvt_decode`, `tileset_layers`, `tileset_metadata`.
- `ATTACH ... (TYPE vgi, tileset '...')`: one table per layer, with typed attribute columns.
- Spatial filters (`ST_Intersects` and friends) choose which tiles are read.
- `tile_edges` (`merge` by default): one row per feature across tile edges.
- Decoder conformance: Mapbox mvt-fixtures, mapbox-vector-tile feature-by-feature on
  real tilesets, GDAL, and fuzzing (`make conformance`).
- Hardening: 64 MiB decompressed-tile cap, 128 MiB HTTP response cap, refusal of servers
  that ignore `Range`, decode errors that name the tile, a bounded PMTiles directory cache.
- Remote PMTiles: neighbouring tiles share one range request, and connections are kept
  alive (about 5x faster than one request per tile).

Started from the VGI starter template.

Targets: vgi-python 0.50 · VGI protocol 3.2 · Haybarn 2.0.0rc11 · vgi-lint-check 2.x (unpinned)
