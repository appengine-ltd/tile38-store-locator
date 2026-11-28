# Tile38 Store Locator Showcase

A reference application from App Engine Ltd demonstrating indexed spatial lookup for one million
synthetic stores with Tile38. The Laravel API queries the spatial index and sends only bounded
result sets to the MapLibre client, keeping the full dataset on the server.

## Quick start

```bash
make up
```

Open [http://localhost:8000](http://localhost:8000). On first startup, the seeder loads one
million synthetic stores into Tile38 using the PHP client's phpredis pipeline helper. The dataset
is persisted in the `tile38data` volume.

Useful commands:

```bash
make seed COUNT=1000000
make benchmark
make down
```

## Requirements

- Docker and Docker Compose
- `jq` for the benchmark command
- PHP 8.3 or later for local backend development; the Docker image uses PHP 8.5
- Tile38 1.38.0 (the version configured by the supplied Docker stack)

## What it demonstrates

- Nearest-N lookup with `NEARBY`, `LIMIT`, and a radiusless `POINT`.
- Viewport lookup with `WITHIN` and map bounds.
- Numeric `WHERE` filters for open stores and categories.
- Bulk loading through `Tile38::pipeline()`.
- Measured server-side lookup latency against one million indexed points.
- MapLibre rendering of only the returned answer set, never the full dataset.

The dataset is synthetic and identified as such in the interface. Benchmarks measure the local
Tile38 instance in Docker and should be interpreted in the context of the configured environment
and query workload.

## Layout

```text
backend/            Laravel 13 app (Inertia + Vue 3 + TypeScript)
docker/php/         PHP 8.5 runtime image with ext-redis
docker-compose.yml  Tile38, app, and one-shot 1M-store seeder
Makefile            Local development and benchmark commands
```

## Query path

```text
browser click / map movement
          |
          v
Laravel API -> tile38-php-client -> Tile38 spatial index
          |
          v
small measured result set -> MapLibre markers + latency HUD
```

The browser receives at most 12 nearest results or 120 viewport results. The
million-store collection stays inside Tile38.

## Development

| Command                   | What it does                                     |
| ------------------------- | ------------------------------------------------ |
| `make up`                 | Build and boot Tile38, Laravel, and the seeder   |
| `make seed COUNT=1000000` | Reload the synthetic dataset                     |
| `make benchmark`          | Run five nearest-store queries and print timings |
| `make test`               | Run backend and frontend tests                   |
| `make ci`                 | Run style, types, tests, and frontend checks     |
| `make down`               | Stop all containers                              |

## Client dependency

The application uses the [Tile38 PHP Client](https://github.com/appengine-ltd/tile38-php-client),
maintained by App Engine Ltd, including its `pipeline()` helper. The Composer package name is
`ronappleton/tile38-php-client`. The nearest-N query uses the client command API:

```php
$client->nearby('stores', Point::make($lat, $lng))
    ->limit(10)
    ->distance()
    ->points()
    ->execute();
```
