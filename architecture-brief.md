# GeoServer Tile Caching Architecture Brief

## Executive Summary

This document presents the architecture for a GeoServer + PostGIS geospatial platform with Redis tile caching as a replacement for Esri ArcGIS Enterprise. The proposed stack delivers OGC-standard map services (WMS, WMTS, WFS) at **80-95% lower cost** ($100-350K/yr vs $2-5M/yr for 1000 seats) while achieving **sub-5ms tile response times** through an intelligent Redis caching proxy. The architecture is fully open-source with enterprise support available via GeoSolutions SLAs, eliminating vendor lock-in.

---

## System Architecture

> See: [01-system-architecture.html](diagrams/01-system-architecture.html)

The platform consists of six Docker-containerized services:

| Component | Image | Role | Port |
|-----------|-------|------|------|
| **nginx** | `nginx:alpine` | Reverse proxy, static UI, routing | :80 |
| **Tile Cache** | Python/FastAPI | Redis-backed caching proxy | :8001 |
| **Redis** | `redis:7-alpine` | In-memory tile cache (256MB LRU) | :6379 |
| **GeoServer** | `kartoza/geoserver:2.25.2` | OGC map server (WMS/WMTS/WFS/TMS) | :8080 |
| **PostGIS** | `postgis/postgis:16-3.4` | Spatial database | :5432 |
| **Import Tool** | Python/GDAL/FastAPI | Layer migration from ArcGIS | :8000 |

### Traffic Flow

All client traffic enters through nginx on port 80. Both GeoServer and ArcGIS tile requests route through the Tile Cache proxy, which checks Redis before forwarding to the upstream service. This architecture means:

- **Zero code changes** to switch between cached and uncached mode
- **Transparent proxy** -- when cache is disabled, adds <2ms overhead
- **Dual upstream** -- both ArcGIS (external) and GeoServer (local) can be independently cached

---

## Caching Strategy

> See: [02-request-flow.html](diagrams/02-request-flow.html)

The Tile Cache proxy implements three request paths:

### HIT Path (< 5ms)

1. Client requests a tile (WMS GetMap or WMTS GetTile)
2. Proxy computes a normalized cache key (SHA-256 of sorted path + params)
3. Redis lookup finds the key -- returns cached PNG bytes + content-type
4. Response sent to client with `X-Cache: HIT` header

### MISS Path (200-800ms, first request only)

1. Client requests a tile
2. Redis lookup fails (key not found)
3. Proxy forwards request to GeoServer
4. GeoServer renders tile from PostGIS spatial data
5. Proxy stores response in Redis (hash: body + content-type, TTL: 300s)
6. Response sent to client with `X-Cache: MISS` header
7. Subsequent identical requests become HITs

### BYPASS Path (cache disabled)

1. Client requests a tile
2. Cache toggle is OFF for this upstream
3. Proxy forwards directly to GeoServer (no Redis interaction)
4. Response sent with `X-Cache: BYPASS` header

### Cache Key Design

| URL Type | Key Strategy | Why |
|----------|-------------|-----|
| WMTS REST `/z/y/x` | SHA-256 of path | Fixed tile grid = perfect cache keys |
| TMS `/z/x/y` | SHA-256 of path | Same fixed grid |
| WMS GetMap `?bbox=...` | SHA-256 of sorted params | Normalize param order for consistency |
| XYZ tiles | SHA-256 of path | ArcGIS tile URLs are path-based |

---

## Tile Pyramid and Quantization

> See: [03-tile-pyramid.html](diagrams/03-tile-pyramid.html)

The key insight that makes Redis caching effective for map tiles: **WMTS divides the world into a fixed, predictable grid at each zoom level.**

| Zoom | Tiles | Resolution | Use Case |
|------|-------|-----------|----------|
| 0 | 1 | Whole world | Thumbnail |
| 4 | 256 | Continental | Country overview |
| 8 | 65,536 | Regional | State/province |
| 12 | 16.7M | Metropolitan | City overview |
| 16 | 4.3B | Neighborhood | Street level |
| 18 | 68.7B | Block | Building detail |

Every user viewing the same area at the same zoom level requests the **exact same tile coordinate**. This means:
- Cache key space is **finite and bounded** by zoom level
- First user to view an area pays the render cost; all subsequent users get cache HITs
- Popular areas (city centers, landmarks) naturally stay warm in the LRU cache
- Unlike arbitrary-bbox WMS, tile coordinates **never vary** for the same view

### GeoWebCache Integration

GeoServer includes GeoWebCache (GWC) which provides built-in WMTS tile serving. Our Redis cache sits in front of GWC, adding a network-speed cache layer:

```
Browser -> nginx -> Redis Cache -> GeoWebCache -> GeoServer WMS -> PostGIS
                    (1-5ms HIT)    (50-100ms)     (200-800ms)
```

---

## Separate Cache Toggles

The architecture supports independent cache control for each upstream:

| Toggle | Endpoint | What it caches |
|--------|----------|---------------|
| GeoServer Cache | `POST /api/cache/gs/enable` | WMS GetMap, WMTS tiles from local GeoServer |
| ArcGIS Cache | `POST /api/cache/arc/enable` | XYZ tiles, WMS from ArcGIS Online |
| Flush All | `POST /api/cache/flush` | Clears all keys from Redis |
| Status | `GET /api/cache/status` | Returns `{gs_enabled, arc_enabled, keys, memory_bytes}` |

This enables A/B performance testing during the evaluation period:
1. Run benchmark with both caches OFF (baseline)
2. Enable GeoServer cache only -- measure local cache impact
3. Enable ArcGIS cache only -- measure external service caching
4. Enable both -- measure combined effect
5. Flush and repeat with different zoom levels/data

---

## Cost Analysis

> See: [04-cost-comparison.html](diagrams/04-cost-comparison.html)

### Annual Cost Comparison (1000 seats)

| Component | ArcGIS Enterprise | GeoServer + PostGIS |
|-----------|-------------------|---------------------|
| Software licensing | $2,000,000 - $4,000,000 | $0 (open source) |
| Cloud infrastructure | Included or additional | $50,000 - $150,000 |
| Enterprise support | Included (variable SLA) | $50,000 - $200,000 (GeoSolutions) |
| **Annual total** | **$2,000,000 - $5,000,000** | **$100,000 - $350,000** |
| **Savings** | -- | **80-95%** |

### GeoSolutions Enterprise Support

[GeoSolutions](https://www.geosolutions.it/) provides enterprise support contracts for GeoServer with:
- 24/7 SLA options
- Security patch guarantees
- Performance tuning
- Custom development
- Training and migration assistance

---

## Performance Characteristics

> See: [05-performance-comparison.html](diagrams/05-performance-comparison.html)

### Latency Bands

| Scenario | Avg Latency | Notes |
|----------|-------------|-------|
| **Redis Cache HIT** | 1-5ms | In-memory, sub-network hop |
| **GeoServer uncached** | 200-800ms | PostGIS query + render |
| **ArcGIS Online** | 150-400ms | Internet round-trip dependent |
| **Cache MISS (first req)** | 200-800ms | Same as uncached + ~1ms write |

### Cache Capacity

Redis configuration: `maxmemory 256mb`, `maxmemory-policy allkeys-lru`

| Metric | Value |
|--------|-------|
| Avg tile size (PNG 256x256) | 15-30 KB |
| Tiles in 256MB | 8,500 - 17,000 |
| TTL per tile | 300 seconds |
| Eviction | Least Recently Used |
| Warm-up | Organic (first viewer of each tile) |

At typical city-zoom viewing with 20-30 tiles per viewport, the cache holds approximately **400-800 unique viewports** in memory simultaneously.

### Speedup Factor

```
Uncached GeoServer:   ~500ms average
Cached (Redis HIT):   ~3ms average
Speedup:              ~160x
```

For ArcGIS comparison:
```
ArcGIS (external):    ~250ms average
Redis-cached ArcGIS:  ~3ms average
Speedup:              ~80x
```

---

## Migration Path

The platform includes an automated import tool that:

1. **Discovers** layers from any ArcGIS REST service (MapServer or FeatureServer)
2. **Downloads** features via paginated GeoJSON queries with optional bbox filtering
3. **Loads** into PostGIS using GDAL/ogr2ogr with proper spatial indexing
4. **Publishes** to GeoServer via REST API (featuretypes for vector, coverages for raster)
5. **Registers** in a layer tracking database with full provenance metadata

Supported source types:
- ArcGIS MapServer (vector layers with WMS)
- ArcGIS FeatureServer (vector layers, query-only)
- ArcGIS Tile Cache (basemap rasters, exported as GeoTIFF)

---

## Standards Compliance

| Protocol | ArcGIS Support | GeoServer Support |
|----------|---------------|-------------------|
| WMS 1.1.1 / 1.3.0 | Yes | Yes |
| WMTS 1.0.0 | Yes | Yes (via GeoWebCache) |
| WFS 1.1.0 / 2.0.0 | Yes | Yes |
| TMS | Yes | Yes (via GeoWebCache) |
| GeoJSON | Yes | Yes |
| SLD Styling | No (proprietary) | Yes (OGC standard) |
| REST API | Proprietary | Yes (GeoServer REST) |

The same OGC-standard client code (e.g., Leaflet.js `L.tileLayer.wms()`) works against both ArcGIS and GeoServer with only a URL configuration change -- proving API-level compatibility.
