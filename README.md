<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Read & Write Mapbox Vector Tiles, PMTiles & MBTiles in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-mvt/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-mvt/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-mvt/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-mvt?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/mvt/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-BSD Zero Clause License-blue" alt="License: BSD Zero Clause License"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-mvt</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Vector tiles are how most web maps ship data: features cut into `z/x/y` squares and
encoded as [Mapbox Vector Tile](https://github.com/mapbox/vector-tile-spec) protobufs.
This worker decodes them **back into rows**. Each row holds one feature with a DuckDB
`GEOMETRY('OGC:CRS84')` column (WGS84 longitude/latitude), plus its attributes, both as
`JSON` and, when you pick a layer, as typed columns. The CRS tag carries through to
GeoParquet when you `COPY` the result out.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/mvt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'mvt' AS mvt (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-mvt@v0.4.0 vgi-mvt-worker'
);

-- Features per layer of the fixture tileset: one row each, joined across tile edges
SELECT layer, geometry_type, count(*) AS features, round(sum(ST_Area(geometry)), 1) AS area FROM mvt.main.read_tiles('https://raw.githubusercontent.com/Query-farm/vgi-mvt/v0.3.1/test/fixtures/edges.pmtiles', zoom := 3) GROUP BY ALL ORDER BY ALL;

-- Tag each city with the region polygon that contains it (NULL when none): a spatial join of two layers
SELECT c.name AS city, r.label AS region FROM mvt.main.read_tiles('https://raw.githubusercontent.com/Query-farm/vgi-mvt/v0.3.1/test/fixtures/sample.pmtiles', layer := 'cities') AS c LEFT JOIN mvt.main.read_tiles('https://raw.githubusercontent.com/Query-farm/vgi-mvt/v0.3.1/test/fixtures/sample.pmtiles', layer := 'regions') AS r ON ST_Within(c.geometry, r.geometry) ORDER BY city;

-- A spatial filter on the geometry also chooses which tiles are read
SELECT layer, count(*) AS features FROM mvt.main.read_tiles('https://raw.githubusercontent.com/Query-farm/vgi-mvt/v0.3.1/test/fixtures/sample.pmtiles') WHERE ST_Intersects(geometry, ST_MakeEnvelope(8, 44, 18, 54)) GROUP BY layer ORDER BY layer;
```

## Documentation

- **[Orchard: Read & Write Mapbox Vector Tiles, PMTiles & MBTiles](https://query.farm/products/orchard/connectors/mvt/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/mvt/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

BSD Zero Clause License, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
