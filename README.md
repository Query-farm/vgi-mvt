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
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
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

-- Cities from one tile with their attributes as typed columns
SELECT name, geometry
FROM mvt.main.read_mvt(
  'https://raw.githubusercontent.com/Query-farm/vgi-mvt/v0.3.1/test/fixtures/0-0-0.mvt',
  0,
  0,
  0,
  layer := 'cities'
)
ORDER BY population DESC;

-- Write two cities as a one-layer tileset (zoom 0 to 8)
COPY (
  SELECT 'cities' AS layer,
  name,
  population,
  ST_Point(lon, lat) AS geometry FROM (
    VALUES ('Rome', 2800000, 12.5, 41.9),
    ('Paris', 2100000, 2.35, 48.86)
  ) t(name, population, lon, lat)
) TO 'cities.pmtiles' (FORMAT 'mvt.pmtiles', maxzoom 8);

-- Features per geometry type in the fixture tile
SELECT geometry_type, count(*) AS n
FROM mvt.main.read_mvt(
  'https://raw.githubusercontent.com/Query-farm/vgi-mvt/v0.3.1/test/fixtures/0-0-0.mvt',
  0,
  0,
  0
)
GROUP BY geometry_type
ORDER BY geometry_type;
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

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
